---
name: Earth & Vine
colors:
  brand: '#1b4332'
  brand-light: '#2d6a4f'
  brand-dark: '#081c15'
  brand-earth: '#a47148'
  brand-cream: '#f8f9fa'
  white: '#ffffff'
  gray-50: '#f9fafb'
  gray-100: '#f3f4f6'
  gray-200: '#e5e7eb'
  gray-500: '#6b7280'
  gray-600: '#4b5563'
  gray-700: '#374151'
typography:
  display:
    fontFamily: Source Serif 4
    weights: [200, 300, 400, 500, 600, 700, 900]
  body:
    fontFamily: Source Serif 4
rounded:
  sm: 0.125rem
  DEFAULT: 0.375rem
  md: 0.5rem
  lg: 0.75rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max: 1280px
---

## Brand & Style

This design system is built to bridge the gap between the raw, tactile nature of agriculture and the efficiency of modern distribution. The brand personality is **Organic, Authoritative, and Trustworthy**, emphasizing a "direct-from-farm" connection for B2B buyers in the U.S. market.

The design style is **Modern Organic**. It leverages the clarity of minimalism—heavy whitespace and clear hierarchy—but softens it with organic imagery, a warm earth-tone accent, and a rich, natural color palette. The goal is to evoke a sense of freshness, quality, and professional reliability that procurement managers and wholesale buyers expect.

## Colors

The color palette is grounded in the natural world with a simplified **5-color brand system**:

- **Brand Green (`#1b4332`):** Deep forest green. Used for headers, primary CTAs, navigation active state, and section backgrounds. Conveys growth, trust, and agricultural authority.
- **Brand Light (`#2d6a4f`):** Lighter green for hover states and secondary emphasis. Keeps the green family consistent while adding interactivity.
- **Brand Dark (`#081c15`):** Near-black green for body text and high-contrast elements. Softer than pure black, maintaining the organic feel.
- **Brand Earth (`#a47148`):** Warm terracotta-brown. Used sparingly as an accent — never as a primary UI color. Reserved for future use (decorative elements, seasonal highlights).
- **Brand Cream (`#f8f9fa`):** Off-white warm background for product sections and cards. Reduces eye strain and feels more natural and premium than stark white (`#ffffff`).

Supporting neutrals (Tailwind defaults): `gray-50`, `gray-100`, `gray-200` for borders and subtle backgrounds; `gray-500`, `gray-600`, `gray-700` for secondary text.

## Typography

The typography strategy uses a **single-typeface approach** with Source Serif 4:

**Source Serif 4** is used for everything — headlines, body text, UI labels, and navigation. Its sturdy, traditional serif structure conveys authority and the heritage of the farming industry while the variable weight range (200–900) provides enough contrast for clear hierarchy.

- **Headlines:** Weight 700 (bold), large sizes (text-4xl to text-7xl), tight leading
- **Body text:** Weight 400 (regular), comfortable line-height
- **Navigation & labels:** Weight 600 (semibold) for active states, 500 (medium) for inactive
- **Italic** used for visual variety in hero subheadlines and pull quotes

Unlike v1 of this design system, Plus Jakarta Sans is **not loaded** — the single-serif approach keeps the typography cohesive and the page weight lighter.

## Layout & Spacing

This design system utilizes a **max-width container** approach with responsive padding:

- **Desktop:** Max-width 1280px (7xl), centered with horizontal padding `px-4 sm:px-6 lg:px-8`
- **Mobile:** Content stacks vertically with generous vertical spacing between sections

Section padding uses Tailwind's `py-20`, `py-24` classes (80–96px vertical), creating a "breathable" rhythm that lets each section stand on its own.

## Elevation & Depth

- **Header:** Sticky with `bg-white/95 backdrop-blur-sm`, subtle bottom border and shadow
- **Cards:** White or cream backgrounds with `border border-gray-100`, upgrading to `shadow-md` on hover
- **Dark sections:** Full-width dark green (`bg-brand`) with white text for visual contrast between light sections
- **Hero:** Background image with directional gradient overlay (`from-white/90 via-white/40 to-transparent`) to create depth while keeping text readable

## Components

### Buttons
- **Primary:** Brand Green fill (`bg-brand`), white text, rounded-md. Hover: `bg-brand-light`. Used for "Request a Quote" and main CTAs.
- **Secondary:** White fill with gray border, brand text. Used for "Our Story" and secondary actions.

### Cards
- Product cards: White background, rounded-lg, border-gray-100, shadow-sm. Product image fills top, text centered below. Hover: shadow-md + image scale(1.05) transition.
- Quality/Food Safety cards: Brand Cream background (`bg-cream`), rounded-xl, icon in green square, headline + description.

### Navigation
- Desktop: Horizontal links with bottom-border active state
- Mobile: Hamburger button toggles full-width dropdown panel with stacked links
- Sticky header with backdrop blur on scroll

### Forms
- Clean, accessible inputs with gray-200 borders and brand focus ring
- Two-column layout on desktop, single-column on mobile
- Primary submit button matches the CTA style
