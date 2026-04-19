# nexus-api Overview

`nexus-api` is the only module game developers need. It contains all interfaces, annotations, models, and packet classes required to build a Nexus-compatible gamemode. You never need to depend on `nexus-hub` or `nexus-velocity` — those are server-side infrastructure.

---

## Adding the Dependency

`nexus-api` is not published to a public repository. Install it to your local Maven repository once by running `mvn install` from the Nexus project root, then declare it as a `provided` dependency in your game plugin's `pom.xml`:

### Maven

```xml
<dependency>
    <groupId>dev.nexus</groupId>
    <artifactId>nexus-api</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <scope>provided</scope>
</dependency>
```

`provided` means the JAR will be available at compile time but not bundled into your plugin — it is already on the server's classpath via `nexus-hub`.

### Gradle (Kotlin DSL)

```kotlin
compileOnly("dev.nexus:nexus-api:1.0.0-SNAPSHOT")
```

---

## What Is in the API

| Package | Contents |
|---------|----------|
| `dev.nexus.api.game` | `NexusGame`, `@GameMeta`, `GameEndResult`, `GameState` |
| `dev.nexus.api.minion` | `Minion`, `MinionState` |
| `dev.nexus.api.turret` | `Turret`, `TurretStatus` |
| `dev.nexus.api.queue` | `QueueEntry` |
| `dev.nexus.api.messaging` | `NexusPacket`, `NexusChannel`, `PacketType` |
| `dev.nexus.api.messaging.packets` | All 9 concrete packet classes |

---

## What You Must Implement

Every gamemode requires exactly two things from the API:

### 1. `@GameMeta` — declare game metadata

```java
@GameMeta(
    id              = "mygame",          // unique, lowercase, no spaces
    displayName     = "My Game",
    minPlayers      = 4,
    maxPlayers      = 8,
    instanceTimeoutSeconds = 600,
    mapPool         = "default",         // references a pool in config.yml
    minionRamMb     = 1024              // RAM (MB) reserved per minion
)
```

This annotation is read by Nexus at registration time. All fields drive matchmaking, provisioning, and lifecycle decisions. See [GameMeta Annotation](gamemeta-annotation.md) for the full field reference.

### 2. `NexusGame` — implement lifecycle hooks

```java
public interface NexusGame {
    void onMinionStart(Minion minion, List<UUID> players);
    void onMinionEnd(Minion minion, GameEndResult result);
    boolean canJoinMidGame();
}
```

These run on the **hub**, not on the minion server:

| Method | When it runs | Typical use |
|--------|-------------|-------------|
| `onMinionStart` | After `MINION_READY` received and players transferred | Store match state, log, emit metrics |
| `onMinionEnd` | After minion sends `GAME_END`, before it is retired | Persist results, award currency, update ELO |
| `canJoinMidGame` | Each time a player tries to join an in-progress minion | Return `true` for open-world, `false` for competitive |

See [NexusGame Interface](nexusgame-interface.md) for full documentation.

---

## Registering Your Game

Register in your hub plugin's `onEnable`, after `NexusHub` has loaded:

```java
public class MyGamePlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        NexusHubPlugin nexus = NexusHubPlugin.getInstance();
        if (nexus == null) {
            getLogger().severe("NexusHub not found — disabling.");
            getServer().getPluginManager().disablePlugin(this);
            return;
        }
        nexus.registerGame(new MyGame());
    }
}
```

Declare `NexusHub` as a hard dependency in `plugin.yml` so Bukkit loads your plugin after it:

```yaml
depend: [NexusHub]
```

---

## Minion-Side: Packets Your Plugin Sends and Receives

Your minion plugin (the Paper plugin that runs inside each match server) communicates with the hub via plugin messaging on channel `nexus:main`. It only uses two packets:

### Send: `MinionReadyPacket`

Send this after the server has fully started and is ready to receive players. The hub will not transfer players until this is received.

```java
MinionReadyPacket pkt = new MinionReadyPacket(minionId, serverName, host, port);
byte[] data = pkt.toJson().getBytes(StandardCharsets.UTF_8);

// Requires at least one online player as the courier
Bukkit.getOnlinePlayers().stream().findFirst()
      .ifPresent(p -> p.sendPluginMessage(this, NexusChannel.MAIN, data));
```

`minionId` and `serverName` must match the values passed as JVM system properties by your `TurretProvisioner`:

```java
String minionId    = System.getProperty("minionId");
String serverName  = System.getProperty("serverName");
```

### Send: `GameEndPacket`

Send this when the match concludes. Nexus retires the minion and calls `onMinionEnd` on the hub after receiving it.

```java
GameEndPacket pkt = new GameEndPacket(
    minionId,
    winnerUUID,   // UUID of solo winner; null for team games
    teamId,       // winning team ID; null for solo games
    statsJson     // arbitrary JSON string; null is valid
);
byte[] data = pkt.toJson().getBytes(StandardCharsets.UTF_8);

Bukkit.getOnlinePlayers().stream().findFirst()
      .ifPresent(p -> p.sendPluginMessage(this, NexusChannel.MAIN, data));
```

### Receive: `GameStartPacket`

The hub sends this after players have been transferred. Listen for it and start the match:

```java
@Override
public void onPluginMessageReceived(String channel, Player player, byte[] message) {
    String json = new String(message, StandardCharsets.UTF_8);
    PacketType type = NexusPacket.typeOf(json);

    if (type == PacketType.GAME_START) {
        GameStartPacket pkt = NexusPacket.fromJson(json, GameStartPacket.class);
        List<UUID> players = pkt.getPlayerUUIDs();
        String mapName     = pkt.getMapName();
        startMatch(players, mapName);
    }
}
```

---

## Packet Serialisation

All packets extend `NexusPacket` and serialise to JSON via Gson. The `type` field is the discriminator.

```java
// Serialise
String json = packet.toJson();

// Deserialise when you know the type
GameStartPacket pkt = NexusPacket.fromJson(json, GameStartPacket.class);

// Deserialise when you don't know the type yet
PacketType type = NexusPacket.typeOf(json);
```

Wire format example for `GAME_START`:
```json
{
  "type": "GAME_START",
  "minionId": "minion-mygame-1714000000000",
  "playerUUIDs": ["uuid-1", "uuid-2"],
  "mapName": "arena_ruins"
}
```

---

## Full Packet Reference

| Packet | Direction | Used by |
|--------|-----------|---------|
| `MinionReadyPacket` | Minion → Hub | Minion plugin — signal boot complete |
| `GameStartPacket` | Hub → Minion | Hub — transfer players, start match |
| `GameEndPacket` | Minion → Hub | Minion plugin — signal match over |
| `PlayerReturnPacket` | Hub → Velocity | Internal — return player to hub server |
| `PlayerTransferPacket` | Hub → Velocity | Internal — send player to minion server |
| `MinionRegisterPacket` | Hub → Velocity | Internal — register minion with proxy |
| `MinionUnregisterPacket` | Hub → Velocity | Internal — unregister minion from proxy |
| `QueueStatusPacket` | Hub → Player | Internal — queue position action bar update |
| `TurretHeartbeatPacket` | Turret agent → Hub | Infrastructure — turret liveness signal |

Game developers only interact with `MinionReadyPacket`, `GameStartPacket`, and `GameEndPacket`. The rest are internal transport between hub and Velocity.

---

## Key Models

### `Minion`

Passed to `onMinionStart` and `onMinionEnd`. Represents a snapshot of the minion at that point in time.

| Field | Type | Description |
|-------|------|-------------|
| `getMinionId()` | `String` | Unique ID for this match instance |
| `getGameId()` | `String` | Matches your `@GameMeta.id` |
| `getTurretId()` | `String` | Which turret is running this minion |
| `getServerName()` | `String` | Velocity server name |
| `getHost()` | `String` | IP/hostname of the minion process |
| `getPort()` | `int` | Port the minion listens on |
| `getState()` | `MinionState` | Lifecycle state at snapshot time |
| `getMapName()` | `String` | Map selected for this match |
| `getStartedAt()` | `long` | Epoch ms when provisioned |
| `getPlayerCount()` | `int` | Players assigned to this minion |

### `GameEndResult`

Passed to `onMinionEnd`. Carries the outcome sent by the minion via `GameEndPacket`.

| Field | Type | Description |
|-------|------|-------------|
| `getWinnerUUID()` | `UUID` | Solo winner; `null` for team games |
| `getTeamId()` | `String` | Winning team; `null` for solo games |
| `getStatsJson()` | `String` | Arbitrary JSON from the minion; may be `null` |

---

## Minimum Checklist

| Task | Where |
|------|-------|
| Add `nexus-api` as `provided` dependency | `pom.xml` |
| Annotate game class with `@GameMeta` | Hub plugin |
| Implement `NexusGame` | Hub plugin |
| Declare `depend: [NexusHub]` | `plugin.yml` |
| Call `nexus.registerGame(new MyGame())` in `onEnable` | Hub plugin |
| Send `MinionReadyPacket` on server start | Minion plugin |
| Listen for `GameStartPacket` and start the match | Minion plugin |
| Send `GameEndPacket` when the match ends | Minion plugin |

---

## Further Reading

| Page | What it covers |
|------|----------------|
| [Creating a Gamemode](creating-a-gamemode.md) | Full end-to-end walkthrough with code |
| [NexusGame Interface](nexusgame-interface.md) | `onMinionStart`, `onMinionEnd`, `canJoinMidGame` in depth |
| [GameMeta Annotation](gamemeta-annotation.md) | Every field, its effect, and recommendations |
| [Creating Maps](creating-maps.md) | Template layout, map pools, rotation strategies |
| [TurretProvisioner](turret-provisioner.md) | How minion processes are started and stopped |
| [Packet Reference](../architecture/packet-reference.md) | All packets, directions, and wire format |