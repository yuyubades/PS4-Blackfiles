# PS4 BlackFiles

PS4 BlackFiles is a file explorer and package manager for PlayStation 4, developed by **Blacklab | Group**. Its dual-pane interface lets you browse console storage and USB drives side by side.

## v9.0 Beta (rc151)

[Download from GitHub Releases](https://github.com/yuyubades/PS4-Blackfiles/releases)

### What's new since v8.5

- Completely redesigned **System** dashboard with a new card-based layout.
- Added automatic console model identification (Fat, Slim and Pro), estimated CUH series, APU model and system software information.
- Added a unified storage overview for Internal Storage, Extended Storage, USB 1 and USB 2.
- Added USB file system identification with visual differentiation between exFAT and NTFS.
- Added configurable APU temperature alerts.
- Added native PS4 notifications for completed and failed installation and export queues.
- Added a compact progress bar to the application header when the main progress window is hidden.
- Added recursive folder copying between panels, including subfolders and empty directories.
- Expanded Advanced Mode functionality with PKG installation support.
- Replaced the **L1 Move** shortcut with a context-sensitive **L1 Install** action.
- Improved file and folder selection, transfer monitoring and confirmation dialogs.
- Redesigned interface icons, controller shortcuts, typography and visual consistency.
- Improved English and Spanish translations.
- Additional minor improvements.

> [!WARNING]
> **NTFS compatibility is still being tested across different USB flash drives and external disks.** If NTFS-3G detects that a volume was not cleanly unmounted, BlackFiles may still list its files while exporting, creating folders or deleting files fails with **error 45** during the write mount.
>
> If this happens, connect the drive to Windows, open **Properties → Tools → Error checking**, then use **Eject** before reconnecting it to the PS4. In testing, this restored write access even when Windows reported no file system errors.
>
> NTFS export speeds vary by drive. Wait for file operations to finish before removing the USB drive.

> [!WARNING]
> **Use Advanced Mode with care.** Deleting, renaming or overwriting files on the console can cause data loss, corrupt installed games or prevent the PS4 from starting if critical system files are affected. Back up important data before making changes. If you’re unsure what a file or folder does, leave it untouched.

## 📂 Features

- Browse installed games, file sizes and available storage in a dual-pane explorer.
- Support for internal storage, extended storage and up to two connected USB drives.
- Support for exFAT and experimental NTFS storage.
- Automatically switch to the other available USB drive when the active drive is disconnected.
- View game covers and group base games with their updates, DLC and other detected add-ons.
- Expand or collapse game groups on both exFAT and NTFS drives.
- Review PKGs before installation and monitor their source, transfer speed and progress in the queue.
- Add additional packages to an active installation queue.
- Export selected game components to the current USB folder or create a folder named after the game.
- View game details and uninstall games, updates and supported add-ons.
- Monitor ongoing transfers while browsing through the compact header progress bar.
- Receive native PS4 notifications when installation and export queues finish or encounter errors.
- Switch between English and Spanish. BlackFiles saves your language preference.

## 💀 Advanced Mode

Advanced Mode provides access to additional file management operations and system directories.

- Browse system files and folders.
- Select multiple files and directories.
- Copy files and entire directory structures between panels.
- Preserve subfolders and empty directories during recursive copying.
- Create, rename and delete folders where supported.
- Install PKG files directly from USB storage.
- Access installed games above the system directory listing.
- Identify sensitive directories such as `/dev`, highlighted in red.

To copy files or folders, open the destination directory in one panel, select the source items in the other panel using **□**, then press **R1** and confirm the operation.

The **L1 Install** action is available when the left panel displays Internal or Extended Storage and the right panel displays a connected USB drive.

> [!NOTE]
> Recursive copying to and from NTFS drives remains experimental. Existing destination items are not overwritten. If a transfer is interrupted, check the destination before retrying.

## 🖥️ System Dashboard

The redesigned System tab provides an overview of the console and its connected storage devices.

- Console model identification (Fat, Slim and Pro).
- Estimated CUH series.
- APU model identification.
- System software version.
- Real-time APU temperature monitoring.
- Internal and extended storage information.
- USB 1 and USB 2 capacity and file system information.
- Storage usage bars and available space indicators.
- NTFS support toggle.
- Advanced Mode toggle.
- Language selection.
- Configurable temperature alerts.

## 🌡️ Temperature Alerts

BlackFiles monitors the APU temperature while the application is running and can display native PS4 notifications when the selected temperature threshold is reached.

Available settings:

| Setting | First notification |
| --- | --- |
| Off | Disabled |
| 70 °C | 70 °C |
| 75 °C | 75 °C |
| **80 °C** | **80 °C — Default** |
| 85 °C | 85 °C |
| 90 °C | 90 °C |

- Temperature readings are checked every five seconds.
- Additional alerts are triggered at 5 °C increments up to 90 °C.
- Each alert resets when the temperature falls 5 °C below its threshold.
- Alert preferences are saved between sessions.

> [!NOTE]
> Temperature monitoring is informational only. BlackFiles does not modify fan speed, cooling profiles or the console’s built-in thermal protection. Monitoring stops when BlackFiles closes and may pause while the application is suspended.

## 🔔 Native Notifications

BlackFiles can display native PS4 system notifications for the following events:

- Installation queue completed.
- Export queue completed.
- Installation errors.
- Export errors.
- High APU temperature.

Notifications follow the language selected in BlackFiles.

## 🎮 Controls

| Button | Action |
| --- | --- |
| **L2** | Open Explorer. |
| **R2** | Open System. |
| **D-pad** | Navigate lists, switch panels and adjust settings. |
| **Confirm** | Open folders, view details or expand and collapse game groups. |
| **□** | Select or deselect files, folders and packages. |
| **R1** | Export game components in Normal Mode or copy files and folders in Advanced Mode. |
| **L1** | Review PKGs for installation when available. |
| **OPTIONS** | Show available actions for the selected item. |
| **△** | Open the panel source selector. |
| **R3** | Show or hide an active queue. |
| **Back** | Return to the previous folder or screen. |

Press **Back (○) three times** from the Explorer root to close the application when no tasks are pending.

Follow the on-screen legend for your console’s Confirm and Back button assignments.

## 🌐 Languages

- English
- Spanish

Language preferences are saved automatically. Additional language packs are not included in this release.

## 📸 Screenshots

![PS4 BlackFiles NTFS](screenshots/007.png)
![PS4 BlackFiles Explorer](screenshots/002.png)
![PS4 BlackFiles Explorer](screenshots/003.png)
![PS4 BlackFiles Explorer](screenshots/004.png)
![PS4 BlackFiles NTFS](screenshots/NTFS.png)

## 📦 Release Information

| Information | Details |
| --- | --- |
| Version | v9.0 Beta |
| Revision | rc151 |
| Title ID | `RUSO02026` |
| Platform | PlayStation 4 |
| Primary test environment | Firmware 13.52 |
| Package size | 12.19 MiB |
| Developer | Blacklab \| Group |

**SHA-256**

`f834c3812d492c5070570f5df9354d2c05eab8772407a2a921481a0f0af8972a`

[Download the latest release](https://github.com/yuyubades/PS4-Blackfiles/releases)

NTFS support remains experimental. Additional hardware testing is required to confirm compatibility, recursive transfer performance and native notification behavior across different devices and firmware versions.

## Acknowledgments

Thanks to **Lapy** for PS4-Xplorer, our starting point, and for sharing his knowledge of the PS4 filesystem.

Thanks to **LightningMods** and the **Itemzflow team** for the module used in BlackFiles, and to **Sleirsgoevy** and **Specter** for their contributions to the community.

Thanks to the **Apollo Save Tool** team and the developers of the **Orbis tools** for their tools and references.

Special thanks to **Yan** and **KOBE** for lending us their PS4 consoles for testing.

## ☕ Support the project

You can support BlackFiles through Ko-fi or Bitcoin.

<a href="https://ko-fi.com/venenodcuba">
  <img src="https://storage.ko-fi.com/cdn/kofi3.png" alt="Support PS4 BlackFiles on Ko-fi" width="110">
</a>

**BTC** `bc1q7svhkmjus9szmfkxan8akn8s4zds9dmfzf4q85jgchr6xc3ee69s5k28p5`

Thank you for supporting **Blacklab | Group**!
