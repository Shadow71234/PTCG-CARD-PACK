---
name: ptcg-card-pack
description: Build a minimalist, luxury PTCG Pocket-style booster pack web app in a single self-contained HTML file from the user's images. Automatically matches the user's prompt language (English, Chinese, Japanese, etc.), dynamically designs a bespoke opaque foil pack and separate flat rigid card back matching the art's theme, features gap-free progressive swipe-to-tear physics with continuous foil-rip Web Audio, non-black atmospheric staging, mobile gyroscope tilt, 2.5D layered SSR/UR parallax foil cards with 360° rotatable inspect, and one-click PNG poster export. Use when the user asks to turn AI images or illustrations into a tear-open trading card pack, blind-box card reveal, or PTCG-style showcase.
metadata:
    version: 1.1.0
---
# PTCG Card Pack (v1.1)

Deliver a pure, art-first, collector-grade PTCG Pocket pack-opening experience in one self-contained HTML file. Keep the interface stripped down to the artwork and tactile pack interaction: no toolbars, no upload studios, no settings forms, and no cluttered UI.

## When to Use

- The user provides images (or AI-generated artwork) and asks to wrap them into a tear-open PTCG-style booster pack.
- The user wants a blind-box card pack reveal with swipe-to-tear opening, face-down suspense, 2.5D rotatable high-tier cards, cinematic UR pull animations, and rarity foil effects.
- The user asks for a minimalist interactive showcase for trading cards with optional PNG card poster export.

## Steps

1. **Match the User's Prompt Language Automatically**
   - Detect the language of the user's request (Simplified/Traditional Chinese, English, Japanese, Korean, etc.) and generate **all** text in that exact language: `<html lang="...">`, `<title>`, pack title, card names, swipe/flip/next hints, `360°` inspect labels, auto-rotate / reset / export / close buttons, replay/mute `title`/`aria-label`, and toast messages.
   - Keep standard collector rarity badges (`SR`, `SSR`, `UR`) universal unless the user specifies otherwise.

2. **Analyze the Artwork & Generate Both Pack Wrapper and Flat Card Back**
   - Inspect all user-provided images for genre, mood, color palette, and aspect ratio. Never hardcode a single aesthetic across different themes.
   - Generate a **bespoke, completely opaque, spoiler-free foil booster pack wrapper** (`image_gen:generate_image`, `3:4`, studio lighting, metallic foil crinkles, crimped seams, text-free, no characters/faces/watermarks) matching the images' theme:
     - **Eastern fantasy / Guofeng**: Indigo or celadon-to-violet pearlescent silk foil with embossed metallic clouds, cranes, or floral crest.
     - **Cyberpunk / Sci-Fi**: Gunmetal obsidian chrome foil with neon cyan/magenta geometric circuit crest.
     - **Cosmic / High Fantasy**: Deep astral navy foil with silver-gold constellation medallion and arcane runes.
     - **Dark Blade / Action**: Brushed gunmetal steel foil with crossed blades and icy-cyan/crimson metallic reflections.
     - **Cute / Pop / Modern**: Pastel iridescent holo foil with glossy embossed ribbon or star emblem.
   - Generate a **separate, perfectly flat, rigid collector card back** (`image_gen:generate_image`, `2:3`, edge-to-edge symmetrical matte/velvet-foil engraving with embossed crest and filigree border — **no wrinkles, no plastic, no booster-pouch crimps**). Never reuse the wrinkled foil pouch photo as the card back.
   - Style the page backdrop as an **atmospheric, non-black tinted stage** (frosted radial mood lighting + subtle perspective floor) matched to the artwork's palette.

3. **Prepare Clean Card Crops, Border-Free Tear Slices & 2.5D Layers**
   - Crop wide reference sheets tightly around the focal subject (`~63:88` / `1:1.4` vertical ratio, `object-position: top center`).
   - Tight-crop **all black outer margins** off the generated foil pouch image before slicing into `pouch_top.jpg` (~11–11.5%) and `pouch_body.jpg` (~88.5–89%). Also crop the flat card back to `1:1.4`.
   - For high-tier **`SSR` / `UR` cards**, when the background allows clean segmentation (e.g. Python OpenCV/NumPy studio-gradient cutout), split the image into:
     - `bg` layer (smooth atmospheric background pushed backward in Z and drifting opposite to the view angle),
     - `fg` layer (transparent WebP/PNG cutout of the character/weapon floating forward in Z with soft drop-shadow).
   - Compress and embed all assets as base64 data URIs inside the single `.html` file.

4. **Gap-Free Progressive Tear Physics & Continuous Foil-Rip Audio**
   - **Zero clutter**: Centered sealed pack, tiny corner mute toggle, and a quiet replay button shown only after all cards are revealed.
   - **Gap-free split-flap tearing** (`touch-action: none` + pointer capture):
     - Anchor `pouch-top-stay` (`clip-path: inset(0 0 0 pct%)`) and `pouch-top-flap` (`clip-path: inset(0 (100-pct)% 0 0)`) along the exact same horizontal line.
     - Dynamically set `topFlap.style.transformOrigin = "${pct}% 100%"` (right at the live tear hinge) with a smooth, small upward lift/rotation (`rotate(-p * 9.5deg)`). Never use a fixed distant origin that creates a missing V-notch gap mid-tear.
     - Reveal a glowing volumetric seam line (`scaleX(p)`), emit directional sparks at the tab, add subtle tension micro-shake + haptic detent pulses (`navigator.vibrate?.(9)`), spring back below ~78%, and cleanly pop/detach the strip at ~78%.
   - **Continuous Web Audio foil-rip synthesizer**: On drag, modulate filtered pink/white noise + micro-fiber transient grain + rapid triangle LFO amplitude modulation scaled by drag velocity and progress (starts/stops immediately with finger motion), finishing with a crisp tear sweep and soft sine/overtone chime chord. Avoid harsh sawtooth waves or loud abrupt white-noise bursts.

5. **Mobile Gyroscope Tilt (`DeviceOrientationEvent`)**
   - Support smooth low-pass clamped tilt (`-16deg..16deg`) via `DeviceOrientationEvent` alongside pointer tilt. Request iOS 13+ permission safely inside the first user gesture in `try/catch`, failing silently when unsupported.

6. **Face-Down Reveal Stack, Luxury `SR`/`SSR`/`UR` 2.5D Materials & 360° Rotate**
   - Emerge cards **face down** showing the **flat rigid collector card back** (never the foil pouch). Separate 3D planes explicitly (`translateZ(1px)` on faces, `translateZ(-28px)` on `.back-aura`) and fade `.back-aura` immediately on flip to prevent mid-rotation clipping.
   - **Cinematic `UR` entrance**: Dim the stage with a subtle radial spotlight vignette, lengthen flip easing (`~0.92s`), trigger haptic pulse, and release a metallic gold spark burst.
   - **Non-overexposed luxury materials** (`soft-light` / `overlay` + `brightness(0.92-0.96)`, never harsh `color-dodge` washout):
     - **`SR`**: Brushed slate-silver thin border, subtle satin diagonal sheen.
     - **`SSR`**: Platinum-silver & glacial sapphire double-beveled frame, crisp corner diamond ticks, micro-diagonal etched foil & restrained pearl prism *behind* the cutout foreground (`layer-fg`).
     - **`UR`**: Heavy obsidian & 24K brushed champagne-gold double frame, ornate SVG corner filigree brackets, subtle rotating geometric mandala/crest + fine gold-leaf guilloché etching *behind* the floating cutout character, warm gold badge and hairline nameplate.
     - Keep frame, corners, and typography pinned firmly at `depth = 0` (zero parallax drift).
   - **Obvious 360° rotatable inspect**:
     - Immediately after flipping a card during reveal, show a sleek **`360°` inspect pill button** below the card (in the user's prompt language). Clicking any card in the final spread also opens the same lightbox.
     - Render a real 3D rotor with **extruded metallic slab-edge layers**, front 2.5D card, and **flat collector card back** at 180°. Support drag-to-rotate 360° with momentum inertia, live angle-to-parallax UV tracking, an **auto-rotate toggle** (enabled by default for `SSR`/`UR`), **reset**, **one-click `1080x1508` Canvas PNG poster export**, and **close**.

7. **Validate & Present**
   - Confirm zero `alert()`/`confirm()`/`prompt()`, zero unresolved local paths, and pass `check_web_app.py` before showing the single `.html` file in Canvas.

## Gotchas

- **Never hardcode one language**: Always match UI, card names, hints, buttons, and toast messages to the user's prompt language.
- **Never reuse the wrinkled foil pouch as the card back**: Always generate a dedicated flat symmetrical collector card back.
- **Never tear with a detached transform origin**: Always hinge `topFlap` at `${pct}% 100%` and trim black margins so no notch or black border appears mid-drag.
- **No mid-flip halo artifacts**: Fade `.back-aura` immediately when flipping and keep faces separated with `translateZ`.
- **Canvas export safety**: Wrap `toDataURL` and download trigger in `try/catch` with a localized toast fallback.
