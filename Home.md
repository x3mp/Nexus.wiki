# Nexus Wiki

Nexus is a gamemode-agnostic, horizontally scalable minigame instance management system for Minecraft networks. It handles queuing, matchmaking, server provisioning, and player routing — so your game plugin only needs to implement the game itself.

---

## Getting Started

| Page                                            | Description                                            |
| ----------------------------------------------- | ------------------------------------------------------ |
| [Installation](Installation)                    | Build Nexus, install the plugins, connect Redis        |
| [Configuration](configuration)                  | Full config reference for nexus-hub and nexus-velocity |
| [Local Development (Docker)](local-development) | Run a full Nexus network on your machine with Docker   |

## Architecture

| Page                                 | Description                                              |
| ------------------------------------ | -------------------------------------------------------- |
| [Overview](overview)                 | Components, spawn flow, minion lifecycle, design rules   |
| [Terminology](terminology)           | Definitions for Nexus, Minion, Turret, Hub, and more     |
| [Redis Schema](redis-schema)         | Every key, type, and field stored in Redis               |
| [Packet Reference](packet-reference) | All cross-component packets, directions, and wire format |

## For Server Operators

| Page                                               | Description                                                                 |
| -------------------------------------------------- | --------------------------------------------------------------------------- |
| [Setting Up Turrets](setting-up-turrets)           | Registering turrets, drain for maintenance, heartbeat agent                 |
| [Map Rotation](map-rotation)                       | RANDOM, ROUND_ROBIN, and VOTE rotation strategies                           |
| [Scaling Horizontally](scaling-horizontally)       | Adding turrets and hub nodes without code changes                           |
| [Multi-Hub Setup](multi-hub-setup)                 | Running multiple hub nodes, scoped hubs, Velocity config, graceful shutdown |
| [Commands & Permissions](commands-and-permissions) | All commands, permission nodes, and LuckPerms examples                      |

## For Developers

| Page                                       | Description                                                               |
| ------------------------------------------ | ------------------------------------------------------------------------- |
| [Nexus API Overview](nexus-api-overview)   | Dependency setup, what's in the API, minimum checklist — start here       |
| [Creating a Gamemode](creating-a-gamemode) | End-to-end walkthrough: dependency setup to first match                   |
| [NexusGame Interface](nexusgame-interface) | `onMinionStart`, `onMinionEnd`, `canJoinMidGame` in depth                 |
| [GameMeta Annotation](gamemeta-annotation) | Every field, its effect, and recommendations                              |
| [TurretProvisioner](turret-provisioner)    | Implementing and registering a provisioner                                |
| [Creating Maps](creating-maps)             | Template layout, map pools, rotation strategies, and adding/removing maps |
