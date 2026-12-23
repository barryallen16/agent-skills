---
name: website-clarity
description: Builds or audits high-converting websites and landing pages through an anti-slop 4-step pipeline. Uses impeccable for messaging, visual system, and platform build, and integrates emilkowalski/skills for motion, interaction feel, and mobile-native polish.
license: MIT
metadata:
  version: "3.0.0"
  stages: "4"
---

# Website Clarity: Anti-Slop Build Pipeline

Use this skill to audit, rewrite, or build landing pages and hero sections from scratch.
Visual polish cannot rescue copy that fails to explain the product.
Good copy also falls flat inside a generic template.
This skill runs a 4-step sequential pipeline with locked intermediate artifacts.

## The 4-Step Pipeline Architecture

```
[ Step 1: The Message ]      [ Step 2: The System ]        [ Step 3: The Build ]         [ Step 4: The Feel ]
impeccable:init + clarify    impeccable:shape / document   impeccable (Persuade/Build)   emilkowalski/skills
+ writing-core + humanizer   (visual world + tokens)       + modern-web-guidance         (motion + mobile-native)
       |                                |                            |                             |
Produces COPY.md             Produces DESIGN.md            Produces HTML/CSS             Polished interaction
```

Do not run these steps in parallel.
Each step depends on the locked output of the step before it.

---

## Step 1: Message and Strategy (`impeccable` + `writing-core`)

Run `impeccable:init` (for `PRODUCT.md` product truth) and `impeccable:clarify` to sharpen messaging hierarchy and remove friction before writing code.

### 1. The 5-Second Clarity Test
The above-the-fold content must answer four questions immediately:
- What do you do? State the product or service in plain words.
- Who is it for? Name the exact user or specific problem.
- What is the outcome? State the concrete result the user gets.
- What happens next? Provide one primary call to action.
Remove competing buttons and extra links from the hero when they distract from the primary action.

### 2. Copy Architecture and Receipts
Pass the messaging requirements into `writing-core`:
- Mine real user objections instead of guessing.
- Require verifiable benchmark numbers, real commands, or clear boundaries.
Never invent fake customer logos, review counts, or testimonials.
- Run non-code copy through `humanizer` to cut chatbot words ("seamless", "elevate", "unleash", "delve") and forced structures.
- Ask the user before adding a "Star on GitHub" button, badge, or prompt to the page.

### Deliverable: `COPY.md`
Lock the output in `COPY.md`.
Later steps cannot rewrite, summarize, or drop the locked wording.

---

## Step 2: Visual System Specification (`impeccable`)

Use `impeccable:shape` (new surface or redesign) or `impeccable:document` (existing site) to define the visual world and strict aesthetic boundaries before editing markup.
Use `impeccable` in `Persuade` mode for landing pages and marketing sites, or `Experience` mode for portfolios.

### 1. Palette and Typography Rules
- Color: maximum 1 high-contrast accent color with saturation below 80%.
Base surfaces use neutral zinc or slate tones.
Avoid pure black (`#000000`).
- Typography: pick a distinctive font stack (for example `Satoshi`, `Geist`, or an editorial serif like `Fraunces`).
Avoid generic system defaults and `Inter` for creative surfaces.
- Layout rhythm: use asymmetric balance or clean left-aligned grids.
Avoid centered hero templates and generic 3-column equal card grids.

### 2. Anti-Slop Visual Bans
- No purple or blue neon button glows or colored halo shadows on dark backgrounds (`dark-glow`).
- No floating glassmorphism cards with faint borders and blurred backgrounds.
- No decorative emojis in headings or labels.
- No generic 3D floating blobs or isometric cartoon illustrations.
- No filler instructions like "Scroll to explore" or bouncing chevron arrows.

### Deliverable: `DESIGN.md`
Lock the design rules, hex tokens, and layout guidelines in `DESIGN.md`.

---

## Step 3: Platform Assembly (`impeccable` + `modern-web-guidance`)

Implement the interface in semantic HTML with Tailwind CSS, following `COPY.md` and `DESIGN.md`.
Run `impeccable:polish` (refinement) or the full `impeccable` build workflow, and finish with `impeccable shot` (desktop + mobile) and `impeccable detect --json --changed`.

### 1. Native Web Platform Standards
Query `modern-web-guidance` before implementing UI patterns:
- Use native HTML elements (`<dialog>`, Popover API) instead of heavy external libraries.
- Use CSS container queries and `:has()` for component responsiveness.
- Use `min-h-[100dvh]` instead of `h-screen` to prevent mobile viewport jumps.
- Add `fetchpriority="high"` and explicit dimensions/aspect ratios on hero images to protect LCP and prevent CLS.

### 2. Responsive Layout and Craft Floor
- Stick to calibrated spacing and typography scales (`p-6`, `gap-8`, `text-sm`, `zinc-950`).
- Collapse multi-column sections to single-column layouts on mobile (`grid-cols-1 md:grid-cols-2`).
- Prevent horizontal scroll on mobile viewports.
- Keep tap targets at least 44px on interactive controls (expand visually smaller controls with `::after`).
- Keep color contrast at WCAG AA (4.5:1 body text, 3:1 large text).
- Run `impeccable detect --json --changed` and fix real findings before moving to Step 4.

### Deliverable: Clean HTML + Tailwind CSS Implementation
The markup renders completely on load with clean desktop and mobile screenshots.

---

## Step 4: Tactile Polish and Motion (`emilkowalski/skills`)

Add, tune, or subtract motion and mobile touch polish only after layout and markup are stable.
Use `emilkowalski/skills` (`ask-emil` to pick the exact sub-skill when unsure):

### 1. Subtract Before Adding (`remove-animations` + `emil-design-eng`)
- Never animate keyboard-initiated actions (command palettes, shortcuts, focus jumps).
- Remove decorative scroll fade-ins on every section and motion on high-frequency functional data.
- Only add motion with a clear purpose: feedback, spatial consistency, state indication, preventing a jarring change, or explanation (`find-animation-opportunities`).
- Drop unused animation libraries (for example orphaned GSAP vendor scripts).

### 2. Timing, Easing, and Press Feel (`animate` + `review-animations`)
- Use strong custom easing tokens instead of weak CSS defaults:
```css
:root {
  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);
  --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
}
```
- Keep UI animations under 300ms (buttons 100-160ms, tooltips/popovers 125-200ms, dropdowns 150-250ms, modals/drawers 200-500ms).
- Never use `ease-in` on UI entrances or `scale(0)` start states (start from `scale(0.95)` + `opacity: 0`).
- Never use `transition: all`; list exact properties (`transform`, `opacity`, `color`, `background-color`, `border-color`).
- Add subtle press feedback on buttons and controls: `:active { transform: scale(0.97); }` with `transition: transform 160ms var(--ease-out)`.
- Keep hover effects gated behind `@media (hover: hover) and (pointer: fine)` to prevent sticky hover on touch devices.
- Avoid permanent `will-change: transform` unless profiling shows a real 1px shift.

### 3. Mobile-Native Baseline (`mobile-native` + `fix-layout-shift`)
- Remove tap flash: `html { -webkit-tap-highlight-color: transparent; }`.
- Remove legacy tap delay: `button, a, [role="button"] { touch-action: manipulation; }`.
- Prevent long-press selecting button labels: `button, [role="button"] { user-select: none; -webkit-user-select: none; -webkit-touch-callout: none; }`.
- Keep inputs at least `16px` (`1rem`) on mobile to prevent iOS auto-zoom.
- Contain scroll inside drawers/palettes with `overscroll-behavior: contain`.
- Verify layout stability (`fix-layout-shift`) and test touch behavior on real hardware.

### 4. Motion Accessibility
Keep gentle color and opacity transitions under reduced motion while removing movement, scale, and smooth-scroll animations:
```css
@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto !important;
  }
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-property: color, background-color, border-color, opacity, fill, stroke !important;
    transition-duration: 150ms !important;
  }
}
```

### Deliverable: Final Interactive Surface
The page is clear, visually consistent, verified via `impeccable shot` and `impeccable detect`, and tuned with `emilkowalski/skills` for fast, restrained motion and native mobile feel.
