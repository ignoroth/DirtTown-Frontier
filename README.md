# Ignoroth Frontier 2-Way

**A tracked mobile screening plant with selectable material separation for Dirt Town.**

[Download v0.9.5](https://github.com/ignoroth/DirtTown-Frontier/releases/tag/v0.9.5) · [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3867839081) · [Report an issue](https://github.com/ignoroth/DirtTown-Frontier/issues)

> [!IMPORTANT]
> The Steam Workshop vehicle alone does not provide functional material sorting. The separate Frontier Sorter native plugin and a compatible Native Mod Loader are required.
>
> **Currently supported test build:** Dirt Town Staging 5 — Steam build `27700264` (game revision `d92831bb5c11`). Single-player sorting has been tested. Co-op and Linux dedicated server compatibility are experimental and not yet verified.

![Two Frontier screening plants connected in series, separating different materials](frontier-tandem-screening.webp)

*In-game single-player testing: two Frontier screeners running in series.*

## Features

- **Selectable two-way sorting:** the selected material exits on the side conveyor; all remaining material continues along the main conveyor.
- Sand, gravel and other supported in-game material types can be selected.
- Connect multiple screeners in series to create a multi-stage aggregate processing plant.
- Independently steered crawler tracks with three travel speeds.
- Adjustable discharge conveyors and folding transport configuration.
- Individually adjustable left, right and rear hopper walls, which fold automatically for transport.
- Hydraulic stabilization legs, external control panels, engine controls and operating sounds.
- Walkable working surfaces, visible moving material on the discharge conveyors and an amber rotating warning beacon.

![Detail of the Frontier screening deck, hopper, and side conveyor](frontier-machine-detail.webp)

## How material separation works

One Frontier separates one selected material at a time. Feed mixed material into the hopper, select the desired fraction and start screening. The selected fraction exits the side conveyor; the rest continues from the main conveyor.

For example, use two machines in series:

| Stage | Side conveyor | Main conveyor |
| --- | --- | --- |
| 1 — Sand | Sand | Everything except sand |
| 2 — Gravel | Gravel | Remaining material |

Additional machines can extract other supported materials. Use crushers or stockpiling conveyors to build a larger processing system.

## Installation

Download the release packages from [v0.9.5](https://github.com/ignoroth/DirtTown-Frontier/releases/tag/v0.9.5). Follow the instructions included in the ZIP. Use only one installation variant.

Two distribution options are available:

| Package | Intended use |
| --- | --- |
| **Workshop Companion** | For subscribers of the Frontier Steam Workshop item. Installs the necessary native components without installing a second copy of the vehicle. |
| **Standalone** | Complete machine and native plugin package for users who do not subscribe to the Workshop item. |

If you subscribe to the [Workshop item](https://steamcommunity.com/sharedfiles/filedetails/?id=3867839081), choose Workshop Companion. Do not load a local Standalone machine and the Workshop version at the same time. Existing 0.9.4 installer receipts should be rolled back using the original package before changing variants; disable any duplicate local vehicle that is restored.

The player setup uses the official [RaresKeY Dirt Town Native Mod Loader v0.7.9](https://github.com/RaresKeY/dirt-town-mods/releases/tag/v0.7.9) Runtime Only release. The installer verifies the upstream release checksums before installing the runtime. Compatible existing dtclient installations can be preserved through chainloading. dtclient itself is not distributed with Frontier.

### Windows

For a supported release, extract its ZIP and run `Install Frontier.cmd` with Dirt Town closed. Read and confirm any setup prompts. Subsequently, launch Dirt Town normally through Steam. No separate BAT script should be needed when playing.

### Linux / Steam Deck (Proton)

Extract the ZIP and run `bash install.sh` from a terminal in that directory (Python 3.11 or newer). The appropriate Wine DLL override also needs to be configured in Steam's launch options:

```text
WINEDLLOVERRIDES="version=n,b" %command%
```

Merge this with any existing overrides instead of replacing them wholesale. See the included player guide.

### Dedicated servers

Linux dtserver / Docker Compose integration is under testing. The experimental server guide is supplied with the relevant package. Keep a separate test instance and use the matching game build. Do not install an unverified build on an existing production server.

## Development status

| Component | Status |
| --- | --- |
| Windows single-player sorting | Tested successfully |
| Material separation and tandem screening | Demonstrated in single-player |
| Automatic Windows installer | 0.9.4 install and upstream download tested; v0.9.5 split launcher awaiting a live test |
| Linux / Proton gameplay | Awaiting live testing |
| Co-op and dedicated server synchronization | Experimental — not verified |

This native sorting plugin targets a specific game build. Updates to Dirt Town may require a compatible Frontier release. Use a backup of important saves for experimental testing.

## Reporting bugs

Open an [issue](https://github.com/ignoroth/DirtTown-Frontier/issues/new) with:

- Dirt Town Steam build and Frontier package version.
- Windows, Linux/Proton, or dedicated server; single-player or multiplayer.
- Steps to reproduce and expected versus actual behaviour.
- Relevant lines from `dt_mod_loader.log` and `ign_frontier2_sort.log`, if available.
- A screenshot where useful.

Please remove private connection details, account information, and any secrets from logs. Do not upload stock game files or executables.

## Development history

| Version | Milestone |
| --- | --- |
| 0.9.5 | Workshop Companion and Standalone distribution split; native-only Companion installer. |
| 0.9.4a | Improved Windows setup launcher; preserves existing security settings. |
| 0.9.4 | One-time player installer, verified runtime download and reversible installation. |
| 0.9.3 | Experimental co-op and dedicated-server test package. |
| 0.9.2 | Beacon and machine refinements. |
| 0.9.1 | Native Mod Loader integration. |
| 0.9.0 | Direct screening-deck material flow improvements. |

See [Releases](https://github.com/ignoroth/DirtTown-Frontier/releases) for published builds and detailed release notes.

## Credits

Developed by **Ignoroth**.

The Frontier is an independent community-created Dirt Town mod, inspired by real tracked aggregate screening equipment. Thanks to the Dirt Town developers and the community modding projects that make native plugin development possible.

- Native Mod Loader: [RaresKeY/dirt-town-mods](https://github.com/RaresKeY/dirt-town-mods)
- Dedicated server project: [EvanTrow/dirt-town-server](https://github.com/EvanTrow/dirt-town-server)

Not affiliated with the developers or equipment manufacturers.
