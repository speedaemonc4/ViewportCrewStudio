# Viewport Crew Studio

Create a recruitable crew member or a playable character preset for **Starfield** from portraits. Preview the face, adjust the details and choose how to install it. Portrait processing happens on your PC.

**[Download 1.1.2 for Windows · 18.7 MB](https://github.com/speedaemonc4/ViewportCrewStudio/releases/download/v1.1.2/ViewportCrewStudio-Setup-1.1.2.exe)** &nbsp; · &nbsp; **[💬 Discord support](https://discord.gg/9KsH8PZevs)** &nbsp; · &nbsp; [Release notes](https://github.com/speedaemonc4/ViewportCrewStudio/releases/latest) &nbsp; · &nbsp; [User guide](docs/User-guide.txt)

## Install, update or repair

Use the same installer each time. Close Crew Studio first. Setup finds the installation registered to your Windows account and updates it in place. It checks your libraries and downloads only packages with missing, outdated or damaged files. A healthy installation can update offline. Run setup again any time to repair files.

**Already made crew?** Keep older hires assigned until you repair their plugins. Back up your save, close Starfield and your mod manager, then select **Crew member → My crew → Fix older ESM** for each older crew plugin. The repair keeps the character’s appearance and IDs and saves a backup in Exports. Player presets need no repair. See the [user guide](docs/User-guide.txt) for MO2 and Vortex instructions.

## Choose what to create

| Output | Where to use it |
| --- | --- |
| Crew member | Recruit your character at The Viewport in New Atlantis. Manage up to 16 crew members in the app. |
| Biometric ID | Choose a new starting face in Starfield character creation and edit it with the game’s controls. |
| CharGenMenu preset | Load the exported JSON in CharGenMenu with compatible versions of SFSE and CharGenMenu. |
| High Detail head | Use a fitted sculpt and photo-derived skin. Keep the plugin and both texture and mesh archives enabled together. |

## First installation

1. Close Starfield. Run the downloaded EXE on Windows 10 version 1809 or later, or Windows 11, 64-bit. Install outside the game, your mod manager and cloud-synced folders.
2. Let setup finish. It downloads and verifies the required libraries, about **3.1 GB** with an NVIDIA driver or **1.1 GB** on the CPU path. Allow about 13 GB or 6 GB of temporary working space respectively when setup and the app are on the same drive.
3. Choose **Crew member** or **Player preset**. Start with a sharp, evenly lit front portrait. Add a three-quarter view and a side view for better depth. Use a fictional adult, your own photos or an adult’s photos with permission.
4. Select **Build**. Review the result and adjust the appearance. Approve the preview before installing a crew member or exporting a player preset.

For crew members, choose direct game installation, Mod Organizer 2 or **ZIP file only**. For Vortex, import the exported ZIP as a local mod. Player presets always export to ZIP. For High Detail, keep the Skin Tone number shown at export. A different tone can hide the photo detail.

You need Starfield on PC and 16 GB of RAM. A GTX 16-series or RTX GPU with at least 6 GB of VRAM is recommended. AMD Radeon RX 5000 and newer and Intel Arc cards draw the previews. Support for them is new, and the app switches to the CPU if a card gives a wrong picture. CPU processing takes longer. Windows N editions also need the Media Feature Pack.

## Install help

Setup retries a failed Blender download through additional mirrors. If needed, put the [original Blender 4.5.18 Windows x64 ZIP](https://mirror.blender.org/release/Blender4.5/blender-4.5.18-windows-x64.zip) beside the installer. Keep its original name and leave it zipped. Select **Retry**. The installer checks the same SHA-256 digest for every source.

For help, [join V3ngeance Modding on Discord](https://discord.gg/9KsH8PZevs). To report a bug, [open an issue](https://github.com/speedaemonc4/ViewportCrewStudio/issues/new) with the installer version, step number and exact error. Keep private portraits, Windows account names and personal paths out of public reports.

## Files and privacy

Download the EXE from **Releases**. GitHub’s automatic source archives contain this distribution page and documentation. The installed app includes its C# and XAML source in `Source`, its Python scripts in `PortraitEngine` and build instructions in `Source/BUILD.txt`. [Source locations and credits](docs/SOURCES.txt) and [third-party terms](docs/THIRD-PARTY-TERMS.txt) describe the dependencies.

The app runs locally after setup. High Detail exports can contain recognizable photo-derived face textures. Share them only with permission.

Viewport Crew Studio is distributed under [GNU GPL version 3 with additional permissions](LICENSE). Third-party components retain their own licenses. This is an unofficial community tool for Starfield. Bethesda Softworks does not endorse it.
