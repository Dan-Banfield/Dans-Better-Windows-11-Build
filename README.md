<h1 align="center">Dan’s Better Windows 11 Build</h1>
<p align="center">Repeatable Windows 11 Home installs from a Ventoy USB drive</p>

## Why I use this setup

Every time I reinstall Windows, I end up changing the same settings. I want file extensions visible, the taskbar aligned left and the classic right-click menu back. This [answer file](autounattend.xml) applies those preferences during a clean install.

I keep Microsoft's ISO unchanged. Ventoy pairs it with the XML at boot, so I can replace the ISO without rebuilding the installer. I still choose the disk, name the PC and create a local account.

> [!CAUTION]
> **Windows Setup wipes the entire disk you select**, including other operating systems and recovery partitions. Back up your data and disconnect drives you want to keep. Installing Ventoy also erases the USB drive.
>
> This configuration disables Microsoft Defender Antivirus, SmartScreen, Smart App Control and automatic Windows updates. It also downloads and runs [PS-SFTA](https://github.com/DanysysTeam/PS-SFTA) from a moving branch at first sign-in. Review the XML before booting. To keep Windows protections, change the settings in the [answer file generator](https://schneegans.de/windows/unattend-generator/) using the configuration link near the top of the XML and review the regenerated file.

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

[autounattend.xml](autounattend.xml) contains the DiskPart commands, Windows settings and first-login PowerShell scripts. WinGet attempts to install WordCraft, GridCraft, DeckCraft, PdfCraft and Helium, automatically accepting package and source agreements. Search for `Invoke-WebRequest` to inspect the external script download.

The answer file was created with [Christoph Schneegans' Windows Unattend Generator](https://schneegans.de/windows/unattend-generator/).
