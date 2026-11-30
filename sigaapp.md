---
name: Andina Supply & Retail Operations
colors:
  surface: '#faf8ff'
  surface-dim: '#d2d9f4'
  surface-bright: '#faf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f3ff'
  surface-container: '#eaedff'
  surface-container-high: '#e2e7ff'
  surface-container-highest: '#dae2fd'
  on-surface: '#131b2e'
  on-surface-variant: '#3d4a42'
  inverse-surface: '#283044'
  inverse-on-surface: '#eef0ff'
  outline: '#6d7a72'
  outline-variant: '#bccac0'
  surface-tint: '#006c4a'
  primary: '#006948'
  on-primary: '#ffffff'
  primary-container: '#00855d'
  on-primary-container: '#f5fff7'
  inverse-primary: '#68dba9'
  secondary: '#2b6954'
  on-secondary: '#ffffff'
  secondary-container: '#adedd3'
  on-secondary-container: '#306d58'
  tertiary: '#825100'
  on-tertiary: '#ffffff'
  tertiary-container: '#a36700'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#85f8c4'
  primary-fixed-dim: '#68dba9'
  on-primary-fixed: '#002114'
  on-primary-fixed-variant: '#005137'
  secondary-fixed: '#b0f0d6'
  secondary-fixed-dim: '#95d3ba'
  on-secondary-fixed: '#002117'
  on-secondary-fixed-variant: '#0b513d'
  tertiary-fixed: '#ffddb8'
  tertiary-fixed-dim: '#ffb95f'
  on-tertiary-fixed: '#2a1700'
  on-tertiary-fixed-variant: '#653e00'
  background: '#faf8ff'
  on-background: '#131b2e'
  surface-variant: '#dae2fd'
typography:
  headline-xl:
    fontFamily: Outfit
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-xl-mobile:
    fontFamily: Outfit
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Outfit
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Outfit
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 30px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Outfit
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  headline-sm:
    fontFamily: Outfit
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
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
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
  label-lg:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '700'
    lineHeight: 14px
    letterSpacing: 0.03em
  data-mono:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 18px
    letterSpacing: -0.01em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1rem
  gutter-desktop: 1.5rem
  margin: 1rem
  margin-tablet: 1.5rem
  margin-desktop: 2rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2rem
---

## Brand & Style
The design system establishes an operational standard for modern retail enterprise software, balancing high-density logistics tracking with immediate operational legibility. It bridges warehouse supply logistics (Jefe de Bodega), enterprise governance (Administrador), and fast-paced counter interaction (Cajero).

The visual language follows **Corporate Modern with High-Density Functionalism**:
- **Clarity over ornament**: Flat, highly organized structural grids ensure zero ambiguity during high-velocity barcode scanning, stock audits, and inventory dispatching.
- **Retail Freshness**: Bright, clean surfaces accented with Andean emerald and deep forest greens project organic quality, discipline, and computational precision.
- **Operational Ergonomics**: Generous touch targets for point-of-sale (POS) and handheld terminal contexts, paired with dense, low-latency tabular structures for desktop replenishment management.

## Colors
The palette balances active operational status against neutral, low-fatigue slate backgrounds:

- **Primary (`#059669`) & Primary Hover (`#047857`)**: Core brand accent, high-frequency call-to-actions, valid inventory counts, and primary submission states.
- **Secondary / Deep Forest (`#064E3B`)**: Structural navigation sidebars, high-level reporting headers, active role chips for administration, and dark semantic anchors.
- **Alert & Warnings (`#F59E0B`)**: Low stock replenishment thresholds, batch expiration alerts, and pending review tags.
- **Critical & Error (`#EF4444`)**: Out-of-stock items, negative variance counts, and critical sync errors.
- **Neutral Canvas (`#FFFFFF`, `#F8FAFC`, `#F1F5F9`)**: Layered surfaces differentiating background canvas (`#F8FAFC`), card containers (`#FFFFFF`), and muted row stripes or input fills (`#F1F5F9`).
- **Typography & Structural Slates (`#0F172A`, `#334155`, `#64748B`, `#E2E8F0`)**: Crisp contrast hierarchy ranging from titles (`#0F172A`) and primary data (`#334155`) down to subtle grid dividers (`#E2E8F0`).

## Typography
The system couples **Outfit** for structural headers and POS totals with **Inter** for core inventory metrics, forms, and data tables:

- **Outfit** brings a modern, fresh retail touch to KPIs, screen titles, category cards, and modal headers.
- **Inter** ensures scan-friendly data density. Numbers in tables, SKU strings, and pricing must use tabular numerals (`font-feature-settings: "tnum" 1`) to ensure strict vertical alignment across long inventory listings.
- **Micro-labels (`label-sm`)** are applied with uppercase treatment and letter-spacing for inventory batch states, role identifiers, and unit tags (e.g., `KG`, `UNID`, `CAJA`).

## Layout & Spacing
The layout follows a fluid-responsive model tailored to responsive enterprise screens and touch-enabled handheld terminals:

- **Desktop (1200px+)**: 12-column grid with a fixed `260px` deep forest navigation drawer. Gutters are fixed at `1.5rem` (`space-lg`), enabling side-by-side data grids and operational order panes.
- **Tablet (768px - 1199px)**: 8-column layout with a collapsible icon-only rail (`72px`) or slide-over drawer. Content margins adjust to `1.5rem`.
- **Mobile / POS Terminal (<768px)**: 4-column layout with `1rem` edge margins. Primary navigation converts to a fixed bottom navigation bar or swipeable bottom sheets for rapid thumb access.
- **Density Scaling**: Data grid components leverage condensed inner padding (`space-xs` vertically, `space-sm` horizontally) to maximize viewport item density, whereas mobile POS keys expand to minimum touch dimensions of `48px`.

## Elevation & Depth
Visual hierarchy relies on low-contrast structural outlines and subtle ambient shadows to preserve clean readability under warehouse lighting:

- **Level 0 (Flat Ground)**: Base layout canvas in `#F8FAFC`. Zero elevation.
- **Level 1 (Card & Content Blocks)**: Surface `#FFFFFF` layered over `#F8FAFC`, delimited by a 1px crisp border in `#E2E8F0`. Soft ambient shadow: `0 1px 3px rgba(15, 23, 42, 0.05)`.
- **Level 2 (Dropdowns, Menus & Action Toolbars)**: Elevated panels bounded by `#E2E8F0` with shadow `0 4px 12px rgba(15, 23, 42, 0.08)`.
- **Level 3 (Bottom Sheets & Slide-out Drawers)**: High-priority overlays for inventory detail, batch adjustments, and terminal checkouts. Shadow: `0 10px 25px rgba(15, 23, 42, 0.15)`. Scrim overlay uses `#0F172A` with 40% opacity.
- **Level 4 (Critical Modals & Alert Sheets)**: Centered dialogs with shadow `0 20px 40px rgba(15, 23, 42, 0.22)`.

## Shapes
The design adopts a balanced modern roundness (Base `0.5rem` / `8px`):

- **Default Controls (`rounded` / 8px)**: Standard buttons, text fields, search bars, and table row selections maintain a clean, friendly, yet rigorous profile.
- **Cards & Data Panels (`rounded-lg` / 16px)**: Major container surfaces, KPI blocks, and POS register trays use larger curves to segment major task sections clearly.
- **Bottom Sheets & Drawers (`rounded-xl` / 24px)**: Top left and top right corners of mobile bottom sheets feature rounded profiles to communicate physical sheet affordance.
- **Status Tags & Action Pills (`rounded-full`)**: Stock status indicators, quantity pills, and barcode scanner targeting badges utilize continuous pill contours.

## Components

### Buttons
- **Primary**: Solid emerald `#059669` with `#FFFFFF` text. Hover: `#047857`. Active: `#064E3B`.
- **Secondary**: Crisp slate border (`1px solid #CBD5E1`), background `#FFFFFF`, text `#334155`. Hover: `#F1F5F9`.
- **Destructive**: Soft red wash `#FEE2E2` with `#DC2626` text; critical modal confirmations use solid `#EF4444`.
- **Mobile POS Quick Actions**: Large touch targets (minimum height `48px`) with high-contrast text and icons positioned left-to-right.

### Status & Stock Badges
- **Normal / Healthy Stock**: Background `#ECFDF5`, text `#065F46`, dot indicator `#10B981`.
- **Low Stock Alert**: Background `#FFFBEB`, text `#92400E`, dot indicator `#F59E0B`.
- **Out of Stock (Agotado)**: Background `#FEF2F2`, text `#991B1B`, dot indicator `#EF4444`.
- **Role Badges**:
  - *Administrador*: Background `#064E3B`, text `#FFFFFF`.
  - *Jefe de Bodega*: Background `#F1F5F9`, border `#059669`, text `#065F46`.
  - *Cajero*: Background `#F8FAFC`, border `#CBD5E1`, text `#334155`.

### Data Tables
- **Header**: Height `40px`, background `#F8FAFC`, uppercase `label-sm` text in `#64748B`, bottom divider `1px solid #E2E8F0`.
- **Row Architecture**: Height `48px` (compact) or `56px` (comfortable). Alternating hover state in `#F1F5F9`. Inline numeric cells aligned right with tabular digits.
- **Sticky Actions**: Pinned right-hand utility column for rapid stock adjustment, transfer trigger, and barcode reprinting.

### Form Inputs & Barcode Fields
- **Default State**: Height `40px` (`48px` on mobile), background `#FFFFFF`, border `1px solid #CBD5E1`, text `#0F172A`.
- **Focus State**: Border `#059669` with `0 0 0 3px rgba(5, 150, 105, 0.15)` focus ring.
- **Integrated Scanner Input**: Trailing SVG barcode icon that highlights green during active scanner connection.

### Checkboxes & Radios
- Size `18px`, `rounded-sm` (checkbox) and `rounded-full` (radio).
- Selected: `#059669` fill with pure white glyph. Border: `#059669`.

### Mobile Bottom Sheets & Navigation Drawer
- **Side Navigation (Desktop/Tablet)**: Deep forest `#064E3B` background. Active menu item highlighted with emerald `#059669` border strip and translucent white tint (`rgba(255, 255, 255, 0.08)`).
- **Mobile POS Bottom Sheet**: Draggable pill handle (`36px × 4px`, `#CBD5E1`) at the top, fixed bottom checkout CTA, auto-expanding to 90% screen height when viewing expanded cart lines or stock variances.