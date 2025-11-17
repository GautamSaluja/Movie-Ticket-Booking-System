# Movie Ticket Booking System - Design Guidelines

## Design Approach

**Reference-Based Approach**: Drawing inspiration from leading entertainment and booking platforms:
- **BookMyShow/Fandango**: Booking flow patterns, seat selection interface
- **Netflix/Spotify**: Media-rich presentation, card-based layouts
- **Stripe Checkout**: Clean, trustworthy payment experience
- **Linear/Notion**: Modern admin dashboard aesthetics

**Core Principle**: Create an immersive, cinema-inspired experience that builds trust through clarity while maintaining visual excitement through rich media presentation.

---

## Typography System

**Font Families**:
- Primary: Inter (headings, UI elements, buttons)
- Secondary: System UI (body text, descriptions)

**Type Scale**:
- Hero Headlines: text-5xl md:text-6xl lg:text-7xl, font-bold
- Section Headers: text-3xl md:text-4xl, font-bold
- Movie Titles: text-xl md:text-2xl, font-semibold
- Subheadings: text-lg md:text-xl, font-medium
- Body Text: text-base, font-normal
- Metadata (ratings, duration): text-sm, font-medium
- Labels/Captions: text-xs md:text-sm, font-medium

---

## Layout System

**Spacing Primitives**: Use Tailwind units of 2, 4, 6, 8, 12, 16, 24 for consistent rhythm
- Component padding: p-4 to p-8
- Section spacing: py-12 md:py-16 lg:py-24
- Card gaps: gap-4 md:gap-6
- Grid gaps: gap-6 md:gap-8

**Container Strategy**:
- Main content: max-w-7xl mx-auto px-4 md:px-6 lg:px-8
- Narrow content (booking forms): max-w-4xl mx-auto
- Full-width sections: w-full with inner containers

**Grid Patterns**:
- Movie listings: grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5
- Theater selection: grid-cols-1 md:grid-cols-2
- Admin dashboard: grid-cols-1 md:grid-cols-2 lg:grid-cols-3

---

## Component Library

### Navigation Header
- Sticky positioning with backdrop blur
- Logo left, search center, user menu right
- Quick links: Movies, Theaters, My Bookings
- Prominent search bar with icon (Heroicons magnifying-glass)
- Avatar dropdown with booking history access
- Height: h-16 md:h-20

### Hero Section
**Large hero image**: Rotating featured movie backdrop with gradient overlay
- Full-width, h-[500px] md:h-[600px] lg:h-[700px]
- Overlay gradient from transparent to solid at bottom
- Content positioned bottom-left with generous padding
- Featured movie title, tagline, rating badge
- Primary CTA: "Book Now" with blurred background
- Secondary info: Genre pills, duration, release date

### Movie Cards
- Poster image with 2:3 aspect ratio
- Hover: Subtle scale transform (scale-105)
- Title below poster, truncated if needed
- Metadata row: Genre, duration, rating badge
- Quick action: "Book" button overlay on hover
- Rounded corners: rounded-lg
- Shadow on hover: hover:shadow-xl

### Seat Selection Interface
- Theater screen indicator at top (curved SVG visualization)
- Grid layout representing rows and columns
- Seat states: Available, Selected, Booked, Wheelchair
- Legend with clear visual indicators
- Seat representation: w-8 h-8 md:w-10 md:h-10 rounded-t-lg
- Row labels (A-Z) on left, seat numbers on seats
- Real-time price calculator in sticky sidebar

### Booking Summary Card
- Sticky positioning during checkout flow
- Movie poster thumbnail
- Show details: Date, time, theater, screen
- Selected seats with row-seat format
- Line-item pricing breakdown
- Total with prominent display
- Proceed button fills full width

### Search & Filters Panel
- Collapsible sidebar on desktop, drawer on mobile
- Filter groups with clear labels
- Genre checkboxes with icons
- Language radio buttons
- Theater multi-select dropdown
- Date picker with calendar interface
- Time slot chips (Morning, Afternoon, Evening, Night)
- Apply/Clear actions at bottom

### Admin Dashboard Cards
- Stat cards: 4-column grid on desktop
- Large number display with icon
- Trend indicator (up/down with percentage)
- Subtitle with time period
- Quick action link
- Shadow: shadow-md, rounded: rounded-xl

### Data Tables (Admin)
- Striped rows for readability
- Sortable headers with arrow icons
- Action column with icon buttons (edit, delete)
- Pagination controls at bottom
- Search/filter bar above table
- Responsive: horizontal scroll on mobile

### Forms
- Generous spacing between fields: space-y-6
- Floating labels or clear top labels
- Input styling: border with focus ring
- Helper text below inputs: text-sm
- Error states with inline validation
- Icon indicators in inputs (Heroicons)
- Button groups aligned right

### E-Ticket Display
- Card-based layout with ticket aesthetic
- QR code prominent center-top
- Perforated line visual separator (dashed border)
- Booking reference number large and bold
- Movie details grid: Poster left, details right
- Theater map/directions link
- Download/Share action buttons

### Admin Movie Management
- Two-column layout: Form left, preview right
- Image upload with drag-and-drop zone
- Live preview of movie card as you edit
- Rich text editor for description
- Showtime builder with add/remove rows
- Pricing tiers for different seat categories

---

## Animations

**Minimal, Purpose-Driven**:
- Page transitions: Fade in content (opacity 0 to 1)
- Seat selection: Instant visual feedback on click
- Modal overlays: Slide up from bottom on mobile, fade on desktop
- Loading states: Skeleton screens for movie cards
- No scroll-triggered animations
- Hover states: transform scale-105 transition-transform duration-200

---

## Images

### Hero Section
**Large hero image**: Dynamic rotating carousel of current blockbuster movies
- High-quality movie backdrop/banner images
- Dimensions: 1920x800px minimum
- Gradient overlay for text readability
- Automated rotation every 5 seconds

### Movie Posters
- Primary content imagery throughout
- Standard movie poster format (2:3 ratio)
- Dimensions: 400x600px minimum
- Used in: Cards, booking summary, e-tickets, admin forms

### Theater/Venue Images
- Theater exterior or lobby shots
- Used in: Theater selection, location pages
- Dimensions: 800x400px

### Placeholder Strategy
- Use unsplash.com/photos/movie-theater for theater images
- Use themoviedb.org API-style poster URLs as placeholders

---

## Responsive Breakpoints

- Mobile: < 768px (single column, drawer navigation)
- Tablet: 768px - 1024px (2-3 column grids)
- Desktop: > 1024px (full multi-column layouts)

**Mobile Priorities**:
- Bottom sheet for seat selection
- Sticky booking summary bar at bottom
- Hamburger menu for navigation
- Vertical stack for all content sections

---

## Accessibility

- All interactive elements: min-h-12 for touch targets
- Icon-only buttons include aria-label
- Form inputs have associated labels
- Seat selection: keyboard navigation support
- Focus indicators on all interactive elements
- High contrast for text on image overlays
- Screen reader announcements for seat availability changes

---

## Key User Flows

**Browse → Book**:
1. Hero with featured movies + search
2. Now showing grid (4-5 columns)
3. Quick filters sticky bar
4. Movie detail modal/page
5. Showtime selection
6. Seat selection with live availability
7. Booking summary review
8. Payment (Stripe integration)
9. E-ticket generation with QR code

**Admin Management**:
1. Dashboard with key metrics
2. Tabbed navigation: Movies, Theaters, Bookings, Reports
3. Data tables with inline actions
4. Modal forms for create/edit
5. Bulk operations support
6. Export functionality for reports