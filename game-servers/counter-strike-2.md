# Counter-Strike 2

## Requirements

- glibc 2.31 or newer: Ubuntu 20.04, Debian 11, Enterprise Linux 9 or newer.
- A CPU with x86-64-v2 support (POPCNT and SSE4.2).
- At least 2 GB of RAM and about 65 GB of disk space.
- A [Game Server Login Token](../steamcmd/gslt.md) for a public server, created with App ID 730. Without it, the server only accepts LAN connections.

## Server Settings

{% hint style="info" %}
These settings are in LinuxGSM v26.7.0 and newer. Before v26.7.0, the game mode and map were set in the game server config. See [Upgrading from an earlier version](#upgrading-from-an-earlier-version).
{% endhint %}

The game mode, map group, start map, workshop content and ports are start parameters in your instance config (`lgsm/config-lgsm/cs2server/cs2server.cfg`):

| Setting          | Default     |
| ---------------- | ----------- |
| `gametype`       | `0`         |
| `gamemode`       | `0`         |
| `gamemodeflags`  | `0`         |
| `mapgroup`       | `mg_active` |
| `defaultmap`     | `de_dust2`  |
| `ip`             | `0.0.0.0`   |
| `port`           | `27015`     |
| `sourcetvport`   | `27020`     |
| `maxplayers`     | `16`        |
| `gslt`           | `""`        |
| `wscollectionid` | `""`        |
| `wsmapid`        | `""`        |

The defaults start a Casual server on `de_dust2`. See [Game Modes](#game-modes) and [Workshop](#workshop).

The other settings are in the game server config:

```
serverfiles/game/csgo/cfg/cs2server.cfg
```

This includes `hostname`, `sv_password`, `rcon_password`, logging and CSTV. The server runs this file once when it starts, before the start parameters, so the start parameters win when both set the same thing. LinuxGSM warns on `start` when `cs2server.cfg` still sets `game_alias`, `game_type`, `game_mode`, `sv_game_mode_flags`, `mapgroup`, `map` or `tv_port`, and lists those lines.

### Game Mode Settings

On every map load, the game mode runs its `gamemode_<mode>.cfg`, which resets most gameplay settings, such as `mp_maxrounds`, `mp_freezetime`, `mp_randomspawn`, `bot_quota` and `tv_delay`. CS2 also resets some settings to their default on every map load, such as `sv_alltalk` and `mp_autokick`. Setting any of these in `cs2server.cfg` has no lasting effect.

Put them in `gamemode_<mode>_server.cfg` in the same folder instead. CS2 runs it on every map load, after `gamemode_<mode>.cfg`:

| Game mode                   | File                                 |
| --------------------------- | ------------------------------------ |
| Casual, Retakes             | `gamemode_casual_server.cfg`         |
| Competitive                 | `gamemode_competitive_server.cfg`    |
| Wingman                     | `gamemode_competitive2v2_server.cfg` |
| Arms Race                   | `gamemode_armsrace_server.cfg`       |
| Deathmatch, Team Deathmatch | `gamemode_deathmatch_server.cfg`     |
| Custom                      | `gamemode_custom_server.cfg`         |

For example, `gamemode_competitive_server.cfg` for shorter matches without idle kicks:

```
mp_maxrounds 16
mp_autokick false
```

{% hint style="info" %}
A few configs run after `gamemode_<mode>_server.cfg` and override it: `gamemode_retakecasual.cfg` for Retakes, and the `_tmm` and `_short` configs that `gamemodeflags` 4 and 32 add.
{% endhint %}

The game doesn't include the `gamemode_<mode>_server.cfg` files, so game updates don't replace them. Don't edit `server.cfg` or the `gamemode_<mode>.cfg` files that come with the game: updates and `validate` can replace them.

### Upgrading from an Earlier Version

LinuxGSM doesn't replace an existing game server config, so servers installed before v26.7.0 keep their old `cs2server.cfg`. The [current template](https://github.com/GameServerManagers/Game-Server-Configs/blob/main/cs2/server.cfg) shows the new settings.

- Add `log on`. Without it, CS2 writes no log files, even with `sv_logfile true`.
- Add `rcon_password` to use RCON.
- Move the game mode and map to your instance config. `game_alias`, `map` and similar lines in `cs2server.cfg` no longer take effect. For example, `game_alias "competitive"` and `map "de_mirage"` become `gamemode="1"` and `defaultmap="de_mirage"`.
- Move a `tv_port` line to `sourcetvport` in your instance config. Otherwise every instance uses the default CSTV port, `27020`.
- `wsapikey` is no longer used.

If you copied `startparameters` to your instance config, the server keeps starting with that line, and the new settings only take effect once you remove it or copy the new line from `_default.cfg`.

## Ports

| Description | Port    | Protocol |
| ----------- | ------- | -------- |
| Game        | `27015` | UDP      |
| Query       | `27015` | UDP      |
| RCON        | `27015` | TCP      |
| SourceTV    | `27020` | UDP      |

The game, query and RCON ports are all `port`. The SourceTV (CSTV) port is `sourcetvport`, and the server only opens it when [CSTV](#cstv) is on. When running more than one instance, give each its own `port` and `sourcetvport`.

## Game Modes

Set the game mode with `gametype`, `gamemode` and `gamemodeflags`, and the maps with `mapgroup` and `defaultmap`, in your instance config:

| Game mode             | gametype | gamemode | gamemodeflags | mapgroup                                                                                                                            |
| --------------------- | -------- | -------- | ------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Casual (default)      | 0        | 0        | 0             | `mg_active`, `mg_casualalpha`, `mg_casualdelta`, `mg_casualsigma`                                                                   |
| Competitive           | 0        | 1        | 0             | `mg_active`, `mg_de_<map>`                                                                                                          |
| Competitive (Premier) | 0        | 1        | 4             | `mg_active`, `mg_de_<map>`                                                                                                          |
| Wingman               | 0        | 2        | 0             | `mg_de_inferno`, `mg_de_nuke`, `mg_de_overpass`, `mg_de_vertigo`, `mg_de_cbble`, `mg_de_debris`, `mg_de_eldorado`, `mg_de_poseidon` |
| Retakes               | 0        | 5        | 0             | `mg_casualalpha`, `mg_casualdelta`, `mg_casualsigma`                                                                                |
| Arms Race             | 1        | 0        | 0             | `mg_armsrace`                                                                                                                       |
| Deathmatch            | 1        | 2        | 0             | `mg_active`, `mg_casualalpha`, `mg_casualdelta`, `mg_casualsigma`                                                                   |
| Team Deathmatch       | 1        | 2        | 4             | `mg_active`, `mg_casualalpha`, `mg_casualdelta`, `mg_casualsigma`                                                                   |
| Custom                | 3        | 0        | 0             | [Workshop](#workshop)                                                                                                               |

Competitive (Premier) adds the Premier settings from `gamemode_competitive_tmm.cfg`: overtime, team timeouts and a longer freeze time.

The map groups contain these maps:

| Map group                    | Maps                                                                        |
| ---------------------------- | --------------------------------------------------------------------------- |
| `mg_active`                  | de_dust2, de_inferno, de_mirage, de_nuke, de_overpass, de_train, de_vertigo |
| `mg_casualalpha`             | de_dust2, de_inferno, de_mirage                                             |
| `mg_casualdelta`             | de_anubis, de_cache, de_nuke, de_vertigo                                    |
| `mg_casualsigma`             | de_ancient_night, de_overpass, de_train                                     |
| `mg_armsrace`                | ar_baggage, ar_pool_day, ar_shoots, ar_shoots_night                         |
| `mg_de_<map>`, `mg_cs_<map>` | One map, for example `mg_de_ancient` or `mg_cs_office`                      |

Set `defaultmap` to a map in the map group. Some other map groups in the game files, such as `mg_reserves` and `mg_deathmatch`, include maps that are not in CS2. The maps change with CS2 updates. To list the installed maps:

```
ls serverfiles/game/csgo/maps/*.vpk
```

Danger Zone, War Games and Demolition are not available in CS2.

To change the game mode until the next restart, use [send](../commands/send.md). The new game mode takes effect on the next map load:

```
./cs2server send "game_type 1"
./cs2server send "game_mode 2"
./cs2server send "changelevel de_mirage"
```

If players respawn in random locations on custom maps, set `mp_randomspawn 0`. If players are banned for dying too often, for example on minigame maps, set `mp_autokick false`. This also turns off the AFK and team-killing kicks. Set both in `gamemode_<mode>_server.cfg`, because they are reset on every map load.

## Workshop

A single workshop map or a collection of workshop maps can be added to a Counter-Strike 2 server.

### Workshop ID

First, gather the map or collection ID. To do this find the workshop map or collection you want to use on the [CS2 steam workshop](https://steamcommunity.com/app/730/workshop/) and look at the URL; it will contain the required ID number. In the example below the ID is `3075706807`.

```
https://steamcommunity.com/sharedfiles/filedetails/?id=3075706807
```

### Create a Collection

See [Create a Collection](../steamcmd/workshop.md#create-a-collection).

### Add Workshop Content

Set the ID in your instance config (v26.7.0+):

| Setting          | Description                                                                |
| ---------------- | -------------------------------------------------------------------------- |
| `wscollectionid` | Hosts a workshop collection as the map group and changes to its first map. |
| `wsmapid`        | Downloads a workshop map and changes to it.                                |

The server loads `defaultmap` first, then downloads the workshop content and changes the map. CS2 downloads workshop content without a Steam Web API key.

To list the maps of a collection, or change to one of them:

```
./cs2server send "ds_workshop_listmaps"
./cs2server send "ds_workshop_changelevel <mapname>"
```

The `map workshop/<id>/<mapname>` command from CS:GO doesn't work in CS2.

## CSTV

CSTV (SourceTV) lets spectators watch games on the server. To turn it on, set `tv_enable true` in `cs2server.cfg` and restart the server. A change takes effect on the next map load.

- Spectators connect to the `sourcetvport`, for example `connect 203.0.113.10:27020`. Open the port (UDP) in your firewall.
- CSTV only runs while the server isn't hibernating, so on an empty server it starts with the first player. To keep it running, set `sv_hibernate_when_empty false`.
- Set `tv_password` to limit who can watch, and `tv_relaypassword` for relay proxies.
- The game mode sets the broadcast delay (`tv_delay`): 30 seconds for Casual, Retakes and Deathmatch, 60 for Wingman, 105 for Competitive, and 120 for Arms Race and Custom. To change it, set `tv_delay` in `gamemode_<mode>_server.cfg`.
- With `tv_autorecord true`, CSTV records every game as a demo in `serverfiles/game/csgo/replays`. LinuxGSM doesn't remove old demos.

{% hint style="warning" %}
CSTV viewers can be disconnected with `NETWORK_DISCONNECT_BADDELTATICK`. CS2 kicks clients that acknowledge delta ticks out of order, and with `sv_deltaticks_enforce 2`, the default, this includes CSTV viewers. If it happens, set `sv_deltaticks_enforce 0` in `cs2server.cfg`. This turns the check off for players as well.
{% endhint %}

## RCON

Set `rcon_password` in `cs2server.cfg`. New installs get a random password. RCON uses the game port over TCP and needs no extra start parameter. Players connected to the server can also use the `rcon` console command, unless `rcon_connected_clients_allow` is `false`.

## Logs

CS2 only writes log files with `log on` and `sv_logfile true`, which are both in the default `cs2server.cfg`. The logs are in `serverfiles/game/csgo/logs`, with a new file for each map.

For detailed match logs, for example for match stats sites, set these in `cs2server.cfg`:

```
mp_logdetail 3
mp_logmoney true
mp_logdetail_items true
```

## Bans

CS2 has no permanent ban list: `banid`, `addip`, `writeid` and `writeip` are development-only commands. Use `kick` or `kickid` to remove a player, and a server plugin for bans.

## Other Start Parameters

Add other start parameters with [`extraparams`](../configuration/start-parameters.md#extra-parameters). For example, `-insecure` starts the server without Valve Anti-Cheat, for a LAN event or for testing plugins.

CS2 runs at 64 tick with sub-tick updates. `-tickrate` does nothing.

## Mods

LinuxGSM can install, update and remove the following CS2 mods using the [mods commands](../commands/mods.md) (v26.3.0+):

- **Metamod:Source 2.0**: plugin framework (development build, the only version that supports CS2).
- **CounterStrikeSharp**: write server plugins in C#. Requires Metamod:Source 2.0 to be installed first.
- **MatchZy** (v26.5.0+): plugin for practice, pugs, scrims and matches, with Get5 Panel (G5API/G5V) support. Requires CounterStrikeSharp.

LinuxGSM stops the install if a required mod is missing, so install them in this order: Metamod:Source 2.0, CounterStrikeSharp, then MatchZy.

```
./cs2server mods-install
```

Metamod:Source needs a `Game csgo/addons/metamod` search path in `game/csgo/gameinfo.gi`. LinuxGSM adds this line when Metamod:Source 2.0 is installed and removes it when it is uninstalled.

{% hint style="warning" %}
CS2 game updates replace `gameinfo.gi`, which removes the Metamod:Source search path, so Metamod and its plugins stop loading. After a game update, run `./cs2server mods-update` to update Metamod:Source to a build that supports the new CS2 version and restore the search path.
{% endhint %}

{% hint style="info" %}
MatchZy configs are in `game/csgo/cfg/MatchZy`. `./cs2server mods-update` overwrites the CFGs that MatchZy ships, such as `config.cfg` and `live.cfg`, so put custom settings in the matching `<name>_override.cfg` instead, for example `config_override.cfg` (MatchZy 0.9.2+). If you edited the shipped CFGs directly, move those settings to the override CFGs before updating.

Updates keep the override CFGs, `admins.json`, `database.json`, `savednades.json` and `whitelist.cfg`, as well as the `matchzy.db` SQLite database in `game/csgo/addons/counterstrikesharp/plugins/MatchZy`. See [Override CFGs](https://shobhit-pathak.github.io/MatchZy/configuration/#override-cfgs) in the MatchZy docs.
{% endhint %}

{% hint style="warning" %}
`./cs2server mods-remove` deletes `game/csgo/cfg/MatchZy`, including the override CFGs and JSON files, and `matchzy.db` with the SQLite match stats. To keep them, copy them somewhere else before removing MatchZy.
{% endhint %}

MatchZy only records demos when CSTV is on, so set `tv_enable true` in `cs2server.cfg`. See [CSTV](#cstv).

## Server Resources

- [Counter-Strike 2 Dedicated Servers](https://developer.valvesoftware.com/wiki/Counter-Strike_2/Dedicated_Servers)
- [Counter-Strike 2 Major Supplemental Rulebook](https://github.com/ValveSoftware/counter-strike_rules_and_regs/blob/main/major-supplemental-rulebook.md): Valve's server setup for tournaments
