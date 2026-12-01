# HP EliteDesk — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-6-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP EliteDesk** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP EliteDesk 600 G5 DM** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteDesk-Hackintosh-EFI/releases/download/latest/HP-EliteDesk-600-G5-DM-EFI.7z) · [Details](https://ocboot.com/hp-elitedesk-600-g5-dm-efi/) |
| **HP EliteDesk 800 G1 DM** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteDesk-Hackintosh-EFI/releases/download/latest/HP-EliteDesk-800-G1-DM-EFI.7z) · [Details](https://ocboot.com/hp-elitedesk-800-g1-dm-efi/) |
| **HP EliteDesk 800 G2 DM** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteDesk-Hackintosh-EFI/releases/download/latest/HP-EliteDesk-800-G2-DM-EFI.7z) · [Details](https://ocboot.com/hp-elitedesk-800-g2-dm-efi/) |
| **HP EliteDesk 800 G3 DM 35W** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteDesk-Hackintosh-EFI/releases/download/latest/HP-EliteDesk-800-G3-DM-35W-EFI.7z) · [Details](https://ocboot.com/hp-elitedesk-800-g3-dm-35w-efi/) |
| **HP EliteDesk 800 G4 G5 Desktop Mini** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteDesk-Hackintosh-EFI/releases/download/latest/HP-EliteDesk-800-G4-G5-Desktop-Mini-EFI.7z) · [Details](https://ocboot.com/hp-elitedesk-800-g4-g5-desktop-mini-efi/) |
| **HP EliteDesk 800 G6 Mini** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteDesk-Hackintosh-EFI/releases/download/latest/HP-EliteDesk-800-G6-Mini-EFI.7z) · [Details](https://ocboot.com/hp-elitedesk-800-g6-mini-efi/) |

## Model Notes & BIOS Settings

### HP EliteDesk 600 G5 DM

Use a direct DisplayPort (DP) cable with no adapters (DP passthrough). Do not use DP-to-HDMI or other adapters—this EFI only supports direct DP output.

### HP EliteDesk 800 G1 DM

HP EliteDesk 800 G1 DM Desktop (i3-4150T).

Compatible models: EliteDesk 800 G1 USDT/TWR/SFF, EliteDesk 700 G1 SFF/MT, EliteDesk 880 G1 TWR, ProDesk 600 G1 SFF/TWR, ProDesk 680 G1 TWR, EliteOne 800 G1 AiO, ProOne 600 G1 AiO, and HP t820 Thin Client.

### HP EliteDesk 800 G2 DM

HP mini PC configured for DisplayPort (DP) monitor output. HDMI has not been tested.

Compatible models: EliteDesk 800 G2 TWR / SFF, EliteDesk 800 G2 DM 35W / 65W, and HP MP9 G2 Retail System.

### HP EliteDesk 800 G3 DM 35W

Compatible models: EliteDesk 800 G3 TWR / SFF, EliteDesk 880 G3 TWR, and EliteDesk 800 G3 DM 35W / 65W.

### HP EliteDesk 800 G4 G5 Desktop Mini

For HP EliteDesk 800 G4 DM / G5 Desktop Mini (generally universal across 8th and 9th Gen CPUs), supported up to macOS Sonoma 14.6.

Notes:
- In BIOS, set iGPU Video Memory (DVMT Pre-Allocated) to 128MB (especially important if using an ES CPU).
- Direct HDMI connection is recommended; avoid adapters to prevent black screens. When connected to a TV, the refresh rate may not reach 60Hz.
- Broadcom wireless card is supported (Wi-Fi, Bluetooth, and AirDrop working); port and Wi-Fi configuration notes are included in the package.

### HP EliteDesk 800 G6 Mini

For HP EliteDesk 800 G6 Desktop Mini PC (10th Gen iGPU, supports macOS Ventura 13.6.3 and DP-to-HDMI output).

Notes:
- In BIOS Device Options, set iGPU DVMT Pre-Allocated memory to 128MB and disable Secure Boot.
- USB Type-C port does not have USB port mapping configured.
- If the system came with a Samsung PM981 NVMe SSD, it is incompatible with direct macOS installation and must be replaced with another compatible SSD.
- Supports native/OOB Broadcom wireless cards.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-EliteDesk-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
