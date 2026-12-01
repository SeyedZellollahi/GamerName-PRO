
<div align="center">

<img src="assets/banner.svg" alt="GamerName Pro — Blazing-fast Unicode gamer name generator" width="100%" />

<br/>

[![Version](https://img.shields.io/badge/version-0.1.0-a855f7?style=for-the-badge&labelColor=0a0a14)](https://github.com/SeyedZellollahi/gamername-pro/releases)
[![License](https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge&labelColor=0a0a14)](LICENSE)
[![Made with](https://img.shields.io/badge/made%20with-❤️-ec4899?style=for-the-badge&labelColor=0a0a14)](#-credits)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white&labelColor=0a0a14)]()
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white&labelColor=0a0a14)]()
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black&labelColor=0a0a14)]()

### A **blazing-fast**, **bilingual**, **Unicode-powered** gamer name generator with Liquid Glass UI
## PWA (Web Appliction) : https://seyedzellollahi.github.io/GamerName-PRO/

[**🚀 Live Demo**]([https://SeyedZellollahi.github.io/GamerName-PRO/](https://SeyedZellollahi.github.io/GamerName-PRO/)) · [**📸 Screenshots**](#-preview) · [**🐛 Report Bug**](../../issues/new?template=bug_report.yml) · [**✨ Request Feature**](../../issues/new?template=feature_request.yml)

<br/>


</div>

---

## 📑 Table of Contents

- [✨ Features](#-features)
- [📸 Preview](#-preview)
- [🚀 Quick Start](#-quick-start)
- [🎨 Themes](#-themes)
- [📚 Library Showcase](#-library-showcase)
- [⌨️ Keyboard Shortcuts](#️-keyboard-shortcuts)
- [🌍 Browser Support](#-browser-support)
- [🏗️ Tech Stack](#️-tech-stack)
- [📂 Project Structure](#-project-structure)
- [🗺️ Roadmap](#️-roadmap)
- [🤝 Contributing](#-contributing)
- [🛡️ Security](#️-security)
- [📜 License](#-license)
- [💖 Credits](#-credits)
- [⭐ Star History](#-star-history)

---

## ✨ Features

<div align="center">
<table>
<tr>
<td width="50%">

### 🎯 Core
- **330+ Unicode elements** across 9 categories
- **35+ Unicode styles** (Bold, Script, Fraktur, Zalgo, rare & more)
- **20+ ready-made templates** — one-click apply
- **Live game chat preview** — see it in context
- **Undo / Redo** — 50-state history
- **Search** through the entire library

</div>
</td>
<td width="50%">

### 🎨 Design & UX
- **Liquid Glass UI** — iOS 27-inspired
- **9 color themes** + custom gradient
- **7 text effects** (Glow, Neon, Shadow, Stroke…)
- **7 animations** (Pulse, Float, Typewriter…)
- **Bilingual** (فارسی + English) with auto-detect
- **Full RTL/LTR** support
- **Mobile-first** — bottom navigation, haptics

</td>
</tr>
<tr>
<td>

### 📸 Export
- **PNG / JPEG / WebP** formats
- **12 preset dimensions** (YouTube, Instagram, Twitter…)
- **Custom dimensions** (up to 4000×4000)
- **1× – 4× scale** for hi-res output
- Quality slider for lossy formats

</td>
<td>

### ⚡ Performance & Storage
- **Zero build step** — open and go
- **~85 KB** total (before external libs)
- **`requestAnimationFrame`** throttled sliders
- **`content-visibility`** for large lists
- **localStorage** autosave
- **Offline-first** (except for fonts & icons)

</td>
</tr>
</table>
</div>

---

## 📸 Preview

<div align="center">

### 🖥️ Studio — Production Line
<img src="assets/banner.svg" alt="Studio preview" width="85%"/>

### 🎨 Smart Preview — Live customization
*Screenshot coming soon*

### 📱 Mobile — Bottom navigation
*Screenshot coming soon*

</div>

---

## 🚀 Quick Start

### Option 1 — Direct (fastest)
```bash
# Clone the repository
git clone https://github.com/SeyedZellollahi/gamername-pro.git
cd gamername-pro

# Open in browser
open index.html   # macOS
start index.html  # Windows
xdg-open index.html  # Linux
```

### Option 2 — Local server (recommended)
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .

# Then visit http://localhost:8000
```

### Option 3 — GitHub Pages
Fork this repository → Settings → Pages → Deploy from **`main`** branch → Done! The workflow in `.github/workflows/deploy.yml` handles the rest automatically.

---

## 🎨 Themes

| Theme | Preview | Description |
|:---|:---:|:---|
| **Purple** | 🟣 `#a855f7` → `#ec4899` | Default — vibrant & gaming-ready |
| **Cyber** | 🟢 `#00ff9d` → `#00d4ff` | Neon green meets electric blue |
| **Ocean** | 🔵 `#0ea5e9` → `#06b6d4` | Deep water calm |
| **Sunset** | 🟠 `#f97316` → `#ef4444` | Warm horizon |
| **Mono** | ⚪ `#d4d4d4` → `#a3a3a3` | Pure minimalist |
| **Forest** | 🌲 `#22c55e` → `#10b981` | Natural & fresh |
| **Rose** | 🌹 `#f43f5e` → `#ec4899` | Elegant & bold |
| **Gold** | 🟡 `#fbbf24` → `#f59e0b` | Luxurious |
| **Royal** | 🟣 `#8b5cf6` → `#6366f1` | Regal purple |

---

## 📚 Library Showcase

### 🎯 Element Categories (330+ total)

| Category | Count | Example |
|:---|:---:|:---|
| 🖼️ **Frames & Borders** | 30+ | `꧁༺ Text ༻꧂` · `╭─ Text ─╮` · `᚛ Text ᚜` |
| 🌸 **Floral & Leaves** | 25+ | `✿ Text ✿` · `❀° Text °❀` · `·:*¨༺ Text ༻¨*:·` |
| 🌟 **Celestial** | 30+ | `☾⋆⁺₊✧ Text ✧₊⁺⋆☽` · `⋆｡°✩ Text ✩°｡⋆` |
| ◆ **Geometric** | 90+ | `◈ Text ◈` · `▲ Text ▼` · `● Text ●` |
| ➤ **Arrows** | 100+ | `➤ Text ➤` · `⇒ Text ⇐` · `➔ Text ➔` |
| ∑ **Math Operators** | 150+ | `∑ Text ∑` · `∀ Text ∀` · `∫ Text ∫` |
| ⌨️ **Technical** | 50+ | `⌘ Text ⌘` · `⌂ Text ⌂` · `⌬ Text ⌬` |
| 🔤 **Enclosed Letters** | 50+ | `ⓐ Text ⓐ` · `Ⓐ Text Ⓐ` · `① Text ①` |

### ✒️ Text Styles (35+ total)

```text
Basic:      𝐁𝐨𝐥𝐝  𝑰𝒕𝒂𝒍𝒊𝒄  𝑩𝒐𝒍𝒅 𝑰𝒕𝒂𝒍𝒊𝒄
Elegant:    𝒮𝒸𝓇𝒾𝓅𝓉  𝓑𝓸𝓵𝓭 𝓢𝓬𝓻𝓲𝓹𝓽
Gothic:     𝔉𝔯𝔞𝔨𝔱𝔲𝔯  𝕭𝖔𝖑𝖉 𝕱𝖗𝖆𝖐𝖙𝖚𝖗
Math:       𝔻𝕠𝕦𝕓𝕝𝕖-𝕊𝕥𝕣𝕦𝕔𝕜  𝙼𝚘𝚗𝚘𝚜𝚙𝚊𝚌𝚎
Sans:       𝖲𝖺𝗇𝗌  𝗦𝗮𝗻𝘀  𝘚𝘢𝘯𝘴  𝙎𝙖𝙣𝙨
Fun:        Ⓒⓘⓡⓒⓛⓔⓓ  Sᴍᴀʟʟ Cᴀᴘs  Ｆｕｌｌｗｉｄｔｈ
Special:    ˙sǝᴉlɐɹʇsn∀  Mirror-ꙅbɿɒwoM
Rare:       ᴳʳᵉᵉᵏ  ₵₳₦₲ ₳₦₮ ₣₳₮  (etc.)
```

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|:---:|:---|
| <kbd>Ctrl</kbd>+<kbd>K</kbd> | Open style library |
| <kbd>Ctrl</kbd>+<kbd>R</kbd> | Random combination |
| <kbd>Ctrl</kbd>+<kbd>S</kbd> | Save to gallery |
| <kbd>Ctrl</kbd>+<kbd>Z</kbd> | Undo |
| <kbd>Ctrl</kbd>+<kbd>Y</kbd> / <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> | Redo |
| <kbd>Ctrl</kbd>+<kbd>L</kbd> | Toggle language |
| <kbd>Esc</kbd> | Close any modal |

---

## 🌍 Browser Support

| Browser | Minimum Version | Status |
|:---|:---:|:---:|
| Chrome / Edge | 90+ | ✅ Fully supported |
| Firefox | 88+ | ✅ Fully supported |
| Safari | 15+ | ✅ Fully supported |
| Samsung Internet | 15+ | ✅ Fully supported |
| Opera | 76+ | ✅ Fully supported |
| iOS Safari | 15+ | ✅ Fully supported |

**Note:** `backdrop-filter` requires modern browsers. Older browsers fall back gracefully to solid backgrounds.

---

## 🏗️ Tech Stack

| Layer | Technology |
|:---|:---|
| **Structure** | HTML5 (`<div>`, `<section>`, `<nav>`, `<footer>`) |
| **Style** | Vanilla CSS — Custom Properties, `backdrop-filter`, `content-visibility`, Grid, Flexbox |
| **Logic** | Vanilla JavaScript (ES2020+) — no framework, no bundler |
| **Unicode** | Unicode 15.1 character tables (math alphanumerics, dingbats, symbols) |
| **Fonts** | [Vazirmatn](https://github.com/rastikerdar/vazirmatn) · Orbitron · Rajdhani · Oxanium (Google Fonts) |
| **Icons** | [Font Awesome 6.5](https://fontawesome.com/) |
| **Export** | [html2canvas 1.4.1](https://html2canvas.hertzen.com/) |
| **Storage** | `localStorage` (browser) |

**Zero build tools. Zero npm dependencies.** Everything runs directly from `index.html`.

---

## 📂 Project Structure

```
gamername-pro/
│
├── index.html               # 🚀 The entire app (single-file)
├── README.md                # This file
├── README.fa.md             # Persian README
├── LICENSE                  # MIT License
├── CHANGELOG.md             # Version history
├── CONTRIBUTING.md          # Contribution guide
├── CODE_OF_CONDUCT.md       # Community guidelines
├── SECURITY.md              # Security policy
├── .gitignore
├── .editorconfig
├── package.json             # Metadata only
├── robots.txt
│
├── assets/
│   ├── logo.svg             # Static logo
│   ├── logo-animated.svg    # Animated logo
│   ├── banner.svg           # Animated banner
│   ├── banner-static.svg    # Static banner
│   └── favicon.svg          # Favicon
│
└── .github/
    ├── FUNDING.yml
    ├── PULL_REQUEST_TEMPLATE.md
    ├── ISSUE_TEMPLATE/
    │   ├── bug_report.yml
    │   ├── feature_request.yml
    │   └── config.yml
    └── workflows/
        └── deploy.yml       # Auto-deploy to GitHub Pages
```

---

## 🗺️ Roadmap

### ✅ v0.1.0 (Current)
- [x] 330+ Unicode elements
- [x] 35+ text styles
- [x] Liquid Glass UI
- [x] Bilingual (فا / en) + auto-detect
- [x] 12 export dimensions + custom
- [x] 9 themes
- [x] PWA-ready

### 🚧 v0.2.0 (Next)
- [ ] Share links with encoded state (`?name=X&style=Y`)
- [ ] More export formats (SVG, animated GIF)
- [ ] Custom font upload
- [ ] Import/export gallery as JSON
- [ ] More themes (12+ total)

### 🔮 v0.3.0 (Future)
- [ ] Offline PWA with full caching
- [ ] Server-side rendering API (optional)
- [ ] Browser extension (Chrome/Firefox)
- [ ] Figma plugin
- [ ] Discord bot integration

See the [open issues](../../issues) for the full list.

---

## 🤝 Contributing

We ❤️ contributions! Please read [CONTRIBUTING.md](CONTRIBUTING.md) first, and note that we follow a [Code of Conduct](CODE_OF_CONDUCT.md).

**Quick contribution ideas:**
- 🐛 Report bugs via the [issue template](../../issues/new?template=bug_report.yml)
- ✨ Suggest new elements/styles via the [feature template](../../issues/new?template=feature_request.yml)
- 🎨 Add new themes
- 🌍 Improve translations
- 📝 Improve docs

---

## 🛡️ Security

Found a vulnerability? Please read [SECURITY.md](SECURITY.md) for responsible disclosure guidelines.

---

## 📜 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for the full text.

```
Copyright © 2025 Seyed Zellollahi
```

---

## 💖 Credits

### Author
**[Seyed Zellollahi](https://github.com/SeyedZellollahi)** — *Concept, design, development*

### Built with
- [Font Awesome](https://fontawesome.com/) — icons
- [Google Fonts](https://fonts.google.com/) — Vazirmatn, Orbitron, Rajdhani, Oxanium
- [html2canvas](https://html2canvas.hertzen.com/) — PNG export
- [Unicode Character Database](https://www.unicode.org/) — character tables
- [Shields.io](https://shields.io/) — badges

### Inspiration
- Apple **Liquid Glass** design language (iOS 26/27)
- The **Unicode** community for making expressive text possible
- Every gamer who ever typed `xX_Shadow_Xx` into a lobby

---

## ⭐ Star History

<div align="center">

[![Star History Chart](https://api.star-history.com/svg?repos=SeyedZellollahi/gamername-pro&type=Date)](https://star-history.com/#SeyedZellollahi/gamername-pro&Date)

</div>

---

<div align="center">

### If this project helped you, please consider giving it a ⭐

[![Star this repo](https://img.shields.io/badge/⭐%20Star%20this%20repo-yellow?style=for-the-badge&labelColor=0a0a14)](https://github.com/SeyedZellollahi/gamername-pro/stargazers)
[![Fork this repo](https://img.shields.io/badge/🍴%20Fork%20this%20repo-blue?style=for-the-badge&labelColor=0a0a14)](https://github.com/SeyedZellollahi/gamername-pro/fork)

<img src="assets/banner-static.svg" width="100%" alt="GamerName Pro" />

**Made with ❤️ and a lot of Unicode**

</div>

<div align="center">

<img src="assets/banner.svg" alt="GamerName Pro" width="100%" />

### ⚡ سازنده‌ی نام گیمر، سریع، دوزبانه و مبتنی بر یونیکد با رابط Liquid Glass

[**🚀 دموی زنده**](https://seyedzellollahi.github.io/gamername-pro/) · [**🐛 گزارش باگ**](../../issues/new?template=bug_report.yml) · [**✨ پیشنهاد ویژگی**](../../issues/new?template=feature_request.yml)

<a href="README.md">🇬🇧 English Version</a>

</div>

---

## ✨ ویژگی‌ها

- **۳۳۰+ المان یونیکد** در ۹ دسته‌بندی
- **۳۵+ استایل متنی** (Bold، Script، Fraktur، Zalgo و کمیاب‌ها)
- **۲۰+ قالب آماده** — با یک کلیک
- **پیش‌نمایش زنده چت گیم**
- **واگرد / ازنو** — تا ۵۰ مرحله
- **رابط Liquid Glass** — الهام‌گرفته از iOS 27
- **۹ تم رنگی** + سفارشی
- **۷ افکت متنی** + **۷ انیمیشن**
- **دوزبانه** با تشخیص خودکار مرورگر
- **پشتیبانی کامل RTL/LTR**
- **خروجی PNG / JPEG / WebP** با ۱۲ پریست ابعاد
- **PWA-Ready** و **موبایل‌محور**

---

## 🚀 شروع سریع

```bash
git clone https://github.com/SeyedZellollahi/gamername-pro.git
cd gamername-pro
```

سپس `index.html` را در مرورگر باز کنید — همین! هیچ build step لازم نیست.

یا برای سرور محلی:

```bash
python -m http.server 8000
# سپس http://localhost:8000
```

---

## ⌨️ میان‌برهای کیبورد

| میان‌بر | عملکرد |
|:---:|:---|
| <kbd>Ctrl</kbd>+<kbd>K</kbd> | باز کردن مخزن استایل |
| <kbd>Ctrl</kbd>+<kbd>R</kbd> | ترکیب تصادفی |
| <kbd>Ctrl</kbd>+<kbd>S</kbd> | ذخیره در گالری |
| <kbd>Ctrl</kbd>+<kbd>Z</kbd> | واگرد |
| <kbd>Ctrl</kbd>+<kbd>Y</kbd> | ازنو |
| <kbd>Ctrl</kbd>+<kbd>L</kbd> | تغییر زبان |
| <kbd>Esc</kbd> | بستن مودال |

---

## 📜 مجوز

انتشار تحت **مجوز MIT**. فایل [LICENSE](LICENSE) را ببینید.

---

## 💖 سازنده

**سید زل‌اللهی** — [@SeyedZellollahi](https://github.com/SeyedZellollahi)

ساخته شده با ❤️ و مقدار زیادی یونیکد

---

<div align="center">

### اگر این پروژه کمکت کرد، یک ⭐ بده

[![Star](https://img.shields.io/badge/⭐%20ستاره-yellow?style=for-the-badge&labelColor=0a0a14)](https://github.com/SeyedZellollahi/gamername-pro/stargazers)

</div>
