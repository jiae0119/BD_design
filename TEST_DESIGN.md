# Design System Strategy: Celestial Warmth

## 1. Overview & Creative North Star

**Creative North Star: "The Cosmic Storybook"**

This design system rejects the cold, sterile vacuum often associated with space-themed UI. Instead, it creates a "Cosmic Storybook" experience—a digital environment that feels hand-illustrated, tactile, and deeply comforting. We achieve this by moving away from the rigid, grid-heavy "tech" look and embracing **intentional asymmetry, organic layering, and atmospheric depth.**

The UI should feel like a series of hills and celestial bodies overlapping in the night sky. We break the template by using exaggerated typography scales and generous, "breathing" white space that mimics the vastness of the cosmos, grounded by the warmth of a terracotta campfire.

---

## 2. Colors

The palette is built on the contrast between the infinite depth of the `background` (`#060e20`) and the glowing warmth of the `primary` golden yellow (`#ffd574`).

*   **The "No-Line" Rule:** Under no circumstances are 1px solid borders to be used for sectioning. Structural boundaries must be defined solely by color shifts. For example, a card using `surface-container-high` should sit directly on a `surface` background. The change in tonal value provides the "edge," mirroring how the hills in our inspiration image are defined by color, not outlines.
*   **Surface Hierarchy & Nesting:** Treat the UI as physical layers of velvet. 
    *   `surface-container-lowest` (#000000): Deepest background recesses.
    *   `surface` (#060e20): The standard canvas.
    *   `surface-container-highest` (#142449): The topmost "shelf" for active content.
*   **The "Glass & Gradient" Rule:** Floating elements (like navigation bars or hovering modals) must use Glassmorphism. Apply a 20% opacity to `surface-bright` with a 16px backdrop-blur. 
*   **Signature Textures:** For high-impact areas (Hero sections, Primary CTAs), use a subtle radial gradient transitioning from `primary` (#ffd574) to `primary-container` (#fdc425) at a 45-degree angle. This simulates the "starlight glow" seen in the inspiration image.

---

## 3. Typography

We utilize two friendly, rounded sans-serifs that bridge the gap between editorial sophistication and storybook approachability.

*   **Display & Headlines (Plus Jakarta Sans):** These are our "Star" elements. Use `display-lg` (3.5rem) with tight letter-spacing for high-impact editorial moments. The rounded terminals of Jakarta Sans echo the soft curves of the crescent moon.
*   **Body & Labels (Be Vietnam Pro):** Chosen for its exceptional legibility and warmth. `body-lg` (1rem) should be used for storytelling content, while `label-md` is reserved for micro-copy, always set in `on-surface-variant` to maintain a calm visual hierarchy.
*   **The Editorial Tilt:** In hero sections, pair a `display-md` headline with a significantly smaller `title-sm` eyebrow text in `secondary` (terracotta) for a sophisticated, boutique feel.

---

## 4. Elevation & Depth

In this design system, depth is "felt" through light and shadow, not "seen" through lines.

*   **The Layering Principle:** Avoid drop shadows for standard cards. Instead, use "Tonal Lifting." Place a `surface-container-low` card on a `surface` background. The 2-3% difference in value creates a soft, natural lift.
*   **Ambient Shadows:** For elevated elements like floating action buttons or menus, use an "Ambient Glow."
    *   **Shadow Color:** `surface-container-lowest` at 10% opacity.
    *   **Blur:** 40px to 60px (extra-diffused).
    *   **Spread:** -5px (to keep the shadow tucked under the element).
*   **The "Ghost Border" Fallback:** If a layout requires a container for accessibility, use a "Ghost Border": `outline-variant` (#38476d) at **15% opacity**. This provides a whisper of a boundary without breaking the serene flow.

---

## 5. Components

### Buttons
*   **Primary:** Solid `primary` (#ffd574) with `on-primary` (#624900) text. Use `full` (pill) roundedness. Add a subtle outer glow (0px 0px 12px) using the `primary` color at 30% opacity on hover.
*   **Secondary:** `surface-variant` background with `on-surface` text. No border.

### Cards & Lists
*   **No Dividers:** Forbid the use of horizontal rules. Use a `1.5rem` (md) or `2rem` (lg) vertical gap between list items to create separation.
*   **Soft Corners:** All cards must use `xl` (3rem) or `lg` (2rem) corner radius to mimic the organic, rolling hills of the inspiration image.

### Input Fields
*   **Style:** Minimalist. Use `surface-container-low` as the background. On focus, the background shifts to `surface-container-high` with a `primary` "glow" (not a sharp border).

### Signature Component: The "Star-Chip"
*   Small selection chips that use `surface-container-highest` with a tiny `primary` dot (2px) to the left of the label, mimicking a star in the night sky.

---

## 6. Do's and Don'ts

### Do
*   **Do** use asymmetrical layouts. Place imagery off-center to mimic the wandering moon and stars.
*   **Do** use `secondary` (terracotta) and `tertiary` (forest green) for meaningful accents, like success states or category tags, to keep the palette grounded in nature.
*   **Do** embrace large margins. The "Cosmic" feel comes from the space between the stars.

### Don't
*   **Don't** use 100% black or 100% white. Use `surface-container-lowest` and `on-background` to maintain the "muted storybook" tone.
*   **Don't** use sharp corners. Nothing in this system should be sharper than the `sm` (0.5rem) radius.
*   **Don't** use "Pop" animations. All transitions should be slow, eased-out (e.g., `cubic-bezier(0.4, 0, 0.2, 1)`), lasting between 300ms and 500ms to maintain the "Calm" mood.