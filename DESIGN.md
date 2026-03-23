# Design System: The Urban Alchemist

## 1. Overview & Creative North Star
**Creative North Star: The Editorial Barista**
This design system moves away from the "transactional" feel of standard e-commerce and toward a high-end digital editorial experience. It is designed to feel like a premium lifestyle magazine—intentional, calm, and curated. 

To break the "template" look, we lean into **Dynamic Asymmetry**. Instead of centering everything, we use the spacing scale to create unexpected pockets of whitespace. Large-scale serif typography should overlap high-quality photography, and content blocks should feel like they are floating on a tactile, paper-like surface rather than locked into a rigid grid.

## 2. Colors: The Tonal Landscape
The palette is rooted in the organic textures of an urban cafe: the depth of a double-shot espresso, the softness of steamed oat milk, and the botanical calm of sage.

### Color Roles
*   **Primary (`#271310`):** Deep Espresso. Used for high-impact text and primary CTAs. It provides the "anchor" for the brand.
*   **Secondary (`#606043`):** Soft Sage. Used for accents, organic shapes, and secondary callouts. It bridges the gap between the dark wood and light airiness.
*   **Surface (`#faf9f8`):** Warm Oat. The "Paper" of our editorial.

### The "No-Line" Rule
Standard 1px borders are strictly prohibited for sectioning. We define boundaries through **Background Shifts** only. To separate a hero from a menu section, transition from `surface` to `surface-container-low`. The shift is felt, not seen as a line.

### Surface Hierarchy & Nesting
Treat the UI as physical layers of fine stationery. 
*   **Base:** `surface` (The desk)
*   **Section:** `surface-container-low` (The tray)
*   **Card:** `surface-container-lowest` (The menu card)
By nesting `lowest` (white) on `low` (off-white), we create a "Natural Lift" that looks professional and custom.

### The Glass & Gradient Rule
For floating navigation or "Quick Add" overlays, use **Glassmorphism**. Apply `surface` at 80% opacity with a `20px` backdrop blur. For primary buttons, apply a subtle linear gradient from `primary` to `primary_container` to give the espresso color a "crema" depth.

## 3. Typography: The Editorial Voice
We contrast the tradition of the serif with the modern efficiency of the sans-serif.

*   **Display & Headlines (`notoSerif`):** This is our "Signature." Use `display-lg` for hero statements. To achieve the editorial look, use tight letter-spacing (-2%) and allow these elements to overlap image containers.
*   **Body & Titles (`manrope`):** The workhorse. `body-lg` (1rem) is the standard for descriptions. It provides a clean, technical counterpoint to the romantic serif.
*   **Labels (`manrope`):** Used for "Origin Notes" or "Roast Level." These should always be uppercase with increased letter-spacing (0.05rem) to feel like a premium label.

## 4. Elevation & Depth
In this system, elevation is a matter of **Tonal Layering**, not heavy dropshadows.

*   **The Layering Principle:** Depth is achieved by stacking. A `surface-container-highest` element should only ever sit on a `surface-container` or lower background.
*   **Ambient Shadows:** If a card must float (e.g., a modal), use a shadow with a 32px blur at 4% opacity, tinted with the `primary` color. It should look like a soft glow of espresso, not a grey smudge.
*   **The "Ghost Border":** If a border is required for accessibility (e.g., an input field), use `outline_variant` at 20% opacity. 100% opaque borders are too "loud" for this aesthetic.

## 5. Components

### Buttons
*   **Primary:** Background: `primary` gradient; Text: `on_primary`. Shape: `DEFAULT` (0.25rem) for a sharp, architectural feel.
*   **Secondary:** Background: `secondary_container`; Text: `on_secondary_container`. 
*   **Tertiary:** No background. Underline using a 2px `secondary` stroke that only spans the width of the text.

### Inputs & Fields
*   **Text Inputs:** Use `surface_container_low` as the background. No bottom line. Label in `label-md`. The focus state should simply be a shift to `surface_container_highest`.

### Cards & Lists
*   **The Divider Ban:** Never use a horizontal line to separate list items. Use the spacing scale (e.g., `spacing-6`) or a subtle background tint (`surface-variant`) for every other row.
*   **Product Cards:** Use `surface-container-lowest`. Images should have a subtle `0.5rem` (lg) corner radius. The typography should be left-aligned with ample whitespace.

### Signature Component: The "Oat" Overlay
A bespoke component for this system: A large, high-quality image of a pastry or coffee, with a `secondary_container` (Sage) chip floating in the top right, and a `display-sm` headline overlapping the bottom left edge of the image.

## 6. Do’s and Don’ts

### Do
*   **Use Asymmetry:** Place a heading on the left and a description on the right with a large gap (`spacing-12`) between them.
*   **Embrace Whitespace:** If a section feels crowded, double the padding using `spacing-16` or `20`.
*   **High-Contrast Scaling:** Pair a very large `display-lg` heading with a very small `label-sm` sub-headline.

### Don't
*   **Don't use 100% Black:** Always use `primary` (#271310) for "black" text. It keeps the warmth of the coffee theme.
*   **Don't use Rounded "Pills":** Stick to the `DEFAULT` (4px) or `lg` (8px) radius. Full circles feel too "techy" and "app-like." We want "boutique."
*   **Don't use Icons for everything:** Rely on typography first. Only use icons if they are thin-stroke (1px) and minimalist.