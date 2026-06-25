---
name: Sasha School of Life
colors:
  surface: '#fef7ff'
  surface-dim: '#ded7e4'
  surface-bright: '#fef7ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f8f1fe'
  surface-container: '#f3ebf8'
  surface-container-high: '#ede5f3'
  surface-container-highest: '#e7e0ed'
  on-surface: '#1d1a23'
  on-surface-variant: '#494454'
  inverse-surface: '#322f39'
  inverse-on-surface: '#f5eefb'
  outline: '#7b7486'
  outline-variant: '#cbc3d7'
  surface-tint: '#6d3bd7'
  primary: '#6b38d4'
  on-primary: '#ffffff'
  primary-container: '#8455ef'
  on-primary-container: '#fffbff'
  inverse-primary: '#d0bcff'
  secondary: '#765469'
  on-secondary: '#ffffff'
  secondary-container: '#fdd0ea'
  on-secondary-container: '#79576c'
  tertiary: '#4d5e6c'
  on-tertiary: '#ffffff'
  tertiary-container: '#657785'
  on-tertiary-container: '#fcfcff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e9ddff'
  primary-fixed-dim: '#d0bcff'
  on-primary-fixed: '#23005c'
  on-primary-fixed-variant: '#5516be'
  secondary-fixed: '#ffd8ed'
  secondary-fixed-dim: '#e5bad3'
  on-secondary-fixed: '#2c1325'
  on-secondary-fixed-variant: '#5c3d51'
  tertiary-fixed: '#d3e5f6'
  tertiary-fixed-dim: '#b7c9d9'
  on-tertiary-fixed: '#0c1d29'
  on-tertiary-fixed-variant: '#384956'
  background: '#fef7ff'
  on-background: '#1d1a23'
  surface-variant: '#e7e0ed'
typography:
  display-lg:
    fontFamily: Quicksand
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Quicksand
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Quicksand
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: DM Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: 0.01em
  body-md:
    fontFamily: DM Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: DM Sans
    fontSize: 13px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 48px
  cloud-overlap: -40px
---

## Brand & Style
The brand personality is ethereal, nurturing, and sophisticated—a "Dreamscape for Discovery." It aims to evoke a sense of wonder and safety, mirroring the Montessori philosophy of self-directed growth in a beautiful, curated environment. The target audience is discerning parents who value both academic excellence and emotional intelligence.

The design style is a hybrid of **Minimalism** and **Glassmorphism**, leaning heavily into a "Soft-Tactile" aesthetic. It utilizes generous white space, organic "cloud" shapes, and translucent layers to create a sense of depth without weight. Hand-drawn notebook sketches add a human, artisanal touch that balances the modern digital interface.

## Colors
The palette is rooted in **Warm Ivory (#FFFBF7)** to provide a canvas that feels more organic and high-end than pure digital white. **Lavender Purple (#8B5CF6)** serves as the primary anchor for actions and brand identity.

Supporting colors are used as functional accents: **Sky Blue** for calm/trust, **Mint Green** for growth, and **Butter Yellow** for energy/play. All colors should be used in low-saturation "dreamy" states, often applied as soft background washes or semi-transparent gradients rather than solid blocks.

## Typography
The typography strategy pairs the rounded, friendly geometry of **Quicksand** for headings with the understated sophistication of **DM Sans** for body text. 

Headings should be treated with generous top margins to maintain an airy feel. Large display text may occasionally use a "watercolor" gradient mask using the Primary to Secondary color tokens. Body text should maintain a slightly increased letter spacing (0.01em - 0.02em) to enhance the "premium minimal" aesthetic and ensure effortless readability.

## Layout & Spacing
The layout follows a **Fixed Grid** model for content containers, centered on the screen, while background "cloud" elements and decorative doodles are permitted to break the grid and bleed off-canvas. 

The rhythm is intentionally loose. Avoid tight clusters of information; instead, use vertical padding (80px - 120px between sections) to allow the design to "breathe." Section transitions should use curved dividers or "floating cloud" SVG paths rather than straight horizontal lines to maintain the organic, hand-crafted visual narrative.

## Elevation & Depth
Depth is achieved through **Glassmorphism** and soft, tinted shadows.
- **Level 1 (Base):** Warm Ivory background with subtle watercolor gradient washes.
- **Level 2 (Cards):** Cloud White with 60% opacity, a 1px white border, and a 20px backdrop blur.
- **Level 3 (Interactive):** Elevated glass cards with a "Lavender-tinted" shadow (e.g., `0 10px 30px rgba(139, 92, 246, 0.1)`).

Shadows should never be black or harsh grey; they must always carry a hint of the brand's lavender or peach hues to maintain the "dreamy" atmosphere.

## Shapes
The shape language is strictly **organic and circular**. There are no sharp corners in the design system. 
- UI components use a minimum radius of `1.5rem` (24px).
- Images should be masked using "Cloud" shapes (irregular 3-5 node blobs) rather than standard rectangles.
- Doodles (stars, hearts, paper planes) should appear as if sketched with a thin (1px to 1.5px) pastel-colored pencil, featuring slight imperfections to emphasize the Montessori "hand-on" philosophy.

## Components
- **Buttons:** All buttons are capsule/pill-shaped. The Primary button uses a linear gradient from `#8B5CF6` to `#C4B5FD` with a subtle white drop shadow. The Secondary button is white with a 1.5px Soft Lilac border.
- **Navbar:** A floating, transparent glass pill. It should feature a `backdrop-filter: blur(12px)` and sit 24px from the top of the viewport.
- **Glassmorphism Cards:** Used for testimonials and program features. On hover, cards should lift slightly (translateY -4px) and the border-opacity should increase.
- **Timeline:** A vertical or horizontal path using a dashed Lavender line. Milestones are marked by "Sparkle" or "Star" doodles instead of standard dots.
- **Input Fields:** Soft Ivory background with a 1px Blush Pink border that glows Lavender when focused.
- **Chips/Tags:** Small pill-shaped badges in Sky Blue or Mint Green with dark-tone text of the same hue for high-contrast accessibility.