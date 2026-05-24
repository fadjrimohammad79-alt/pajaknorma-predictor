# NPPN Tax Predictor

**Prediksi Kurang Bayar PPh — Sistem Norma (PER-17/PJ/2015)**

Alat bantu berbasis web untuk wajib pajak orang pribadi yang menggunakan metode Norma Penghitungan Penghasilan Neto (NPPN). Hitung estimasi PPh terutang dan kurang bayar berdasarkan omzet bulanan yang Anda input.

> Dibuat oleh [akuntansipajak.com](https://akuntansipajak.com)

---

## Fitur

- **Pilih Profesi / KLU** — 9 profesi umum (dokter, akuntan, arsitek, fotografer, notaris, dll.) + mode custom untuk KLU lainnya
- **Wilayah Domisili** — tarif NPPN otomatis menyesuaikan (10 ibukota provinsi, ibukota lainnya, atau daerah/kabupaten)
- **Input Omzet per Bulan** — isi satu per satu atau gunakan fitur "Isi Semua" untuk omzet rata-rata
- **Proyeksi Rolling** — estimasi kurang bayar dan dana yang perlu disisihkan per bulan, diperbarui otomatis
- **Ringkasan Alur Perhitungan** — langkah demi langkah: Omzet → Neto NPPN → PTKP → PKP → PPh Ps. 17 → Kurang Bayar
- **Rekomendasi Perencanaan Pajak** — saran praktis setelah hasil dihitung
- Tanpa instalasi — satu file HTML, jalankan langsung di browser

---

## Profesi yang Didukung

| Profesi | KLU | Status Tarif |
|---|---|---|
| Dokter Umum | 86201 | Terverifikasi |
| Dokter Spesialis | 86202 | Terverifikasi |
| Dokter Gigi | 86211 | Estimasi |
| Kantor Akuntan / Jasa Akuntansi | 69200 | Terverifikasi |
| Konsultan Pajak / Manajemen | 70200 | Estimasi |
| Jasa Arsitektur | 71101 | Terverifikasi |
| Jasa Hukum / Notaris / Pengacara | 69100 | Estimasi |
| Jasa Fotografi | 74201 | Terverifikasi |
| Jasa Desain / Grafis | 74100 | Estimasi |
| Custom — Isi Tarif Manual | — | Manual |

> Tarif bertanda **Estimasi** belum diverifikasi langsung dari Lampiran I PER-17/PJ/2015. Konfirmasi via Coretax DJP atau AR KPP Anda.

---

## Cara Pakai

1. Buka file `nppn-tax-predictor.html` di browser (Chrome / Firefox / Edge)
2. **Tab Setup** — pilih profesi, wilayah, status PTKP, dan isi kredit pajak jika ada
3. **Tab Omzet** — input omzet tiap bulan (bulan kosong diproyeksikan dari rata-rata)
4. **Tab Proyeksi** — lihat tabel estimasi kurang bayar per bulan
5. **Tab Ringkasan** — lihat alur perhitungan lengkap dan rekomendasi perencanaan pajak

---

## Dasar Hukum & Perhitungan

| Komponen | Referensi |
|---|---|
| Tarif NPPN | PER-17/PJ/2015 Lampiran I |
| Tarif PPh Pasal 17 | UU HPP No. 7 Tahun 2021 |
| PTKP | PMK-168/PMK.010/2023 |
| Tarif progresif | 5% – 35% (PKP s.d. Rp 60 jt hingga di atas Rp 5 M) |

**Formula inti:**

```
Penghasilan Neto  = Omzet Setahun × Tarif NPPN (%)
PKP               = Penghasilan Neto + Penghasilan Lain − PTKP
PPh Terutang      = Tarif Progresif Ps. 17 × PKP
Kurang Bayar      = PPh Terutang − Kredit Pajak (PPh 21/25)
```

---

## Disclaimer

Hasil perhitungan bersifat **proyeksi estimasi**. Angka PPh terutang sesungguhnya ditentukan di SPT Tahunan. Konsultasikan dengan AR KPP atau konsultan pajak Anda untuk kepastian hukum.

---

## Lisensi

Bebas digunakan untuk keperluan edukasi dan perencanaan pajak pribadi. Dilarang dijual ulang tanpa izin.
