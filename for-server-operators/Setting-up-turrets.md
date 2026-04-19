# Setting Up Turrets

---

## What a Turret Is

A turret is any machine capable of running Paper server processes. It can be a dedicated physical server, a VPS, or a local machine during development. Nexus tracks turret load in Redis and routes new minions to whichever turret has capacity.

---

## Registering a Turret

Add an entry to `nexus.turrets` in `plugins/NexusHub/config.yml`:

```yaml
nexus:
  turrets:
    - id: "turret-nl-1"
      host: "10.0.0.1"
      max-minions: 20
      total-ram-mb: 16384
      api-key: "ptlc_your_key_here"
      tags: ["all"]
```

Restart the hub (or run `/nexus admin reload` if implemented). The turret will appear in Redis and become eligible for provisioning immediately.

Verify:
```bash
redis-cli SMEMBERS nexus:turrets
redis-cli HGETALL nexus:turret:turret-nl-1
```

### Field Notes

**`max-minions`** — Hard cap regardless of RAM. If your machine has 32 GB RAM and each minion uses 1 GB, you might set `max-minions: 28` to leave headroom for the OS and other processes.

**`total-ram-mb`** — Nexus tracks `usedRamMb` in Redis and will not provision a new minion if `usedRamMb + minionRamMb > totalRamMb`. Set this to the RAM actually available for minions, not the total machine RAM.

**`tags`** — Operator-defined labels. Currently used by the TAG_AFFINITY selector strategy (not yet available). Use `["all"]` as a safe default.

---

## Admin Commands

All admin commands require the `nexus.admin` permission (default: op).

| Command | Description |
|---------|-------------|
| `/nexus admin turrets` | Show all turrets: status, minion load, RAM usage, last heartbeat |
| `/nexus admin drain <id>` | Set turret to DRAINING — no new minions, existing ones finish |
| `/nexus admin undrain <id>` | Bring a DRAINING turret back to ONLINE |
| `/nexus admin kill <minionId>` | Force-kill a specific minion immediately |
| `/nexus admin list` | List all live minions with state, turret, and player count |

---

## Maintenance Without Killing Games

Use drain to take a turret offline gracefully:

```
/nexus admin drain turret-nl-1
```

The turret stops receiving new minions but all running matches finish normally. Monitor with `/nexus admin turrets` until `currentMinions` reaches 0, then safely bring down the machine.

To bring it back:
```
/nexus admin undrain turret-nl-1
```

---

## Heartbeat Agent

Each turret must run a lightweight agent process that sends a `TURRET_HEARTBEAT` packet to the hub every 10 seconds. If no heartbeat arrives within `heartbeat-timeout-seconds` (default 30s), Nexus marks the turret `OFFLINE` and stops routing to it.

The agent is **not included in Nexus core**. It must send a `TURRET_HEARTBEAT` packet via Bukkit plugin messaging on channel `nexus:main` to any hub-connected player:

```json
{
  "type": "TURRET_HEARTBEAT",
  "turretId": "turret-nl-1",
  "currentMinions": 4,
  "cpuPercent": 34.2,
  "memPercent": 61.0
}
```

A simple implementation could be a tiny Paper plugin running on a minion server, or a standalone process on the turret machine that connects to the hub via RCON or plugin messaging.

---

## PlaceholderAPI Placeholders

Install PlaceholderAPI on your hub server to use these in scoreboards, holograms, or chat:

| Placeholder | Returns |
|-------------|---------|
| `%nexus_turrets_online%` | Number of ONLINE turrets |
| `%nexus_turrets_capacity%` | Total `maxMinions` across all ONLINE turrets |
| `%nexus_turrets_used%` | Total running minions across all turrets |
| `%nexus_queue_size_<gameId>%` | Players currently queued for a game |
| `%nexus_minions_<gameId>%` | Live minion count for a game |
| `%nexus_position_<gameId>%` | Requesting player's queue position (0 = not queued) |

Nexus registers the PAPI expansion automatically if PlaceholderAPI is detected on startup.
