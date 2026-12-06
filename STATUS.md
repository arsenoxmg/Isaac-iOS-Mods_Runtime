# Isaac iOS Mod Runtime 1.0.0-RC8: what works

Mac = tested on the Mac with the real mod files. Phone = seen on an iPhone. Nothing is called working on a phone without that.

| Area | State | Notes |
|---|---|---|
| Lua mods using the normal mod API | Works (Mac; many on phone) | Lua 5.4, all mods in one shared engine, each with its own ON/OFF switch |
| REPENTOGON API | Partly | 559 of 1937 members call the game for real; the rest are derived from game data or answer "unavailable on iOS" |
| Callbacks | Partly | The game's own events are delivered; callbacks that need code patching (not done here) are listed in the docs |
| Art, music and sound mods | Works (Mac) | Served per mod; PC menu/HUD art that does not fit the iOS screens is left out |
| Custom items, enemies, rooms (content XML, StageAPI content) | Not yet | Names resolve; the game does not know the new content |
| Mods menu, mod settings (Mod Config Menu), EID | Works | PC-style list + settings pages; under re-test on the phone in RC8 |
| Shaders, keyboard-only mods | No | A touch bar for mod hotkeys exists, untested on a phone |
| Saves, achievements | Untouched | The runtime never writes the game's save files |

| Performance | State |
|---|---|
| Normal play | 57–60 FPS in normal play with the default mods (iPhone, 2026-12-05, build Real-RC3) |
| Heavy "OP" runs | Being measured on the phone with the built-in stress test (DEBUG → FPS kit + 40 enemies) |

| Repentance+ and co-op | State |
|---|---|
| Repentance+ changes | 5 switches (void portal, Revelation, Mega Bean, 2Spooky, Seraphim); the full balance group is in progress |
| Mods marked [REP+] | Load on the Repentance engine; each is listed below with its state |
| Local co-op | Mod API per player tested on the Mac; a phone test needs two controllers |
| Online co-op | No: the iOS game has no network code (own project, `docs/ONLINE-COOP-PLAN.md`) |

## Mods checked (86)

| Group | Count | Which |
|---|---|---|
| Confirmed on a phone | 1 | Unique Birthrights |
| Worked on a phone in an earlier build; to re-test | 1 | Hanging Dream Catcher |
| Had a problem on the phone in an earlier build; fixed on the Mac, to re-test | 16 | (REP) Faster Animations, 3d items, Achievement Portraits, Better Stompy, Colored Menu Item Icons, Deal Visual Change, Extra animated portraits, Fair Multiplier Fix, GoodTrip [Fixed], Indicator, Sharp Plug Indicator [Rep], Trophy Shelf Completion Marks, Trophy Shelf Completion Marks [REP+], Unlocks Reminder, Visible Challenge Unlocks, Wider mods menu |
| Expected to work: ON by default, clean on the Mac, never tried on a phone | 37 | [REP+] reHUD [Forked], Actually Tinted Rocks v2, Angels drop items in Greed Mode, Boss Rush Wave Counter [Rep | AB+], Coming Down: Stomps, Completion Mark Reminder, Dream Catcher Cutscene, Echo Chamber Guide, Enhanced Boss Bars, Found HUD in The Beast, Fox's Champion Resprites, Garry's Mod Death Animation, GlitchedChoice, Greed Wave Counter … +23 more |
| Partly: known gaps (see `KNOWN-MOD-ISSUES.md`) | 12 | [REP+] Rooms Galore! Definitive Edition, Better Character Menu, Custom Stage API, Da Rules, Damn, Fiend Folio: RELOADED, Deliverance, Encyclopedia, Fancy Menu Portraits[RGON], Isaac Reflourished! [RGON+], miniMAPI, New Regret Pedestals, Seed Finder |
| OFF by default: alternates of another mod, quarantined, or 18+ | 19 | angels drop items with a small fix, Bestia NSFW, Dark Mode, Hell&Heaven Taker!, hud restyle (+more), Isaac Ultra Dark Mode [Rep+], Lewd Delirium, lewd health bar … +11 more |

## A mod nobody tested: what to expect

| Kind of mod | Expect |
|---|---|
| Only art, music or sounds | Works |
| Lua with the normal mod API (items' effects, HUD extras, quality of life) | Mostly works |
| Needs REPENTOGON for a lot of things | Partly: what is missing says so in the log |
| Adds its own items, enemies, rooms, floors, characters | Not yet |
| Shaders, or needs a keyboard or mouse | No |

Report a mod: open a ticket with its Workshop id and the log zip (`REPORT-A-MOD.md`). Per-mod checks: `MOD-CHECKS-RC8.md`.
