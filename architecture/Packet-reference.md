# Packet Reference

All Nexus packets extend `NexusPacket`, are serialised to JSON, and always include a `type` field as a discriminator.

---

## Transport Summary

| Direction | Transport | Channel |
|-----------|-----------|---------|
| Minion → Hub | Bukkit plugin messaging | `nexus:main` |
| Hub → Velocity | Redis pub/sub | `nexus:velocity` |
| Hub → Minion | Redis pub/sub | `nexus:minion:{serverName}` |
| Turret agent → Hub | Bukkit plugin messaging | `nexus:main` |

---

## Packet Table

| Packet | Direction | Trigger |
|--------|-----------|---------|
| `MINION_READY` | Minion → Hub | Minion process has finished booting |
| `MINION_REGISTER` | Hub → Velocity | Hub receives `MINION_READY` |
| `MINION_UNREGISTER` | Hub → Velocity | Minion is retired |
| `GAME_START` | Hub → Minion | Minion registered with Velocity, players ready |
| `GAME_END` | Minion → Hub | Match concludes |
| `PLAYER_TRANSFER` | Hub → Velocity | Players need to move to a minion server |
| `PLAYER_RETURN` | Minion → Hub | A player needs to return to hub mid-game |
| `QUEUE_STATUS` | Hub → Player | Sent every matchmaking tick to queued players |
| `TURRET_HEARTBEAT` | Turret agent → Hub | Sent every 10 seconds by turret agent process |

---

## MINION_READY

Sent by the minion process to the hub once it is fully booted and ready to accept players.

```json
{
  "type": "MINION_READY",
  "minionId": "minion-bedwars-1714000000000",
  "serverName": "minion-bedwars-1714000000000",
  "host": "10.0.0.1",
  "port": 25570
}
```

| Field | Description |
|-------|-------------|
| `minionId` | Must match the ID assigned by the provisioner |
| `serverName` | The name to register with Velocity |
| `host` | Reachable IP for Velocity to connect to |
| `port` | Port the minion process is listening on |

**Effect on hub:** transitions minion state `BOOTING → WAITING`, publishes `MINION_REGISTER` to Velocity, sends `GAME_START` to minion.

---

## MINION_REGISTER

Published by hub to Velocity over Redis pub/sub when a minion is ready.

```json
{
  "type": "MINION_REGISTER",
  "serverName": "minion-bedwars-1714000000000",
  "host": "10.0.0.1",
  "port": 25570
}
```

**Effect on Velocity:** calls `proxyServer.registerServer()` with the given address.

---

## MINION_UNREGISTER

Published by hub to Velocity when a minion is retired.

```json
{
  "type": "MINION_UNREGISTER",
  "serverName": "minion-bedwars-1714000000000"
}
```

**Effect on Velocity:** calls `proxyServer.unregisterServer()`.

---

## GAME_START

Sent by hub to the minion after Velocity has registered the server and players have been transferred.

```json
{
  "type": "GAME_START",
  "minionId": "minion-bedwars-1714000000000",
  "playerUUIDs": [
    "a1b2c3d4-...",
    "e5f6a7b8-..."
  ],
  "mapName": "arena_colosseum"
}
```

| Field | Description |
|-------|-------------|
| `minionId` | Identifies which minion this start signal is for |
| `playerUUIDs` | All players assigned to this match |
| `mapName` | Map selected by the map pool rotation |

**Your minion plugin should listen for this packet** and use it to initialise the match, load the map, assign teams, etc. See [Packets — Receiving GAME_START](../for-developers/packets.md#receiving-game_start).

---

## GAME_END

Sent by the minion to the hub when a match concludes. Your minion plugin is responsible for sending this.

```json
{
  "type": "GAME_END",
  "minionId": "minion-bedwars-1714000000000",
  "winnerUUID": "a1b2c3d4-...",
  "teamId": null,
  "statsJson": "{\"kills\":5,\"deaths\":1,\"duration\":342}"
}
```

| Field | Description |
|-------|-------------|
| `minionId` | Identifies which minion ended |
| `winnerUUID` | Solo winner UUID; `null` for team games |
| `teamId` | Winning team identifier; `null` for solo games |
| `statsJson` | Arbitrary JSON blob; `null` is valid |

**Effect on hub:** calls `NexusGame.onMinionEnd()`, then retires the minion.

---

## PLAYER_TRANSFER

Published by hub to Velocity to move a player to a specific server.

```json
{
  "type": "PLAYER_TRANSFER",
  "playerUUID": "a1b2c3d4-...",
  "targetServerName": "minion-bedwars-1714000000000"
}
```

**Effect on Velocity:** calls `player.createConnectionRequest(server).fireAndForget()`.

---

## PLAYER_RETURN

Sent by a minion to the hub to return a single player to the hub server (e.g. player disconnected mid-game or was eliminated).

```json
{
  "type": "PLAYER_RETURN",
  "playerUUID": "a1b2c3d4-..."
}
```

**Effect on hub:** triggers a `PLAYER_TRANSFER` to the configured `return-server`.

---

## QUEUE_STATUS

Sent by the hub to a queued player's action bar every matchmaking tick.

```json
{
  "type": "QUEUE_STATUS",
  "playerUUID": "a1b2c3d4-...",
  "gameId": "bedwars",
  "position": 3,
  "estimatedWaitSeconds": 45
}
```

---

## TURRET_HEARTBEAT

Sent every 10 seconds by a lightweight agent process running on each turret host. If no heartbeat is received within `heartbeat-timeout-seconds` (default 30s), the hub marks that turret `OFFLINE`.

```json
{
  "type": "TURRET_HEARTBEAT",
  "turretId": "turret-nl-1",
  "currentMinions": 4,
  "cpuPercent": 34.2,
  "memPercent": 61.0
}
```

The turret agent is not part of Nexus core — it is a separate lightweight process you deploy on each turret machine. See [Setting Up Turrets](../for-server-operators/setting-up-turrets.md#heartbeat-agent).

---

## Wire Format

All packets serialise to a flat JSON object. `null` fields are included. UUIDs are strings. Example:

```json
{
  "type": "GAME_END",
  "minionId": "minion-bedwars-1714000000000",
  "winnerUUID": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "teamId": null,
  "statsJson": "{\"kills\":5}"
}
```

Deserialisation:

```java
PacketType type = NexusPacket.typeOf(json);
if (type == PacketType.GAME_END) {
    GameEndPacket pkt = NexusPacket.fromJson(json, GameEndPacket.class);
}
```
