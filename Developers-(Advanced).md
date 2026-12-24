## Building Firmware

### Option 1: Nix Development Shell (Recommended)

The Nix flake provides the exact toolchain, Pico SDK, and dependencies used for official builds.

#### Prerequisites

- [Nix](https://nixos.org/download/) with [flakes enabled](https://nixos.wiki/wiki/Flakes)

> **Tip:** If you get an error about experimental features, add this to `~/.config/nix/nix.conf`:
> ```
> experimental-features = nix-command flakes
> ```

#### Enter the Shell

```bash
nix develop
```

This sets `PICO_SDK_PATH`, `PICO_EXTRAS_PATH`, and provides GCC ARM 14, CMake, `picotool`, and `pioasm` automatically.

If you use [direnv](https://direnv.net/), the environment loads automatically when you `cd` into the project (run `direnv allow` once).

#### Build

```bash
./build.sh              # all default targets
./build.sh Ultra        # specific target
./build.sh clean        # remove all build artifacts
./build.sh clean Ultra  # clean specific target
```

### Option 2: Manual CMake Setup

#### Prerequisites

- **GCC ARM Embedded 14.x** — [arm-gnu-toolchain-14.x](https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads) (`arm-none-eabi-gcc` on your `PATH`)
- **CMake 3.20+**
- **Python 3**
- **Git**
- **Zip**

#### Clone the Pico SDK

BlueSCSI uses a forked Pico SDK with Ultra hardware support. Check `flake.nix` for the exact pinned revision if it has moved ahead:

```bash
git clone --recurse-submodules https://github.com/bluescsi/pico-sdk-internal.git -b v2.2.0-UltraSupport-rel3
git clone --recurse-submodules https://github.com/raspberrypi/pico-extras.git -b sdk-2.2.0
```

Set the environment variables:

```bash
export PICO_SDK_PATH=/path/to/pico-sdk-internal
export PICO_EXTRAS_PATH=/path/to/pico-extras
```

#### Build with build.sh

```bash
./build.sh              # all default targets
./build.sh Ultra        # specific target
```

#### Build a Single Target Manually

Each target needs its own build directory. Configure once, then build:

```bash
mkdir -p build/Ultra && cd build/Ultra
cmake ../.. -DPICO_BOARD=bluescsi_ultra -DBLUESCSI_TARGET=Ultra -DCMAKE_BUILD_TYPE=Release
cmake --build . --parallel
```

After the initial configure, subsequent builds only need `cmake --build . --parallel` (re-run `cmake ../..` after changing `CMakeLists.txt` or linker script templates).

### Available Targets

| `BLUESCSI_TARGET` | `PICO_BOARD` | Description |
|---|---|---|
| `Pico` | `pico` | RP2040, no WiFi |
| `Pico_DaynaPORT` | `pico_w` | RP2040 + WiFi/DaynaPORT |
| `Pico_Audio_SPDIF` | `pico_w` | RP2040 + WiFi + SPDIF audio |
| `Pico_2` | `pico2` | RP2350, no WiFi |
| `Pico_2_DaynaPORT` | `pico2_w` | RP2350 + WiFi/DaynaPORT |
| `Pico_2_Audio_SPDIF` | `pico2_w` | RP2350 + WiFi + SPDIF audio |
| `Ultra` | `bluescsi_ultra` | RP2350B + I2S audio + WiFi |
| `Ultra_Wide` | `bluescsi_ultra_wide` | RP2350B + I2S audio + Wide SCSI |

Default targets built by `./build.sh`: all except `Pico` and `Pico_2`. `build.sh` maps target names to `PICO_BOARD` automatically.

### Build Artifacts

Built firmware lands in `build/output/`:

| File | Description |
|---|---|
| `BlueSCSI_<target>.uf2` | Flashable firmware via USB bootloader |
| `BlueSCSI_v<version>_<hash>.zip` | Universal firmware zip for SD card update |

Per-target `.elf` files (with debug symbols) and `BlueSCSI_bootloader.elf` are in `build/<target>/`. See [Updating Firmware](Updating-Firmware) for flashing instructions.

## USB Serial

Connect the Pico via USB to your computer. Use a terminal program like [Tera Term](https://github.com/TeraTermProject/teraterm/releases) (Win) or [CoolTerm](https://freeware.the-meiers.org/) (Mac/Win) to view real time logs from the Pico. Note the first logs may go by faster than the USB Serial starts. You can start with the SD Card out then insert it to see the config log.

You can control the device using a few simple commands, for instance you can reboot it by typing r. Type h to see the full list.

## Debugging / PicoProbe

```bash
# GDB (requires CMSIS-DAP debugger)
utils/run_gdb_rp2040.sh
```

Use `hbreak` in GDB for hardware breakpoints — RAM breakpoints can be unreliable on RP2040 since the boot routine overwrites them.

## Analyzing Crash

`arm-none-eabi-addr2line` is included in `nix develop` (from `gcc-arm-embedded-14`). Without Nix on macOS:

```bash
brew install gcc-arm-embedded
```

```bash
# Usage:
#    utils/analyze_crashlog.sh                # paste log to console, press ctrl-D to end
#    utils/analyze_crashlog.sh log.txt        # read log from file
#    utils/analyze_crashlog.sh log.txt path   # read log from file and find firmware at path
```

## Release

* On `main` edit `src/BlueSCSI_config.h` - set the date and `rel`, commit and tag, eg `v2024.09.15`
* Edit `src/BlueSCSI_config.h` back to date + 1 and `dev`
* Push tag `git push origin v2024.09.15`
* While action is running, create a release off the tag (GH Action should really do this itself)
* Generate release notes, note any commits or PR's. 
* Once action is done and notes updated push main.

## List of SCSI Commands implemented

I wrote this up quite a while ago, so may be outdated. Clause sections are in [https://www.staff.uni-mainz.de/tacke/scsi/SCSI2.html](https://www.staff.uni-mainz.de/tacke/scsi/SCSI2.html)

Command | OpCode | Type | Clause | BlueSCSI v1 | BlueSCSI v2 | PiSCSI
-- | -- | -- | -- | -- | -- | --
TEST UNIT READY | 00h | Mandatory | 8.2.16 | Y | Y | Y
REZERO UNIT | 01h | Optional | 9.2.13 | Y | Y | Y
REQUEST SENSE | 03h | Mandatory | 8.2.14 | Y | Y | Y
FORMAT UNIT | 04h | Mandatory | 9.2.1 | N | Y | Y
REASSIGN BLOCKS | 07h | Optional | 9.2.10 | N | N | Y
READ6 | 08h | Mandatory | 9.2.5 | Y | Y | Y
WRITE6 | 0Ah | Optional | 9.2.20 | Y | Y | Y
SEEK6 | 0Bh | Optional  | 9.2.15 | N | Y | N
SCSI Write sector buffer? | 0Fh | ? |   | N | Y | N
INQUIRY | 12h | Mandatory | 8.2.5 | Y | Y | Y
MODE SELECT6 | 15h | Optional | 8.2.9 | Y | Y | Y
RESERVE | 16h | Mandatory | 9.2.12 | N | Y | Y
RELEASE | 17h | Mandatory | 9.2.12 | N | Y | Y
COPY | 18h | Optional | 8.2.3 | N | N | N
MODE SENSE6 | 1Ah | Optional | 8.2.10 | Y | Y | Y
START STOP UNIT | 1Bh | Optional | 9.2.17 | N | Y | Y
RECEIVE DIAGNOSTICS RESULTS | 1Ch | Optional  | 8.2.13 | N | Y | N
SEND DIAGNOSTIC | 1Dh | Mandatory | 8.2.15 | Y | Y | Y
PREVENT-ALLOW MEDIUM REMOVAL | 1Eh | Optional | 9.2.4 | Y | Y | Y
READ CAPACITY | 25h | Mandatory | 9.2.7 | Y | Y | Y
READ10 | 28h | Mandatory | 9.2.6 | Y | Y | Y
WRITE10 | 2Ah | Optional | 9.2.21 | Y | Y | Y
SEEK10 | 2Bh | Optional  | 9.2.15 | N | Y | N
WRITE AND VERIFY | 2Eh | Optional  | 9.2.22 | N | Y | N
VERIFY | 2Fh | Optional | 9.2.19 | Y | Y | Y
SEARCH DATA HIGH | 30h | Optional | 9.2.14.2 | N | N | N
SEARCH DATA EQUAL | 31h | Optional | 9.2.14.1 | N | N | N
SEARCH DATA LOW | 32h | Optional | 9.2.14.3 | N | N | N
SET LIMITS | 33h | Optional | 9.2.16 | N | N | N
PRE_FETCH | 34h | Optional | 9.2.3 | Y | Y | N
SYNCHRONIZE CACHE | 35h | Optional | 9.2.18 | Y | Y | Y
LOCK-UNLOCK CACHE | 36h | Optional | 9.2.2 | Y | Y | N
READ DEFECT DATA | 37h | Optional | 9.2.8 | N | Y | Y
COMPARE | 39h | Optional | 8.2.2 | N | N | N
COPY AND VERIFY | 3Ah | Optional | 8.2.4 | N | N | N
WRITE BUFFER | 3Bh | Optional | 8.2.17 | Y | Y | N
READ BUFFER | 3Ch | Optional | 9.2.12 | Y | Y | N
READ LONG | 3Eh | Optional | 9.2.9 | N | N | Y
WRITE LONG | 3Fh | Optional | 9.2.23 | N | N | Y
CHANGE DEFINITION | 40h | Optional | 8.2.1 | N | N | N
WRITE SAME | 41h | Optional | 9.2.24 | N | N | N
READ TOC | 43h | ? |   | N | N | Y
GET EVENT STATUS NOTIFICATION | 4Ah | ? |   | N | N | Y
LOG SELECT | 4Ch | Optional | 8.2.6 | N | N | N
LOG SENSE | 4Dh | Optional | 8.2.7 | N | N | N
MODE SELECT10 | 55h | Optional | 8.2.8 | Y | Y | Y
MODE SENSE10 | 5Ah | Optional | 8.2.11 | Y | Y | Y
READ 16 | 88h | ? |   | N | N | Y
WRITE 16 | 8Ah | ? |   | N | N | Y
VERIFY 16 | 8Fh | ? |   | N | N | Y
SYNC CACHE 16 | 91h | ? |   | N | N | Y
READ CAPACITY 16 | 9Eh | ? |   | N | N | Y
REPORT LUNS | A0h | ? |   | N | N | Y
SKIP READ | E8h | IBM proprietary, e.g. AS/400 | [IBM Enterprise Storage Server SCSI Command Reference](http://ps-2.kev009.com/rs6000/manuals/SAN/ESS/2105_Model_ExxFxx/ESS_SCSI_Command_Reference_ExxFxx_SC26-7297-01.PDF#page=86) | N | N | N
SKIP WRITE | EAh | IBM proprietary, e.g. AS/400 | [IBM Enterprise Storage Server SCSI Command Reference](http://ps-2.kev009.com/rs6000/manuals/SAN/ESS/2105_Model_ExxFxx/ESS_SCSI_Command_Reference_ExxFxx_SC26-7297-01.PDF#page=87) | N | N | N