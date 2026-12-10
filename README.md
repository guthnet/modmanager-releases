# GuthNet Mod Manager

Get everyone in your group onto the same mods. The host shares a code, everyone else pastes it in, and their mod setup is changed to match.

Works with **Euro Truck Simulator 2**, **American Truck Simulator**, **Ready or Not** and **Stardew Valley**.

For the truck sims it only edits the mod list in your profile. It backs the profile up before every write and can't touch your money, XP, savegames, keybinds or settings. For the other games it only moves mod files in and out of the mods folder; the only thing it deletes is a mod.io mod you uninstall.

> **Alpha.** This is an early test build. Expect rough edges, and tell Guthan about anything that breaks.

![Mod Manager](screenshots/home.png)

## Features

### Your games, down the left

Every game you've added gets a cover down the left; click one to switch to it. Drag the covers into the order you like, and right-click one to take it off. **+** adds another game: Mod Manager finds what's installed through Steam.

![Add a game](screenshots/add-a-game.png)

### Share codes

**Copy share code** puts your setup on the clipboard, ready to paste into Discord. Whoever gets it clicks **Paste** and their mods change to match: the same mods on, in the same order for the truck sims. Mods they're missing are listed with a way to get each one. Codes hold mod ids and nothing else: no profile, file paths or personal data. A 225-mod Stardew list fits in one Discord message.

### Presets

**Save** keeps the list on screen as a named preset; **Choose a preset** and **Apply** puts it back. An imported share code becomes a preset too, so "load my own setup" and "match the host" work the same way.

### Euro Truck Simulator 2 and American Truck Simulator

Your profile's mod list, in load order. Drag mods to reorder them (top wins), switch them on and off, and pick a mod to see where it comes from and open its Workshop page. **Apply** writes the order to your profile, after backing it up, and is off while the game is running. Mods a share code needs that you don't have are listed with a **Subscribe to all** button, and Steam starts downloading them straight away. Steam collection links paste too.

![Truck sims](screenshots/truck-sims.png)

**Browse Workshop** searches the game's Steam Workshop: sort by popular, most subscribed, top rated or newest, filter by category, and subscribe or add mods to your list from each tile. It goes through your running Steam client, so there's nothing to sign in to. Steam shows you as playing the game while it's open.

![Workshop](screenshots/workshop.png)

### Ready or Not

Every mod in the game's `Paks` folder, with a switch each. Switching one off moves it out of the folder the game loads from; switching it on moves it back. **Browse mod.io** searches the game's mod.io page and installs mods with no mod.io account. Mods get their Nexus page automatically, from the download name or from Vortex's records, so **Open on Nexus** goes straight there.

![Ready or Not](screenshots/ready-or-not.png)

### Stardew Valley

Every SMAPI mod in the `Mods` folder, named and versioned from its manifest. A download holding several mods counts as one, and SMAPI's own mods are listed too. Each mod's Nexus page comes from its manifest, so friends missing a mod get a link straight to it. Mod Manager tells you if SMAPI isn't installed.

![Stardew Valley](screenshots/stardew.png)

### Vortex and mod.io

Mods Vortex or the game's mod.io menu installed are listed with the rest, but their switches stay greyed out, because those tools manage them. To run everything from Mod Manager instead, turn on **Switch Vortex mods** or **Switch mod.io mods** in Settings.

### Settings and release notes

Themes, Vortex and mod.io switching, and where Steam and each game live. After an update, What's New shows what changed; every version's notes are under **Settings → Release notes**.

![Settings](screenshots/settings.png)

![What's new](screenshots/whats-new.png)

## Install

1. Open the [releases page](https://github.com/guthnet/modmanager-releases/releases) and download **GuthNet.ModManager-win-Setup.exe** from the newest release.
2. Run it. If Windows says *"Windows protected your PC"*, click **More info → Run anyway**. The app isn't officially code-signed.
3. It launches after installation. Later, open it from **Start → GuthNet → Mod Manager**.

Needs Windows 10 or 11 (64-bit), and the game installed through Steam. Stardew Valley also needs [SMAPI](https://smapi.io). Nothing else to install: .NET comes inside the app.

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
