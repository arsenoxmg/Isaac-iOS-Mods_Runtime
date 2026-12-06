# Credits

## Isaac iOS Mod Runtime — by M.Sc. Arsenøx.mg

Everything below was made for this project by **M.Sc. Arsenøx.mg** (file-safe spelling: `M.Sc._Arsenox.mg`; shown in game as "by M.Sc. Arsenøx.mg" on the Mods page and as ARSENOX.MG where the font has only capitals).

- **Runtime core** (`IsaacLua.dylib`): the PC-mod Lua bridge (`src/IOSLua.c`, `resources/Bootstrap.lua`), the native
  readers and verified game calls (`src/*.c` / `src/NativeLoader.m`), the mod loader with crash guard and
  per-mod ON/OFF, the frame / update / render event bridge.
- **Mod compatibility layers**: every `resources/ApiExt_*.lua` (vanilla and REPENTOGON API gaps, load tolerance,
  transient errors, live resume, player casts, room features, item pools, pickup morph, MCM touch port, EBB defaults,
  Reflourished gaps, GoodTrip support, Dog Tooth diagnostics), `resources/JSON.lua` (independent JSON codec),
  `resources/Compatibility/*`.
- **Native menus**: the native Mods pane (two-panel menu, DESCRIPTION dropdown, credits bar, runtime options), the
  cog panel, `src/NativePane.c`, `src/ModMenu.m`, `src/ModMetadata.c`.
- **Diagnostics**: DIAG debug buttons (teleports, spawns), readouts (`READOUT` log lines), the state recorder
  (`rec-*.jsonl`), probes (stage lights, caustics, Dog Tooth, player update probe), `status.json` / `runtime.log`
  reporting, the mod harness matrix and coverage tools (`tools/`).
- **Runtime options**: touch item on HUD, mod render layer, menu move sound, daily run without Game Center (fake
  Game Center layer), Fair Multiplier OFF restore, and the other feature switches in the Mods pane.
- **Online daily board and MY DAILY RUNS** (`src/DailyBoard.c`, `src/DailyLog.c`, `src/DailyBoardStore.m`,
  `docs/DAILY-BOARD.md`): Steam's daily board shown read-only in the game's own leaderboard through the fake Game Center
  layer, and the encrypted private log of the player's own daily runs with the game's own character / item art.
- **Rep+ balance options** (`src/RepPlusNatives.c`, `src/RepPlusLive.c`, `resources/RepPlus.lua`): own
  implementation. Behaviour idea from the public README of **IsaacRepPlusiOS by n1cknam3l3ss** (no code used).
- **Startup** (`IsaacKeeperSeed.dylib`, `src/Keeper*`), the IPA patcher and packaging tools, the resource overlay
  pipeline (`tools/prepare_ios_resource_overlay.py`), host tests (`tests/`), documentation (`docs/`).
- **iOS adaptations of the bundled Workshop mods** (the changes only; the mods stay their authors' work, below).
- **The One** (`mods/TheOne/`, `docs/THE-ONE-DESIGN.md`): original transformation mod (The Mind + The Body + The Soul;
  streak, stat boost, Trinity aspect shots). A standard PC mod folder; not bundled into the app.

## Bundled Steam Workshop mods — by their authors

*The public patcher (clean-base profile, `docs/RELEASE-PATCHER.md`) bundles none of these mods. This table covers the private
build only; mods that users add themselves keep their authors' credit through each mod's own `metadata.xml`.*

Each mod's name, version, description and Workshop link come from its own `metadata.xml`; authors are in
`resources/ModCredits.json` (read from each Workshop page) and shown in the Mods pane's bottom bar. Where a bundled
copy differs from the original, only the iOS adaptation is M.Sc. Arsenøx.mg's.

| Mod | Workshop id | Author(s) |
|---|---|---|
| Enhanced Boss Bars | 2635267643 | Wofsauge, WitchAmy |
| POG for Good Items | 2490515687 | hippocrunchy |
| Boss Rush Wave Counter | 2492654252 | Kanye East |
| Ugh for Bad Items | 2493551842 | Digital Unity, hippocrunchy |
| Hanging Dream Catcher | 2518709898 | Mighty |
| Missing Costumes | 2529811350 | Onseshigo |
| The Specialist for Good Items | 2575911103 | Jiftoo, Bombers Kid, Mr. Headcrab |
| Unique Birthright Sprites | 2690434875 | LittleGoth |
| Silent Dog Tooth | 2802185677 | I'm a little pea |
| GoodTrip [Fixed] | 2916069863 | 双笙子佯谬 |
| Sharp Plug Indicator [Rep] | 2962450550 | spaghetti ware |
| Angels drop items in Greed Mode | 3056943792 | Not Fred |
| Greed Wave Counter | 3402803423 | 213yuuki |
| Isaac Reflourished! [RGON+] | 3655824749 | Stlkngne, ZERBI-XCVII, Thicco Catto, SWE4T & P1XELS, Kattack, Guantol |
| New Regret Pedestals | 3672070284 | LeiT |
| Fair Multiplier Fix | 3673587562 | StealthBlack |
| Mod Config Menu Pure | 3680349610 | t33ot |

Workshop mods carry no licence; they are not redistributable by others (see `tools/build_release_package.py`).

## Other third-party work

- **Lua 5.4.8** — Lua.org, PUC-Rio. MIT. Unmodified official source in `vendor/lua-5.4.8`
  (`THIRD-PARTY-NOTICES.txt`, `release/LICENSES/Lua-5.4.8-MIT.txt`).
- **emp0ry** — MIT: IsaacDebugConsoleiOS (Console, `IsaacDebugConsole.dylib`; the runtime's console bridge follows
  its public API), IsaacFixes (`IsaacFixes.dylib`), the IsaacExternalItemDescriptionsiOS bridge
  (`IsaacExternalItemDescriptions.dylib`), IsaacSteamSynciOS (`IsaacSteamSynciOS.dylib`). Notices in the app's
  `ModNotices/` and `Frameworks/*LICENSE.txt`, `release/LICENSES/emp0ry-MIT.txt`.
- **External Item Descriptions** data — **wofsauge and contributors** (Workshop 836319872), used with permission from
  the original EID author (`resources/EID-ATTRIBUTION.txt`, `Frameworks/IsaacEID.bundle/THIRD_PARTY_NOTICES.md`).
- **Daily leaderboard data: Steam Community (Valve), read-only** — public `steamcommunity.com/stats/250900/leaderboards`
  pages, fetched only with the default-OFF "online-daily-board" switch; player names are those players' public Steam
  profile names. Nothing is uploaded.
- **PixelMplus** font — itouhiro and the M+ FONTS PROJECT (EID bundle notices).
- **The Binding of Isaac: Repentance** — Edmund McMillen / Nicalis. No game files are claimed; this is an
  unofficial fan project. No REPENTOGON code is included (REPENTOGON is GPL-2.0).
