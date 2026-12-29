---
name: glint
description: Apply the glint design system for app icons, geometric mascots, Apple Liquid Glass UI, iOS 26/27 redesigns, typography, brand identity boards, and high-impact portfolio showcases. Use when designing or critiquing app icons, brand mascots, Liquid Glass mobile UI, product redesign concepts, "what if" UX explorations, dark/light/tinted icon sets, wordmarks, posters, or presentation mockups in a bold, minimal, Apple-calibrated style.
---

# Glint Design System

This skill encodes concrete craft rules, layout specs, and product thinking for icons, mascots, and mobile UI in the glint visual system.

Read [type-and-evidence.md](references/type-and-evidence.md) when you need the 30-font reference list, color palettes, quantitative archive stats, or direct source quotes tied to post IDs.

## Core thinking principles

Treat these rules as gates before polishing any pixel:

1. Solve the structure and user problem first.
   Developers and users ignore layered strokes and shadows when the layout or flow fails.
   Build hierarchy and flow before adding surface effects.
2. User experience outranks the logo.
   A sharp mark cannot rescue a frustrating product.
   Diagnose the core friction before proposing a rebrand or visual refresh.
3. Strip until the silhouette holds.
   An icon or mascot must read at 29 pt (Settings scale) on a crowded home screen.
   Cut secondary details until one clear shape carries the concept.
4. Justify every material trend with the concept.
   Use Liquid Glass, pixel dithering, or gradients only when the material reinforces what the app actually does (layered panes for a workspace, refraction for lenses/audio, soft glow for sleep/wellness).
   Skip trendy glass slapped onto unrelated geometry.
5. Make core controls reachable; hide the rest.
   Surface frequent actions (speed, captions, audio, quality) directly instead of burying them in menus.
   On immersive screens like lyrics or media playback, hide chrome on idle and show it only on interaction.
6. Humanize products with restrained character.
   A simple geometric mascot or subtle state shift makes software feel alive and gives users a small reason to return.
7. Thinking precedes execution.
   AI speeds up production, so fundamentals, concept clarity, and taste decide the outcome.
   Rebuild references to learn how they work, then push into a direction the majority is not copying.
8. Presentation is part of the design.
   Show work inside realistic context (next to system icons, on a phone home screen, or in a structured board) so viewers judge real optical balance rather than isolated floating art.

## Tooling workflow

The core stack across brand, icon, and UI work is:

- Adobe Illustrator for crisp vector marks, geometric grids, and mascot construction.
- Figma for UI layouts, Liquid Glass prototyping, component systems, color/mode variants, and canvas exploration.
- Apple Icon Composer for layered iOS 26/27 Liquid Glass depth, light/dark/tinted rendering, and specular edge behavior.
- Delphitools for auxiliary icon/asset polish.

## App icon design system

Target a 1:1 square canvas for final exports and presentations (nearly 80% of the archive uses 1:1).
Pick only the archetype(s) that match the brief; skip unrelated archetype rules in critiques or specs:

### 1. Translucent Liquid Glass (iOS 26 / iOS 27)

- Base: pure obsidian (`#050505` to `#0F0F0F`) for dark mode, or warm ivory (`#FFFDF5`) / soft neutral for light mode.
- Form: 2 to 6 overlapping rounded blades, petals, panes, or geometric shapes whose intersections mix hue and opacity.
- Depth cues: 1 px directional specular bevel highlight along top-left edges fading cleanly toward bottom-right.
  Keep soft inner glows restrained so the silhouette stays crisp.
- Modes: always deliver dark, light, and at least one monochrome or hue-tinted variant together to prove material parity.

### 2. Geometric Mascot Icons

- Focal ratio: eyes occupy roughly 35% to 55% of the squircle width.
- Anatomy budget: eyes plus at most one supporting feature (tiny mouth, nose, eyebrows, or subtle cheek blush).
  Add extra teeth, horns, or props only when the domain explicitly demands it (e.g., kids' brushing app or seasonal Halloween remix).
- Construction: thick rounded rectangles and circles; flat solid fills or smooth top-to-bottom vertical gradients.
- Framing: use full-bleed character heads that hug the squircle edges when you want maximum personality at small sizes.
- Required pre-color step: sketch a black-and-white expression matrix (6 to 9 moods: calm, happy, sleepy, surprised, sneaky, winking, dizzy, angry) before picking colors or glass effects.
- Style remixing: once the silhouette locks, test 3 distinct palette/mood treatments side by side (e.g., flat high-contrast, pastel playful, bold neon/dark).

### 3. Minimal Geometric Marks

- Use pure monochrome or one electric accent color on `#080808` obsidian.
- Favor bold ribbon chevrons, split dual-tone circles, wireframe polyhedra, concentric gradients, or clever typographic/object puns (e.g., quote marks forming eyes + smile, or fingerprint ridges with a vertical fade).
- Balance stroke weight against Apple's squircle optical padding so nothing clips visually into the rounded corners.

### 4. Pixel and Stipple Dither

- Build deliberately on a low-resolution grid (GameBoy faces, floating pixel clusters, or stippled half-sphere dithers).
- Combine pixel foregrounds with smooth vibrant linear gradients behind them (deep violet to magenta, electric blue to cyan, or obsidian monochrome) for modern retro contrast.
- Pair pixel visuals with crisp pixel-monospace labels.

## Product UI and redesign workflow

Follow this three-pass sequence for any screen or component redesign:

1. Hairline wireframe grid.
   Lock outer concentric corner radii, capsule heights, circular hit-target diameters, and shared horizontal/vertical baselines before adding content.
2. Solid silhouette massing.
   Fill every container, button, and bar in flat black against dark gray with zero text or icons.
   Fix awkward spacing, crowding, or unbalanced visual weight at this stage.
3. Final UI and atmospheric color.
   Add typography, grouped controls, and glass translucency only after pass 2 reads calmly.

Apply these interface patterns when appropriate:

- Floating Liquid Glass navigation: place primary tabs in a bottom capsule with an inset active-tab pill, paired with a detached circular Search button immediately to the right.
  Let underlying photography or album art refract softly through the blur.
- Dynamic content tinting: pull each card's solid background, mini-player capsule, or subtle top-edge screen wash directly from its media's dominant color.
  On light mode screens, vivid album-colored pills on white with a soft top ambient glow create instant hierarchy without heavy borders.
- Grouped action capsules: cluster related controls inside single rounded pills (e.g., cast/HD/settings together, like/dislike together, audio/CC/speed together).
  Split them symmetrically on the left and right edges to flank a single centered primary action (Play/Pause), or place them in a dedicated secondary rail when portrait width is tight (`<= 393 pt`) so nothing clips or overflows.
- "What if" product concepts: frame redesigns around one concrete user wish or tension (offline weekends, AI-content filters, channel blocking, universal feed, hiding follower counts, ambient spatial lighting, nostalgic retro skin).

## Color system

- Default showcase backdrop: dark/obsidian covers make up roughly 57% of the archive (`#000000` to `#141414`), pure light/cream covers about 24% (`#FAF9F5` to `#FFFFFF`), and vivid saturated or neutral mid canvases fill the rest.
- High-saturation light icon fields: electric blue (`#0066FF`), pure red (`#FF1100`), vivid orange (`#FF4D00`), hot pink (`#FF99FF`), warm yellow (`#FFE600`), mint teal, and acid lime.
- Editorial/type-specimen palette: warm off-white (`#FAF9F5`), carbon black, and one cool periwinkle vector annotation accent (`#7879FF`).
- Gradient rule: pair dark outer edges with a centered or bottom-up colored glow matched to the hero subject's dominant hue.

## Presentation and showcase templates

Pick one of these four templates when presenting icons, mascots, or brand systems:

1. Zoomed Liquid Glass dock proof (default for single icons).
   Show the icon inside a cropped pill dock right beside a half-cropped Apple system icon (Photos, Calendar `Tue 1`, Safari, or Mail).
   Match the atmospheric gradient behind the dock to the icon's primary hue.
2. Split hero and home-screen proof.
   Left panel: giant centered icon on a clean dark or cream frame with a wide-tracked uppercase micro-label.
   Right panel: zoomed top corner of an iPhone (`9:41` status bar) showing the icon on a live home screen next to system apps.
3. 2x2 Bento identity board.
   Top-left: hero icon or dock proof.
   Top-right: iPhone home-screen context mockup.
   Bottom-left: B&W mascot expression matrix, grid, or pattern tile.
   Bottom-right: full-bleed color card with the wordmark and tiny brand signature.
4. Collection contact sheet.
   Arrange 9, 15, or 40 squircle icons in a tight equal-gutter grid on pure `#000000`.
   Optionally run a dark-mode half on the left and a vivid light-mode half on the right.

Typography polish for showcase frames:

- Wordmarks: condensed bold grotesk or rounded geometric sans, optionally inserting playful circular dots/eyes into double-O letterforms.
- Micro-labels and watermarks: uppercase, generous letter-spacing, low-contrast muted gray (e.g., `DESIGNED BY <BRAND>` or `S U R F A C E`).
- Mix-style callouts: pair pixel monospace caps with a contrasting handwritten script overlay on pure black for punchy reminders or captions.

## Final review checklist

Run this check before shipping any design or mockup:

- Does the silhouette stay legible when shrunk to 29 pt (Settings scale) beside Calendar or Photos?
- Did you test dark, light, and tinted modes (if it is an app icon)?
- If it uses glass, gradients, or pixel art, does that style connect directly to the app's concept?
- If it is a mascot, did you validate expressions in black and white first?
- If it is UI, do the baselines and concentric radii hold up as solid black silhouettes with text removed?
- Are frequent actions reachable without cluttering idle content screens?
- Is the presentation shown in real device or dock context with an atmospheric backdrop matched to the icon's hue?
