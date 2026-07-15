---
name: Status Utility
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#4c4546'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#7e7576'
  outline-variant: '#cfc4c5'
  surface-tint: '#5e5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1b1b1b'
  on-primary-container: '#848484'
  inverse-primary: '#c6c6c6'
  secondary: '#505f76'
  on-secondary: '#ffffff'
  secondary-container: '#d0e1fb'
  on-secondary-container: '#54647a'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#1b1b1b'
  on-tertiary-container: '#848484'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c6'
  on-primary-fixed: '#1b1b1b'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#d3e4fe'
  secondary-fixed-dim: '#b7c8e1'
  on-secondary-fixed: '#0b1c30'
  on-secondary-fixed-variant: '#38485d'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c6'
  on-tertiary-fixed: '#1b1b1b'
  on-tertiary-fixed-variant: '#474747'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  display:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 30px
    fontWeight: '600'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-mono:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
  caption:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  container-max: 800px
  gutter: 20px
---

## Brand & Style
The design system is built on a foundation of **Utilitarian Minimalism**. It prioritizes immediate information density and technical clarity over decorative flair. The brand personality is objective, reliable, and transparent, aimed at DevOps engineers and systems administrators who require high-signal, low-noise monitoring.

The aesthetic draws from modern developer tools: a neutral grayscale core punctuated by high-chroma functional colors. It avoids shadows and depth in favor of a flat, structured interface where hierarchy is established through intentional spacing, hairline borders, and typographic scale. The emotional response is one of calm control and professional precision.

## Colors
This design system utilizes a high-contrast neutral palette. The background is kept pristine to allow status indicators to "pop" with maximum visibility.

- **Primary & Neutrals**: Pure black (#000000) for text and primary UI elements ensures maximum legibility. The grayscale ramp (Slate/Zinc) is used for secondary information and structural borders.
- **Functional Palette**: Success, Warning, and Error colors are saturated and distinct. They are the only high-chroma elements allowed in the interface, ensuring the user's eye is immediately drawn to system health changes.
- **Surfaces**: Use subtle off-white or very light gray for container backgrounds to create soft separation without the need for shadows.

## Typography
Typography is the primary driver of the layout. **Inter** is used for all functional text due to its exceptional legibility and systematic feel. **JetBrains Mono** is introduced as a secondary font for technical data points, timestamps, and status codes to reinforce the utility aesthetic.

- **Scale**: Large display sizes are reserved for the "Global System Status" to provide an immediate "All Systems Go" or "Outage" signal.
- **Weight**: Use SemiBold (600) for headers to create clear section breaks. Use Regular (400) for all body content to maintain a clean, airy feel.
- **Utility Labels**: Use `label-mono` in uppercase for metadata like "LAST UPDATED" or "LATENCY" to distinguish them from human-readable content.

## Layout & Spacing
The layout follows a **Fixed Center-Column** model. Monitoring data is most effective when scanned vertically in a constrained width, preventing eye fatigue on ultra-wide displays.

- **Alignment**: Center-aligned core status component for high-level overview, transitioning to left-aligned lists for individual service details.
- **Rhythm**: A 4px baseline grid ensures tight alignment. Use `xl` (48px) spacing between major sections (Status Header vs. Service List) to create an "airy" feel that prevents the UI from feeling cluttered.
- **Responsive**: On mobile, margins shrink to `md` (16px), and the `container-max` width becomes fluid to the screen edge.

## Elevation & Depth
This design system avoids traditional shadows. Depth is communicated through **Tonal Layering** and **Low-Contrast Outlines**.

- **Level 0 (Background)**: The main canvas is pure white or the primary neutral light.
- **Level 1 (Containers)**: Use a 1px solid border (#E2E8F0) to define sections. No shadow is applied.
- **Interactions**: On hover, a "ghost" effect is used—changing the background of a list item to a very subtle gray (#F1F5F9) rather than lifting it off the page.
- **Focus**: High-visibility 2px solid primary-color rings are used for keyboard navigation and active input states.

## Shapes
The shape language is "Soft-Technical." Elements use a small 4px (0.25rem) radius to feel modern and polished while maintaining the structural rigidity of a professional tool.

- **Standard Elements**: Buttons and Input fields use the base 4px radius.
- **Indicators**: Status dots (pills) for service health should be circular (pill-shaped) to distinguish them from structural square elements.
- **Separators**: Use horizontal hairlines (1px) to divide list items, extending to the edge of the container.

## Components
- **Status Badges**: Small, high-contrast badges. `Success` uses a light green background with dark green text. Do not use icons unless they are necessary for accessibility (e.g., a checkmark or cross).
- **Service Lists**: Each service is a row with a label, a sparkline (mini-graph), and a status indicator. Rows should have ample vertical padding (16px) to maintain the airy aesthetic.
- **Buttons**: Primary buttons are solid black with white text. Secondary buttons are outlined with 1px slate borders.
- **Sparklines**: Minimalist line graphs without axes or labels, used to show 24-hour uptime trends. Use a 1.5px stroke width.
- **Input Fields**: Flat with a 1px border. On focus, the border turns black. No inner shadows.
- **Cards**: Minimalist containers used only for grouping related services. They should have a 1px border and no shadow.