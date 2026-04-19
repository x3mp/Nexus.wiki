# Terminology

---

## Core Terms

### Nexus
The system as a whole: the hub plugin, the Velocity plugin, and the shared API. Not a game server — a management layer that sits above game servers.

### Minion
A single running game instance. One minion = one active match. Minions are ephemeral: they boot, run their match, and die. A minion is described by its `Minion` model in Redis and identified by a unique `minionId`.

### Turret
A physical or virtual host machine capable of running minion server processes. Turrets are registered in `config.yml` and tracked in Redis. Nexus never manages the host OS — it only tells turrets to start or kill processes (via your `TurretProvisioner` implementation).

### Hub
The lobby Paper server players connect to when they join the network. One or more hubs can run simultaneously — all share state through Redis so there are no split-brain issues. Hubs run `nexus-hub`.

### TurretProvisioner
The component that actually starts and stops minion processes on turrets. Nexus defines the interface; you implement it. It could SSH into a machine, call a panel API, use Docker, or do anything else to launch a Paper process.

### TurretSelector
The strategy that decides which turret receives the next minion. Built-in strategies: `LEAST_LOADED`, `ROUND_ROBIN`, `RANDOM`. All apply the same eligibility check before selecting.

### MatchmakingTask
A scheduled task running on the hub every `tick-interval-ms`. It checks all registered game queues and triggers provisioning when a queue has enough players.

---

## State Terms

### MinionState
The lifecycle state of a single minion process:

| State | Description |
|-------|-------------|
| `BOOTING` | Process is starting up |
| `WAITING` | Process is online, waiting for players to arrive |
| `IN_GAME` | Match is active |
| `ENDING` | Match is over, players are leaving |
| `DEAD` | Process has stopped, slot is freed |

### TurretStatus
The operational status of a turret host:

| Status | Description |
|--------|-------------|
| `ONLINE` | Accepting new minions |
| `DRAINING` | Not accepting new minions, but existing ones finish normally |
| `OFFLINE` | Unreachable or manually disabled; no minions routed to it |

---

## API Terms

### NexusGame
The interface your game plugin implements. Defines lifecycle hooks (`onMinionStart`, `onMinionEnd`) and policy (`canJoinMidGame`).

### GameMeta
An annotation on your `NexusGame` class that declares metadata: game ID, player counts, RAM requirements, map pool, etc. Read by Nexus at registration time.

### GameEndResult
A model sent from the minion to the hub inside a `GAME_END` packet. Carries the winner, team ID, and an arbitrary stats JSON blob.

### QueueEntry
Represents one player's position in a queue. Stored as JSON in the Redis list `nexus:queue:{gameId}`.

---

## Infrastructure Terms

### Redis key prefix
All Nexus keys are prefixed with `nexus:` to avoid collisions with other plugins sharing the same Redis instance.

### Distributed lock
A Redis key with a short TTL (`nexus:lock:provision:{gameId}`) that prevents two hub nodes from provisioning for the same game simultaneously. Set with `SET NX PX 10000` (atomic: only succeeds if the key doesn't already exist).

### Plugin messaging channel
Bukkit's cross-server messaging system. Nexus uses the channel `nexus:main` for minion-to-hub communication.

### Redis pub/sub channel
Redis's publish/subscribe system. Nexus uses `nexus:velocity` for hub-to-Velocity communication and `nexus:minion:{serverName}` for hub-to-minion communication.
