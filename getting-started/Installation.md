## Requirements

| Requirement | Version           |
| ----------- | ----------------- |
| Java        | 21+               |
| Paper       | 1.21.x            |
| Velocity    | 3.x               |
| Redis       | 6.x+              |
| Maven       | 3.9+ (build only) |

---

## Option A: Download Release JARs (recommended)

Download the latest pre-built JARs from the [Releases page](../../releases):

| JAR                    | Destination                  |
| ---------------------- | ---------------------------- |
| `nexus-hub-*.jar`      | Hub server `plugins/` folder |
| `nexus-velocity-*.jar` | Velocity `plugins/` folder   |

Then skip to [step 2](#2-install-redis).

---

## Option B: Build from Source

For developers who want to modify Nexus or depend on `nexus-api` in their own plugins.

Clone the repository and build all modules:

```bash
git clone <repo-url>
cd nexus
mvn clean install -DskipTests
```

This produces two JARs:

| JAR                                                       | Destination                  |
| --------------------------------------------------------- | ---------------------------- |
| `nexus-hub/target/nexus-hub-1.0.0-SNAPSHOT.jar`           | Hub server `plugins/` folder |
| `nexus-velocity/target/nexus-velocity-1.0.0-SNAPSHOT.jar` | Velocity `plugins/` folder   |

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
