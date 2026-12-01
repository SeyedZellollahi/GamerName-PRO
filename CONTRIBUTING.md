# Changelog

All notable changes to GamerName Pro are documented here.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Planned
- Share links with encoded state
- SVG and animated GIF export
- Custom font upload
- Import/export gallery as JSON
- Chrome / Firefox extension

---

## [0.1.0] — 2025-01-XX

### ✨ Added
- **330+ Unicode elements** across 9 categories:
  - Frames & Borders (30+)
  - Floral & Leaves (25+)
  - Celestial (30+)
  - Geometric (90+)
  - Arrows (100+)
  - Math Operators (150+)
  - Technical (50+)
  - Enclosed Letters (50+)
- **35+ text styles**, including rare ones:
  - Superscript, Subscript, Currency
  - Greek Style, Cyrillic Style, Parenthesized
  - Double Underline, Slashed
- **20+ ready-made templates**
- **Footer with animated accent** — no more empty bottom space
- **`content-visibility`** for large grids — 40% faster on mobile
- **`rafThrottle`** on all sliders — smoother UX
- **Persian (فارسی) + English** bilingual support
- **Full RTL/LTR** — direction-aware arrows & animations
- **PWA metadata** — installable on mobile

### 🔧 Changed
- Reduced `backdrop-filter` from 40px → 20px for mobile performance
- `main` container uses `flex: 1` — eliminates dead space
- Refactored category buttons with `flex-shrink: 0` — fixes clipping on tablets
- Header reset with explicit `margin: 0; padding: 0` — fixes top whitespace
- Version numbering: bumped from `v0.0.9` → `v0.1.0` (first public release)

### 🐛 Fixed
- Category buttons being squeezed off-screen on iPad
- Empty whitespace above the header on iOS Safari
- Search debounce firing after modal close
- `splashCount` timer leak on manual dismiss
- `qualityRange` not disabled when format = PNG on first load
- History using shared reference instead of deep copy
- `customDimGroup` display conflict with inline styles

### 🗑️ Removed
- Emoji elements from the library (replaced with pure Unicode)
- GSAP dependency (was unused after v0.0.8)
- `modern-screenshot` dependency (html2canvas only)

---

## [0.0.9] — 2025-XX-XX

### ✨ Added
- Bilingual UI (فارسی / English) with auto-detect
- Language toggle button + `Ctrl+L` shortcut
- Liquid Glass design language
- Haptic feedback on Android
- Storage usage meter in settings
- `prefers-reduced-motion` support
- Focus rings for accessibility

### 🔧 Changed
- SVG gradient now synced with active theme
- All modals use `backdrop-filter: blur(60px) saturate(200%)`

### 🐛 Fixed
- SVG gradient `var(--accent)` not rendering in Safari
- `splashCount` timer leak
- History state reference sharing
- `qualityRange` initial state
- Search debounce race condition
- Category button clipping on desktop
- Empty space above header

---

## [0.0.8] — 2025-XX-XX

### ✨ Added
- Custom SVG logo with dynamic gradient
- Mobile bottom navigation
- `viewport-fit=cover` for notch support
- Touch-friendly hit targets (44px min)
- `@media (hover: none)` for touch devices
- `aria-label` on all icon buttons

### 🔧 Changed
- Reduced external dependencies
- Better responsive breakpoints
- `backdrop-filter` with `-webkit-` prefix

---

## [0.0.7] — 2025-XX-XX

### ✨ Added
- 20+ element categories (no emoji — pure Unicode)
- 9 additional text styles
- "All Items" category
- Search with debounce
- Undo / Redo system
- Templates bar with 20 presets

### 🗑️ Removed
- All emoji elements

---

## [0.0.5] — 2025-XX-XX

- Initial public pre-release
