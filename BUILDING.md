# Building the Samsung Galaxy A70 NetHunter kernel

These instructions describe the build setup used for the maintainer's v8.1 development build. A clean-clone reproducibility test has not yet been completed, so treat this as the initial build recipe rather than a verified reproducible-build guarantee.

## Target

- Device: Samsung Galaxy A70, SM-A705FN (a70q)
- ROM: LineageOS 20 / Android 13
- Kernel: Linux 4.14.190
- Architecture: arm64
- Defconfig: `a70q_nethunter_v8_defconfig`
- Compiler: Android Clang 14.0.6 (r450784d)
- Linker: LLD 14.0.6
- Host compiler: GCC
- Cross tools: `aarch64-linux-gnu-` and `arm-linux-gnueabi-`

## Toolchain

Make sure Clang 14.0.6, LLD 14.0.6, GCC and the two cross-tool prefixes above are installed and available in `PATH`. Verify the selected versions before building:

```bash
clang --version
ld.lld --version
gcc --version
aarch64-linux-gnu-gcc --version
arm-linux-gnueabi-gcc --version
```

The maintainer used the Android LLVM toolchain based on revision `r450784d`. Different compiler versions may produce different results or expose additional compatibility issues.

## Configure and build

Run from the root of this repository:

```bash
make ARCH=arm64 a70q_nethunter_v8_defconfig

make -j"$(nproc)" \
  ARCH=arm64 \
  V=1 \
  CC=clang \
  HOSTCC=gcc \
  LD=ld.lld \
  CROSS_COMPILE=aarch64-linux-gnu- \
  CROSS_COMPILE_ARM32=arm-linux-gnueabi- \
  Image.gz dtbs modules
```

The primary kernel output is under `arch/arm64/boot/`. Device-tree outputs are generated under `arch/arm64/boot/dts/`. The exact DTB/DTBO selection and boot-image packaging must match the target A70 firmware and the device's existing boot-image layout; do not assume that an arbitrary DTB or boot image is interchangeable.

## Configuration notes

- The v8.1 tested configuration disables `CONFIG_MAC80211_HWSIM`. This was necessary to prevent two simulated WLAN interfaces from taking the first wlan interface names and interfering with Android's internal Qualcomm WLAN interface.
- The maintainer reports successful testing of Android Wi-Fi, internal WLAN monitor mode and packet injection, an external Alfa AWUS036ACS adapter, Bluetooth Arsenal and Proxmark3 Easy.
- CAN, CH341 USB serial, ATH9K_HTC, RTL88XXAU, USB HID gadget and Bluetooth RFCOMM are enabled in the reported running kernel configuration. Not every peripheral/function has been independently validated.
- The kernel's runtime version string still identifies itself as v8; the v8.1 label refers to the tested configuration/build state, not a changed `LOCALVERSION` string.
- Optional webcam and DVB modules configured as modules are not included in the proposed NetHunter installer package.

## Safety and validation

Before flashing, back up the original boot image and keep a known-good recovery path. Confirm the device codename, ROM, boot partition and image format. The tested device reports `/dev/block/by-name/boot` and does not report an A/B slot suffix.

A successful compilation alone does not establish that a boot image is safe for every A70 variant or ROM. Validate the resulting boot image on the exact target device before distributing binaries.

## Status

The maintainer's v8.1 device tests passed on the SM-A705FN. A clean-clone build, complete peripheral validation, and official Kali NetHunter installer integration remain pending.
