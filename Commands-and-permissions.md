> **OITC 2.x archive.** For 3.0, see the [player commands](https://docs.despical.dev/one-in-the-chamber/commands/player/), [arena commands](https://docs.despical.dev/one-in-the-chamber/commands/arena/) and [admin permissions](https://docs.despical.dev/one-in-the-chamber/commands/admin/). [Upgrading a server?](https://docs.despical.dev/one-in-the-chamber/upgrade/)

## Table of contents

- [Player Commands](#-player-commands)
- [Admin Commands & Permissions](#-admin-commands)
- [Basic Permissions](#basic-permissions)

### Commands and permissions

```c#
[required argument] (optional argument)
```

#### 🔵 Player commands

| Command                 | Permissions | Description |
| :------:                | :---------: | :---------  |
| /oitc join<br>[arena] | oitc.join.%arena%<br>oitc.join.* (all arenas) | Joins specified arena |
| /oitc<br>randomjoin| Requires permission<br>**oitc.join.*** to access<br>all arenas| Joins random arena of<br>specified game mode|
| /oitc stats<br>(player) | None | Shows your stats |
| /oitc leave | None | Quits current game. You can<br>disable game quit in config.yml |
| /oitc top<br>[statistic] | None | Shows TOP 10 players<br>of specified statistic |

#### 🔴 Admin commands

> [!TIP]
> You can use **oitc.admin*** permission to give all admin permissions.

| Command | Permissions | Description | Valid<br>executors |
| :-----: | :---------: | :---------: | :----------------: |
| None | oitc.updatenotify | Notifies about<br> plugin update<br> on the join | Player |
| None | **oitc.admin.sign.create**<br>(creating signs by hand)<br>**oitc.admin.sign.break**<br>(destroying signs) | You can create or<br>break signs with<br>those permissions | Player |
| /oitc create [ID] | oitc.admin.create | Creates new<br> arena with<br> specified name | Player |
| /oitc delete [arena] | oitc.admin.delete | Deletes specified<br> arena | Player|
| /oitc edit [arena] | oitc.admin.edit | Opens setup<br>editor for the<br>existing arena | Player |
| /oitc list | oitc.admin.list | Prints list of<br> available arenas | Player |
| /oitc forcestart | oitc.admin.forcestart | Forces arena that player is<br>in to start| Player |
| /oitc stop| oitc.admin.forcestart | Stops the arena player is in | Player |
 
### Basic Permissions
Basic premissions are default permissions for games. Default permissions can be found<br> in **config.yml**
```yaml
Basic-Permissions:
  # Set this option to true if you don't use any permission managing plugin.
  Suppress-Permissions: false
  Full-Games-Permission: "oitc.fullgames"
  # <arena> represents arena name (NOT MAP NAME!), for example: 'oitc.join.OITC02'
  # use 'oitc.join.*' to enable access to all arenas
  Join-Permission: "oitc.join.<arena>"
```
