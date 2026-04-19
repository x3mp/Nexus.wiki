# NexusGame Interface

```java
public interface NexusGame {
    void onMinionStart(Minion minion, List<UUID> players);
    void onMinionEnd(Minion minion, GameEndResult result);
    boolean canJoinMidGame();
}
```

Every class implementing `NexusGame` must be annotated with `@GameMeta`. Registration will throw `IllegalArgumentException` if the annotation is missing.

---

## onMinionStart

Called on the **hub** when:
1. A minion has sent `MINION_READY` (it has booted and is ready to receive players)
2. The hub has published `MINION_REGISTER` to Velocity
3. `GAME_START` has been sent to the minion

By the time this fires, players are already being transferred to the minion by Velocity.

```java
@Override
public void onMinionStart(Minion minion, List<UUID> players) {
    String minionId   = minion.getMinionId();   // "minion-bedwars-1714000000000"
    String serverName = minion.getServerName(); // Velocity server name
    String host       = minion.getHost();       // IP of the minion
    int port          = minion.getPort();       // port of the minion
    String mapName    = minion.getMapName();    // selected map
    String gameId     = minion.getGameId();     // "bedwars"
    String turretId   = minion.getTurretId();   // "turret-nl-1"

    // players is the list of UUIDs transferred to this minion
    // They are already connected (or connecting) to the minion server by now
}
```

**This runs on the hub, not on the minion server.** If you need to trigger logic on the minion (start a countdown, load a specific area, etc.), the minion plugin should do that upon receiving `GAME_START`. See [Creating a Gamemode](creating-a-gamemode.md).

Typical uses:
- Storing a mapping of `minionId → Set<UUID>` in your hub plugin for quick lookups
- Logging/metrics
- Initialising a per-match stats object

---

## onMinionEnd

Called on the **hub** when the minion sends a `GAME_END` packet. Nexus retires the minion **after** this method returns — meaning the minion is still registered in Redis and its slot is still held while your code runs.

```java
@Override
public void onMinionEnd(Minion minion, GameEndResult result) {
    UUID winner  = result.getWinnerUUID(); // null for team games
    String team  = result.getTeamId();    // null for solo games
    String stats = result.getStatsJson(); // your custom JSON, may be null

    // Safe to do database writes, award currencies, record ELO, etc.
    // The turret slot is freed after this method returns.
}
```

**Important:** this method blocks the minion from being retired until it returns. Avoid long blocking I/O — run database operations asynchronously if they are expensive.

Typical uses:
- Persisting match results to a database
- Awarding currency or experience
- Logging match statistics
- Removing the per-match state stored in `onMinionStart`

---

## canJoinMidGame

Returns `true` if players may join this minion after it reaches `IN_GAME` state. Nexus checks this flag before routing additional players mid-match.

```java
@Override
public boolean canJoinMidGame() {
    return false; // most competitive gamemodes want false
}
```

Return `true` for open-world or continuous gamemodes where late joining is acceptable.

---

## Minion Model Reference

The `Minion` object passed to your hooks is a Redis snapshot deserialized at call time.

| Field | Type | Description |
|-------|------|-------------|
| `minionId` | `String` | Unique identifier for this minion instance |
| `gameId` | `String` | Matches `@GameMeta.id` |
| `turretId` | `String` | Turret hosting this minion |
| `serverName` | `String` | Velocity server name used for player routing |
| `host` | `String` | IP/hostname of the minion process |
| `port` | `int` | Port the minion is listening on |
| `state` | `MinionState` | Lifecycle state at time of snapshot |
| `mapName` | `String` | Map loaded on this minion |
| `startedAt` | `long` | Epoch ms when provisioned |
| `playerCount` | `int` | Number of players assigned |

---

## GameEndResult Reference

Sent from your minion plugin inside a `GAME_END` packet.

| Field | Type | Description |
|-------|------|-------------|
| `minionId` | `String` | Which minion ended |
| `winnerUUID` | `UUID` | Solo game winner; set `null` for team games |
| `teamId` | `String` | Winning team; set `null` for solo games |
| `statsJson` | `String` | Arbitrary JSON blob your minion produces; `null` is valid |

Use one of `winnerUUID` or `teamId` depending on whether your game is solo or team-based. Setting both is allowed but only one should be meaningful.

---

## Multiple Games on One Hub

Register as many games as you like. Each gets its own Redis queue and independent matchmaking:

```java
nexus.registerGame(new BedWarsGame());
nexus.registerGame(new SkyWarsGame());
nexus.registerGame(new SurvivalGamesGame());
```

Registering two games with the same `id` overwrites the first — the last registration wins.
