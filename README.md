# Samsung Galaxy A70 NetHunter kernel

Community kernel for Samsung Galaxy A70 (SM-A705FN, a70q), based on Linux 4.14.190 and LineageOS 20 (Android 13). Maintained by Thullalong. This is a community release candidate, not an officially accepted Kali NetHunter kernel yet.

## v8.1

Device testing reported by the maintainer: Android Wi-Fi, internal WLAN monitor mode and packet injection in authorized test environments, external AWUS036ACS, Bluetooth Arsenal and Proxmark3 Easy. MAC80211_HWSIM is disabled to avoid virtual interfaces interfering with Android Wi-Fi. The running kernel retains its v8 version string.

Built-in configuration includes ATH9K_HTC, RTL88XXAU, Bluetooth RFCOMM, CAN, CH341 USB serial and USB HID gadget support. Configuration presence does not imply hardware validation. Optional webcam and DVB modules are not included in the proposed installer.

## Build notes

See [BUILDING.md](BUILDING.md) for the initial build recipe and toolchain details. A clean-clone reproducibility test is still pending.

- Architecture: arm64
- Defconfig: `arch/arm64/configs/a70q_nethunter_v8_defconfig`
- Development toolchain: Android Clang 14.0.6 (r450784d)
- Source branch: `nethunter-v8.1`
- Boot partition: `/dev/block/by-name/boot` (non-A/B on tested device)

A clean-clone build and official installer validation are pending. Exact toolchain setup and packaging instructions will be documented after verification. Do not flash a kernel built for a different device or ROM. Back up the original boot image before testing.

## Credits and license

Based on [rtd1250/android_kernel_samsung_sm6150](https://github.com/rtd1250/android_kernel_samsung_sm6150). Thanks to the Linux, LineageOS, Kali NetHunter and wireless driver contributors. See the kernel COPYING file and individual source notices for applicable licensing terms.
