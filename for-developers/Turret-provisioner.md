# TurretProvisioner

---

## The Interface

```java
public interface TurretProvisioner {
    Minion provision(String gameId, Turret turret, String mapName) throws Exception;
    void kill(String minionId) throws Exception;
}
```

Nexus core ships no implementation. You supply one based on how your infrastructure runs server processes. Common approaches: SSH commands, a panel API (e.g. Pterodactyl), Docker, or simply `ProcessBuilder` for local development.

---

## Registering

Register before the hub starts processing queues. The right place is a plugin that declares `NexusHub` as a dependency:

```java
@Override
public void onEnable() {
    NexusHubPlugin.getInstance().setTurretProvisioner(new MyProvisioner());
}
```

If no provisioner is registered, the hub logs a warning and `provision()` is a no-op — no minion will be created.

---

## Implementing provision()

Nexus calls this when a match is ready to start. The turret has already been validated as eligible (free slot, enough RAM).

**Your implementation must:**
1. Start a Paper server process on the turret
2. Return a `Minion` object with the identifying fields filled in
3. Set the state to `MinionState.BOOTING`

**After you return**, Nexus:
- Registers the minion in Redis
- Increments turret load counters
- Arms the boot timeout watchdog

The minion process must then send `MINION_READY` within `boot-timeout-seconds` (default 45s).

```java
@Override
public Minion provision(String gameId, Turret turret, String mapName) throws Exception {
    String minionId   = "minion-" + gameId + "-" + System.currentTimeMillis();
    String serverName = "minion-" + minionId;
    int port          = portAllocator.next(turret.getTurretId());

    // Example: SSH to the turret and start a Paper process
    String workDir = config.getWorkingDirectory() + "/" + minionId;
    String template = config.getTemplateDirectory() + "/" + mapName;

    sshExec(turret.getHost(), "cp -r " + template + " " + workDir);
    sshExec(turret.getHost(),
        "nohup java -DminionId=" + minionId
        + " -DserverName=" + serverName
        + " -Xms" + gameRegistry.getMeta(gameId).minionRamMb() + "M"
        + " -Xmx" + gameRegistry.getMeta(gameId).minionRamMb() + "M"
        + " -jar " + workDir + "/paper.jar nogui"
        + " > " + workDir + "/log.txt 2>&1 &");

    return new Minion(
        minionId,
        gameId,
        turret.getTurretId(),
        serverName,
        turret.getHost(),
        port,
        MinionState.BOOTING,
        mapName,
        System.currentTimeMillis(),
        0
    );
}
```

### What to return

| Field | Required | Description |
|-------|----------|-------------|
| `minionId` | yes | Unique ID — the minion must send this back in `MINION_READY` |
| `gameId` | yes | Pass through from the `provision` parameter |
| `turretId` | yes | Pass through from `turret.getTurretId()` |
| `serverName` | yes | The name to register with Velocity |
| `host` | yes | IP/hostname Velocity uses to connect to the minion |
| `port` | yes | Port the minion process listens on |
| `state` | yes | Must be `MinionState.BOOTING` |
| `mapName` | yes | Pass through from the `provision` parameter |
| `startedAt` | yes | `System.currentTimeMillis()` |
| `playerCount` | yes | `0` — no players yet |

Returning `null` is valid: it skips minion creation entirely (no MINION_READY is expected, no slot is held). Use this in stubs only.

---

## Implementing kill()

Called when Nexus needs to stop a minion. This happens when:
- The game ends naturally (after `onMinionEnd` returns)
- The boot timeout fires
- An admin runs `/nexus admin kill <minionId>`
- `instanceTimeoutSeconds` is exceeded

**Nexus decrements turret load and removes the minion from Redis regardless of whether `kill()` throws.** If your kill command fails, log it — but the slot is freed either way.

```java
@Override
public void kill(String minionId) throws Exception {
    String workDir = config.getWorkingDirectory() + "/" + minionId;

    // Stop the process and clean up
    sshExec(turretHost(minionId),
        "kill $(cat " + workDir + "/pid.txt) 2>/dev/null; rm -rf " + workDir);
}
```

---

## Turret Model

The `Turret` passed to `provision` is a live Redis snapshot:

| Field | Description |
|-------|-------------|
| `turretId` | Unique identifier |
| `host` | IP/hostname |
| `maxMinions` | Hard cap |
| `currentMinions` | Currently running (already accounts for this minion being provisioned) |
| `totalRamMb` | Total RAM available |
| `usedRamMb` | RAM currently allocated |
| `status` | `ONLINE` at this point (selector already validated) |
| `tags` | Operator labels |

You do not need to check capacity — the selector already did. Use `turret.getHost()` to know where to start the process.

---

## Port Allocation

Nexus does not manage port allocation. Your provisioner must track which ports are in use on each turret. A simple approach:

```java
// Track next available port per turret
private final Map<String, AtomicInteger> portCounters = new ConcurrentHashMap<>();

private int nextPort(String turretId) {
    return portCounters
        .computeIfAbsent(turretId, k -> new AtomicInteger(25570))
        .getAndIncrement();
}
```

For production, store the allocated ports in Redis so they survive a hub restart:

```bash
redis-cli INCR nexus:ports:turret-nl-1
```

---

## Pterodactyl / Panel Example Sketch

If your turrets are managed by Pterodactyl:

```java
@Override
public Minion provision(String gameId, Turret turret, String mapName) throws Exception {
    // Call the Pterodactyl API to create a new server
    PterodactylServer server = panelClient.createServer(
        turret.getApiKey(),
        new ServerSpec()
            .name("minion-" + gameId + "-" + System.currentTimeMillis())
            .egg(PAPER_EGG_ID)
            .memory(gameRegistry.getMeta(gameId).minionRamMb())
            .disk(gameRegistry.getMeta(gameId).minionDiskMb())
            .startupVariable("MINION_ID", minionId)
    );

    panelClient.startServer(turret.getApiKey(), server.getId());

    return new Minion(minionId, gameId, turret.getTurretId(),
            server.getName(), turret.getHost(), server.getPort(),
            MinionState.BOOTING, mapName, System.currentTimeMillis(), 0);
}

@Override
public void kill(String minionId) throws Exception {
    panelClient.deleteServer(lookupApiKey(minionId), lookupServerId(minionId));
}
```

---

## Local Development Stub

```java
NexusHubPlugin.getInstance().setTurretProvisioner(new TurretProvisioner() {

    @Override
    public Minion provision(String gameId, Turret turret, String mapName) {
        plugin.getLogger().info("[DEV] provision() — " + gameId + " on " + turret.getTurretId());
        return null; // skip boot cycle entirely
    }

    @Override
    public void kill(String minionId) {
        plugin.getLogger().info("[DEV] kill() — " + minionId);
    }
});
```

See [Local Development](../getting-started/local-development.md) for a more complete local setup that exercises the full boot flow.
