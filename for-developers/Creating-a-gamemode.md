# Creating a Gamemode

End-to-end walkthrough: from a blank Maven project to a working game registered with Nexus.

---

## 1. Create the Maven Project

```xml
<!-- pom.xml -->
<project>
    <groupId>com.example</groupId>
    <artifactId>my-game</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <properties>
        <java.version>21</java.version>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
    </properties>

    <repositories>
        <repository>
            <id>papermc</id>
            <url>https://repo.papermc.io/repository/maven-public/</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>dev.nexus</groupId>
            <artifactId>nexus-api</artifactId>
            <version>1.0.0-SNAPSHOT</version>
            <scope>provided</scope>
        </dependency>
        <dependency>
            <groupId>io.papermc.paper</groupId>
            <artifactId>paper-api</artifactId>
            <version>1.21.11-R0.1-SNAPSHOT</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
</project>
```

`nexus-api` must be in your local Maven repository. Run `mvn install` in the Nexus root once if you haven't already.

---

## 2. plugin.yml

```yaml
name: MyGame
main: com.example.MyGamePlugin
version: 1.0.0
api-version: '1.21'
depend: [NexusHub]      # ensures MyGame loads after NexusHub
```

---

## 3. Implement NexusGame

```java
package com.example;

import dev.nexus.api.game.GameEndResult;
import dev.nexus.api.game.GameMeta;
import dev.nexus.api.game.NexusGame;
import dev.nexus.api.minion.Minion;

import java.util.List;
import java.util.UUID;

@GameMeta(
    id = "mygame",
    displayName = "My Game",
    minPlayers = 4,
    maxPlayers = 8,
    instanceTimeoutSeconds = 600,
    minionRamMb = 1024
)
public class MyGame implements NexusGame {

    @Override
    public void onMinionStart(Minion minion, List<UUID> players) {
        // Runs on the hub when players have been transferred to the minion.
        // Use this to record which players are in which minion, initialise
        // per-match data structures, etc.
        //
        // To trigger logic on the minion server itself, listen for GAME_START
        // on the minion side (see step 5).
    }

    @Override
    public void onMinionEnd(Minion minion, GameEndResult result) {
        // Runs on the hub when the minion sends GAME_END.
        // Persist stats, award rewards, log the result here.
        UUID winner = result.getWinnerUUID();
        String stats = result.getStatsJson();
    }

    @Override
    public boolean canJoinMidGame() {
        return false;
    }
}
```

---

## 4. Register the Game on Enable

```java
package com.example;

import dev.nexus.hub.NexusHubPlugin;
import org.bukkit.plugin.java.JavaPlugin;

public class MyGamePlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        NexusHubPlugin nexus = NexusHubPlugin.getInstance();
        if (nexus == null) {
            getLogger().severe("NexusHub not found — disabling.");
            getServer().getPluginManager().disablePlugin(this);
            return;
        }
        nexus.registerGame(new MyGame());
        getLogger().info("MyGame registered with Nexus.");
    }

    @Override
    public void onDisable() {
        // No explicit unregistration needed — hub restart clears the registry
    }
}
```

---

## 5. Handle GAME_START on the Minion Server

Your minion server needs a separate (usually much smaller) plugin that listens for `GAME_START` and drives the actual game logic. This plugin does not need `NexusHub` as a dependency — only `nexus-api`.

```java
public class MyMinionPlugin extends JavaPlugin
        implements PluginMessageListener {

    private String minionId;

    @Override
    public void onEnable() {
        minionId = System.getProperty("minionId");

        getServer().getMessenger().registerIncomingPluginChannel(this, "nexus:main", this);
        getServer().getMessenger().registerOutgoingPluginChannel(this, "nexus:main");

        // Send MINION_READY after a short delay to let the server fully start
        Bukkit.getScheduler().runTaskLater(this, this::sendReady, 40L);
    }

    private void sendReady() {
        String serverName = System.getProperty("serverName", minionId);
        String host = getServer().getIp().isEmpty() ? "127.0.0.1" : getServer().getIp();
        int port = getServer().getPort();

        MinionReadyPacket pkt = new MinionReadyPacket(minionId, serverName, host, port);
        byte[] data = pkt.toJson().getBytes(StandardCharsets.UTF_8);

        Bukkit.getOnlinePlayers().stream().findFirst()
              .ifPresent(p -> p.sendPluginMessage(this, "nexus:main", data));
    }

    @Override
    public void onPluginMessageReceived(String channel, Player player, byte[] message) {
        String json = new String(message, StandardCharsets.UTF_8);
        PacketType type = NexusPacket.typeOf(json);

        if (type == PacketType.GAME_START) {
            GameStartPacket pkt = NexusPacket.fromJson(json, GameStartPacket.class);
            startMatch(pkt.getPlayerUUIDs(), pkt.getMapName());
        }
    }

    private void startMatch(List<UUID> players, String mapName) {
        // load the map, spawn players, start countdown, etc.
    }
}
```

---

## 6. Send GAME_END When the Match Finishes

```java
private void endMatch(UUID winner) {
    String statsJson = buildStats(); // your stats serialisation

    GameEndPacket pkt = new GameEndPacket(minionId, winner, null, statsJson);
    byte[] data = pkt.toJson().getBytes(StandardCharsets.UTF_8);

    Bukkit.getOnlinePlayers().stream().findFirst()
          .ifPresent(p -> p.sendPluginMessage(this, "nexus:main", data));

    // Nexus will call onMinionEnd() on the hub, then retire the minion
}
```

---

## 7. Pass minionId to the Process

Your `TurretProvisioner` must pass the `minionId` to the Paper process so the minion plugin can read it. The standard approach is a JVM system property:

```java
// In your TurretProvisioner.provision()
String cmd = "java -DminionId=" + minion.getMinionId()
           + " -DserverName=" + minion.getServerName()
           + " -Xms1G -Xmx1G -jar paper.jar nogui";
```

The minion plugin reads it with:
```java
String minionId = System.getProperty("minionId");
```

---

## Summary

| Step | Where | What |
|------|-------|------|
| `@GameMeta` + `NexusGame` | Hub plugin | Declares game metadata and lifecycle hooks |
| `registerGame()` | Hub plugin `onEnable` | Tells Nexus this game exists |
| `MINION_READY` | Minion plugin | Tells hub the minion is ready |
| `GAME_START` listener | Minion plugin | Receives players + map, starts match |
| `GAME_END` sender | Minion plugin | Signals match over, triggers hub cleanup |
| `TurretProvisioner` | Hub companion plugin | Starts/stops actual server processes |
