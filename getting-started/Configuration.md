## nexus-hub — config.yml

Generated at `plugins/NexusHub/config.yml` on first startup.

```yaml
nexus:
    # -----------------------------------------------------------------------
    # Redis connection
    # -----------------------------------------------------------------------
    redis:
        host: "127.0.0.1"
        port: 6379
        password: "" # leave empty if Redis has no auth
        pool-size: 10 # max simultaneous connections per hub node

    # -----------------------------------------------------------------------
    # Provisioner
    # Passed to your TurretProvisioner implementation as context.
    # Nexus itself reads server-name-prefix; the rest are available to your
    # provisioner via the config if you choose to use them.
    # -----------------------------------------------------------------------
    provisioner:
        server-name-prefix: "minion-"
        template-directory: "/servers/templates" # map templates on each turret
        working-directory: "/servers/minions" # where minion working dirs are created
        startup-command: "java -Xms{ramMb}M -Xmx{ramMb}M -jar paper.jar nogui"
        # {ramMb} is replaced at runtime with the gamemode's minionRamMb value

    # -----------------------------------------------------------------------
    # Turrets
    # Each entry is a host machine that can run minion processes.
    # Add more entries to scale horizontally — no code changes needed.
    # -----------------------------------------------------------------------
    turrets:
        - id: "turret-nl-1"
          host: "10.0.0.1"
          max-minions: 20 # hard cap on concurrent minions, regardless of RAM
          total-ram-mb: 16384 # total RAM (MB) available for minions on this machine
          api-key: "ptlc_..." # panel API key — used by your TurretProvisioner impl
          tags: ["all"] # labels used by TAG_AFFINITY turret selector (Phase 4)

        - id: "turret-nl-2"
          host: "10.0.0.2"
          max-minions: 20
          total-ram-mb: 16384
          api-key: "ptlc_..."
          tags: ["all"]

    # -----------------------------------------------------------------------
    # Turret Selector
    # Determines which turret receives the next minion.
    # -----------------------------------------------------------------------
    turret-selector:
        strategy: LEAST_LOADED # LEAST_LOADED | ROUND_ROBIN | RANDOM
        tag-affinity: # only used when strategy is TAG_AFFINITY (not yet implemented)
            default: "all"

    # -----------------------------------------------------------------------
    # Matchmaking
    # -----------------------------------------------------------------------
    matchmaking:
        tick-interval-ms: 2000 # how often the matchmaker checks queues
        queue-timeout-seconds: 120 # remove player from queue after this long
        fill-strategy: FILL_THEN_START # FILL_THEN_START | TIMED_START
        timed-start:
            wait-seconds: 30 # countdown before forcing a start with fewer players
            min-players-override: 4 # minimum required during the countdown

    # -----------------------------------------------------------------------
    # Minion limits
    # -----------------------------------------------------------------------
    minion:
        max-concurrent-total: 100 # hard cap across ALL turrets combined
        boot-timeout-seconds: 45 # declare minion DEAD if MINION_READY not received in time
        heartbeat-timeout-seconds: 30 # declare turret OFFLINE if no heartbeat received

    # -----------------------------------------------------------------------
    # Hub
    # -----------------------------------------------------------------------
    hub:
        return-server: "hub" # Velocity server name players return to after a game
        managed-games: [] # empty = this hub matchmakes for ALL registered games
            # set to a list of game IDs to scope this hub to a subset
            # example: ["bedwars"] for a single-gamemode hub

    # -----------------------------------------------------------------------
    # Map pools
    # Each pool is referenced by name in a gamemode's @GameMeta.mapPool field.
    # -----------------------------------------------------------------------
    map-pools:
        default:
            rotation: RANDOM # RANDOM | ROUND_ROBIN | VOTE
            maps:
                - arena_colosseum
                - arena_ruins
                - arena_sunken
        competitive:
            rotation: ROUND_ROBIN
            maps:
                - ranked_mesa
                - ranked_islands
```

---

## Configuration Field Reference

### redis

| Field       | Default     | Description                                     |
| ----------- | ----------- | ----------------------------------------------- |
| `host`      | `127.0.0.1` | Redis hostname or IP                            |
| `port`      | `6379`      | Redis port                                      |
| `password`  | `""`        | Redis password; leave empty if unused           |
| `pool-size` | `10`        | Max simultaneous Jedis connections per hub node |

### turrets[]

| Field          | Required | Description                                                                  |
| -------------- | -------- | ---------------------------------------------------------------------------- |
| `id`           | yes      | Unique identifier. Used as the Redis key segment.                            |
| `host`         | yes      | IP address or hostname of the turret machine                                 |
| `max-minions`  | yes      | Hard cap on concurrent minions regardless of available RAM                   |
| `total-ram-mb` | yes      | Total RAM (MB) available for minions. Nexus tracks `usedRamMb` against this. |
| `api-key`      | no       | Passed to your `TurretProvisioner` implementation                            |
| `tags`         | no       | Labels for tag-affinity turret selection                                     |

### turret-selector

| Strategy       | Behaviour                                             |
| -------------- | ----------------------------------------------------- |
| `LEAST_LOADED` | Picks the turret with the most remaining minion slots |
| `ROUND_ROBIN`  | Cycles through eligible turrets in order              |
| `RANDOM`       | Picks a random eligible turret                        |

All strategies skip turrets that are `DRAINING` or `OFFLINE`, full (`currentMinions >= maxMinions`), or lack RAM headroom (`usedRamMb + minionRamMb > totalRamMb`).

### matchmaking

| Field                   | Default           | Description                                                                              |
| ----------------------- | ----------------- | ---------------------------------------------------------------------------------------- |
| `tick-interval-ms`      | `2000`            | How often the matchmaker runs (milliseconds)                                             |
| `queue-timeout-seconds` | `120`             | Max time a player spends in queue before being removed                                   |
| `fill-strategy`         | `FILL_THEN_START` | `FILL_THEN_START`: wait for `maxPlayers`. `TIMED_START`: start countdown at `minPlayers` |

### minion

| Field                       | Default | Description                                                          |
| --------------------------- | ------- | -------------------------------------------------------------------- |
| `max-concurrent-total`      | `100`   | Hard cap on total live minions across all turrets                    |
| `boot-timeout-seconds`      | `45`    | How long to wait for `MINION_READY` before declaring the minion dead |
| `heartbeat-timeout-seconds` | `30`    | How long before a silent turret is marked `OFFLINE`                  |

### hub

| Field           | Default | Description                                                                 |
| --------------- | ------- | --------------------------------------------------------------------------- |
| `return-server` | `"hub"` | Velocity server name players are sent to after a match ends                 |
| `managed-games` | `[]`    | Game IDs this hub matchmakes for. Empty list = manage all registered games. |

---

## nexus-velocity — config.yml

Generated at `plugins/nexus-velocity/config.yml` on first startup.

```yaml
nexus:
    redis:
        host: "127.0.0.1" # must match nexus-hub's Redis host
        port: 6379
        password: ""
    hub-servers:
        - "hub-1" # Velocity server names of your hub nodes
        - "hub-2"
```

The `hub-servers` list is informational for now — Velocity discovers minion servers dynamically via Redis pub/sub. It does not need to be configured with minion server entries; those are registered and unregistered automatically.
