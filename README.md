# Kedota Mobile App — Design Handover

Repositori ini berisi dokumentasi dan seluruh aset desain (*design handover*) untuk pengembangan aplikasi mobile **Kedota Physiotherapy**. Seluruh aset, *design token*, dan alur UX di dalam repositori ini disiapkan sebagai acuan utama bagi tim developer agar implementasi UI/UX konsisten dengan desain High Fidelity di Figma.

---

## Tautan Utama

| Sumber | Deskripsi | Tautan |
| :--- | :--- | :--- |
| **Figma (High Fidelity)** | Desain layar lengkap, komponen, *style*, dan *variable* Hi-Fi | [Buka Figma — Kedota Intern Mobile App](https://www.figma.com/design/OQOE4ikmAyDkwP4fzLjYLY/Kedota-Intern-Mobile-App?node-id=3-2&t=Bju5upSH3SIVulBN-1) |
| **UX Flowchart (diagrams.net)** | Alur pengguna (*user flow*) interaktif untuk seluruh fitur utama | [Buka Flowchart — Kedota App](https://app.diagrams.net/#G1TdTRN7tcRktQh5J2eQGHJeeAYMXcDkop#%7B%22pageId%22%3A%22-D1mU8UUrhQGK240V8M6%22%7D) |
| **Design Tokens** | Daftar lengkap warna, tipografi, *spacing*, *sizing*, *radius*, *shadow*, dan snippet Flutter | [Lihat `Design_Token.md`](./Design_Token.md) |

---

## Struktur Repositori

```text
kedota-mobile-design-handover/
├── Assets/                     # Ilustrasi layar (Onboarding & state jaringan) dalam format .webp
├── Flowchart App/
│   ├── SVG/                    # Ekspor flowchart (.drawio.svg) untuk preview cepat
│   └── XML/                    # File sumber flowchart (.drawio.xml) untuk diedit di diagrams.net
├── Icons/                      # 73 ikon UI aplikasi dalam format .svg (prefix icon-*.svg)
├── Logo/
│   ├── Logo Payment Gateway/   # 14 logo metode pembayaran (bank, e-wallet, kartu, QRIS)
│   ├── Asset_Logo Kedota-Primary.svg
│   └── Asset_Logo_Kedota-White.svg
├── Design_Token.md             # Dokumentasi Design Tokens & referensi implementasi Flutter
└── README.md                   # Panduan utama design handover
```

---

## Rincian Isi Handover

### 1. Design Tokens ([`Design_Token.md`](./Design_Token.md))
Berisi spesifikasi lengkap dari **165 variabel lokal High Fidelity**, **51 Local Text Styles**, dan **4 Effect Styles** yang diekstrak langsung dari Figma, meliputi:
- **Color Palette:** Primary Scale (Teal `#00A79D`), Secondary (Navy/Slate Blue), Accent (Peach), Background & Surface, Status Colors, Membership Tiers (Bronze, Silver, Gold), serta gradient tambahan.
- **Typography:** Menggunakan font **`Open Sans`** beserta skala *Title*, *Heading*, *Label*, *Body*, dan *Caption*.
- **Spacing, Sizing & Border Radius:** Skala token konsisten dari `zero` hingga `xl6`/`full`.
- **Elevation & Shadows:** 4 *Effect Styles* resmi (`Subtle`, `Standard`, `Strong`, `Sheet`) dan shadow tambahan untuk modal/input.
- **Referensi Flutter:** Dilengkapi contoh kelas `AppColors`, `AppSpace`, `AppRadius`, dan `AppShadows` (`app_tokens.dart`) yang siap pakai.

### 2. UX Flowchart (`Flowchart App/`)
Selain dapat diakses secara langsung melalui [tautan diagrams.net](https://app.diagrams.net/#G1TdTRN7tcRktQh5J2eQGHJeeAYMXcDkop#%7B%22pageId%22%3A%22-D1mU8UUrhQGK240V8M6%22%7D), arsip offline tersedia dalam format **SVG** (untuk dilihat langsung) dan **XML** (untuk dibuka/diedit di draw.io) yang mencakup 4 modul alur utama:
1. **Welcome Page, Sign In/Up & Forgot PIN** — Alur masuk, registrasi, dan pemulihan PIN.
2. **Home & Appointment** — Alur beranda dan pemesanan/pengelolaan jadwal fisioterapi.
3. **Membership & Reward** — Alur tingkatan keanggotaan (*Bronze, Silver, Gold*) dan penukaran *reward*.
4. **Profile** — Alur pengelolaan profil dan pengaturan akun pengguna.

### 3. Aset Visual (`Assets/`, `Icons/`, `Logo/`)
- **`Assets/` (4 file `.webp`):** Ilustrasi untuk layar *Onboarding* (`Asset_On_Boarding_1.webp` s.d. `Asset_On_Boarding_3.webp`) dan *empty/error state* koneksi (`poor_network_illustration.webp`). Menggunakan format WebP agar ukuran file ringan dengan kualitas tetap tajam.
- **`Icons/` (73 file `.svg`):** Seluruh ikon antarmuka aplikasi dalam format vektor SVG dengan penamaan seragam (`icon-<nama>.svg`).
- **`Logo/` (16 file `.svg`):**
  - Logo resmi Kedota varian **Primary** (`Asset_Logo Kedota-Primary.svg`) dan **White** (`Asset_Logo_Kedota-White.svg`) untuk latar gelap/berwarna.
  - **`Logo Payment Gateway/` (14 file `.svg`):** BCA, BNI, BRI, Mandiri, Permata, GoPay, OVO, ShopeePay, QRIS, GPN, Visa, Mastercard, JCB, dan American Express.

---

## Panduan Singkat untuk Developer

1. **Mulai dari Alur & Layar:** Pahami alur navigasi dan *edge case* melalui [Flowchart](https://app.diagrams.net/#G1TdTRN7tcRktQh5J2eQGHJeeAYMXcDkop#%7B%22pageId%22%3A%22-D1mU8UUrhQGK240V8M6%22%7D), lalu periksa detail layout dan interaksi di [Figma](https://www.figma.com/design/OQOE4ikmAyDkwP4fzLjYLY/Kedota-Intern-Mobile-App?node-id=3-2&t=Bju5upSH3SIVulBN-1).
2. **Gunakan Design Token:** Hindari *hardcode* nilai warna, ukuran teks, jarak, atau radius—acu token yang tercatat di [`Design_Token.md`](./Design_Token.md).
3. **Font Utama:** Pastikan font **Open Sans** sudah terpasang di proyek (misalnya via `google_fonts` atau *bundled assets* di Flutter).
4. **Aset Vektor & Gambar:** Gunakan paket perender SVG (seperti `flutter_svg`) untuk folder `Icons/` dan `Logo/`, serta aset `.webp` dari folder `Assets/` untuk ilustrasi.
