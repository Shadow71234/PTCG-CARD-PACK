---
name: ptcg-card-pack
description: Build a minimalist, luxury PTCG Pocket-style booster pack web app in a single self-contained HTML file from the user's images. Dynamically designs a bespoke, opaque, spoiler-free foil booster pack matching the art's theme (never hardcoded to one style), features swipe-to-tear physics, face-down 3D flip reveals, distinct non-overexposed SR/SSR/UR material textures, and refined non-harsh Web Audio chimes. Use when the user asks to turn AI images or illustrations into a tear-open trading card pack, blind-box card reveal, or PTCG-style showcase.
---
# PTCG Card Pack

Deliver a pure, art-first, collector-grade PTCG Pocket pack-opening experience in one self-contained HTML file. Keep the interface stripped down to the artwork and tactile pack interaction: no toolbars, no upload studios, no settings forms, and no cluttered UI.

## When to Use

- The user provides images (or AI-generated artwork) and asks to wrap them into a tear-open PTCG-style booster pack.
- The user wants a blind-box card pack reveal with swipe-to-tear opening, face-down suspense, and rarity foil effects.
- The user asks for a minimalist interactive showcase for trading cards.

## Steps

1. **Analyze the Artwork & Match the Theme Dynamically**
   - Inspect all user-provided images for genre, mood, color palette, and aspect ratio. Never hardcode a single aesthetic (such as ancient Chinese / gold magnolia) across different themes.
   - Generate a **bespoke, completely opaque, spoiler-free foil booster pack artwork** with `image_gen:generate_image` (aspect ratio `3:4`, studio lighting, metallic foil crinkles, crimped seams, text-free, no characters/faces/watermarks) tailored directly to the images' theme:
     - **Eastern fantasy / Guofeng**: Midnight indigo or celadon-to-violet pearlescent silk foil with embossed metallic clouds, cranes, or floral crest.
     - **Cyberpunk / Sci-Fi**: Gunmetal obsidian chrome foil with neon cyan/magenta geometric circuit crest and prism sheen.
     - **Cosmic / High Fantasy**: Deep astral navy foil with silver-gold constellation medallion and arcane runes.
     - **Cute / Pop / Modern**: Pastel iridescent holo foil with glossy embossed ribbon or star emblem.
     - **Dark Gothic / Horror**: Matte charcoal silver foil with embossed filigree rose or thorn crest.
   - Match page backdrop lighting, typography (serif vs. geometric sans), card-back crest, particle colors, and chime scale to that same theme.

2. **Prepare Clean Card Crops & Seamless Tear Strip**
   - If user images are wide reference sheets or turnarounds, crop tightly around the strongest portrait/full-body focal area at roughly `63:88` vertical ratio using Python Pillow (`object-position: top center` in CSS), removing any stray neighboring figures at the edges. Keep a resized copy of the original sheet so the zoomed inspect modal can toggle viewing the full original artwork.
   - Detect the non-black bounding box of the generated foil pack image, trim outer margins, and slice off the top ~11.5% (`pouch_top.jpg`) and lower ~88.5% (`pouch_body.jpg`) so the actual crimped foil tear strip rips cleanly away along the seam.
   - Compress all images (cards max width ~640px, full sheets ~1100px, JPEG quality ~85) and embed everything as base64 data URIs inside the single `.html` file.

3. **Build Minimalist, Spoiler-Free Pack & Card Flip Flow**
   - **Zero clutter**: Only render the centered pack over a subtle atmospheric spotlight with drifting motes, one tiny corner mute toggle, and a quiet replay button (`重封` / `Replay`) shown only after all cards are revealed.
   - **Opaque sealed pack**: Never leak the pull cards on the pack front. Add pointer-tracked holographic prism sheen over the opaque wrapper and a subtle hairline shimmer along the tear seam (`touch-action: none` + pointer capture). Dragging past ~72% (or tapping the seam) separates the top foil strip and bursts particles.
   - **Face-down reveal stack (PTCG suspense)**: Cards emerge **face down** showing the themed opaque card back (reusing the full wrapper crest) with a pulsing rarity aura behind each card. Tapping flips the card 180 degrees in 3D to reveal the art, then tapping again dismisses it to reveal the next.
   - **Prevent 3D flip clipping / aura bleed**: Separate Z-layers explicitly (`.face-back { transform: rotateY(0deg) translateZ(1px); }`, `.face-front { transform: rotateY(180deg) translateZ(1px); }`, `.back-aura { transform: translateZ(-24px); }`) and fade out `.back-aura` immediately when the flip begins so half the card never flashes purple/gold mid-rotation.

4. **Apply Distinct, Non-Overexposed `SR` / `SSR` / `UR` Materials**
   - Avoid harsh `mix-blend-mode: color-dodge` over light artwork, which blows out faces and paper textures. Use balanced `soft-light` or `overlay` with slightly deepened card art (`brightness(0.90-0.92)`, subtle contrast boost) so every line and highlight stays crisp.
   - Differentiate rarity tiers clearly through border weight, micro-texture, and sheen:
     - **`SR`**: Clean matte metallic/tinted thin border, brushed satin grain texture, understated diagonal soft-light sweep, no heavy sparkles.
     - **`SSR`**: Dual-tone gradient border with delicate corner brackets, subtle pearlescent diamond lattice micro-texture, soft iridescent refraction, and sparse glints.
     - **`UR`**: Heavy embossed collector frame with double inner hairline border and prominent corner ornaments, fine sunburst foil engraving, warm metallic glow, and sculpted gradient nameplate/badge.

5. **Synthesize Refined, Non-Harsh Web Audio SFX**
   - Initialize `AudioContext` strictly on the first user gesture and provide a minimal mute toggle.
   - Avoid harsh sawtooth waves and loud high-pass white-noise "pa" bursts upon opening.
   - Keep tearing feedback to soft, textured bandpass foil crinkles tracking drag progress; trigger gentle sine/overtone chime chords on pack open and card flip (pentatonic for Eastern/fantasy themes, crystalline bell intervals for sci-fi/modern themes), scaling chord richness from `SR` to `SSR` to `UR`.

6. **Validate & Present**
   - Confirm no `alert()`, `confirm()`, or `prompt()` calls, zero unresolved local image paths, and visually verify the rendered sealed pack before showing the single `.html` file in Canvas.

## Gotchas

- **Never reuse a hardcoded pack cover**: Always generate a new opaque wrapper matching the user's actual images so a cyberpunk, anime, or fantasy pack never accidentally wears an ancient Chinese floral wrapper.
- **Zero spoilers**: The pack cover and face-down card backs must never reveal the user's pull artwork prior to flipping.
- **No mid-flip halo artifacts**: Always fade `.back-aura` out at flip start and separate 3D planes with `translateZ` so WebKit/Chromium never splits the glow across half the card during `rotateY`.
