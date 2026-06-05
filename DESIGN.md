---
name: Professional Operations
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#45464d'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#0051d5'
  on-secondary: '#ffffff'
  secondary-container: '#316bf3'
  on-secondary-container: '#fefcff'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#191c1e'
  on-tertiary-container: '#818486'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#dbe1ff'
  secondary-fixed-dim: '#b4c5ff'
  on-secondary-fixed: '#00174b'
  on-secondary-fixed-variant: '#003ea8'
  tertiary-fixed: '#e0e3e5'
  tertiary-fixed-dim: '#c4c7c9'
  on-tertiary-fixed: '#191c1e'
  on-tertiary-fixed-variant: '#444749'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 30px
    fontWeight: '700'
    lineHeight: 38px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
  mono-data:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  container-max-width: 1440px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 32px
  table-cell-padding: 12px 16px
---

## Brand & Style
The design system focuses on **Functional Modernism**. It is tailored for human resource professionals and finance administrators who require high-density data visualization without cognitive fatigue. The brand personality is dependable, precise, and systematic.

The style avoids unnecessary decoration, favoring a **Corporate Modern** approach. It utilizes a structured hierarchy, subtle tonal layering, and high-contrast status indicators to ensure that the user's focus remains on accuracy and operational efficiency. The emotional response is one of organized control and professional trust.

## Colors
The palette is anchored in **Slate Blue** and **Deep Navy** to convey authority and reliability. 

- **Primary (#0F172A):** Used for core navigation, headings, and high-emphasis text to provide a solid visual anchor.
- **Secondary (#2563EB):** The "Action Blue," used for primary buttons, active states, and focus indicators.
- **Neutrals:** A range of slate greys is used for borders, secondary text, and iconography to maintain a clean, organized interface.
- **Functional Colors:** High-saturation greens and reds are reserved strictly for attendance status and payroll alerts, ensuring critical information is immediately scannable in dense tables.

## Typography
This design system utilizes **Inter** for its exceptional legibility and neutral tone. It is optimized for screen performance, specifically for reading small-scale data.

- **Data Density:** For financial figures and payroll calculations, a tabular-nums setting is preferred. In specific high-precision modules, **JetBrains Mono** is utilized for numerical data to ensure column alignment and character distinction.
- **Hierarchy:** Strong weight differentiation (700 for headers vs 400 for body) is used to separate UI structure from user content.
- **Scale:** Typographic sizes are kept conservative to allow more data to be visible on the screen simultaneously.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy for management dashboards, ensuring that data tables maintain consistent widths for better scanability.

- **Grid:** A 12-column grid is used for dashboard layouts. Data-heavy views utilize a "Full-Width Container" with 32px side margins on desktop.
- **Rhythm:** An 8px/4px base unit system governs all padding and margins. 
- **Density:** The system supports a "Compact" mode for large tables where vertical padding is reduced from 12px to 8px to maximize row visibility.
- **Breakpoints:** 
  - Mobile: 0-767px (Single column, 16px margins).
  - Tablet: 768px-1279px (Reduced sidebars, 24px margins).
  - Desktop: 1280px+ (Standard 12-column, 32px margins).

## Elevation & Depth
Depth is created through **Tonal Layers** rather than heavy shadows, maintaining a clean and professional aesthetic.

- **Surface Levels:** The background uses the Tertiary color (#F8FAFC). Content cards and table containers use pure White (#FFFFFF) to pop against the background.
- **Outlines:** Low-contrast 1px borders in Slate-200 (#E2E8F0) are used to define table cells and input fields.
- **Subtle Elevation:** Only interactive overlays (Modals, Popovers, Dropdowns) use a soft ambient shadow (Blur 12px, 10% Opacity) to signify they are in a different z-index.
- **Active State:** Selected navigation items or table rows use a subtle tint of Action Blue (5% opacity) rather than a shadow.

## Shapes
The shape language is **Soft and Precise**. A 0.25rem (4px) base radius is applied to standard components like inputs and buttons to feel modern without losing a sense of formal structure.

- **Small Components (Tags/Chips):** Use `rounded-lg` (8px) to distinguish them from larger structural elements.
- **Main Containers:** Large cards and modals use `rounded-xl` (12px) for a sophisticated, finished appearance.
- **Interactive States:** Focus rings follow the shape of the element with a 2px offset.

## Components
- **Buttons:** Primary buttons are solid Blue-600. Secondary buttons use a Slate-200 outline. Ghost buttons are used for table actions to keep the UI clean.
- **Status Chips:** Small, low-saturation backgrounds with high-saturation text (e.g., Light green bg with Dark green text for "Present").
- **Data Tables:** The most critical component. Features include sticky headers, zebra-striping on hover, and monospaced numerical columns for payroll figures.
- **Input Fields:** Use 1px Slate-300 borders that shift to Blue-600 on focus. Validation states (Error/Success) must include both a color shift and a supporting icon for accessibility.
- **Progress Indicators:** Linear bars are used for automated payroll calculation status, using a smooth transition animation to provide feedback on background tasks.
- **Summary Cards:** Large metric displays (e.g., "Total Payroll this Month") use Display-LG typography for the primary figure with a secondary label for context.