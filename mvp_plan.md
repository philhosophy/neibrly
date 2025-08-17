# Neibrly MVP Implementation Plan - 2025 Edition

## Tech Stack (Latest Versions - January 2025)

### Core Framework
- **Next.js**: 15.4.6 (App Router with React 19 support)
- **React**: 19.1 (Latest stable with Server Components)
- **TypeScript**: Latest
- **Node.js**: 18.17+ (minimum required)

### Database & Backend
- **Supabase**: Latest
  - `@supabase/supabase-js`: Latest (v2+)
  - `@supabase/ssr`: Latest (for Next.js SSR support)
- **Supabase Services**: Postgres + RLS, Storage, Realtime, Edge Functions

### State Management & Forms
- **Zustand**: 5.0.7 (Bear necessities for state management)
- **React Hook Form**: 7.62.0 (Performant forms with easy validation)
- **Zod**: 4.0.17 (TypeScript-first schema validation)
- **@hookform/resolvers**: 5.2.1 (React Hook Form + Zod integration)

### UI & Styling
- **Tailwind CSS**: 4.1.12 (Latest v4 with CSS-first configuration)
- **shadcn/ui**: Latest (Copy-paste components with Tailwind v4 support)
- **Lucide React**: Latest (Icon library)

### PWA & Offline
- **next-pwa**: Latest (Service Worker for caching)
- **workbox**: Included with next-pwa
- **IndexedDB**: Native (for offline queue)

### Security & Bot Protection
- **Cloudflare Turnstile**: Latest (CAPTCHA alternative)

### Development Tools
- **ESLint**: Latest with Next.js config
- **Prettier**: Latest
- **TypeScript**: Latest

---

## Phase 1: Project Scaffolding & Core Infrastructure (Days 1-2)

### 1.1 Initialize Next.js Project with Latest Stack

```bash
# Create Next.js 15 project
npx create-next-app@latest neibrly --typescript --tailwind --app --src-dir --import-alias "@/*"

cd neibrly

# Install core dependencies with exact latest versions
npm install @supabase/supabase-js@latest @supabase/ssr@latest
npm install zustand@5.0.7
npm install react-hook-form@7.62.0 @hookform/resolvers@5.2.1 zod@4.0.17
npm install next-pwa@latest
npm install lucide-react@latest
npm install date-fns@latest

# Install development dependencies
npm install -D @types/node@latest eslint-config-next@latest
```

### 1.2 Configure shadcn/ui with Tailwind v4

```bash
# Initialize shadcn/ui (supports Tailwind v4)
npx shadcn@latest init

# Install essential components
npx shadcn@latest add button card input textarea select dialog sheet toast tabs badge
```

### 1.3 Configure Tailwind CSS v4

```css
/* app/globals.css - Tailwind v4 CSS-first configuration */
@import "tailwindcss";

@theme {
  --color-primary: #8B5A3C;
  --color-primary-foreground: #FFFFFF;
  --color-secondary: #F5E6D3;
  --color-secondary-foreground: #8B5A3C;
  --color-accent: #D4B896;
  --color-accent-foreground: #5A3A2A;
  --color-background: #FFFEF7;
  --color-foreground: #3A312A;
  --color-muted: #F5F1E8;
  --color-muted-foreground: #8B7355;
  --color-card: #FFFFFF;
  --color-card-foreground: #3A312A;
  --color-border: #E8DCC6;
  --color-input: #F5F1E8;
  --color-ring: #8B5A3C;
  
  /* Animal Crossing inspired spacing and border radius */
  --radius: 1rem;
  --spacing-xs: 0.25rem;
  --spacing-sm: 0.5rem;
  --spacing-md: 1rem;
  --spacing-lg: 1.5rem;
  --spacing-xl: 2rem;
}

/* Animal Crossing paper texture */
body {
  background-image: 
    radial-gradient(circle at 20% 80%, rgba(120, 119, 198, 0.1) 0%, transparent 50%),
    radial-gradient(circle at 80% 20%, rgba(255, 119, 198, 0.1) 0%, transparent 50%);
  background-attachment: fixed;
}

/* Cozy rounded corners for cards */
.card-cozy {
  border-radius: 1.5rem;
  box-shadow: 0 4px 12px rgba(139, 90, 60, 0.1);
  border: 2px solid rgba(232, 220, 198, 0.5);
}
```

### 1.4 Project Structure Setup

```
neibrly/
├── app/
│   ├── (admin)/                    # Admin-only routes for MVP
│   │   ├── dashboard/
│   │   │   └── page.tsx           # Main admin dashboard
│   │   └── moderate/
│   │       └── page.tsx           # Moderation interface
│   ├── (public)/
│   │   └── gardenhill/
│   │       ├── page.tsx           # Main building board
│   │       ├── floor/
│   │       │   └── [slug]/
│   │       │       └── page.tsx   # Floor-specific boards
│   │       └── facility/
│   │           └── [slug]/
│   │               └── page.tsx   # Facility boards
│   ├── api/
│   │   └── edge/
│   │       └── turnstile/
│   │           └── route.ts       # Turnstile verification
│   ├── globals.css
│   ├── layout.tsx
│   └── manifest.webmanifest
├── features/                      # Modular feature organization
│   ├── board/                     # Board viewing & filtering
│   │   ├── components/
│   │   │   ├── BoardPage.tsx
│   │   │   ├── BoardFilters.tsx
│   │   │   └── PostGrid.tsx
│   │   ├── hooks/
│   │   │   └── useBoard.ts
│   │   └── index.ts
│   ├── composer/                  # Post creation forms
│   │   ├── components/
│   │   │   ├── ComposerSheet.tsx
│   │   │   ├── ComposerFields.tsx
│   │   │   ├── ImagePicker.tsx
│   │   │   └── TypeSelector.tsx
│   │   ├── schemas/
│   │   │   └── validators.ts
│   │   ├── utils/
│   │   │   └── submit.ts
│   │   └── index.ts
│   ├── posts/                     # Post display components
│   │   ├── components/
│   │   │   ├── PostCard.tsx
│   │   │   ├── PostChips.tsx
│   │   │   ├── PostActions.tsx
│   │   │   └── PostDetail.tsx
│   │   └── index.ts
│   ├── moderation/               # Admin moderation tools
│   │   ├── components/
│   │   │   ├── FlagButton.tsx
│   │   │   ├── StatusControls.tsx
│   │   │   └── PinToggle.tsx
│   │   └── index.ts
│   ├── offline/                  # PWA offline functionality
│   │   ├── components/
│   │   │   └── OfflineBanner.tsx
│   │   ├── utils/
│   │   │   └── queue.ts
│   │   └── index.ts
│   └── ui/                       # Reusable UI components
│       ├── Button.tsx
│       ├── Card.tsx
│       ├── Chip.tsx
│       ├── Dialog.tsx
│       └── Toast.tsx
├── lib/                          # Utilities & configurations
│   ├── supabase/
│   │   ├── client.ts            # Browser client
│   │   ├── server.ts            # Server client
│   │   └── middleware.ts        # Middleware client
│   ├── utils/
│   │   ├── device.ts            # Device hash helpers
│   │   ├── formatters.ts
│   │   └── turnstile.ts
│   └── validations/
├── store/                        # Zustand state management
│   ├── boardStore.ts
│   ├── uiStore.ts
│   └── offlineStore.ts
├── types/                        # TypeScript definitions
│   ├── post.ts
│   ├── space.ts
│   └── database.ts
├── public/
│   ├── icons/                    # PWA icons
│   ├── qr/                       # QR code assets
│   └── manifest.json
└── supabase/                     # Supabase configuration
    ├── migrations/
    └── seed.sql
```

### 1.5 Configure Supabase Client Utilities

```typescript
// lib/supabase/client.ts - Browser client for Client Components
import { createBrowserClient } from '@supabase/ssr'

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  )
}

// lib/supabase/server.ts - Server client for Server Components
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'

export async function createClient() {
  const cookieStore = await cookies()

  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll()
        },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            )
          } catch {
            // Called from Server Component - can be ignored with middleware
          }
        }
      }
    }
  )
}
```

### 1.6 Supabase Database Schema

```sql
-- Enable Row Level Security
ALTER TABLE IF EXISTS posts ENABLE ROW LEVEL SECURITY;
ALTER TABLE IF EXISTS spaces ENABLE ROW LEVEL SECURITY;
ALTER TABLE IF EXISTS flags ENABLE ROW LEVEL SECURITY;

-- Spaces table (buildings, floors, facilities)
CREATE TABLE spaces (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  slug VARCHAR(50) UNIQUE NOT NULL,
  name VARCHAR(100) NOT NULL,
  type VARCHAR(20) NOT NULL CHECK (type IN ('building', 'floor', 'facility')),
  parent_id UUID REFERENCES spaces(id),
  settings JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Posts table with discriminated union structure
CREATE TABLE posts (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  space_id UUID NOT NULL REFERENCES spaces(id) ON DELETE CASCADE,
  type VARCHAR(20) NOT NULL CHECK (type IN ('offer', 'need', 'maintenance', 'lostfound', 'event', 'fyi')),
  title VARCHAR(120) NOT NULL,
  body TEXT,
  images TEXT[] DEFAULT '{}',
  
  -- Contact fields
  contact_method VARCHAR(20) DEFAULT 'none' CHECK (contact_method IN ('none', 'relay', 'email', 'phone')),
  contact_value TEXT,
  
  -- Common metadata
  device_hash VARCHAR(32) NOT NULL,
  floor_label VARCHAR(10),
  status VARCHAR(20) DEFAULT 'open' CHECK (status IN ('open', 'in_progress', 'resolved', 'claimed', 'booked', 'collected')),
  
  -- Type-specific fields (JSONB for flexibility)
  type_data JSONB DEFAULT '{}',
  
  -- Timestamps
  expires_at TIMESTAMPTZ,
  bumped_at TIMESTAMPTZ DEFAULT NOW(),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  
  -- Moderation
  flags_count INTEGER DEFAULT 0,
  is_hidden BOOLEAN DEFAULT FALSE,
  is_pinned BOOLEAN DEFAULT FALSE
);

-- Flags table for moderation
CREATE TABLE flags (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  post_id UUID NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
  device_hash VARCHAR(32) NOT NULL,
  reason VARCHAR(50) NOT NULL CHECK (reason IN ('spam', 'abuse', 'scam', 'duplicate', 'privacy')),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  
  UNIQUE(post_id, device_hash)
);

-- RLS Policies
CREATE POLICY "Posts are viewable by everyone" ON posts FOR SELECT USING (NOT is_hidden);
CREATE POLICY "Anyone can insert posts" ON posts FOR INSERT WITH CHECK (
  char_length(title) >= 3 AND 
  char_length(title) <= 120 AND
  (body IS NULL OR char_length(body) <= 2000) AND
  array_length(images, 1) <= 4
);

CREATE POLICY "Spaces are viewable by everyone" ON spaces FOR SELECT USING (true);
CREATE POLICY "Flags are insertable by everyone" ON flags FOR INSERT WITH CHECK (true);

-- Rate limiting function
CREATE OR REPLACE FUNCTION can_post(p_device_hash TEXT)
RETURNS BOOLEAN AS $$
BEGIN
  RETURN (
    SELECT COUNT(*) 
    FROM posts 
    WHERE device_hash = p_device_hash 
    AND created_at > NOW() - INTERVAL '24 hours'
  ) < 3;
END;
$$ LANGUAGE plpgsql;

-- Auto-hide posts with 3+ flags
CREATE OR REPLACE FUNCTION hide_on_three_flags()
RETURNS TRIGGER AS $$
BEGIN
  UPDATE posts 
  SET is_hidden = TRUE, flags_count = flags_count + 1
  WHERE id = NEW.post_id AND flags_count >= 2;
  
  UPDATE posts 
  SET flags_count = flags_count + 1
  WHERE id = NEW.post_id AND flags_count < 2;
  
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER flag_post_trigger
  AFTER INSERT ON flags
  FOR EACH ROW
  EXECUTE FUNCTION hide_on_three_flags();

-- Indexes for performance
CREATE INDEX idx_posts_space_id ON posts(space_id);
CREATE INDEX idx_posts_type ON posts(type);
CREATE INDEX idx_posts_created_at ON posts(created_at DESC);
CREATE INDEX idx_posts_expires_at ON posts(expires_at);
CREATE INDEX idx_posts_device_hash_created ON posts(device_hash, created_at);
```

---

## Phase 2: MVP Core Features (Days 3-5)

### 2.1 Basic Board Interface with Animal Crossing Styling

```typescript
// features/board/components/BoardPage.tsx
'use client'

import { useEffect, useState } from 'react'
import { createClient } from '@/lib/supabase/client'
import { PostCard } from '@/features/posts'
import { ComposerSheet } from '@/features/composer'
import { OfflineBanner } from '@/features/offline'
import { BoardFilters } from './BoardFilters'

interface BoardPageProps {
  spaceId: string
  spaceName: string
  spaceType: 'building' | 'floor' | 'facility'
}

export function BoardPage({ spaceId, spaceName, spaceType }: BoardPageProps) {
  const [posts, setPosts] = useState([])
  const [filters, setFilters] = useState({ type: 'all', status: 'all' })
  const [isLoading, setIsLoading] = useState(true)
  const supabase = createClient()

  useEffect(() => {
    async function fetchPosts() {
      let query = supabase
        .from('posts')
        .select('*')
        .eq('space_id', spaceId)
        .eq('is_hidden', false)
        .order('is_pinned', { ascending: false })
        .order('bumped_at', { ascending: false })

      if (filters.type !== 'all') {
        query = query.eq('type', filters.type)
      }
      
      if (filters.status !== 'all') {
        query = query.eq('status', filters.status)
      }

      const { data, error } = await query
      if (!error) setPosts(data || [])
      setIsLoading(false)
    }

    fetchPosts()

    // Subscribe to realtime updates
    const channel = supabase
      .channel('posts-channel')
      .on('postgres_changes', 
        { event: '*', schema: 'public', table: 'posts', filter: `space_id=eq.${spaceId}` },
        () => fetchPosts()
      )
      .subscribe()

    return () => { supabase.removeChannel(channel) }
  }, [spaceId, filters, supabase])

  return (
    <div className="min-h-screen bg-gradient-to-br from-amber-50 to-orange-50">
      <OfflineBanner />
      
      {/* Header with Animal Crossing vibes */}
      <header className="bg-white/80 backdrop-blur-sm border-b-2 border-amber-200 sticky top-0 z-40">
        <div className="max-w-md mx-auto px-4 py-4">
          <h1 className="text-2xl font-bold text-amber-900 text-center">
            🏠 {spaceName}
          </h1>
          <p className="text-amber-700 text-center text-sm">
            Your friendly neighborhood board
          </p>
        </div>
      </header>

      {/* Filters */}
      <div className="max-w-md mx-auto px-4 py-4">
        <BoardFilters filters={filters} onFiltersChange={setFilters} />
      </div>

      {/* Posts Grid */}
      <main className="max-w-md mx-auto px-4 pb-20">
        {isLoading ? (
          <div className="text-center py-8">
            <div className="animate-pulse">Loading posts... 🌸</div>
          </div>
        ) : posts.length === 0 ? (
          <div className="text-center py-12">
            <div className="text-6xl mb-4">🌱</div>
            <h3 className="text-lg font-semibold text-amber-900 mb-2">
              No posts yet!
            </h3>
            <p className="text-amber-700">
              Be the first to share something with your neighbors
            </p>
          </div>
        ) : (
          <div className="space-y-4">
            {posts.map((post) => (
              <PostCard key={post.id} post={post} />
            ))}
          </div>
        )}
      </main>

      {/* Floating Action Button */}
      <ComposerSheet spaceId={spaceId} />
    </div>
  )
}
```

### 2.2 Post Composer with Dynamic Forms (3 Post Types for MVP)

```typescript
// features/composer/schemas/validators.ts
import { z } from "zod"

export const ContactMethod = z.enum(["none", "relay", "email", "phone"])

export const BaseSchema = z.object({
  space_id: z.string().uuid(),
  title: z.string().min(3, "Title must be at least 3 characters").max(120),
  body: z.string().max(2000).optional(),
  images: z.array(z.string().url()).max(4).default([]),
  contact_method: ContactMethod.default("none"),
  contact_value: z.string().optional(),
  device_hash: z.string().min(16),
  floor_label: z.string().max(10).optional(),
})

export const OfferSchema = BaseSchema.extend({
  type: z.literal("offer"),
  category: z.enum(["goods", "service"]),
  is_free: z.boolean(),
  price_cents: z.number().int().nonnegative().optional(),
  price_type: z.enum(["fixed", "negotiable"]).optional(),
  condition: z.enum(["new", "good", "used", "for_parts"]).optional(),
  availability_window: z.string().max(120).optional(),
  pickup_location: z.string().max(60).optional(),
}).superRefine((data, ctx) => {
  if (!data.is_free && !data.price_cents) {
    ctx.addIssue({
      code: "custom",
      message: "Price is required when not free",
      path: ["price_cents"]
    })
  }
})

export const NeedSchema = BaseSchema.extend({
  type: z.literal("need"),
  need_type: z.enum(["item", "help"]),
  budget_cents: z.number().int().nonnegative().optional(),
  deadline: z.coerce.date().optional(),
  visit_ok: z.boolean().optional(),
  pickup_location: z.string().max(60).optional(),
})

export const MaintenanceSchema = BaseSchema.extend({
  type: z.literal("maintenance"),
  location_scope: z.enum(["floor", "facility", "other"]),
  location_detail: z.string().min(2).max(60),
  severity: z.enum(["low", "med", "urgent"]),
  images: z.array(z.string().url()).min(1, "At least one photo is required").max(4),
  notify_manager: z.boolean().default(false),
})

export const AnyPostSchema = z.discriminatedUnion("type", [
  OfferSchema,
  NeedSchema,
  MaintenanceSchema,
])

export type AnyPost = z.infer<typeof AnyPostSchema>
```

### 2.3 Post Display Components with Cozy Design

```typescript
// features/posts/components/PostCard.tsx
import { formatDistanceToNow } from 'date-fns'
import { Badge } from '@/features/ui/Badge'
import { Button } from '@/features/ui/Button'
import { PostActions } from './PostActions'

interface PostCardProps {
  post: {
    id: string
    type: string
    title: string
    body?: string
    images: string[]
    created_at: string
    status: string
    is_pinned: boolean
    floor_label?: string
    contact_method: string
    type_data: Record<string, any>
  }
}

export function PostCard({ post }: PostCardProps) {
  const typeEmojis = {
    offer: '🛍️',
    need: '🙋',
    maintenance: '🔧',
    lostfound: '🔍',
    event: '🎉',
    fyi: '📢'
  }

  const statusColors = {
    open: 'bg-green-100 text-green-800 border-green-200',
    in_progress: 'bg-yellow-100 text-yellow-800 border-yellow-200',
    resolved: 'bg-gray-100 text-gray-800 border-gray-200',
    claimed: 'bg-blue-100 text-blue-800 border-blue-200',
  }

  return (
    <div className="card-cozy bg-white p-4 relative">
      {post.is_pinned && (
        <div className="absolute -top-2 -right-2 bg-yellow-400 text-yellow-900 rounded-full p-1">
          📌
        </div>
      )}
      
      {/* Header */}
      <div className="flex items-start justify-between mb-3">
        <div className="flex items-center gap-2">
          <span className="text-2xl">{typeEmojis[post.type]}</span>
          <div>
            <h3 className="font-semibold text-amber-900 leading-tight">
              {post.title}
            </h3>
            {post.floor_label && (
              <span className="text-xs text-amber-600 bg-amber-100 px-2 py-1 rounded-full">
                {post.floor_label} Neighbor
              </span>
            )}
          </div>
        </div>
        
        <Badge className={statusColors[post.status] || statusColors.open}>
          {post.status}
        </Badge>
      </div>

      {/* Body */}
      {post.body && (
        <p className="text-amber-800 text-sm mb-3 leading-relaxed">
          {post.body}
        </p>
      )}

      {/* Images */}
      {post.images.length > 0 && (
        <div className="flex gap-2 mb-3 overflow-x-auto">
          {post.images.slice(0, 2).map((img, idx) => (
            <img
              key={idx}
              src={img}
              alt=""
              className="w-16 h-16 object-cover rounded-lg border-2 border-amber-200"
            />
          ))}
          {post.images.length > 2 && (
            <div className="w-16 h-16 bg-amber-100 border-2 border-amber-200 rounded-lg flex items-center justify-center">
              <span className="text-xs text-amber-700">
                +{post.images.length - 2}
              </span>
            </div>
          )}
        </div>
      )}

      {/* Type-specific info */}
      {post.type === 'offer' && post.type_data.is_free && (
        <Badge className="bg-green-100 text-green-800 border-green-200 mb-3">
          Free! 🎁
        </Badge>
      )}

      {/* Footer */}
      <div className="flex items-center justify-between text-xs text-amber-600">
        <span>
          {formatDistanceToNow(new Date(post.created_at), { addSuffix: true })}
        </span>
        <PostActions post={post} />
      </div>
    </div>
  )
}
```

---

## Phase 3: Admin Dashboard & Moderation (Days 6-7)

### 3.1 Admin Dashboard for Testing

```typescript
// app/(admin)/dashboard/page.tsx
import { createClient } from '@/lib/supabase/server'
import { DashboardStats } from '@/features/admin/components/DashboardStats'
import { RecentActivity } from '@/features/admin/components/RecentActivity'
import { QuickActions } from '@/features/admin/components/QuickActions'

export default async function AdminDashboard() {
  const supabase = await createClient()
  
  // Fetch dashboard data
  const [
    { count: totalPosts },
    { count: activePosts },
    { count: flaggedPosts },
    { data: recentPosts }
  ] = await Promise.all([
    supabase.from('posts').select('*', { count: 'exact', head: true }),
    supabase.from('posts').select('*', { count: 'exact', head: true }).eq('status', 'open'),
    supabase.from('posts').select('*', { count: 'exact', head: true }).gt('flags_count', 0),
    supabase.from('posts').select('*').order('created_at', { ascending: false }).limit(10)
  ])

  return (
    <div className="min-h-screen bg-amber-50 p-4">
      <div className="max-w-4xl mx-auto">
        <h1 className="text-3xl font-bold text-amber-900 mb-8">
          🛠️ Admin Dashboard
        </h1>
        
        <div className="grid gap-6">
          <DashboardStats 
            totalPosts={totalPosts || 0}
            activePosts={activePosts || 0}
            flaggedPosts={flaggedPosts || 0}
          />
          
          <div className="grid md:grid-cols-2 gap-6">
            <RecentActivity posts={recentPosts || []} />
            <QuickActions />
          </div>
        </div>
      </div>
    </div>
  )
}
```

---

## Phase 4: Testing & Polish (Days 8-9)

### 4.1 Form Testing Suite
- Test all 3 post types with edge cases
- Validate Zod schemas with invalid data
- Test image upload and compression
- Verify offline queue functionality

### 4.2 Animal Crossing UI Polish
- Implement subtle paper texture backgrounds
- Add gentle hover animations
- Create cozy loading states
- Polish empty states with friendly messaging

### 4.3 Basic PWA Setup

```javascript
// next.config.js
const withPWA = require('next-pwa')({
  dest: 'public',
  register: true,
  skipWaiting: true,
  runtimeCaching: [
    {
      urlPattern: /^https:\/\/fonts\.googleapis\.com\/.*/i,
      handler: 'CacheFirst',
      options: {
        cacheName: 'google-fonts',
        expiration: {
          maxEntries: 4,
          maxAgeSeconds: 365 * 24 * 60 * 60 // 365 days
        }
      }
    }
  ]
})

/** @type {import('next').NextConfig} */
const nextConfig = {
  experimental: {
    serverComponentsExternalPackages: ['@supabase/ssr']
  },
  images: {
    domains: ['your-supabase-project.supabase.co']
  }
}

module.exports = withPWA(nextConfig)
```

---

## Modular Architecture for Future Expansion

### Feature-Based Organization
Each feature is completely self-contained:
```
features/
├── board/        # Board viewing logic
├── composer/     # Post creation
├── posts/        # Post display
├── moderation/   # Admin tools
├── offline/      # PWA functionality
└── ui/           # Shared components
```

### Extensible Post System
- Discriminated union types make adding new post types trivial
- Dynamic form rendering based on post type
- Flexible database schema with JSONB for type-specific data
- Pluggable validation schemas

### Scalable State Management
- Feature-specific Zustand stores prevent coupling
- Clear separation between UI state, posts cache, and offline queue
- Easy to add new stores for additional features

### Component Library Approach
- shadcn/ui provides consistent, accessible components
- Animal Crossing design tokens for brand consistency
- Easy to extend with new variants and features

---

## MVP Scope Definition

### ✅ INCLUDED for Admin Testing:
- **Post Types**: Offer, Need, Maintenance (3 core types)
- **Board**: Single building board (/gardenhill) 
- **Forms**: Complete form composer with validation
- **UI**: Mobile-first Animal Crossing design
- **Admin**: Basic moderation dashboard
- **Images**: Upload, compression, display
- **Offline**: Basic queue and sync
- **Real-time**: Supabase realtime for live updates

### ❌ EXCLUDED from MVP:
- Lost & Found, Event, FYI post types (Phase 2)
- Floor/facility specific boards (Phase 2)
- Turnstile bot protection (Phase 2)
- Advanced search and filtering (Phase 2)
- User-facing flagging system (Phase 2)
- Advanced PWA features (Phase 2)
- QR code generation/scanning (Phase 2)

---

## Installation Commands Summary

```bash
# Create project
npx create-next-app@latest neibrly --typescript --tailwind --app --src-dir

# Core dependencies (exact versions)
npm install @supabase/supabase-js@latest @supabase/ssr@latest
npm install zustand@5.0.7
npm install react-hook-form@7.62.0 @hookform/resolvers@5.2.1 zod@4.0.17
npm install next-pwa@latest lucide-react@latest date-fns@latest

# Dev dependencies
npm install -D @types/node@latest eslint-config-next@latest

# shadcn/ui setup
npx shadcn@latest init
npx shadcn@latest add button card input textarea select dialog sheet toast tabs badge
```

This MVP provides a solid foundation for testing the core noticeboard functionality while maintaining clean, modular code that can easily accommodate the full feature set outlined in the PRD. The Animal Crossing-inspired design will create a warm, neighborly atmosphere that encourages community interaction.