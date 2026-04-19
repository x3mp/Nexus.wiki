# Multi-Hub Setup

Nexus supports running multiple hub nodes simultaneously. All state lives in Redis, so hubs share queues, minion registries, and turret state without any direct communication between them.

---

## How It Works

Each hub node independently:
- Runs its own `MatchmakingTask` on a configurable tick interval
- Reads from and writes to the shared Redis queues and registries
- Acquires a distributed provision lock (`nexus:lock:provision:{gameId}`) before dequeuing players

The lock ensures only one hub provisions a match for a given game per tick, even if multiple hubs check the same queue simultaneously. If a hub cannot acquire the lock it skips that game for the current tick and retries on the next.

```
Hub A ──┐
        ├── Redis ── Queues, Minions, Turrets, Locks
Hub B ──┘
```

No hub-to-hub communication is required. Adding or removing a hub node has no effect on other running hubs.

---

## Setting Up a Second Hub

1. **Provision a new Paper server** — same version as existing hub nodes
2. **Install `nexus-hub`** — use the same JAR
3. **Copy `config.yml`** — identical to the existing hub; all hubs must share the same Redis instance and turret list
4. **Install your game plugins** — same game plugins that register `NexusGame` implementations
5. **Register in Velocity** — add the new hub to `velocity.toml`:

```toml
[servers]
hub-1 = "10.0.0.10:25565"
hub-2 = "10.0.0.11:25565"   # new hub node

[forced-hosts]

[try]
# Players who disconnect from a minion are sent here in order
try = ["hub-1", "hub-2"]
```

6. **Start the hub** — Nexus requires no coordination; the new hub begins matchmaking immediately

---

## Scoped Hubs (managed-games)

By default every hub matchmakes for all registered games. Use `managed-games` to restrict a hub to a specific subset. This is useful for:

- Dedicating a hub to a high-traffic gamemode
- Running a hub on hardware close to a specific turret cluster
- Isolating a gamemode for testing without affecting other queues

```yaml
# hub-revenant/plugins/NexusHub/config.yml
nexus:
  hub:
    return-server: "hub"
    managed-games: ["revenant"]   # only matchmakes for Revenant
```

```yaml
# hub-main/plugins/NexusHub/config.yml
nexus:
  hub:
    return-server: "hub"
    managed-games: []             # matchmakes for all other games
```

Two hubs configured for the same game ID will compete for the provision lock — only one provisions per tick. This is safe and expected in a fully symmetric setup where all hubs manage all games.

**Example multi-hub topology:**

| Hub | `managed-games` | Turrets | Purpose |
|-----|-----------------|---------|---------|
| `hub-main` | `[]` | `turret-nl-1`, `turret-nl-2` | All standard gamemodes |
| `hub-revenant` | `["revenant"]` | `turret-nl-3` | Dedicated Revenant hub |

Both hubs can share the same turret pool — the turret list in `config.yml` is independent of `managed-games`.

---

## Velocity Configuration

Velocity must know about all hub servers. Players who finish a match are returned to a hub via the `return-server` config value — Velocity must have that server registered.

```toml
[servers]
hub-1 = "10.0.0.10:25565"
hub-2 = "10.0.0.11:25565"

[try]
try = ["hub-1", "hub-2"]
```

Nexus does not load-balance players across hub nodes — that is Velocity's responsibility via the `try` list. Hub nodes are otherwise interchangeable.

---

## Redis Requirements

All hub nodes must connect to the **same Redis instance**. This is the only shared dependency between nodes.

Check that all hubs resolve the same Redis host:
```bash
redis-cli -h <redis-host> PING   # should return PONG from every hub machine
```

If Redis becomes unavailable, matchmaking pauses on all hubs until connectivity is restored. Existing minions continue running — they communicate via plugin messaging and are not affected by Redis downtime.

---

## Graceful Shutdown of One Hub

Taking one hub offline does not affect other hubs or running minions:

1. Remove the hub from Velocity's `try` list so players stop connecting to it
2. Wait a few seconds for in-flight matchmaking ticks to complete
3. Shut down the hub — its matchmaking task stops, but all minions it provisioned continue running and are tracked in Redis
4. Other hubs will take over matchmaking for any games the downed hub was managing

Running minions orphaned from their provisioning hub still finish normally. Their `onMinionEnd` callback **will not fire on any hub** if the hub that provisioned them is gone — ensure critical end-of-match logic (stats, rewards) either tolerates this or uses a hub with guaranteed uptime for the affected games.

---

## Monitoring Multi-Hub State

Check how many hubs are active by inspecting Redis turret heartbeats:

```bash
redis-cli KEYS nexus:turret:*:heartbeat
redis-cli GET  nexus:turret:turret-nl-1:heartbeat
```

Check the provision lock to see which hub is currently provisioning a game:

```bash
redis-cli GET nexus:lock:provision:revenant
```

From any hub, `/nexus admin turrets` shows turret state across the whole network — not just what the local hub provisioned.

---

## Common Pitfalls

| Problem | Cause | Fix |
|---------|-------|-----|
| Same match provisioned twice | Two hubs using `managed-games: []` raced before lock fix | Confirm Redis lock key `nexus:lock:provision:{id}` exists during provisioning |
| Players stuck after match | `return-server` not registered in Velocity | Add hub servers to `velocity.toml` `[servers]` block |
| New hub not matchmaking | Game plugins not loaded | Ensure game plugins are installed and `depend: [NexusHub]` is in their `plugin.yml` |
| Hub sees wrong turret state | Stale Redis data from a previous hub | Run `redis-cli DEL nexus:turrets` and restart the hub to reload from config |
