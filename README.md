# armbian-builder
Automated Armbian OS image builder.

## Build configuration

Each `BOARD_KERNEL_PAIRS` entry in [`build.env`](./build.env) uses the format
`board:kernel:runner`, where `runner` is `host-x64` or `host-arm`.

> [!IMPORTANT]
> **no guarantee that the packages are up-to-date and functional**
> (there is no influence on some things)

See the [releases](https://github.com/LizenzFass78851/armbian-builder/releases) to download the releases

## Armbian Images
| Product | Board | Link |
|:------------------:|:--------------:|:--------------:|
| Armbian Desktop | bananapim2ultra | [desktop](https://github.com/LizenzFass78851/armbian-builder/releases/tag/bananapim2ultra-desktop) |
| Armbian Minimal | bananapim2ultra | [minimal](https://github.com/LizenzFass78851/armbian-builder/releases/tag/bananapim2ultra-minimal) |
| Armbian Standard | bananapim2ultra | [standard](https://github.com/LizenzFass78851/armbian-builder/releases/tag/bananapim2ultra-standard) |
| Armbian Desktop | rpi4b | [desktop](https://github.com/LizenzFass78851/armbian-builder/releases/tag/rpi4b-desktop) |
| Armbian Minimal | rpi4b | [minimal](https://github.com/LizenzFass78851/armbian-builder/releases/tag/rpi4b-minimal) |
| Armbian Standard | rpi4b | [standard](https://github.com/LizenzFass78851/armbian-builder/releases/tag/rpi4b-standard) |
| Armbian Desktop | uefi-x86 | [desktop](https://github.com/LizenzFass78851/armbian-builder/releases/tag/uefi-x86-desktop) |
| Armbian Minimal | uefi-x86 | [minimal](https://github.com/LizenzFass78851/armbian-builder/releases/tag/uefi-x86-minimal) |
| Armbian Standard | uefi-x86 | [standard](https://github.com/LizenzFass78851/armbian-builder/releases/tag/uefi-x86-standard) |

### Build state: 
[![Build Armbian Image](https://github.com/LizenzFass78851/armbian-builder/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/LizenzFass78851/armbian-builder/actions/workflows/build.yml)
[![Update Tagged Versions](https://github.com/LizenzFass78851/armbian-builder/actions/workflows/update_tagged_versions.yml/badge.svg?branch=main)](https://github.com/LizenzFass78851/armbian-builder/actions/workflows/update_tagged_versions.yml)

> [!NOTE]
> - The IMGs published there are split into 1.9 GB files each when the IMGs are bigger then 1.9 GB.
>   - Put these back together under Linux using the cut command.
>   - On Windows this is possible with 7zip.
> - This automation uses the source code from [armbian/build](https://github.com/armbian/build) and this repository contains the source code for armbian/build so that the automation can provide these packages for the above-mentioned systems
