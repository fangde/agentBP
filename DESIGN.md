---
name: Precision Tech
colors:
  surface: '#08132a'
  surface-dim: '#08132a'
  surface-bright: '#2f3952'
  surface-container-lowest: '#030d25'
  surface-container-low: '#101b33'
  surface-container: '#151f37'
  surface-container-high: '#1f2942'
  surface-container-highest: '#2a344d'
  on-surface: '#d9e2ff'
  on-surface-variant: '#c5c6cd'
  inverse-surface: '#d9e2ff'
  inverse-on-surface: '#263049'
  outline: '#8f9097'
  outline-variant: '#44474d'
  surface-tint: '#b9c7e4'
  primary: '#b9c7e4'
  on-primary: '#233148'
  primary-container: '#0a192f'
  on-primary-container: '#74829d'
  inverse-primary: '#515f78'
  secondary: '#41e4c0'
  on-secondary: '#00382d'
  secondary-container: '#00c7a5'
  on-secondary-container: '#004d3f'
  tertiary: '#b6c6ed'
  on-tertiary: '#20304f'
  tertiary-container: '#061836'
  on-tertiary-container: '#7282a5'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#b9c7e4'
  on-primary-fixed: '#0d1c32'
  on-primary-fixed-variant: '#39475f'
  secondary-fixed: '#5ffbd6'
  secondary-fixed-dim: '#38debb'
  on-secondary-fixed: '#002019'
  on-secondary-fixed-variant: '#005142'
  tertiary-fixed: '#d8e2ff'
  tertiary-fixed-dim: '#b6c6ed'
  on-tertiary-fixed: '#091b39'
  on-tertiary-fixed-variant: '#374767'
  background: '#08132a'
  on-background: '#d9e2ff'
  surface-variant: '#2a344d'
typography:
  headline-lg:
    fontFamily: Geist
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Geist
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  body-sm:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 10px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.1em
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
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
---

## Brand & Style

This design system is built for an elite, AI-driven financial environment where clarity and trust are paramount. The aesthetic, "Precision Tech," merges high-density data visualization with a minimalist, high-contrast interface. It evokes the feeling of a sophisticated command center—efficient, exclusive, and revolutionary.

The style leverages a blend of **Minimalism** and **Glassmorphism**. By using deep background layers and semi-transparent surfaces, the interface creates a sense of immense digital depth. It avoids unnecessary decoration, relying instead on thin, technical lines and intentional whitespace to direct the user's focus toward critical financial insights and AI-generated signals.

## Colors

The color palette is anchored by **Deep Midnight Blue**, providing a stable, high-trust foundation that reduces eye strain during long periods of data analysis. **Signal Teal** serves as the primary action and state color, acting as a "digital pulse" that draws attention to active AI agents, successful transactions, and key metrics.

Neutrals are skewed toward cool grays and "Slate Whites" to maintain a cohesive technical atmosphere. Use transparency heavily for borders and overlays—this allows the Signal Teal to glow naturally against the dark backdrop without feeling jarring.

## Typography

This design system utilizes **Geist** for its core typography due to its exceptional legibility and technical purity. Its geometric construction aligns with the "Precision Tech" narrative. For data-heavy labels and monospaced values, **JetBrains Mono** is introduced to provide a distinct visual "code" for financial figures and AI status logs.

Hierarchy is established through tight line-heights on large headlines and generous tracking on small labels. Headlines should remain impactful and concise, while body text maintains a comfortable reading rhythm against the dark background.

## Layout & Spacing

The layout employs a **12-column fluid grid** for desktop, optimized for high-density dashboards. A strict 4px/8px incremental spacing scale ensures mathematical consistency across all components.

- **Desktop:** 64px side margins with 24px gutters. Content should feel expansive yet structured.
- **Tablet:** 32px side margins. Columns may collapse to an 8-column layout for complex data tables.
- **Mobile:** 20px side margins with a 4-column layout. Large data visualizations should transition to simplified, vertical sparklines or summary cards.

Whitespace is used strategically as a separator in place of heavy lines, maintaining the minimalist aesthetic.

## Elevation & Depth

Depth in this design system is achieved through **Backdrop Blurs** and **Tonal Layering** rather than traditional drop shadows.

1.  **Level 0 (Base):** Deep Midnight Blue (#0A192F).
2.  **Level 1 (Cards/Panels):** Surface Navy (#112240) with a 1px "Signal Teal" border at 10% opacity.
3.  **Level 2 (Modals/Overlays):** Glassmorphic surfaces using a 70% opacity background and a 12px backdrop blur.
4.  **Level 3 (Popovers):** Sharp, high-contrast surfaces with a subtle outer glow of Signal Teal (#64FFDA) at 5% opacity to simulate light emitting from the screen.

Lines should always be 1px thick, representing technical precision and data accuracy.

## Shapes

The shape language is "Soft-Technical." A standard **0.25rem (4px)** radius is applied to buttons, inputs, and cards. This provides just enough approachable softness to prevent the UI from feeling hostile, while remaining sharp enough to feel like a high-performance tool.

Larger containers like main content areas may use an **8px (rounded-lg)** radius to clearly define major sections of the application. Status indicators and small utility tags (chips) should remain slightly more rounded to contrast against the rigid grid.

## Components

### Buttons
Primary buttons use a solid **Signal Teal** fill with black text for maximum contrast. Secondary buttons utilize a "ghost" style: 1px teal border with teal text. Hover states should feature a subtle outer glow (#64FFDA) to indicate energy and interaction.

### Input Fields
Inputs are minimalist: a 1px bottom border in a muted neutral, which transitions to a full teal outline upon focus. Placeholders should be low-contrast to keep the focus on user-entered data.

### Cards & Containers
Cards should use the Level 1 surface treatment. For AI-recommended insights, use a subtle gradient border transition from Signal Teal to transparent to highlight the "intelligence" of the content.

### Data Tables
Tables are the heart of the system. Use "JetBrains Mono" for all numerical data. Remove all vertical dividers; use subtle horizontal lines (1px, 5% opacity) and alternating row highlights to maintain horizontal scanning speed.

### AI Status Indicators
Micro-interactions are essential here. Use a pulsing Signal Teal dot to indicate an active "AgentFA" process. Lines and icons should animate with "Spring" easing to feel responsive and alive.