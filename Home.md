# Nexus Wiki

Nexus is a gamemode-agnostic, horizontally scalable minigame instance management system for Minecraft networks. It handles queuing, matchmaking, server provisioning, and player routing — so your game plugin only needs to implement the game itself.

---

## Getting Started

| Page                                            | Description                                            |
| ----------------------------------------------- | ------------------------------------------------------ |
| [Installation](Installation)                    | Build Nexus, install the plugins, connect Redis        |
| [Configuration](Configuration)                  | Full config reference for nexus-hub and nexus-velocity |
| [Local Development (Docker)](Local-development) | Run a full Nexus network on your machine with Docker   |

## Architecture

| Page                                                 | Description                                              |
| ---------------------------------------------------- | -------------------------------------------------------- |
| [Overview](architecture/overview.md)                 | Components, spawn flow, minion lifecycle, design rules   |
| [Terminology](architecture/terminology.md)           | Definitions for Nexus, Minion, Turret, Hub, and more     |
| [Redis Schema](architecture/redis-schema.md)         | Every key, type, and field stored in Redis               |
| [Packet Reference](architecture/packet-reference.md) | All cross-component packets, directions, and wire format |

## For Server Operators

| Page                                                                       | Description                                                 |
| -------------------------------------------------------------------------- | ----------------------------------------------------------- |
| [Setting Up Turrets](for-server-operators/setting-up-turrets.md)           | Registering turrets, drain for maintenance, heartbeat agent |
| [Map Rotation](for-server-operators/map-rotation.md)                       | RANDOM, ROUND_ROBIN, and VOTE rotation strategies           |
| [Scaling Horizontally](for-server-operators/scaling-horizontally.md)       | Adding turrets and hub nodes without code changes           |
| [Commands & Permissions](for-server-operators/commands-and-permissions.md) | All commands, permission nodes, and LuckPerms examples      |

## For Developers

| Page                                                         | Description                                               |
| ------------------------------------------------------------ | --------------------------------------------------------- |
| [Creating a Gamemode](for-developers/creating-a-gamemode.md) | End-to-end walkthrough: dependency setup to first match   |
| [NexusGame Interface](for-developers/nexusgame-interface.md) | `onMinionStart`, `onMinionEnd`, `canJoinMidGame` in depth |
| [GameMeta Annotation](for-developers/gamemeta-annotation.md) | Every field, its effect, and recommendations              |
| [TurretProvisioner](for-developers/turret-provisioner.md)    | Implementing and registering a provisioner                |
