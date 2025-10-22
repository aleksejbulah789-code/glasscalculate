# Design Guidelines: Bitrix24 Glass Calculator

## Design Approach

**Selected Approach**: Design System (Material Design 3)

**Justification**: This is a utility-focused B2B application requiring efficiency, data clarity, and functional precision. Material Design 3 provides robust patterns for complex forms, data tables, and information hierarchy essential for calculation tools.

## Core Design Elements

### A. Color Palette

**Light Mode:**
- Primary: 25 71% 55% (Blue - professional, trustworthy)
- Primary Container: 25 88% 92% (Light blue backgrounds)
- Surface: 0 0% 100% (White)
- Surface Variant: 220 14% 96% (Light gray for cards)
- Outline: 220 13% 80% (Borders and dividers)
- Error: 0 72% 51% (Red for validation)
- Success: 142 71% 45% (Green for confirmations)

**Dark Mode:**
- Primary: 25 80% 65%
- Primary Container: 25 71% 25%
- Surface: 220 15% 12%
- Surface Variant: 220 12% 18%
- Outline: 220 11% 35%

**Semantic Colors:**
- Material Cost: 200 95% 50% (Cyan for material calculations)
- Work Cost: 280 70% 55% (Purple for labor costs)
- Tempering: 30 95% 50% (Orange for tempering)
- Triplex: 160 70% 45% (Teal for triplex)

### B. Typography

**Font Families:**
- Primary: 'Inter', system-ui, sans-serif (excellent Cyrillic support)
- Monospace: 'JetBrains Mono', monospace (for numerical data)

**Scale:**
- Display (Headings): text-2xl font-semibold (24px)
- Title (Section Headers): text-lg font-medium (18px)
- Body (Forms & Content): text-sm font-normal (14px)
- Label (Input Labels): text-xs font-medium uppercase tracking-wide (12px)
- Caption (Helper Text): text-xs text-slate-600 (12px)

### C. Layout System

**Spacing Primitives**: Use Tailwind units of 2, 4, 6, 8, 12, 16
- Consistent padding: p-4 for cards, p-6 for sections, p-8 for main containers
- Gap between elements: gap-4 for forms, gap-6 for sections
- Margins: mb-4 for form fields, mb-8 for section breaks

**Grid System:**
- Form layouts: Single column on mobile, 2-column (md:grid-cols-2) on desktop
- Data tables: Full-width with horizontal scroll on mobile
- Summary cards: 2-4 column grid (grid-cols-2 lg:grid-cols-4)

### D. Component Library

**Forms & Inputs:**
- Input fields: Outlined style with floating labels, h-12, rounded-lg, border-2 focus states
- Select dropdowns: Custom styled with chevron icons, consistent height
- Checkboxes: Rounded with primary color fill, clear labels
- Number inputs: Monospace font for values, increment/decrement controls

**Cards:**
- Order items: White bg, rounded-xl, shadow-sm, hover:shadow-md transition
- Summary cards: Gradient backgrounds with glass morphism effect (backdrop-blur)
- Calculation breakdowns: Bordered sections with subtle bg-slate-50

**Tables:**
- Header: bg-slate-100 dark:bg-slate-800, sticky positioning
- Rows: Alternating bg-white/bg-slate-50, hover:bg-primary-50
- Cells: p-3, text-sm, border-b border-slate-200
- Numerical columns: Right-aligned with monospace font

**Buttons:**
- Primary: bg-primary, text-white, rounded-lg, px-6 py-3, shadow-sm
- Secondary: border-2 border-primary, text-primary, rounded-lg
- Icon buttons: w-10 h-10, rounded-full, centered icon
- Destructive: bg-red-500, text-white (delete actions)

**Navigation:**
- Tab bar: Horizontal with underline indicator, bg-white, shadow-sm
- Active tab: border-b-2 border-primary, text-primary, font-medium
- Breadcrumbs: text-sm with chevron separators

**Data Display:**
- Price labels: Large, bold, monospace font
- Calculation breakdown: Nested indentation with connecting lines
- Glass type badges: Colored pills with corresponding type colors
- Status indicators: Dot + text combination

**Overlays:**
- Modals: Centered, max-w-2xl, rounded-xl, shadow-2xl
- Toast notifications: Top-right, slide-in animation, auto-dismiss
- Loading states: Centered spinner with backdrop-blur overlay

### E. Visual Patterns

**Glass Type Differentiation:**
- Each glass type gets a unique accent color for quick identification
- Cards use subtle left border in type color
- Icons with type-specific colors

**Calculation Visualization:**
- Nesting layout preview: Canvas-based visualization with sheet outlines
- Cost breakdown: Stacked horizontal bars showing proportion
- Sheet usage: Progress bars showing material efficiency

**Responsive Behavior:**
- Mobile: Single column forms, collapsible sections, bottom sheet for actions
- Tablet: 2-column forms, side-by-side previews
- Desktop: Full multi-column layout with persistent sidebar

**Feedback & States:**
- Form validation: Red border + error message below field
- Success actions: Green checkmark + toast notification
- Loading: Skeleton screens for data, spinners for actions
- Empty states: Icon + message + action button centered

## Images

No hero images required - this is a utility application focused on data entry and calculations. Visual elements are limited to:
- Icons for glass types and operations (Material Icons)
- Canvas-based nesting layout diagrams
- Export file format icons (Excel)
- Status and success/error indicators