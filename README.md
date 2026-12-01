# ThinkPad P — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-10-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ThinkPad P** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ThinkPad P1 Gen 1 - X1 Extreme 1st Gen** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-P-Hackintosh-EFI/releases/download/latest/ThinkPad-P1-Gen-1-X1-Extreme-1st-Gen-EFI.7z) · [Details](https://ocboot.com/thinkpad-p1-gen-1-x1-extreme-1st-gen-efi/) |
| **ThinkPad P1 Gen 2 - X1 Extreme Gen 2** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-P-Hackintosh-EFI/releases/download/latest/ThinkPad-P1-Gen-2-X1-Extreme-Gen-2-EFI.7z) · [Details](https://ocboot.com/thinkpad-p1-gen-2-x1-extreme-gen-2-efi/) |
| **ThinkPad P1 Gen 3 - X1 Extreme Gen 3** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-P-Hackintosh-EFI/releases/download/latest/ThinkPad-P1-Gen-3-X1-Extreme-Gen-3-EFI.7z) · [Details](https://ocboot.com/thinkpad-p1-gen-3-x1-extreme-gen-3-efi/) |
| **ThinkPad P15v Gen 1** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-P-Hackintosh-EFI/releases/download/latest/ThinkPad-P15v-Gen-1-EFI.7z) · [Details](https://ocboot.com/thinkpad-p15v-gen-1-efi/) |
| **ThinkPad P50** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-P-Hackintosh-EFI/releases/download/latest/ThinkPad-P50-EFI.7z) · [Details](https://ocboot.com/thinkpad-p50-efi/) |
| **ThinkPad P51** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-P-Hackintosh-EFI/releases/download/latest/ThinkPad-P51-EFI.7z) · [Details](https://ocboot.com/thinkpad-p51-efi/) |
| **ThinkPad P52** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-P-Hackintosh-EFI/releases/download/latest/ThinkPad-P52-EFI.7z) · [Details](https://ocboot.com/thinkpad-p52-efi/) |
| **ThinkPad P52s** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-P-Hackintosh-EFI/releases/download/latest/ThinkPad-P52s-EFI.7z) · [Details](https://ocboot.com/thinkpad-p52s-efi/) |
| **ThinkPad P53** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-P-Hackintosh-EFI/releases/download/latest/ThinkPad-P53-EFI.7z) · [Details](https://ocboot.com/thinkpad-p53-efi/) |
| **ThinkPad P71** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-P-Hackintosh-EFI/releases/download/latest/ThinkPad-P71-EFI.7z) · [Details](https://ocboot.com/thinkpad-p71-efi/) |

## Model Notes & BIOS Settings

### ThinkPad P1 Gen 1 - X1 Extreme 1st Gen

This build is for the 4K display variant; compatibility with the 1080p variant is unconfirmed.

ThinkPad P1 / X1 Extreme 2018 (i7-8850H + Quadro P2000, 4K display) Hackintosh, verified on Monterey 12.6. Paired with an OOB Broadcom Wi-Fi card—AirDrop and Handoff work properly, making for a fairly complete setup.

Supports P1 Gen 1 and X1 Extreme 1st Gen (1080p and 4K display variants).

In BIOS, set Graphics Device to Hybrid.

Brightness control does not work on OLED display variants; use the QuickShade utility for software brightness adjustment.

### ThinkPad P1 Gen 2 - X1 Extreme Gen 2

ThinkPad P1 Gen 2 (9th Gen Coffee Lake-H platform, i7-9750H + Quadro T1000) Hackintosh, verified on Sonoma 14.6. Good compatibility and relatively straightforward installation.

Notes: This EFI is for the 1080p display variant only; 4K display variants exist for this model and are not interchangeable.

Compatible models: P1 Gen 2 & X1 Extreme Gen 2.

### ThinkPad P1 Gen 3 - X1 Extreme Gen 3

Compatible models: P1 Gen 3 & X1 Extreme Gen 3.

### ThinkPad P15v Gen 1

ThinkPad P15v 2020 (10th Gen Comet Lake-H platform, i7-10750H + Quadro P620) Hackintosh. Initial 2022 release targets Monterey 12.3.1; an updated EFI added in 2024-06 targets Sonoma 14.5.

In BIOS, you generally only need to disable Secure Boot and leave other settings at default.

Working: iGPU, audio, Ethernet, Wi-Fi, Bluetooth, trackpad, battery, webcam, Thunderbolt / Type-C.
Not working: SD card reader, external display.

### ThinkPad P50

ThinkPad P50 4K variant Hackintosh. This unit is a special case with an upgraded Xeon E3-1505M v5 CPU instead of the standard 6th Gen Core CPU, though 6th Gen configs are largely interchangeable for Hackintosh; a dedicated EFI for 6th Gen Core CPUs is also included in the package.

Notes:
1. If the mute key LED on the keyboard is lit, there will be no audio—boot into Windows, press it to turn off the LED, then reboot into macOS.
2. In BIOS, disable Boot Order Lock (otherwise the OpenCore boot entry cannot be added), set boot mode to UEFI Only, and disable Secure Boot.
3. 6th Gen CPUs support up to Monterey 12 maximum.

ThinkPad P50 4K variant (i7-6700HQ + Quadro M1000M) Hackintosh, verified on Monterey 12.3.1; the 4K panel runs at 1080p HiDPI.

### ThinkPad P51

ThinkPad P51 (Xeon E3-1505M v6, 7th Gen platform) Hackintosh, verified on Ventura 13.0. dGPU is unsupported, and external displays do not work.

Intel Wi-Fi speeds under Ventura are mediocre, but it is usable.

### ThinkPad P52

ThinkPad P52 (i7-8850H, 4K display) Hackintosh, verified on Sequoia 15.1. Equipped with a Samsung 970 PRO NVMe SSD, which works properly.

### ThinkPad P52s

ThinkPad P52s (i7-8550U + Quadro P500) Hackintosh, verified on Monterey 12.1. The Wi-Fi card was swapped to a Broadcom BCM94352Z; AirDrop works on Monterey, though Bluetooth can be unstable at times (works better on Big Sur).

### ThinkPad P53

ThinkPad P53 (i5-9400H + Quadro T1000) Hackintosh.

Another EFI for the i7-9750H variant is also included in the package and should theoretically work with the i5-9400H as well—both are provided for you to try.

ThinkPad P53 4K variant (i9-9880H) Hackintosh, verified on Sequoia 15.4.1.

### ThinkPad P71

ThinkPad P71 (7th Gen Kaby Lake-H platform, i7-7700HQ + Quadro M620) Hackintosh, verified on Ventura 13.7.1.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ThinkPad-P-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
