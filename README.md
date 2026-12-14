# SemiGloss 3D — Protected Public Access Portal

This repository hosts the encrypted static GitHub Pages deployment for **SemiGloss 3D**, an interactive $360^\circ$ WebGL/Three.js explorer of Taiwan Semiconductor Manufacturing Company (TSMC) `N2` and `A16` Gate-All-Around Field-Effect Transistor (GAAFET) structures, full-loop whole-chip co-fabrication (`WCS-01`–`WCS-26`), Core versus Thick-Oxide Input/Output (I/O) reticle architecture, Transmission Electron Microscopy (TEM) microstructure fidelity, Design–Technology Co-Optimization (DTCO) process excursions, and three-foundry comparisons (TSMC `N2`/`A16`, Intel `18A`, and Samsung `SF2`).

## Included Encrypted Releases

- `v3.0` — Full 10-Loop / 26-Stage Co-Fabrication Flow & Core vs. I/O Reticle Explorer (`assets/v3.enc.json`)
- `v2.0` — Continuous Improvement Release: Cleanroom Optics, `M02`–`M18` Stepper, TEM Microstructure, Live DTCO Caliper, and 3-Foundry Mode (`assets/v2.enc.json`)
- `v1.0` — Eight Regions of Interest (`ROI 1`–`ROI 8`) Baseline Explorer (`assets/v1.enc.json`)

## Security Architecture

- Application payloads are gzip-compressed and encrypted at rest using `AES-256-GCM` with keys derived via `PBKDF2-SHA256` (`300,000` iterations, unique random 16-byte salt and 12-byte initialization vector per release).
- Decryption runs entirely locally inside the visitor's browser using the Web Cryptography API (`window.crypto.subtle`).
- No access passcode, hash, or private source repository content is stored in this repository.
- All structural models represent public literature disclosures and parametric engineering reconstructions only.
