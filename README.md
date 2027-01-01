# WifiRemote

## Original project

- Original repository: https://github.com/MPExtended/WifiRemote
- Original author(s): MPExtended team
- Licence: GNU General Public License v3.0 (see LICENSE).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

WifiRemote server plugin for MediaPortal 1.39 (x86 + x64)

Ported to **MediaPortal 1.39** and built for **x86 and x64**. The plugin assembly
is AnyCPU, so the same DLL runs in both clients.

## Installation

Ready-made package: `dist/WifiRemote-0.8.5.2027.mpe1` - install it from MediaPortal Configuration via
*Extensions -> File -> Install package*.

Do not use the online catalogue tile for this plugin: it still offers the old
upstream build, which is not MediaPortal 1.39 compatible.

## Building

Requirements: Visual Studio Build Tools (MSBuild) and a MediaPortal 1.39
installation (use the x64 program folder for the 64-bit client, the x86
installation path for the 32-bit client).

```
msbuild Sources/DemoClient/DemoClient.csproj /t:Rebuild /p:Configuration=Release /p:Platform=AnyCPU ^
  /p:MediaPortalInstallPath="C:\Program Files\Team MediaPortal\MediaPortal\"
```

## Status

* builds against MediaPortal 1.39 (Release) with 0 errors
* loads in both the x86 and the x64 MediaPortal 1.39 test client
* package validated structurally and installed headless via MpeCore
* 0.8.5.2027 bundles the ZXing.Net 0.16.9 zxing.dll runtime dependency for QR pairing (Plugins\process)

Origin and licence: see `NOTICE.md`.
