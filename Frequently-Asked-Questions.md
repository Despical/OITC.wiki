> **OITC 2.x archive.** For 3.0, see the [FAQ](https://docs.despical.dev/one-in-the-chamber/misc/faq/). [Upgrading a server?](https://docs.despical.dev/one-in-the-chamber/upgrade/)

## Table of contents
- [Limitation of liability disclaimer](#limitation-of-liability-disclaimer)
- [What versions do support One in the Chamber?](#supported-versions-of-one-in-the-chamber)
- [Players can't join through signs](#players-cant-join-through-signs)
- [What are scoreboard variables?](#scoreboard-variables)

### Limitation of Liability Disclaimer

**One in the Chamber** plugin **SHOULD BE RUN** on a separate world when using it on multi-mode servers<br>like Factions, Survival, SkyBlock etc.

### What One in the Chamber modifies in the world:
- Visibility of players in the world.
- Might not be compatible with other minigame plugins.<br>

> [!CAUTION]
> By using One in the Chamber, you accept GPLv3 license and limitations of liability that OITC can cause.<br>Please become acquainted with the following warnings before using this plugin on a production server.

### Supported versions of One in the Chamber
Currently supported versions are Minecraft 1.8 - 1.20+. Upcoming versions of the Minecraft will be supported<br>when they released.

### Players Can't Join Through Signs
This is a very common problem in every minigame plugin. It's caused by **spawn protection** feature in vanilla Minecraft.<br>
To disable this go to **server.properties** and change **spawn-protection** value to **0**.<br><br>

### Scoreboard variables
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
