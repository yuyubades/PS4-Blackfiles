# PS4 BlackFiles

PS4 BlackFiles is a file explorer and package manager for PlayStation 4, developed by **Blacklab | Group**. Its dual-pane interface lets you browse console storage and a USB drive side by side.

## v8.5 Beta (rc138)

[Download from GitHub Releases](https://github.com/yuyubades/PS4-Blackfiles/releases)

- Added NTFS support for up to two connected USB drives.
- The **Panel source** selector shows the total capacity of each drive. If you disconnect the active USB drive, Explorer switches to the other available drive.
- Expand or collapse base games and their add-ons on NTFS drives. Marking the base game also selects its add-ons when the group is collapsed.
- Press **Back (○) three times** from the Explorer root to close the application when no tasks are pending.
- Minor updates.

> [!WARNING]
> **NTFS compatibility is still being tested across different USB flash drives and external disks.** If NTFS-3G detects that a volume was not cleanly unmounted, BlackFiles may still list its files while exporting, creating folders, or deleting fails with **error 45** during the write mount.
>
> If this happens, connect the drive to Windows, open **Properties → Tools → Error checking**, then use **Eject** before reconnecting it to the PS4. In testing, this restored write access even when Windows reported no file system errors.
>
> NTFS export speeds vary by drive. Wait for file operations to finish before removing the USB drive.

> [!WARNING]
> **Use Advanced Mode with care.** Deleting, moving, renaming, or overwriting files on the console can cause data loss, corrupt installed games, or prevent the PS4 from starting if critical system files are affected. Back up important data before making changes. If you’re unsure what a file or folder does, leave it untouched.

## 📂 Features

- Browse installed games, file sizes, and available storage in a dual-pane explorer.
- View game covers and group base games with their updates, DLC, and other detected add-ons.
- Review PKGs before installation and monitor their source, transfer speed, and progress in the queue.
- Export selected game components to the current USB folder or create a folder named after the game.
- View game details and request uninstallation from the Console panel.
- Use Advanced Mode to copy, move, delete, create, or rename files and folders where supported. Installed games appear above system folders, and `/dev` is highlighted in red.
- View the system software version, storage information, and APU temperature.
- Switch between English and Spanish. BlackFiles saves your language preference.

## 🎮 Controls

- **L2** opens Explorer.
- **R2** opens System.
- **Confirm** opens folders, views details, or expands and collapses game groups.
- **△** opens the source selector when another drive is available.
- **L1** opens the PKG installation review in Normal Mode.
- **R1** opens export options in Normal Mode.
- **OPTIONS** shows the available actions for the selected item.
- **R3** shows or hides an active queue.
- Press **Back (○) three times** from the Explorer root to close the application when no tasks are pending.

Follow the on-screen legend for your console’s Confirm and Back button assignments.

## Screenshots

![PS4 BlackFiles Explorer](screenshots/002.png)
![PS4 BlackFiles Explorer](screenshots/003.png)
![PS4 BlackFiles Explorer](screenshots/004.png)
![PS4 BlackFiles Explorer](screenshots/NTFS.png)

## Acknowledgments

Thanks to **Lapy** for PS4-Xplorer, our starting point, and for sharing his knowledge of the PS4 filesystem. Thanks also to **Yan** and **KOBE** for lending us their PS4 consoles for testing.

## ☕ Support the project

You can support BlackFiles through Ko-fi or Bitcoin.

<a href="https://ko-fi.com/venenodcuba">
  <img src="https://storage.ko-fi.com/cdn/kofi3.png" alt="Support PS4 BlackFiles on Ko-fi" width="110">
</a>

**BTC** `bc1q7svhkmjus9szmfkxan8akn8s4zds9dmfzf4q85jgchr6xc3ee69s5k28p5`

Thank you for supporting Blacklab | Group!
