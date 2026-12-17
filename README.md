# KGB Admin Color Chat

KGB Admin Color Chat is an AMX Mod X plugin for Counter-Strike 1.6 servers. It
adds colored admin broadcasts, admin-only chat, private messages, and optional
AdminListen text monitoring. It also carries the default AMX Mod X
`adminchat.amxx` HUD announcement features, so it should be used as a
replacement for that plugin.

## Features

- Sends colored chat messages through `SayText`.
- Adds admin broadcasts, admin-only chat, and private messages.
- Lets selected admins read public and team chat outside their normal audience.
  Both options are off by default.
- Adds the default `amx_tsay`, `amx_csay`, and `say @` HUD announcements.
- Supports in-game shortcuts and console/RCON commands.
- Resolves private-message targets by nickname, auth ID, or `#userid`.
- Logs staff chat actions through AMXX and server logs.
- Creates a default config file on first load.
- Stops itself when the default `adminchat.amxx` plugin is loaded, preventing
  duplicate command handlers.

## Install

Download `kgb_admin_color_chat.amxx` from the latest release and copy it into:

```text
addons/amxmodx/plugins/
```

Disable the default AMX Mod X admin chat plugin:

```text
;adminchat.amxx		; console chat commands
```

Then add this line to `addons/amxmodx/configs/plugins.ini`:

```text
kgb_admin_color_chat.amxx
```

Start or restart the server. On first load, the plugin creates:

```text
addons/amxmodx/configs/kgb_admin_color_chat.cfg
```

Edit that file to enable or disable features.

## Commands

| Command | Access | Description |
| --- | --- | --- |
| `amx_say <message>` | `ADMIN_CHAT` | Send a colored message to all players. |
| `amx_chat <message>` | `ADMIN_CHAT` | Send a message to online admins only. |
| `amx_psay <target> <message>` | `ADMIN_CHAT` | Send a private message to one player. |
| `amx_tsay <color> <message>` | `ADMIN_CHAT` | Send a left-side HUD message to all players. |
| `amx_csay <color> <message>` | `ADMIN_CHAT` | Send a centered HUD message to all players. |
| `say @<message>` | `ADMIN_CHAT` | Send a left-side HUD message to all players. |
| `say @@<message>` | `ADMIN_CHAT` | Send a top-center HUD message to all players. |
| `say @@@<message>` | `ADMIN_CHAT` | Send a lower-center HUD message to all players. |
| `say # <target> <message>` | `ADMIN_CHAT` | Send a private message from normal chat. |
| `say_team @ <message>` | Any player | Send a message to online admins. |
| `say_team # <target> <message>` | `ADMIN_CHAT` | Send a private message from team chat. |

`ADMIN_CHAT` is the standard AMX Mod X admin chat flag, usually flag `i`.

HUD shortcut colors are `r`, `g`, `b`, `y`, `m`, `c`, and `o`; white is used
when no shortcut color is given. `amx_tsay`/`amx_csay` support the default AMXX
color names from `adminchat.txt`.

Private-message targets can be `#userid`, auth IDs such as `STEAM_...`, or
player nicknames.

## Cvars

| Cvar | Default | Description |
| --- | --- | --- |
| `kgb_acc_broadcasts` | `1` | Enable `amx_say` broadcasts. |
| `kgb_acc_admin_chat` | `1` | Enable admin-only chat. |
| `kgb_acc_private_messages` | `1` | Enable private messages. |
| `kgb_acc_logging` | `1` | Enable chat action logging. |
| `kgb_acc_server_name` | `""` | Display name for console/RCON messages. Empty uses the server hostname; set a value such as `"Console"` to override it. |
| `kgb_acc_listen_public` | `0` | Set to `1` for public messages across alive and dead groups, including spectators. |
| `kgb_acc_listen_team` | `0` | Set to `1` for other teams' chat, spectator chat and same-team messages across alive and dead groups. |
| `kgb_acc_listen_flags` | `"n"` | Require every listed AMXX flag for either monitoring option. |

The plugin also uses the standard AMXX `amx_show_activity` and
`amx_flood_time` cvars for HUD identity display and `say_team @` flood control.

## Replacing AdminListen

Version 1.3 adds text monitoring. Disable `adminlisten.amxx` in the plugin
manager or comment out its entry in `plugins.ini`. If standalone AdminListen
is loaded, KGB skips its own monitoring for that map and keeps its other chat
commands active. Change maps after removing the standalone plugin.

Existing configs are preserved. To enable both channels for admins with flag
`n`, add or edit these lines in `addons/amxmodx/configs/kgb_admin_color_chat.cfg`.

```cfg
kgb_acc_listen_flags "n"
kgb_acc_listen_public 1
kgb_acc_listen_team 1
```

Set either channel to `0` to turn it off independently. Use `"in"` to require
both `i` and `n`. An empty flag list, characters outside lowercase `a`–`y`, or
more than 25 characters disable monitoring. Players with the ordinary user
flag `z` never receive extra copies. Reload with
`exec addons/amxmodx/configs/kgb_admin_color_chat.cfg` or change maps.

The plugin copies the game's standard CS chat message, including the text
and optional location. It leaves `sv_allchat` unchanged. With `sv_allchat 1`,
public messages already reach both groups, while team monitoring can still
reach an admin on the other team. KGB private messages, staff chat, HUD
announcements and voice are separate. Monitoring adds no chat logs.

### In-game verification

Use a test server with an admin holding only `n`, a sender and an ordinary
player. Check the original audience and the admin's view separately.

1. With both options off and `sv_allchat 0`, confirm that a living admin
   misses dead public chat and the opposing team's private team chat.
2. Enable public monitoring alone. Send a dead player's message and `/hp`.
   Check for one complete line per public message, including the player's
   text. Reverse the alive and dead roles, then try a spectator.
3. Enable team monitoring alone. Check opposing-team chat, a dead teammate's
   chat, and spectator team chat. The ordinary player's visibility must stay
   the same. Check a location-tagged message on a map that supports it.
4. Enable both options and set `sv_allchat 1`. Verify one copy per recipient,
   including the sender. Test a private message and `say_team @` with a
   separate `i` admin. The `n`-only admin must receive neither.
5. Require `"in"` and verify that the `n`-only admin loses monitoring.
   Repeat after a map change and confirm the saved settings persist.

## Build

Docker is required for the bundled build flow.

```sh
./scripts/build.sh
```

The script downloads the pinned AMX Mod X compiler when needed, verifies it,
and writes the compiled plugin to `compiled/kgb_admin_color_chat.amxx`.

```sh
./scripts/check-compatibility.sh
```

Use the compatibility check to compile against AMX Mod X `1.8.2`, `1.9`, and
`1.10`.

## Release Files

- `kgb_admin_color_chat.amxx`
- `kgb_admin_color_chat.amxx.sha256`
