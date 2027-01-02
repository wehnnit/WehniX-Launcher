# Third-party components

The proprietary launcher license applies only to original WehniX software. Wine, FEX, DXMT, LLVM, Neptune and other components retain their own licenses and source rights.

## 1.1.43 components

Version 1.1.43 changes launcher code only and reuses the authenticated 358-file resource catalogue (SHA-256 `d6a5bcad143448bdb14da3a701bf74a6afe7ec61668f8eba514122c70800d948`). The unchanged helper source archives `SteamContentHelper.Source.tar.gz` and `DirectStoreHelper.Source.zip` are available in the [1.1.43 distribution release](https://github.com/wehnnit/WehniX-Launcher-Distribution/releases/tag/v1.1.43).

## 1.1.42 components

Version 1.1.42 changes launcher code and updates `Assets.car` with bundled Epic Games and GOG vector provider marks in the authenticated 358-file resource catalogue (SHA-256 `d6a5bcad143448bdb14da3a701bf74a6afe7ec61668f8eba514122c70800d948`). The unchanged helper source archives `SteamContentHelper.Source.tar.gz` and `DirectStoreHelper.Source.zip` are available in the [1.1.42 distribution release](https://github.com/wehnnit/WehniX-Launcher-Distribution/releases/tag/v1.1.42).

## 1.1.41 components

Version 1.1.41 changes launcher code and re-signs the two SteamSessionHost binaries in its authenticated 358-file resource catalogue. The unchanged helper source archives `SteamContentHelper.Source.tar.gz` and `DirectStoreHelper.Source.zip` are available in the [1.1.41 distribution release](https://github.com/wehnnit/WehniX-Launcher-Distribution/releases/tag/v1.1.41).

## 1.1.40 components

The [distribution release](https://github.com/wehnnit/WehniX-Launcher-Distribution/releases/tag/v1.1.40) is the source location for `SteamContentHelper.Source.tar.gz` and `DirectStoreHelper.Source.zip`. Launcher code changed in 1.1.40; the 1.1.38 resource catalogue and helper sources are unchanged. The optional Vulkan (FEX) beta downloads components from [Mach9 v0.4.0](https://github.com/athei/mach9/releases/tag/v0.4.0), [Voile v26.3.0-28](https://github.com/Zagrios/Voile/releases/tag/v26.3.0-28) and [MetalVulkan v14.0](https://github.com/metalsharp/MetalVulkan/releases/tag/v14.0). See the app’s third-party notices for component licenses.

The launcher and updater include [Zstandard 1.5.7](https://github.com/facebook/zstd/tree/f8745da6ff1ad1e7bab384bd1f9d742439278e99) under the BSD 3-Clause license. The app includes the copyright and license in its third-party notices.

## Mullion and MTLD3D

Starting with 1.1.33, choosing Mullion downloads [Mullion v0.6-alpha](https://github.com/dttdrv/mullion/releases/tag/v0.6-alpha) from its upstream project. [Mullion source and build instructions](https://github.com/dttdrv/mullion/tree/f72fbd72085a84f73190893e5775865c5c7a45b6) are available under LGPL 2.1 or later. The installed runtime includes Mullion’s license, README, LLVM license and DXMT notices in `share/licenses/mullion/`.

The separate [MTLD3D runtime](https://github.com/athei/mtld3d/releases/tag/v0.20.0) downloads automatically on supported Macs. Both engines use [Mach9 Wine and FEX](https://github.com/athei/mach9/releases/tag/v0.4.0) and the ARM64 Steam bridge from [Voile](https://github.com/Zagrios/Voile/releases/tag/v26.3.0-28). WehniX fetches these components from their upstream projects and verifies the downloads and installed files on your Mac.

WehniX supplies three modified Wine ntdll modules under LGPL 2.1 or later. The [module archive and matching Wine source](https://github.com/wehnnit/WehniX-Launcher-Distribution/releases/tag/v1.1.25) include notices, license terms, the patch and rebuild instructions.

## WX-Wine 11.21.17 wow64cpu module

WehniX supplies a modified Wine 11.21 `wow64cpu.dll` with the Rosetta 2 32-to-64-bit transition workaround (WineHQ bug 60494, using the CrossOver 26.3.0 `lcall`/`lretq` approach) under LGPL 2.1 or later. The [patched source, patch, upstream archive, build recipe and notices](https://github.com/wehnnit/WehniX-Launcher/releases/download/v1.1.35/wx-wine-11.21.17-wow64cpu-sources.tar.gz) accompany the 1.1.35 release. The stock Wine controller libraries and their source above remain unchanged.

## Earlier releases

The 1.1.17 updater reuses verified Wine, Game Porting Toolkit and Linux runtime files from the user’s previous installation. The stock Wine controller driver and SDL library are distributed with corresponding source. [Controller sources](https://github.com/wehnnit/WehniX-Launcher/releases/download/v1.1.4/wx-wine-11.21.17-controller-sources.tar.gz)

Version 1.1.17 ships the same modified GPL-3.0 Obelisk controller helper with SDL 3.4.18. Its source archive contains the helper source, the SDL release source, licenses, and the build script. [Controller helper source](https://github.com/wehnnit/WehniX-Launcher/releases/download/v1.1.4/WehniX-Controller-Helper-1.1.4-source.tar.gz)

Version 1.1.17 includes the direct-store helper used for Epic and GOG installs. The source archive includes its external-drive free-space change. [Direct-store helper source](https://github.com/wehnnit/WehniX-Launcher/releases/download/v1.1.17/DirectStoreHelper.Source.zip)

Version 1.1.17 retains the GPL-2.0 Steam content helper based on DepotDownloader to recognize Steam .NET Framework packages. The archive includes the modified source, build script, tests, dependency lock file and license notices. [Steam content helper source](https://github.com/wehnnit/WehniX-Launcher/releases/download/v1.1.17/SteamContentHelper.Source.tar.gz)

Version 1.1.2 included the original runtime packages. Apple component use and redistribution remain subject to the supplied Apple license, including its noncommercial restrictions. Component notices and provenance are inside the runtime packages.

The [1.1.2 source index and helper archives](https://github.com/wehnnit/WehniX-Launcher-Distribution/releases/tag/v1.1.2) document those earlier runtime packages. Earlier engine source archives and upstream revisions are available in the [original distribution release](https://github.com/wehnnit/WehniX-Launcher-Distribution/releases/tag/v1.0.0-beta.1). The source-material index describes what each archive contains and identifies remaining provenance gaps; it does not claim that an upstream archive alone proves a complete corresponding-source match for every bundled dependency.

No source-availability flag or redistribution approval has been fabricated. Contact the project through the repository issues for component/source questions, without posting private account data.
