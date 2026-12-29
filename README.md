# Orion Bootstrapper

Lightweight .NET Framework 4.8 WPF installer (`Orion-Setup.exe`) for Orion.

## What It Does

1. Checks and installs missing runtime prerequisites (VC++ Redistributables, WebView2, .NET Desktop Runtime 8.0 x64).
2. Creates the install layout under `%LOCALAPPDATA%\Orion` (`autoexec`, `scripts`, `workspace`, `bin`, `runtimes\win-x64\native`).
3. Downloads `OrionUI.exe` into `%LOCALAPPDATA%\Orion\OrionUI.exe`.
4. Creates the `Orion` desktop shortcut (`%USERPROFILE%\Desktop\Orion.lnk`).
5. Launches `OrionUI.exe`.

## Build

Requires the .NET SDK (with .NET Framework 4.8 targeting pack) on Windows:

```powershell
dotnet build Bootstrapper.csproj -c Release
```

Output binary: `bin\Release\net48\Orion-Setup.exe`
