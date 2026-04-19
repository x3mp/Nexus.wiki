# Map Rotation

---

## How Map Pools Work

Maps are stored as template directories on each turret. When a minion is provisioned, the provisioner copies the chosen map template to a fresh working directory for that minion. The map name is selected by Nexus before provisioning based on the pool configured for that gamemode.

Each gamemode declares which pool it uses via `@GameMeta.mapPool`. If not specified, it uses `"default"`.

---

## Defining Map Pools

In `plugins/NexusHub/config.yml`:

```yaml
nexus:
  map-pools:
    default:
      rotation: RANDOM
      maps:
        - arena_colosseum
        - arena_ruins
        - arena_sunken

    competitive:
      rotation: ROUND_ROBIN
      maps:
        - ranked_mesa
        - ranked_islands
        - ranked_desert

    bedwars-vote:
      rotation: VOTE
      maps:
        - bw_islands
        - bw_fortress
        - bw_aquatica
```

---

## Rotation Strategies

### RANDOM
Selects a map at random from the pool each time a match starts. No memory of previous selections — the same map can appear multiple times in a row.

```yaml
rotation: RANDOM
```

Best for: casual gamemodes, large map pools.

---

### ROUND_ROBIN
Cycles through maps in order. The last used map is stored in Redis under `nexus:lastmap:{gameId}`. The next map is the one after it in the list; wraps around at the end.

```yaml
rotation: ROUND_ROBIN
```

Best for: ensuring every map sees play, competitive rotations.

To reset the rotation:
```bash
redis-cli DEL nexus:lastmap:bedwars
```

---

### VOTE
Before the minion boots, queued players are shown three randomly-chosen options from the pool and vote in chat. The map with the most votes is used. Tie is broken randomly.

```yaml
rotation: VOTE
```

> **Note:** VOTE rotation is a Phase 4 feature and is not yet implemented. Nexus will fall back to RANDOM if VOTE is configured.

---

## Referencing a Pool in Your Gamemode

```java
@GameMeta(
    id = "bedwars",
    displayName = "BedWars",
    minPlayers = 8,
    maxPlayers = 8,
    instanceTimeoutSeconds = 900,
    mapPool = "bedwars-vote"   // references the pool key in config.yml
)
public class BedWarsGame implements NexusGame { ... }
```

If the referenced pool key does not exist in config, Nexus falls back to `"default"`. If `"default"` is also missing, no map is selected and the provisioner receives an empty string.

---

## Map Template Layout on Turrets

Nexus passes the map name to your `TurretProvisioner.provision()` as the `mapName` parameter. What you do with it is up to your implementation. The typical convention:

```
/servers/templates/
├── arena_colosseum/
│   ├── world/
│   ├── plugins/
│   └── paper.jar
├── arena_ruins/
│   └── ...
```

Your provisioner copies the chosen template to a working directory:
```
/servers/minions/{minionId}/   ← fresh copy for each match
```

This ensures each match starts from a clean world state with no leftover data from previous matches.
