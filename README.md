<p align="center">
  <img src="assets/logo.svg" alt="Nihon Theme Pack Logo" width="92" height="92" />
</p>

<h1 align="center">Nihon v4.0 — Painterly Japanese Theme Pack for Google Antigravity</h1>

<p align="center">
  <strong>13 museum-grade, WCAG AA-verified themes</strong>: 5 automatic Dark/Light day–night pairs + 3 solo dark moods, featuring <strong>1920×1080 painterly WebP Home wallpapers</strong> seamlessly blended into each palette and <strong>ultra-clean CSS-animated particle SVGs</strong> for Chat.
</p>

---

## 5 Automatic Day / Night Pairs

Shared preset labels automatically switch between **Night** and **Day** with your macOS / Antigravity appearance mode:

| Preset Label | Dark Scene (`#bg`) | Light Scene (`#bg`) |
| :--- | :--- | :--- |
| **Mount Fuji · Sakura** | Moonlit Mount Fuji, Lake Kawaguchiko, Torii, Chureito pagoda & sakura (`#0D0E18`) | Ukiyo-e woodblock *Morgenrot*, indigo Fuji & Kanagawa waves on *washi* (`#FAF5EE`) |
| **Kyoto · Schrein** | Rainy midnight Gion alley, Yasaka pagoda & glowing *chōchin* lanterns (`#0B0F14`) | Sunlit Fushimi-Inari vermilion Torii winding through misty cedars (`#F9F4EC`) |
| **Arashiyama · Bambus** | Moonlit emerald bamboo grove, arched vermilion bridge & fireflies (`#08110E`) | Luminous golden-morning bamboo grove & misty stone path (`#F4F7F3`) |
| **Tokyo · Yokocho** | Rainy midnight Shinjuku Omoide Yokocho alley & neon reflections (`#0A0914`) | 1986 **City Pop** (Hiroshi Nagai style): Tokyo Bay, Tokyo Tower, pool & palms (`#FAF4F8`) |
| **Momiji · Herbst** | Moonlit crimson maples overhanging a vermilion temple bridge (`#120B0B`) | Warm sunlit autumn maple canopy & reflective stream (`#FBF5EE`) |

## 3 Solo Dark Themes

| Preset Label | `#bg` | Primary | Mood |
| :--- | :--- | :--- | :--- |
| **Hokkaido · Onsen & Schnee** | `#0B1018` | `#8CC4F2` | Steaming outdoor *rotenburo* hot spring, snowy cedars & warm wood lantern |
| **Kintsugi · Sumi & Gold** | `#0B0B0D` | `#E6BE68` | Matte sumi-black ceramic lacquer repaired with shimmering 24k gold-leaf veins |
| **Miyajima · Floating Torii** | `#0C0F1A` | `#F0706E` | Iconic *ryōbu-torii* in the Seto Inland Sea at twilight with floating *tōrō nagashi* |

---

## Gallery

### Mount Fuji · Sakura (Dark / Light)
![Mount Fuji Sakura Dark](assets/fuji-sakura-home.webp)
![Mount Fuji Sakura Light](assets/fuji-sakura-light-home.webp)

### Kyoto · Schrein (Dark / Light)
![Kyoto Shrine Dark](assets/kyoto-shrine-home.webp)
![Kyoto Shrine Light](assets/kyoto-shrine-light-home.webp)

### Arashiyama · Bambus (Dark / Light)
![Arashiyama Bamboo Dark](assets/arashiyama-bamboo-home.webp)
![Arashiyama Bamboo Light](assets/arashiyama-bamboo-light-home.webp)

### Tokyo · Yokocho (Dark) & 1986 City Pop (Light)
![Tokyo Yokocho Dark](assets/tokyo-yokocho-home.webp)
![Tokyo City Pop Light](assets/tokyo-yokocho-light-home.webp)

### Momiji · Herbst (Dark / Light)
![Momiji Autumn Dark](assets/momiji-autumn-home.webp)
![Momiji Autumn Light](assets/momiji-autumn-light-home.webp)

### Hokkaido · Onsen & Schnee
![Hokkaido Onsen](assets/hokkaido-onsen-home.webp)

### Kintsugi · Sumi & Gold
![Kintsugi Gold](assets/kintsugi-gold-home.webp)

### Miyajima · Floating Torii
![Miyajima Floating Torii](assets/miyajima-torii-home.webp)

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

- **13 painterly 1920×1080 `.webp` wallpapers** (97–298 KB each) with smoothstep bottom blends matching each theme's exact background color.
- **Ultra-clean animated chat overlays** — zero distracting vector buildings in your reading pane; only subtle margin particles (sakura/momiji petals, fine rain, snow, fireflies, gold dust) honoring `@media (prefers-reduced-motion: reduce)`.
- **WCAG AA verified** — every UI & Prism syntax token across all 13 themes passes contrast thresholds (`>= 4.5:1` body/primary, `>= 3:1` accents/comments).
- **MIT License** — Copyright (c) 2026 [PhareWorks](https://github.com/phareworks).
