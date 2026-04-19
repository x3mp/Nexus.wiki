# Commands & Permissions

---

## Player Commands

| Command | Permission | Description |
|---------|------------|-------------|
| `/nexus join <gameId>` | `nexus.join` | Join the queue for a game |
| `/nexus leave` | `nexus.leave` | Leave your current queue |

---

## Admin Commands

All admin subcommands require `nexus.admin`. Individual sub-permissions allow finer control.

| Command | Permission | Description |
|---------|------------|-------------|
| `/nexus status` | `nexus.status` | Show queue sizes and live minion count |
| `/nexus admin list` | `nexus.admin.list` | List all live minions with state, turret, and player count |
| `/nexus admin turrets` | `nexus.admin.turrets` | Show all turrets: status, minion load, RAM usage |
| `/nexus admin drain <turretId>` | `nexus.admin.drain` | Set turret to DRAINING — no new minions, existing ones finish |
| `/nexus admin undrain <turretId>` | `nexus.admin.undrain` | Bring a DRAINING turret back to ONLINE |
| `/nexus admin kill <minionId>` | `nexus.admin.kill` | Force-kill a specific minion immediately |

---

## Permission Nodes

| Permission | Default | Description |
|------------|---------|-------------|
| `nexus.join` | `true` | Queue for a game via `/nexus join` |
| `nexus.leave` | `true` | Leave a queue via `/nexus leave` |
| `nexus.status` | `op` | View queue and minion status |
| `nexus.admin` | `op` | Access to all `/nexus admin` subcommands |
| `nexus.admin.list` | `op` | List live minions |
| `nexus.admin.turrets` | `op` | View turret status |
| `nexus.admin.drain` | `op` | Drain a turret |
| `nexus.admin.undrain` | `op` | Undrain a turret |
| `nexus.admin.kill` | `op` | Force-kill a minion |
| `nexus.queue.priority` | `false` | Reserved for VIP queue priority (set programmatically) |

`nexus.admin` is a parent permission — granting it implicitly grants all `nexus.admin.*` children.

---

## LuckPerms Examples

Grant players queue access:
```
/lp group default permission set nexus.join true
/lp group default permission set nexus.leave true
```

Grant staff full admin access (includes status):
```
/lp group staff permission set nexus.admin true
/lp group staff permission set nexus.status true
```

Grant a moderator role read-only admin (view but not kill or drain):
```
/lp group moderator permission set nexus.admin.list true
/lp group moderator permission set nexus.admin.turrets true
```

---

## Command Aliases

`/nexus` can also be called as `/nx`.

---

## Usage Examples

**Check network health:**
```
/nexus admin turrets
```
Output:
```
turret-nl-1 [ONLINE] 4/20 minions, 4096/16384 MB RAM
turret-nl-2 [ONLINE] 2/20 minions, 2048/16384 MB RAM
```

**Take a turret offline for maintenance:**
```
/nexus admin drain turret-nl-1
```
Wait until all its minions finish, then take the machine down safely. Bring it back with:
```
/nexus admin undrain turret-nl-1
```

**Kill a stuck minion:**
```
/nexus admin list
/nexus admin kill minion-bedwars-1714000000000
```

**Check queue state:**
```
/nexus status
```
Output:
```
Nexus Status
Turrets online: 2/2
Live minions: 6
```
