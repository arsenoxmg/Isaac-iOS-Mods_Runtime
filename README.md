# Isaac iOS Mod Runtime

Run PC mods in **your own copy** of *The Binding of Isaac: Rebirth* for iOS (version 1.4, build 9), with a
REPENTOGON-compatible mod API. Unofficial fan project. No game files, no IPA and no Workshop mods are in this repository
or in its releases: you patch the game you bought and add the mods you choose.

- **What works:** [STATUS.md](STATUS.md) (one page).
- **Mods already checked:** [KNOWN-MOD-ISSUES.md](KNOWN-MOD-ISSUES.md).
- **Getting mods** (with or without Steam) and putting them on the iPhone: [GETTING-MODS.md](GETTING-MODS.md).
- **Get it:** the patcher zip under **Releases** (each release lists its SHA-256). Directions are inside the zip.
- **A mod does not work?** [REPORT-A-MOD.md](REPORT-A-MOD.md), then **Issues › New issue**. One mod per ticket, with its
  Workshop id and the log zip.
- **What changed:** [CHANGELOG.md](CHANGELOG.md).

## What it is

A library that is added to your own game file. It runs the mods' Lua code, serves their art, music and sounds, adds a
PC-style Mods menu with mod settings, and never writes the game's save files. Every feature has a switch; a feature
that makes the game close during start-up is switched off by itself at the next launch.

"REPENTOGON-compatible" means the mod API follows REPENTOGON's documentation where the iOS game allows it. It is not
REPENTOGON, shares no code with it, and does not change the game's own code: what cannot be done that way answers
"unavailable on iOS" instead of pretending.

## Rules of this repository

- Never post or ask for the game, an IPA, or anyone's Workshop mod files. Such tickets are closed.
- Mod authors keep their rights: this project loads the mods you install, it does not redistribute them.

Credits and licences: [CREDITS.md](CREDITS.md), [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt), `LICENSES/`.
