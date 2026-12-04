# GPU Unlock for GeForce RTX 40 on Windows

[中文说明](README.zh-CN.md)

A one-click Windows installer that turns on the full-rate **FP32-accumulate tensor-core path** of GeForce RTX 40-series cards at every start, before Windows loads the NVIDIA driver. It comes with a small GUI and an on/off switch.

> **Experimental. Only the RTX 4090 has been tested by this project; the RTX 4080 (16 GB) is verified by a user report.** The other RTX 40-series cards are supported but untested (see [Supported cards](#supported-cards)). At every start it changes the firmware boot order and writes GPU registers. Read [Risks](#risks) first. Use at your own risk.

![Main window](docs/images/main-en.png)

## What you get

Matrix-math throughput on the one card tested (**RTX 4090** 24 GB, 450 W limit, PyTorch, single runs). Other cards have not been measured:

| Test | Locked (TFLOPS) | Unlocked | Change |
|---|---|---|---|
| TF32 4096³ | 83.7 | ≈130 | **+55 %** (about 2× per clock) |
| FP16, FP32 accumulate, 4096³ | 159.3 | ≈214 | **+35 %** |
| FP16, FP32 accumulate, 8192³ | 152.9 | ≈168 | +10 % |
| BF16, FP32 accumulate, 8192³ | 156.5 | ≈178 | +14 % |
| FP16 with FP16 accumulate, FP32 CUDA cores | — | — | no change |

- Numeric results are bit-identical before and after.
- The card stays at its power limit, so clocks drop and you do not get the theoretical 2×.
- Games, DLSS, ray tracing, INT8 and token-by-token LLM decoding do not benefit. Real applications (training, ComfyUI, LLM prefill) have not been measured.

## How it works

1. **Install.** The installer creates a hidden 300 MiB FAT32 partition with no drive letter, or uses a FAT32 USB drive you choose. It copies a small UEFI program there and adds a firmware boot entry, `GPU Unlock (auto)`, ahead of Windows.
2. **Firmware.** The NVIDIA firmware inputs (about 330 MB) are **downloaded and unpacked on your own PC**, with every file checked against a pinned SHA-256. This repository contains no NVIDIA firmware.
3. **Every start.** The UEFI program checks that this is the expected card in a cold state. It then lets the card's signed firmware apply the setting, resets the card, hands the display back and starts Windows. The screen goes black briefly. If a check fails *before* the card's display driver is released, nothing is written and Windows starts normally. If one fails *after* that point, the program stops and asks you to power off (see [Risks](#risks)).
4. **First start.** The program reads the card's identity read-only and saves it as `PROFILE.TXT`. On the tested card it then unlocks in the same start; other cards follow the careful path described under [Supported cards](#supported-cards).
5. **Volatile.** The setting is lost at power-off and restart, so it is applied again at every start. The switch decides whether the *next* start unlocks, because the unlock has to happen before the NVIDIA driver loads.

## Supported cards

Made for **GeForce RTX 40-series** cards: RTX 4090, 4080, 4080 SUPER, 4070 Ti SUPER, 4070 Ti, 4070 SUPER, 4070 and 4060 Ti 8 GB (standard memory sizes, one card per PC). **The RTX 4090 was tested by this project; the RTX 4080 (16 GB) and the RTX 4060 Ti (8 GB) are verified by user reports ([#8](../../issues/8), [#25](../../issues/25)); the other cards are untested.**

The RTX 4070 Ti SUPER exists with two different chips: the common AD103 version (PCI ID `10DE:2705`) and a later AD102 version (`10DE:2689`, a cut-down RTX 4090 chip). Both are accepted. The AD102 version was added from the public PCI ID list and press reports after a user report; this project has never run on one.

The RTX 4080 (16 GB, `10DE:2704`) is **verified by a user report** ([#8](../../issues/8)), not by this project's own tests: on one PC (Ryzen 7 7800X3D, Windows 11, driver 617.42) the trial unlocked, automatic unlock then worked at every start over several cold boots, and the user measured FP16 matrix math with FP32 accumulate going from 92.7 to 178.1 TFLOPS. It still follows the careful path below, because one report from one PC is not a test of every board. On a second 4080 (ASUS ROG STRIX Z790-E, [#9](../../issues/9)) the previous build unlocked the card but stopped at the display handoff, and the screen stayed black until the PC was powered off; setting a display mode on the reconnected output, as the reporter did, fixed it three times out of three. The current build contains the same idea, written here and not yet tested on that board.

The RTX 4080 SUPER (16 GB, `10DE:2702`, stock memory) has **one user report** ([#28](../../issues/28)), also not this project's own test: on a Gainward card (MSI MAG B650 TOMAHAWK WIFI, Ryzen 7 7800X3D, Windows 11, driver 621.01) the trial unlocked with a single display, automatic unlock then worked at every start, and BF16 matrix math with FP32 accumulate went from 92.2 to 161.3 TFLOPS at the same clocks. With three displays on the card the trial stopped cleanly at `ownership` until the reporter built pull request [#4](../../pull/4), which is not part of this build. Like the 4080, it still follows the careful path below.

The RTX 4060 Ti 8 GB (AD106, `10DE:2803`) is **verified by a user report** ([#25](../../issues/25)), not by this project's own tests. It was added from the public PCI ID list. On one PC (MSI B450M PRO-M2 MAX with BIOS A.10, Ryzen 5 3600, ASUS RTX 4060 Ti 8 GB, Windows 10 Pro 22H2, driver 596.21) the first start read the card (chip id `0x196000a1`, 8188 MiB, and the same cold-state values as the bigger chips), the trial unlocked it, automatic unlock then worked at a later start, and the user measured FP16 matrix math with FP32 accumulate going from 44.5 to 69.3 TFLOPS (1.9× per clock; the 160 W power limit lowers the clock), with bit-identical results. Two things were needed on that board. CSM had to be turned off (see [Requirements](#requirements)). And the firmware did not start the boot entry by itself until the program was reinstalled onto the Windows disk and *Boot Option #1* was set to `GPU Unlock (auto)` in the BIOS; both were changed together, so one of them helped. The 4060 Ti still follows the careful path below. The 16 GB card (`10DE:2805`) has not been tried and is not accepted yet.

On every card other than the RTX 4090 the program is more careful (all of it can be undone from the window):

1. **Read only.** After installing, the first start only reads the card and saves its profile. Nothing is written to the card.
2. **One trial.** You click **Try unlock once**. The next start tries a single unlock. The permission is used up *before* the attempt, so if the screen stays black, nothing repeats.
3. **Automatic only after it worked.** **Turn on auto-unlock** only appears after a trial was verified on your PC. Until then the switch only keeps the boot program on (it reads the card and waits); you can switch it off at any time, which also cancels a pending trial.

Not supported: RTX 4090 D, 48 GB modded cards, laptop GPUs, RTX 4060, the RTX 4060 Ti 16 GB and its AD104 version, 30- and 50-series, more than one supported card in a PC. The installer refuses these cards, and it warns when another display adapter is present (the boot program itself refuses to run unless the screen is on the supported card).

If you try another card, please [open an issue](../../issues/new/choose) with the result, successful or not.

## Requirements

The installer's **Check system** button checks each of these and refuses to install if one fails.

| | |
|---|---|
| GPU | Exactly one supported card (see above), with its standard memory size (24 GB for the 4090, 16 GB for the 4080 family and 4070 Ti SUPER, 12 GB for the 4070 Ti, 4070 SUPER and 4070, 8 GB for the 4060 Ti) |
| OS | Windows 10 / 11, 64-bit |
| Boot | UEFI (not Legacy/CSM), with CSM (legacy boot support) **off** in the BIOS. **Check system** cannot see CSM. With CSM on, an MSI B450 board ([#25](../../issues/25)) handed the card over with bus mastering switched on, and the boot program refused to enroll it (`enroll: PCI state not suitable ... command=0x100007` in the boot log). On MSI boards CSM is turned off by setting *Windows 10 WHQL Support* to Enabled |
| Secure Boot | **Off** (the boot program is unsigned) |
| BitLocker / Device Encryption | **Off** (changing the boot path would trigger recovery) |
| Display | Connected to the supported card only |
| Space | An NTFS volume on a GPT disk that can shrink by 304 MiB, or a FAT32 USB drive with 150 MB free; about 400 MB for the downloads (the check wants at least 1 GB free on the drive that holds the cache) |

**Not supported:** 48 GB modded cards, RTX 4090 D, laptop GPUs, multi-GPU, Secure Boot on.

## Tested vs untested

| Verified on the test PC | Not verified |
|---|---|
| Windows 11 Pro 24H2 (26100), driver 610.88 | Windows 10, Home and Server editions |
| The trial flow (read only, wait, one trial, confirm), forced onto the 4090 with a `trial_required=1` profile key | **Every card other than the 4090.** The RTX 4080 16 GB and the RTX 4060 Ti 8 GB are confirmed by user reports (see Supported cards), not by this project. The chip table and the VRAM and chip-id checks for AD103 and AD104 are written from upstream documentation, and the entries for the AD102 4070 Ti SUPER and the AD106 4060 Ti from the public PCI ID list; apart from those two reports, none of them was ever run on such a card |
| ASUS ROG STRIX Z790-H (BIOS 3107), i7-14700KF, ASUS RTX 4090 | Other boards and other 4090 brands; some firmware ignores or resets boot-order changes made from Windows (seen in [#25](../../issues/25)) |
| Install, uninstall (the volume is restored to its exact size), switch on/off, re-enroll | USB-drive mode, rollback after a failed install |
| First-start enrollment plus unlock, unlock after cold boot and restart, more than 10 successful unlocks | Behaviour after sleep (S3; the unlock is expected to be lost), with Fast Startup on, after Windows or BIOS updates |
| Download, size and SHA-256 checks against a pre-filled cache and a local TLS 1.3 test server | A real online download on a fresh PC (the nvidia-utils address moved to the Arch Linux archive after CachyOS removed the old file, [#17](../../issues/17); this project has not run the installer's downloader against the new address; if a download fails, copy the file into the cache by hand) |
| UI at 100 %, and simulated 125 % and 150 % scaling | User names or paths with non-ASCII characters |

**Reports from other machines are very welcome.** Please open an issue with your board, BIOS version, GPU brand, Windows version and the boot log (button **Boot log**; the `FINAL` line matters most).

## Install

1. Turn **Secure Boot** and **CSM** off in the BIOS, and **BitLocker / Device Encryption off** in Windows. Back up important data.
2. Download the release zip (or clone this repository), open `installer\` and double-click **`GPU-Unlock-Installer.cmd`**. Accept the administrator prompt.
3. Click **Check system**. Every item must say *Pass*; a *Warning* is advisory (an experimental card always shows one).
4. Click **Install…**, choose the internal partition (recommended) or a USB drive, tick the risk box (and, for an experimental card, the extra box), and click **Install**.
5. Restart when asked. On an experimental card, click **Try unlock once** and restart again; after a successful trial click **Turn on auto-unlock**.

If **Boot log** still shows no log after a restart, the boot program did not run: some firmware puts Windows Boot Manager back in first place. Start `GPU Unlock (auto)` once from the firmware boot menu (F11 on MSI, F8 on ASUS, often F12 elsewhere), and set it as the first boot option in the BIOS. In one report ([#25](../../issues/25)) the firmware started the program at every start only after two changes made together, so one of them helped: installing it onto the same disk as Windows (choose the Windows volume in the **Install…** dialog, or `-TargetVolume C` on the command line), and setting *Boot Option #1* to `GPU Unlock (auto)` in the BIOS.

The interface is entirely English or entirely Chinese. Switch with **中文 / English** at the top right.

Command line (administrator PowerShell, inside `installer\`):

```powershell
powershell -ExecutionPolicy Bypass -File core.ps1 check
powershell -ExecutionPolicy Bypass -File core.ps1 install -Mode partition -TargetVolume D -DryRun
powershell -ExecutionPolicy Bypass -File core.ps1 trial        # experimental cards: arm one trial unlock
powershell -ExecutionPolicy Bypass -File core.ps1 enable | disable | status | logs | reenroll | uninstall
powershell -ExecutionPolicy Bypass -File core.ps1 install -AcceptExperimental   # needed for an experimental card
```

`-DryRun` prints the plan without changing anything. `-Lang en|zh` picks the output language.

## Daily use

- **Switch.** The *Auto-unlock at start-up* switch turns the unlock on or off from the next start.
- **Status.** The big card shows whether *this* start is unlocked. Every restart clears the unlock, and the next start applies it again if the switch is on.
- **Skip once.** To skip the unlock for one start, open the firmware boot menu (F8 on ASUS, often F11 or F12 elsewhere) and choose *Windows Boot Manager*.
- **Try unlock once** (experimental cards only). Arms one trial for the next start. After a trial worked, the same button becomes **Turn on auto-unlock**.
- **Re-enroll card.** Use this after a GPU swap, a BIOS update or a change to board settings. It also resets the trial state.
- **Uninstall.** This removes the boot entry and the partition, and gives the space back.

To check the speed yourself, run `python tools/bench_gemm.py <label>` (needs PyTorch with CUDA) and compare a locked and an unlocked start. TF32 shows the clearest difference.

The full Chinese manual is in [docs/MANUAL-zh.md](docs/MANUAL-zh.md). It covers troubleshooting, where the files live and manual removal with `bcdedit`.

## The boot program never runs

The installer starts the boot program through a firmware boot entry, *GPU Unlock (auto)*, which it creates from Windows with `bcdedit` and puts first in the boot order. Some boards do not follow that order. In user reports, several MSI boards and one ASRock board started *Windows Boot Manager* anyway, moved the entry back, or removed it ([#14](../../issues/14), [#16](../../issues/16), [#25](../../issues/25), [#28](../../issues/28), [#32](../../issues/32), [#35](../../issues/35)). The boot program then never runs and writes no boot log. When the firmware reports that it started a different entry, the window says *The boot program did not run at the last start*. On this project's own board (ASUS) the entry works as created.

What worked for users (not tested by this project):

- **MSI.** In the BIOS, set *Boot Option #1* to *UEFI Hard Disk*, and put *GPU Unlock (auto)* first under *UEFI Hard Disk Drive BBS Priorities* ([#28](../../issues/28)). On some MSI boards *GPU Unlock (auto)* is listed directly as a boot option; set it as *Boot Option #1* ([#25](../../issues/25)).
- **Boot menu.** If the entry is listed in the firmware boot menu (F11 on MSI), starting it from there runs the program for that start ([#25](../../issues/25)).
- **ASRock.** One user added a second entry for the same file from a UEFI shell with `bcfg boot add`, and that entry started at every boot ([#32](../../issues/32)). This is an advanced step; a wrong command changes the boot order.

A boot order set in the BIOS is not controlled by the window's switch. To turn auto-unlock off, change the BIOS order back as well, or pick *Windows Boot Manager* in the boot menu to skip one start.

## Risks

- **Black screen.** The boot program writes GPU registers at every start, with nobody watching. If the transaction fails midway, the program halts and asks you to power off, so the PC can hang on a black screen. Hold the power button, then use the boot menu to start *Windows Boot Manager* and turn the switch off. On an experimental card this can happen during the one trial; the trial permission is already used up, so nothing repeats.
- **Other cards are mostly untested.** For every card except the RTX 4090 the settings come from upstream documentation, not from this project's tests (the RTX 4080 16 GB has one successful user report, [#8](../../issues/8)). A wrong value is meant to make the program stop before writing (the card must match its chip id, memory size and cold-state registers), but this has not been exercised on those cards.
- **Fast Startup.** With Fast Startup on, *Shut down* resumes a saved Windows session instead of starting fresh. That was not tested, and it can clash with files the boot program changes. **Check system** warns about it; turn it off or always use *Restart*.
- **Disk changes.** Partition mode shrinks one of your volumes. Back up first.
- **Unsigned code.** The scripts and the EFI program are unsigned, so antivirus or SmartScreen may warn. You can build the EFI yourself and compare hashes; see [efi/README.md](efi/README.md).
- **Legal.** This is not legal advice. NVIDIA's driver and firmware terms, anti-circumvention laws (for example 17 U.S.C. §1201) and export-control rules may apply where you live. Decide for yourself whether you may use this.

## Repository layout

| Path | Contents |
|---|---|
| `installer/` | `GPU-Unlock-Installer.cmd`, `gui.ps1` (WinForms GUI), `core.ps1` (all actions), `payload/` (the prebuilt `gpuunlock.efi`, the hash manifest and the local firmware tools) |
| `efi/` | Complete source of `gpuunlock.efi`, its build script, and the patch against upstream |
| `.github/` | Issue templates, including a report form for other cards |
| `tools/bench_gemm.py` | A/B benchmark |
| `docs/` | Chinese manual and screenshots |

## Credits and license

This builds on public research and code: [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock), [TOTORONG/AD103_win_unlocker](https://huggingface.co/TOTORONG/AD103_win_unlocker) and [brandonjank/gpu-unlock-ada](https://github.com/brandonjank/gpu-unlock-ada), among others. See [NOTICE.md](NOTICE.md).

Licensed under **GPL-2.0-only** ([LICENSE](LICENSE)). Third-party parts keep their own notices. This project is not affiliated with or endorsed by NVIDIA. NVIDIA, GeForce and RTX are trademarks of NVIDIA Corporation and are used here only to say which hardware this works with.
