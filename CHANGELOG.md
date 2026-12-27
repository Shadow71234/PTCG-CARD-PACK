# Changelog

All notable changes to **PTCG Card Pack Skill** are documented here.

## [1.1.0] - 2026-12-27

### Added
- **Auto Language Matching**: Generates all pack titles, card names, hints, buttons, tooltips, and toast messages in the user's prompt language (English, Chinese, Japanese, Korean, etc.).
- **Dedicated Flat Collector Card Back**: Explicitly generates a separate flat symmetrical embossed card back instead of reusing the wrinkled foil booster pouch photo.
- **2.5D Layered Parallax (`SSR` / `UR`)**: Foreground character cutout (`fg`) and deep background (`bg`) separation with pinned frame/text (`depth = 0`), micro-guilloché etching, ornate corner filigree brackets, and rotating celestial crest behind `UR` art.
- **360° Rotatable 3D Inspect**: Immediate `360°` inspect pill button after flipping cards, real 3D rotor with extruded metallic slab edges, momentum drag rotation, auto-rotate toggle (default on for `SSR`/`UR`), and reset.
- **Continuous Foil-Rip Web Audio**: Velocity-driven bandpass noise + fiber grain + LFO modulation synthesizer tracking drag speed and progress.
- **Non-Black Atmospheric Staging**: Frosted tinted radial backdrop and subtle perspective floor matched to the artwork theme.
- **Mobile Gyroscope Tilt & One-Click PNG Poster Export**: Carried forward from v1.1 core upgrades.

### Fixed
- **Gap-Free Tear Strip Hinge**: Tight-cropped black pouch margins and anchored `topFlap` `transform-origin` dynamically at `${pct}% 100%` to eliminate mid-tear notches and detached gaps.
- **No Overexposure / Cheap Rainbow Washout**: Replaced garish rainbow stripes and `color-dodge` with refined `soft-light`/`overlay` metallic platinum/champagne-gold foil finishes.

## [1.0.0] - 2026-12-23

### Added
- Initial release with dynamic opaque spoiler-free booster pack generation, swipe-to-tear reveal, face-down 3D flip stack, distinct `SR`/`SSR`/`UR` styling, and gentle Web Audio chimes.
