# Kedota Physiotherapy: Mobile App Design Handover

Design handover package for the **Kedota Physiotherapy** mobile application. It brings together the exported UX flowcharts, High-Fidelity design tokens, UI icons, illustrations, brand logos, and payment gateway logos, along with direct links to the live Figma and diagrams.net files.

This guide explains what each folder contains, how the design system maps to code (with Flutter as the primary target), and which quirks to watch out for during implementation.

## Contents

1. [What is in this repository](#1-what-is-in-this-repository)
2. [External design sources](#2-external-design-sources)
3. [UX flowcharts](#3-ux-flowcharts)
4. [Design tokens and theme setup](#4-design-tokens-and-theme-setup)
5. [Visual assets, icons, and logos](#5-visual-assets-icons-and-logos)
6. [Flutter integration guide](#6-flutter-integration-guide)
7. [Pre-implementation checklist](#7-pre-implementation-checklist)
8. [Known caveats and naming notes](#8-known-caveats-and-naming-notes)

---

## 1. What is in this repository

The repository is organized into four asset directories and one design-token specification document.

| # | Path | Format | Count | Purpose |
| :--- | :--- | :--- | ---: | :--- |
| 1 | [`Design_Token.md`](./Design_Token.md) | Markdown | 1 file | Full High-Fidelity token reference (colors, typography, spacing, sizing, radius, elevation) and starter Flutter `app_tokens.dart` classes |
| 2 | [`Flowchart App/SVG/`](./Flowchart%20App/SVG) | `.drawio.svg` | 4 files | Rendered UX user-flow diagrams for quick visual inspection without opening diagrams.net |
| 3 | [`Flowchart App/XML/`](./Flowchart%20App/XML) | `.drawio.xml` | 4 files | Editable source files for diagrams.net (draw.io) matching the four SVG exports |
| 4 | [`Assets/`](./Assets) | `.webp` | 4 files | Raster illustrations for onboarding screens and poor-network error states |
| 5 | [`Icons/`](./Icons) | `.svg` | 73 files | Vector UI icons covering navigation, auth, booking, chat, membership, analytics, and system actions |
| 6 | [`Logo/`](./Logo) | `.svg` | 16 files | Official Kedota brand logos (2 variants) and payment gateway logos in [`Logo Payment Gateway/`](./Logo/Logo%20Payment%20Gateway) (14 methods) |

> **Note:** `Design_Token.md` is written in Indonesian and quotes Figma variable/collection names verbatim so developers can match them 1:1 in Figma Dev Mode.

---

## 2. External design sources

The live links below are the primary sources of truth for layout measurements, component states, and end-to-end navigation logic.

| Source | Tool | Link | What to check here |
| :--- | :--- | :--- | :--- |
| **High-Fidelity UI Design** | Figma | [Kedota Intern Mobile App (Node `3-2`)](https://www.figma.com/design/OQOE4ikmAyDkwP4fzLjYLY/Kedota-Intern-Mobile-App?node-id=3-2&t=Bju5upSH3SIVulBN-1) | Screen layouts, component variants, interactive states, spacing, and Dev Mode inspection |
| **Interactive UX Flowchart** | diagrams.net | [Kedota App UX Flows](https://app.diagrams.net/#G1TdTRN7tcRktQh5J2eQGHJeeAYMXcDkop#%7B%22pageId%22%3A%22-D1mU8UUrhQGK240V8M6%22%7D) | Complete screen-to-screen navigation, decision branches, and edge cases across all app modules |

If a local snapshot in this repository differs from the live Figma or diagrams.net file, treat the live link as authoritative and confirm with the design team before updating exported assets.

---

## 3. UX flowcharts

The application flows are divided into four modules. Each module is available online via the [diagrams.net link](https://app.diagrams.net/#G1TdTRN7tcRktQh5J2eQGHJeeAYMXcDkop#%7B%22pageId%22%3A%22-D1mU8UUrhQGK240V8M6%22%7D) and archived locally in both `.drawio.svg` (read-only preview) and `.drawio.xml` (editable source).

| Module | Local SVG preview | Local XML source | Scope covered |
| :--- | :--- | :--- | :--- |
| **Onboarding & Auth** | `UX_Flows_Kedota-Welcome Page, SIgn In_Up, Forgot PIN.drawio.svg` | `UX_Flows Kedota-Welcome Page, SIgn In_Up, Forgot PIN.drawio.xml` | Welcome/onboarding screens, Sign In, Sign Up, PIN setup, and Forgot PIN recovery |
| **Home & Appointment** | `UX_Flows_Kedota-Home, Appointment.drawio.svg` | `UX_Flows_Kedota-Home, Appointment.drawio.xml` | Home dashboard, physiotherapy booking flow, schedule management, and appointment details |
| **Membership & Reward** | `UX_Flows_Kedota-Membership & Reward.drawio.svg` | `UX_Flows_Kedota-Membership & Reward.drawio.xml` | Membership tiers (Bronze, Silver, Gold), points tracking, and reward redemption |
| **Profile** | `UX_Flows_Kedota-Profile.drawio.svg` | `UX_Flows_Kedota-Profile.drawio.xml` | User profile management, account settings, notifications, and logout |

### Opening local XML files

1. Go to [app.diagrams.net](https://app.diagrams.net/).
2. Choose **Open Existing Diagram** (or drag and drop any `.drawio.xml` file from `Flowchart App/XML/`).
3. Inspect or edit flows without affecting the shared live board.

---

## 4. Design tokens and theme setup

All High-Fidelity variables, styles, and hardcoded screen effects are documented in [`Design_Token.md`](./Design_Token.md). Low-Fidelity and benchmark collections from Figma are intentionally excluded.

### 4.1 Token inventory

| Figma collection / category | Mode | Count | Summary |
| :--- | :--- | ---: | :--- |
| `Color Pallete Hi-FI` | `Mode 1` | 45 variables | Primary Teal (`#00A79D`), Secondary Navy (`#3D5A80`), Peach Accent (`#FF9D6E`), Surface/Neutral, Status (Success/Error/Warning/Info), Membership tiers |
| `Typography` | `Default` | 82 variables | Single font family (`Open Sans`), weights `100`–`900`, type scale from `Title-1` (`72px`) down to `Caption-2` (`9px`) |
| `Space` | `Default` | 16 variables | Spacing scale from `zero` (`0px`) to `xl6` (`72px`); `xs` (`8px`) and `base` (`16px`) are the main layout rhythm |
| `Radius` | `Default` | 11 variables | Corner radii from `none` (`0px`) to `full` (`999px`); `xl` (`12px`) for primary cards/buttons, `3xl`/`4xl` (`24px`/`32px`) for bottom sheets |
| `Size` | `Default` | 11 variables | Element/icon sizing tokens from `zero` (`0px`) to `5xl` (`48px`) |
| Local Text Styles | — | 51 styles | Pre-composed `Title`, `Heading`, `Label`, `Body`, and `Caption` text styles |
| Effect Styles | — | 4 styles | `Elevation/Subtle` (4%), `Standard` (6%), `Strong` (12%), and `Sheet` (top shadow for bottom nav/sticky footers) |

### 4.2 Additional screen-level styles

Some Hi-Fi screens use gradients and shadows that are not registered as Figma variables or Effect Styles. They are documented in [`Design_Token.md`](./Design_Token.md) so they can be defined in code from the start:

- **Gradients (5 linear):** Brand Teal Soft (`#00A79D` → `#F0FBFA`), Teal Card Subtle (`#F0FBFA` → `#DCF4F1`), and Reward Tier cards for Bronze, Silver/Platinum, and Gold.
- **Shadows (2):** `shadowModal` (drop shadow `0, 6.5`, blur `20px`, 13% black) for dialogs/dropdowns, and `shadowInset` (inner shadow `0, 2`, blur `8px`, 6% black) for recessed inputs/containers.

---

## 5. Visual assets, icons, and logos

### 5.1 Illustrations (`Assets/`)

Exported in `.webp` for smaller bundle size while preserving crisp edges on high-DPI mobile screens.

| File | Usage |
| :--- | :--- |
| `Asset_On_Boarding_1.webp` | Onboarding slide 1 |
| `Asset_On_Boarding_2.webp` | Onboarding slide 2 |
| `Asset_On_Boarding_3.webp` | Onboarding slide 3 |
| `poor_network_illustration.webp` | Offline / poor internet connection empty state |

### 5.2 UI icons (`Icons/`)

Contains **73 vector `.svg` files** following a consistent `icon-<name>.svg` kebab-case naming pattern.

| Functional group | Example files |
| :--- | :--- |
| **Navigation & chrome** | `icon-home-filled.svg`, `icon-arrow-left.svg`, `icon-arrow-right.svg`, `icon-chevron-down.svg`, `icon-chevron-right.svg`, `icon-close-baseline.svg`, `icon-close-round.svg` |
| **Auth & security** | `icon-google-sign-in.svg`, `icon-apple-sign-in.svg`, `icon-lock.svg`, `icon-lock-person.svg`, `icon-https.svg`, `icon-backspace.svg`, `icon-log-out.svg` |
| **Appointment & clinical** | `icon-calendar-month.svg`, `icon-edit-calendar.svg`, `icon-event-busy.svg`, `icon-access-time.svg`, `icon-medical-information.svg`, `icon-fitness-center.svg`, `icon-sports-gymnastics.svg`, `icon-assignment.svg`, `icon-assignment-turned-in.svg` |
| **Chat & notifications** | `icon-chat.svg`, `icon-chat-circle.svg`, `icon-send.svg`, `icon-done-all.svg`, `icon-support-agent.svg`, `icon-notifications.svg`, `icon-notifications-active.svg`, `icon-notifications-none.svg`, `icon-circle-notifications.svg` |
| **Membership, promo & payment** | `icon-workspace-premium.svg`, `icon-crown-outline.svg`, `icon-card-giftcard.svg`, `icon-discount-bxs.svg`, `icon-discount-outline.svg`, `icon-local-offer.svg`, `icon-payment.svg`, `icon-receipt-long.svg`, `icon-star.svg` |
| **Progress & metrics** | `icon-chart-bar.svg`, `icon-query-stats.svg`, `icon-trending-up.svg`, `icon-trending-down.svg`, `icon-speed.svg`, `icon-bullseye.svg`, `icon-straighten.svg` |
| **Profile, location & utilities** | `icon-account-circle.svg`, `icon-person-outline.svg`, `icon-people-outline.svg`, `icon-location-on.svg`, `icon-my-location.svg`, `icon-camera-alt.svg`, `icon-content-copy.svg`, `icon-download.svg`, `icon-file-upload.svg`, `icon-translate.svg`, `icon-wifi-rounded.svg` |

### 5.3 Brand and payment gateway logos (`Logo/`)

- **Kedota Brand Logos (`Logo/`):**
  - `Asset_Logo Kedota-Primary.svg` — Primary full-color logo for light surfaces (`#FFFFFF`, `#F7F9F9`).
  - `Asset_Logo_Kedota-White.svg` — Monochrome white logo for dark or brand-teal backgrounds (`#00A79D`).
- **Payment Gateway Logos (`Logo/Logo Payment Gateway/`, 14 files):**

| Category | Included logos (`.svg`) |
| :--- | :--- |
| **Virtual Account / Bank Transfer** | `logo-bca.svg`, `logo-bni.svg`, `logo-bri.svg`, `logo-mandiri.svg`, `logo-permata.svg` |
| **E-Wallet & QR** | `logo-gopay.svg`, `logo-ovo.svg`, `logo-shopeepay.svg`, `logo-qris.svg` |
| **Card Networks** | `logo-visa.svg`, `logo-mastercard.svg`, `logo-jcb.svg`, `logo-american-express.svg`, `logo-gpn.svg` |

---

## 6. Flutter integration guide

The token definitions in [`Design_Token.md`](./Design_Token.md) include a ready-to-use Dart snippet (`AppColors`, `AppSpace`, `AppRadius`, `AppShadows`). Recommended setup steps:

1. **Copy tokens into your theme layer:** Place the `app_tokens.dart` classes from Section 7 of [`Design_Token.md`](./Design_Token.md) into your app's `core/theme/` directory and wire them into `ThemeData`.
2. **Load `Open Sans`:** Add `google_fonts` (or bundle `Open Sans` static/variable `.ttf` files under `assets/fonts/`) and set it as the default `fontFamily`.
3. **Render SVGs:** Install `flutter_svg` for all assets in `Icons/` and `Logo/`. Tint single-color icons dynamically using `ColorFilter.mode(color, BlendMode.srcIn)` rather than duplicating SVG files per state.
4. **Register asset paths:** Normalize folder and file names (see [Section 8](#8-known-caveats-and-naming-notes)) before registering directories in `pubspec.yaml`:

```yaml
flutter:
  assets:
    - assets/illustrations/
    - assets/icons/
    - assets/logos/
    - assets/logos/payment_gateway/
```

---

## 7. Pre-implementation checklist

Before starting sprint development on a screen or feature:

- [ ] Reviewed the relevant module in the [UX Flowchart](https://app.diagrams.net/#G1TdTRN7tcRktQh5J2eQGHJeeAYMXcDkop#%7B%22pageId%22%3A%22-D1mU8UUrhQGK240V8M6%22%7D) for empty states, error branches, and navigation returns.
- [ ] Inspected the corresponding High-Fidelity frame in [Figma](https://www.figma.com/design/OQOE4ikmAyDkwP4fzLjYLY/Kedota-Intern-Mobile-App?node-id=3-2&t=Bju5upSH3SIVulBN-1) for spacing, corner radii, and component states.
- [ ] Configured `AppColors`, `AppSpace`, `AppRadius`, and `AppShadows` from [`Design_Token.md`](./Design_Token.md) instead of hardcoding hex values or pixel offsets.
- [ ] Verified `Open Sans` weights and line-height ratios against the Type Scale table.
- [ ] Checked that payment logos and brand logos use the correct surface contrast (Primary vs. White logo).

---

## 8. Known caveats and naming notes

Keep the following details in mind when importing assets or reading Figma tokens:

1. **Spaces and mixed separators in a few filenames:**
   - `Logo/Asset_Logo Kedota-Primary.svg` contains a space, while `Logo/Asset_Logo_Kedota-White.svg` uses an underscore.
   - `Flowchart App/XML/UX_Flows Kedota-Welcome Page, SIgn In_Up, Forgot PIN.drawio.xml` has a space after `UX_Flows` and `SIgn` capitalization (matching the original draw.io export).
   - Rename copied assets to lowercase `snake_case` or `kebab-case` inside the mobile app repo to avoid asset-bundling issues across platforms.
2. **Original spelling in Figma variables:**
   - The Hi-Fi color collection is named `Color Pallete Hi-FI` and the success status group is named `Status/Succes/...` in Figma. Use standard spelling (`successBase`, `successText`, `successBg`) in application code as shown in `app_tokens.dart`.
3. **Open Sans `Medium` weight mapping in Figma:**
   - In Figma's Local Text Styles, styles labeled `Medium` on `Open Sans` map to `SemiBold` (`w600`). When implementing in Flutter, check visually whether `FontWeight.w500` or `FontWeight.w600` best matches the target screen.
4. **Hardcoded gradients and shadows:**
   - The five brand/tier gradients and two extra shadows (`shadowModal`, `shadowInset`) are not bound to Figma styles. Refer directly to Sections 1 and 6 of [`Design_Token.md`](./Design_Token.md) when building cards, modals, and membership tier banners.
5. **Multi-color icons:**
   - Social sign-in icons (`icon-google-sign-in.svg`, `icon-apple-sign-in.svg`) and all payment gateway logos contain brand colors—do **not** apply a monochrome `ColorFilter` to them.
