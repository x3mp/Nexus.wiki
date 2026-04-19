# GameMeta Annotation

`@GameMeta` is a runtime annotation placed on your `NexusGame` implementation. Nexus reads it at registration time and uses it throughout the lifecycle of every match.

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface GameMeta {
    String id();
    String displayName();
    int minPlayers();
    int maxPlayers();
    int instanceTimeoutSeconds();
    String mapPool() default "default";
    boolean allowTeams() default false;
    int teamSize() default 1;
    boolean reuseMinion() default false;
    int minionRamMb() default 1024;
    int minionDiskMb() default 512;
}
```

---

## Field Reference

### `id`
**Required.**  
Unique identifier for this game. Used as the Redis key segment for the queue (`nexus:queue:{id}`), minion names, and locks.

- Must be unique across all registered games
- Lowercase, no spaces (e.g. `"bedwars"`, `"skywars"`, `"survival_games"`)
- Cannot be changed after deployment without migrating Redis data

```java
id = "bedwars"
```

---

### `displayName`
**Required.**  
Human-readable name shown in logs and admin commands. No technical constraints.

```java
displayName = "BedWars"
```

---

### `minPlayers`
**Required.**  
Minimum number of players in the queue before the matchmaker starts a match. The matchmaker will not provision a minion until this threshold is met.

With `fill-strategy: FILL_THEN_START`, the matchmaker waits until this many players are queued. With `TIMED_START`, a countdown begins when `minPlayers` is reached and can start early with `min-players-override`.

```java
minPlayers = 4
```

---

### `maxPlayers`
**Required.**  
Maximum players per minion. When the matchmaker dequeues players, it takes at most `maxPlayers` from the queue per provisioning cycle.

```java
maxPlayers = 8
```

---

### `instanceTimeoutSeconds`
**Required.**  
Nexus force-kills the minion after this many seconds, regardless of game state. Protects against stuck matches consuming a turret slot indefinitely.

Set conservatively — a match that runs long legitimately should not be killed. A typical BedWars match might last up to 15 minutes, so `900` is a safe upper bound.

```java
instanceTimeoutSeconds = 900
```

---

### `mapPool`
**Default:** `"default"`  
References a pool key in `config.yml nexus.map-pools`. If the key doesn't exist, Nexus falls back to `"default"`. If `"default"` is also missing, the minion is provisioned with an empty map name.

```java
mapPool = "bedwars-competitive"
```

See [Map Rotation](../for-server-operators/map-rotation.md) for pool configuration.

---

### `allowTeams`
**Default:** `false`  
Whether this game supports team play. Currently informational — Nexus does not implement team formation itself. Your game plugin handles teams.

```java
allowTeams = true
teamSize = 4   // 2 teams of 4 in a maxPlayers=8 game
```

---

### `teamSize`
**Default:** `1`  
Number of players per team. Only meaningful when `allowTeams = true`. Ignored otherwise.

---

### `reuseMinion`
**Default:** `false`  
If `true`, the minion is not retired after a match ends. It runs multiple sequential matches until it is explicitly killed or times out. Your game plugin is responsible for resetting all world and game state between matches.

Use this for lightweight gamemodes where the overhead of spinning up a new process per match is significant relative to the match duration.

```java
reuseMinion = true
```

---

### `minionRamMb`
**Default:** `1024`  
RAM in megabytes that each minion of this type requires. Used by the turret selector to check RAM headroom before choosing a turret:

```
eligible = turret.usedRamMb + minionRamMb <= turret.totalRamMb
```

Also passed to your `TurretProvisioner` via the `Minion` model, and available through `GameMeta` for use in your startup command template.

**Set this accurately.** Underestimating causes OOM crashes on turrets. Overestimating wastes capacity.

```java
minionRamMb = 2048  // 2 GB per match
```

---

### `minionDiskMb`
**Default:** `512`  
Disk space in megabytes for the minion's working directory. Passed to your `TurretProvisioner` as context. Nexus does not enforce this — your provisioner is responsible for checking disk availability if needed.

```java
minionDiskMb = 1024
```

---

## Full Example

```java
@GameMeta(
    id = "bedwars",
    displayName = "BedWars",
    minPlayers = 8,
    maxPlayers = 8,
    instanceTimeoutSeconds = 900,
    mapPool = "bedwars-maps",
    allowTeams = true,
    teamSize = 4,
    reuseMinion = false,
    minionRamMb = 2048,
    minionDiskMb = 1024
)
public class BedWarsGame implements NexusGame { ... }
```

---

## Reading GameMeta at Runtime

You can access the annotation for any registered game from the hub:

```java
GameMeta meta = NexusHubPlugin.getInstance().getGameRegistry().getMeta("bedwars");

int min   = meta.minPlayers();   // 8
int max   = meta.maxPlayers();   // 8
int ram   = meta.minionRamMb();  // 2048
String pool = meta.mapPool();    // "bedwars-maps"
```
