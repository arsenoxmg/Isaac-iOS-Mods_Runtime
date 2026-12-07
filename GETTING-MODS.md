# Getting mods

Mods belong to their authors. Get them from where the author publishes them. You need your own copy of the game.

## With a Steam account that owns The Binding of Isaac: Rebirth

The Workshop id is the number at the end of the mod's page address (`...?id=1234567890`).

**On a PC with the game installed**
1. Open the mod's Workshop page and press **Subscribe**.
2. Start the game once; Steam downloads the mod.
3. Take the folder `steamapps/workshop/content/250900/<Workshop id>/` from your Steam library:
   - Windows: `C:\Program Files (x86)\Steam\steamapps\workshop\content\250900\`
   - Steam Deck / Linux: `~/.local/share/Steam/steamapps/workshop/content/250900/`

**Without installing the game (any Mac or PC): SteamCMD, Valve's free command-line Steam**
1. Install SteamCMD: <https://developer.valvesoftware.com/wiki/SteamCMD>
2. Run: `steamcmd +login <your Steam name> +workshop_download_item 250900 <Workshop id> +quit`
   (Steam Guard asks for your code.)
3. The mod is in SteamCMD's `steamapps/workshop/content/250900/<Workshop id>/`.

## Without a Steam account

- Use mods their authors publish outside Steam (GitHub, the author's site or Discord): a folder with `metadata.xml`.
- SteamCMD's anonymous login cannot download Isaac Workshop mods; it needs an account that owns the game.
- Do not use Workshop "downloader" websites: they copy authors' work without permission, and the files can be altered.

## Put a mod on the iPhone

1. The mod folder must have `metadata.xml` at its top. Unzip it first if needed.
2. Copy the folder into the game's `mods` folder:
   - on the iPhone: **Files** › **On My iPhone** › the game › `mods`
   - from a Mac: **Finder** › your iPhone › **Files** › the game › `mods`
   - (make the `mods` folder if it is not there)
3. Restart the game and turn the mod **ON** on the Mods page.
4. Check [KNOWN-MOD-ISSUES.md](KNOWN-MOD-ISSUES.md) and [STATUS.md](STATUS.md). A mod that misbehaves:
   [REPORT-A-MOD.md](REPORT-A-MOD.md).

Never share the game, an IPA or other people's mod files.
