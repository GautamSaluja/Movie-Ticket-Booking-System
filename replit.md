# Movie Ticket Booking System

## Overview

CineBook is a full-stack movie ticket booking platform that enables users to browse movies, select showtimes, choose seats in real-time, and complete bookings with integrated payment processing. The system provides an immersive cinema-inspired experience with media-rich presentation, drawing design inspiration from platforms like BookMyShow, Netflix, and Stripe Checkout.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack:**
- React with TypeScript for type-safe component development
- Vite as the build tool and development server
- Wouter for client-side routing
- TanStack Query (React Query) for server state management and API caching
- Tailwind CSS for utility-first styling with custom design system

**UI Component System:**
- Radix UI primitives for accessible, unstyled components
- shadcn/ui component library (New York style variant) for consistent, customizable UI elements
- Custom component library including MovieCard, SeatSelection, ShowtimeSelection, BookingSummary, and ETicket components
- Responsive design with mobile-first breakpoints (768px mobile breakpoint)

**State Management Strategy:**
- Server state managed via TanStack Query with custom query functions
- Session-based authentication state synchronized across the application
- Local component state for UI interactions (seat selection, form inputs)
- Query invalidation patterns for real-time data updates

**Design System:**
- Typography: Inter font for headings/UI, system fonts for body text
- Color system: HSL-based theme with CSS variables for light/dark mode support
- Spacing: Tailwind utility classes with consistent 2-8-16-24 rhythm
- Component patterns: Card-based layouts, grid systems for movie listings

### Backend Architecture

**Technology Stack:**
- Express.js as the web application framework
- Node.js runtime with ESM module support
- TypeScript for type safety across the stack
- Drizzle ORM for type-safe database operations

**API Design:**
- RESTful API endpoints organized by resource (movies, theaters, showtimes, bookings)
- Session-based authentication using Passport.js with local strategy
- Password hashing with scrypt for security
- Request/response logging middleware for debugging
- Authentication middleware (`requireAuth`) protecting sensitive routes

**Authentication & Authorization:**
- Session management with express-session
- In-memory session store (MemoryStore) for development
- Passport.js local strategy for username/password authentication
- Session cookie configuration for credential sharing
- User serialization/deserialization for session persistence

**Business Logic Patterns:**
- Storage abstraction layer (`storage.ts`) separating business logic from database operations
- Seat locking mechanism to prevent double-booking during checkout
- Booking workflow: showtime selection → seat selection → payment → confirmation
- Real-time seat availability tracking with lock expiration

### Data Storage

**Database:**
- PostgreSQL as the primary relational database
- Neon serverless PostgreSQL for cloud deployment
- WebSocket support for database connections

**Schema Design:**
- **Users**: Authentication and user profile data
- **Movies**: Movie metadata (title, genre, duration, rating, poster URLs, release dates)
- **Theaters**: Theater information and locations
- **Showtimes**: Scheduled movie screenings with pricing and seat layouts (JSONB for flexible seat configuration)
- **Bookings**: Completed reservations linking users to showtimes with seat assignments
- **Seat Locks**: Temporary seat reservations during checkout process

**Data Access Patterns:**
- Drizzle ORM with type-safe query builders
- Relational queries joining movies, theaters, and showtimes
- Connection pooling via Neon serverless driver
- Database migrations managed through drizzle-kit

### External Dependencies

**Payment Processing:**
- Stripe integration for payment collection
- Stripe Elements (React Stripe.js) for PCI-compliant payment forms
- Payment intent creation and confirmation workflow
- Webhook handling for payment status updates (indicated by rawBody parsing)

**Third-party Services:**
- Stripe API (v2024-11-20) for payment processing
- Environment-based API key configuration (STRIPE_SECRET_KEY, VITE_STRIPE_PUBLIC_KEY)

**Development Tools:**
- Replit-specific plugins for development environment integration
- Vite plugins for error overlay, cartographer, and dev banner
- Hot Module Replacement (HMR) for rapid development

**Build & Deployment:**
- Vite for frontend bundling and optimization
- esbuild for backend bundling (ESM format)
- Static asset serving in production mode
- Environment variable management for database and API credentials

**Image Assets:**
- Local asset storage in attached_assets directory
- Movie poster images for different genres (action, sci-fi, horror, romance, etc.)
- Hero section background images
- Asset resolution via Vite alias configuration