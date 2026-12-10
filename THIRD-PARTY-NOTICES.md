# Independent optional component

ExplorerBlurMica 2.1.0 is made by **Maplespe** and its contributors.

- Project and terms: https://github.com/Maplespe/ExplorerBlurMica
- Official release: https://github.com/Maplespe/ExplorerBlurMica/releases/tag/2.1.0
- Archive: https://github.com/Maplespe/ExplorerBlurMica/releases/download/2.1.0/Release_x64.zip
- SHA-256: `71f678c2356a11a18f9b1e3935d64e035c4f3db71ecf76ff3d27878694f358d5`

Astra Desktop does not bundle this component, claim authorship of it, modify its binary, or build it from the historical repository source. Release 2.1.0 is downloaded directly from the author's release only after the user invokes installation. The author's included ReadMe is preserved. Source availability and terms for this external component are controlled by its author; historical source in the repository is not necessarily the complete source of current binaries.

Microsoft .NET Windows Desktop Runtime is included in the self-contained Astra distribution under Microsoft's .NET redistribution terms. WPF and .NET are projects of the .NET Foundation and Microsoft: https://github.com/dotnet/wpf and https://github.com/dotnet/runtime.

Windows SDK .NET projections and C#/WinRT runtime support are used to read the effective Windows transparency preference. C#/WinRT is copyright Microsoft Corporation, MIT licensed: https://github.com/microsoft/CsWinRT. A copy of its license is included in `licenses/Microsoft-CsWinRT-LICENSE.txt`.

## Optional dock and complete tray

Windhawk 2.0.0-beta.1 is by Ramen Software / Michael Maltsev and contributors (GPL-3.0). Mac Island & Dock 3.4.1 is by caliberda (cesarkali), GPL-3.0. These independent components are installed separately into Astra's private portable profile; they are not embedded into the Astra EXE.

- Windhawk, source and license: https://github.com/ramensoftware/windhawk
- Pinned installer: https://github.com/ramensoftware/windhawk/releases/tag/2.0.0-beta.1
- Installer SHA-256: `c1b437e0a4684966aafa19a61f74994d069f72d602df273d7ebf7b6bc0fce4f4`
- Mod: https://windhawk.net/mods/mac-island-dock
- Mod source / license: https://github.com/ramensoftware/windhawk-mods/blob/main/mods/mac-island-dock.wh.cpp

The official CLI installs the mod binary and stores its source in the private profile's `AppData/ModsSource`. Astra limits this profile's engine targets to `explorer.exe` and `windhawk.exe`. Notification takeover, clipboard preview, weather, updates and AI usage features are disabled in Astra's preset. Native taskbar clipping used when the mod cannot style a Windows build is implemented by Astra and restores the original window region when disabled or on exit.

## Optional taskbar glass background

Windows 11 Taskbar Styler 1.11.2 is by **m417z / Michael Maltsev**, GPL-3.0. It is installed independently through the official Windhawk CLI when the user enables bottom-panel glass. Its original binary and source are stored by Windhawk in Astra's private portable profile; no part of the mod binary is embedded into the Astra EXE.

- Mod: https://windhawk.net/mods/windows-11-taskbar-styler
- Source / license: https://github.com/ramensoftware/windhawk-mods/blob/main/mods/windows-11-taskbar-styler.wh.cpp
- Styling API and built-in WindhawkBlur material: https://github.com/ramensoftware/windows-11-taskbar-styling-guide

Astra supplies its own narrow style configuration for the taskbar background fill and stroke. It does not apply the mod's bundled themes or lower the opacity of taskbar text, icons, folder windows or other applications. Disabling the mod restores its original XAML properties.

## Windows installer

Setup.exe is built with [NSIS 3.12](https://nsis.sourceforge.io/) by the NSIS contributors, using its zlib compression module. The installer engine, Modern UI, bundled plug-ins and zlib module are used under the zlib/libpng license. The NSIS license notices are included in `licenses/NSIS-LICENSE.txt` in the installed application. The optional portable Astra ZIP does not contain the NSIS installer engine.
