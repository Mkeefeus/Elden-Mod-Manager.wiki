![Screenshot: the Settings page](settings-page.png)

# Folder Paths

- **Mods Folder Path** — where installed mod files live
- **Tools Folder Path** — where managed [tool](Tools) files live

Both are shown read-only with a **Browse** button. Changing either one **moves your existing files** to the new location automatically — the destination folder must be empty first.

> **Tip:** You can jump straight to these folders (plus the Elden Ring install folder and the app's AppData folder) from the **Go** menu in the menu bar — see [Getting Started](Getting-Started#the-menu-bar).

# Launcher Settings

These apply globally, no matter which profile is active:

- **Disable Boot Boost** — don't cache decrypted game files; increases every startup's load time (off by default)
- **Show Intro Logos** — show the game's intro logos on launch (off by default)
- **Skip Steam Init** — skip initializing Steam within the launcher (off by default)
- **Override Elden Ring Executable** — launch a different `eldenring.exe` instead of the one in your Steam install folder, useful for running a downpatched version of the game. Toggle it on, then **Browse** to pick the executable.

# Backup

- **Export Settings** — saves your mods/tools folder paths and launcher toggles to a `.json` file.
- **Import Settings** — loads those back in. If an imported path doesn't exist on the current machine, that particular path is skipped (with a warning) rather than applied — this restores _configuration_, not the mod/tool files themselves.

> **Note:** The Override Elden Ring Executable path is not included in Export/Import Settings — it's machine-specific and must be set up again on each machine.

This is different from [profile export/import](Profiles#exporting-a-profile), which covers a single profile's mod list, load order, and per-profile launch settings rather than app-wide paths and toggles.
