# Nikita · Parhelio

Systems engineering, static binary recompilation, Apple Silicon bare-metal bring-up, and native macOS software.

**Website:** [global.parhelio.ru](https://global.parhelio.ru) · [parhelio.ru](https://parhelio.ru) (RU/CIS)  
**AsiWin Portal:** [asiwin.parhelio.ru](https://asiwin.parhelio.ru)  
**Documentation:** [EN Docs](https://parhelio.ru/docs/en/) · [RU Документация](https://parhelio.ru/docs/)  
**Launcher:** [Parhelio Launcher](https://parhelio.ru/#launcher) · **Contact:** `help@parhelio.ru`

---

## Flagship Projects

### Apple Silicon & Bare-Metal Windows
| Project | Stack | Summary |
|---|---|---|
| [**AsiWin**](https://github.com/Nikita56792/asiwin) | C · ARM64 · EL2 · WDF/WDDM | Native bare-metal Windows 11 ARM64 on Apple Silicon (M2 / M4 bring-up): thin EL2 hypervisor (`vGICv3`, CRB vTPM 2.0), EDK2 `AsiWinPkg`, dynamic ACPI, and custom NVMe/Display/Input/Power drivers. |

### Native macOS Applications (Apple Silicon)
| Project | Stack | Summary |
|---|---|---|
| [**Kraken**](https://github.com/Nikita56792/kraken) | Rust · Swift · C (`kext`) | Transparent background file compression and deduplication for macOS (`FastCDC + LZ4/Zstd + BLAKE3`): Finder virtual volume (`NFSv3` + Fast Unpack), APFS Fast Compress, and optional native `KrakenFS.kext` (6.4–6.7 GB/s cold read on M4 Max). |
| [**Epidaurus**](https://github.com/Nikita56792/epidaurus) | Rust · FFmpeg 9 · SwiftUI | Native media player for Apple Silicon with VideoToolbox 4K/8K HEVC/AV1, multithreaded `VVdeC` H.266/VVC, HDR10/Dolby Vision EDR output, object-based Dolby Atmos HRTF, and direct torrent streaming. |

### Nintendo Wii U Ports & Recompilation Toolchains
| Project | Stack | Summary |
|---|---|---|
| [**acnh-wiiu-recomp**](https://github.com/Nikita56792/acnh-wiiu-recomp) | C · PowerPC32 · GX2 | Static recompiler (`Switch AArch64 → C → Wii U PPC32`), native C HLE runtime, `NVN → Latte GX2` shader translator, and `WRFX v2` RomFS pipeline for *Animal Crossing: New Horizons*. |
| [**buckshot-roulette-wiiu**](https://github.com/Nikita56792/buckshot-roulette-wiiu) | C++20 · GX2 · AX DSP | Native PowerPC port of *Buckshot Roulette* with local 1v1 TV + GamePad duel, 28 GX2 shaders + AMD CAS, AX IMA-ADPCM audio, VPAD/WPAD rumble, and Wii Remote speaker. Powered by [**cafe-gd-runtime**](https://github.com/Nikita56792/cafe-gd-runtime) and [**gd2cpp-wiiu**](https://github.com/Nikita56792/gd2cpp-wiiu). |
| [**minecraft-wiiu-dualscreen**](https://github.com/Nikita56792/minecraft-wiiu-dualscreen) | C++ · RedHills · GX2 | Dual-screen local co-op (TV 1080p AMD CAS + GamePad 480p with scaled touch UI and split Miles/AX audio) for *Minecraft: Wii U Edition* (v688). |
| [**slime-rancher-wiiu-port**](https://github.com/Nikita56792/slime-rancher-wiiu-port) | C# · C/PPC SIMD · Unity 5.6 | Clean-room porting wrapper, Espresso Core 2 Paired Singles SIMD culling `.rpl`, offline batching/WPVS/GCADPCM toolchain, and live 854×480 GamePad map for *Slime Rancher*. |

---

## Materials & Technical Write-Ups

- [Parhelio Technical Wiki (EN)](https://parhelio.ru/docs/en/) / [Техническая документация (RU)](https://parhelio.ru/docs/)
- [Creation History, Benchmarks & AI-Assisted Engineering Methodology](https://parhelio.ru/docs/en/history/creation-and-ai/)
- [Release Journal & Hardware Benchmarks](https://global.parhelio.ru/#updates)
- [Mirrors & Deployment Architecture](https://parhelio.ru/docs/en/infrastructure/mirrors-and-deploy/)

---

## Support & Collaboration

If these tools, ports, or hardware write-ups are useful to you:

- **Boosty (RU & International):** [boosty.to/parhelios/donate](https://boosty.to/parhelios/donate)
- **ЮMoney (RU):** [yoomoney.ru/to/4100119696403242](https://yoomoney.ru/to/4100119696403242)

Open to systems engineering collaboration, R&D projects, hardware testing partnerships, and technical inquiries: **`help@parhelio.ru`**
