# Device Firmware Blobs

Extra proprietary firmware and TrustZone applets for mobile Linux (Kupfer Linux, postmarketOS).

## Directory Structure

Mirrors standard Linux kernel firmware paths under `/usr/lib/firmware/`:

```
firmware/
└── qcom/
    └── <soc>/
        └── <device>/
```

### Currently Included:

- **Fairphone 4 (`qcom/sm7225/fairphone4/`)**:
  - `fingerprint.mdt` / `fingerprint.b00`–`b07`: Chipone ICNF7312 TrustZone Application (QSEE `fngap64`) required by `tz-qsee-fingerprintd`.
- **Samsung Galaxy S24 (`samsung/exynos2400/e1s/`)**:
  - `calliope_dram.bin`, `calliope_sram.bin`: ABOX Calliope audio DSP firmware.
  - `sgpu/vangogh_lite_unified_evt1.bin`: Xclipse 940 (`sgpu`) GPU firmware.
  - `ath12k/WCN7850/hw2.0/*`: Qualcomm WCN7850 Wi-Fi firmware (`amss.bin`, `board-2.bin`, `m3.bin`).
  - `qca/hmtbtfw20.tlv`, `qca/hmtnv20.*`: Qualcomm WCN7850 Bluetooth firmware and NVM blobs.
  - `u-boot-4m.bin`: Exynos 2400 (`e1s`) U-Boot chainloader binary (to be padded to 4 MiB and prepended to Linux `Image`).
