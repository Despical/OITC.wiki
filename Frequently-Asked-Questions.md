## Table of contents
- [Limitation of liability disclaimer](#limitation-of-liability-disclaimer)
- [What versions do support One in the Chamber?](#supported-versions-of-one-in-the-chamber)
- [Players can't join through signs](#players-cant-join-through-signs)
- [When One in the Chamber will support 1.16.2?](#when-will-one-in-the-chamber-support-1162)
- [What are scoreboard variables?](#scoreboard-variables)
- [What are bow trails permissions?](#permissions-for-bow-trails)

### Limitation of liability disclaimer

**One in the Chamber** plugin **SHOULD BE RUN** on a separate world when using it on<br> multi-mode servers like Factions, Survival, SkyBlock etc.

#### What One in the Chamber modifies in the world:
- Visibility of players in the world
- **Might not be compatible with other minigames (game behavior may broke)**

![Imgur](https://i.imgur.com/u2qND9V.png)

#### Supported versions of One in the Chamber
Supported versions are currently 1.12-1.16.2. If your plugin doesn't startup and<br>you don't have this version you're receiving this message:
```php
_   _           _                                                    _                _
 | \ | |   ___   | |_     ___   _   _   _ __    _ __     ___    _ __  | |_    ___    __| |
 |  \| |  / _ \  | __|   / __| | | | | | '_ \  | '_ \   / _ \  | '__| | __|  / _ \  / _` |
 | |\  | | (_) | | |_    \__ \ | |_| | | |_) | | |_) | | (_) | | |    | |_  |  __/ | (_| |
 |_| \_|  \___/   \__|   |___/  \__,_| | .__/  | .__/   \___/  |_|     \__|  \___|  \__,_|
                                       |_|     |_|
Your server version is not supported by One in the Chamber!
Sadly, we must shut off. Maybe you consider changing your server version?
```

#### Players can't join through signs
This is a very common problem in every minigame plugin.<br><br>
It's **caused by spawn protection** feature in vanilla Minecraft.<br><br>
To disable this go to **server.properties** and change **spawn-protection** value to **0**.<br><br>
![Imgur](https://i.imgur.com/MycGI4a.png)

#### When will One in the Chamber support 1.16.2
Now we are supporting wide range of Spigot versions from 1.8.3 to 1.16.2<br>
Check out the new update [here](https://www.spigotmc.org/resources/king-of-the-ladder-1-8-3-1-16-2.80686/).

#### Scoreboard variables
| Variable | Description | Requirements |
| :------: | :---------: | :----------: |
| %min_players% | Minimum players size | None |
| %max_players% | Maximum players size | None |
| %players% | Size of players in arena | None |
| %time% | Current arena timer (ex. 10 seconds<br> before start) | None |
| %formatted_time% | Formatted above-mentioned<br>placeholder (ex. 0m10s) | None |
| %mapname% | Name of the map | None |
| %kills% | Current in-game kills of player | None |
| %deaths% | Current in-game deaths of player | None |
| %kill_streak% | Current in-game kill streak of player | None |
| %top_player_(RANK)% | Current in-game top player's<br>score and name | None |
| [All PlaceholderAPI<br>placeholders](https://www.spigotmc.org/wiki/placeholderapi-placeholders/) | Every placeholder supported by PAPI | [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) |

#### Permissions for bow trails
![Imgur](https://i.imgur.com/h6aoF5J.png)<br>
| Priority | **Particle type** | **Permission** |
| :------: | :---------------: | :------------: |
| 1 | Hearts | oitc.trails.heart |
| 2 | Flames | oitc.trails.flame |
| 3 | Critical | oitc.trails.critical |
| 4 | Cloud | oitc.trails.cloud |
| 5 | Lava | oitc.trails.lava |
| 6 | Water | oitc.trails.water |
