# GuthNet Mod Manager

Get everyone in your group onto the same mods. The host shares a code, everyone else pastes it in, and their mod setup is changed to match.

Supported today:

- **Euro Truck Simulator 2** and **American Truck Simulator**: rewrites your profile's mod load order to match a convoy host's, and browses and subscribes to Workshop mods for you.
- **Ready or Not**: switches the mods in your game folder on and off, and installs mod.io mods with no mod.io account.

For the truck sims it only edits the mod list in your profile. It backs the profile up before every write and can't touch your money, XP, savegames, keybinds or settings.

> **Alpha.** This is an early test build. Expect rough edges, and tell Guthan about anything that breaks.

## Install

1. Open the [releases page](https://github.com/guthnet/modmanager-releases/releases) and download **GuthNet.ModManager-win-Setup.exe** from the newest release.
2. Run it. If Windows says *"Windows protected your PC"*, click **More info → Run anyway**. The app isn't officially code-signed.
3. It launches after installation. Later, open it from **Start → GuthNet → Mod Manager**.

Needs Windows 10 or 11 (64-bit), and the game installed through Steam. Nothing else to install: .NET comes inside the app.

## Portable

Download **GuthNet.ModManager-win-Portable.zip**, unzip it anywhere and run **GuthNetModManager.exe**.

## Updates

The app checks for updates when it starts. When one is ready, click **Restart to update**.

Test builds (marked *Pre-release*) aren't offered as updates. To try a newer one, download its Setup.exe from the releases page and run it over the top; your settings and presets stay.

## Coming from Hitch

This app used to be called Hitch. Hitch won't update to it, so uninstall Hitch (**Settings → Apps → Installed apps → Hitch → Uninstall**) and install this instead. The first time it starts, it copies your Hitch presets and settings across. Hitch's own folder, `%APPDATA%\Hitch`, is left alone; delete it once you're happy. Share codes from Hitch still work.

## Your data

Your presets and settings are kept in `%APPDATA%\GuthNet\ModManager` and survive updates and uninstalling. Profile backups sit next to each `profile.sii`.

## Uninstall

**Settings → Apps → Installed apps**, find **Mod Manager**, click **Uninstall**.
