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

![Imgur](https://i.imgur.com/zyXmUXp.png)
| Command | Permissions | Description | Valid<br>executors |
| :-----: | :---------: | :---------: | :----------------: |
| None | oitc.updatenotify | Notifies about<br> plugin update<br> on the join | Player |
| General commands<br>(not only oitc commands) | oitc.command.override | Allows to use<br> every command <br>while being<br> in-game | Player |
| None | **oitc.admin.sign.create**<br>(creating signs by hand)<br>**oitc.admin.sign.break**<br>(destroying signs) | You can create or<br>break signs with<br>those permissions | Player |
| /oitc create [ID] | oitc.admin.create | Creates new<br> arena with<br> specified name | Player |
| /oitc edit [arena] | oitc.admin.edit | Opens setup<br>editor for the<br>existing arena | Player |
| /oitc list | oitc.admin.list | Prints list of<br> available arenas | Player/Console |
| /oitc reload | oitc.admin | Reloads all game<br> instances they<br> will be stopped.<br>Usage highly discouraged! | Player/Console |
| /oitc delete [arena] | kotl.admin.delete | Deletes specified<br> arena | Player/Console |
 
### Basic Permissions
Basic premissions are default permissions for games. Default permissions can be found<br> in **config.yml**
```
Basic-Permissions:
  Arena-Edit-Permission: "oitc.edit"
  Join-Permission: "oitc.join.<arena>"
```