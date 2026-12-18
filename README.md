# Nikita · Parhelio

Systems engineering, static binary recompilation, Nintendo Wii U ports & toolchains, and native Apple Silicon software.

**Website:** [global.parhelio.ru](https://global.parhelio.ru) (Global) · [parhelio.ru](https://parhelio.ru) (RU/CIS)  
<!-- **AsiWin Portal:** [asiwin.parhelio.ru](https://asiwin.parhelio.ru) -->
**Documentation:** [EN Docs](https://parhelio.ru/docs/en/) · [RU Документация](https://parhelio.ru/docs/)  
**Launcher:** [Parhelio Launcher 1.5.0](https://global.parhelio.ru/#launcher) ([RU](https://parhelio.ru/#launcher)) · [GitHub (`parhelio-launcher`)](https://github.com/Nikita56792/parhelio-launcher) · [Standalone Builders (`parhelio-builders`)](https://github.com/Nikita56792/parhelio-builders)  
**Support:** [Boosty](https://boosty.to/parhelios/donate) · [ЮMoney](https://yoomoney.ru/to/4100119696403242) · **Contact:** `help@parhelio.ru`

---

## Flagship Projects

<!--
### Apple Silicon & Bare-Metal Windows
| Project | Stack | Summary |
|---|---|---|
| [**AsiWin**](https://github.com/Nikita56792/asiwin) | C · ARM64 · EL2 · WDF/WDDM | Native bare-metal Windows 11 ARM64 on Apple Silicon (M2 / M4 bring-up): thin EL2 hypervisor (`vGICv3`, CRB vTPM 2.0), EDK2 `AsiWinPkg`, dynamic ACPI, and custom NVMe/Display/Input/Power drivers. |
-->

### Nintendo Wii U Ports & Recompilation Toolchains
| Project | Stack | Summary |
|---|---|---|
| [**acnh-wiiu-recomp**](https://github.com/Nikita56792/acnh-wiiu-recomp) | C · PowerPC32 · GX2 | Static recompilation port of *Animal Crossing: New Horizons* (Switch v1.0.0 → Wii U, **Wave W.10.3-safe**): 3-core Espresso SMP, 2,278 native C HLEs (0-ULP Unicorn verified), `NVN → Latte GX2` with FXAA 3.11 & 7,459 shaders, `WRFX v2` RomFS, and Hardware-Twin verification. |
| [**switch-wiiu-recomp**](https://github.com/Nikita56792/switch-wiiu-recomp) | C · AArch64 → PPC32 · GX2 | Clean-room Nintendo Switch (`AArch64/Horizon/NVN`) → Wii U (`PowerPC32 Espresso/Cafe OS/Latte GX2`) static recompilation toolkit, runtime, `Maxwell → Latte` shader & asset pipelines, Hardware-Twin verifier, and Switch porting handbook. |
| [**buckshot-roulette-wiiu**](https://github.com/Nikita56792/buckshot-roulette-wiiu) | C++20 · GX2 · AX DSP | Native PowerPC port of *Buckshot Roulette* with local 1v1 TV + GamePad duel, 28 GX2 shaders + AMD CAS, AX IMA-ADPCM audio, VPAD/WPAD rumble, and Wii Remote speaker. Powered by [**cafe-gd-runtime**](https://github.com/Nikita56792/cafe-gd-runtime) and [**gd2cpp-wiiu**](https://github.com/Nikita56792/gd2cpp-wiiu). |
| [**minecraft-wiiu-dualscreen**](https://github.com/Nikita56792/minecraft-wiiu-dualscreen) | C++ · RedHills · GX2 | Dual-screen local co-op (TV 1080p AMD CAS + GamePad 480p with scaled touch UI and split Miles/AX audio) for *Minecraft: Wii U Edition* (v688). |
| [**slime-rancher-wiiu-port**](https://github.com/Nikita56792/slime-rancher-wiiu-port) | C# · C/PPC SIMD · Unity 5.6 | Clean-room porting wrapper, Espresso Core 2 Paired Singles SIMD culling `.rpl`, offline batching/WPVS/GCADPCM toolchain, and live 854×480 GamePad map for *Slime Rancher*. |

### Native macOS Applications (Apple Silicon)
| Project | Stack | Summary |
|---|---|---|
| [**Kraken**](https://github.com/Nikita56792/kraken) | Rust · C (BSD kext) · Open Core | Transparent compressed & deduplicated filesystem for Apple Silicon macOS (Open Core: `Apache-2.0` engine/CLI/NFS + 100% BSD `KrakenFS.kext` build 13 + zero-GPL `libjxl 0.13.0`; proprietary `Kraken.app` `.pkg` on Parhelio). 469 → 181 GB (2.60×), up to 9.7–14 GB/s reads. |
| [**Epidaurus**](https://github.com/Nikita56792/epidaurus) | Rust · FFmpeg 9 · SwiftUI | Native media player for Apple Silicon with VideoToolbox 4K/8K HEVC/AV1, multithreaded `VVdeC` H.266/VVC, HDR10/Dolby Vision EDR output, object-based Dolby Atmos HRTF, and direct torrent streaming. |
<!--
| [**Fovea**](https://github.com/Nikita56792/fovea) | Swift 6 · Core ML · Metal | Native 3D eye tracking for macOS (Apple Silicon): 60–120 Hz ProMotion, head-pose invariance, eyelid gestures, and music control via ANE + Metal GPU. |
| [**Real3D**](https://github.com/Nikita56792/real3d) | Swift · Metal · Core ML | Real-time screen/window capture → Full SBS 3D (`3840×1080 @ 60 fps`) for XREAL glasses on Apple Silicon using Depth Anything V2/V3 and Metal DIBR. |
-->

### Platform, Launcher & Documentation
| Project | Stack | Summary |
|---|---|---|
| [**Parhelio Launcher (`parhelio-launcher`)**](https://github.com/Nikita56792/parhelio-launcher) | Rust · Tauri v2 · React | Cross-platform **Parhelio Launcher 1.5.0** — BYOA-only Wii U builder & SD card installer (macOS, Windows, Linux) for Parhelio ports built locally from your own legal game copies. |
| [**Parhelio Builders (`parhelio-builders`)**](https://github.com/Nikita56792/parhelio-builders) | Rust · GUI & CLI | Standalone BYOA Wii U builders (GUI & CLI) for *Animal Crossing: New Horizons*, *Minecraft DualScreen*, *Buckshot Roulette*, and *Slime Rancher* — zero copyrighted assets included. |
| [**Parhelio Platform (`land`)**](https://github.com/Nikita56792/land) | React · Docusaurus · Tauri · Rust | Official website ([global.parhelio.ru](https://global.parhelio.ru) / [parhelio.ru](https://parhelio.ru)), bilingual technical wiki, and documentation portal for **Parhelio Launcher 1.5.0** (BYOA-only Wii U builder & SD installer). |

---

## Materials & Technical Write-Ups

- [Parhelio Technical Wiki (EN)](https://parhelio.ru/docs/en/) / [Техническая документация (RU)](https://parhelio.ru/docs/)
- [Parhelio Launcher 1.5.0 (Global)](https://global.parhelio.ru/#launcher) / [Parhelio Launcher 1.5.0 (RU/CIS)](https://parhelio.ru/#launcher) · [GitHub (`parhelio-launcher`)](https://github.com/Nikita56792/parhelio-launcher) · [Standalone Builders (`parhelio-builders`)](https://github.com/Nikita56792/parhelio-builders)
- [Creation History, Benchmarks & AI-Assisted Engineering Methodology](https://parhelio.ru/docs/en/history/creation-and-ai/)
- [Release Journal & Hardware Benchmarks](https://global.parhelio.ru/#updates)
- [Mirrors & Deployment Architecture](https://parhelio.ru/docs/en/infrastructure/mirrors-and-deploy/)

---

## Support & Collaboration

If these tools, ports, or technical write-ups are useful to you:

- **Boosty (RU & International):** [boosty.to/parhelios/donate](https://boosty.to/parhelios/donate)
- **ЮMoney (RU):** [yoomoney.ru/to/4100119696403242](https://yoomoney.ru/to/4100119696403242)

Open to systems engineering collaboration, R&D projects, hardware testing partnerships, and technical inquiries: **`help@parhelio.ru`**

---

*Disclaimer: Parhelio is an independent software and clean-room systems engineering project. It is not affiliated with, endorsed by, or sponsored by Nintendo Co., Ltd., Apple Inc., or any original game publishers or trademark holders. All recompilation toolchains and game ports require users to supply their own legally obtained game copies and contain no copyrighted game assets.*
