# Flow by MAM — Spesifikasi Brand, Tema & Asset

Dokumen ini adalah *single source of truth* untuk identitas visual, tipografi logo, sistem warna, spesifikasi asset ikon, dan panduan integrasi aplikasi **Flow by MAM** (**Varian S3 — Final**).

Dirancang agar dapat dibaca dan langsung dieksekusi oleh developer maupun agen AI yang bekerja di repositori target: **`D:\workspace\MAM\flow`**.

> Kembali ke indeks ekosistem: [README.md](./README.md)

---

## 1. Identitas Brand & Metadata

| Properti | Nilai |
|---|---|
| **Nama Resmi** | `Flow by MAM` |
| **Display / Wordmark** | `Flow` (*Sansita Black/ExtraBold Italic*) + `by MAM` |
| **Short Name (PWA / Label Sempit)** | `Flow` |
| **Tagline / Subtitle** | `Personal Finance Journal` |
| **Arah Logo Final** | **Varian S3** — Wordmark **`Flow`** di ikon utama + fallback huruf **`F`** khusus favicon kecil (`16×16` / `32×32`) |
| **Font Logo Resmi** | **Sansita** (Omnibus-Type / Google Fonts) — **SIL Open Font License 1.1** (100% gratis personal & komersial; dikonversi ke outline vektor `<path>` SVG saat produksi) |
| **Weight Tipografi** | Ikon wordmark & fallback favicon: `Sansita Black Italic (900i)` • Lockup UI (`Flow`): `Sansita ExtraBold Italic (800i)` |
| **Nama Tema Warna** | `Sunrise Cashflow` (Coral & Golden Amber — Warm & Energetic) |
| **Web `<title>`** | `Flow by MAM` |
| **PWA `short_name`** | `Flow` |
| **Nama Android Companion (`app_name`)** | `Flow Notif` *(menggantikan `Jurnal Notif`)* |
| **Referensi Palet Awal** | [mam flow example.jpeg](./mam%20flow%20example.jpeg) |
| **Preview Final (Varian S3)** | [Concepts](./apps/flow/previews/flow-sansita-concepts.png) • [Web Desktop](./apps/flow/previews/flow-sansita-preview-web.png) • [Mobile Ecosystem](./apps/flow/previews/flow-sansita-preview-mobile.png) |
| **Target Repositori** | `D:\workspace\MAM\flow` |

> **Catatan Lisensi Sansita**: Font `Sansita` berlisensi **SIL Open Font License, Version 1.1 (OFL)** — bebas digunakan untuk logo, website, PWA, dan aplikasi Android (personal maupun komersial) tanpa royalti. File `.woff2` / `.ttf` tidak perlu didistribusikan bersama ikon karena logo produksi dikonversi menjadi outline vektor SVG (`<path>`).

---

## 2. Anatomi Logo & 5 Varian Wajib (Varian S3 — Final)

### Konsep Simbol
Ikon utama menampilkan wordmark penuh **`Flow`** menggunakan font **Sansita Black Italic (`900i`)** yang luwes dan mengalir, di atas latar *squircle* bergradasi *Sunrise Cashflow*. Penggunaan **`Flow`** langsung menegaskan identitas produk pertama di ekosistem **MAM** tanpa bergantung pada monogram induk.

### 5 Varian Wajib
1. **Primary App Icon (Wordmark `Flow`)** — Latar *squircle* gradasi Coral → Orange → Tangerine (plus *soft radial glow* hangat di kanan atas) berisi teks **`Flow`** (*Sansita Black Italic 900i*) bergradasi krem-emas (`#FFF9D6 → #FFE066 → #FFB703`) dengan bayangan hangat halus. Digunakan untuk PWA, `apple-touch-icon`, dan showcase.
   - *Catatan*: Untuk Android Adaptive Icon dan PWA `maskable`, sudut *squircle* **tidak boleh di-bake** ke dalam gambar; gunakan kanvas latar penuh (*full-bleed*).
2. **Favicon Small Fallback (`F` Monogram)** — Khusus ukuran sangat kecil (`16×16`, `32×32`, dan `favicon.svg` tab browser), gunakan huruf tunggal **`F`** (*Sansita Black Italic 900i*) di atas latar *Sunrise Cashflow* agar tetap tajam dan tidak pecah.
3. **Wordmark & Monogram Transparan (Outline SVG)** — Bentuk vektor `<path>` tanpa latar untuk **`Flow`** dan **`F`**, masing-masing dalam 3 versi:
   - Full-color (Golden Amber / Coral-Orange)
   - Monochrome White (`#FFFFFF`) — untuk latar gelap / tombol oranye
   - Monochrome Dark (`#0F172A`) — untuk dokumen / latar terang
4. **Logo Lockups** — Kombinasi ikon/wordmark + tipografi:
   - **Horizontal Lockup** (`[Icon Flow] Flow` *Sansita ExtraBold Italic 800i* + sublabel `by MAM`) — untuk sidebar web, header mobile, dan halaman login (`AuthView.vue`).
   - **Stacked Lockup** (`[Icon Flow]` + `Flow by MAM` / `Personal Finance Journal`) — untuk splash screen, README, dan presentasi.
5. **Companion Icon (`Flow Notif`)** — Ikon wordmark **`Flow`** untuk APK Android pendamping dengan tambahan **badge lonceng notifikasi kecil** (lingkaran putih dengan ikon lonceng `#EA580C`) di sudut kanan atas dalam *safe zone* `66×66dp`. Dilengkapi siluet **monochrome wordmark `Flow` (+ dot notifikasi)** untuk *Material You themed icons* Android 13+.

---

## 3. Sistem Warna — "Sunrise Cashflow" (Orange Theme)

### A. Palet Gradasi Logo (Final Varian S3)

| Peran | Hex | Posisi / Penggunaan |
|---|---|---|
| **Coral Start** | `#FF344E` | Sudut kiri bawah latar ikon (`0%`) |
| **Vibrant Orange Mid** | `#FF6629` | Area tengah latar ikon (`48%`) |
| **Warm Tangerine End** | `#FF9626` | Sudut kanan atas latar ikon (`100%`) |
| **Upper Glow Accent** | `#FFD066` *(opacity 36%)* | *Radial glow* lembut di kanan atas latar ikon |
| **Wordmark Cream Highlight** | `#FFF9D6` | Bagian atas gradasi teks `Flow` / `F` |
| **Wordmark Golden Yellow** | `#FFE066` | Bagian tengah gradasi teks `Flow` / `F` |
| **Wordmark Amber Base** | `#FFB703` | Bagian bawah gradasi teks `Flow` / `F` |
| **Warm Drop Shadow** | `rgba(180, 32, 22, 0.34)` | Bayangan lembut di belakang teks `Flow` / `F` |
| **Dark Showcase BG** | `#0B1220` | Latar gelap untuk presentasi / banner / splash opsional |

### B. Token Warna Web UI (Tailwind CSS v4 — `web/src/style.css`)

| Peran UI | Token Tailwind | Hex | Catatan |
|---|---|---|---|
| **Brand Primary** | `orange-600` | `#EA580C` | Tombol `.primary`, badge logo, focus action (kontras teks putih memenuhi standar AA) |
| **Brand Hover** | `orange-700` | `#C2410C` | State hover `.primary` |
| **Accent / Focus Ring** | `orange-500` | `#F97316` | `focus:border-orange-500`, `accent-orange-600` untuk checkbox/radio |
| **Soft Surface** | `orange-50` | `#FFF7ED` | Background `.tab-active`, `.selected`, nav aktif |
| **Soft Container** | `orange-100` | `#FFEDD5` | Ring fokus (`focus:ring-orange-100`), hover aksen ringan |
| **On-Container Text** | `orange-800` | `#9A3412` | Teks di atas `.tab-active`, `.selected`, dan nav aktif |
| **Canvas Neutral** | `slate-50` | `#F8FAFC` | Background `body` |
| **Surface Neutral** | `white` | `#FFFFFF` | Card, modal, sidebar, header |
| **Border Neutral** | `slate-200` | `#E2E8F0` | Garis pemisah & border card |
| **Primary Text** | `slate-900` | `#0F172A` | Heading & angka utama |
| **Secondary Text** | `slate-600` / `slate-500` | `#475569` / `#64748B` | Label navigasi & teks muted |
| **`<meta name="theme-color">`** | — | `#EA580C` | Warna chrome browser / PWA |

### C. Pemisahan Warna Semantik Keuangan (Wajib Dipertahankan)

Karena warna *brand* aplikasi berubah dari Emerald ke **Orange**, warna status dan tipe transaksi **harus tetap terpisah** agar tidak membingungkan pengguna:

| Status / Tipe Transaksi | Kelas Tailwind | Alasan |
|---|---|---|
| `INCOME`, `CONFIRMED`, `SYNCED`, `PARSED` | `bg-emerald-50 text-emerald-700` | Hijau tetap menjadi penanda uang masuk & status sukses |
| `EXPENSE`, `FAILED`, `.danger` | `bg-rose-50 text-rose-700` | Merah tetap menjadi penanda pengeluaran & error |
| `TRANSFER`, `CC_PAYMENT` | `bg-sky-50 text-sky-700` | Biru netral untuk perpindahan dana internal (bukan pemasukan/pengeluaran) |
| `PENDING_REVIEW`, `PENDING`, `UNPARSED` | `bg-yellow-50 text-yellow-800` *(badge nav: `bg-yellow-400 text-slate-900`)* | **Digeser dari `amber` ke `yellow`** agar jelas berbeda dari warna primer **orange** |
| `VOIDED` | `bg-purple-50 text-purple-700` | Ungu tetap untuk transaksi batal / reversal |

> Untuk toast sukses/error di `web/src/App.vue`, tetap gunakan Emerald (sukses) dan Rose (error).

### D. Token Warna Android Material 3 (`Theme.kt`)

Target file: `android/app/src/main/java/id/personalfinance/notif/ui/theme/Theme.kt`

Ganti konstanta `EmeraldPrimary`, `EmeraldContainer`, dan `EmeraldOnContainer` menjadi:

```kotlin
val FlowOrangePrimary = Color(0xFFEA580C)
val FlowOrangeContainer = Color(0xFFFFEDD5)
val FlowOrangeOnContainer = Color(0xFF9A3412)
val SlateSurface = Color(0xFFF8FAFC)
val SlateBorder = Color(0xFFE2E8F0)
val RoseError = Color(0xFFBE123C)
val AmberWarn = Color(0xFFCA8A04) // Kuning-emas agar terpisah dari orange primer

private val AppLightColors = lightColorScheme(
    primary = FlowOrangePrimary,
    onPrimary = Color.White,
    primaryContainer = FlowOrangeContainer,
    onPrimaryContainer = FlowOrangeOnContainer,
    secondary = Color(0xFF0369A1),
    onSecondary = Color.White,
    background = SlateSurface,
    onBackground = Color(0xFF0F172A),
    surface = Color.White,
    onSurface = Color(0xFF0F172A),
    surfaceVariant = Color(0xFFF1F5F9),
    onSurfaceVariant = Color(0xFF475569),
    outline = SlateBorder,
    error = RoseError,
    onError = Color.White,
)
```

*(Opsional)* Pertimbangkan juga menyelaraskan nama fungsi composable tema atau tetap mempertahankan `JurnalNotifTheme` sementara agar perubahan di `MainActivity.kt` minimal.

---

## 4. Spesifikasi Lengkap Asset & Target Path

### A. Master Brand (disimpan di `apps/flow/brand/`)

| Nama File | Ukuran / Format | Isi (Varian S3) |
|---|---|---|
| `flow-icon-master-1024.png` | `1024×1024` PNG (RGB/RGBA) | Master ikon utama **Wordmark `Flow`** (*Sansita 900i*) |
| `flow-notif-icon-master-1024.png` | `1024×1024` PNG (RGB/RGBA) | Master ikon companion **`Flow Notif`** (Wordmark `Flow` + badge lonceng) |
| `flow-favicon-f-master-512.png` | `512×512` PNG (RGB/RGBA) | Master fallback **Monogram `F`** (*Sansita 900i*) khusus favicon kecil |
| `flow-wordmark.svg` | Outline Vektor SVG | Wordmark `Flow` full-color tanpa latar (`<path>`, tanpa dependensi font) |
| `flow-wordmark-white.svg` | Outline Vektor SVG | Wordmark `Flow` putih solid (`#FFFFFF`) |
| `flow-wordmark-dark.svg` | Outline Vektor SVG | Wordmark `Flow` gelap (`#0F172A`) |
| `flow-monogram-f.svg` | Outline Vektor SVG | Monogram `F` fallback tanpa latar |
| `flow-lockup-light.svg` | Outline Vektor SVG | Lockup horizontal `[Icon Flow] Flow by MAM` untuk latar terang |
| `flow-lockup-dark.svg` | Outline Vektor SVG | Lockup horizontal `[Icon Flow] Flow by MAM` untuk latar gelap |

### B. Website & PWA (Target: `web/public/` & `web/src/assets/`)

| Nama File | Target Path | Ukuran / Format | Varian | Keterangan |
|---|---|---|---|---|
| `favicon.svg` | `web/public/favicon.svg` | Vektor SVG (`0 0 64 64`) | **Fallback `F`** | Tab browser modern (outline vektor `F` Sansita 900i) |
| `favicon.ico` | `web/public/favicon.ico` | Multi-size ICO (`16`, `32`, `48` px) | **Fallback `F`** | Fallback browser lama |
| `favicon-16x16.png` | `web/public/favicon-16x16.png` | `16×16` PNG | **Fallback `F`** | Tab browser resolusi rendah |
| `favicon-32x32.png` | `web/public/favicon-32x32.png` | `32×32` PNG | **Fallback `F`** | Tab browser standar / bookmark |
| `apple-touch-icon.png` | `web/public/apple-touch-icon.png` | `180×180` PNG (**opaque**) | **Wordmark `Flow`** | Icon Home Screen iOS/iPadOS tanpa sudut transparan |
| `pwa-192x192.png` | `web/public/pwa-192x192.png` | `192×192` PNG | **Wordmark `Flow`** | Ikon instalasi PWA standar |
| `pwa-512x512.png` | `web/public/pwa-512x512.png` | `512×512` PNG | **Wordmark `Flow`** | Splash screen & instalasi PWA resolusi tinggi |
| `pwa-maskable-512x512.png` | `web/public/pwa-maskable-512x512.png` | `512×512` PNG (*full-bleed* bg) | **Wordmark `Flow`** | Teks `Flow` berada di dalam **80% safe zone** agar tidak terpotong mask Android |
| `manifest.webmanifest` | `web/public/manifest.webmanifest` | JSON Web App Manifest | — | Metadata PWA (snippet di bawah) |
| `logo-mark.svg` | `web/src/assets/logo-mark.svg` | Outline Vektor SVG | **Wordmark `Flow`** | Ikon squircle `Flow` untuk sidebar, header mobile & `AuthView.vue` |
| `logo-lockup.svg` | `web/src/assets/logo-lockup.svg` | Outline Vektor SVG | **Lockup** | Opsional: `[Icon] Flow by MAM` siap pakai di `AuthView.vue` / header |

#### Snippet `web/index.html`
```html
<!doctype html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="theme-color" content="#ea580c" />
    <link rel="icon" href="/favicon.ico" sizes="48x48" />
    <link rel="icon" href="/favicon.svg" type="image/svg+xml" />
    <link rel="icon" href="/favicon-32x32.png" type="image/png" sizes="32x32" />
    <link rel="icon" href="/favicon-16x16.png" type="image/png" sizes="16x16" />
    <link rel="apple-touch-icon" href="/apple-touch-icon.png" sizes="180x180" />
    <link rel="manifest" href="/manifest.webmanifest" />
    <title>Flow by MAM</title>
  </head>
  <body>
    <div id="app"></div>
    <script type="module" src="/src/main.ts"></script>
  </body>
</html>
```

#### Snippet `web/public/manifest.webmanifest`
```json
{
  "name": "Flow by MAM",
  "short_name": "Flow",
  "description": "Personal Finance Journal & Cashflow Tracker",
  "lang": "id",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#f8fafc",
  "theme_color": "#ea580c",
  "icons": [
    {
      "src": "/pwa-192x192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "/pwa-512x512.png",
      "sizes": "512x512",
      "type": "image/png"
    },
    {
      "src": "/pwa-maskable-512x512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "maskable"
    }
  ]
}
```

### C. Android Companion — `Flow Notif` (Target: `android/app/src/main/res/`)

#### 1. Adaptive Icon (Android 8.0+ / API 26+)
Semua layer Adaptive Icon menggunakan viewport **`108×108dp`** tanpa sudut membulat *baked-in*.

| Nama File | Target Path | Spesifikasi |
|---|---|---|
| `ic_launcher_background.xml` | `res/drawable/ic_launcher_background.xml` | VectorDrawable `108×108dp`, gradasi linear **full-bleed** `#FF344E` (kiri bawah) → `#FF6629` → `#FF9626` (kanan atas) |
| `ic_launcher_foreground.xml` | `res/drawable/ic_launcher_foreground.xml` | VectorDrawable `108×108dp`, outline vektor **wordmark `Flow`** (*Sansita 900i*) + badge lonceng notifikasi diletakkan ketat di dalam **safe zone tengah `66×66dp`** (margin minimal `21dp` tiap sisi) |
| `ic_launcher_monochrome.xml` | `res/drawable/ic_launcher_monochrome.xml` | VectorDrawable `108×108dp`, siluet 1 warna solid **wordmark `Flow`** + dot notifikasi untuk Android 13+ Material You *themed icons* |
| `ic_launcher.xml` & `ic_launcher_round.xml` | `res/mipmap-anydpi-v26/` | Mengacu ke `@drawable/ic_launcher_background`, `@drawable/ic_launcher_foreground`, dan **`@drawable/ic_launcher_monochrome`** |

> **Catatan kondisi repo saat ini**: `mipmap-anydpi-v26/ic_launcher.xml` saat ini masih menunjuk `<monochrome android:drawable="@drawable/ic_launcher_foreground" />`. Saat integrasi, wajib diarahkan ke `@drawable/ic_launcher_monochrome` agar *themed icon* Android 13+ tidak berubah menjadi blok penuh.

#### 2. Legacy & Round Launcher Icons (WebP)

| Folder Density | File | Ukuran |
|---|---|---|
| `res/mipmap-mdpi/` | `ic_launcher.webp`, `ic_launcher_round.webp` | `48×48` px |
| `res/mipmap-hdpi/` | `ic_launcher.webp`, `ic_launcher_round.webp` | `72×72` px |
| `res/mipmap-xhdpi/` | `ic_launcher.webp`, `ic_launcher_round.webp` | `96×96` px |
| `res/mipmap-xxhdpi/` | `ic_launcher.webp`, `ic_launcher_round.webp` | `144×144` px |
| `res/mipmap-xxxhdpi/` | `ic_launcher.webp`, `ic_launcher_round.webp` | `192×192` px |

#### 3. Preview Distribusi / Sideload
| Nama File | Ukuran / Format | Keterangan |
|---|---|---|
| `flow-notif-playstore-512.png` | `512×512` PNG | Preview ikon APK **Wordmark `Flow` + badge lonceng** untuk dokumentasi / distribusi |

---

## 5. Peta Integrasi ke Repo `flow`

Daftar file eksisting di `D:\workspace\MAM\flow` yang perlu diperbarui saat asset dan rebrand siap diterapkan:

### Web (`web/`)
- [ ] `web/index.html` — Update `<title>` ke `Flow by MAM`, ubah `theme-color` ke `#ea580c`, tambahkan `<link>` icon (`F` fallback), `apple-touch-icon` (`Flow`), dan `manifest.webmanifest`.
- [ ] `web/public/manifest.webmanifest` — File baru sesuai snippet Bagian 4B.
- [ ] `web/public/` — Tambahkan `favicon.svg`, `favicon.ico`, `favicon-16x16.png`, `favicon-32x32.png` (fallback `F`) serta `apple-touch-icon.png`, `pwa-192x192.png`, `pwa-512x512.png`, `pwa-maskable-512x512.png` (wordmark `Flow`).
- [ ] `web/src/assets/logo-mark.svg` — Tambahkan ikon squircle wordmark `Flow` (outline vektor Sansita).
- [ ] `web/src/style.css` — Ubah aksen brand dari `emerald-*` ke `orange-*` (`.primary`, focus ring input, checkbox/radio, `.selected`, `.tab-active`), dan ubah `.PENDING_REVIEW, .PENDING, .UNPARSED` ke `yellow-*` sambil mempertahankan warna semantik `INCOME` (emerald), `EXPENSE` (rose), `TRANSFER`/`CC_PAYMENT` (sky), `VOIDED` (purple).
- [ ] `web/src/App.vue` — Ganti teks `"Jurnal Keuangan"` → **`Flow`** (sublabel `by MAM`), ganti ikon `<Wallet />` pada brand header/sidebar dengan `logo-mark.svg`, ganti kelas brand `emerald-*` ke `orange-*`, dan geser badge count Inbox dari `bg-amber-*` ke `bg-yellow-*`.
- [ ] `web/src/views/AuthView.vue` — Ganti `"Jurnal Keuangan"` → **`Flow by MAM`** dan ikon `<Wallet />` dalam box `bg-emerald-700` ke `logo-mark.svg` / `logo-lockup.svg`.

### Android (`android/`)
- [ ] `android/app/src/main/res/values/strings.xml` — Ubah `app_name` dari `Jurnal Notif` menjadi **`Flow Notif`**.
- [ ] `android/app/src/main/java/id/personalfinance/notif/ui/theme/Theme.kt` — Terapkan token `FlowOrangePrimary`, `FlowOrangeContainer`, `FlowOrangeOnContainer`, dan `AmberWarn = Color(0xFFCA8A04)`.
- [ ] `android/app/src/main/res/drawable/ic_launcher_background.xml` — Ganti ke gradasi *Sunrise Cashflow* full-bleed.
- [ ] `android/app/src/main/res/drawable/ic_launcher_foreground.xml` — Ganti ke outline vektor wordmark **`Flow`** + badge lonceng notifikasi dalam safe zone `66×66dp`.
- [ ] `android/app/src/main/res/drawable/ic_launcher_monochrome.xml` — File baru untuk siluet monochrome wordmark `Flow` + dot notifikasi Material You.
- [ ] `android/app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml` & `ic_launcher_round.xml` — Arahkan `<monochrome>` ke `@drawable/ic_launcher_monochrome`.
- [ ] `android/app/src/main/res/mipmap-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/ic_launcher*.webp` — Regenerasi seluruh fallback raster `ic_launcher.webp` dan `ic_launcher_round.webp`.

---

## 6. Checklist Progres Asset

### Desain & Persetujuan
- [x] Analisa referensi palet [mam flow example.jpeg](./mam%20flow%20example.jpeg) (*Sunrise Cashflow*)
- [x] Pilih font gratis & open source: **Sansita** (Google Fonts / Omnibus-Type, **SIL OFL 1.1**)
- [x] Finalisasi varian logo: **Varian S3 — Wordmark `Flow`** + fallback **`F`** (`16×16` / `32×32`)
- [x] Preview visual Web Desktop & Mobile Ecosystem Varian S3 ([flow-sansita-concepts.png](./apps/flow/previews/flow-sansita-concepts.png), [flow-sansita-preview-web.png](./apps/flow/previews/flow-sansita-preview-web.png), [flow-sansita-preview-mobile.png](./apps/flow/previews/flow-sansita-preview-mobile.png))

### Master Production Assets (`apps/flow/brand/`)
- [ ] Konversi huruf **Sansita 900i** (`Flow` & `F`) dan lockup **800i** menjadi outline vektor `<path>` SVG
- [ ] Buat `flow-icon-master-1024.png` (Wordmark `Flow`)
- [ ] Buat `flow-notif-icon-master-1024.png` (Wordmark `Flow` + badge lonceng)
- [ ] Buat `flow-favicon-f-master-512.png` (Fallback `F`)
- [ ] Buat `flow-wordmark.svg`, `flow-wordmark-white.svg`, `flow-wordmark-dark.svg`, `flow-monogram-f.svg`
- [ ] Buat `flow-lockup-light.svg` dan `flow-lockup-dark.svg`

### Export Web & PWA
- [ ] `favicon.svg`, `favicon.ico` (`16/32/48` px), `favicon-16x16.png`, `favicon-32x32.png` (fallback `F`)
- [ ] `apple-touch-icon.png` (`180×180`, opaque — wordmark `Flow`)
- [ ] `pwa-192x192.png`, `pwa-512x512.png`, `pwa-maskable-512x512.png` (80% safe zone — wordmark `Flow`)
- [ ] `manifest.webmanifest`

### Export Android (`Flow Notif`)
- [ ] `ic_launcher_background.xml` (full-bleed gradasi)
- [ ] `ic_launcher_foreground.xml` (safe zone `66×66dp`, wordmark `Flow` + badge lonceng)
- [ ] `ic_launcher_monochrome.xml` (Android 13+ themed icon)
- [ ] `mipmap-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/ic_launcher.webp` & `ic_launcher_round.webp`
- [ ] `flow-notif-playstore-512.png`

### Integrasi ke Repo Target
- [ ] Terapkan asset & rebrand Web di `D:\workspace\MAM\flow\web`
- [ ] Verifikasi keterbacaan fallback favicon `F` (`16×16`) dan badge `PENDING_REVIEW` (yellow vs orange)
- [ ] Terapkan asset, nama `Flow Notif`, dan `Theme.kt` di `D:\workspace\MAM\flow\android`
- [ ] Uji tampilan ikon PWA `Flow` dan APK `Flow Notif` berdampingan di Home Screen HP (normal, round, & Material You themed icon)
