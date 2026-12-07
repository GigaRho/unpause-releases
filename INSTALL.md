# Installing Unpause

Download the file for your computer from the [newest release](https://github.com/GigaRho/unpause-releases/releases) (the table in the [README](https://github.com/GigaRho/unpause-releases/blob/main/README.md) says
which one), then follow the steps for your system below.

## What you need

| | Minimum |
|---|---|
| Windows | Windows 10 or 11 on an Intel or AMD 64‑bit processor (Windows on Arm, such as Snapdragon PCs, has not been tested). Unpause uses Microsoft Edge WebView2, which Windows 11 already has; on Windows 10 the installer fetches it if it is missing, so stay online for the first install. |
| macOS | Not available yet: a Mac version comes once it has been tested on a Mac. |
| Linux (**Preview**) | An Intel or AMD 64‑bit desktop kept up to date (Ubuntu 22.04, Debian 12, Fedora 36 or newer), or a Steam Deck™ in desktop mode. Linux on Arm (a Raspberry Pi, an Arm handheld) is not supported yet. |
| Space | About 100 MB for Unpause itself; artwork, save backups and captures grow with your library. |
| Games and emulators | Your own. Unpause launches the emulators and stores you already have, and can install a few open‑source emulators from their official releases. |

## Windows

1. Run `Unpause_<version>_x64-setup.exe`.
2. Until Unpause's installers are code‑signed, Windows SmartScreen shows "Windows protected your PC". Choose **More info**,
   then **Run anyway**. (Signed installers are on the way; this step then goes away.) If Windows says **Smart App Control**
   blocked it, there is no **Run anyway**: Smart App Control refuses programs that are not signed, so this preview cannot run
   on that PC until signed installers ship.
3. The installer puts Unpause in your Start menu. It installs for your user only and does not need administrator rights.

The `.msi` (the same app for PCs managed by an IT department or installed with a deployment tool) is not offered for
preview and beta builds; it comes with the stable release.

**Windows handhelds** (ROG Ally, Legion Go, MSI Claw), a **Preview** until it has been tested on each handheld: install the
same way in desktop mode. Unpause picks the handheld layout by itself; Settings › Accessibility › Input map has a Handheld map that puts Options and "hide Unpause" on the back paddles.
If Unpause says your controller is acting as a mouse and keyboard, switch it to gamepad mode: on a ROG Ally, Armoury
Crate SE › Control mode › Gamepad mode; on an MSI Claw, MSI Center M › Quick Settings › Control mode › Gamepad mode.

## macOS

Not available yet. A Mac version comes once it has been tested on a Mac.

## Linux (Preview)

Every Linux package, and the Steam Deck, is a **Preview** until it has been tested on Linux and on a real Deck: it works, but
expect rough edges and tell us about them. Known issue: on Linux and the Steam Deck, Unpause can wrongly say a game is
"Not responding" (for example with Flatpak emulators); a later update fixes it.

Use the `.deb` or the `.rpm` when your system has one: they install like any other program. The AppImage is one file
for every other system.

The `.deb` and `.rpm` require WebKitGTK 2.40 or newer. If your package manager cannot meet that requirement,
update your system and try again. The package manager checks the engine version before installing Unpause.

**Ubuntu, Debian, Mint, Pop!\_OS** (**Preview**) — install the `.deb`:

```bash
sudo apt install ./Unpause-Preview_<version>_amd64.deb
```

**Fedora, openSUSE** (**Preview**) — install the `.rpm`. On Fedora:

```bash
sudo dnf install ./Unpause-Preview_<version>_x86_64.rpm
```

On openSUSE (the `.rpm` is not GPG-signed, so zypper needs `--allow-unsigned-rpm` to install it):

```bash
sudo zypper install --allow-unsigned-rpm ./Unpause-Preview_<version>_x86_64.rpm
```

**Any other Linux, or the Steam Deck** (**Preview**) — the AppImage is one file that runs without installing:

```bash
chmod +x Unpause-Preview_<version>_amd64.AppImage
./Unpause-Preview_<version>_amd64.AppImage
```

The AppImage needs `/dev/fuse` and `fusermount3`. Desktops have both, but some containers do not; there, install the
`.deb` or the `.rpm` instead.

On a Steam Deck, switch to desktop mode, download the AppImage into your home folder, right‑click it › Properties ›
Permissions › **Is executable**, and double‑click it. To see it in Gaming Mode, add it to Steam with **Add a Non‑Steam Game**.

## The first start

Home asks for the folders where your game files are, looks for your emulators, and reads what your stores installed on this
computer (no sign‑in is needed). About 30 seconds after it starts, Unpause checks online for a new version of itself and
of the emulators it can install; Pause updates in Settings › Updates and privacy stops that. Pictures and game details come from free
services that need no account and are on from the first start (Settings › Pictures and details turns them off); a service
with an account is used only if you connect one. [PRIVACY.md](https://github.com/GigaRho/unpause-releases/blob/main/PRIVACY.md)
lists every address it reaches. That's it: pick a game and press Play. If you used Unpause under
its old name, RetrUX, your library, artwork, backups and saved cards move over by themselves on the first start, and the old
folder stays as a backup.

## Where Unpause keeps your things

Your library (with the copies Unpause keeps before each upgrade, `library.sqlite.v*.bak`), settings, artwork, the emulators
you installed from Get emulators (`emulators`, **with their own settings and saves**) and your original emulator settings
files that a performance preset replaced (`presets`) live in one folder:

| System | Folder |
|---|---|
| Windows | `%APPDATA%\app.unpause.desktop` |
| Linux and Steam Deck | `~/.local/share/app.unpause.desktop` |

The log Unpause writes (Settings › Help & feedback shows its last lines, scrubbed) is in `%LOCALAPPDATA%\app.unpause.desktop\logs`
on Windows and `~/.local/share/app.unpause.desktop/logs` on Linux.

Passwords and keys you give Unpause for artwork services are not in that folder: they are in your system's credential store
(Windows Credential Manager; on Linux and the Steam Deck, your desktop's keyring, such as GNOME Keyring or KWallet), kept across
restarts. Where no keyring is running, Unpause says it could not save them rather than forgetting them later.

Your game files and your stores are never moved or changed. Your emulators' folders are changed in two cases: restoring a
save backup writes into the emulator's save folder, and a performance preset writes the emulator's own settings file for that
game (Revert on the game's Options puts yours back). Before a launch, Unpause copies that game's saves into your
`Save backups` folder (in `Documents\Unpause`) when **Before each launch** is on in a game's Options › Saves & states (on by default) and it knows where that
emulator keeps them. You can restore a backup from the same screen, but restoring can also change other games that share the
same memory card or save folder; check before you restore.

Updating an emulator you installed from Get emulators can leave its saves in the old version folder, and a second update can
delete them; copy its saves out before updating (fixed in an upcoming release).

## Uninstalling

- **Windows**: Settings › Apps › Installed apps › Unpause › Uninstall. Your data folder stays unless you tick "Remove my
  library, play history and settings from this PC" in the uninstaller. When you tick it and keep a copy, Unpause first saves one last copy
  of your library in `Documents\Unpause\Backups` (or the folder you chose in Settings › Library copies), which the
  uninstaller keeps, and the last page says where it is.
  The next time Unpause starts with no library it offers that copy (Restore or Start fresh) and changes nothing until you
  answer. Settings › Library copies lists the copies and removes them. Your save backups, your captures and your store
  sign-ins (in Windows Credential Manager, under `app.unpause.desktop`, and `app.retrux.desktop` from before the rename) stay too; remove them yourself if you want
  nothing left.
  After you tick the box, the uninstaller asks: Yes keeps a copy of your library, as above; No is "Remove everything
  Unpause keeps": your library and its copies, play history, settings, `Documents\Unpause`, the save backups and captures
  Unpause made, and your store sign-ins all go. Your games, the folders you chose, and the emulators you installed from
  Get emulators, with their saves, stay; the last page says where. Cancel keeps it all and removes only the program.
  Files that were removed may still be recoverable with a disk tool, and copies in OneDrive or another cloud folder are
  not touched.
- **Linux**: `sudo apt remove unpause`, `sudo dnf remove unpause`, or delete the AppImage. None of these touches your
  home folder: your library, play history, settings and the emulators you installed from Get emulators stay in
  `~/.local/share/app.unpause.desktop`, and your store sign-ins stay in your desktop's keyring (Passwords and Keys, or
  KWallet) under `app.unpause.desktop` (and `app.retrux.desktop` from before the rename). Delete that folder and those
  entries if you want nothing left, or run `unpause-desktop --erase-user-data` as yourself (not with `sudo`) before you
  remove the package, or the AppImage with `--erase-user-data`: it removes what Unpause keeps, sign-ins included, and
  leaves the emulators you installed from Get emulators, with their saves. If you removed the package first, its
  removal says where the folder is: reinstall and run the command, or delete the folder. The Flatpak keeps its folder in `~/.var/app/app.unpause.desktop`:
  `flatpak uninstall --delete-data app.unpause.desktop` removes it with the app.

On Windows, keeping a copy also moves the emulators you installed from Get emulators, **with their own settings and
saves**, to `Documents\Unpause\Emulators` (`Emulators (2)` if an earlier uninstall kept some there) before the data folder
goes; if they cannot be moved, or the last copy of your library cannot be saved, the uninstaller asks before it
removes anything. Deleting the data folder yourself deletes them with it (removing Unpause on Linux keeps the folder):
copy out `emulators` first if you want to keep them. Your games and the
emulators you installed yourself are not deleted either way.

On Windows, every uninstall first puts back the emulator settings files your performance presets changed, whether you
tick the box or not: your own file returns and the ones Unpause made go. A file you changed yourself since stays as it
is. If one stays with Unpause's settings, your own file is beside it as `<name>.unpause-backup` (for example
`Snes9x.cfg.unpause-backup`): rename it back to put it in place. On Linux, revert your presets from each game's Options
before you remove Unpause.

Your save backups (`Save backups`), your captures (`Captures`) and the copies of your library (`Backups`) are in
`Documents\Unpause` (`~/Documents/Unpause` on macOS and Linux), which the uninstaller keeps unless you choose "Remove everything Unpause keeps"; Settings › Your files
opens that folder. If an earlier version left save backups or captures in the data folder, the next start moves them there
in the background, with Unpause already open and one line on the tray saying how far it is: each file is copied and read
back before its original is removed, it waits while a game is running, and if anything cannot be moved it stays where it is
and the next start carries on.

## Something went wrong?

See the [FAQ](https://github.com/GigaRho/unpause-releases/blob/main/FAQ.md), or report it in [unpause-feedback](https://github.com/GigaRho/unpause-feedback/issues/new/choose).
If Unpause starts, Settings › Help & feedback fills in the report for you. If it cannot start, its message saves a
report in the `exports` folder of your data folder and says where: open it and paste it into the crash report. Starting
Unpause from a terminal with `--diagnostics report.json` writes the same report without opening a window.

**A blank or white window on Linux**, most often with NVIDIA's own driver: start Unpause with WebKitGTK's
DMA‑BUF renderer off. With NVIDIA's own driver, Unpause does this itself when it starts. On other graphics, from a terminal:

```sh
WEBKIT_DISABLE_DMABUF_RENDERER=1 unpause-desktop
```

For the AppImage, put the same variable before `./Unpause-Preview_<version>_amd64.AppImage`.

## Trademarks

Unpause is not affiliated with or endorsed by Valve, Microsoft, Sony, Nintendo, Sega, Epic Games, GOG, Blizzard, ASUS,
Lenovo or MSI. Steam and Steam Deck are trademarks of Valve Corporation; Xbox is a trademark of the Microsoft group of
companies; other names are trademarks of their owners.
