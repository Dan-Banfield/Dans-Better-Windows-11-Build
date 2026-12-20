<h1 align="center">Dan’s Better Windows 11 Build</h1>
<p align="center">Repeatable Windows 11 Home installs from a Ventoy USB drive</p>

## What this build does

I use this [answer file](autounattend.xml) to set up Windows 11 Home x64 from an unchanged Microsoft ISO. You choose the language, target disk, PC name and local account. Setup handles partitioning, removes unwanted Windows components and applies my desktop preferences.

> [!CAUTION]
> **Windows Setup wipes the entire disk you select**, including other operating systems and recovery partitions. Back up your data and disconnect drives you want to keep. Installing Ventoy also erases the USB drive.
>
> This configuration disables Microsoft Defender Antivirus, SmartScreen, and Smart App Control. It keeps Windows Update paused. It also downloads and runs [PS-SFTA](https://github.com/DanysysTeam/PS-SFTA) from a moving branch at first sign-in. Review the XML before booting. To keep Windows protections, change the settings in the [answer file generator](https://schneegans.de/windows/unattend-generator/) using the configuration link near the top of the XML and review the regenerated file.

### Apps installed at first sign-in

WinGet needs internet access and accepts package and source agreements automatically. These are the installation targets. Downloads can fail, so check the Start menu after signing in.

| App | What the build does |
| --- | --- |
| Helium | Installs the browser for the current user, then tries to make it the default for HTTP, HTTPS, `.htm` and `.html`. |
| WordCraft | Installs a word processor for all users. |
| GridCraft | Installs a spreadsheet editor for all users. |
| DeckCraft | Installs a presentation editor for all users. |
| PdfCraft | Installs a PDF app for all users. |

The ArtCraft installer requires Windows 11 24H2 or later. The scripts leave document and PDF file associations alone. **Edge removal depends on finding Helium**, even if setting it as the default browser failed.

### What gets removed

Setup targets the following apps and optional components when present. The exact list depends on the Windows image.

| Category | Removal targets |
| --- | --- |
| Microsoft apps and services | Copilot, Cortana, Bing Search, News, Weather, Maps, Microsoft 365 hub, Family, Wallet and Dev Home |
| Communication and planning | Both Teams packages, Skype, Phone Link, People, OneSync, To Do, Sticky Notes and Power Automate Desktop |
| Media and creative tools | Clipchamp, Paint 3D, 3D Viewer, Mixed Reality Portal and legacy Windows Media Player |
| Games | Solitaire Collection, Xbox app, Game Bar, Xbox overlays, identity provider, speech overlay and Edge Game Assist |
| Help and utilities | Get Help, Get Started, Feedback Hub, Quick Assist, Steps Recorder, WordPad, Internet Explorer and OpenSSH Client |
| Language and sign-in | Handwriting, speech recognition, text-to-speech and Windows Hello face components |

Setup also removes OneDrive setup files and its startup entry, and targets Recall and the Remote Desktop Connection client for removal. If you rely on face sign-in, accessibility tools or SSH, review those choices before installing.

### What gets disabled or changed

- **Security and updates.** Windows Security notifications and the tray icon are hidden. The `PauseWindowsUpdate` task renews a seven-day pause at boot and daily, so manually resuming updates may only work temporarily. The build also adjusts active hours to reduce automatic restarts.
- **Accounts and scripts.** Local passwords never expire. PowerShell uses the machine-wide `RemoteSigned` policy. Setup disables the User Choice Protection Driver (UCPD) and its scheduled task to allow changes to default app associations.
- **Start and taskbar.** Starts with empty pins and a left-aligned taskbar. Hides Search and Task View, disables Widgets and Bing web results, and adds **End task** to the taskbar context menu.
- **Desktop and File Explorer.** Uses dark mode with a blue accent and no transparency. Shows file extensions, restores the classic right-click menu, enables long paths and turns off mouse pointer acceleration.
- **Suggestions and reminders.** Suppresses suggested apps, Start recommendations, account prompts, sync notifications and backup reminders.

## Install with Ventoy

### 1. Prepare the USB drive

Use a spare USB drive with at least 16 GB and an x64 PC licensed for Windows 11 Home. Download the [Windows 11 x64 multi-edition ISO](https://www.microsoft.com/software-download/windows11) with Home included. Use 24H2 or later for the first-login app installer.

If you already have a Ventoy drive, skip straight to step 2. Otherwise, [download Ventoy](https://www.ventoy.net/en/download.html) and follow its [installation guide](https://www.ventoy.net/en/doc_start.html). Choose the USB device by model and capacity before selecting **Install**. Ventoy offers Windows and Linux installers. On macOS or another host, use a supported machine for this one-time step. You can copy the files from any system that can write to the USB data partition.

### 2. Copy three files

Open the large Ventoy data partition. Leave the small VTOYEFI partition alone.

![USB layout with Windows11.iso in ISO and autounattend.xml and ventoy.json in ventoy](docs/media/architecture.png)

1. Create an `ISO` folder. Copy the Microsoft ISO into it and rename the file to `Windows11.iso`.
2. Create a `ventoy` folder alongside `ISO`. Download [autounattend.xml](autounattend.xml) and [ventoy.json](ventoy.json) using GitHub's **Download raw file** button and put both in `ventoy`.
3. If you already have a `ventoy.json`, merge the entry into its `auto_install` array to preserve your other settings. Check the filenames for hidden extra extensions, then eject the drive.

### 3. Boot and choose the target disk

1. Start the target PC from the USB using its UEFI boot menu. Select **Windows11.iso** in Ventoy and choose the **autounattend.xml** template when prompted. The option to boot without a template skips these customizations.
2. Follow the language prompts. Match the disk index to the intended drive by size and model. **Stop if you cannot identify it.** Setup repartitions that drive and installs Windows 11 Home.
3. On restart, boot from the internal disk. Follow the prompts for the computer name and local account. Allow the first-login scripts to finish.
4. Check activation, Windows Security and Windows Update before everyday use. Verify that the apps you want installed successfully. The downloads require internet access.

## Under the hood

[Ventoy's Auto Install plugin](https://www.ventoy.net/en/plugin_autoinstall.html) uses the exact paths in [ventoy.json](ventoy.json). If the template menu never appears, check both paths against the diagram and confirm that the JSON is on the large partition.

[autounattend.xml](autounattend.xml) contains the DiskPart commands, Windows settings and first-login PowerShell scripts. Search for `RemovePackage.ps1`, `RemoveCapability.ps1` and `RemoveFeature.ps1` to review the removal lists. Search for `Invoke-WebRequest` to inspect the external script download.

The answer file was created with [Christoph Schneegans' Windows Unattend Generator](https://schneegans.de/windows/unattend-generator/).
