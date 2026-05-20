---
name: Terracotta & Moss
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1c1b1b'
  on-surface-variant: '#58413d'
  inverse-surface: '#313030'
  inverse-on-surface: '#f3f0ef'
  outline: '#8c716c'
  outline-variant: '#dfbfb9'
  surface-tint: '#a93622'
  primary: '#a63420'
  on-primary: '#ffffff'
  primary-container: '#c74c35'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb4a5'
  secondary: '#3a6753'
  on-secondary: '#ffffff'
  secondary-container: '#baebd1'
  on-secondary-container: '#3e6b57'
  tertiary: '#805200'
  on-tertiary: '#ffffff'
  tertiary-container: '#a16900'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad3'
  primary-fixed-dim: '#ffb4a5'
  on-primary-fixed: '#3f0300'
  on-primary-fixed-variant: '#881e0d'
  secondary-fixed: '#bcedd4'
  secondary-fixed-dim: '#a1d1b9'
  on-secondary-fixed: '#002115'
  on-secondary-fixed-variant: '#214f3d'
  tertiary-fixed: '#ffddb5'
  tertiary-fixed-dim: '#ffb956'
  on-tertiary-fixed: '#2a1800'
  on-tertiary-fixed-variant: '#633f00'
  background: '#fcf9f8'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e1'
typography:
  headline-xl:
    fontFamily: Montserrat
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Montserrat
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.4'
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
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 28px
    fontWeight: '700'
    lineHeight: '1.2'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  gutter-mobile: 16px
  margin-mobile: 20px
  margin-desktop: 80px
---

## Brand & Style
The design system is built for a contemporary African retail experience that balances local warmth with digital-first efficiency. The brand personality is **vibrant, professional, and accessible**, aiming to evoke a sense of community trust and modern convenience.

The visual style follows a **Modern / Minimalist** approach with subtle **Tonal Layering**. It prioritizes high-quality product imagery and clean whitespace, ensuring the interface remains fast and uncluttered on mobile devices. By mixing a professional structural foundation with an earthy, high-contrast palette, the design system creates an environment that feels both sophisticated and rooted in local identity.

## Colors
The palette is inspired by the natural landscape and urban energy of the continent. 
- **Primary (Terracotta):** Used for branding elements and primary buttons to evoke warmth and earthiness.
- **Secondary (Deep Green):** Used for success states and secondary navigation, providing a grounded, professional contrast.
- **Tertiary (Golden Yellow):** Reserved for highlights, ratings, and promotional badges to add a vibrant "pop."
- **Action (WhatsApp Green):** A specific functional color used exclusively for direct-to-merchant ordering and support.
- **Neutrals:** Crisp white and light "sand" off-whites form the backdrop, while charcoal provides high-legibility for body text.

## Typography
The design system utilizes a two-font pairing strategy to maximize both character and utility. **Montserrat** is the display face, providing a friendly, geometric, and bold presence for headings. **Inter** is used for all body text, UI labels, and data, selected for its exceptional legibility on small mobile screens and high-density information layouts. 

Hierarchy is established through weight and size rather than excessive color. Mobile-specific headline overrides ensure that product titles and page headers remain impactful without forcing horizontal scrolling or awkward line breaks.

## Layout & Spacing
This design system employs a **Fluid Grid** model based on an 8px square rhythm. 

- **Mobile (Default):** 4-column layout with 16px gutters and 20px side margins. This ensures content remains readable even on narrow devices.
- **Desktop:** 12-column layout with a maximum container width of 1280px to prevent excessive eye travel.

Spacing between related elements (like a label and an input) should use `xs` or `base`, while spacing between distinct sections should use `lg`. The "mobile-first" philosophy dictates that all layouts must be functional on a 360px width before being scaled up.

## Elevation & Depth
Visual hierarchy is achieved through a combination of **Tonal Layers** and **Ambient Shadows**. 

The base background is a soft off-white. Cards and primary surfaces use a pure white background to lift them off the base. Depth is reinforced by soft, diffused shadows with a slight warm tint (`rgba(45, 20, 0, 0.05)`) to maintain the earthy feel. 

Interactive elements like buttons use a slightly crisper shadow on hover to indicate clickability. Overlay elements (modals, bottom sheets) utilize a 20% backdrop blur to maintain context while focusing user attention.

## Shapes
The shape language is consistently **Rounded**, reflecting a friendly and modern retail aesthetic. 

- **Standard Elements:** 0.5rem (8px) corner radius for buttons, input fields, and small cards.
- **Large Containers:** 1rem (16px) for main product cards and modal containers.
- **Full Round:** Used exclusively for tags, status chips, and the floating WhatsApp action button to differentiate them from structural UI elements.

## Components
- **Buttons:** Primary buttons use the Terracotta fill with white text. The "Order on WhatsApp" button is a special high-priority component using the Action Green color and a brand icon.
- **Cards:** Product cards use a white background, 1rem rounded corners, and a subtle shadow. The image should occupy the top half, with a 24px padding for the text details below.
- **Input Fields:** Use a 1px border in a light charcoal tint with 8px rounded corners. On focus, the border thickens to 2px and changes to the Deep Green secondary color.
- **Chips:** Small, pill-shaped indicators for categories or stock status. Use low-saturation tints of the primary colors (e.g., light terracotta background with dark terracotta text).
- **Bottom Sheets:** For mobile navigation and filtering, use rounded top corners (1.5rem) and a centered "grabber" handle. This is the preferred pattern over modals for mobile e-commerce.
- **Lists:** Clean rows with 16px vertical padding and a subtle 1px divider, ensuring touch targets are at least 48px high.