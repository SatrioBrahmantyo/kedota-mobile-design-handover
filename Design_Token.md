# Design Tokens & Variables (High Fidelity) — Kedota Physiotherapy

**Sumber:** [Figma — Kedota Intern Mobile App (High Fidelity Page `3:2`)](https://www.figma.com/design/OQOE4ikmAyDkwP4fzLjYLY/Document)

Dokumen ini mencakup **165 variabel lokal Hi-Fi** (tidak termasuk *Color Palette Lo-Fi* dan *Benchmark*), **51 Local Text Styles**, **4 Effect Styles**, serta properti *gradient* dan *shadow* tambahan yang diekstrak langsung dari layar High Fidelity.

### Ringkasan Koleksi Variabel (Hi-Fi)
| Nama Koleksi di Figma | Mode | Jumlah Variabel |
| :--- | :--- | ---: |
| `Color Pallete Hi-FI` | `Mode 1` | 45 |
| `Typography` | `Default` | 82 |
| `Space` | `Default` | 16 |
| `Radius` | `Default` | 11 |
| `Size` | `Default` | 11 |

---

## 1. Color Palette (Hi-Fi)
Sumber: Variable Collection **`Color Pallete Hi-FI`**.

### Primary Scale (Teal)
| Token di Figma | Hex | Flutter (`Color`) |
| :--- | :--- | :--- |
| `Primary Scale (Teal)/Primary 50` | `#F0FBFA` | `Color(0xFFF0FBFA)` |
| `Primary Scale (Teal)/Primary 100` | `#DCF4F1` | `Color(0xFFDCF4F1)` |
| `Primary Scale (Teal)/Primary 300` | `#4DC2B7` | `Color(0xFF4DC2B7)` |
| `Primary Scale (Teal)/Primary 500` *(Main)* | `#00A79D` | `Color(0xFF00A79D)` |
| `Primary Scale (Teal)/Primary 600` | `#00877E` | `Color(0xFF00877E)` |
| `Primary Scale (Teal)/Primary 700` | `#006560` | `Color(0xFF006560)` |

### Secondary (Navy / Slate Blue)
| Token di Figma | Hex | Flutter (`Color`) |
| :--- | :--- | :--- |
| `Secondary/Secondary 100` | `#E7EEF7` | `Color(0xFFE7EEF7)` |
| `Secondary/Secondary 500` | `#3D5A80` | `Color(0xFF3D5A80)` |
| `Secondary/Secondary 700` | `#28405C` | `Color(0xFF28405C)` |

### Accent (Peach)
| Token di Figma | Hex | Flutter (`Color`) |
| :--- | :--- | :--- |
| `Accent/Peach Light` | `#FFEEE3` | `Color(0xFFFFEEE3)` |
| `Accent/Peach` | `#FF9D6E` | `Color(0xFFFF9D6E)` |
| `Accent/Peach Dark` | `#E67A45` | `Color(0xFFE67A45)` |

### Background, Surface, Border & Text
| Token di Figma | Hex | Flutter (`Color`) |
| :--- | :--- | :--- |
| `Background & Surface/Background Primary` | `#F7F9F9` | `Color(0xFFF7F9F9)` |
| `Background & Surface/Surface Card` | `#FFFFFF` | `Color(0xFFFFFFFF)` |
| `Background & Surface/Surface Elevated` | `#FFFFFF` | `Color(0xFFFFFFFF)` |
| `Background & Surface/Border Divider` | `#E4E9E8` | `Color(0xFFE4E9E8)` |
| `Background & Surface/Text Primary` | `#16211F` | `Color(0xFF16211F)` |
| `Background & Surface/Text Secondary` | `#5C6767` | `Color(0xFF5C6767)` |
| `Background & Surface/Text Disable` | `#A2ACAB` | `Color(0xFFA2ACAB)` |

### Status Colors
Nama lengkap di Figma mengikuti pola `Status/<grup>/<peran>` (catatan: di Figma grup Success tertulis `Succes`).

| Status | `Base` | `Text` | `Background` |
| :--- | :--- | :--- | :--- |
| **Success** (`Succes`) | `#3FAE7A` | `#2A7A55` | `#E7F6EE` |
| **Error** | `#E5605B` | `#B23A35` | `#FCEBEA` |
| **Warning** | `#E8A33D` | `#93601A` | `#FDF3E1` |
| **Info** | `#4A90D9` | `#2E6CA8` | `#E9F2FB` |

### Membership Tiers
Gunakan alias semantik `Membership/…` pada implementasi UI. Token `Palette/Membership/…` menyimpan nilai dasarnya.

| Alias Semantik | Token Dasar | Hex | Flutter (`Color`) |
| :--- | :--- | :--- | :--- |
| `Membership/bronze/depth` | `Palette/Membership/bronze/deep` | `#3E1F07` | `Color(0xFF3E1F07)` |
| `Membership/bronze/base` | `Palette/Membership/bronze/base` | `#CD7F32` | `Color(0xFFCD7F32)` |
| `Membership/bronze/surface` | `Palette/Membership/bronze/pale` | `#FFF7ED` | `Color(0xFFFFF7ED)` |
| `Membership/silver/base` | `Palette/Membership/silver/deep` | `#334155` | `Color(0xFF334155)` |
| `Membership/silver/highlight` | `Palette/Membership/silver/light` | `#CBD5E1` | `Color(0xFFCBD5E1)` |
| `Membership/gold/base` | `Palette/Membership/gold/base` | `#FBBF24` | `Color(0xFFFBBF24)` |
| `Membership/gold/highlight` | `Palette/Membership/gold/light` | `#FEF08A` | `Color(0xFFFEF08A)` |

### Gradients Tambahan (Hardcoded di Screen Hi-Fi)
| Penggunaan | Tipe | Stops |
| :--- | :--- | :--- |
| Brand Teal Soft | Linear | `#00A79D` (0%) → `#F0FBFA` (100%) |
| Teal Card Subtle | Linear | `#F0FBFA` (40%) → `#DCF4F1` (100%) |
| Reward Tier — Bronze | Linear | `#FFF7ED` (0%) → `#CD7F32` (100%) |
| Reward Tier — Silver/Platinum | Linear | `#F8FAFC` (0%) → `#B0BEC5` (100%) |
| Reward Tier — Gold | Linear | `#FFFBEB` (0%) → `#FEF08A` (100%) |

---

## 2. Typography
Sumber: Variable Collection **`Typography`** (82 tokens) & **Local Text Styles** (51 styles).

### Font Family
| Token | Font Family | Catatan |
| :--- | :--- | :--- |
| `Family/primary` | **`Open Sans`** | Satu-satunya font yang digunakan pada seluruh UI (Heading, Body, Label, Caption). |

### Font Weights
| Token | Weight | Flutter (`FontWeight`) |
| :--- | ---: | :--- |
| `Weights/Thin` | `100` | `FontWeight.w100` |
| `Weights/ExtraLight` | `200` | `FontWeight.w200` |
| `Weights/Light` | `300` | `FontWeight.w300` |
| `Weights/Regular` | `400` | `FontWeight.w400` |
| `Weights/Medium` | `500` | `FontWeight.w500` |
| `Weights/SemiBold` | `600` | `FontWeight.w600` |
| `Weights/Bold` | `700` | `FontWeight.w700` |
| `Weights/ExtraBold` | `800` | `FontWeight.w800` |
| `Weights/Black` | `900` | `FontWeight.w900` |

### Type Scale
> [!NOTE]
> Di Local Text Styles Figma, varian bernama `Medium` pada `Open Sans` ter-map ke style `SemiBold` (`w600`). Saat implementasi di Flutter, gunakan `w500` untuk `Medium` dan `w600` untuk `SemiBold` sesuai kebutuhan visual.

| Category | Prefiks Token | Font Size | Line Height | Height Ratio (Flutter) | Letter Spacing | Varian Text Style di Figma |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| **Title** | `Title/Title-1` | `72px` | `88px` | `1.22` | `-0.8px` | Regular, Medium, Bold |
| **Title** | `Title/Title-2` | `64px` | `76px` | `1.19` | `-0.8px` | Regular, Medium, Bold |
| **Title** | `Title/Title-3` | `56px` | `68px` | `1.21` | `-0.6px` | Regular, Medium, Bold |
| **Heading** | `Heading/H1` | `56px` | `68px` | `1.21` | `-0.5px` | Medium, Semi Bold, Bold |
| **Heading** | `Heading/H2` | `48px` | `58px` | `1.21` | `-0.4px` | Medium, Semi Bold, Bold |
| **Heading** | `Heading/H3` | `40px` | `48px` | `1.20` | `-0.3px` | Medium, Semi Bold, Bold |
| **Heading** | `Heading/H4` | `32px` | `38px` | `1.19` | `-0.2px` | Medium, Semi Bold, Bold |
| **Heading** | `Heading/H5` | `24px` | `30px` | `1.25` | `-0.15px` | Medium, Semi Bold, Bold |
| **Heading** | `Heading/H6` | `20px` | `24px` | `1.20` | `0px` | Medium, Semi Bold, Bold |
| **Label** | `Label/Label-1` | `16px` | `22px` | `1.38` | `-0.18px` | Regular, Medium, Semi Bold, Bold |
| **Label** | `Label/Label-2` | `14px` | `20px` | `1.43` | `-0.16px` | Regular, Medium, Semi Bold, Bold |
| **Label** | `Label/Label-3` | `12px` | `16px` | `1.33` | `-0.12px` | Regular, Medium, Semi Bold, Bold |
| **Body** | `Body/Body-1` | `18px` | `28px` | `1.56` | `0px` | Regular, Medium |
| **Body** | `Body/Body-2` | `16px` | `24px` | `1.50` | `0px` | Regular, Medium |
| **Body** | `Body/Body-3` | `14px` | `20px` | `1.43` | `0px` | Regular, Medium |
| **Body** | `Body/Body-4` | `12px` | `16px` | `1.33` | `0px` | Regular, Medium |
| **Caption** | `Caption/Caption-1` | `10px` | `12px` | `1.20` | `0px` | Medium, Semi Bold |
| **Caption** | `Caption/Caption-2` | `9px` | `10px` | `1.11` | `0px` | Medium, Semi Bold |

---

## 3. Spacing (`Space`)
Sumber: Variable Collection **`Space`** (16 tokens).

| Token | Value | Penggunaan Umum di Hi-Fi |
| :--- | ---: | :--- |
| `zero` | `0px` | Reset gap / padding |
| `px` | `1px` | Hairline divider / border |
| `xxs` | `2px` | Micro gap |
| `xs2` | `4px` | Gap ikon–teks kecil / badge |
| `xs` | `8px` | Gap standar antar elemen rapat *(paling sering dipakai)* |
| `10` | `10px` | Gap menengah khusus antar komponen |
| `sm` | `12px` | Padding card / gap antar item list |
| `base` | `16px` | Margin horizontal layar & padding container utama |
| `md` | `20px` | Jarak antar sub-section |
| `lg` | `24px` | Jarak antar section |
| `xl` | `28px` | Jarak besar |
| `xl2` | `32px` | Jarak header / hero |
| `xl3` | `40px` | Jarak blok besar |
| `xl4` | `48px` | Jarak section ekstra |
| `xl5` | `60px` | Bottom safe spacing |
| `xl6` | `72px` | Spacer ekstra besar |

---

## 4. Sizing (`Size`)
Sumber: Variable Collection **`Size`** (11 tokens — ukuran ikon, avatar, elemen kecil).

| Token | Value |
| :--- | ---: |
| `zero` | `0px` |
| `xxs` | `2px` |
| `xs` | `4px` |
| `sm` | `8px` |
| `base` | `12px` |
| `lg` | `16px` |
| `xl` | `20px` |
| `2xl` | `24px` |
| `3xl` | `32px` |
| `4xl` | `40px` |
| `5xl` | `48px` |

---

## 5. Border Radius (`Radius`)
Sumber: Variable Collection **`Radius`** (11 tokens).

| Token | Value | Penggunaan Umum di Hi-Fi |
| :--- | ---: | :--- |
| `none` | `0px` | Tanpa sudut melengkung |
| `sm` | `2px` | Progress bar / elemen mikro |
| `md` | `4px` | Tag / checkbox kecil |
| `lg` | `8px` | Input field, tombol sekunder, bubble chat (`8/8/8/0` & `8/8/0/8`) |
| `xl` | `12px` | Card utama, tombol primer, modal kecil *(paling sering dipakai)* |
| `2xl` | `16px` | Card besar / banner |
| `3xl` | `24px` | Bottom sheet (`24/24/0/0`) |
| `4xl` | `32px` | Bottom sheet besar / container hero (`32/32/0/0`) |
| `5xl` | `48px` | Container melengkung ekstra |
| `pill-99` | `99px` | Komponen berbentuk kapsul/pill |
| `full` | `999px` | Pill button, badge status, avatar lingkaran |

---

## 6. Elevation & Shadows

### Effect Styles Resmi di Figma
Keempat style menggunakan **Drop Shadow** dengan blend mode **Normal**.

| Effect Style | Offset (X, Y) | Blur | Spread | Color | Opasitas | Penggunaan Umum |
| :--- | :--- | ---: | ---: | :--- | ---: | :--- |
| `Elevation/Subtle` | `0.2, 4` | `8px` | `0px` | `#000000` | `4%` | Card elevasi tipis |
| `Elevation/Standard` | `0.2, 4` | `8px` | `0px` | `#000000` | `6%` | Card utama, tombol melayang |
| `Elevation/Strong` | `0.2, 4` | `8px` | `0px` | `#000000` | `12%` | Elemen menonjol / floating action |
| `Elevation/Sheet` | `0.2, -4` | `16px` | `0px` | `#000000` | `6%` | Bottom Navigation Bar & Sticky Footer |

### Hardcoded Shadows Tambahan (Belum Terdaftar sebagai Effect Style)
| Nama Rekomendasi | Tipe | Offset (X, Y) | Blur | Spread | Color | Opasitas | Penggunaan |
| :--- | :--- | :--- | ---: | ---: | :--- | ---: | :--- |
| `shadowModal` | Drop Shadow | `0, 6.5` | `20px` | `0px` | `#000000` | `13%` | Dialog / Popup / Dropdown |
| `shadowInset` | Inner Shadow | `0, 2` | `8px` | `0px` | `#000000` | `6%` | Input / container cekung |

---

## 7. Referensi Cepat Implementasi Flutter (`app_tokens.dart`)

```dart
import 'package:flutter/material.dart';

abstract class AppColors {
  // Primary (Teal)
  static const primary50 = Color(0xFFF0FBFA);
  static const primary100 = Color(0xFFDCF4F1);
  static const primary300 = Color(0xFF4DC2B7);
  static const primary500 = Color(0xFF00A79D);
  static const primary600 = Color(0xFF00877E);
  static const primary700 = Color(0xFF006560);

  // Secondary
  static const secondary100 = Color(0xFFE7EEF7);
  static const secondary500 = Color(0xFF3D5A80);
  static const secondary700 = Color(0xFF28405C);

  // Accent (Peach)
  static const accentPeachLight = Color(0xFFFFEEE3);
  static const accentPeach = Color(0xFFFF9D6E);
  static const accentPeachDark = Color(0xFFE67A45);

  // Surface & Neutral
  static const bgPrimary = Color(0xFFF7F9F9);
  static const surfaceCard = Color(0xFFFFFFFF);
  static const surfaceElevated = Color(0xFFFFFFFF);
  static const borderDivider = Color(0xFFE4E9E8);
  static const textPrimary = Color(0xFF16211F);
  static const textSecondary = Color(0xFF5C6767);
  static const textDisable = Color(0xFFA2ACAB);

  // Status
  static const successBase = Color(0xFF3FAE7A);
  static const successText = Color(0xFF2A7A55);
  static const successBg = Color(0xFFE7F6EE);

  static const errorBase = Color(0xFFE5605B);
  static const errorText = Color(0xFFB23A35);
  static const errorBg = Color(0xFFFCEBEA);

  static const warningBase = Color(0xFFE8A33D);
  static const warningText = Color(0xFF93601A);
  static const warningBg = Color(0xFFFDF3E1);

  static const infoBase = Color(0xFF4A90D9);
  static const infoText = Color(0xFF2E6CA8);
  static const infoBg = Color(0xFFE9F2FB);

  // Membership Tiers
  static const membershipBronzeDepth = Color(0xFF3E1F07);
  static const membershipBronzeBase = Color(0xFFCD7F32);
  static const membershipBronzeSurface = Color(0xFFFFF7ED);

  static const membershipSilverBase = Color(0xFF334155);
  static const membershipSilverHighlight = Color(0xFFCBD5E1);

  static const membershipGoldBase = Color(0xFFFBBF24);
  static const membershipGoldHighlight = Color(0xFFFEF08A);
}

abstract class AppSpace {
  static const double zero = 0;
  static const double px = 1;
  static const double xxs = 2;
  static const double xs2 = 4;
  static const double xs = 8;
  static const double s10 = 10;
  static const double sm = 12;
  static const double base = 16;
  static const double md = 20;
  static const double lg = 24;
  static const double xl = 28;
  static const double xl2 = 32;
  static const double xl3 = 40;
  static const double xl4 = 48;
  static const double xl5 = 60;
  static const double xl6 = 72;
}

abstract class AppRadius {
  static const double none = 0;
  static const double sm = 2;
  static const double md = 4;
  static const double lg = 8;
  static const double xl = 12;
  static const double xxl = 16;
  static const double xxxl = 24;
  static const double xxxxl = 32;
  static const double xxxxxl = 48;
  static const double pill99 = 99;
  static const double full = 999;
}

abstract class AppShadows {
  static const subtle = BoxShadow(
    color: Color(0x0A000000), // 4%
    offset: Offset(0.2, 4),
    blurRadius: 8,
    spreadRadius: 0,
  );

  static const standard = BoxShadow(
    color: Color(0x0F000000), // 6%
    offset: Offset(0.2, 4),
    blurRadius: 8,
    spreadRadius: 0,
  );

  static const strong = BoxShadow(
    color: Color(0x1F000000), // 12%
    offset: Offset(0.2, 4),
    blurRadius: 8,
    spreadRadius: 0,
  );

  static const sheet = BoxShadow(
    color: Color(0x0F000000), // 6%
    offset: Offset(0.2, -4),
    blurRadius: 16,
    spreadRadius: 0,
  );

  static const modal = BoxShadow(
    color: Color(0x21000000), // 13%
    offset: Offset(0, 6.5),
    blurRadius: 20,
    spreadRadius: 0,
  );
}