<p align="center">
  <img src="assets/logo.svg" alt="Nihon Theme Pack Logo" width="96" height="96" />
</p>

<h1 align="center">Nihon v3.0 — Japanese Theme Pack for Google Antigravity</h1>

<p align="center">
  <strong>14 WCAG AA-verified themes</strong>: 5 automatic Dark/Light day–night pairs, 3 solo dark moods, and a side-by-side <strong>Pure SVG vs. Painterly WebP</strong> comparison for Mount Fuji &amp; Sakura.
</p>

---

## 5 Automatic Day / Night Pairs

Shared preset labels automatically follow your macOS / Antigravity **Dark / Light** appearance mode:

| Preset Label | Dark Scene (`#bg`) | Light Scene (`#bg`) |
| :--- | :--- | :--- |
| **Mount Fuji · Sakura** | Moonlit Fuji, flying cranes, 5-petal Sakura, Torii, Chureito pagoda & drifting *tōrō nagashi* lanterns (`#0D0E18`) | Hokusai Ukiyo-e *Morgenrot*, *aizome*-indigo Fuji & Kanagawa waves on warm *washi* (`#FAF5EE`) |
| **Kyoto · Schrein** | Yasaka pagoda, Fushimi-Inari alley, *chōchin* lanterns, puddle ripples & 3-layer rain (`#0B0F14`) | Golden morning mist filtering through vermilion Fushimi-Inari Torii & cedars (`#F9F4EC`) |
| **Arashiyama · Bambus** | Three-layer moonlit bamboo grove, *taiko-bashi* bridge, swimming Koi & fireflies (`#08110E`) | Sunlit emerald bamboo forest with diagonal sunbeams (`#F4F7F3`) |
| **Tokyo · Yokocho** | Rainy Shinjuku alley, Tokyo Tower beacon, vertical neon signs & ramen steam (`#0A0914`) | 1986 **City Pop** (Hiroshi Nagai style): pastel sky, Tokyo Bay, palm silhouettes & retro clouds (`#FAF4F8`) |
| **Momiji · Herbst** | Moonlit autumn maple leaves (*momiji*) drifting over a vermilion temple bridge (`#120B0B`) | Warm sunlit autumn maple foliage & golden mist (`#FBF5EE`) |

## 3 Solo Dark Themes

| Preset Label | `#bg` | Primary | Mood |
| :--- | :--- | :--- | :--- |
| **Hokkaido · Onsen & Schnee** | `#0B1018` | `#8CC4F2` | Steaming *rotenburo* hot spring, snowy cedars, stone lanterns & 42 falling snowflakes |
| **Kintsugi · Sumi & Gold** | `#0B0B0D` | `#E6BE68` | Minimalist sumi-ink black with subtly pulsing golden lacquer seams & fine gold dust |
| **Miyajima · Floating Torii** | `#0C0F1A` | `#F0706E` | Iconic *ryōbu-torii* in the Seto Inland Sea at dusk with drifting *tōrō nagashi* lanterns |

## 3A vs 3B Comparison (Mount Fuji · Sakura)

| Variant | Home Surface | Chat Surface |
| :--- | :--- | :--- |
| **`Mount Fuji · Sakura`** (3A) | Pure animated vector SVG (`39 KB`, crisp on any DPI, drifting water lanterns & petals) | Animated SVG Sakura margins |
| **`Mount Fuji · Sakura (Painterly)`** (3B) | Lush 1920×1080 painterly WebP artwork (`131 KB`, blended into `#0D0E18`) | Animated SVG Sakura margins |

---

## Previews

### Mount Fuji · Sakura — Painterly WebP (3B) vs. Pure Animated SVG (3A)
![Mount Fuji Sakura Painterly](assets/fuji-sakura-painterly-home.webp)
![Mount Fuji Sakura SVG](assets/fuji-sakura-home.svg)

### Momiji · Herbst (Dark / Light)
![Momiji Dark](assets/momiji-dark-home.svg)
![Momiji Light](assets/momiji-light-home.svg)

### Hokkaido · Onsen & Schnee
![Hokkaido Onsen](assets/hokkaido-onsen-home.svg)

### Kintsugi · Sumi & Gold
![Kintsugi Gold](assets/kintsugi-gold-home.svg)

### Miyajima · Floating Torii
![Miyajima Floating Torii](assets/miyajima-torii-home.svg)

### Tokyo · City Pop (Light) & Neon-Yokocho (Dark)
![Tokyo City Pop](assets/tokyo-citypop-light-home.svg)
![Tokyo Neon-Yokocho](assets/tokyo-yokocho-home.svg)

---

## Installation

### Option 1: Antigravity CLI (Recommended)

```bash
git clone https://github.com/phareworks/nihon-themes.git
agy plugin install ./nihon-themes
```

### Option 2: Manual Install

```bash
git clone https://github.com/phareworks/nihon-themes.git ~/.gemini/config/plugins/nihon-themes
```

### Activate in Antigravity App

1. Open **Plugins > Installed > Nihon** and click **Apply** on any theme card.
2. Switch presets anytime under **Settings > Appearance > Preset**.

*(Requires Antigravity App `v2.42.0+`.)*

---

## Technical Highlights

- **40 pure CSS-animated SVGs** + **1 optimized painterly WebP** — zero JavaScript, zero `feGaussianBlur` filters, full `@media (prefers-reduced-motion: reduce)` support.
- **WCAG AA verified** — every UI & Prism syntax token across all 14 themes passes contrast requirements (`>= 4.5:1` body/primary, `>= 3:1` accents/comments).
- **MIT License** — Copyright (c) 2026 [PhareWorks](https://github.com/phareworks).
