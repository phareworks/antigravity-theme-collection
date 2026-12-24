<p align="center">
  <img src="assets/logo.svg" alt="Nihon Theme Pack Logo" width="96" height="96" />
</p>

<h1 align="center">Nihon — Japanese Theme Pack for Google Antigravity</h1>

<p align="center">
  Five handcrafted, WCAG AA-verified UI themes (4 Dark + 1 Light) paired with 15 pure CSS-animated SVG wallpapers for Home, Chat, and Reading Column surfaces.
</p>

---

## Included Themes

| Preset | Mode | Background | Primary | Scene & Animations |
| :--- | :--- | :--- | :--- | :--- |
| **Mount Fuji · Sakura** | Dark | `#0D0E18` | `#F29CB8` | Cratered full moon, flying cranes (*tsuru*), Mount Fuji, vermilion Torii, Kasuga stone lantern, 5-story Chureito pagoda, black pines, 5-petal notched Sakura blossoms, and 28 tumbling petals. |
| **Kyoto · Regen** | Dark | `#0B0F14` | `#F2A65A` | Yasaka pagoda in mist, receding Fushimi-Inari Torii alley, Machiya houses with *kōshi* lattices & *noren* curtains, swaying ribbed *chōchin* lanterns, puddle ripples, and 3-layer slanted rain. |
| **Mount Fuji · Morgenrot** | Light | `#FAF5EE` | `#B83B5E` | Hokusai Ukiyo-e woodblock look on warm *washi* paper: rising coral sun, *kasumi* cloud bands, *aizome*-indigo Mount Fuji, Kanagawa-inspired waves, Torii, flying cranes, and floating petals. |
| **Tokyo · Neon-Yokocho** | Dark | `#0A0914` | `#F26DA8` | Rainy Shinjuku alley with skyline & Tokyo Tower beacon, overhead power lines, flickering vertical neon signs, rising ramen steam, and colorful asphalt reflections. |
| **Arashiyama · Bambus & Koi** | Dark | `#08110E` | `#74D4A2` | Three-layer moonlit bamboo grove, curved vermilion *taiko-bashi* bridge, stone lantern, lotus pads, swimming Koi carp (Kohaku & Yamabuki), and 24 rising *hotaru* fireflies. |

---

## Wallpaper Previews

### Mount Fuji · Sakura (Dark)
![Mount Fuji Sakura](assets/fuji-sakura-home.svg)

### Kyoto · Regen (Dark)
![Kyoto Rain](assets/kyoto-rain-home.svg)

### Mount Fuji · Morgenrot (Light)
![Mount Fuji Morgenrot](assets/fuji-dawn-home.svg)

### Tokyo · Neon-Yokocho (Dark)
![Tokyo Neon-Yokocho](assets/tokyo-yokocho-home.svg)

### Arashiyama · Bambus & Koi (Dark)
![Arashiyama Bamboo & Koi](assets/arashiyama-koi-home.svg)

---

## Installation

### Option 1: Antigravity CLI (Recommended)

```bash
git clone https://github.com/phareworks/nihon-themes.git
agy plugin install ./nihon-themes
```

### Option 2: Manual Install

Copy the repository directory into your global Antigravity plugins folder:

```bash
git clone https://github.com/phareworks/nihon-themes.git ~/.gemini/config/plugins/nihon-themes
```

### Activate a Theme in Antigravity App

1. Open **Plugins > Installed > Nihon**.
2. Click **Apply** on any of the 5 theme cards under **Themes**.
3. Switch presets anytime or revert to `Default` under **Settings > Appearance > Preset**.

*(Requires Antigravity App `v2.42.0+`.)*

---

## Design & Technical Details

- **Pure CSS-animated SVGs** — zero JavaScript, zero external subresources, zero heavy `feGaussianBlur` filters (smooth radial-gradient halos only).
- **Accessibility first** — every palette and Prism syntax token passes WCAG AA contrast thresholds (`>= 4.5:1` for body and primary controls, `>= 3:1` for accents and comments).
- **Reduced motion** — all 15 wallpaper SVGs honor `@media (prefers-reduced-motion: reduce)`.
- **Legible chat surfaces** — `chat` wallpapers keep the center reading pane calm, while `chatColumn` adds a subtle translucent veil with non-distorting edge anchors.

---

## License

MIT License — Copyright (c) 2026 [PhareWorks](https://github.com/phareworks).
