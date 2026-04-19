# Redis Schema

All Nexus keys are prefixed with `nexus:`. The schema is the source of truth — no hub-local state is valid unless it is also reflected here.

---

## Queues

### `nexus:queue:{gameId}`
**Type:** List  
**Content:** Serialised `QueueEntry` JSON, one entry per player  
**Operations:** `LPUSH` to enqueue, `RPOP` to dequeue (FIFO)

```json
{
  "playerUUID": "a1b2c3d4-e5f6-...",
  "playerName": "Roel",
  "gameId": "bedwars",
  "joinedAt": 1714000000000,
  "priority": 0
}
```

### `nexus:queue:{gameId}:priority`
**Type:** Sorted Set  
**Content:** Player UUID strings, scored by priority value  
**Purpose:** VIP/priority players are dequeued before regular FIFO players. Score = priority (higher = matched sooner).

### `nexus:queue:player:{uuid}`
**Type:** String  
**Content:** The `gameId` this player is currently queued for  
**Purpose:** Allows O(1) lookup of which queue to remove a player from on disconnect

---

## Minions

### `nexus:minions`
**Type:** Set  
**Content:** All active minion IDs  
**Purpose:** Enumeration — iterate to get all live minions

### `nexus:minion:{minionId}`
**Type:** Hash  
**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `gameId` | String | Game type this minion is running |
| `turretId` | String | Turret hosting this minion |
| `serverName` | String | Velocity server name |
| `host` | String | IP/hostname of the minion process |
| `port` | String | Port the minion is listening on |
| `state` | String | Current `MinionState` enum value |
| `mapName` | String | Map loaded on this minion |
| `startedAt` | String | Epoch ms when provisioned |
| `playerCount` | String | Number of players assigned |

### `nexus:minion:{minionId}:players`
**Type:** Set  
**Content:** Player UUID strings assigned to this minion  
**Purpose:** Track which players are in a match; used to assemble the player list for `GAME_START`

---

## Turrets

### `nexus:turrets`
**Type:** Set  
**Content:** All registered turret IDs  
**Purpose:** Enumeration — iterate to get all turrets

### `nexus:turret:{turretId}`
**Type:** Hash  
**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `host` | String | IP/hostname of the turret machine |
| `maxMinions` | String | Hard cap on concurrent minions |
| `currentMinions` | String | Live minion count (incremented/decremented atomically via `HINCRBY`) |
| `totalRamMb` | String | Total RAM available for minions (MB) |
| `usedRamMb` | String | RAM currently allocated (incremented/decremented via `HINCRBY`) |
| `status` | String | `ONLINE`, `DRAINING`, or `OFFLINE` |
| `tags` | String | Comma-separated tag labels |

Load is updated atomically on minion provisioning:
```
HINCRBY nexus:turret:{id} currentMinions  1
HINCRBY nexus:turret:{id} usedRamMb      {minionRamMb}
SADD    nexus:turret:{id}:minions         {minionId}
```

And on minion death:
```
HINCRBY nexus:turret:{id} currentMinions  -1
HINCRBY nexus:turret:{id} usedRamMb      -{minionRamMb}
SREM    nexus:turret:{id}:minions         {minionId}
```

### `nexus:turret:{turretId}:minions`
**Type:** Set  
**Content:** Minion IDs currently running on this turret

### `nexus:turret:{turretId}:heartbeat`
**Type:** String  
**Content:** Epoch milliseconds of the last received `TURRET_HEARTBEAT`  
**Purpose:** If `now - lastHeartbeat > heartbeat-timeout-seconds * 1000`, the turret is marked `OFFLINE`

---

## Velocity Mirror

### `nexus:servers`
**Type:** Hash  
**Content:** `serverName → "host:port"` for every minion currently registered with Velocity  
**Purpose:** Allows hub to verify which servers Velocity knows about without querying Velocity directly

---

## Distributed Locks

### `nexus:lock:provision:{gameId}`
**Type:** String (with TTL)  
**TTL:** 10 seconds  
**Set with:** `SET nexus:lock:provision:{gameId} 1 NX PX 10000`  
**Purpose:** Prevents two hub nodes from provisioning for the same game in the same matchmaking tick. The lock is released immediately after provisioning completes (or on exception).

---

## Map Rotation

### `nexus:lastmap:{gameId}`
**Type:** String  
**Content:** Name of the last map used for this game  
**Purpose:** Enables `ROUND_ROBIN` map rotation — the next map in the pool is selected relative to this value

---

## Inspecting Redis

Useful commands for debugging:

```bash
# All active minions
redis-cli SMEMBERS nexus:minions

# Full state of a minion
redis-cli HGETALL nexus:minion:minion-bedwars-1234

# Queue depth
redis-cli LLEN nexus:queue:bedwars

# Turret load
redis-cli HGETALL nexus:turret:turret-nl-1

# All servers Velocity knows about
redis-cli HGETALL nexus:servers

# Check if a provision lock is held
redis-cli EXISTS nexus:lock:provision:bedwars
```
