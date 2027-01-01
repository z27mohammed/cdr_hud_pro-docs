# HUD Pro: FiveM HUD script your players can rearrange (Qbox, QBCore, ESX)

> **This is the documentation of HUD Pro 1.1.1, a paid script. The script itself is not in this repository.**

**[▶ Drive, fly and sail with it in your browser](https://z27mohammed.github.io/cedar-demos/hud-pro/)**, nothing to install, no account.

[![HUD Pro in a car, a plane and a boat](media/demo.gif)](https://z27mohammed.github.io/cedar-demos/hud-pro/)

*UI renders. The backdrops are drawn and are not game screenshots.*

**Get it:** [HUD Pro in our shop](https://cedarscripts.gumroad.com/l/cdr-hud-pro), €19.99, one key per server, updates included. Questions before you buy: [Discord](https://discord.gg/N7MJxzhPAS).

**[Watch the film on YouTube](https://youtu.be/Qk31o7mzP0w)**: the real interface on 3D renders.

Our free HUD: [cdr_hud](https://github.com/z27mohammed/cdr_hud) (MIT)

A HUD your players can rearrange inside the game, and that you, the server owner, can set a default for and lock.
Version 1.1.1. Made by Cedar Scripts. Support: https://discord.gg/N7MJxzhPAS

- Frameworks: Qbox, QBCore, ESX (detected automatically), or none
- Languages: English, Italiano, العربية (complete right-to-left layout), Deutsch, Français, Español, Português (Brasil), Türkçe, Polski, Nederlands. German, French, Spanish, Brazilian Portuguese, Turkish, Polish and Dutch are new. Better wording? Tell us on [Discord](https://discord.gg/N7MJxzhPAS).
- Needs: [ox_lib](https://github.com/overextended/ox_lib). A database is optional

## What is in it

**Status:** health, armour, hunger, thirst, stress, stamina, oxygen, voice (range, talking, radio), plus gauges from your own scripts. Eight styles: road signs, dials, slabs, gauge glass, marker posts, numerals, logbook, strip map. Keep them in one group or place any of them on its own.

**Vehicles:** seven speedometers (tachometer, classic dial, number plate, ribbon, liquid crystal, wings, counter drums) with speed, revs, gear, fuel or charge, and odometer. Warning lights for seatbelt, engine, body, doors, handbrake, locks, lights, indicators, cruise control and limiter. Aircraft get an artificial horizon with speed, altitude, heading, climb rate and landing gear. Boats get a compass card, knots, rudder, fuel, hull and anchor.

**Information:** compass (three styles), street and area, clock, player ID, job and grade, cash / bank / dirty money with a change display, weapon and ammo.

**Editor (`/hud`):** drag anything, snap to edges, centre, minimap and other elements, or to a grid. Resize, restyle, recolour, set opacity and when to show. Undo and redo, keyboard control, six ready-made layouts, six slots for your own, share codes.

**For the server owner:** default layout, lock everything or single elements, allowed styles, and an in-game button that publishes your current layout for everyone.

**Comfort:** cinematic mode, streamer mode (masks money and player ID), palettes for red-green and blue-yellow colour blindness, one-colour palette, text size 80 to 150 % (instruments up to 115 %), reduced motion, centre area for ultrawide screens.

## Install

1. Put the `cdr_hud_pro` folder into your resources. Do not rename it.
2. In `server.cfg`, after ox_lib, your framework and (if you use it) oxmysql:
   ```
   set cdr_license_key "YOUR-KEY"   # comes with your purchase, one key per server
   ensure cdr_hud_pro
   add_ace group.admin cdr_hud_pro.admin allow
   ```
   The last line decides who may publish the server layout.
3. Set the language if you have not yet: `setr ox:locale "en"` (or `it`, `ar`, `de`, `fr`, `es`, `pt-br`, `tr`, `pl`, `nl`).
4. Remove other HUDs from `server.cfg` (for example qb-hud, qbx_hud, esx_hud, and our free `cdr_hud`). qb-hud and qbx_hud do more than draw a HUD, see "What changes when you remove qb-hud or qbx_hud".
5. **Seatbelt:** nothing to do on a normal server. If `qbx_seatbelt` or `qb-smallresources` runs, they keep the belt and HUD Pro only shows it. If another script of yours handles belts, add its name to `Config.Seatbelt.scripts`. Never let two scripts handle the belt on the same key: players can get locked in their car.
6. Join and type `/hud`.

### What changes when you remove qb-hud or qbx_hud

| They also did | With HUD Pro |
|---|---|
| Stress: the events `hud:server:GainStress` and `hud:server:RelieveStress` that food, cigarettes and other scripts use | answered by HUD Pro, see `Config.Stress` |
| Stress from driving fast | included, see `Config.Stress.speeding` |
| Stress from shooting, screen blur and shaking at high stress | not included |
| Commands `/cash` and `/bank` | not included, money is on the HUD |

### Coming from the free cdr_hud

Remove `ensure cdr_hud`. If it still runs, HUD Pro says so in the server console and to admins in game, and asks the free HUD to hide itself. Players find "Import from the free cdr_hud" in the editor under Presets. It takes over which elements are on, the speed unit, size, accent colour and side.

## Set the server default

Open `/hud`, build the layout you want, then Server > Publish as server default.

- Players without their own layout on your server see it immediately. Players with their own layout keep it, unless you switch on "Replace everyone's own layout".
- Your own text size, palette, reduced motion, streamer mode and similar comfort choices are not published. Units and clock are.
- Locks and allowed styles in the same tab take effect at the same moment. They cover a player's own choices and do not delete them.
- Layouts belong to one server. The six named slots are the same everywhere, so players can bring a favourite along.
- Players can always change the settings that are about comfort: units, clock, text size, colour palette, numbers, streamer mode, reduced motion, seatbelt sounds, screen area, cinematic bar height.
- "Go back to the config.lua default" removes the published layout and rules.

The server checks the ace permission on every request and rebuilds the layout from known fields before it is stored or sent on.

You can also stay with files only: `Config.DefaultPreset`, `Config.DefaultSettings` and `Config.Lock`.

## Configuration

Every option in `config.lua` has a comment. The ones most servers touch:

| Option | What it does |
|---|---|
| `Config.DefaultPreset` | `kerbside`, `quiet`, `cockpit`, `touring`, `logbook`, `circuit` |
| `Config.Lock` | lock the layout, single elements, or limit styles |
| `Config.Storage` | `auto` uses oxmysql when it runs, otherwise the server's built-in key-value store |
| `Config.SyncLayouts` | also keep personal layouts on the server, per character. The server's copy wins |
| `Config.Seatbelt.mode` | `auto`, `builtin`, `external` (another script handles the belt) or `off` |
| `Config.Stress` | stress on QBCore and Qbox without qb-hud / qbx_hud |
| `Config.Fuel.source` | `auto` finds ox_fuel, LegacyFuel, ps-fuel, cdn-fuel or the game's own fuel |
| `Config.Odometer.ownedOnly` | save only vehicles that belong to players |
| `Config.Hide.states` | player state bags that hide the HUD while true |
| `Config.MinimapShape` | experimental, off by default, see below |

With oxmysql two tables are created: `cdr_hud_pro_data` and `cdr_hud_pro_odometer`. No SQL file to import.

**Look:** colours, plates and fonts are variables in `web/css/tokens.css`. Fonts are bundled (SIL Open Font License, `web/fonts/OFL.txt`); nothing is loaded from the internet.

## Keys and commands

| | Default |
|---|---|
| Editor | `/hud`, key can be set by each player |
| Cinematic mode | `/cinematic`, key can be set by each player |
| Seatbelt | `B` |
| Cruise control, speed limiter | no key by default, each player sets one |

Players change keys in Settings > Key Bindings > FiveM.

In the editor: arrow keys move the selected element by 1, with Shift by 10. `+` and `-` resize, `H` or Delete hides, Ctrl+Z / Ctrl+Y undo and redo, Alt while dragging switches snapping off, Esc goes back.

## For developers (client exports)

All exports can be called at any time, also before the HUD has loaded. Gauges and hide requests are removed when the resource that made them stops.

```lua
-- Visibility. Each resource has its own request: the HUD returns when all of them called show().
exports.cdr_hud_pro:hide()
exports.cdr_hud_pro:show()
exports.cdr_hud_pro:isHidden()                 -- boolean

exports.cdr_hud_pro:setCinematic(true)         -- bars, no HUD, no minimap
exports.cdr_hud_pro:isCinematic()
exports.cdr_hud_pro:openEditor()

-- Your own gauge in the status group
local ok, reason = exports.cdr_hud_pro:addGauge({
    id = 'battery',            -- a-z, 0-9, _  (max 24, starts with a letter)
    label = 'Battery',         -- max 32 characters
    icon = 'battery',          -- see the list below
    color = '#9ccb57',         -- optional
    value = 80,                -- 0 to 100
    warn = 20,                 -- alert at or below this value
    rising = false,            -- true: high is bad, alert at or above `warn`
    rule = 'always',           -- 'always' | 'idle' (hide while there is nothing to report) | 'low'
})                             -- reason: 'bad_id' or 'too_many' (Config.MaxCustomGauges)
exports.cdr_hud_pro:updateGauge('battery', 64)  -- cheap, sent with the next HUD update
exports.cdr_hud_pro:removeGauge('battery')

exports.cdr_hud_pro:getSettings()              -- copy of the player's layout: { v, set = {...}, el = {...} } or nil

exports.cdr_hud_pro:isSeatbeltOn()             -- belt or harness
exports.cdr_hud_pro:setSeatbelt(true)
exports.cdr_hud_pro:setHarness(true)
```

Icons: `star leaf flask thermometer sleep battery timer skull health armour hunger thirst stress stamina oxygen fuel engine radio cash`

State bags the HUD reads:

| Bag | Used for |
|---|---|
| `LocalPlayer.state.proximity` `{ index, distance }`, `.radioChannel` | voice (pma-voice sets these) |
| `LocalPlayer.state.seatbelt`, `.harness` | belt light. In `builtin` mode the HUD sets `seatbelt` itself |
| `LocalPlayer.state.hunger`, `.thirst`, `.stress` (0 to 100) | needs on Qbox and on servers without a framework |
| `Entity(vehicle).state.fuel` | fuel (ox_fuel sets this) |
| `Entity(vehicle).state.cdr_odo` | odometer in metres, written by the server only |

Server export for scripts that change number plates (odometers are stored by plate; call it in a thread):

```lua
exports.cdr_hud_pro:moveOdometer('OLD 123', 'NEW 456')
```

Two vehicles with the same plate share one odometer.

Example, a hide while your own menu is open:

```lua
RegisterNUICallback('menuOpened', function(_, cb) exports.cdr_hud_pro:hide() cb({}) end)
RegisterNUICallback('menuClosed', function(_, cb) exports.cdr_hud_pro:show() cb({}) end)
```

## Performance notes

- One update thread: every 200 ms on foot, 100 ms in a vehicle, 500 ms while hidden (`Config.Interval`). Only values that changed are sent; while nothing changes, nothing is sent.
- Per-frame loops exist only while a fastened belt blocks the exit key, and while cruise control holds the accelerator.
- The interface runs an animation loop only while a needle or scale is moving, and stops when the HUD is hidden.
- Framework data comes from events, not from asking the framework in a loop.
- The odometer is one server loop every two seconds over connected drivers.

## Troubleshooting

- **The HUD does not appear.** Check that ox_lib starts before it. On Qbox/QBCore the HUD waits for `LocalPlayer.state.isLoggedIn`. A resource may have called `hide()`; `exports.cdr_hud_pro:isHidden()` tells you.
- **Two speedometers or two seatbelt sounds.** Another HUD or belt script is running. Remove it, or set `Config.Seatbelt.mode = 'external'`.
- **No Server tab in the editor.** The `add_ace` line is missing, or your player is not in that group. Reconnect after changing it.
- **Hunger and thirst are missing on ESX.** They come from esx_status. Without it these gauges stay hidden.
- **Voice is missing.** It needs pma-voice or another script that fills `LocalPlayer.state.proximity`.
- **The odometer stays at 0 or is missing.** It needs OneSync. With `ownedOnly = true` only vehicles found in `player_vehicles` / `owned_vehicles` are remembered after they despawn.
- **Fuel is wrong.** Force the source in `Config.Fuel.source`.
- **An electric addon car shows a pump.** Add its spawn name to `Config.Fuel.electric`.
- **An element sits on the minimap.** Its outline in the editor turns red there. Drag it next to the minimap and it docks to it.

## Tested

Static checks of every native call against the native reference, logic tests, the interface in ten languages and five screen formats, and resource start plus a server self-test on FXServer with Qbox, QBCore and ESX.

## FiveM for GTAV Enhanced

The server side starts and passes our self-tests on FiveM for GTAV Enhanced (server build 182) with Qbox. The part that runs on the player's PC has not been tried there yet.

Moving a server from Legacy? Run Cfx's kvdb-migrator, or layouts saved with this script are gone.

## Quick check after installing

Five minutes on your own server, because other scripts can change these things:

- drive, fly and take a boat once: gear, warning lights, landing gear and anchor
- seatbelt, cruise control and speed limiter
- the outline of the minimap in the editor, mostly on ultrawide screens
- your fuel script and voice script on the HUD
- import from the free cdr_hud, if your players used it

The other minimap shapes are experimental and off by default.

If something looks wrong, tell us on Discord with your game build and screen resolution: https://discord.gg/N7MJxzhPAS

## Licence key
The licence key comes with your purchase. Put `set cdr_license_key "KEY"` in your server.cfg **before** `ensure cdr_hud_pro` (use `set`, not `setr`). One key per server. If you run several of our scripts you can use one key per resource with `set cdr_license_key_<resource> "KEY"`. The script validates the key online when it starts; without a valid key it prints a message and stops. If our licence server cannot be reached, a key that was confirmed on your server in the last 14 days keeps working. The server needs outbound HTTPS. The script reads the current address of our licence server from a small file on GitHub (`raw.githubusercontent.com`, or `z27mohammed.github.io` if that fails), so GitHub sees the IP address of your game server, but never your key. Problems: https://discord.gg/N7MJxzhPAS (terms: LICENSE.txt in the download).

## Changelog
### 1.1.1 (2026-12-30)
- The licence check finds our server also after it has moved. Please update before 13 January 2027: older versions cannot confirm a key after that. Nothing else has changed, your key and your `config.lua` stay the same.

### 1.1.0 (2026-12-28)
- Seven new languages: Deutsch, Français, Español, Português (Brasil), Türkçe, Polski, Nederlands. Set them with `setr ox:locale`, for example `"de"` or `"pt-br"`. Better wording? Tell us on [Discord](https://discord.gg/N7MJxzhPAS).
- Amounts and distances are written the way the language does it: 1.250 and 1,5 m in German, 1 250 in French and Polish.
- Aircraft and boat instruments show Turkish and Polish words in Overpass, because B612 Mono does not have all their letters.
- Fixed: a long word for fuel pushed the odometer out of the number plate speedometer (Italian too), and messages with two lines were cut in the editor.
- The licence check asks again when an answer gets lost.
- Old config files keep working.

### 1.0.0
- First release.

## Italiano
Un HUD che i giocatori riorganizzano dentro il gioco: trascinano ogni elemento, cambiano stile e colori. Tu imposti il layout predefinito e le regole. Interfaccia in italiano. **[Provalo nel browser](https://z27mohammed.github.io/cedar-demos/hud-pro/it/)**

## العربية
<div dir="rtl">

واجهة يعيد اللاعبون ترتيبها داخل اللعبة: يسحبون كل عنصر ويغيّرون الأنماط والألوان. وأنت تحدد الإعداد الافتراضي والقواعد. الواجهة بالعربية ومن اليمين إلى اليسار. **[جرّبه في متصفحك](https://z27mohammed.github.io/cedar-demos/hud-pro/ar/)**

</div>

## More from Cedar Scripts
All demos: https://z27mohammed.github.io/cedar-demos/ · Free scripts: [cdr_hud](https://github.com/z27mohammed/cdr_hud), [cdr_deathscreen](https://github.com/z27mohammed/cdr_deathscreen), [cdr_busking](https://github.com/z27mohammed/cdr_busking), [cdr_loading](https://github.com/z27mohammed/cdr_loading), [cdr_fireworks](https://github.com/z27mohammed/cdr_fireworks), [cdr_skyline](https://github.com/z27mohammed/cdr_skyline), [cdr_pocket](https://github.com/z27mohammed/cdr_pocket), [cdr_chat](https://github.com/z27mohammed/cdr_chat), [cdr_boombox](https://github.com/z27mohammed/cdr_boombox), [cdr_chess](https://github.com/z27mohammed/cdr_chess)

Text and pictures © Cedar Scripts. The code examples may be used freely in your own scripts.
