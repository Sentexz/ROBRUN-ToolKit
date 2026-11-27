<div align="center">

# SENTEX TOOLKIT

### Windows Hardware Identity & System Maintenance Toolkit

**Crimson interface · Desktop workspace · System utilities**

![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-252525?style=for-the-badge&logo=windows&logoColor=white)
![C#](https://img.shields.io/badge/C%23-.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Desktop](https://img.shields.io/badge/Desktop-WinForms-E5484D?style=for-the-badge)
![License](https://img.shields.io/badge/License-Beerware-orange?style=for-the-badge)

</div>

---

## About

**SENTEX Toolkit** is a Windows utility project written in C#. Its desktop application combines hardware-identity-related registry utilities, system-cleaning and network-maintenance actions in a single Windows Forms workspace.

The current interface is branded with SENTEX's dark crimson theme. The application opens with a loading screen and then presents a workspace with separate modules, settings and an activity log.

> This README describes the source code included in this repository. It does not imply that every operation is supported on every Windows build or that every feature is safe to run on a production machine.

## Features present in the source

### Desktop workspace

- **Spoofer module** — exposes selectable operations related to Windows and hardware identifiers. The source includes registry operations involving disk identifiers, network adapter addresses, computer name, GUID-related values, display information, EFI/SMBIOS-related values and product/system IDs.
- **System Cleaner module** — includes maintenance actions involving temporary files, DNS and TCP/IP configuration, browser data, Windows event logs, network configuration and application-related cleanup.
- **Activity log** — displays recorded before/after entries during the application's session. The source also writes text log files to a `Logs` directory beside the application.
- **Language setting** — Spanish and English strings are included.
- **Crimson visual theme** — custom dark styling, red accents, navigation, loading screen and window controls.

### Additional command-line project

The repository also contains `Sentex.Tools/HardwareIdTool`, a separate .NET console project. Its source includes Windows Registry inspection and modification routines related to system and hardware identifiers. It is not part of the `Sentex.sln` desktop solution; it has its own solution file.

## Repository structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── up.bat
│
├── Sentex/
│   ├── Sentex.sln
│   ├── images/
│   │   ├── computer.png
│   │   └── *.gif
│   └── Sentex.Desktop/
│       ├── Sentex.Desktop.csproj
│       ├── Program.cs
│       ├── WorkspaceForm.cs
│       ├── StartMenuForm.cs
│       ├── Spoofer.cs
│       ├── SystemCleaner.cs
│       ├── ActivityLog.cs
│       ├── ActivityLogStore.cs
│       ├── ActivityLog.resx
│       ├── SystemCleaner.resx
│       ├── Spoofer.resx
│       ├── SentexTheme.cs
│       ├── LanguageService.cs
│       ├── LoadingForm.cs
│       ├── app.manifest
│       └── sentex.ico
│
└── Sentex.Tools/
    ├── Sentex.Tools.sln
    └── HardwareIdTool/
        ├── HardwareIdTool.csproj
        └── Program.cs
```

## Technology

| Component | Configuration in project |
|---|---|
| Main application | C# / Windows Forms |
| Main target framework | `net10.0-windows7.0` |
| Main assembly name | `SENTEX` |
| Secondary console tool | C# |
| Console target framework | `net6.0` |
| UI library | Siticone.Desktop.UI 2.1.1 |
| Notifications | Microsoft.Toolkit.Uwp.Notifications 7.1.3 |
| Build integration | Fody 6.8.0 / Costura.Fody 5.7.0 |

## Build

### Requirements

- Windows 10 or Windows 11.
- Visual Studio 2022 or a compatible .NET SDK installation.
- The **.NET desktop development** workload for building the WinForms application.
- .NET 10 SDK for the desktop project.
- .NET 6 SDK if you also intend to build the separate console project.
- Internet access during the initial NuGet package restore.

### Build the desktop application

Open `Sentex/Sentex.sln` in Visual Studio, allow NuGet restore to complete, choose **Release**, and build the solution.

Or use a terminal from the repository root:

```powershell
dotnet restore .\Sentex\Sentex.sln
dotnet build .\Sentex\Sentex.sln --configuration Release
```

### Build the separate console project

```powershell
dotnet restore .\Sentex.Tools\Sentex.Tools.sln
dotnet build .\Sentex.Tools\Sentex.Tools.sln --configuration Release
```

Build output is written to each project's `bin\Release` directory, under its target-framework folder.

## Important safety information

SENTEX contains code that can make system-level changes. In particular, the source includes routines that write to protected areas of the Windows Registry, alter network configuration, clear system or application data, and interact with services and processes.

These actions can cause loss of connectivity, application sign-in/session loss, changes to Windows configuration, or system instability. Some operations may require administrator privileges. Registry values and hardware-related identifiers are not interchangeable across Windows versions and devices.

**Before running or modifying this software:**

- Read the relevant source code and understand each operation.
- Test only in a disposable virtual machine or other controlled environment.
- Create a restore point and verified backups before making system changes.
- Do not run bulk-cleaning or registry-changing actions on a machine containing data you cannot afford to lose.
- Do not use the toolkit to bypass bans, evade anti-cheat or security controls, impersonate another device, or violate the terms of a third-party service.

This project is not a Microsoft product and is not affiliated with or endorsed by Microsoft, Riot Games, Epic Games, Ubisoft, Discord, or any other third-party service referenced in the source.

## Known limitations

- The repository does not include automated tests.
- The project files target different .NET versions: the desktop app targets .NET 10 for Windows, while the separate console project targets .NET 6.
- Several operations depend on Windows Registry locations, services, network adapters, installed applications and permissions; availability and behavior can vary by machine.
- The activity log is maintained in memory for the current session (up to 250 entries) and the desktop source writes individual text log files for recorded operations.
- The included source should be reviewed and validated before being treated as production-ready.

## License

The repository includes the **Beerware License (Revision 42)**. See [`LICENSE`](LICENSE) for the exact license text.

---

<div align="center">

**S E N T E X**

<sub>Windows Toolkit · Crimson Interface</sub>

</div>
