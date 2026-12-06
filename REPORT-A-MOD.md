# Report a mod that does not quite work

Each release candidate (RC) is followed by a release that fixes the reported mods. A good report is one mod, its Workshop id
and the log.

## Before you report

1. Look the mod up in `KNOWN-MOD-ISSUES.md` (shipped next to this file). If its problem is listed under **Known on iOS**,
   it is already tracked.
2. On the in-game **Mods** page, select the mod. Its page shows:
   - **Conflict:** another ON mod replaces the same files. Turn one of them OFF first. Many "broken" mods are two mods
     fighting over the same picture or menu.
   - **PC menu files left out:** the mod's PC menu or HUD art does not fit the iOS screens, so the runtime leaves those
     files out. The rest of the mod still works. To force the PC files anyway, put an empty file named `keep-pc-menus.it`
     in the mod's folder.
   - **Workshop id:** the number you put in the report.
3. Try the mod alone: turn the other mods OFF, restart the game and check again.

## Open a ticket

On the project's GitHub page: **Issues › New issue › "A mod does not work"**. Fill in:

- **Workshop id** of the mod (on its Mods page, in the Steam Workshop address `…?id=1234567890`, or in the mod folder's
  `metadata.xml` as `<id>`). One mod per ticket.
- **Mod name and version** (the version is in `metadata.xml` too).
- **What happens** and **what should happen**: "the boss bar is missing", "the game freezes when I pick up X", …
- **The log:** in the game, open the Mods page, select the mod and tap **LOGS** (top right of its page). This copies a text digest and writes an
  `IsaacLua-Logs-*.zip` in **Files › Isaac**. Attach the zip, or paste the digest. Every mod's entry in it names its
  `workshopId`. The logs hold game and mod state only, with no save files and no Apple ID. Look through them before you post.
- **Your device and iOS version**, and the runtime release (the patcher's receipt JSON names it).

Never attach your IPA or game files, and never ask for them. Tickets about getting the game from anywhere other than your
own purchase are closed.

## What happens next

Each ticket is matched to its Workshop id. The fix lands in the next release, together with the mod's entry in
`KNOWN-MOD-ISSUES.md`: its section, its conflicts and what is still not possible on iOS. Some PC features have no iOS
counterpart (REPENTOGON-only engine calls, keyboard-only menus). Those stay listed under **Known on iOS** with the reason.
