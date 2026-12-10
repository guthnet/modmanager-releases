# Mod Manager

Get everyone in your group onto the same mods. The host shares a code, everyone else pastes it in, and their mod setup is changed to match.

## Supported games

- Euro Truck Simulator 2
- American Truck Simulator
- Ready or Not
- Stardew Valley (with [SMAPI](https://smapi.io))

![Mod Manager](screenshots/home.png)

## Features

### Your games, down the left

Every game you've added gets a cover down the left; click one to switch to it. Drag the covers into the order you like, and right-click one to take it off. **+** adds another game: Mod Manager finds what's installed through Steam.

![Add a game](screenshots/add-a-game.png)

### Switching mods on and off

Every mod you have, with a switch each. Switching one off moves it out of the folder the game loads from; switching it on moves it back. Nothing is deleted. Pick a mod to see where it lives and open its page.

Mods installed by Vortex or a game's own mod.io menu are listed too, with their switches greyed out so those tools stay in charge. Turn on **Switch Vortex mods** or **Switch mod.io mods** in Settings to run everything from Mod Manager.

![Mods](screenshots/stardew.png)

### Share codes

**Copy share code** puts your setup on the clipboard, ready to paste into Discord. Whoever gets it clicks **Paste** and their mods change to match. Mods they're missing are listed with a way to get each one: a Workshop subscribe, a mod.io install or a Nexus link. Codes hold mod ids and nothing else, so even a 200-mod list fits in one message.

### Presets

**Save** keeps the list on screen as a named preset; **Choose a preset** and **Apply** puts it back. An imported share code becomes a preset too, so "load my own setup" and "match the host" work the same way.

### Finding mods

**Browse Workshop** and **Browse mod.io** search the game's mods in the app, and subscribe or install them for you, with no account to sign in to. Nexus pages are found for you from download names, mod manifests and Vortex's records.

![Workshop](screenshots/workshop.png)

### Truck sim profiles

For Euro Truck Simulator 2 and American Truck Simulator, Mod Manager edits your profile's mod list and load order: drag mods to reorder them (top wins). **Apply** backs the profile up first, and is off while the game is running. It only ever touches the mod list, never your money, XP, savegames, keybinds or settings. Steam collection links paste like share codes.

![Truck sims](screenshots/truck-sims.png)

### Settings

Themes, Vortex and mod.io switching, and where Steam and each game live.

![Settings](screenshots/settings.png)

## Install

1. Open the [releases page](https://github.com/guthnet/modmanager-releases/releases) and download **GuthNet.ModManager-win-Setup.exe** from the newest release.
2. Run it. If Windows says *"Windows protected your PC"*, click **More info → Run anyway**. The app isn't officially code-signed.
3. It launches after installation. Later, open it from **Start → GuthNet → Mod Manager**.

Needs Windows 10 or 11 (64-bit), and the game installed through Steam. Nothing else to install: .NET comes inside the app.

## Portable

Download **GuthNet.ModManager-win-Portable.zip**, unzip it anywhere and run **GuthNetModManager.exe**.

## Updates

The app checks for updates when it starts. When one is ready, click **Restart to update**. After an update, **What's New** shows what changed; every version's notes are under **Settings → Release notes**.

Test builds (marked *Pre-release*) aren't offered as updates. To try a newer one, download its Setup.exe from the releases page and run it over the top; your settings and presets stay.

## Coming from Hitch

This app used to be called Hitch. Hitch won't update to it, so uninstall Hitch (**Settings → Apps → Installed apps → Hitch → Uninstall**) and install this instead. The first time it starts, it copies your Hitch presets and settings across. Hitch's own folder, `%APPDATA%\Hitch`, is left alone; delete it once you're happy. Share codes from Hitch still work.

## Your data

Your presets and settings are kept in `%APPDATA%\GuthNet\ModManager` and survive updates and uninstalling. Profile backups sit next to each `profile.sii`.

## Uninstall

**Settings → Apps → Installed apps**, find **Mod Manager**, click **Uninstall**.
