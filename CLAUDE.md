# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Neibrly is a community noticeboard PWA for apartment buildings, designed with a mobile-first approach and Animal Crossing-inspired aesthetics. The app allows residents to post offers, needs, and maintenance requests without requiring accounts or authentication.

## Tech Stack Architecture

### Core Framework
- **Next.js 15.4.6** with App Router and React 19.1
- **TypeScript** throughout the codebase
- **Tailwind CSS 4.1.12** with CSS-first configuration (no tailwind.config.js)

### Database & Backend
- **Supabase** for Postgres database, storage, real-time subscriptions, and RLS
- **@supabase/ssr** for Next.js server-side rendering integration
- Client creation utilities in `lib/supabase/` for browser, server, and middleware contexts

### State & Forms
- **Zustand 5.0.7** for client-side state management (feature-specific stores)
- **React Hook Form 7.62.0 + Zod 4.0.17** for form handling and validation
- **@hookform/resolvers** for RHF+Zod integration

### UI Framework
- **shadcn/ui** components (copy-paste, not npm package)
- **Lucide React** for icons
- Custom Animal Crossing design tokens in CSS variables

## High-Level Architecture

### Feature-Based Module Structure
The codebase uses a feature-based architecture where each feature is self-contained:

```
features/
├── board/          # Board viewing, filtering, real-time updates
├── composer/       # Post creation forms with dynamic type-specific fields
├── posts/          # Post display components and interactions
├── moderation/     # Admin tools for flagging, pinning, status updates
├── offline/        # PWA offline queue and sync logic
└── ui/             # Shared UI components extending shadcn/ui
```

### Supabase Client Pattern
Three distinct client utilities in `lib/supabase/`:
- `client.ts` - Browser client for Client Components (`createBrowserClient`)
- `server.ts` - Server client for Server Components/Actions (`createServerClient`)
- `middleware.ts` - Middleware client for auth session management

### Post Type System
Uses discriminated union types with Zod schemas:
- Base schema for common fields (title, body, images, contact, etc.)
- Type-specific schemas extending base (OfferSchema, NeedSchema, MaintenanceSchema)
- Database stores type-specific data in JSONB `type_data` column
- Dynamic form rendering based on post type discrimination

### State Management Pattern
- `boardStore.ts` - Posts cache, filters, real-time subscriptions
- `uiStore.ts` - UI state (modals, loading states, notifications)
- `offlineStore.ts` - Offline queue with Zustand persistence to IndexedDB

### Route Structure
```
app/
├── (admin)/                    # Admin-only routes
│   ├── dashboard/             # Moderation dashboard
│   └── moderate/              # Detailed moderation tools
├── (public)/
│   └── gardenhill/            # Main building board
│       ├── floor/[slug]/      # Floor-specific boards
│       └── facility/[slug]/   # Facility boards (gym, pool, etc.)
└── api/edge/turnstile/        # Turnstile verification endpoint
```

## Development Commands

### Project Setup
```bash
# Install dependencies (exact versions from mvp_plan.md)
npm install @supabase/supabase-js@latest @supabase/ssr@latest
npm install zustand@5.0.7
npm install react-hook-form@7.62.0 @hookform/resolvers@5.2.1 zod@4.0.17
npm install next-pwa@latest lucide-react@latest date-fns@latest

# Initialize shadcn/ui components
npx shadcn@latest init
npx shadcn@latest add button card input textarea select dialog sheet toast tabs badge
```

### Development Workflow
```bash
# Start development server
npm run dev

# Build for production
npm run build

# Lint codebase
npm run lint

# Type checking
npx tsc --noEmit
```

### Supabase Commands
```bash
# Start local Supabase (if using local development)
npx supabase start

# Generate TypeScript types from database
npx supabase gen types typescript --local > types/database.ts

# Run migrations
npx supabase db push

# Reset local database
npx supabase db reset
```

## Key Design Patterns

### Mobile-First PWA
- All components designed for portrait orientation and thumb navigation
- 44px+ touch targets, single-column layouts
- Progressive enhancement from mobile to desktop

### Animal Crossing Aesthetics
- Soft pastel color palette defined in CSS custom properties
- Rounded corners (1.5rem default radius)
- Subtle paper textures and gentle shadows
- Friendly microcopy and emoji usage

### Offline-First Approach
- Posts queue in Zustand store with IndexedDB persistence
- Service worker caches static assets and API responses
- Background sync when connectivity returns
- Visual indicators for offline state and pending posts

### Rate Limiting & Moderation
- Device-based rate limiting (3 posts per 24h) via `device_hash`
- Community flagging system (3 flags auto-hide posts)
- Admin moderation dashboard for manual review
- Row Level Security (RLS) policies in Supabase

## Database Schema Key Points

### Posts Table
- Uses discriminated union via `type` field and `type_data` JSONB column
- Device identification via `device_hash` (generated client-side)
- Automatic expiry based on post type
- Built-in flagging and moderation fields

### Spaces Table
- Hierarchical structure (building -> floor/facility)
- Supports dynamic board creation
- Settings stored as JSONB for flexibility

### Real-time Subscriptions
- Listen to `posts` table changes filtered by `space_id`
- Automatic UI updates on insert/update/delete
- Channel cleanup on component unmount

## Form Validation Architecture

### Zod Schema Pattern
- Base schema with common fields for all post types
- Type-specific schemas extending base with `superRefine` for cross-field validation
- Dynamic form field rendering based on discriminated union type
- Client-side validation with server-side backup via RLS policies

### Image Handling
- Client-side compression to WebP format
- Multiple image support (max 4 per post)
- Supabase Storage integration with public bucket
- Optimistic UI with local File objects before upload

This architecture supports the MVP scope (Offer, Need, Maintenance post types) while being easily extensible for additional post types (Lost & Found, Event, FYI) and features (floor-specific boards, enhanced moderation, QR codes).