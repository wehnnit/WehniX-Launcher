# Third-party components

The proprietary launcher license applies only to original WehniX software. Wine, FEX, DXMT, LLVM, Neptune and other components retain their own licenses and source rights.

## Optional MTLD3D runtime in 1.1.25

Choosing MTLD3D downloads [Mach9 Wine and FEX](https://github.com/athei/mach9/releases/tag/v0.4.0), [MTLD3D](https://github.com/athei/mtld3d/releases/tag/v0.20.0) and the ARM64 Steam bridge from [Voile](https://github.com/Zagrios/Voile/releases/tag/v26.3.0-28) directly from the upstream projects.

WehniX supplies three modified Wine ntdll modules under LGPL 2.1 or later. The [module archive and matching Wine source](https://github.com/wehnnit/WehniX-Launcher-Distribution/releases/tag/v1.1.25) include notices, license terms, the patch and rebuild instructions.

## Earlier releases

The 1.1.17 updater reuses verified Wine, Game Porting Toolkit and Linux runtime files from the user’s previous installation. The stock Wine controller driver and SDL library are distributed with corresponding source. [Controller sources](https://github.com/wehnnit/WehniX-Launcher/releases/download/v1.1.4/wx-wine-11.21.17-controller-sources.tar.gz)

Version 1.1.17 ships the same modified GPL-3.0 Obelisk controller helper with SDL 3.4.18. Its source archive contains the helper source, the SDL release source, licenses, and the build script. [Controller helper source](https://github.com/wehnnit/WehniX-Launcher/releases/download/v1.1.4/WehniX-Controller-Helper-1.1.4-source.tar.gz)

Version 1.1.17 includes the direct-store helper used for Epic and GOG installs. The source archive includes its external-drive free-space change. [Direct-store helper source](https://github.com/wehnnit/WehniX-Launcher/releases/download/v1.1.17/DirectStoreHelper.Source.zip)

Version 1.1.17 retains the GPL-2.0 Steam content helper based on DepotDownloader to recognize Steam .NET Framework packages. The archive includes the modified source, build script, tests, dependency lock file and license notices. [Steam content helper source](https://github.com/wehnnit/WehniX-Launcher/releases/download/v1.1.17/SteamContentHelper.Source.tar.gz)

Version 1.1.2 included the original runtime packages. Apple component use and redistribution remain subject to the supplied Apple license, including its noncommercial restrictions. Component notices and provenance are inside the runtime packages.

The [1.1.2 source index and helper archives](https://github.com/wehnnit/WehniX-Launcher-Distribution/releases/tag/v1.1.2) document those earlier runtime packages. Earlier engine source archives and upstream revisions are available in the [original distribution release](https://github.com/wehnnit/WehniX-Launcher-Distribution/releases/tag/v1.0.0-beta.1). The source-material index describes what each archive contains and identifies remaining provenance gaps; it does not claim that an upstream archive alone proves a complete corresponding-source match for every bundled dependency.

No source-availability flag or redistribution approval has been fabricated. Contact the project through the repository issues for component/source questions, without posting private account data.
