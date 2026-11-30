<div align="center">

# GT30 Frame Engine..

**Technical audit and research roadmap for frame interpolation / frame generation on the Infinix GT 30 Pro**

🌐 **English** · [Bahasa Indonesia](README.id.md)

[![View Document](https://img.shields.io/badge/📄_View_Document-PDF-d32f2f?style=for-the-badge)](docs/GT30_Frame_Engine_Audit.pdf)

![Device](https://img.shields.io/badge/Device-Infinix_GT_30_Pro_(X6873)-0d47a1?style=flat-square)
![SoC](https://img.shields.io/badge/SoC-MediaTek_MT6897-455a64?style=flat-square)
![Android](https://img.shields.io/badge/Android_16-SDK_36-2e7d32?style=flat-square)
![Status](https://img.shields.io/badge/Status-Audit_/_Proof--of--Concept-f9a825?style=flat-square)

</div>

---

## Overview

This repository contains the technical audit of **GT30 Frame Engine**, a research project assessing whether a frame interpolation / frame generation system can be built on the Infinix GT 30 Pro, using **KernelSU Next** as the means of installing and managing modules.

The audit is read-only and is based on device output supplied by the project owner. It separates **facts**, **indications**, and **hypotheses**.

## Key Findings

| Area | Audit status | Practical implication |
|---|---|---|
| APU / NNAPI | Services registered; kernel driver active | Suitable for testing as a compute backend |
| GPU / Vulkan | Mali Vulkan driver found | Suitable as the prototype baseline |
| Composer Extension | Manifest and service registered | Candidate display integration path |
| Global frame insertion | Not yet demonstrated | Principal obstacle of the project |
| KernelSU module | Suitable for packaging and orchestration | Does not generate frames on its own |

> **Important:** it has not yet been demonstrated that the APU can run an interpolation model in real time, or that the Composer Extension can accept and present synthetic frames. This project makes **no claim** of doubled FPS or support for all games.

## Device Snapshot

| Parameter | Value |
|---|---|
| Model | Infinix X6873 |
| SoC | MediaTek MT6897 |
| Android | 16 (SDK 36) |
| Display resolution | 1224 × 2720 |
| Available refresh modes | 60 / 90 / 120 / 144 Hz (120 Hz active during the audit) |
| SELinux | Enforcing |

## Research Roadmap

| Stage | Activity |
|---|---|
| A | API discovery (Composer Extension and NNAPI AIDL), without modifying the system |
| B | APU model test with a small compatible NNAPI model |
| C | Vulkan compute baseline (two-frame interpolation demo) |
| D | Backend comparison: Vulkan vs. APU |
| E | Display research: buffer and present support in the Composer Extension |
| F | KernelSU Next packaging, with enable/disable, logging, and rollback |

## Safe Practices

- Do not disable SELinux, broadly change `/dev` permissions, or write to `/vendor`.
- Do not circumvent DRM or anti-cheat; test only with a self-built demo and unprotected content.
- Prepare a recoverable backup and a rollback plan before any system modification.

## Documentation

| Document | Description |
|---|---|
| [📄 Technical Audit (PDF)](docs/GT30_Frame_Engine_Audit.pdf) | Full bilingual audit document (Indonesian and English) |

## Repository Structure

```text
.
├── README.md            # English
├── README.id.md         # Bahasa Indonesia
└── docs/
    └── GT30_Frame_Engine_Audit.pdf
```

## Author

**Afif Sakti Widialukman** · [@afifcom321](https://github.com/afifcom321)

---

<div align="center">

🌐 **English** · [Bahasa Indonesia](README.id.md)

</div>
