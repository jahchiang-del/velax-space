# Velax Space

Independent AI operating system. **VelaxAIOS 1.6.0** ships as a flashable **ARM64** system image (AOSP 15 Treble GSI) and a universal Android APK (arm64-v8a / armeabi-v7a / x86_64). Two editions share one dual-core kernel and differ only in their backbone models.

## VelaxAIOS 1.6.0 — two editions, one kernel

| Edition | Backbones (G-Core × S-Core) | Default voice entry | Assets |
|---|---|---|---|
| **China edition** | **WorkBuddy** (data core) × **360nm** (security core) | `workbuddy` | `velax_aios_arm64_ab-img-velax.zip`, `VelaxAIOS-1.6.0.apk` |
| **International edition** | **OpenAI** (data core) × **RAV Endpoint Protection** (security core) | `openai` | `velax_aios_arm64_ab-img-velax-global.zip`, `VelaxAIOS-1.6.0-Global.apk` |

Same protocol (`mop/3.0`), same `mop-kernel@3.5.0`, same OS 1.0.0 GSI build line, same gate / ledger / app zone / local folder / scene flows; only the two backbone models differ. Edition is a build-time switch: `VELAX_EDITION=china|us node tools/bundle_mobile.mjs`.

| Platform | What ships | Status |
|---|---|---|
| **ARM64** | `velax_aios_arm64_ab-img-velax.zip` (China) / `velax_aios_arm64_ab-img-velax-global.zip` (International) — flashable AOSP 15 (`android-15.0.0_r1`) Treble GSI with VelaxAIOS 1.6.0 preinstalled as a privileged app (`/system/priv-app/VelaxAIOS`, dexpreopt) and the zero-dependency Rust daemon `velaxd` (`u:r:velaxd:s0`) | ✅ Shipped · China image acceptance 15/15 · International image rebuilt from the same tree with `velax-manifest.json` `"edition":"us"` · on-device flash validation in progress |
| **X86** | Native `x86_64` libraries and `x86_64` `velaxd` in the same APK (three ABIs: `arm64-v8a`, `armeabi-v7a`, `x86_64`) | ✅ Shipped · 105/105 end-to-end on an x86_64 Android runtime (China APK) |
| **RTX** | `TriSystemMesh` contract slot — Android / WinPE / RTX beside the `velax.space` bus with unified descriptors (domain, bridge, scope, state, signature, evidence) | ✅ Slot ready · profile regression green · NVIDIA hardware validation in progress |

**Honest state reporting** — `ONLINE / ATTESTED / SIMULATED / ABSENT`. Without signature evidence an "online" claim is downgraded to `SIMULATED`; a forged signature raises `SYSTEM_SIGNATURE_MISMATCH`. SIMULATED is never reported as ONLINE.

**No model weights in the box** — neither APK carries large-model weights. Unbound backbone slots run on the deterministic rule engine (`llmAttached=false`). The International edition can bind an OpenAI-compatible endpoint to the `openai` slot; it only counts as attested after attestation (`attestedLlm`).

**Boot self-check** — `velaxd --selftest` verifies the system manifest and the APK SHA-256: a consistent image returns `100 / CLEAN`; a tampered APK, a missing manifest or an altered manifest expectation returns `ATTENTION` (exit 1).

**Test evidence** (2026-12-29): unit 77/77 (65 existing + 4 edition + 8 license tests) · industrial x86 / RTX profiles allOk × 2 · four-profile simulation 19/19 × 4 · Android E2E 105/105 (China APK) · GSI image acceptance 15/15 (China, pre-edition build) · `velaxd --selftest` 4/4 as expected · International APK bundled kernel executed in a sandbox: boot ok, `OpenAI × RAV Endpoint Protection`, model `openai`, patrol `rav/1.0` CLEAN 100 · International GSI image verified: manifest `"edition":"us"`, APK SHA-256 inside the image equals the released International APK.

Installer tests: 7/7 (asset SHA alignment, three-terminal probe, 3-device limit across terminals, dry-run, RTX honest SIMULATED).

## velax.space — one-click installer

`velax.space` — a single-file Windows executable (PE32+, 84,480 B, sha256 `46b73ae1ad2151b13ed39285ff5f54a94865e97d312c863a0d04dbd9ff507c13`), one entry point for all three terminal classes. It embeds the installer and license kernel, unpacks to `%LOCALAPPDATA%\Velax\installer\1.6.0` and runs (Node.js 22+). Auto-detects the device, picks the right package, verifies SHA-256, then installs / flashes / attests and activates:

| Terminal | What the installer does |
|---|---|
| **ARM64** | Downloads the 897 MB GSI; tries DSU first (no unlock, no data wipe), falls back to fastboot `vbmeta` + `system`; verifies `ro.velax.os` after reboot |
| **X86** | Installs the 328 KB APK via adb / Waydroid and verifies `pm path` + `primaryCpuAbi` |
| **RTX** | Collects `nvidia-smi` evidence and writes a signed TriSystemMesh descriptor; `ATTESTED` only with a real GPU, otherwise `SIMULATED` |

GitHub Releases first, `dl.velax.space` fallback, SHA-256 + size enforced. Retail licensing lives in `mop-kernel/src/license.js`: HMAC-signed keys, stable hardware fingerprints, one key for up to 3 machines, idempotent activation / release, 14-day trial, audit receipts. `LicenseManager.onBind` can be wired to a server-side counter.

Run: double-click `velax.space`, or `velax.space --yes --key VXAIOS-...`; `velax.space --dry-run` probes and prints the plan without touching the device. `.space` is Velax's own program suffix: register it once per user with `installer/tools/register_space.ps1` (no admin). On Linux/macOS run `node installer/velax-install.mjs`.

Known limits: on-device fastboot flash, NVIDIA hardware validation and the `velax.space` bus registration endpoint are not yet deployed; offline HMAC keys are distributed with the client, so production retail should use server-side counting or asymmetric signatures.

Full release notes: [VelaxAIOS 1.6.0 · OS 1.0.0](https://github.com/jahchiang-del/velax-space/releases/tag/v1.6.0)

---

## Pricing & trial

- **14-day free trial** on both editions, no card required.
- **$49 per retail activation key** — one retail key activates **up to 3 machines**, one-time purchase, no subscription.
- OEM / volume routes are unchanged (from $29 per machine, volume from $9 per machine).

## Download

See [Releases](https://github.com/jahchiang-del/velax-space/releases/tag/v1.6.0). Verify SHA-256 before writing.

- `velax_aios_arm64_ab-img-velax.zip` — China edition ARM64 GSI
- `velax_aios_arm64_ab-target_files-velax.zip` — China edition OTA target files
- `VelaxAIOS-1.6.0.apk` — China edition APK (three ABIs)
- `velax_aios_arm64_ab-img-velax-global.zip` — International edition ARM64 GSI
- `velax_aios_arm64_ab-target_files-velax-global.zip` — International edition OTA target files
- `VelaxAIOS-1.6.0-Global.apk` — International edition APK (three ABIs)
- `vbmeta.img` / `vbmeta-global.img`, `SHA256SUMS.txt`

The official site ([www.velax.space/downloads](https://www.velax.space/downloads/)) lists GitHub Releases as the primary source; `dl.velax.space` is the fallback edge mirror.

## Flash an ARM64 phone (VelaxAIOS GSI)

> Requires an unlocked bootloader and a Project Treble arm64 device. Flashing wipes all user data. First boot takes 2–10 minutes (ART recompilation). Flash either the China or the International image — both install the same package `com.velax.aios`.

```bash
unzip velax_aios_arm64_ab-img-velax.zip -d velax-img          # or ...-img-velax-global.zip
adb reboot bootloader
fastboot flash system velax-img/system.img
fastboot --disable-verity --disable-verification flash vbmeta velax-img/vbmeta.img
fastboot -w && fastboot reboot
```

## Legal

Images are provided as-is for evaluation. Android is a trademark of Google LLC. OpenAI is a trademark of OpenAI; RAV Endpoint Protection is a trademark of its owner. Mentioned for compatibility purposes only.
