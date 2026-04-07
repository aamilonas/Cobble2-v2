# Design System Strategy: Clinical Precision & Editorial Depth

## 1. Overview & Creative North Star: "The Synthetic Laboratory"
The Creative North Star for this design system is **The Synthetic Laboratory**. It represents a fusion of high-end clinical research and aggressive modern tech. We are moving away from the "friendly SaaS" look toward a high-fidelity, editorial aesthetic that feels engineered rather than merely "designed."

To break the "template" look, we employ **Intentional Asymmetry**. Hero sections should utilize massive typographic scales paired with tight, technical letter-spacing. Layouts should feel like a premium printed journal, using overlapping elements and unconventional white space to guide the eye, rather than rigid, boxed-in grids.

---

## 2. Colors: Tonal Architecture
The palette is rooted in deep obsidian tones and precision blues. Our goal is to create a hierarchy through luminescence and depth, not through borders.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders for sectioning or containment. Boundaries must be defined solely through:
1.  **Background Color Shifts:** Placing a `surface_container_low` section atop a `surface` background.
2.  **Tonal Transitions:** Using subtle shifts in the neutral scale to signal the end of a content block.

### Surface Hierarchy & Nesting
Treat the UI as a physical stack of technical materials.
*   **Base Layer:** `surface` (#121415)
*   **In-set Content:** `surface_container_low` (#1a1c1d)
*   **Floating Elements:** `surface_container_highest` (#333536)

### The "Glass & Gradient" Rule
To escape the "flat" look, apply **Glassmorphism** to floating navbars and modals. Use semi-transparent surface tokens with a `backdrop-filter: blur(20px)`. 

### Signature Textures
Main CTAs and primary focal points should utilize a subtle linear gradient:
*   **From:** `primary_container` (#3B5BDB) 
*   **To:** `primary` (#B8C3FF) at a 135-degree angle.
This adds a "glow" effect that feels like a backlit liquid crystal display.

---

## 3. Typography: Technical Authority
We use a high-contrast pairing to balance technicality with readability. **Space Grotesk** (serving as our display face) provides a brutalist, wide-tracking precision, while **Inter** ensures high-legibility for data.

*   **Display & Headlines (Space Grotesk):** Tight letter-spacing (`-0.04em`) and bold weights. This creates a "blocky," authoritative feel seen in premium tech journals.
*   **Body & Labels (Inter):** Standard tracking for maximum legibility in complex data environments.
*   **Visual Hierarchy:** The massive delta between `display-lg` (3.5rem) and `body-md` (0.875rem) is intentional. It creates a "heroic" scale that demands attention.

---

## 4. Elevation & Depth: Tonal Layering
Traditional shadows are often a crutch for poor layout. In this system, depth is earned through contrast.

*   **The Layering Principle:** Stack `surface_container_lowest` cards on a `surface_container_low` section. This creates a "natural lift" that feels integrated into the architecture.
*   **Ambient Shadows:** If a floating element (like a dropdown) requires a shadow, use:
    *   `blur: 40px`, `spread: -5px`, `opacity: 6%`.
    *   The shadow color must be a tinted version of `on_surface` (deep blue-grey) rather than pure black.
*   **The "Ghost Border" Fallback:** If accessibility requires a stroke, use `outline_variant` at **15% opacity**. Anything more is considered visual noise.

---

## 5. Components: Engineered Primitives

### Buttons
*   **Primary:** High-gloss gradient (`primary_container` to `primary`). No border. `md` roundedness (0.375rem).
*   **Secondary:** `surface_container_highest` background with `on_surface` text.
*   **Tertiary:** Ghost style. No background, `label-md` typography, subtle underline on hover only.

### Cards & Lists
*   **The Divider Ban:** Strictly forbid the use of horizontal rules (`<hr>`). Separate list items using 12px – 16px of vertical white space or a subtle background hover state using `surface_bright`.
*   **Architecture:** Use `surface_container_low` for the card body. On hover, transition to `surface_container_high`.

### Input Fields
*   **Styling:** Background-only inputs using `surface_container_highest`. 
*   **Active State:** Instead of a thick border, use a 1px "Ghost Border" of `primary` at 40% opacity and a subtle outer glow using the `surface_tint`.

### Technical Chips
*   Used for metadata or status. Use `secondary_container` with `on_secondary_container` text. Keep corners at `full` (9999px) to contrast against the sharper `md` corners of the rest of the UI.

---

## 6. Do’s and Don’ts

### Do
*   **DO** use whitespace as a functional tool. If elements feel crowded, increase the margin rather than adding a border.
*   **DO** use `Space Grotesk` for all numerical data in headers to emphasize the "Clinical" feel.
*   **DO** use `backdrop-blur` on all overlays to maintain a sense of environmental context.

### Don’t
*   **DON'T** use 100% opaque borders. They break the fluid, high-end "Synthetic" feel.
*   **DON'T** use standard "drop shadows" (e.g., 0px 2px 4px black). It looks dated and cheap.
*   **DON'T** mix the roundedness scales. If a container is `xl`, internal elements should be `md` or `sm` to maintain nested geometry.
*   **DON'T** use pure #000000. Use `surface_container_lowest` (#0c0e0f) for the deepest blacks to maintain tonal depth.