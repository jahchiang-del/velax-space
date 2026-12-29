# Velax Space

Independent AI operating system. Shipped two ways: bootable GPT disk images for x86 / RTX terminals, and — new in **v1.6.0** — a flashable **ARM64** system image (AOSP 15 Treble GSI).

## VelaxAIOS 1.6.0 — 支持 ARM64 · X86 · RTX

**一套系统，三种算力。** One AIOS, three engines.

| Platform | What ships | Status |
|---|---|---|
| **ARM64** | [`velax_aios_arm64_ab-img-velax.zip`](https://github.com/jahchiang-del/velax-space/releases/tag/v1.6.0) — a flashable AOSP 15 (`android-15.0.0_r1`) Treble GSI with VelaxAIOS 1.6.0 preinstalled as a privileged app (`/system/priv-app/VelaxAIOS`, dexpreopt) and the zero-dependency Rust daemon `velaxd` (`u:r:velaxd:s0`) | ✅ Shipped · image acceptance 15/15 · on-device flash validation in progress |
| **X86** | Native `x86_64` libraries and `x86_64` `velaxd` in the same APK (three ABIs: `arm64-v8a`, `armeabi-v7a`, `x86_64`) | ✅ Shipped · 105/105 end-to-end on an x86_64 Android runtime |
| **RTX** | `TriSystemMesh` contract slot — Android / WinPE / RTX beside the `velax.space` bus with unified descriptors (domain, bridge, scope, state, signature, evidence) | ✅ Slot ready · profile regression green · NVIDIA hardware validation in progress |

**Honest state reporting** — `ONLINE / ATTESTED / SIMULATED / ABSENT`. Without signature evidence an "online" claim is downgraded to `SIMULATED`; a forged signature raises `SYSTEM_SIGNATURE_MISMATCH`. SIMULATED is never reported as ONLINE.

**Boot self-check** — `velaxd --selftest` verifies the system manifest and the APK SHA-256: a consistent image returns `100 / CLEAN`; a tampered APK, a missing manifest or an altered manifest expectation returns `ATTENTION` (exit 1).

**Test evidence** (2026-12-29, final APK 328,971 B · `a1433a3d…718d1c`): unit 65/65 · industrial x86 / RTX profiles allOk × 2 · four-profile simulation 19/19 × 4 · Android E2E 105/105 · GSI image acceptance 15/15 · `velaxd --selftest` 4/4 as expected.

Full release notes: [VelaxAIOS 1.6.0 · OS 1.0.0 — 支持 ARM64 · X86 · RTX](https://github.com/jahchiang-del/velax-space/releases/tag/v1.6.0)

---

## Bootable x86 / RTX disk images (v1.1.0 line)

| Edition | Image | Models / network |
|---|---|---|
| China Edition | `velax.space` | China-hosted models, mainland networks |
| Global Edition | `i_velax.space` | US-hosted models, global networks |

Both images are 1,915,765,248 bytes, x86 / RTX terminals, Android app compatibility
(experimental — verified under QEMU only).

## Download

See [Releases](https://github.com/jahchiang-del/velax-space/releases). Verify SHA-256 before
writing; the **Velax Space Console** in the Microsoft Store does the download and the hash check.

- **VelaxAIOS 1.6.0 · OS 1.0.0** — [v1.6.0](https://github.com/jahchiang-del/velax-space/releases/tag/v1.6.0): `velax_aios_arm64_ab-img-velax.zip` (ARM64 GSI), `velax_aios_arm64_ab-target_files-velax.zip`, `VelaxAIOS-1.6.0.apk`, `vbmeta.img`, `SHA256SUMS.txt`
- **Velax Space v1.1.0** — [v1.1.0](https://github.com/jahchiang-del/velax-space/releases/tag/v1.1.0): `velax.space`, `i_velax.space` (x86 / RTX bootable disk images)

## Write to a USB drive (x86 / RTX images)

Rufus (DD mode) or balenaEtcher. The image holds an EFI system partition plus model and help
partitions, so choose "DD image" when Rufus asks.

## Flash an ARM64 phone (VelaxAIOS GSI)

> Requires an unlocked bootloader and a Project Treble arm64 device. Flashing wipes all user data. First boot takes 2–10 minutes (ART recompilation).

```bash
unzip velax_aios_arm64_ab-img-velax.zip -d velax-img
adb reboot bootloader
fastboot flash system velax-img/system.img
fastboot --disable-verity --disable-verification flash vbmeta velax-img/vbmeta.img
fastboot -w && fastboot reboot
```

## Legal

Images are provided as-is for evaluation. The Console app is licensed separately from the OS images.
Android is a trademark of Google LLC. NVIDIA and RTX are trademarks of NVIDIA Corporation. Mentioned for compatibility purposes only.
