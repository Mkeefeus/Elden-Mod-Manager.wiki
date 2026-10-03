![Screenshot: the Settings page](settings-page.png)

# Folder Paths

- **Mods Folder Path** — where installed mod files live
- **Tools Folder Path** — where managed [tool](Tools) files live

Both are shown read-only with a **Browse** button. Changing either one **moves your existing files** to the new location automatically — the destination folder must be empty first.

> **Tip:** You can jump straight to these folders (plus the Elden Ring install folder and the app's AppData folder) from the **Go** menu in the menu bar — see [Getting Started](Getting-Started#the-menu-bar).

# General

- **Remember Last Page** — reopen the app on whichever page you had open last time, instead of always starting on Home (on by default).
- **Check for Mod Updates on Startup** — check Nexus Mods for newer versions of the mods you installed from there, and show an **Update Available** badge on any that have one (on by default). Turn it off and no mod update checks are made, so no badges are shown — see [Managing Mods](Managing-Mods#mod-updates).
- **Check for App Updates on Startup** — check whether a newer version of Elden Mod Manager has been released, and show an update notice in the footer if so (on by default).

These are app-wide preferences, not tied to any profile. Changes are saved immediately — the update-check switches take effect right away, while **Remember Last Page** applies the next time you open the app.

# Backup

- **Export Settings** — saves your folder paths and the General settings above to a `.json` file.
- **Import Settings** — loads those back in. If an imported path doesn't exist on the current machine, that particular path is skipped (with a warning) rather than applied — this restores _configuration_, not the mod/tool files themselves. Settings files exported by older versions of the app don't include the General settings; importing one leaves your current General settings unchanged.

This is different from [profile export/import](Profiles#exporting-a-profile), which covers a single profile's mod list, load order, and per-profile settings (including Launcher Settings — see [Profiles](Profiles#profile-specific-settings)) rather than app-wide paths.

> **Looking for Launcher Settings (Disable Boot Boost, Show Intro Logos, Skip Steam Init, Override Elden Ring Executable)?** They moved to the **Show Advanced** panel on the [Mods page](Managing-Mods), alongside the other per-profile launch settings — see [Profiles](Profiles#profile-specific-settings).
