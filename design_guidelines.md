# Design Guidelines - Premium E-Commerce Clothing Brand

## Design Approach
**Reference-Based**: Draw inspiration from premium e-commerce brands (Everlane, COS, Aesop) combined with modern minimalism. Focus on generous white space, large high-quality imagery, and restrained elegance that lets products shine.

## Core Design Principles
- **Premium Minimalism**: Clean layouts with breathing room, avoiding clutter
- **Product-Centric**: Photography and product imagery drive the experience
- **Sophisticated Restraint**: Muted palette with strategic accent color usage
- **Effortless Interaction**: Subtle, refined micro-interactions that enhance without distracting

---

## Typography

**Primary Font**: Inter (Google Fonts)
- Body text: 16px (text-base), regular weight (400)
- UI elements: 14px (text-sm), medium weight (500)
- Small text/captions: 12px (text-xs), regular weight

**Display Font**: Playfair Display (Google Fonts)
- Hero headlines: 48-64px (text-5xl to text-6xl), semi-bold (600)
- Section headers: 36-40px (text-4xl), semi-bold
- Product titles: 24-28px (text-2xl), medium weight

**Hierarchy Rules**:
- Hero: Playfair Display, large, commanding presence
- Product cards: Inter medium for titles, Inter regular for prices
- Body content: Inter regular, generous line-height (1.6-1.7)

---

## Layout System

**Spacing Units**: Use Tailwind's 4, 6, 8, 12, 16, 20, 24 units consistently
- Component padding: p-6 or p-8
- Section spacing: py-16 on mobile, py-20 or py-24 on desktop
- Card gaps: gap-6 or gap-8
- Element margins: mb-4, mb-6, mb-8 for vertical rhythm

**Grid Systems**:
- **Product Grid**: 1 column mobile, 2 columns tablet (md:grid-cols-2), 3 columns desktop (lg:grid-cols-3)
- **Featured Collections**: 2-column split on desktop for Men/Women sections
- **Related Products**: Horizontal scroll on mobile, 4-column grid desktop
- **Container**: max-w-7xl mx-auto px-4 md:px-6 lg:px-8

---

## Page-Specific Layouts

### Homepage
- **Hero Section**: Full-width image banner (70vh minimum) with centered overlay text, CTA button with blurred background (backdrop-blur-sm bg-white/80 dark:bg-black/60)
- **Featured Collections**: Two large cards (Men/Women) with category images, hover scale effect (hover:scale-105 transition-transform)
- **Bestsellers Grid**: 3-column product grid with "Shop Bestsellers" section header
- **Newsletter**: Full-width banner with email input, minimalist design
- **Footer**: 4-column layout (About, Shop, Support, Social) with logo and copyright

### Shop Listing
- **Sidebar Filters** (desktop): Fixed left sidebar (w-64) with category, size, color swatches, price range sliders
- **Product Grid**: Main area (flex-1) with sort dropdown, search bar, and 3-column grid
- **Pagination**: Centered below grid with numbered buttons and prev/next

### Product Detail
- **Gallery**: Left side (60% width) with large main image and thumbnail strip below
- **Product Info**: Right side (40%) sticky on scroll - title, price, size selector (button group), color swatches (circular), quantity picker, Add to Cart button (full width, prominent)
- **Description Tabs**: Below gallery - Description, Materials, Size Guide, Reviews (mock)
- **Related Products**: 4-column carousel at bottom

### Cart Page
- **Cart Items**: Left column (2/3 width) - line items with image thumbnail, title, size/color badges, quantity controls, remove button
- **Order Summary**: Right sidebar (1/3 width) sticky - subtotal, tax placeholder, shipping placeholder, promo code input, checkout button
- **Empty Cart State**: Centered message with "Continue Shopping" link

### Checkout
- **Two-Column Layout**: Shipping form left (wider), order summary right (narrower)
- **Form Design**: Grouped fields (name, email, address) with clear labels, validation states
- **Payment Area**: Stripe placeholder with card icons, security badges, commented integration code

---

## Component Library

### Navigation Header
- Transparent on hero, solid white/black on scroll
- Logo left, center navigation (Home, Men, Women, Sale), right icons (search, account, cart with badge)
- Mobile: Hamburger menu, drawer navigation

### Product Cards
- Image with 4:5 aspect ratio, hover reveal quick-add button
- Title (text-base), price (text-lg font-medium), color dots below
- Subtle shadow on hover (hover:shadow-lg)

### Buttons
**Primary**: Full rounded (rounded-full), medium padding (px-8 py-3), accent color background, white text
**Secondary**: Border style (border-2), transparent background
**Text Links**: Underline on hover with smooth transition

### Cart Drawer
- Slide-in from right (fixed right-0 top-0), backdrop overlay
- Mini cart items (image thumbnail, title, price), subtotal, View Cart / Checkout buttons

### Modals
- Size Guide: Measurement table, fit descriptions, centered with close button
- Image Lightbox: Full-screen gallery navigation

### Toast Notifications
- Top-right position, slide-in animation
- Success (green accent), error (red), info (neutral)
- Auto-dismiss after 3 seconds

### Filters (Shop Page)
- Checkbox groups for categories, sizes
- Color swatches (circular, border on selected)
- Price range dual slider
- "Apply Filters" and "Clear All" buttons

---

## Visual Aesthetic

**Color Strategy** (Avoid specifying actual colors - guidelines only):
- Neutral base palette (whites, grays, blacks) for backgrounds and text
- Single accent color for CTAs, badges, active states
- Light mode: Bright backgrounds, dark text
- Dark mode: Deep backgrounds, light text, reduced accent intensity

**Imagery**:
- **Hero**: Fashion model in lifestyle setting, full-bleed, high-quality (Unsplash)
- **Product Images**: Clean white background, consistent aspect ratios, multiple angles
- **Collection Cards**: Atmospheric lifestyle shots showing clothing in context
- **About/Story**: Brand imagery, behind-the-scenes, craftsmanship details

Use `srcset` for responsive images, `loading="lazy"` for below-fold content

---

## Interactions & Animations

**Use Sparingly**:
- Product card hover: Slight lift (translate-y-1), shadow increase
- Image transitions: Smooth opacity fades when switching colors/variants
- Add to Cart: Scale bounce effect (scale-95 to scale-100), toast notification
- Page transitions: Fade-in on route change
- Cart badge: Pulse animation on item add

**Avoid**:
- Excessive parallax effects
- Auto-playing carousels
- Distracting background animations

---

## Accessibility

- Semantic HTML: `<nav>`, `<main>`, `<article>`, `<button>` (not divs)
- Keyboard navigation: Tab order follows visual flow, visible focus rings (ring-2 ring-offset-2)
- ARIA labels: Cart count, filter controls, image galleries
- Color contrast: Minimum WCAG AA (4.5:1 for text)
- Form validation: Clear error messages, associated with inputs
- Skip links: "Skip to main content" for screen readers

---

## Light/Dark Mode

- Toggle button in header (sun/moon icon)
- Store preference in localStorage
- Tailwind's dark: prefix for all color utilities
- Smooth transition between modes (transition-colors duration-200)
- Adjust image overlays, shadows, borders appropriately

---

## Responsive Breakpoints

- Mobile: Base styles, single column, hamburger nav, stacked layouts
- Tablet (md: 768px): 2-column grids, expanded navigation
- Desktop (lg: 1024px): 3-column grids, sidebar filters, full feature set
- Wide (xl: 1280px): Max container width, optimal image sizes