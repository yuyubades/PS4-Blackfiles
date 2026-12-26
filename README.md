# PS4 BlackFiles

PS4 BlackFiles is a file explorer, package manager, and save backup tool for PlayStation 4, developed by **Blacklab | Group**. Its dual-pane interface lets you browse console storage and USB drives side by side.

You can support BlackFiles through Ko-fi or Bitcoin.

 <a href="https://ko-fi.com/venenodcuba">
    <img src="https://storage.ko-fi.com/cdn/kofi3.png" alt="Support PS4 BlackFiles on Ko-fi" width="420">
  </a>

**BTC** `bc1q7svhkmjus9szmfkxan8akn8s4zds9dmfzf4q85jgchr6xc3ee69s5k28p5`

## v10.1 Our biggest update since the initial release.

[Download from GitHub Releases](https://github.com/yuyubades/PS4-Blackfiles/releases)

### What's new since v9.9

- **Saves tab** for browsing internal saves, backing them up to USB, and restoring them later.
- **FC 27 squad updates** from a USB drive or online through **BlackFiles Server**.
- **Pause and resume PKG exports** to USB. Pause one export, copy another, then resume the first from its saved progress.
- **Grouped transfer queues** keep the base game and completed packages visible at 100% until the last update or add-on in the group finishes.
- **Third USB drive support on PS4 Pro**, with three USB positions in System on Pro models and two on other models.
- **HB Store over HTTPS** as a right-panel source when PKG Online is enabled in the HB Preview variant.
- **Original and Matrix themes**, with the selected theme saved between sessions.
- Updated controller icons, aligned button legends and source selectors, and a centered zoom animation for the active tab.
- Explorer tips alternate every six seconds. Folder navigation only shows a loading dialog when the operation takes longer than one second.
- Clean installations start in **Spanish** with the **Original** theme. NTFS, PKG Online, Advanced Mode, and temperature alerts start disabled.

## 📂 Explorer

- Browse installed games, file sizes, and available space on internal, extended, and USB storage.
- Identify exFAT and NTFS drives in the storage overview and source selector.
- Group base games with their updates, DLC, and other detected add-ons. Expand or collapse groups on supported exFAT and NTFS drives.
- Review PKGs before installation and add more packages to an active installation queue.
- Export selected game components to the current USB folder or create a folder named after the game.
- View game details and uninstall games, updates, and supported add-ons.
- Continue browsing while transfers run. The header shows compact progress when the transfer window is hidden.
- Refresh the destination list as individual exports finish, even when more packages remain in the queue.
- Delete unrelated items during an export. BlackFiles protects the source and destination paths used by the transfer.

The source selector shows available USB drives with their file system and total capacity. Online sources use a globe icon and an **HTTPS** label.

> [!WARNING]
> **NTFS compatibility remains experimental.** If a volume was not cleanly unmounted, BlackFiles may list its files while writing, creating folders, or deleting fails with **error 45**.
>
> If that happens, check the drive in Windows under **Properties → Tools → Error checking**, then use **Eject** before reconnecting it to the PS4.
>
> Export speeds vary by drive. Wait for file operations to finish before removing a USB drive.

## 💾 Saves

The **Saves** tab groups saved games by title. The left panel shows internal saves, and the right panel shows backups on the selected USB drive or updates from BlackFiles Server.

### Back up and restore

1. Select a connected USB drive in the right panel.
2. Select an internal save and press **R1 — Copy to USB**.
3. To restore a backup later, select it in the USB panel and use **L1** when the restore action appears.

USB backups are stored under `PS4/BLACKF/SAVE`. BlackFiles preserves the save's display name and internal slot identifier. When a backup already exists, BlackFiles asks before overwriting it. It stages the new copy before replacing the previous backup.

### Update FC 27 squads

You can update FC 27 squads **offline from USB** or **online through BlackFiles Server**.

- Enable **PKG Online** in System to make **BlackFiles Server** available in the Saves source selector.
- Press **□** to refresh the server catalog.
- Expand the game group and select a squad update. BlackFiles shows the date alongside the name when the source folder includes it in the expected format.
- Check the update. The screen shows download progress, speed, and the result of the compatibility check.
- When the update is marked **Ready to apply (L1)**, press **L1**. After a successful application, BlackFiles removes the temporary download.

## 📦 Transfers

- Press **X** on the applicable export row to pause or resume it. Each paused export keeps its own progress.
- Paused exports show a gray progress bar. On resume, BlackFiles checks the source and partial copy before continuing.
- The active export prioritizes the remaining updates and add-ons for its game before moving to another game. Completed packages stay in the group at **100%** until its last package finishes.
- Press **R3** to show or hide the transfer window. The compact header progress remains available while browsing.
- Installation and export queues can show native PS4 notifications on completion or failure.

## 💀 Advanced Mode

Advanced Mode adds system-directory browsing and file management. You can select multiple files and folders, copy directory structures between panels, and create, rename, or delete folders where supported. Sensitive directories such as `/dev` are highlighted in red.

To copy files or folders, open the destination in one panel, select the source items in the other panel with **□**, then press **R1** and confirm.

**L1 Install** is available when Internal or Extended Storage is selected on the left and a supported USB source is selected on the right. **L3** toggles Advanced Mode from Explorer when the shortcut is available. The confirmation dialog plays an alert sound when enabling Advanced Mode from System.

> [!WARNING]
> **Use Advanced Mode with care.** Deleting, renaming, or overwriting files on the console can cause data loss, corrupt games, or prevent the PS4 from starting if critical system files are affected. Back up important data before making changes.

> [!NOTE]
> Recursive copying to and from NTFS drives remains experimental. If a transfer is interrupted, check the destination before retrying.

## 🖥️ System

- Console model identification for PS4 Fat, Slim, and Pro.
- Estimated CUH series, APU information, system software version, and current APU temperature.
- Capacity, free space, and usage bars for internal and extended storage, plus capacity and file system information for available USB drives.
- Controls for **PKG Online**, **NTFS**, **Advanced Mode**, **Language**, and **Theme**.
- **English** and **Spanish** interface options, plus **Original** and **Matrix** themes. Language and theme preferences are saved automatically.

### Temperature alerts

| Setting | First notification |
| --- | --- |
| **Off** | **Disabled by default on clean installations** |
| 70 °C | 70 °C |
| 75 °C | 75 °C |
| 80 °C | 80 °C |
| 85 °C | 85 °C |
| 90 °C | 90 °C |

BlackFiles checks the APU temperature every five seconds. After the selected threshold, additional notifications can appear in 5 °C increments up to 90 °C. Each alert resets once the temperature drops 5 °C below its threshold. The selected setting is saved between sessions.

Temperature monitoring is informational. It does not control fan speed or modify the console's built-in thermal protection. Monitoring stops when BlackFiles closes and may pause while the application is suspended.

## 🎮 Controls

| Button | Action |
| --- | --- |
| **L2 / R2** | Move left or right between Explorer, Saves, and System. Navigation stops at the first and last tab. |
| **D-pad** | Navigate lists, switch panels, and adjust settings. |
| **Confirm** | Open folders, view details, expand groups, or confirm a selection. |
| **□** | Mark or unmark items. Refresh BlackFiles Server when its source panel is active. |
| **R1** | Export game components, copy files in Advanced Mode, or back up a save to USB. |
| **L1** | Review PKGs for installation, restore a save from USB, or apply a compatible FC 27 squad update. |
| **L3** | Toggle Advanced Mode in Explorer when available. |
| **OPTIONS** | Show actions for the selected item. |
| **△** | Open the source selector when available. |
| **R3** | Show or hide an active transfer queue. |
| **Back** | Return to the previous folder or screen. |

Press **Back three times from the Explorer root** to close BlackFiles when no tasks are pending. Follow the on-screen legend for your console's Confirm and Back assignments.

## 📸 Screenshots

![PS4 BlackFiles NTFS](screenshots/007.png)
![PS4 BlackFiles Explorer](screenshots/002.png)
![PS4 BlackFiles Explorer](screenshots/003.png)
![PS4 BlackFiles Explorer](screenshots/004.png)
![PS4 BlackFiles NTFS](screenshots/NTFS.png)

## 🧪 In testing

- **NTFS write compatibility.** Write operations and recursive transfers are still being tested across USB devices.
- **Recent visual adjustments.** The optical centering of tab titles during zoom and clipping of the sliding Explorer tips still need verification on console in both themes and languages.
- **Generic USB save restoration.** Handling of read and close errors and long paths still needs further hardening.
- **Performance.** Saves responsiveness on slow USB drives and Explorer source-switching times still need to be measured on console.

## Credits

**Lapy** created PS4-Xplorer, the starting point for BlackFiles, and shared his knowledge of the PS4 filesystem.

**LightningMods** and the **Itemzflow team** contributed the module used in BlackFiles. We also recognize **Sleirsgoevy** and **Specter** for their contributions to the community.

The **Apollo Save Tool** team's work provided a reference for the Saves tab, especially for reading USB backups and checking squad updates before applying them. The **Orbis tools** developers provided tools and technical references used during development.

**Yan** and **KOBE** lent us their PS4 consoles for testing.

## ☕ Support the project

You can support BlackFiles through Ko-fi or Bitcoin.

 <a href="https://ko-fi.com/venenodcuba">
    <img src="https://storage.ko-fi.com/cdn/kofi3.png" alt="Support PS4 BlackFiles on Ko-fi" width="420">
  </a>

**BTC** `bc1q7svhkmjus9szmfkxan8akn8s4zds9dmfzf4q85jgchr6xc3ee69s5k28p5`
