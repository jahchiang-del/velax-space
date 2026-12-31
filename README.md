# Velax Space

Independent AI operating system. **VelaxAIOS 1.6.0** ships as a flashable **ARM64** system image (AOSP 15 Treble GSI) and a universal Android APK (arm64-v8a / armeabi-v7a / x86_64). **Two independent versions** are published: the **China edition** and the **US edition**. Their introduction is identical; they are not a comparison.

**Latest release: VelaxAIOS 1.6.1 · AIMB 0.2 (r19)** — exact reproducible `velax.space` PE32+ (87,272,785 B, SHA-256 `2f32c95259c5c8c0b8e3b4d4c7fcd34437bb648e4fa99e6166917a43a0c508e8`, manifest digest `82bc819ca7166487312abe30aeb0e0ca2ee61af85f25224c499c2dad9e005988`). The CUDA coupling-layer neuron and one-tree banyan topology remain intact inside the manifest; all **six M4 slots** are complete with recomputable signed local simulation providers. Verify with `node aimb/exact_build.mjs`, run the local M4 simulation with `node aimb/src/cli.mjs m4-simulate`, and reproduce the full acceptance with `node installer/tools/product_acceptance.mjs` (unit 196/196, product 83/83, 2 website checks skipped). OS 1.0.0 GSI/APK assets are unchanged and remain on the `v1.6.0` release with the same SHA-256.

**Native neural-link capabilities (r19, `aimb/src/evolution.mjs`, `nativeNeuralCapabilities` in manifest):** self-evolution / iteration (online watering of link weights, route generations and knowledge-index digests only; no runtime codegen, Secure Boot / ledger / hardware untouched, sCore atomic rollback), self-driving hardware (link-layer / IP-core / ABI / GPU / spatial-device recognition via capability-graph intent; never injects instruction streams or raw IRQs), auto-wake (voice / device / schedule / risk triggers, never bypasses PresenceGuard, face + voiceprint for sensitive actions), eight-stage execution-plan DAG, voice-intent + spatial-multimodal interaction (rejects legacy GUI desktop paradigm), and native AR/VR `spatial-zone` coexisting with and isolated from `app-zone` / `exe-zone` (6DoF, anchors, gaze, gesture, voice; 20 / 30 ms budget). All default to `SIMULATED` until a provider with recomputable signed evidence is injected; verify with `node aimb/src/cli.mjs evolution`.

**Current edition contract (r19):** one product (**VelaxAIOS**) → two independent editions (**China edition** / **US edition**) → one shared installer entry (**`velax.space`**). One-click install is a capability, not a third edition and not a download-button label; both editions install through `velax.space` with independent signed image verification, and their introductions are identical without comparison. VelaxAIOS is a neural-link AI OS, not an APK app. The `app-zone` and `exe-zone` sandboxes are guarded by an **edition-specific** security core: China edition `360nm-model-security-framework` (WorkBuddy × 360nm), US edition `rav-endpoint-protection-security-framework` (OpenAI × RAV Endpoint Protection). The sections below describe the 1.6.0 baseline assets retained in the `v1.6.0` release pool; for 1.6.1 use `velax.space` from this release and the edition-specific framework mapping above.

## VelaxAIOS 1.6.0 — two independent versions

**Shared introduction (identical for both versions):** VelaxAIOS 1.6.0 is an independent AI operating system. It ships as a flashable ARM64 GSI (Android 15) and a universal APK, with a dual-core AI backbone, on-device inference, offline use and Android app compatibility. After installation you can bind a cloud account for long-term memory (sync is off by default until you opt in), and a separate cloud account for digital assets that is uploaded automatically when a model-compute attack threshold is reached, followed by the 60-second data-protection countdown. Both app-zone and exe-zone sandboxes run inside their edition's security framework (China edition 360nm model security framework; US edition RAV Endpoint Protection), with gCore scheduling and execution coupled to sCore review and patrol. 14-day free trial; $49 retail key for 3 machines. Each version is published and verified on its own.

**Version identifiers** (only to tell the deliverables apart — not part of the introduction, not a comparison):

| Version | Backbones (G-Core × S-Core) | Default voice entry | Assets |
|---|---|---|---|
| **China edition** | **WorkBuddy** (data core) × **360nm** (security core) | `workbuddy` | `velax_aios_arm64_ab-img-velax.zip`, `VelaxAIOS-1.6.0.apk` |
| **US edition** | **OpenAI** (data core) × **RAV Endpoint Protection** (security core) | `openai` | `velax_aios_arm64_ab-img-velax-global.zip`, `VelaxAIOS-1.6.0-Global.apk` |

Each version is built, released and verified on its own. Edition is a build-time switch: `VELAX_EDITION=china|us node tools/bundle_mobile.mjs`.

| Platform | What ships | Status |
|---|---|---|
| **ARM64** | `velax_aios_arm64_ab-img-velax.zip` (China edition) / `velax_aios_arm64_ab-img-velax-global.zip` (US edition) — flashable AOSP 15 (`android-15.0.0_r1`) Treble GSI with VelaxAIOS 1.6.0 preinstalled as a privileged app (`/system/priv-app/VelaxAIOS`, dexpreopt) and the zero-dependency Rust daemon `velaxd` (`u:r:velaxd:s0`) | ✅ Shipped · China edition image acceptance 15/15 · US edition image verified with `velax-manifest.json` `"edition":"us"` · on-device flash validation in progress |
| **X86** | Native `x86_64` libraries and `x86_64` `velaxd` in the same APK (three ABIs: `arm64-v8a`, `armeabi-v7a`, `x86_64`) | ✅ Shipped · 105/105 end-to-end on an x86_64 Android runtime (China APK) |
| **RTX** | `TriSystemMesh` contract slot — Android / WinPE / RTX beside the `velax.space` bus with unified descriptors (domain, bridge, scope, state, signature, evidence) | ✅ Slot ready · profile regression green · NVIDIA hardware validation in progress |

**Honest state reporting** — `ONLINE / ATTESTED / SIMULATED / ABSENT`. Without signature evidence an "online" claim is downgraded to `SIMULATED`; a forged signature raises `SYSTEM_SIGNATURE_MISMATCH`. SIMULATED is never reported as ONLINE.

**No model weights in the box** — neither APK carries large-model weights. Unbound backbone slots run on the deterministic rule engine (`llmAttached=false`). The US edition can bind an OpenAI-compatible endpoint to the `openai` slot; it only counts as attested after attestation (`attestedLlm`).

**Boot self-check** — `velaxd --selftest` verifies the system manifest and the APK SHA-256: a consistent image returns `100 / CLEAN`; a tampered APK, a missing manifest or an altered manifest expectation returns `ATTENTION` (exit 1).

**Test evidence** (2026-12-29): unit 77/77 (65 existing + 4 edition + 8 license tests) · industrial x86 / RTX profiles allOk × 2 · four-profile simulation 19/19 × 4 · Android E2E 105/105 (China APK) · GSI image acceptance 15/15 (China edition, pre-edition build) · `velaxd --selftest` 4/4 as expected · US edition APK bundled kernel executed in a sandbox: boot ok, `OpenAI × RAV Endpoint Protection`, model `openai`, patrol `rav/1.0` CLEAN 100 · US edition GSI image verified: manifest `"edition":"us"`, APK SHA-256 inside the image equals the released US edition APK.

Installer tests: 7/7 (asset SHA alignment, three-terminal probe, 3-device limit across terminals, dry-run, RTX honest SIMULATED).

## First work: velax.space

`velax.space` is the name of our **first work**. `.space` is Velax's own **program suffix** — the same class as `.exe`, not a domain or a demo codename: the work name equals the file name, and later works keep the `*.space` suffix. Work id `velax.space@aimb/0.2`, order 1, `kind=first-work`. Its identity is attested by `aimb/velax.space.manifest.json` (12 checks, including the PE32+ entry's SHA-256/size and a replayable manifest digest); verify with `node aimb/src/cli.mjs work`. The released artifacts in this directory were not changed by this naming step.

Still **dual-model**: each version carries its own backbone identifiers (see Version identifiers), with backbone cross-signing and gCore/sCore veto. Two sandboxes: `app-zone` (`.apk`, `appzone/<package>`, isolated UID + SELinux domain) and `exe-zone` (`.space`, `exezone/<work-id>`, own release dir + capability allowlist), guarded by sCore with six forbidden cross-zone operations. Five dual crossings (backbone, dual-core, dual-zone, dual-arch, bridge/tunnel) and `intent-and-evidence-only` coupling: only intent, capability contracts, state, evidence and receipts cross boundaries — never instruction streams or ABI emulation.

Coverage: **most phones** (three ABIs; Treble GSI with DSU-first / no-unlock / no-wipe, or universal APK via adb/Waydroid), **computers** (Windows x86_64 native `velax.space`, Linux/macOS Node CLI, Waydroid), and **RTX** (`nvidia-smi` evidence into a signed TriSystemMesh descriptor). No real GPU means `SIMULATED`, never `ATTESTED`; NVIDIA hardware-in-the-loop is not deployed. See `node aimb/src/cli.mjs zones` and `neural-os/RFC-0001-neural-os.md` §13.

### Dual cloud accounts, edition-bound security framework, dual-core coupling

- **Two separate cloud accounts** (`aimb/src/cloud.mjs`): after installation you enter a **long-term memory cloud account** — sync is **off by default** and only runs after explicit user opt-in (`setMemorySync(true, { userOptIn: true })`); a **separate digital-asset cloud account** stores digital assets. Accounts must have distinct ids, and credential references never store plaintext passwords or tokens.
- **Threshold-triggered asset upload → apology notice → 60-second countdown**: when an attack reaches the model-compute threshold (`riskScore >= 0.86`, `estimateOnly`, never execution evidence), digital assets are automatically uploaded to the asset account. Only after the upload completes and its backup attestation is verifiable does the system show the exact notice `你的系统遭到攻击，且无法阻止达到阈值，为保全现有资产，权衡利弊后，指令自毁存储数据，数据已经备份至云，造成有限损失。抱歉！` and start a 60-second countdown. On expiry only the local data copy is zeroized (`local-data-copy-only`, recoverable from the verified cloud backup); `ABORT` is the only manual exit; hardware destruction is always forbidden. If the upload fails, no notice appears and no data is destroyed.
- **Edition-bound security framework** (`aimb/src/zones.mjs`, `SECURITY_FRAMEWORKS`): both `app-zone` and `exe-zone` are covered by their edition's framework, enforced by that edition's `sCore` — China edition `360nm-model-security-framework`, US edition `rav-endpoint-protection-security-framework`. The 1.6.0 baseline below predates the split; 1.6.1 resolves the framework by edition.
- **Dual-core division and coupling** (`aimb/src/coupling.mjs`): `gCore` schedules and executes (intent compilation, capability orchestration, driver synthesis), `sCore` reviews and patrols (outbound review, inbound patrol, risk gates, ledger audit, veto). Seven-stage handshake `INTENT → GCORE_COMPILE → ACP_CONTRACT → SCORE_REVIEW → DETERMINISTIC_EXEC → LEDGER_RECEIPT → SCORE_PATROL`, `intent-and-evidence-only` channel, `sCore` veto overrides any dispatch. Run `node aimb/src/cli.mjs cloud|coupling|zones`.
- **M4 installer anti-reverse self-destruct** (`aimb/src/anti_tamper.mjs`): per-install session keys are never held as static long-term secrets in the binary; signed manifest + SHA-256 self-check + anti-rollback guard; six independent probe classes (`debugger-attach`, `memory-dump`, `static-unpack`, `hook-instrumentation`, `disk-image`, `symbol-export`) produce signed `origin=probe` evidence. Two independent reverse signals plus `sCore` review and a verified cloud backup open the exact apology notice with a 60-second countdown; `ABORT` is the only manual exit. On expiry `ZEROIZE_INSTALLER` overwrites the local installer copy with multiple random passes plus zero fill and unlinks it (`local-data-and-installer-copy-only`), while the installer source and digital assets stay intact in the cloud for re-download. No hardware is damaged. Run `node aimb/src/cli.mjs antireverse`.
- **M4 six complete slots + local simulation** (`aimb/src/m4.mjs`, `aimb.m4/0.2`): `l0-model`, `hardware-in-loop`, `cloud-backup`, `bridge-tunnel`, `anti-tamper-installer`, `local-zeroize-executor` each carry a real local provider with recomputable signed evidence. Simulation providers attach as `mode=SIMULATED`, `attested=false` (never misreported as `ATTESTED`); forged signatures and mixed attestation flags are rejected. `node aimb/src/cli.mjs m4-simulate` runs all six slots end-to-end on this machine, including verified cloud backup, cross-zone receipt, apology notice + 60-second countdown, `ABORT` preservation, and a real multi-pass overwrite/delete of a temporary `velax*` installer copy; its report digest is reproducible.

### CUDA coupling-layer neuron · one-tree banyan ecological forest
- **CUDA coupling-layer neuron** (`aimb/src/cuda.mjs`): CUDA sits between `ACP_CONTRACT` and `SCORE_REVIEW` as the single coupling-layer neuron for parallel capability-graph reduction and stream/event dependency ordering (`intent-stream`, `contract-stream`, `review-stream`, `patrol-stream`). It transmits only `intent / capability-contract / state / evidence / receipt`, never instruction streams or kernel-ledger access; `nvidia-smi` reports real local enumeration only, and `SIMULATED` promotes to `ATTESTED` only with a signed provider carrying recomputable evidence.
- **One-tree banyan ecological forest** (`aimb/src/banyan.mjs`): `treeCount: 1`, `neuralLinkCount: 1`, `crossModels: ['gCore','sCore']`, five crossing attestations. A single seed tree (`SEED_TREE_EXISTS` forbids a second seed) grows aerial roots into 10 root domains; roots that take soil become prop trunks of the same organism, and root interlaces share the same canopy, genome and neural link.
- **Online watering = whole-tree self-iteration** (`WATERING_SPEC`): `online` triggers one generation across all organs of the single tree; `offline` is `DROUGHT_FROZEN`. Iteration touches only `link-weights / route-generations / knowledge-index-digests` (`noRuntimeCodegen: true`); the Secure Boot trust tree, kernel ledger, ACPI/SMBIOS topology and hardware are never touched. Any `sCore` veto rolls back the entire generation atomically; all receipts are signed and replayable. Run `node aimb/src/cli.mjs cuda|banyan|irrigate`.

### Voice dialogue, official icon, 1.6 preserved

The icon is the **official brand mark** (`installer/tools/velax-logo.svg` → `build_dist/Velax/velax.space.ico`, 6-size ICO): a white geometric star plus the `Velax.Space` wordmark on a dark rounded plate. The program suffix `.space` is **not** drawn on the artwork — it lives only in the file name, manifest and registry association.

Clicking the icon activates the voice dialogue (`aimb/src/voice.mjs`, `aimb.organ.voice/v0.1`): wake → speak command → parse intent (11 command classes carried over from 1.6) → risk classify → **face biometric verification → voiceprint verification** → AIMB brain dispatch → receipt. Sensitive commands require both steps, using the real `PresenceGuard` from `mop-kernel/src/presence.js` (64-dim face / 0.86, 16-dim voiceprint / 0.8, on-device templates only, never uploaded or logged). The desktop PE has no microphone/camera: voice capture and speech come from Android's `AIOSNative listen/speak`; the desktop entry takes `--voice-text`, `--face-vector`, `--voice-vector` or interactive lines, and never claims hardware it does not have.

`LEGACY_16` keeps all 16 release-1.6 features verifiable (dual backbone, mop/3.0, voice-first, presence two-step, scene flows, app zone, sCore patrol, ledger, licence / 3 machines / 14-day trial, `velaxd` selftest, TriSystemMesh, three terminals, honest state, rule-engine fallback, one-click installer, SHA256SUMS). `ARCHITECTURE_BINDINGS` wires the 14 architecture points discussed above (dual model, dual sandboxes, five crossings, coupling, terminal coverage, 9 invariants, ACP, first work, reverse derivation, data-only self-destruct, M1–M4, one-click shell, dual-core signing, dual-zone attestation). Run `node aimb/src/cli.mjs voice`.

### M1–M4, one icon + one folder, one click

M1–M4 are **in progress as real engineering**: `aimb/src/milestones.mjs` runs the six-step spec loop over three device classes (reusing the installer's real `buildSteps()`), the ISA-neutral dual-arch graph, 1000 false-alarm injections (0 irreversible actions, 0 hardware damage, 0 zeroize-without-backup, ledger fully replayable), and the four-slot `.attach()` ATTESTED gate. **M4 execution framework** (`aimb/src/m4.mjs`) adds two more slots (`anti-tamper-installer`, `local-zeroize-executor`), a real host probe with signed SHA-256 of the installer, a strict installer-target guard, a real multi-pass overwrite executor, and an ATTESTED gate requiring verifiable provider signatures — nothing is marked ATTESTED by default. Real models, hardware-in-the-loop and live cloud-account backends require injected signed providers. Run `node aimb/src/cli.mjs m4`.

The **visible surface is one icon and one folder, nothing else**: `build_dist/Velax/velax.space.ico` (6-size ICO) inside `build_dist/Velax/`, registered as the `DefaultIcon` for the `.space` program suffix; the 16 payload files stay hidden in `%LOCALAPPDATA%\Velax\installer\1.6.0`. `SHELL_LAYOUT` enforces `clicks=1, prompts=0, windows=0, otherFiles=0`, verified by `assertShellLayout()`.

**One click installs phones / x86 / RTX**: `oneClickPlan()` compiles three terminal plans from `coverageFromProbe()` + `buildSteps()`, `oneClickCommands()` emits the `--yes` unattended commands, and `replayOneClick()` actually spawns the installer three times under `--simulate --dry-run` — arm64, x86 and rtx all report "一键装机完成". Nothing is downloaded, written to a device, or activated in the replay. Run `node aimb/src/cli.mjs milestones|oneclick`; see `neural-os/RFC-0001-neural-os.md` §14.

## velax.space — one-click installer

`velax.space` — a single-file Windows executable (PE32+, 87,272,785 B, sha256 `2f32c95259c5c8c0b8e3b4d4c7fcd34437bb648e4fa99e6166917a43a0c508e8`), one entry point for all three terminal classes. It embeds the installer, license kernel and AIMB voice organ (26 files) plus a **bundled Node.js 22.23.4 runtime** as a PE overlay (`VELAXNODE`), unpacks to `%LOCALAPPDATA%\Velax\installer\1.6.1` and runs with **no external Node.js installation required**. **Double-clicking the icon opens the voice dialogue** (`aimb.organ.voice/v0.1`); passing installer arguments keeps the one-click install flow: auto-detect the device, pick the right package, verify SHA-256, then install / flash / attest and activate:

| Terminal | What the installer does |
|---|---|
| **ARM64** | Downloads the 897 MB GSI; tries DSU first (no unlock, no data wipe), falls back to fastboot `vbmeta` + `system`; verifies `ro.velax.os` after reboot |
| **X86** | Installs the 328 KB VelaxAIOS system app into an Android runtime (adb / Waydroid) and verifies `pm path` + `primaryCpuAbi`. A native x86_64 OS image is not yet published |
| **RTX** | Collects `nvidia-smi` evidence and writes a signed TriSystemMesh descriptor; `ATTESTED` only with a real GPU, otherwise `SIMULATED` |

GitHub Releases first, `dl.velax.space` fallback, SHA-256 + size enforced. Retail licensing lives in `mop-kernel/src/license.js`: HMAC-signed keys, stable hardware fingerprints, one key for up to 3 machines, idempotent activation / release, 14-day trial, audit receipts. `LicenseManager.onBind` can be wired to a server-side counter.

Run: double-click `velax.space` (or `velax.space --voice`) for the voice dialogue, `velax.space --yes --key VXAIOS-...` for unattended install; `velax.space --dry-run` probes and prints the plan without touching the device. `.space` is Velax's own program suffix: register it once per user with `installer/tools/register_space.ps1` (no admin). On Linux/macOS run `node installer/velax-install.mjs`.

Known limits: on-device fastboot flash, a native x86_64 OS image, NVIDIA hardware validation and the `velax.space` bus registration endpoint are not yet deployed; offline HMAC keys are distributed with the client, so production retail should use server-side counting or asymmetric signatures.

**Product acceptance**: `node installer/tools/product_acceptance.mjs` runs 63 checks in one pass (2 online-site checks skipped per the GitHub-only scope) — five test suites (173/173), three-terminal install (arm64 12/12, x86 5/5, rtx 2/2), voice + face/voiceprint verification, PE double-click entry, official icon and one-folder shell, identity/SHA256SUMS, online Release, panel, security invariants, dual-cloud / 360nm / dual-core coupling, M4 anti-reverse installer overwrite self-destruct and timings — and writes `build_dist/产品验收报告-1.6.0-r13.md`. Any failure exits non-zero.

Full release notes: [VelaxAIOS 1.6.0 · OS 1.0.0](https://github.com/jahchiang-del/velax-space/releases/tag/v1.6.0)

## Microsoft Store companion · two versions

**Velax Space Console** is submitted as **two independent versions** — China edition and US edition — with the **same description**; they are not a comparison. Each listing downloads its own image, computes SHA-256 locally and gives the write steps, running as a normal user with no disk writes and no boot configuration changes. Ready-to-paste Partner Center copy: `build_dist/微软商店控制台-中国版.md` and `build_dist/微软商店控制台-美国版.md` (identical introduction fields, only version identifiers differ).

---

## Pricing & trial

- **14-day free trial** on both versions, no card required.
- **$49 per retail activation key** — one retail key activates **up to 3 machines**, one-time purchase, no subscription.
- OEM / volume routes are unchanged (from $29 per machine, volume from $9 per machine).

## Download

See [Releases](https://github.com/jahchiang-del/velax-space/releases/tag/v1.6.0). Verify SHA-256 before writing.

- `velax_aios_arm64_ab-img-velax.zip` — China edition ARM64 GSI
- `velax_aios_arm64_ab-target_files-velax.zip` — China edition OTA target files
- `VelaxAIOS-1.6.0.apk` — China edition APK (three ABIs)
- `velax_aios_arm64_ab-img-velax-global.zip` — US edition ARM64 GSI
- `velax_aios_arm64_ab-target_files-velax-global.zip` — US edition OTA target files
- `VelaxAIOS-1.6.0-Global.apk` — US edition APK (three ABIs)
- `vbmeta.img` / `vbmeta-global.img`, `SHA256SUMS.txt`

GitHub Releases is the primary source for these artifacts; `dl.velax.space` is the fallback edge mirror. Verify SHA-256 before writing.

## Flash an ARM64 phone (VelaxAIOS GSI)

> Requires an unlocked bootloader and a Project Treble arm64 device. Flashing wipes all user data. First boot takes 2–10 minutes (ART recompilation). Flash either the China edition or the US edition image — both install the same package `com.velax.aios`.

```bash
unzip velax_aios_arm64_ab-img-velax.zip -d velax-img          # or ...-img-velax-global.zip
adb reboot bootloader
fastboot flash system velax-img/system.img
fastboot --disable-verity --disable-verification flash vbmeta velax-img/vbmeta.img
fastboot -w && fastboot reboot
```

## Official r7 mirror & afternoon deliverables (2026-12-30)

- **Official r7 mirror**: https://jahchiang-del.github.io/velax-space/ (32 static pages under `docs/`, generated from `site_upgrade/edition_copy_r7.py`; China edition / US edition are two independent versions with an identical description and zero comparison markers). The primary site `www.velax.space` (Cloudflare Pages `velax-lightsail`, production `af4d3753`) has been updated in place: `/space/` and `/zh/space/` now carry the r7 description (China edition / US edition, identical description, no comparison, four specifications + M4), while the surrounding SolarSailDock portal (744 files) is preserved; the 32-page r7 package `site-r7-deploy-package.zip` is attached for reference. No R2 backup was used.
- **Afternoon deliverables**: `afternoon-deliverables-2026-12-30.md` (attached to this Release) — dual cloud accounts (long-term memory opt-in sync off by default; separate digital-asset account with threshold auto-upload → 60-second countdown → local data zeroization), 360nm model security framework covering `app-zone` and `exe-zone`, dual-core division and coupling, and M4 installer anti-reverse overwrite self-destruct. Five test suites **173/173**, product acceptance **63/63** (2 site checks skipped by scope), manifest digest `882737bba965c1870f6e37fc898e1d76f69076644fa3d1d3d93eca6c4b9b52b2`.
- **Physical safety**: zero hardware destruction; only local data and installer copies are overwritten, recoverable from the cloud.

## Legal

Images are provided as-is for evaluation. Android is a trademark of Google LLC. OpenAI is a trademark of OpenAI; RAV Endpoint Protection is a trademark of its owner. Mentioned for compatibility purposes only.
