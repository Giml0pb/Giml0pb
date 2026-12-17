Systems engineer focused on **Embedded Linux, device security, and verifiable measurement systems** — bridging physical/biomedical signals, Linux integration, and reproducible deployment.

Background in aeronautical engineering, biomedical engineering (UPNA), neural signal research (CIMA), and data/systems engineering. Based in Spain (EU).

## Current focus & 6-month build track (2027)

Working toward end-to-end ownership of connected physical devices — from sensor stream to hardened Linux edge deployment and automated verification:

- **Embedded Linux & edge systems:** minimal Buildroot ARM64 images (QEMU), cross-compiled C++17 services, `systemd` sandboxing, and resource-bounded real-time processing.
- **Device security & lifecycle:** cryptographic update verification (Ed25519) with rollback, binary/OS hardening, SBOM generation, and vulnerability triage aligned with EU CRA and IEC 62443 / IEC 62304 practices.
- **Verification & hardware integration:** automated fault-injection harnesses, strict online causality testing, and MCU-to-Linux integration (STM32 Cortex-M4).

## Active project

### [edge-sensor-gateway](https://github.com/Giml0pb/edge-sensor-gateway) *(in progress · v1.0)*

Distributed sensor gateway on a minimal Buildroot ARM64 Embedded Linux image (QEMU): hardened C++17 causal processing daemon, bounded store-and-forward buffering, Ed25519-signed configuration updates with automatic rollback, automated System-in-the-Loop fault injection, SBOM/CVE tracking, and a live STM32 Nucleo-G491RE physical sensor node.

## Completed work

### [Gait State Estimation Lab](https://github.com/Giml0pb/Gait_Project)

Harmonic Extended Kalman Filter vs. Hilbert baselines on inertial gait signals, with missing-sensor simulations, uncertainty diagnostics, installable CLI, automated tests, CI, and Docker. Auditing offline causality limits in this project directly motivated moving to strictly causal streaming on Embedded Linux.

### [STN-LFP Medication-State Decoding](https://github.com/Giml0pb/Giml0pb/blob/main/projects/stn-lfp.md)

Master's thesis case study on six-channel subthalamic neural recordings (28 participants). Leave-one-patient-out evaluation with nested model selection (**0.848 mean patient-level balanced accuracy**), temporal controls, and reproducible figures/source tables.

## Open source

- [mindLAMP dashboard (#950)](https://github.com/BIDMCDigitalPsychiatry/LAMP-dashboard/pull/950): fixed local-calendar query bounds across daylight-saving transitions with timezone regression tests.

## Core stack

| Area | Current foundation | Active 2027 track |
| --- | --- | --- |
| Systems & Embedded | Linux, C, CMake, Git, ARM / RISC-V fundamentals | Embedded Linux (Buildroot, QEMU ARM64), C++17, `systemd` hardening, STM32 (Cortex-M4) |
| Signals & Verification | Python, NumPy, SciPy, PyTorch, scikit-learn, MNE, `pytest`, subject-level validation | Strictly causal edge streaming, automated System-in-the-Loop fault injection |
| Deployment & Security | Docker, GitHub Actions CI, AWS, reproducible pipelines | Ed25519 signing/rollback (`libsodium`), binary hardening checks, CycloneDX SBOM & CVE triage |
