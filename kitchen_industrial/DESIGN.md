---
name: Kitchen Industrial
colors:
  surface: '#121414'
  surface-dim: '#121414'
  surface-bright: '#38393a'
  surface-container-lowest: '#0c0f0f'
  surface-container-low: '#1a1c1c'
  surface-container: '#1e2020'
  surface-container-high: '#282a2b'
  surface-container-highest: '#333535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#ebbbb4'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#b18780'
  outline-variant: '#603e39'
  surface-tint: '#ffb4a8'
  primary: '#ffb4a8'
  on-primary: '#690100'
  primary-container: '#ff5540'
  on-primary-container: '#5c0000'
  inverse-primary: '#c00100'
  secondary: '#a7ccdb'
  on-secondary: '#0c3541'
  secondary-container: '#274b58'
  on-secondary-container: '#96bbc9'
  tertiary: '#b1cbd5'
  on-tertiary: '#1b343c'
  tertiary-container: '#7c959e'
  on-tertiary-container: '#142d35'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad4'
  primary-fixed-dim: '#ffb4a8'
  on-primary-fixed: '#410000'
  on-primary-fixed-variant: '#930100'
  secondary-fixed: '#c3e8f8'
  secondary-fixed-dim: '#a7ccdb'
  on-secondary-fixed: '#001f28'
  on-secondary-fixed-variant: '#274b58'
  tertiary-fixed: '#cde7f1'
  tertiary-fixed-dim: '#b1cbd5'
  on-tertiary-fixed: '#041f26'
  on-tertiary-fixed-variant: '#324a53'
  background: '#121414'
  on-background: '#e2e2e2'
  surface-variant: '#333535'
typography:
  headline-xl:
    fontFamily: Epilogue
    fontSize: 72px
    fontWeight: '900'
    lineHeight: '1.0'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Epilogue
    fontSize: 40px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Epilogue
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.2'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-bold:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1.0'
    letterSpacing: 0.1em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.0'
spacing:
  unit: 4px
  gutter: 16px
  margin: 24px
  stack-sm: 8px
  stack-md: 24px
  stack-lg: 48px
---

## Brand & Style

This design system draws its energy from the high-pressure, high-heat environment of professional kitchens merged with the raw, uncompromising aesthetic of street culture. It is built for a "Clan"—a tight-knit community that values utility, durability, and underground exclusivity.

The visual style is **Neo-Brutalism with Industrial Utility**. This is achieved through:
- **Raw Materiality:** Using textures like brushed steel, carbonized charcoal, and concrete grain.
- **Urgent Hierarchy:** Information is treated like a kitchen ticket—clear, prioritized, and immediate.
- **Anti-Polished Finish:** Avoiding soft gradients or rounded comforts in favor of sharp angles and high-contrast impact.
- **Gritty Underground Vibe:** Leveraging "overprint" effects and technical stencils to evoke the feeling of a late-night street crew.

## Colors

The palette is anchored in a dark, atmospheric "Kitchen Midnight." The primary background is a deep, technical teal that provides more depth and a slightly more "fueled" industrial feel than a standard black.

- **Primary Red (#FF0000):** This is the heat. Used exclusively for critical actions, alerts, and brand signatures. It must "vibrate" against the dark background.
- **The Deep (Backgrounds):** Use the secondary technical teal (#123945) for the base and the tertiary dark charcoal (#122B33) for surface elevations (containers).
- **The Signal (Typography):** Pure white or off-white (#F4F4F4) for maximum readability.
- **Texture Overlays:** Apply a 3-5% noise or grain texture over the background colors to simulate industrial surfaces.

## Typography

The typography system is split between **expressive impact** and **utilitarian clarity**.

- **Headlines:** Use Epilogue with "Black" or "ExtraBold" weights. Headlines should be tightly tracked (letter-spacing) to feel like a heavy stamp.
- **Body & Labels:** Use Inter for its neutral, technical feel. It balances the aggression of the headlines with functional legibility.
- **Stylistic Touches:** All labels and small metadata should be in uppercase with increased letter spacing, mimicking industrial labeling or technical specifications.

## Layout & Spacing

The layout is a **Rigid Industrial Grid**. It follows a strict 8px rhythm to ensure components feel engineered rather than decorated.

- **Grid Model:** A 12-column fixed grid for desktop, transitioning to a single-column stack for mobile.
- **Borders as Spacers:** Instead of using whitespace to separate sections, use 1px or 2px solid borders in a slightly lighter teal tint to "frame" content.
- **Density:** High density is encouraged. Elements should feel packed and efficient, like a professional workstation.

## Elevation & Depth

This system avoids shadows entirely to maintain its Neo-Brutalistic edge. Depth is communicated through **Tonal Stacking and Bold Outlines**.

- **Level 0 (Base):** Deep secondary teal background (#123945).
- **Level 1 (Surface):** Dark tertiary containers (#122B33) with 1px solid borders (#FFFFFF at 10% opacity).
- **Level 2 (Active):** High-contrast Red fills or thick 3px white borders.
- **Overlays:** Use high-contrast, sharp-edged dividers. If a "blur" is used, it should be a very low-radius "frosted glass" effect restricted to navigation bars.

## Shapes

The shape language is strictly **Sharp (0px)**. 

Every element—buttons, cards, input fields, and images—must have 90-degree corners. This reinforces the industrial, "cut from steel" aesthetic. Do not use border-radius for any component unless it is a functional circle (e.g., a notification badge or a user avatar).

## Components

- **Buttons:** Large, rectangular, and filled with primary Red (#FF0000). Text must be uppercase Black or White depending on legibility. For secondary buttons, use a 2px White border with no fill.
- **Inputs:** Dark teal background (#123945) with a bottom-only 2px white border. Focus state turns the border primary Red.
- **Cards:** No shadows. Use a 1px border. Card headers should have a slightly different background tint to look like "tabs" in a filing system.
- **Chips/Status:** Use rectangular "tags." Red for critical, White for neutral, and Teal for low-priority.
- **Data Tables:** High-density, with thin vertical and horizontal rules. The header row should be primary Red with white text to command attention.
- **Icons:** Use thick-stroke (2px) monolinear icons. Avoid rounded terminals; ends should be butt-capped and sharp.