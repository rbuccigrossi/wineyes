# Building and packaging WinEyes

The original `wineyes.sln` and `wineyes.vcproj` are preserved as historical
Visual Studio 2008 project files. For current development, open
`wineyes-modern.sln` in Visual Studio 2022 or build it from a Visual Studio
Developer Command Prompt.

## Requirements

- Visual Studio 2022 with the C++ Build Tools workload
- Windows 10/11 SDK
- Win32/x86 build tools

WinEyes is an ANSI Win32 GUI application. The modern project intentionally
keeps the Win32/x86 and MultiByte settings from the original project.

## Build

Build Release or Debug from Visual Studio, or run:

```text
msbuild wineyes-modern.sln /t:Build /p:Configuration=Release /p:Platform=Win32
```

The executable is written to `bin\Release\wineyes.exe` or
`bin\Debug\wineyes.exe`.

## Package

Install Inno Setup, then build the installer with:

```text
iscc installer\wineyes.iss
```

The installer is written to `dist\WinEyes-1.2-Setup.exe`.

The installer includes the executable, README, and GPL license notice, creates
Start Menu and optional desktop shortcuts, and registers an uninstaller. The
source README did not specify a GPL version, so `LICENSE.txt` records
GPL-2.0-or-later and should be confirmed by the copyright holder before a
public release.
