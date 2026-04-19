# Configuration

---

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
    password: ""          # leave empty if Redis has no auth
    pool-size: 10         # max simultaneous connections per hub node

  # -----------------------------------------------------------------------
  # Provisioner
  # Passed to your TurretProvisioner implementation as context.
  # Nexus itself reads server-name-prefix; the rest are available to your
  # provisioner via the config if you choose to use them.
  # -----------------------------------------------------------------------
  provisioner:
    server-name-prefix: "minion-"
    template-directory: "/servers/templates"   # map templates on each turret
    working-directory: "/servers/minions"      # where minion working dirs are created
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
      max-minions: 20          # hard cap on concurrent minions, regardless of RAM
      total-ram-mb: 16384      # total RAM (MB) available for minions on this machine
      api-key: "ptlc_..."      # panel API key — used by your TurretProvisioner impl
      tags: ["all"]            # labels used by TAG_AFFINITY turret selector (Phase 4)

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
    strategy: LEAST_LOADED     # LEAST_LOADED | ROUND_ROBIN | RANDOM
    tag-affinity:              # only used when strategy is TAG_AFFINITY (not yet implemented)
      default: "all"

  # -----------------------------------------------------------------------
  # Matchmaking
  # -----------------------------------------------------------------------
  matchmaking:
    tick-interval-ms: 2000             # how often the matchmaker checks queues
    queue-timeout-seconds: 120         # remove player from queue after this long
    fill-strategy: FILL_THEN_START     # FILL_THEN_START | TIMED_START
    timed-start:
      wait-seconds: 30                 # countdown before forcing a start with fewer players
      min-players-override: 4          # minimum required during the countdown

  # -----------------------------------------------------------------------
  # Minion limits
  # -----------------------------------------------------------------------
  minion:
    max-concurrent-total: 100          # hard cap across ALL turrets combined
    boot-timeout-seconds: 45           # declare minion DEAD if MINION_READY not received in time
    heartbeat-timeout-seconds: 30      # declare turret OFFLINE if no heartbeat received

  # -----------------------------------------------------------------------
  # Hub
  # -----------------------------------------------------------------------
  hub:
    return-server: "hub"               # Velocity server name players return to after a game
    managed-games: []                  # empty = this hub matchmakes for ALL registered games
                                       # set to a list of game IDs to scope this hub to a subset
                                       # example: ["bedwars"] for a single-gamemode hub

  # -----------------------------------------------------------------------
  # Map pools
  # Each pool is referenced by name in a gamemode's @GameMeta.mapPool field.
  # -----------------------------------------------------------------------
  map-pools:
    default:
      rotation: RANDOM                 # RANDOM | ROUND_ROBIN | VOTE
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

| Field | Default | Description |
|-------|---------|-------------|
| `host` | `127.0.0.1` | Redis hostname or IP |
| `port` | `6379` | Redis port |
| `password` | `""` | Redis password; leave empty if unused |
| `pool-size` | `10` | Max simultaneous Jedis connections per hub node |

### turrets[]

| Field | Required | Description |
|-------|----------|-------------|
| `id` | yes | Unique identifier. Used as the Redis key segment. |
| `host` | yes | IP address or hostname of the turret machine |
| `max-minions` | yes | Hard cap on concurrent minions regardless of available RAM |
| `total-ram-mb` | yes | Total RAM (MB) available for minions. Nexus tracks `usedRamMb` against this. |
| `api-key` | no | Passed to your `TurretProvisioner` implementation |
| `tags` | no | Labels for tag-affinity turret selection |

### turret-selector

| Strategy | Behaviour |
|----------|-----------|
| `LEAST_LOADED` | Picks the turret with the most remaining minion slots |
| `ROUND_ROBIN` | Cycles through eligible turrets in order |
| `RANDOM` | Picks a random eligible turret |

All strategies skip turrets that are `DRAINING` or `OFFLINE`, full (`currentMinions >= maxMinions`), or lack RAM headroom (`usedRamMb + minionRamMb > totalRamMb`).

### matchmaking

| Field | Default | Description |
|-------|---------|-------------|
| `tick-interval-ms` | `2000` | How often the matchmaker runs (milliseconds) |
| `queue-timeout-seconds` | `120` | Max time a player spends in queue before being removed |
| `fill-strategy` | `FILL_THEN_START` | `FILL_THEN_START`: wait for `maxPlayers`. `TIMED_START`: start countdown at `minPlayers` |

### minion

| Field | Default | Description |
|-------|---------|-------------|
| `max-concurrent-total` | `100` | Hard cap on total live minions across all turrets |
| `boot-timeout-seconds` | `45` | How long to wait for `MINION_READY` before declaring the minion dead |
| `heartbeat-timeout-seconds` | `30` | How long before a silent turret is marked `OFFLINE` |

### hub

| Field | Default | Description |
|-------|---------|-------------|
| `return-server` | `"hub"` | Velocity server name players are sent to after a match ends |
| `managed-games` | `[]` | Game IDs this hub matchmakes for. Empty list = manage all registered games. |

---

## nexus-velocity — config.yml

Generated at `plugins/nexus-velocity/config.yml` on first startup.

```yaml
nexus:
  redis:
    host: "127.0.0.1"   # must match nexus-hub's Redis host
    port: 6379
    password: ""
  hub-servers:
    - "hub-1"           # Velocity server names of your hub nodes
    - "hub-2"
```

The `hub-servers` list is informational for now — Velocity discovers minion servers dynamically via Redis pub/sub. It does not need to be configured with minion server entries; those are registered and unregistered automatically.

# Installation

---

## Requirements

| Requirement | Version |
|-------------|---------|
| Java | 21+ |
| Paper | 1.21.x |
| Velocity | 3.x |
| Redis | 6.x+ |
| Maven | 3.9+ (build only) |

---

## 1. Build Nexus

Clone the repository and build all modules:

```bash
git clone <repo-url>
cd nexus
mvn clean install -DskipTests
```

This produces two JARs:

| JAR | Destination |
|-----|-------------|
| `nexus-hub/target/nexus-hub-1.0.0-SNAPSHOT.jar` | Hub server `plugins/` folder |
| `nexus-velocity/target/nexus-velocity-1.0.0-SNAPSHOT.jar` | Velocity `plugins/` folder |

`nexus-api` is installed to your local Maven repository (`~/.m2`) so game plugins can depend on it.

---

## 2. Install Redis

Nexus requires a running Redis instance reachable by all hub servers and the Velocity proxy.

**Docker (quickest):**
```bash
docker run -d --name nexus-redis -p 6379:6379 redis:7
```

**Existing Redis:** make sure all Nexus components point to the same host and port. See [Configuration](configuration.md).

---

## 3. Install nexus-hub

1. Drop `nexus-hub-*.jar` into your hub Paper server's `plugins/` folder.
2. Start the server once to generate `plugins/NexusHub/config.yml`.
3. Stop the server and edit the config — at minimum set your Redis host and add at least one turret. See [Configuration](configuration.md).
4. Start the server again.

On startup you should see:
```
[NexusHub] Loaded turret: turret-nl-1 (10.0.0.1)
[NexusHub] NexusHub enabled.
```

---

## 4. Install nexus-velocity

1. Drop `nexus-velocity-*.jar` into Velocity's `plugins/` folder.
2. Start Velocity once to generate `plugins/nexus-velocity/config.yml`.
3. Stop Velocity and set the Redis host to match your hub config.
4. Start Velocity again.

On startup you should see:
```
[NexusVelocity] VelocityRedisListener started on channel nexus:velocity
[NexusVelocity] NexusVelocity enabled.
```

---

## 5. Register a Provisioner

Nexus ships no concrete `TurretProvisioner`. You must register one before matches can start. In your hub-side plugin's `onEnable`:

```java
NexusHubPlugin.getInstance().setTurretProvisioner(new MyProvisioner());
```

For a local development stub see [Local Development](local-development.md). For a full implementation see [TurretProvisioner](../for-developers/turret-provisioner.md).

---

## 6. Register a Game

In your game plugin's `onEnable` (must load after `NexusHub`):

```java
NexusHubPlugin.getInstance().registerGame(new MyGame());
```

Declare the dependency in `plugin.yml`:
```yaml
depend: [NexusHub]
```

Players can now queue with `/nexus join <gameId>`.

---

## 7. Verify

With everything running, check Redis to confirm the turret registered:

```bash
redis-cli SMEMBERS nexus:turrets
redis-cli HGETALL nexus:turret:turret-nl-1
```

In-game, run `/nexus status` to see turret count and live minion count.

