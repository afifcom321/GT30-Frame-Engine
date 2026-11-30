<div align="center">

# GT30 Frame Engine

**Audit teknis dan peta jalan riset frame interpolation / frame generation pada Infinix GT 30 Pro**

🌐 [English](README.md) · **Bahasa Indonesia**

[![Lihat Dokumen](https://img.shields.io/badge/📄_Lihat_Dokumen-PDF-d32f2f?style=for-the-badge)](docs/GT30_Frame_Engine_Audit.pdf)

![Perangkat](https://img.shields.io/badge/Perangkat-Infinix_GT_30_Pro_(X6873)-0d47a1?style=flat-square)
![SoC](https://img.shields.io/badge/SoC-MediaTek_MT6897-455a64?style=flat-square)
![Android](https://img.shields.io/badge/Android_16-SDK_36-2e7d32?style=flat-square)
![Status](https://img.shields.io/badge/Status-Audit_/_Proof--of--Concept-f9a825?style=flat-square)

</div>

---

## Ikhtisar

Repositori ini memuat audit teknis **GT30 Frame Engine**, sebuah proyek riset untuk menilai apakah sistem *frame interpolation* / *frame generation* dapat dibangun pada Infinix GT 30 Pro, dengan **KernelSU Next** sebagai sarana instalasi dan pengelolaan modul.

Audit bersifat *read-only* dan didasarkan pada keluaran perangkat yang diberikan oleh pemilik proyek. Dokumen membedakan **fakta**, **indikasi**, dan **hipotesis**.

## Temuan Utama

| Area | Status audit | Implikasi praktis |
|---|---|---|
| APU / NNAPI | Layanan terdaftar; driver kernel aktif | Layak diuji sebagai *backend* komputasi |
| GPU / Vulkan | Driver Mali Vulkan ditemukan | Layak dijadikan *baseline* prototipe |
| Composer Extension | Manifest dan layanan terdaftar | Kandidat jalur integrasi display |
| Penyisipan frame global | Belum dibuktikan | Hambatan utama proyek |
| Modul KernelSU | Layak untuk pengemasan dan orkestrasi | Tidak menghasilkan frame dengan sendirinya |

> **Penting:** belum terbukti bahwa APU mampu menjalankan model interpolasi secara *real-time*, atau bahwa Composer Extension dapat menerima dan mempresentasikan frame sintetis. Proyek ini **tidak mengklaim** peningkatan FPS dua kali lipat maupun dukungan untuk seluruh game.

## Ringkasan Perangkat

| Parameter | Nilai |
|---|---|
| Model | Infinix X6873 |
| SoC | MediaTek MT6897 |
| Android | 16 (SDK 36) |
| Resolusi display | 1224 × 2720 |
| Mode refresh tersedia | 60 / 90 / 120 / 144 Hz (aktif 120 Hz saat audit) |
| SELinux | Enforcing |

## Peta Jalan Riset

| Tahap | Pekerjaan |
|---|---|
| A | *API discovery* (Composer Extension dan NNAPI AIDL), tanpa mengubah sistem |
| B | Uji model APU dengan model NNAPI kecil yang kompatibel |
| C | *Baseline* Vulkan *compute* (demo interpolasi dua frame) |
| D | Perbandingan *backend*: Vulkan vs. APU |
| E | Riset display: dukungan buffer dan *present* pada Composer Extension |
| F | Pengemasan KernelSU Next, dengan fitur aktif/nonaktif, log, dan *rollback* |

## Praktik Aman

- Jangan menonaktifkan SELinux, mengubah izin `/dev` secara luas, atau menulis ke `/vendor`.
- Jangan menghindari DRM atau *anti-cheat*; uji hanya dengan aplikasi demo sendiri dan konten tidak terlindungi.
- Siapkan cadangan yang dapat dipulihkan dan rencana *rollback* sebelum modifikasi sistem apa pun.

## Dokumentasi

| Dokumen | Keterangan |
|---|---|
| [📄 Audit Teknis (PDF)](docs/GT30_Frame_Engine_Audit.pdf) | Dokumen audit lengkap dua bahasa (Indonesia dan Inggris) |

## Struktur Repositori

```text
.
├── README.md            # English
├── README.id.md         # Bahasa Indonesia
└── docs/
    └── GT30_Frame_Engine_Audit.pdf
```

## Penulis

**Afif Sakti Widialukman** · [@afifcom321](https://github.com/afifcom321)

---

<div align="center">

🌐 [English](README.md) · **Bahasa Indonesia**

</div>
