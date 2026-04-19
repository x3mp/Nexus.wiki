# Architecture Overview

---

## Component Map

```
P layers connect
      	│
  [Velocity]  ←── load-balances across hub nodes
      	│
   ┌────┴────┐
[hub-1]   [hub-2]   ← both run nexus-hub, share all state via Redis
    	│
     [Redis]          ← source of truth for queues, minions, turrets
      	│
 TurretProvisioner  ← your implementation; starts/kills minion processes
     	│
 ┌────┬────┬────┐
[T-1] [T-2] [T-3]  ← turrets (physical/virtual hosts)
  │     │     │
[m-1] [m-3] [m-5]  ← minions (one running match each)
[m-2] [m-4]
```

Three JAR files; clear separation of concerns:

| Component        | Role                                                                                        |
| ---------------- | ------------------------------------------------------------------------------------------- |
| `nexus-api`      | Shared models, interfaces, and packet definitions. No Minecraft dependency.                 |
| `nexus-hub`      | Paper plugin. Owns all decisions: queuing, matchmaking, turret selection, minion lifecycle. |
| `nexus-velocity` | Velocity plugin. Executes decisions made by hub: registers servers, transfers players.      |

---

## Spawn Flow

```
Player queues for a game
    │
    ▼
QueueManager.enqueue()
    │  writes QueueEntry to Redis → nexus:queue:{gameId}
    ▼
MatchmakingTask (every 2 seconds)
    │  reads queue size
    │  queue size >= minPlayers?
    ▼
    ├── NO  → send QUEUE_STATUS to player action bar
    └── YES →
            Acquire lock → nexus:lock:provision:{gameId} (SET NX PX 10000)
                │  prevents two hub nodes from provisioning the same game simultaneously
                ▼
            TurretSelector.select()
                │  picks ONLINE turret with free slots AND enough RAM headroom
                ▼
            TurretProvisioner.provision()
                │  your code: starts minion process on turret
                │  returns Minion with state = BOOTING
                ▼
            Minion registered in Redis, turret load incremented
                │
                ▼
            Minion process boots → sends MINION_READY to hub
                │
                ▼
            Hub receives MINION_READY
                │  publishes MINION_REGISTER to Velocity via Redis pub/sub
                │  sends GAME_START to minion via Redis pub/sub
                ▼
            Velocity registers minion server, transfers players
                │
                ▼
            Match runs
                │
                ▼
            Minion sends GAME_END to hub
                │
                ▼
            NexusGame.onMinionEnd() called on hub
            Minion retired: state = DEAD, turret load decremented, server unregistered
```

---

## Minion Lifecycle

```
BOOTING → WAITING → IN_GAME → ENDING → DEAD
```

| State     | Meaning                                                             |
| --------- | ------------------------------------------------------------------- |
| `BOOTING` | Process is starting. Players held in hub lobby. Boot timeout armed. |
| `WAITING` | Minion is online. Pre-game countdown may be running on minion.      |
| `IN_GAME` | Match is live. New players rejected unless `canJoinMidGame = true`. |
| `ENDING`  | Game concluded. `onMinionEnd()` called. Players returning to hub.   |
| `DEAD`    | Process stopped. Turret slot freed. Removed from Redis.             |

State is written atomically: `HSET nexus:minion:{id} state {state}`

---

## Messaging Transport

Two paths are used depending on direction:

| Direction      | Transport               | Channel                     |
| -------------- | ----------------------- | --------------------------- |
| Minion → Hub   | Bukkit plugin messaging | `nexus:main`                |
| Hub → Velocity | Redis pub/sub           | `nexus:velocity`            |
| Hub → Minion   | Redis pub/sub           | `nexus:minion:{serverName}` |

Plugin messaging to Velocity requires an online player as a courier. A hub with zero players would have no delivery path. Redis pub/sub eliminates that dependency entirely.

---

## Design Rules

These rules are architectural constraints — violating them breaks the system's guarantees.

1. **Nexus never imports game logic.** `NexusGame` interface methods are the only boundary.
2. **No hub-local state that isn't also in Redis.** Any in-memory cache is a secondary mirror, never the source of truth. Multiple hubs must see the same state.
3. **Velocity is a dumb pipe.** It registers servers and transfers players. All decisions are made on hub.
4. **`TurretProvisioner` is an interface.** Nexus core ships no concrete implementation.
5. **Turrets are first-class citizens.** Every minion knows its turret. Load is tracked per-turret atomically.
6. **Turret capacity is operator-defined.** Nexus never auto-detects hardware limits — that is the operator's responsibility.
7. **Minions are stateless and disposable.** Boot, run match(es), die. Nexus does not persist match history.
