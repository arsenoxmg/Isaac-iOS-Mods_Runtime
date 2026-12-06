# RC8 Per-Mod Checks: What to Look For

Derived strictly from each mod's own files (`metadata.xml`, registered `ModCallbacks`, referenced items/trinkets/cards/entities, resource folders) and `resources/ModDescriptions.json` / `resources/ModCuration.json`.

| Mod | Default | Category | Registered / Resources | What to look for |
|---|---|---|---|---|
| (REP) Faster Animations | ON | qol | metadata only | Category: qol |
| 3d items | ON | looks | callbacks: MC_POST_GAME_STARTED, MC_POST_PICKUP_RENDER, MC_POST_EFFECT_INIT, MC_POST_EFFECT_RENDER; dirs: gfx, content | spawn/check: Effect, Pickup, Player, Ipecac; [h2] Update [/h2] [h3] Tier 4 items (19/41) [/h3] 27/06/2025 Add Glitched Crown's 3D rotation and SD animations. 21/06/2025 Add Rock Bottom' |
| [REP+] reHUD [Forked] | ON | hud | callbacks: MC_POST_GAME_STARTED, MC_PRE_GAME_EXIT, MC_POST_UPDATE, MC_POST_RENDER; dirs: gfx | spawn/check: Esau Jr, Familiar; Item tracker; optional timer in MCM (off by default on iOS) |
| [REP+] Rooms Galore! Definitive Edition | OFF | gameplay | callbacks: MC_NPC_UPDATE, MC_POST_NPC_RENDER, MC_POST_NPC_INIT; dirs: gfx, content | After 5 months of grueling work, I bring you Rooms Galore! Definitive edition. The Third (and final?) entry to the Rooms Galore Trilogy, Roo |
| Achievement Portraits | ON | menus | metadata only | Category: menus |
| Actually Tinted Rocks v2 | ON | looks | dirs: gfx | An update to an older mod of mine for Afterbirth+. All this mod does is make tinted rocks far more distinct. They have a highlighted &quot;x |
| Angels drop items in Greed Mode | ON | gameplay | callbacks: MC_POST_PICKUP_INIT | spawn/check: Pickup; Angels killed in Greed Mode drop an Angel Room item, as they drop key pieces in the main game. |
| angels drop items with a small fix | OFF | gameplay | callbacks: MC_POST_NEW_ROOM, MC_POST_NPC_DEATH, MC_PRE_ENTITY_SPAWN, MC_POST_GAME_STARTED | spawn/check: Uriel, Key Piece 1, Gabriel, Key Piece 2, Pickup; Does the same as Angels drop items in Greed Mode |
| Bestia NSFW | OFF | nsfw | 18+ | 18+ |
| Better Character Menu | OFF | menus | dirs: gfx | PC character menu: iOS fit leaves out what does not match |
| Better Stompy | ON | gameplay | metadata only | Category: gameplay |
| Boss Rush Wave Counter [Rep \| AB+] | ON | hud | callbacks: MC_POST_GAME_STARTED, MC_PRE_GAME_EXIT, MC_POST_NEW_LEVEL, MC_POST_NEW_ROOM | Shows the current Boss Rush wave (1/15) at the top right of the screen. |
| Colored Menu Item Icons | ON | menus | metadata only | Ever look at your items in the pause menu just to be appalled by how ugly they are? I sought to fix that! All menu icons of items and bosses |
| Coming Down: Stomps | ON | looks | dirs: gfx | Coming Down: Stomps adds high-visibility visual tells to all stomp attacks, tested to work in areas with messy, black floors, or in dark roo |
| Completion Mark Reminder | ON | menus | Completion marks on the pause screen (not with a Trophy Shelf) | Completion marks on the pause screen (not with a Trophy Shelf) |
| Custom Stage API | OFF | libraries | Needed by Fiend Folio and Deliverance (turned ON with them) | Needed by Fiend Folio and Deliverance (turned ON with them) |
| Da Rules | OFF | tools | callbacks: MC_POST_RENDER, MC_POST_GAME_STARTED, MC_POST_TEAR_RENDER, MC_POST_ENTITY_REMOVE; dirs: gfx, music, content | spawn/check: Fool, Magician, High Priestess, Empress, Emperor; Sandbox / cheat menu |
| Damn, Fiend Folio: RELOADED | OFF | content | Beta on iOS: parts of it do not run yet; turns Custom Stage API ON | Beta on iOS: parts of it do not run yet; turns Custom Stage API ON |
| Dark Mode | OFF | menus | Dark menus (PC art; pick one dark mode) | Dark menus (PC art; pick one dark mode) |
| Deal Visual Change | ON | hud | metadata only | Category: hud |
| Deliverance | OFF | content | Beta on iOS: parts of it do not run yet; turns Custom Stage API ON | Beta on iOS: parts of it do not run yet; turns Custom Stage API ON |
| Dream Catcher Cutscene | ON | looks | metadata only | Category: looks |
| Echo Chamber Guide | ON | hud | metadata only | Category: hud |
| Encyclopedia | OFF | tools | Opens with keyboard keys | Opens with keyboard keys |
| Enhanced Boss Bars | ON | hud | callbacks: MC_POST_NPC_RENDER, MC_HUD_RENDER, MC_POST_RENDER, MC_POST_GAME_STARTED; dirs: gfx | spawn/check: Effect, Spider Mod; Replaces the boss health bar with themed bars, one per boss, with icons and damage flashes. |
| Extra animated portraits | ON | looks | metadata only | Category: looks |
| Fair Multiplier Fix | ON | gameplay | callbacks: MC_POST_RENDER, MC_POST_PEFFECT_UPDATE, MC_POST_GAME_STARTED, MC_POST_NEW_ROOM | spawn/check: Golden Flag, Projectile, Bombdrop, Crickets Head, Magic Mushroom; Makes Cricket's Head and Magic Mushroom multiply damage together instead of only one counting. |
| Fancy Menu Portraits[RGON] | OFF | menus | Character screen portraits with Chinese text | Character screen portraits with Chinese text |
| Found HUD in The Beast | ON | hud | metadata only | Category: hud |
| Fox's Champion Resprites | ON | looks | dirs: gfx | A mod created to enrich the visuals of the game in the form of changing the version of the champion mobs to make them look unique. While onl |
| Garry's Mod Death Animation | ON | looks | dirs: gfx, sfx | The mod draws its own Isaac ragdoll for every character |
| GlitchedChoice | ON | gameplay | metadata only | Category: gameplay |
| GoodTrip [Fixed] | ON | qol | callbacks: MC_POST_GAME_STARTED, MC_PRE_GAME_EXIT, MC_USE_ITEM, MC_USE_CARD | spawn/check: Player, Familiar; Opens a touch map of the floor: tap a visited room to travel there. |
| Greed Wave Counter | ON | hud | callbacks: MC_POST_RENDER | Shows the current Greed Mode wave and the total next to the HUD. |
| Hanging Dream Catcher | ON | looks | callbacks: MC_POST_NEW_ROOM, MC_POST_UPDATE | With Dream Catcher, the next floor's item and boss preview hangs in the cleared boss room. |
| Hell&Heaven Taker! | OFF | looks | Turns angel and devil bosses into anime girls | Turns angel and devil bosses into anime girls |
| HUD Full Color | ON | hud | dirs: gfx | Category: hud (resources: gfx) |
| hud restyle (+more) | OFF | hud | PC HUD art: parts of it do not fit the iOS HUD | PC HUD art: parts of it do not fit the iOS HUD |
| Improved Chargebars | ON | hud | dirs: gfx | [h1] Improved Chargebars! [/h1] This mod changes the UI sprites of the Chargebars, making them unique and fancy. [h1] ---------- Mod Compati |
| Indicator | ON | hud | metadata only | Category: hud |
| IOSTimerfix | ON | hud | metadata only | Category: hud |
| Isaac Reflourished! [RGON+] | OFF | qol | callbacks: MC_POST_TEAR_INIT, MC_POST_NPC_INIT, MC_NPC_UPDATE, MC_USE_ITEM | spawn/check: Bobby Bomb, Blood Bombs, Sad Bombs, Butt Bombs, Glitter Bombs; Large visual overhaul: new looks for items, enemies, effects and UI. |
| Isaac Ultra Dark Mode [Rep+] | OFF | menus | Darker menus (PC art; pick one dark mode) | Darker menus (PC art; pick one dark mode) |
| Lewd Delirium | OFF | nsfw | 18+ | 18+ |
| lewd health bar | OFF | nsfw | 18+ | 18+ |
| Lewd Siren | OFF | nsfw | 18+ | 18+ |
| Madoka-themed angel and devil rooms | OFF | looks | Anime angel and devil statues and bosses | Anime angel and devil statues and bosses |
| maggy's toy box | OFF | nsfw | 18+ | 18+ |
| Mantle Rework | ON | gameplay | callbacks: MC_POST_PLAYER_INIT, MC_PRE_GAME_EXIT, MC_POST_NEW_LEVEL, MC_POST_GAME_STARTED; dirs: gfx, content | spawn/check: Player, Holy Mantle, Blanket, Wooden Cross, Holy; This mod touches up a number of features related to the various sources of Holy Mantle-like effects in the base game. The exact changes this |
| MgTexture | OFF | looks | Turns some bosses into monster girls | Turns some bosses into monster girls |
| miniMAPI | OFF | libraries | Replaces the game's minimap | Replaces the game's minimap |
| Missing Costumes | ON | looks | callbacks: MC_POST_PLAYER_INIT, MC_POST_PLAYER_RENDER | spawn/check: Anti Gravity, Pact, Bar Of Soap, Blue Cap, Charm Vampire; Adds costumes to items that change nothing on Isaac's look in the base game. |
| Mod Config Menu Pure | ON | libraries | callbacks: MC_INPUT_ACTION, MC_POST_GAME_STARTED, MC_POST_UPDATE, MC_POST_RENDER | spawn/check: Projectile, Bombdrop; The settings menu other mods plug into. |
| New Regret Pedestals | OFF | looks | callbacks: MC_POST_EFFECT_INIT, MC_POST_NEW_ROOM, MC_POST_UPDATE, MC_POST_RENDER | spawn/check: Glowing Hour Glass; An item you leave behind when choosing another keeps a ghost of itself on its pedestal. |
| pause menu  trophy shelf fix | OFF | menus | Hides the pause menu the iOS pause screen needs | Hides the pause menu the iOS pause screen needs |
| POG for Good Items | ON | looks | callbacks: MC_PRE_GAME_EXIT, MC_POST_GAME_STARTED, MC_POST_UPDATE, MC_POST_NEW_ROOM | spawn/check: D6, Eternal D6, D100, D Infinity, Blank Card; Isaac makes the POG face when a quality 4 item is in the room. |
| Range fix for Bag of Crafting | ON | gameplay | callbacks: MC_POST_KNIFE_UPDATE | This mod fixed the range issue of Bag of Crafting, which makes BOC hard to use on high range. |
| Range fix for Bones & Sword | ON | gameplay | callbacks: MC_POST_KNIFE_UPDATE | This mod fixed the range issue of Bone club, Donkey Jaw bone, Notched Axe and Spirit Sword, which makes them hard to hit near enemies on hig |
| Runs Continue Past Mother | ON | gameplay | callbacks: MC_POST_NPC_DEATH, MC_PRE_SPAWN_CLEAN_AWARD, MC_POST_UPDATE, MC_POST_NEW_LEVEL | spawn/check: Effect, Strange Key, Mother, Delirium, Mama Mega; Tired of getting a powerful run to Mother, and having to end the run there? Or want one fewer run to get a character's completion marks? Thi |
| Runs Continue Past Mother in Greed Mode | ON | gameplay | callbacks: MC_POST_GAME_STARTED, MC_PRE_GAME_EXIT, MC_POST_NEW_ROOM, MC_POST_PICKUP_INIT | spawn/check: Mother, Effect; This mod is based on [url=https://steamcommunity.com/sharedfiles/filedetails/?id=2493403665]Runs Continue Past Mother[/url]. It allows you t |
| Seed Finder | OFF | tools | callbacks: MC_POST_NEW_LEVEL, MC_POST_GET_COLLECTIBLE, MC_POST_UPDATE, MC_POST_RENDER | spawn/check: Pickup; Needs a keyboard (T key) |
| Semitransparent Vasculitis Tears | ON | qol | metadata only | Category: qol |
| Sharp Plug Indicator [Rep] | ON | hud | callbacks: MC_POST_RENDER | spawn/check: Sharp Plug; With Sharp Plug, shows how many hearts the next active item use will cost. |
| Silent Dog Tooth | ON | qol | callbacks: MC_POST_RENDER, MC_POST_NEW_ROOM | spawn/check: Dog Tooth; With Dog Tooth, a silent on-screen sign replaces the howl when a room hides a secret room or a crawl space. |
| Spindown Dice Preview (Reupload) | ON | hud | metadata only | Category: hud |
| Stats+ | ON | hud | metadata only | Category: hud |
| The Reshading of Issac! | OFF | looks | Recolours every character and costume | Recolours every character and costume |
| The Specialist for Good Items | ON | looks | callbacks: MC_PRE_GAME_EXIT, MC_POST_GAME_STARTED, MC_POST_UPDATE, MC_POST_NEW_ROOM | spawn/check: Binky; Isaac does the Specialist dance, with music, when a quality 4 item is in the room. |
| Time Machine PLUS | ON | gameplay | metadata only | Category: gameplay |
| Trophy Shelf Completion Marks | OFF | menus | PC pause layout: does not fit the iOS pause screen | PC pause layout: does not fit the iOS pause screen |
| Trophy Shelf Completion Marks [REP+] | OFF | menus | PC pause layout: does not fit the iOS pause screen | PC pause layout: does not fit the iOS pause screen |
| True Random Character | ON | gameplay | metadata only | Category: gameplay |
| Ugh for Bad Items | ON | looks | callbacks: MC_PRE_GAME_EXIT, MC_POST_GAME_STARTED, MC_POST_UPDATE, MC_POST_NEW_ROOM | Isaac makes a disgusted face when a quality 0 item is in the room. |
| unintrusive pause menu | OFF | menus | dirs: gfx | Hides the pause menu the iOS pause screen needs |
| Unique Birthrights | ON | looks | callbacks: MC_POST_PICKUP_UPDATE, MC_POST_UPDATE | Birthright looks different on its pedestal for each character. |
| Unlocks Reminder | ON | menus | metadata only | Category: menus |
| ur gay | OFF | nsfw | 18+ | 18+ |
| Very Haunted Chests | ON | looks | metadata only | Makes haunted chests more visible and crusty. |
| Visible Cards Redux | ON | qol | metadata only | Category: qol |
| Visible Challenge Unlocks | ON | menus | dirs: gfx | You just started a new save file but you have no idea which challenge to complete first to unlock your desired item? This mod allows you to  |
| Visible Dark Esau | ON | qol | metadata only | Category: qol |
| Visible Options! | ON | qol | metadata only | Category: qol |
| visible popups | OFF | qol | Replaces the item / floor name popup banner | Replaces the item / floor name popup banner |
| Wider mods menu | OFF | menus | PC Mods menu art; iOS uses its own Mods page | PC Mods menu art; iOS uses its own Mods page |
| WoB isaac's secret stash +18 | OFF | nsfw | 18+ | 18+ |
| WoB: Isaac's Secret Stash | OFF | nsfw | 18+ | 18+ |
