# Creating Maps

Maps in Nexus are server templates — a pre-built directory containing a Paper server, world files, and any game-specific configuration. When a match starts, your `TurretProvisioner` copies the template to a fresh working directory and boots it as a new minion process.

Nexus itself only tracks the map name as a string. Everything else — how templates are stored, copied, and loaded — is your provisioner's responsibility.

---

## How Map Selection Works

1. A game's `@GameMeta.mapPool` references a pool key in `config.yml`
2. When a match is ready, Nexus picks a map name from that pool according to the configured rotation strategy (`RANDOM`, `ROUND_ROBIN`, or `VOTE`)
3. The selected map name is passed to `TurretProvisioner.provision(gameId, turret, mapName)`
4. Your provisioner copies `{templateDirectory}/{mapName}` to a new working directory and starts the server
5. The map name is also included in `GAME_START` so the minion plugin knows which map was loaded

```
Queue full → map selected → provision(gameId, turret, "arena_ruins") → minion boots → GAME_START { mapName: "arena_ruins" }
```

---

## Registering a Map Pool

In `config.yml` on each hub node:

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
```

Reference the pool from your game:

```java
@GameMeta(
    id = "mygame",
    displayName = "My Game",
    minPlayers = 4,
    maxPlayers = 8,
    instanceTimeoutSeconds = 600,
    mapPool = "competitive",   // references the pool key above
    minionRamMb = 1024
)
public class MyGame implements NexusGame { ... }
```

If `mapPool` is omitted or the key doesn't exist, Nexus falls back to `"default"`. If `"default"` is also absent, the map name passed to your provisioner will be an empty string.

---

## Template Directory Layout

Your `TurretProvisioner` reads `config.getTemplateDirectory()` to locate map templates. The expected layout is one subdirectory per map, named exactly as it appears in the pool:

```
/servers/templates/
├── arena_colosseum/
│   ├── paper.jar
│   ├── paper.yml
│   ├── spigot.yml
│   ├── server.properties
│   ├── plugins/
│   │   └── MyMinionPlugin.jar
│   └── world/
│       └── ...
├── arena_ruins/
│   └── ...
└── arena_sunken/
    └── ...
```

The provisioner copies the matching subdirectory to a fresh working directory per match:

```java
@Override
public Minion provision(String gameId, Turret turret, String mapName) throws Exception {
    String minionId  = "minion-" + gameId + "-" + System.currentTimeMillis();
    String template  = config.getTemplateDirectory() + "/" + mapName;
    String workDir   = config.getWorkingDirectory()  + "/" + minionId;

    sshExec(turret.getHost(), "cp -r " + template + " " + workDir);
    sshExec(turret.getHost(),
        "nohup java -DminionId=" + minionId
        + " -DserverName=" + minionId
        + " -Xms" + gameRegistry.getMeta(gameId).minionRamMb() + "M"
        + " -Xmx" + gameRegistry.getMeta(gameId).minionRamMb() + "M"
        + " -jar " + workDir + "/paper.jar nogui"
        + " > " + workDir + "/log.txt 2>&1 &");

    return new Minion(minionId, gameId, turret.getTurretId(),
            minionId, turret.getHost(), port,
            MinionState.BOOTING, mapName, System.currentTimeMillis(), 0);
}
```

---

## Reading the Map Name on the Minion

The hub sends `GAME_START` after `MINION_READY` is received. The packet includes the map name:

```java
if (type == PacketType.GAME_START) {
    GameStartPacket pkt = NexusPacket.fromJson(json, GameStartPacket.class);
    String mapName = pkt.getMapName();
    startMatch(pkt.getPlayerUUIDs(), mapName);
}
```

Use the map name to load game-specific configuration, set the world border, configure spawn points, or anything else that differs between maps.

---

## Rotation Strategies

| Strategy | Behaviour |
|----------|-----------|
| `RANDOM` | Picks a map at random from the pool each match. No memory between matches. |
| `ROUND_ROBIN` | Cycles through the pool in order. Tracks the last-used map in Redis (`nexus:lastmap:{gameId}`). |
| `VOTE` | Reserved for future use. Currently falls back to `RANDOM`. |

Configure per pool:

```yaml
map-pools:
  default:
    rotation: ROUND_ROBIN
    maps:
      - arena_colosseum
      - arena_ruins
      - arena_sunken
```

---

## Keeping Templates Up to Date

Templates live on each turret independently. When you update a map:

1. Build or copy the updated world/files locally
2. Sync to every turret's template directory:
   ```bash
   rsync -av --delete arena_ruins/ turret-nl-1:/servers/templates/arena_ruins/
   rsync -av --delete arena_ruins/ turret-nl-2:/servers/templates/arena_ruins/
   ```
3. No hub restart required — the new template is used on the next match provision

**Do not modify a template while a match is running from a copy of it.** The running minion works from its own copy in the working directory; modifying the template mid-match won't affect live servers, but it's good practice to wait until no in-flight copies are in progress.

---

## Adding a New Map

1. Build the world on a local Paper server and verify it works
2. Create a template directory with the map name (e.g. `arena_volcano/`)
3. Include `paper.jar`, all config files, and your minion plugin JAR
4. Copy the template to every turret's template directory
5. Add the map name to the relevant pool in `config.yml` on every hub node:
   ```yaml
   map-pools:
     default:
       maps:
         - arena_colosseum
         - arena_ruins
         - arena_sunken
         - arena_volcano   # new
   ```
6. Restart the hub (or wait for the next config reload)

The map will be eligible for selection on the next matchmaking cycle.

---

## Removing a Map

1. Remove the map name from the pool in `config.yml` on all hub nodes
2. Restart or reload the hub — Nexus will no longer select the removed map
3. Delete the template directory from turrets once no matches are running on it

Removing a map that a currently-running minion was provisioned with has no effect — the minion already has its own working-directory copy.