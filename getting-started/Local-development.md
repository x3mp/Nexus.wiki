Run a full Nexus network on a single machine using Docker for Redis and local Paper/Velocity instances.

## Docker Compose Setup

Create a `docker-compose.yml` in your dev folder:

```yaml
services:
    redis:
        image: redis:7
        ports:
            - "6379:6379"
        command: redis-server --loglevel warning
```

Start it:

```bash
docker compose up -d
```

Verify Redis is reachable:

```bash
redis-cli ping   # PONG
```

---

## Local Server Layout

```
dev/
├── velocity/
│   ├── velocity.jar
│   ├── plugins/
│   │   └── nexus-velocity-*.jar
│   └── velocity.toml
├── hub/
│   ├── paper.jar
│   └── plugins/
│       ├── nexus-hub-*.jar
│       └── my-game-plugin-*.jar
└── minion/
    ├── paper.jar
    └── plugins/
        └── my-minion-plugin-*.jar   (listens for GAME_START, sends GAME_END)
```

Use different ports for each server. A minimal Velocity `velocity.toml`:

```toml
bind = "0.0.0.0:25577"

[servers]
hub = "127.0.0.1:25565"
# minion servers are registered dynamically by Nexus — don't add them here

[forced-hosts]

[try]
# players start here
attempt-connection-order = ["hub"]
```

---

## nexus-hub config for local dev

```yaml
nexus:
    redis:
        host: "127.0.0.1"
        port: 6379

    turrets:
        - id: "local"
          host: "127.0.0.1"
          max-minions: 5
          total-ram-mb: 8192
          api-key: ""
          tags: ["all"]

    matchmaking:
        tick-interval-ms: 2000

    minion:
        boot-timeout-seconds: 60

    hub:
        return-server: "hub"
```

---

## No-Op Provisioner

During early development when you only want to test queue and matchmaking logic, register a provisioner that does nothing:

```java
NexusHubPlugin.getInstance().setTurretProvisioner(new TurretProvisioner() {
    @Override
    public Minion provision(String gameId, Turret turret, String mapName) {
        getLogger().info("[DEV] provision() called for " + gameId + " on " + turret.getTurretId());
        return null; // null = no minion created, no MINION_READY expected
    }

    @Override
    public void kill(String minionId) {
        getLogger().info("[DEV] kill() called for " + minionId);
    }
});
```

---

## Local Process Provisioner

When you want the full lifecycle — provisioning, `MINION_READY`, player transfer, `GAME_END` — spin up the local minion process from the provisioner:

```java
NexusHubPlugin.getInstance().setTurretProvisioner(new TurretProvisioner() {

    private static final int MINION_PORT = 25566;

    @Override
    public Minion provision(String gameId, Turret turret, String mapName) throws Exception {
        String minionId   = "local-" + gameId + "-" + System.currentTimeMillis();
        String serverName = "minion-" + minionId;

        ProcessBuilder pb = new ProcessBuilder(
            "java",
            "-DminionId=" + minionId,
            "-DserverName=" + serverName,
            "-Xmx1G",
            "-jar", "/dev/minion/paper.jar",
            "nogui"
        );
        pb.directory(new File("/dev/minion"));
        pb.redirectOutput(ProcessBuilder.Redirect.DISCARD);
        pb.redirectError(ProcessBuilder.Redirect.DISCARD);
        pb.start();

        return new Minion(
            minionId, gameId, turret.getTurretId(),
            serverName, "127.0.0.1", MINION_PORT,
            MinionState.BOOTING, mapName,
            System.currentTimeMillis(), 0
        );
    }

    @Override
    public void kill(String minionId) {
        // For local dev, manually stop the process or just let it time out
    }
});
```

On the minion Paper server, read the system properties in your plugin:

```java
String minionId   = System.getProperty("minionId");
String serverName = System.getProperty("serverName");
```

Then send `MINION_READY` once the server has fully loaded (e.g. in `onEnable` after a 1-tick delay):

```java
Bukkit.getScheduler().runTaskLater(this, () -> {
    MinionReadyPacket pkt = new MinionReadyPacket(minionId, serverName, "127.0.0.1", 25566);
    byte[] data = pkt.toJson().getBytes(StandardCharsets.UTF_8);
    Bukkit.getOnlinePlayers().stream().findFirst()
          .ifPresent(p -> p.sendPluginMessage(this, "nexus:main", data));
}, 20L);
```

---

## Force-Filling a Queue

Test matchmaking without real players by pushing fake `QueueEntry` records directly into Redis:

```bash
for i in 1 2 3 4; do
  redis-cli LPUSH nexus:queue:mygame \
    "{\"playerUUID\":\"00000000-0000-0000-0000-00000000000$i\",\"playerName\":\"Bot$i\",\"gameId\":\"mygame\",\"joinedAt\":0,\"priority\":0}"
done
```

The matchmaker will pick them up on the next tick.

---

## Watching Redis in Real Time

```bash
# Monitor all commands Redis receives
redis-cli MONITOR

# Watch specific key changes (requires keyspace notifications enabled)
redis-cli CONFIG SET notify-keyspace-events KEA
redis-cli PSUBSCRIBE '__keyevent@0__:*'

# Check queue length
redis-cli LLEN nexus:queue:mygame

# Check live minions
redis-cli SMEMBERS nexus:minions
```

---

## Common Local Dev Issues

| Symptom                             | Likely cause                                                   |
| ----------------------------------- | -------------------------------------------------------------- |
| Matchmaker never fires              | Turret not in Redis, status not `ONLINE`, or RAM check failing |
| Minion marked `DEAD` immediately    | `MINION_READY` not sent within `boot-timeout-seconds`          |
| Players not transferred to minion   | Velocity doesn't know the server — check `nexus:servers` hash  |
| `GAME_START` not received on minion | Minion plugin not registered on `nexus:main` incoming channel  |
| Redis connection refused            | Docker container not running, or wrong host/port in config     |
