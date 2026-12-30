# MAM — Brand & Asset Hub

Pusat dokumentasi identitas merek (*brand guide*), sistem warna, dan sumber asset visual (logo, icon Web/PWA, serta Android Adaptive Icon) untuk seluruh ekosistem aplikasi di bawah payung **MAM**.

Folder ini berfungsi sebagai *single source of truth* agar setiap repositori aplikasi dapat mengambil spesifikasi branding dan asset secara konsisten tanpa duplikasi aturan.

---

## Daftar Aplikasi (App Registry)

| # | Nama Produk | Display / Short Name | Gaya Logo & Tema | Status | Target Repositori | Dokumen Brand & Asset |
|---|---|---|---|---|---|---|
| 1 | **Flow by MAM** | `Flow` / `Flow Notif` | **Varian S3** — Wordmark `Flow` (*Sansita Black Italic*, SIL OFL 1.1) + fallback `F` (`16×16`) • Tema *Sunrise Cashflow* (Orange) | `On-Going` | `D:\workspace\MAM\flow` | [MAM FLOW.md](./MAM%20FLOW.md) |
| 2 | *(Rencana)* | — | Aplikasi berikutnya | `Planned` | — | — |
| 3 | *(Rencana)* | — | Aplikasi berikutnya | `Planned` | — | — |

---

## Prinsip Ekosistem Brand "MAM"

1. **Konvensi Penamaan**
   - **Nama resmi / lengkap**: `<Produk> by MAM` (contoh: `Flow by MAM`).
   - **Display / wordmark utama**: `<Produk>` (contoh: `Flow`) dengan sublabel `by MAM`.
   - **Short name / label sempit**: `<Produk>` (contoh: `Flow`, untuk nama shortcut Home Screen / PWA).
2. **Bahasa Visual Ikon yang Seragam**
   - Menggunakan bentuk dasar *squircle* yang bersih dengan identitas produk yang unik untuk tiap aplikasi.
   - Tipografi logo App #1 (**Flow**) menggunakan font **Sansita** (Omnibus-Type / Google Fonts — lisensi **SIL Open Font License 1.1**, gratis untuk proyek personal maupun komersial). Saat produksi, huruf dikonversi ke outline vektor `<path>` SVG.
   - **Aturan App #1 (Final — Varian S3)**: Wordmark **`Flow`** (*Sansita Black Italic 900i*) di dalam *squircle* *Sunrise Cashflow*, dengan fallback huruf tunggal **`F`** (*Sansita Black Italic 900i*) khusus favicon ukuran kecil (`16×16` / `32×32`).
   - Setiap aplikasi memiliki **tema warna khas sendiri** agar mudah dibedakan di Home Screen dan tab browser (App #1 **Flow**: *Sunrise Cashflow* — Coral, Vibrant Orange, & Golden Amber).
3. **Aturan Pembeda Companion App**
   - Jika sebuah aplikasi memiliki aplikasi pendamping Android (APK) di samping Web/PWA utamanya, ikon companion **wajib** diberi aksen/badge notifikasi kecil (lonceng putih-oranye) serta suffix nama yang deskriptif (contoh: `Flow Notif`) agar tidak tertukar saat keduanya terpasang di satu perangkat.

---

## Struktur Folder Asset

```text
brand-assets/
├── README.md                          # Hub ekosistem MAM Brand & Assets (dokumen ini)
├── MAM FLOW.md                        # Spesifikasi lengkap brand, warna & asset App #1 (Flow by MAM)
├── mam flow example.jpeg              # Referensi warna awal Sunrise Cashflow (acuan palet)
└── apps/
    └── flow/
        ├── previews/                  # Preview visual & eksplorasi (aktif)
        │   ├── fonts/                 # Sansita Latin .woff2 lokal untuk render preview
        │   ├── flow-sansita-concepts.png
        │   ├── flow-sansita-preview-web.png
        │   ├── flow-sansita-preview-mobile.png
        │   ├── flow-preview-web.png   # Preview awal (referensi M)
        │   ├── flow-preview-mobile.png
        │   ├── flow-logo-m-vs-f.png   # Perbandingan M vs F
        │   ├── flow-icon-preview.png
        │   └── preview-*.html         # Template HTML/CSS preview
        ├── brand/                     # (Rencana) Master icon 1024px, outline SVG wordmark/monogram & lockup
        ├── web/                       # (Rencana) Export favicon (F), apple-touch-icon, PWA (Flow) & manifest
        └── android/                   # (Rencana) Layer Adaptive Icon (XML) Flow Notif, mipmap webp & preview 512px
```

> Aplikasi berikutnya mengikuti pola folder yang sama: `apps/<slug>/` dengan dokumen spesifikasi `MAM <NAMA>.md` di root.

---

## Standar Pipeline Asset

1. **Referensi Visual & Eksplorasi** — Kumpulkan acuan palet & bandingkan opsi logo (contoh: [mam flow example.jpeg](./mam%20flow%20example.jpeg) dan [flow-sansita-concepts.png](./apps/flow/previews/flow-sansita-concepts.png)).
2. **Spesifikasi Aplikasi (`MAM <NAMA>.md`)** — Kunci penamaan, tipografi berlisensi bebas, palet warna (brand + semantik UI), varian logo, daftar ukuran asset, dan peta integrasi ke repo target.
3. **Konversi Outline & Master Assets** — Konversi tipografi logo (**Sansita**) ke outline vektor `<path>` SVG, lalu buat ikon master `1024×1024` (PNG), varian fallback favicon kecil, varian companion (`Flow Notif`), serta lockup *light/dark*.
4. **Export per Platform** — Generate seluruh ukuran turunan untuk **Web/PWA** dan **Android** (Adaptive Icon `background` / `foreground` / `monochrome` + fallback `mipmap-*`).
5. **Integrasi ke Repo Aplikasi** — Salin asset dan terapkan token warna sesuai peta integrasi di dokumen `MAM <NAMA>.md` masing-masing aplikasi.
