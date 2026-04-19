# Scaling Horizontally

Nexus is designed so that adding capacity never requires code changes — only config changes.

---

## Adding a Turret

Adding a new turret machine increases the total number of concurrent matches:

1. Provision the machine and ensure it can run Paper server processes
2. Add a new entry to `nexus.turrets` in `config.yml` on every hub node
3. Restart the hub (or `/nexus admin reload`)

```yaml
nexus:
  turrets:
    - id: "turret-nl-1"
      host: "10.0.0.1"
      max-minions: 20
      total-ram-mb: 16384
      api-key: "ptlc_..."
      tags: ["all"]

    # New turret — no code changes needed
    - id: "turret-nl-2"
      host: "10.0.0.2"
      max-minions: 20
      total-ram-mb: 16384
      api-key: "ptlc_..."
      tags: ["all"]
```

Verify the new turret is live:
```bash
redis-cli SMEMBERS nexus:turrets
redis-cli HGETALL nexus:turret:turret-nl-2
```

The `TurretSelector` will immediately start routing to the new turret based on the configured strategy.

---

## Adding a Hub Node

Multiple hub servers can run simultaneously. Because all state lives in Redis, there are no split-brain issues:

- Each hub independently runs `MatchmakingTask`
- The distributed provision lock (`nexus:lock:provision:{gameId}`) prevents two hubs from provisioning the same game in the same tick
- All hubs write to and read from the same Redis queues and registries

To add a hub node:
1. Set up a new Paper server with the same `nexus-hub` plugin and identical `config.yml`
2. Register it in Velocity's `velocity.toml` as another `hub` server
3. Start it — Nexus requires no coordination between hub nodes at the application level

---

## Scoped Hub Nodes (managed-games)

By default a hub matchmakes for every registered game. Use `managed-games` to restrict a hub to a specific subset — useful for dedicated game hubs or isolating high-traffic gamemodes.

```yaml
nexus:
  hub:
    return-server: "hub"
    managed-games: ["bedwars"]   # this hub only matchmakes for Bedwars
```

A hub with an empty `managed-games` list (the default) matchmakes for all games:

```yaml
nexus:
  hub:
    managed-games: []   # manage all games
```

**Multi-hub setup example:**

| Hub node     | `managed-games` | Purpose                                    |
|--------------|-----------------|--------------------------------------------|
| `hub-main`   | `[]`            | Manages all standard gamemodes             |
| `hub-bedwars` | `["bedwars"]`   | Dedicated Bedwars hub with its own turrets |

All hub nodes still share the same Redis instance and the same turret pool unless you configure different turret lists per hub. Each hub independently acquires the distributed provision lock per game — two hubs configured for the same game will not double-provision.

---

## Turret Selector Strategies

Choose the strategy that fits your traffic pattern:

| Strategy | Best for |
|----------|----------|
| `LEAST_LOADED` | Uneven minion RAM usage; maximises utilisation |
| `ROUND_ROBIN` | Evenly distributed load; predictable wear |
| `RANDOM` | Simple setups; roughly even over time |

All strategies apply the same eligibility gate before selecting:
- Turret status is `ONLINE`
- `currentMinions < maxMinions`
- `usedRamMb + minionRamMb <= totalRamMb`

A turret that fails any of these checks is skipped entirely.

---

## Capacity Planning

For a given gamemode, the number of concurrent matches you can support is:

```
total_matches = sum of (min(maxMinions, floor(totalRamMb / minionRamMb)) for each turret)
```

Example: 3 turrets, each with `max-minions: 20` and `total-ram-mb: 16384`, for a gamemode with `minionRamMb: 1024`:

```
per turret: min(20, floor(16384 / 1024)) = min(20, 16) = 16
total: 3 × 16 = 48 concurrent matches
```

If `minionRamMb` is the bottleneck, increase `total-ram-mb` by adding more RAM to the machine. If `maxMinions` is the bottleneck, raise the cap or add another turret.

---

## Redis as the Bottleneck

All hub nodes share one Redis instance. For most Minecraft networks this is not a concern — the command volume is low. If you run a very large network and Redis becomes a bottleneck:

- Use Redis Cluster or Redis Sentinel for high availability
- Ensure Redis is on a low-latency internal network connection to all hub nodes
- Increase `pool-size` in config if hubs are waiting for connections

---

## Graceful Shutdowns

Before taking a hub node offline:

1. Stop sending players to it at the Velocity level (remove from `try` order in `velocity.toml`)
2. Wait for in-flight matchmaking cycles to complete (a few seconds)
3. Shut down the hub — existing minions continue running until they finish naturally; they are tracked in Redis and the next hub to come online will see them
