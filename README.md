# 💧 Simulasi Pengolahan Air Irigasi

Aplikasi web interaktif (satu file HTML, tanpa build) untuk mensimulasikan dan memvisualisasikan pengolahan air irigasi berdasarkan parameter **EC, TDS, Na⁺, Cl⁻, Ca²⁺, Mg²⁺, dan SAR**.

## Fitur

- **4 metode pengolahan**: Reverse Osmosis, Pencampuran (Blending), Gipsum (CaSO₄) untuk SAR, dan Sistem Terintegrasi (Jalur A biaya rendah vs Jalur B efektivitas tinggi).
- **Panel kontrol real-time**: komposisi air baku, debit, bypass komponen (peringatan fouling), rasio pencampuran, efisiensi membran, tekanan pompa, recovery, dan dosis gipsum. Tersedia preset *Air Payau Ringan*, *Air Salin Tinggi*, *Air Limbah Pertanian*.
- **Kalkulasi otomatis** di setiap titik proses, termasuk status kelayakan (Aman / Waspada / Bahaya) dan grafik sebelum vs sesudah.
- **Visualisasi 2D** (diagram alir dengan partikel mengalir) dan **3D** (fasilitas interaktif dengan label konsentrasi), keduanya mendukung layar penuh dan zoom cubit.
- **Mode Mobile dan Desktop** yang dapat dipilih manual.

## Rumus

SAR = Na⁺ / √((Ca²⁺ + Mg²⁺) / 2), dengan konsentrasi dalam meq/L.
Berat ekivalen: Na = 23, Ca = 20, Mg = 12,15.

## Menjalankan

Buka `index.html` di browser. Atau jalankan server lokal:

```bash
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

Three.js (r128) dimuat dari cdnjs, jadi tampilan 3D membutuhkan koneksi internet.

## Deploy ke GitHub Pages

1. Push repo ke GitHub.
2. Buka **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. Workflow `.github/workflows/pages.yml` akan menerbitkan situs otomatis setiap push ke `main`.

## Catatan model

Ini model edukatif yang disederhanakan, bukan alat desain. Asumsi: recovery RO 75%, air bersalinitas rendah TDS 150 mg/L dan EC 230 µS/cm, serta penurunan TDS sekitar 7% pada pra-olah Jalur A/B. Ambang status memakai penyederhanaan pedoman FAO (EC 0,7 dan 3 dS/m; SAR 3 dan 9).

## Referensi

Rifai et al. (2024), efisiensi membran RO: Cl⁻ turun 99,79% dan TDS 99,92. https://ejournal.brin.go.id/JTL/article/view/705

## Lisensi

MIT
