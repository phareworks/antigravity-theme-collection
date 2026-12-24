<h1 align="center">Antigravity Theme Collection</h1>

<p align="center">
  Curated, <strong>WCAG AA-verified</strong> UI theme packs for <strong>Google Antigravity</strong> — crafted with animated painterly WebP wallpapers, extra-HQ cubic-Bézier Vector SVGs, and clean distraction-free chat overlays.
</p>

---

## Theme Packs

| # | Pack | Folder | Themes | Modes | Highlights |
| :---: | :--- | :--- | :---: | :--- | :--- |
| **1** | [**Nihon**](plugins/nihon/README.md) (`v6.0.0`) | [`plugins/nihon/`](plugins/nihon/) | **22** | Dark &amp; Light | **13 animated painterly WebPs** (5 automatic day–night pairs + 3 solo dark moods) + **9 Extra-HQ Shin-Hanga, Ukiyo-e &amp; City Pop Vector SVGs** |

---

## Preview — Pack #1: Nihon

<p align="center">
  <img src="plugins/nihon/assets/fuji-sakura-vector-home.svg" alt="Mount Fuji Sakura Vector" width="32%" />
  <img src="plugins/nihon/assets/kyoto-rain-vector-home.svg" alt="Kyoto Rain Vector" width="32%" />
  <img src="plugins/nihon/assets/tokyo-citypop-vector-home.svg" alt="Tokyo City Pop Vector" width="32%" />
</p>
<p align="center">
  <img src="plugins/nihon/assets/fuji-ukiyoe-vector-home.svg" alt="Mount Fuji Ukiyo-e Vector" width="32%" />
  <img src="plugins/nihon/assets/arashiyama-bamboo-vector-home.svg" alt="Arashiyama Bamboo Vector" width="32%" />
  <img src="plugins/nihon/assets/tokyo-yokocho-vector-home.svg" alt="Tokyo Yokocho Vector" width="32%" />
</p>
<p align="center">
  <img src="plugins/nihon/assets/momiji-autumn-vector-home.svg" alt="Momiji Autumn Vector" width="32%" />
  <img src="plugins/nihon/assets/hokkaido-onsen-vector-home.svg" alt="Hokkaido Onsen Vector" width="32%" />
  <img src="plugins/nihon/assets/miyajima-torii-vector-home.svg" alt="Miyajima Floating Torii Vector" width="32%" />
</p>

See the full catalog (including all 13 animated painterly WebP wallpapers) in [`plugins/nihon/README.md`](plugins/nihon/README.md).

---

## Installation

### Option 1: Antigravity CLI (Recommended)

Clone the collection and install any pack individually by subfolder:

```bash
git clone https://github.com/phareworks/antigravity-theme-collection.git
agy plugin install /path/to/antigravity-theme-collection/plugins/nihon
```

### Option 2: Manual Install

```bash
git clone https://github.com/phareworks/antigravity-theme-collection.git
cp -R /path/to/antigravity-theme-collection/plugins/nihon ~/.gemini/config/plugins/nihon-themes
```

### Activate in Antigravity App

1. Open **Plugins &gt; Installed &gt; Nihon** and click **Apply** on any theme card.
2. Switch presets anytime under **Settings &gt; Appearance &gt; Preset**.

*(Requires Antigravity App `v2.42.0+` for animated `.webp` wallpapers.)*

---

## Repository Structure

Each theme pack lives as a self-contained Antigravity plugin under `plugins/<pack-name>/`, ready for future packs alongside **Nihon**:

```text
antigravity-theme-collection/
├── LICENSE
├── README.md
└── plugins/
    └── nihon/
        ├── plugin.json
        ├── README.md
        ├── assets/
        └── themes/
```

---

## License

**MIT License** — Copyright (c) 2026 [PhareWorks](https://github.com/phareworks).
