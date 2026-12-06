# Aria Energy Duo

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" alt="Aria Energy Duo, one miner for NEB and Pearl" width="100%">
</picture>

**One miner for NEB and Pearl on the same NVIDIA cards. RTX 30, 40 and 50 series, Linux, HiveOS and Windows.**

[AriaPool NEB](https://pool.ariabrain.com/neb.html) | [AriaPool Pearl](https://pool.ariabrain.com/prl.html) | [Discord](https://discord.gg/7M966hHqfQ) | Linux x86-64, HiveOS and Windows | binaries only

NEB alternates two kinds of blocks, TESS and Kepler. Aria Energy Duo mines NEB during the TESS blocks and Pearl (PRL)
during the Kepler blocks: one program, both pools connected all the time, and the card goes from one side to the
other by itself. From block 30420, the upgrade of the NEB network, version 1.1.0 moves to the new NEB rules by itself
and keeps mining both. It is developed by the AriaPool team. This repository publishes the Linux, HiveOS and Windows
builds.

## Table of contents
- [Highlights](#highlights)
- [Download](#download)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Pools](#pools)
- [HiveOS](#hiveos)
- [Windows](#windows)
- [Main options](#main-options)
- [Fee](#fee)
- [Troubleshooting](#troubleshooting)
- [Support](#support)
- [License](#license)

## Highlights
- **Ready for block 30420.** From 1.1.0 the miner mines the NEB network before and after its upgrade at block 30420
  and switches to the new rules by itself, without a restart. Every NEB miner needs an update for this block.
- **Two engines on the card.** The NEB side is the engine of Aria Energy NEB, the Pearl side is the engine of
  Aria Energy PRL. Both stay loaded on the card, so the card changes side right away.
- **Ready when the block starts.** AriaPool NEB announces the model of the next block, so the miner is ready when a
  TESS block starts.
- **Checked at every start.** Each kernel of both sides is checked against its reference on your card, and every
  share found on the GPU is checked again on the CPU before it is sent. `--verify` runs the checks alone.
- **Nothing to install.** The miner only needs the NVIDIA driver.
- **Stays connected.** When a pool restarts or the network drops, the miner connects again by itself.
- **Small Pearl shares.** When the Pearl pool asks for them at login, the shares are sent compressed (gzip), a much
  smaller message. A pool that does not ask for them gets the shares as before.
- **Ready for HiveOS.** A HiveOS package (custom miner) comes with every version.

## Download
| File | Content |
|---|---|
| `aria-energy-duo-v<version>-linux-x86_64.tar.gz` | the miner, `neb-datasets.bin`, `run.sh`, README |
| `aria-energy-duo-<version>.tar.gz` | the HiveOS package (custom miner) |
| `aria-energy-duo-v<version>-windows-x86_64.zip` | the miner for Windows, `neb-datasets.bin`, `run.bat`, README (from 1.0.2) |

The files are in the [releases](../../releases) of this repository and on the AriaPool pages.

## Requirements
- An NVIDIA GeForce RTX 30, 40 or 50 series card, NVIDIA driver 580 or newer.
- Linux x86-64 with glibc 2.34 or newer: Ubuntu 22.04 and newer, HiveOS. Or Windows 10 (version 1803 or newer) or
  Windows 11, 64-bit.
- A NEB address (neb1...) and a Pearl address (prl1...).

This version was validated on RTX 50 series cards, one card per miner. On another card, run
`./aria-energy-duo --verify` first: it checks every GPU kernel of both sides on your card and says `VERIFY PASSED`.

## Quick start
```
tar -xzf aria-energy-duo-v<version>-linux-x86_64.tar.gz
cd aria-energy-duo-v<version>
./aria-energy-duo --neb-user YOUR_NEB_ADDRESS --prl-pool pearl.ariabrain.com:3341 --prl-wallet YOUR_PRL_ADDRESS -w rig1
```
Or put your two addresses in `run.sh` and start `./run.sh`: it starts the miner again if it stops on an error.

The miner uses every NVIDIA card of the rig. `-d 0,1` picks some of them.

## Pools
| | NEB side (`--neb-pool`) | Pearl side (`--prl-pool`) |
|---|---|---|
| Shared rewards | `neb.ariabrain.com:3370` (default) | `pearl.ariabrain.com:3341` |
| Solo | `neb.ariabrain.com:3371` | `pearl.ariabrain.com:3344` |
| Asia | `hk.neb.ariabrain.com`, `sg.neb.ariabrain.com` | `hk.pearl.ariabrain.com`, `sg.pearl.ariabrain.com` |
| North America | | `us.pearl.ariabrain.com` |
| Encrypted (TLS) | `stratum+tls://sg.neb.ariabrain.com:443` | `stratum+tls://sg.pearl.ariabrain.com:443` |

The regional entries use the same ports, and the solo port in TLS is 8443. Stats and payouts are on the
[AriaPool NEB](https://pool.ariabrain.com/neb.html) and [AriaPool Pearl](https://pool.ariabrain.com/prl.html) pages.

Other pools: give the NEB pool with `--neb-pool` (the miner finds its protocol by itself) and the Pearl pool with
`--prl-pool`. On a NEB pool that does not announce the model of the next block, the start of each NEB block is used
to prepare the card.

## HiveOS
In a new flight sheet:
1. Miner: pick "Custom miner".
2. Installation URL: `https://dl.ariabrain.com/duo-dl/aria-energy-duo-<version>.tar.gz`, or the link of the same
   file in the [releases](../../releases). Miner name: `aria-energy-duo`.
3. Wallet and worker template: your NEB address (neb1...).
4. Pool URL: the NEB pool, for example `neb.ariabrain.com:3370`.
5. Extra config arguments: `--prl-pool pearl.ariabrain.com:3341 --prl-wallet YOUR_PRL_ADDRESS`, and any other option.

## Windows
1. Unzip `aria-energy-duo-v<version>-windows-x86_64.zip`.
2. Edit `run.bat` (right click, Edit) and put your NEB address in `NEB_ADDRESS` and your Pearl address in `PRL_ADDRESS`.
3. Double-click `run.bat`. It starts the miner again if it stops on an error. Ctrl+C or closing the window stops it
   cleanly.

Or in a command prompt in that folder: `.\aria-energy-duo.exe --neb-user YOUR_NEB_ADDRESS --prl-pool
pearl.ariabrain.com:3341 --prl-wallet YOUR_PRL_ADDRESS -w rig1`. Nothing else to install: the program carries its
runtime. Some antivirus programs report every miner as unwanted software: check the SHA-256 of the archive
(`Get-FileHash -Algorithm SHA256 <file>` in PowerShell) against `SHA256SUMS-windows.txt` of the release before you allow
it. Windows drivers do not take clock offsets through NVML: set the clocks with an overclocking tool for your card.

## Main options
```
    --neb-pool <host:port>   NEB pool (default: AriaPool NEB)
    --neb-user <address>     your NEB address (neb1...), or address.worker
    --neb-protocol <p>       auto (default), aria or neb-pool
    --neb-tls                encrypted connection to the NEB pool
    --neb-blocks <kind>      NEB blocks mined: burst (default), tess, kepler or all
    --neb-part <percent>     burst, from block 30420: the share of each NEB block given to NEB (default 4.3)
    --prl-pool <host:port>   Pearl pool
    --prl-tls                encrypted connection to the Pearl pool
    --prl-wallet <address>   your Pearl address (prl1...)
    --prl-pass <password>    password sent to the Pearl pool (default x, or d=<difficulty> on pools that read it)
-w, --worker <name>          worker name (default: the hostname)
-d, --devices <list>         GPUs to use, e.g. 0,1 (default: all)
    --stats-file <f>         write JSON stats every 10 s
    --quiet-turns            no line per change of side
    --no-color               uncolored output
    --verify                 check every GPU kernel of both sides and exit
-V, --version                print the version and exit
```
Until block 30420 the default mines NEB during the TESS blocks and `--neb-blocks kepler` does the opposite (NEB during
the Kepler blocks, Pearl during the TESS blocks). From block 30420 the default gives NEB a short burst at the start of
each NEB block and Pearl the rest of the time. `--neb-blocks all` mines NEB only from that block.
`./aria-energy-duo --help` lists every option, with the clocks per side.

## Fee
1 % on each side: one minute every 100 minutes, on NEB and on Pearl.

## Troubleshooting
- **"the Pearl pool and your Pearl address are required".** Give both `--prl-pool` and `--prl-wallet`.
- **No NEB share right after the start.** The first TESS block after a start or a reconnection is used to prepare
  the card. NEB shares come from the next TESS block.
- **"GLIBC_2.34 not found".** The system is older than the miner needs: glibc 2.34 or newer (Ubuntu 22.04 and newer).
- **Another program on the same card.** The NEB side uses the free memory of the card for its tables: keep the card
  for the miner.
- **The clock options do nothing.** `--neb-coffset`, `--prl-coffset` and the other clock options go through NVML and
  need the miner to run as root. On Windows, the drivers do not take clock offsets through NVML: the miner says so
  and stops. Leave these options out.

## Support
- [Aria DevCode Discord](https://discord.gg/7M966hHqfQ)
- [AriaPool NEB](https://pool.ariabrain.com/neb.html) and [AriaPool Pearl](https://pool.ariabrain.com/prl.html)

## License
Binaries only. The NEB side is built on the NEB reference software, released under the Apache License 2.0, included
in [LICENSE](LICENSE).
