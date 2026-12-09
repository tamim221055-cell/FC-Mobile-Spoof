# FC Mobile Spoof

Zygisk module that spoofs **device, CPU, GPU and RAM** only for
EA Sports FC Mobile (`com.ea.gp.fifamobile`). Other apps are not touched.

| Spoofed as | Value |
|---|---|
| Device | Samsung Galaxy Z Fold5 (`SM-F946B`) |
| CPU | Snapdragon 8 Elite (`SM8750`) |
| GPU | Adreno 830 (OpenGL ES + Vulkan) |
| RAM | 12 GB |

## Requirements
- arm64 device with root (KernelSU or Magisk)
- Zygisk enabled (Magisk Zygisk, Zygisk Next or ReZygisk)

## Install
1. Download `FC-Mobile-Spoof-v2.0.zip` from the Releases page.
2. Install it in KernelSU / Magisk Manager and reboot.
3. Do not add FC Mobile to the DenyList. Remove it from other spoof modules.
4. Force-stop FC Mobile and open it again.

## Settings
Edit `/data/adb/modules/fc_mobile_spoof/config.prop` (device, GPU, RAM values).
Then force-stop the game. Set `debug=1` and run `adb logcat -s FCSpoof` to see what the game reads.

## Limits
- Games that read hardware info with raw syscalls are not covered.
- A weak real GPU can still lag at high graphics settings.

## Disclaimer
Use at your own risk. Spoofing may break the game's terms and can lead to
account action. Not affiliated with EA.
