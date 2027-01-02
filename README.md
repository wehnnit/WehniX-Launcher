<p align="center"><img src="assets/app-icon.png" width="112" alt="WehniX Launcher icon"></p>

# WehniX Launcher

![Stable](https://img.shields.io/badge/status-stable-62b5ff) ![macOS 26.4+](https://img.shields.io/badge/macOS-26.4%2B-101826) ![Proprietary](https://img.shields.io/badge/license-proprietary-6b7280)

[Website](https://wehnix-launcher.wehnit-studios.workers.dev) · [Releases](https://github.com/wehnnit/WehniX-Launcher/releases) · [Report a bug](https://github.com/wehnnit/WehniX-Launcher/issues)

A native Mac launcher for managing game libraries, Windows runtimes and game sessions. When a PlayStation or Xbox controller is connected, an optional console layout opens with the same library and the same per-game configuration; moving the mouse or trackpad returns to the desktop layout. Optional Discord Rich Presence shows launcher pages and the game you are viewing or running when the local Discord app is available.

**WehniX Launcher 1.1.43** (build 2027010203) is free for personal, noncommercial use. To update, choose **Settings → Updates → Check for Updates**. [Download for Mac](https://github.com/wehnnit/WehniX-Launcher/releases/download/v1.1.43/WehniX-Launcher-1.1.43.dmg) · [Release notes and checksum](https://github.com/wehnnit/WehniX-Launcher/releases/tag/v1.1.43)

## What changed in 1.1.43

- **Diagnostic reports delivered again.** Fixed the reporting service failure that prevented Wine and Linux diagnostic reports from arriving after 1.1.42. Successful delivery now requires a confirmed Discord message and both expected text attachments: `wine-diagnostics.txt`/`wine-log.txt` or `linux-diagnostics.txt`/`linux-log.txt`.
- **Clear diagnostic controls and status.** Settings shows sharing and consent-renewal state, the last reporting engine and attempt time, delivery status and attachment confirmation. A new **Send Test Diagnostic Report** action sends one clearly labeled synthetic TEST report for Wine or Linux without reading any game log. Per-game logging preferences stay distinct from the global default, and Console Mode now exposes the same logging control for Wine and Linux.
- **Linux Stop and cleanup reporting.** Linux reports now survive intentional Stop and runtime or cleanup failures after startup. Oversized lines no longer discard later stdout or stderr, ANSI and CRLF output is normalized, and long JSON credentials and full `/home/...` paths remain redacted.
- **Safer Steam sessions and uninstall.** Stop continues to work after a library ownership refresh. Pending exits keep uninstall blocked until the exact environment is idle. Removed installations clear stale transfer, verification and Cloud state, and active removals are protected from startup recovery during sign-out/sign-in.
- **Setup wizard cleanup.** The offline account step no longer renders duplicate Google and GitHub sign-in buttons.

## What changed in 1.1.42

- **Faster Google and GitHub sign-in.** The system browser opens directly without sequential public account-backend capability checks. Callback validation, single-use codes, stale-attempt checks and durable-session protections remain in place, and provider configuration errors are still explained clearly.
- **Real store brand marks.** Steam, Epic Games and GOG account rows use bundled provider marks, including new compiled vector Epic Games and GOG assets. Library refresh messages name the provider.
- **Wine and Linux diagnostic reports.** Opt-in Discord diagnostics now cover Linux sessions as well as Wine. Sharing is off by default and requires renewed consent (disclosure revision 3); logging stays inactive without current consent. Each logged session sends your display name, verified email, launcher version, engine, graphics backend, exit status, recognized error categories and a sanitized launch log up to 256 KB, as `wine-diagnostics.txt`/`wine-log.txt` or `linux-diagnostics.txt`/`linux-log.txt`. Linux `/home/...` paths are redacted in full, including nested paths, along with JSON-quoted credentials, email addresses and common token patterns. Game output can still contain other information the game prints. Turn off **Share Wine and Linux reports with WehniX via Discord** in Settings to stop sharing and logging.
- **Smoother store connections.** Cancelling an Epic Games or GOG sign-in during helper exchange or catalog activation restores the previous account and does not overwrite a newer connection.

## What changed in 1.1.41

- Steam, Epic and GOG account rows now show each provider’s logo.
- Library refresh messages now name the provider, including notices about partial results or incomplete metadata.
- If a provider returns multiple records for the same game ID, WehniX keeps the last record returned.

## What changed in 1.1.40

WehniX now unpacks Zstandard archives itself. This fixes Vulkan (FEX) installation and repair when the launcher is opened from Finder and cannot find an external `zstd` command. No Homebrew installation is required. If setup stopped while opening the MoltenVK archive, update WehniX and retry the Vulkan (FEX) installation or repair. Existing verified components can be reused.

## What changed in 1.1.39

- **Wine diagnostic logs are shared when logging is on.** The local-only logging option is gone. Diagnostic logging now requires Discord sharing consent: every logged Wine game session sends the WehniX developer a sanitized launch log (up to 256 KB) with your display name, verified email address, launcher version, graphics backend, exit status and recognized errors. Home folder paths, email addresses and common token patterns are redacted in the log; game output can still contain other information the game prints. Turn off **Share Wine reports with WehniX via Discord** in Settings to stop sharing and logging.
- **Existing logging choices need renewed consent.** The disclosure changed, so earlier sharing consent does not count. Until you accept the updated disclosure, logging is off and no Wine output is retained for a report. Turning logging on asks for consent first; once sharing is allowed, your saved logging choices can resume. Showing a session log on this Mac still shows the fixed startup-failure diagnostics.

## What changed in 1.1.38

- **Optional Wine reports.** When enabling logging, WehniX asked for explicit sharing consent and sent the WehniX developer a Discord DM after each logged Wine game session with your display name, verified email address, launcher version, graphics backend, exit status and recognized errors. 1.1.39 replaced the local-only choice with sanitized full-log sharing and requires renewed consent. Turn off **Share Wine reports with WehniX via Discord** in Settings at any time.
- **Remove games after losing a license.** When a full Steam, Epic or GOG refresh removes a previously verified game, open **Library → All Games** with the same WehniX account. You can uninstall it even after restarting. Reconnect the original drive for external games. An old folder alone cannot establish ownership.
- **Standard Uninstall** keeps separate saves. Both options remove everything inside the game folder, including saves and mods stored there.
- **Complete Uninstall** also removes managed saves, environments, settings and caches for that game and account. **Back up unsynced progress first.** If the license is gone, cloud sync is unavailable. Review the warning before choosing **Delete Local Game Data**. If ownership returns during removal, WehniX cancels offline save deletion.
- **Unfinished downloads** can be removed from Game files. Steam setup now recognizes verified Visual C++ 2015 installers from depot `228986`. Resume an affected download after updating.

## What changed in 1.1.37

- **Vulkan (FEX) · Beta** is off by default. On Apple silicon with macOS 26.4 or later, enable it in **Settings → Engine & Graphics**, then select it under **Wine** for a game that uses native Vulkan. Allow about 220 MB to download and 2.4 GB of free space for setup. Compatibility varies by game. Keep using a Direct3D engine for Direct3D games.
- **Refresh your library** to pick up more Steam licenses, including eligible demos, Epic account titles and GOG games with incomplete details. A partial refresh keeps existing entries. Some titles have no compatible download.
- **Batch launches** report early failures more reliably when Wine takes time to check whether the game is still running.
- **Uninstall** now offers two choices. Read the removal summary and back up local saves before confirming.

![WehniX 1.1.36 desktop with a sample library](assets/launcher-library.png)

<details>
<summary>See the controller layout</summary>

![Controller layout with a sample game selected](assets/launcher-console.png)

</details>

## Arkham City mod bindings, batch diagnostics and HUD status (1.1.36)

Arkham City and Arkham Asylum load `UserInput.ini` after `BmInput.ini`, and `BmLauncher.exe` regenerates `UserInput.ini` from `Launcher.ini` defaults when its `[Engine.PlayerInput]` section is empty or its `IniVersion` differs. WehniX now prepares `UserInput.ini` with those defaults, the matching `IniVersion` and the mod bindings as append operations, while keeping the `BmInput.ini` overlay. Existing user bindings, encodings, line endings and permissions are preserved, and every touched file is restored after play or crash recovery.

The `SHELL_ExecuteW cannot set directory F:\Binaries\Win32\Win32` log line comes from the game's own `BmLauncher.exe`, whose Play button sets a relative `Win32` working directory while it already runs in `F:\Binaries\Win32`. WehniX starts `RunLauncher.bat` at the game root and the child process sees `F:\Binaries\Win32` once; `BatmanAC.exe` still starts in the inherited folder.

A long-running batch wrapper that exits nonzero after its Windows environment is already idle is now recorded as exited with the wrapper lifetime and status in the launch log. Immediate failures still fail, and Stop remains available while a detached session waits.

The Metal HUD option still passes `MTL_HUD_ENABLED=1` to the game. The MTLD3D 0.20 engine reports that its Metal HUD live rows require macOS 27, so on macOS 26 the HUD can remain hidden, including with HDR content; the game settings now state this truthfully.

## Arkham City mods, DXMT and detached launchers

**Batman: Arkham City GOTY** and **Arkham Asylum** config packs that provide `BmInput.ini` now load correctly, including on a fresh Windows environment. WehniX creates a complete `BmInput.ini` from the game's own `DefaultInput.ini` when it is missing, leaves `UserInput.ini` writable for `BmLauncher.exe`, adds your bindings in the syntax each file expects and restores the original files after play. Existing encodings, line endings and permissions are preserved. Keep your original mod folder and game files in place.

Under DXMT, 32-bit .NET and Wine Mono programs such as Arkham City's `BmLauncher.exe` could crash in `wow64cpu.dll` during the Rosetta 2 32-to-64-bit transition. The bundled Wine 11.21 engine now includes the compatible `lcall`/`lretq` transition selected only on Apple silicon Rosetta environments. Existing verified 11.21.17 installations are refreshed automatically without changing the engine version or your game environments. MTLD3D is unchanged, and other 32-bit Wine launchers and installers benefit too. [Patched wow64cpu source and build recipe](THIRD-PARTY.md).

Games that launch through a batch file or wrapper now stay active, and linked mod files remain in place, until the Windows environment is idle. If the wrapper exits with a nonzero status while the detached game continues, the session is recorded as exited rather than failed. Genuine startup failures still show their error. Stop remains available while the detached session is waiting.

## Legacy game setup and runtime recovery (since 1.1.34)

**Batman: Arkham City GOTY** and other older Steam releases can stop at `Game setup could not finish dotnetfx35.exe (code 236)`. On Windows 10 that legacy Microsoft .NET Framework 3.5 SP1 installer can fail with Windows code 5100 even when Wine Mono already supplies .NET 3.5 support. In 1.1.34, WehniX verifies the installer bytes, package metadata and quiet arguments against the Steam receipt, confirms the game environment's verified Wine Mono runtime, and continues to DirectX and the remaining setup steps. Update and choose Play again; your game files and existing Windows environment are kept.

The obsolete AMD Dual-Core Optimizer package from the same legacy install scripts is verified and treated as satisfied on macOS Wine, so it cannot stall setup on Apple silicon. Other AMD installers still run normally. If the Windows .NET runtime is missing or damaged, WehniX repairs it from the verified engine or bundled Wine Mono installer, preserves native Microsoft .NET installations, and reports a clear error when compatible support cannot be established. Corrupt dependency completion receipts are rebuilt from verified inputs without discarding completed Visual C++ work.

## Try Mullion for one game

On an Apple silicon Mac running macOS 26.4 or later, open a Windows game and choose **Engine & graphics → Wine → Mullion · Alpha**. For an imported Windows game, Wine is already selected. You can also install the engine ahead of time in **Settings → Engine & Graphics → Apple silicon engines**.

**Mullion v0.6-alpha** downloads on demand (about 233 MB; allow 2.4 GB free during setup). It has its own ARM64 Wine and FEX runtime and separate Windows environments. It handles Direct3D 9–11 and 64-bit Direct3D 12. If a game has trouble, stop it and choose your previous graphics option in the same menu.

**MTLD3D** remains available separately. WehniX downloads and verifies it automatically in the background on supported Macs (about 205 MB; allow 2.4 GB free). It handles Direct3D 9 and 32-bit Direct3D 8. Newer games use its DXMT or vkd3d-proton components.

Compatibility varies by game. No game files are included. [Component licenses and source](THIRD-PARTY.md) · [Wine modules and build instructions](https://github.com/wehnnit/WehniX-Launcher-Distribution/releases/tag/v1.1.25)

## Cloud saves

WehniX connects directly to Steam, Epic Games and GOG for supported cloud saves. Link the account that owns the game. WehniX checks before play and after the game closes. To check manually, close the game and choose **Sync saves now**. Keep the game drive connected until the check finishes. Each store has its own saves and supported titles.

If another operation is using your Epic Games or GOG account, save checks and launch requests wait automatically. The game page shows what is running. **Cancel Request** removes only the queued request.

If **Dying Light** on Epic Games showed a Steam Cloud path warning, update to the latest version and retry. WehniX accepts the trailing slash in Epic’s save folder. Keep your installed files and saves.

## Add a local Windows game

In the desktop **Library**, choose **+ Add Game** in the toolbar. Pick a trusted game’s own **.exe**, name it and optionally choose a logo. The WehniX icon is the default. Choose **Add Game → Play** to run it in Wine. Keep its folder in place. **Remove from Library** keeps your original files and saves.

Game launchers such as Steam, Epic Games Launcher and GOG Galaxy are unsupported in this picker. Games that require a client may fail to start. Local entries stay on this Mac and do not use store cloud sync.

### Troubleshoot a black screen in a local game

1. Stop the game. Under **Engine & graphics**, select **D3DMetal** and choose **Troubleshoot black screen**. The same action is in the controller layout’s game settings.
2. This turns on **Use Metal 3 compatibility mode** and **Send Wine & graphics diagnostic log** for that game only, after asking for sharing consent. Press **Play** again.
3. Under **Local game** on the desktop game page, choose **Show launch log** while the game runs or after it stops, fails or exits to reveal the latest session log in Finder.

To undo either setting, open **Engine & graphics → Advanced** and turn off **Use Metal 3 compatibility mode** or **Send Wine & graphics diagnostic log** separately. Both switches are also in the controller layout’s game settings. When logging is on and sharing consent is current, each session sends a sanitized log of up to 256 KB, your display name and verified email to WehniX by Discord; when sharing is off, logging is inactive. The local session log still keeps fixed startup-failure diagnostics on this Mac. Review logs for personal information. Compatibility varies by game.

## Play with Mods

Open an installed Windows game from Steam, Epic Games or GOG and use **Mods → Choose Mods Folder**. Select a trusted, unpacked folder outside the installation. **Play with Mods** uses it for that session. **Play** skips the linked folder. **Remove Link** leaves the originals in place. Back up your saves first. Mods can affect synced saves and online play.

- **Batman™: Arkham Knight** supports additive suit packs intended for a numbered DLC folder. Select the named suit folder itself. WehniX prefers DLC/401620 when present. A standalone numbered DLC folder containing Content/BmGame packages is also supported.
- **Unreal games** that load nested mod directories can use a pack containing a matching `Project/Content/Paks/~mods/` tree. Keep paired .utoc and .ucas files together.
- **Game-specific data packs** can include a `wehnix-mod.json` alongside their data. The in-app example shows the required store and game ID. The game must scan subfolders of the specified destination. Supported destinations are `Mods`, `Data/Mods`, `Content/Mods`, `Addons` and `Plugins/Mods`.
- **Stardew Valley** on Steam and GOG reads the selected directory through [Windows SMAPI](https://smapi.io/). Install SMAPI in the game folder first, then choose the parent of your unpacked mod folders. Use **Play with Mods** instead of the previous toggle.

For data packs WehniX creates a temporary subfolder named after the chosen pack, then removes unchanged staged files when the game exits. Keep your drive connected and allow room for a copy. Existing files are never replaced. Unknown layouts, installers and file replacement packs are unsupported. Metadata and folder checks cannot guarantee gameplay compatibility or safety.

Version 1.1.13 corrected Steam Cloud save names under macOS directory aliases and prevented empty backup folders after idle sync checks.

## Missing components

**Why can’t I see Download & Restore Components?** WehniX shows this button in **Settings → Engine & Graphics** only when it can’t verify or recover the required launcher components at startup. If the components pass verification, the button stays hidden. That’s expected, even when a game download fails. Restoring launcher components can’t replace a missing Steam game file list or sync saves.

If the button appears, use it to download the verified 1.9 GB installer and import the required components. You can also select a full 1.1.2 launcher you already have.

## External game storage

Choose **Uninstall** in a Steam game’s details or **Manage → Uninstall** for Epic and GOG. For an external install, keep the original drive connected. **Standard Uninstall** removes the installation, including saves and mods inside the game folder, and keeps separate environments. **Complete Uninstall** also removes verified local data for that game and account, including managed Windows environments and their saves. Cloud sync may cover only some files. Back up anything you want to keep before confirming.

When you install a new Steam, Epic or GOG game through WehniX, choose **This Mac** or **Choose External Drive…**. Select a connected, writable drive in Finder to download the game files directly to it. Reconnect that drive to resume the download, update the game or play.

In **Settings → Storage**, choose **Move All Games** to move eligible Steam, Epic and GOG installations to an external drive. To move one game, open its details and choose **Move Game**. Select the drive in Finder and keep it connected until WehniX finishes verifying the copy. Use **Move Game Back to This Mac** in game details to return it to internal storage.

Accounts, library records, engines and Wine environments stay in Application Support. Games keep their existing launch paths and per-game settings. Saves a game writes into its own installation directory travel with that game. Store cloud saves follow the title’s existing support and account settings.

Use an external HDD or SSD that macOS mounts locally with write access. Each moved game uses a growable disk image. On a test 8 TB exFAT volume, each empty image used approximately 0.8 GB before adding game files. Close the game and finish downloads and save sync before moving or ejecting the drive. Reconnect the drive before playing a moved game. Other games on the Mac remain available. Manually imported executables stay in their original locations.

## Controller layout

Connect a PlayStation 4, PlayStation 5 or Xbox controller over USB or Bluetooth and the launcher opens a console layout with your library. Opening a game shows the saved runtime, graphics and launch settings before you press Play, and starting still needs an explicit button press. Moving the mouse, trackpad or keyboard returns to the desktop layout, and controller input brings the console layout back. The behaviour can be turned off in Settings → Controller.

Version 1.1.4 fixes duplicate registrations of the same wired DualSense. For the Steam edition of Gears of War: E-Day on D3DMetal Wine, it selects native DualSense input on an idle game environment when only DualSense controllers are connected and no custom mappings are installed. Other setups keep their existing mappings, including the stock Wine and Logitech layouts. Native 64-bit games that import the older GameInput interface can use a compatible Microsoft redistributable already supplied by the game or installed in its bottle. Input support and button prompts depend on the game.

## Requirements

| | Windows gaming configuration |
| --- | --- |
| Mac | Use Apple silicon for the full gaming setup. Mullion, MTLD3D, Linux and the Epic Games and GOG download helper require it. Both bundled x86 Wine engines use Rosetta on Apple silicon. |
| macOS | The launcher interface requires macOS 14 or later. Linux and Epic Games and GOG downloads require macOS 26 or later. The bundled Wine engines, Mullion, MTLD3D and Linux D3DMetal require macOS 26.4 or later. |
| Memory | 16 GB RAM recommended, with 32 GB or more recommended for demanding games. These are recommendations. A tested minimum has not been established. Current development verification uses an M4 Pro with 48 GB. |
| Storage | Existing Windows gaming components occupy approximately 2 GB before extraction. Plan for at least 15 GB of free space for app installation and initial runtime setup, plus each game's requirements. Keep 20 GB or more available when updating runtimes. These are storage planning recommendations. Runtime extraction, caches and retained recovery versions vary by usage. |
| Compatibility | Support varies by game, graphics backend and runtime. Compatibility and performance on every Mac or game have not been established. |

## Installation

Download the DMG from [Releases](https://github.com/wehnnit/WehniX-Launcher/releases), open it and drag WehniX Launcher to Applications. For this ad-hoc signed release, macOS may require you to open System Settings → Privacy & Security and choose Open Anyway after the first launch attempt. An ad-hoc signature does not provide Apple Developer ID publisher verification or notarization. Review the release notes and checksum before approving it. Launch from Applications and follow setup. Native Mac games work on a fresh installation. Windows games need a compatible engine. The in-app update automatically carries over verified gaming components from a compatible earlier installation. Keep additional free space available for game installs and runtime updates.

## Updates

The launcher checks published releases automatically. It verifies downloads with the pinned publisher key and installs app updates on idle quit. After setup, startup verifies the installed engines before opening the library and reuses healthy copies. The launcher can repair a damaged bundled installation while games and save operations are idle. Separately approved engine updates and pinned runtime versions are preserved. The release website shows the current download automatically.

[Terms](https://wehnix-launcher.wehnit-studios.workers.dev/tos.html) · [Privacy](https://wehnix-launcher.wehnit-studios.workers.dev/privacy.html)

## Support

Report bugs through [Issues](https://github.com/wehnnit/WehniX-Launcher/issues). Include macOS version, Mac chip, RAM, launcher version, selected runtime and steps to reproduce. Redact account identifiers, tokens and personal paths from logs. Save files and installed games should be backed up before testing a new runtime.

## License

WehniX Launcher is proprietary software. This repository contains public release materials and approved release assets. Third-party components retain their own licenses and corresponding-source rights. See [LICENSE](LICENSE) and [THIRD-PARTY.md](THIRD-PARTY.md).
