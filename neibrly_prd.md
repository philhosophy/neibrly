Awesome—here’s a refreshed **end-to-end PRD** (with the **Form Composer** fully specced) plus a **starter implementation**: Zod schemas, a mobile-friendly Composer sheet (React Hook Form + shadcn/ui), an ImagePicker with client-side compression, and a tiny offline queue with Zustand.

---

# PRD — **neibrly: Gardenhill Noticeboard (PWA, mobile-first)**

## 1) Overview

* **What:** Public, shareable noticeboard opened via **QR code**; **no login/accounts**.
* **Form factor:** **Phone browsers first** (Android/iOS). Portrait orientation is the primary experience; all screens must fit **single-column, thumb-reachable** layouts. Desktop is secondary.
* **Aesthetic:** Warm & cozy, **Animal Crossing–inspired** (rounded cards, soft pastels, subtle paper texture).
* **Hosting/Stack:** Next.js (App Router) PWA on **Vercel**, data on **Supabase** (Postgres + Storage + Realtime), client state with **Zustand**, forms with **React Hook Form + Zod**, **Cloudflare Turnstile** at submit. Optional **Vercel Edge Function** to verify Turnstile.

## 2) Goals / Non-Goals

**Goals**

* Zero-friction viewing & posting (no sign-up).
* Works offline (cached read; **queued posts** sync later).
* Boards by **Building**, **Floor**, **Facility**.
* Built-in **safety & moderation** that still feels neighborly.

**Non-Goals (MVP)**

* Payments/escrow, ratings/reviews, DMs/identity beyond optional contact.

## 3) Spaces (boards)

* **Building:** `/gardenhill`
* **Floor:** `/gardenhill/floor/[slug]` (e.g., `l12`)
* **Facility:** `/gardenhill/facility/[slug]` (gym, pool, car-park, mailroom, lifts, rooftop)

**Access model**

* **View:** open to anyone with the URL/QR.
* **Post:** open; Turnstile + per-device soft rate limit (≤3 posts/24h).
* (Later) Floor posting can require a **fresh QR token** scanned on that floor.

## 4) Post Types & Behaviors

* **Offer** (goods/services), **Need** (seek item/help), **Maintenance/Complaint**, **Lost & Found**, **Event**, **FYI/Official**.
* **Auto-expiry:** Offer/Need 7d, L\&F 14d, Event at end time, FYI by urgency (Info 7d / Important 14d / Critical 3d).
* **Bumps:** One per 48h.
* **Status chips:** `open | in_progress | resolved | claimed | booked | collected`.
* **Flags:** 3 flags auto-hide (mods can restore).

## 5) **Form Composer (mobile-first)**

**Global behavior**

* Entry via **+ Post** FAB → type picker.
* Single-column, sticky **Submit**; 3 steps (Details → Photos → Preview).
* **Space** (board) inferred from route; hidden field.
* **Auto-save drafts** every 2s; drafts persist 7 days (Zustand + IndexedDB).
* **Offline-first:** If offline, submit → **queue** locally; shows “Pending sync” chip; background sync when online.
* **Bot check:** **Turnstile** on Submit (optional server verification via Edge Function).
* **After submit:** optimistic card appears; toast.

**Common fields (all types)**

* `title*` (3–120), `body` (≤2000), `images[0..4]` (client-compressed),
  `contact_method` (`none | relay | email | phone`) + conditional `contact_value`,
  `expires_at` default per type, hidden `space_id`, `device_hash` (from localStorage), optional display **floor label** (e.g., “L12 Neighbor”).

**Per-type templates**

1. **Offer (goods/services)**

   * `category` (`goods|service`), `is_free` (toggle) → if false: `price_cents*`, `price_type` (`fixed|negotiable`), `condition` (`new|good|used|for_parts` for goods), `availability_window`, `pickup_location`.
   * **Expiry:** 7d. **Validation:** price required if not free.

2. **Need (item/help)**

   * `need_type` (`item|help`), `budget_cents` (optional), `deadline` (optional date), `visit_ok` (bool), `pickup_location` (optional).
   * **Expiry:** 7d. **Validation:** deadline ≥ today.

3. **Maintenance / Complaint**

   * `location_scope` (`floor|facility|other`) + `location_detail*`, `severity*` (`low|med|urgent`), **≥1 photo required**, `notify_manager` (bool).
   * **Lifecycle:** `open` → manager may set `in_progress`/`resolved`.
   * **Pin** if urgent + notify manager webhook (later).

4. **Lost & Found**

   * `found_where*`, `found_when*`, `claim_check` (“tell me color on tag”), **≥1 photo**.
   * **Expiry:** 14d.

5. **Event**

   * `start_at*`, `end_at*`, `location*`, `bring_list`, `capacity` (optional), `rsvp_enabled` (simple count).
   * **Expiry:** `end_at`.

6. **FYI / Official**

   * `urgency*` (`info|important|critical`), optional `link`, `pin` (manager only).
   * **Expiry:** by urgency default.

**UX microcopy**
Warm, encouraging tips (e.g., “Meet in common areas; cashless is safer 💛”, “A clear photo speeds fixes!”). Clear offline banners.

## 6) Mobile UX & Visuals

* **Portrait-first**. 44px+ tap targets, thumb-zone FAB, 4/8pt spacing.
* **Cards**: title → chips → snippet → 1–2 thumbs → actions (Message, Save, Resolve).
* **Palette**: soft pastels, rounded corners, subtle paper grain.

## 7) Search & Filters

Type, Free/Price, Floor/Facility, Has photos, Status; simple title/body text search (client) for MVP.

## 8) Moderation & Safety

* Flag reasons: spam/abuse/scam/duplicate/privacy.
* 3 flags → auto-hide via trigger.
* Manager badge: pin/unpin, set status.
* Turnstile on submit; ≤3 posts/24h **per device\_hash**.

## 9) Offline / PWA

* `next-pwa` service worker; cache routes & images; offline banner.
* **Queue** posts in IndexedDB; background sync when online.
* Visual “Pending sync” chips.

## 10) Non-functional

* **Performance (mobile):** LCP < 3.0s (mid-range phone); ≤160KB gzipped JS on first load.
* **Accessibility:** WCAG 2.2 AA.
* **Privacy:** no PII required; only store provided contact fields. No cookies required.
* **Reliability:** Supabase uptime; nightly archive of expired/resolved.

## 11) Architecture (no traditional backend)

* **Next.js PWA** on Vercel (static hosting + SW).
* **Supabase**: Postgres (RLS), Storage (public bucket), Realtime.
* **Zustand**: UI state, filters, posts cache, offline queue.
* **Turnstile**: client widget; optional server verify (Edge Function) → Supabase insert.

## 12) Data Model (Supabase)

**Tables:** `spaces`, `posts`, `flags` (from prior spec; unchanged).
**Key constraints/policies:**

* RLS: `read_all` (true), `insert_public` (length checks).
* Function `can_post(device_hash)` + CHECK to rate-limit ≤3 posts/24h.
* Trigger `hide_on_three_flags()` to auto-resolve/hide.

## 13) Flows

* **Open from QR** → board route → cached/online list.
* **Create post (online)** → Turnstile → upload images → insert row → realtime broadcast.
* **Create post (offline)** → queue → sync when online.

## 14) Success Metrics (MVP)

Activation ≥40% (5+ posts viewed), Posting ≥10% of viewers in 7 days, Resolution ≥50% in 7 days, Spam <2% (3-flag threshold).

## 15) Roadmap (post-MVP)

Floor QR posting token, anon relay messaging (Edge Function), weekly digest, DB full-text search, multi-building support.

## 16) Vertical-slice folder structure (Next.js, App Router)

```
/app
  /(public)
    /gardenhill
      page.tsx
    /gardenhill/floor/[slug]/page.tsx
    /gardenhill/facility/[slug]/page.tsx
  /api/edge/turnstile/route.ts        # optional server verification
  layout.tsx
  globals.css
  manifest.webmanifest
  icons/*

/features
  /board
    BoardPage.tsx
    BoardFilters.tsx
    useBoard.ts
  /post
    PostCard.tsx
    PostChips.tsx
  /composer
    ComposerSheet.tsx
    ComposerFields.tsx
    ImagePicker.tsx
    submit.ts
    validators.ts
  /offline
    OfflineBanner.tsx
    queue.ts
  /moderation
    FlagButton.tsx
    StatusControls.tsx
    PinToggle.tsx
  /spaces
    useSpace.ts
    SpaceHeader.tsx
  /ui
    Button.tsx
    Card.tsx
    Chip.tsx
    Dialog.tsx
    Toast.tsx

/lib
  supabase.ts
  realtime.ts
  device.ts           # device_hash helpers
  formatters.ts
  turnstile.ts

/store
  boardStore.ts
  uiStore.ts
  offlineStore.ts

/pwa
  next-pwa.config.js
  sw.js               # generated

/styles
  theme.css
  textures.css
  tailwind.config.ts

/types
  post.ts
  space.ts

/public/qr/*
```

---

## Implementation Appendix (ready-to-drop code)

### `/features/composer/validators.ts` (Zod)

```ts
import { z } from "zod";

export const ContactMethod = z.enum(["none","relay","email","phone"]);
export type ContactMethod = z.infer<typeof ContactMethod>;

export const BaseSchema = z.object({
  space_id: z.string().uuid(),
  title: z.string().min(3).max(120),
  body: z.string().max(2000).optional(),
  images: z.array(z.string().url()).max(4).default([]),
  contact_method: ContactMethod.default("none"),
  contact_value: z.string().optional(),
  expires_at: z.date().optional(),
  device_hash: z.string().min(16),
  floor_label: z.string().max(10).optional(), // e.g., "L12"
});

export const OfferSchema = BaseSchema.extend({
  type: z.literal("offer"),
  category: z.enum(["goods","service"]),
  is_free: z.boolean(),
  price_cents: z.number().int().nonnegative().optional(),
  price_type: z.enum(["fixed","negotiable"]).optional(),
  condition: z.enum(["new","good","used","for_parts"]).optional(),
  availability_window: z.string().max(120).optional(),
  pickup_location: z.string().max(60).optional(),
}).superRefine((v, ctx) => {
  if (!v.is_free && v.price_cents == null) {
    ctx.addIssue({ code: "custom", message: "Price is required when not free" });
  }
});

export const NeedSchema = BaseSchema.extend({
  type: z.literal("need"),
  need_type: z.enum(["item","help"]),
  budget_cents: z.number().int().nonnegative().optional(),
  deadline: z.coerce.date().optional(),
  visit_ok: z.boolean().optional(),
  pickup_location: z.string().max(60).optional(),
}).superRefine((v, ctx) => {
  if (v.deadline && v.deadline < new Date(new Date().toDateString())) {
    ctx.addIssue({ code: "custom", message: "Deadline cannot be in the past" });
  }
});

export const MaintenanceSchema = BaseSchema.extend({
  type: z.literal("maintenance"),
  location_scope: z.enum(["floor","facility","other"]),
  location_detail: z.string().min(2).max(60),
  severity: z.enum(["low","med","urgent"]),
  images: z.array(z.string().url()).min(1).max(4),
  notify_manager: z.boolean().default(false),
  status: z.enum(["open","in_progress","resolved"]).default("open"),
});

export const LostFoundSchema = BaseSchema.extend({
  type: z.literal("lostfound"),
  found_where: z.string().min(2).max(80),
  found_when: z.coerce.date(),
  claim_check: z.string().max(80).optional(),
  images: z.array(z.string().url()).min(1).max(4),
  expires_at: z.date().optional(),
});

export const EventSchema = BaseSchema.extend({
  type: z.literal("event"),
  start_at: z.coerce.date(),
  end_at: z.coerce.date(),
  location: z.string().min(2).max(80),
  bring_list: z.string().max(160).optional(),
  capacity: z.number().int().positive().optional(),
  rsvp_enabled: z.boolean().optional(),
}).superRefine((v, ctx) => {
  if (v.end_at < v.start_at) {
    ctx.addIssue({ code: "custom", message: "End time must be after start time" });
  }
});

export const FYISchema = BaseSchema.extend({
  type: z.literal("fyi"),
  urgency: z.enum(["info","important","critical"]),
  link: z.string().url().optional(),
  pin: z.boolean().optional(),
});

export const AnyPostSchema = z.discriminatedUnion("type", [
  OfferSchema, NeedSchema, MaintenanceSchema, LostFoundSchema, EventSchema, FYISchema
]);
export type AnyPost = z.infer<typeof AnyPostSchema>;
```

### `/lib/supabase.ts`

```ts
import { createClient } from "@supabase/supabase-js";

export const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
  { auth: { persistSession: false } }
);
```

### `/lib/device.ts`

```ts
export function getDeviceHash(): string {
  const KEY = "neibrly-device-hash";
  let v = localStorage.getItem(KEY);
  if (!v) {
    v = crypto.randomUUID().replace(/-/g, "");
    localStorage.setItem(KEY, v);
  }
  return v;
}
```

### `/features/composer/ImagePicker.tsx`

```tsx
"use client";
import { useState } from "react";

async function compressToWebp(file: File, maxW = 1600, quality = 0.82): Promise<Blob> {
  const img = await createImageBitmap(file);
  const scale = Math.min(1, maxW / img.width);
  const canvas = new OffscreenCanvas(Math.round(img.width * scale), Math.round(img.height * scale));
  const ctx = canvas.getContext("2d")!;
  ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
  const blob = await canvas.convertToBlob({ type: "image/webp", quality });
  img.close();
  return blob;
}

type Props = {
  max?: number;
  onChange: (files: File[]) => void;
};

export default function ImagePicker({ max = 4, onChange }: Props) {
  const [count, setCount] = useState(0);

  return (
    <div className="space-y-2">
      <input
        type="file"
        accept="image/*"
        multiple
        onChange={async (e) => {
          const files = Array.from(e.target.files || []).slice(0, max);
          const compressed: File[] = [];
          for (const f of files) {
            const blob = await compressToWebp(f);
            compressed.push(new File([blob], `${crypto.randomUUID()}.webp`, { type: "image/webp" }));
          }
          setCount(compressed.length);
          onChange(compressed);
        }}
        className="block w-full"
      />
      <p className="text-xs text-muted-foreground">{count}/{max} images selected</p>
    </div>
  );
}
```

### `/store/offlineStore.ts` (Zustand, persisted)

```ts
import { create } from "zustand";
import { persist } from "zustand/middleware";
import type { AnyPost } from "@/features/composer/validators";

type Queued = {
  id: string;            // local queue id
  payload: Omit<AnyPost, "images"> & { imagesLocal: File[] }; // store files locally until upload
  createdAt: number;
  tries: number;
  lastError?: string;
};

type OfflineState = {
  queue: Queued[];
  enqueue: (p: Queued["payload"]) => void;
  remove: (id: string) => void;
  bumpTries: (id: string, error?: string) => void;
  clear: () => void;
};

export const useOfflineStore = create<OfflineState>()(
  persist(
    (set) => ({
      queue: [],
      enqueue: (payload) => set((s) => ({
        queue: [{ id: crypto.randomUUID(), payload, createdAt: Date.now(), tries: 0 }, ...s.queue]
      })),
      remove: (id) => set((s) => ({ queue: s.queue.filter(q => q.id !== id) })),
      bumpTries: (id, error) => set((s) => ({
        queue: s.queue.map(q => q.id === id ? { ...q, tries: q.tries + 1, lastError: error } : q)
      })),
      clear: () => set({ queue: [] }),
    }),
    { name: "neibrly-offline-queue" }
  )
);
```

### `/features/composer/submit.ts` (upload + insert)

```ts
import { supabase } from "@/lib/supabase";
import type { AnyPost } from "./validators";

export async function uploadImages(files: File[]): Promise<string[]> {
  if (!files.length) return [];
  const urls: string[] = [];
  for (const f of files) {
    const path = `posts/${new Date().toISOString().slice(0,10)}/${crypto.randomUUID()}.webp`;
    const { error } = await supabase.storage.from("neibrly-uploads").upload(path, f, { contentType: "image/webp", upsert: false });
    if (error) throw error;
    const { data } = supabase.storage.from("neibrly-uploads").getPublicUrl(path);
    urls.push(data.publicUrl);
  }
  return urls;
}

export async function insertPost(row: AnyPost) {
  const { error } = await supabase.from("posts").insert(row as any);
  if (error) throw error;
}
```

### `/features/composer/ComposerSheet.tsx`

```tsx
"use client";
import { useEffect, useState } from "react";
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import ImagePicker from "./ImagePicker";
import { AnyPostSchema, OfferSchema, NeedSchema, MaintenanceSchema, LostFoundSchema, EventSchema, FYISchema, type AnyPost } from "./validators";
import { insertPost, uploadImages } from "./submit";
import { useOfflineStore } from "@/store/offlineStore";
import { getDeviceHash } from "@/lib/device";

// shadcn/ui primitives (assume installed)
import { Button } from "@/features/ui/Button";
import { Dialog, DialogContent, DialogHeader, DialogTitle, DialogTrigger } from "@/features/ui/Dialog";
import { Input } from "@/features/ui/Input";
import { Textarea } from "@/features/ui/Textarea";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/features/ui/Select";
import { toast } from "@/features/ui/Toast";

type Props = { spaceId: string; defaultFloorLabel?: string };

export default function ComposerSheet({ spaceId, defaultFloorLabel }: Props) {
  const [open, setOpen] = useState(false);
  const [postType, setPostType] = useState<AnyPost["type"] | null>(null);
  const [localFiles, setLocalFiles] = useState<File[]>([]);
  const enqueue = useOfflineStore((s) => s.enqueue);

  // base form with dynamic schema
  const form = useForm<any>({
    resolver: zodResolver(AnyPostSchema),
    defaultValues: {
      space_id: spaceId,
      title: "",
      body: "",
      images: [],
      contact_method: "none",
      device_hash: typeof window !== "undefined" ? getDeviceHash() : "",
      floor_label: defaultFloorLabel,
    },
    mode: "onChange",
  });

  // change discriminator on the fly
  useEffect(() => {
    if (!postType) return;
    form.setValue("type", postType, { shouldDirty: true });
    // set type-specific defaults
    if (postType === "offer") form.reset({ ...form.getValues(), type: "offer", category: "goods", is_free: true });
    if (postType === "need") form.reset({ ...form.getValues(), type: "need", need_type: "item" });
    if (postType === "maintenance") form.reset({ ...form.getValues(), type: "maintenance", severity: "low", status: "open" });
    if (postType === "lostfound") form.reset({ ...form.getValues(), type: "lostfound" });
    if (postType === "event") form.reset({ ...form.getValues(), type: "event" });
    if (postType === "fyi") form.reset({ ...form.getValues(), type: "fyi", urgency: "info" });
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [postType]);

  async function doSubmit(values: any) {
    const online = typeof navigator !== "undefined" ? navigator.onLine : true;

    try {
      // 1) upload images if online
      const imageUrls = online ? await uploadImages(localFiles) : [];
      const row: AnyPost = { ...values, images: imageUrls };

      if (online) {
        await insertPost(row);
        toast.success("Posted to the board!");
      } else {
        // store files locally for later upload
        enqueue({ ...row, imagesLocal: localFiles });
        toast.info("Saved offline. We'll sync it when you're back online.");
      }

      setLocalFiles([]);
      setOpen(false);
      form.reset({ space_id: spaceId, title: "", body: "", images: [], contact_method: "none", device_hash: getDeviceHash(), floor_label: defaultFloorLabel });

    } catch (e: any) {
      console.error(e);
      toast.error(e.message ?? "Could not post. Please try again.");
    }
  }

  // render type-specific fields
  function TypeFields() {
    switch (postType) {
      case "offer":
        return (
          <div className="grid gap-3">
            <div className="grid grid-cols-2 gap-3">
              <Select onValueChange={(v) => form.setValue("category", v)} defaultValue="goods">
                <SelectTrigger><SelectValue placeholder="Category" /></SelectTrigger>
                <SelectContent>
                  <SelectItem value="goods">Goods</SelectItem>
                  <SelectItem value="service">Service</SelectItem>
                </SelectContent>
              </Select>
              <label className="inline-flex items-center gap-2">
                <input type="checkbox" defaultChecked onChange={(e) => form.setValue("is_free", e.target.checked)} />
                <span>Free</span>
              </label>
            </div>
            <div className="grid grid-cols-2 gap-3">
              <Input type="number" placeholder="Price (cents)" onChange={(e) => form.setValue("price_cents", Number(e.target.value))} />
              <Select onValueChange={(v) => form.setValue("price_type", v)} defaultValue="fixed">
                <SelectTrigger><SelectValue placeholder="Price type" /></SelectTrigger>
                <SelectContent>
                  <SelectItem value="fixed">Fixed</SelectItem>
                  <SelectItem value="negotiable">Negotiable</SelectItem>
                </SelectContent>
              </Select>
            </div>
            <Input placeholder="Pickup location (e.g., L09 lift lobby)" onChange={(e) => form.setValue("pickup_location", e.target.value)} />
            <Input placeholder="Availability (e.g., weeknights after 7pm)" onChange={(e) => form.setValue("availability_window", e.target.value)} />
          </div>
        );
      case "need":
        return (
          <div className="grid gap-3">
            <Select onValueChange={(v) => form.setValue("need_type", v)} defaultValue="item">
              <SelectTrigger><SelectValue placeholder="Need type" /></SelectTrigger>
              <SelectContent>
                <SelectItem value="item">Item</SelectItem>
                <SelectItem value="help">Help/Service</SelectItem>
              </SelectContent>
            </Select>
            <Input type="number" placeholder="Budget (cents, optional)" onChange={(e) => form.setValue("budget_cents", Number(e.target.value))} />
            <Input type="datetime-local" onChange={(e) => form.setValue("deadline", new Date(e.target.value))} />
            <label className="inline-flex items-center gap-2">
              <input type="checkbox" onChange={(e) => form.setValue("visit_ok", e.target.checked)} />
              <span>Okay to visit my unit</span>
            </label>
          </div>
        );
      case "maintenance":
        return (
          <div className="grid gap-3">
            <div className="grid grid-cols-2 gap-3">
              <Select onValueChange={(v) => form.setValue("location_scope", v)} defaultValue="floor">
                <SelectTrigger><SelectValue placeholder="Scope" /></SelectTrigger>
                <SelectContent>
                  <SelectItem value="floor">Floor</SelectItem>
                  <SelectItem value="facility">Facility</SelectItem>
                  <SelectItem value="other">Other</SelectItem>
                </SelectContent>
              </Select>
              <Select onValueChange={(v) => form.setValue("severity", v)} defaultValue="low">
                <SelectTrigger><SelectValue placeholder="Severity" /></SelectTrigger>
                <SelectContent>
                  <SelectItem value="low">Low</SelectItem>
                  <SelectItem value="med">Medium</SelectItem>
                  <SelectItem value="urgent">Urgent</SelectItem>
                </SelectContent>
              </Select>
            </div>
            <Input placeholder="Location detail (e.g., Lift B, L07–L08)" onChange={(e) => form.setValue("location_detail", e.target.value)} />
            <label className="inline-flex items-center gap-2">
              <input type="checkbox" onChange={(e) => form.setValue("notify_manager", e.target.checked)} />
              <span>Notify building manager</span>
            </label>
            <p className="text-xs text-muted-foreground">Add at least one photo—this speeds up fixes.</p>
          </div>
        );
      case "lostfound":
        return (
          <div className="grid gap-3">
            <Input placeholder="Found where?" onChange={(e) => form.setValue("found_where", e.target.value)} />
            <Input type="datetime-local" onChange={(e) => form.setValue("found_when", new Date(e.target.value))} />
            <Input placeholder="Claim check (e.g., 'tell me sticker color')" onChange={(e) => form.setValue("claim_check", e.target.value)} />
          </div>
        );
      case "event":
        return (
          <div className="grid gap-3">
            <Input type="datetime-local" onChange={(e) => form.setValue("start_at", new Date(e.target.value))} />
            <Input type="datetime-local" onChange={(e) => form.setValue("end_at", new Date(e.target.value))} />
            <Input placeholder="Location (e.g., Common Room)" onChange={(e) => form.setValue("location", e.target.value)} />
            <Input placeholder="Bring list (optional)" onChange={(e) => form.setValue("bring_list", e.target.value)} />
            <div className="grid grid-cols-2 gap-3">
              <Input type="number" placeholder="Capacity (optional)" onChange={(e) => form.setValue("capacity", Number(e.target.value))} />
              <label className="inline-flex items-center gap-2">
                <input type="checkbox" onChange={(e) => form.setValue("rsvp_enabled", e.target.checked)} />
                <span>Enable RSVP count</span>
              </label>
            </div>
          </div>
        );
      case "fyi":
        return (
          <div className="grid gap-3">
            <Select onValueChange={(v) => form.setValue("urgency", v)} defaultValue="info">
              <SelectTrigger><SelectValue placeholder="Urgency" /></SelectTrigger>
              <SelectContent>
                <SelectItem value="info">Info</SelectItem>
                <SelectItem value="important">Important</SelectItem>
                <SelectItem value="critical">Critical</SelectItem>
              </SelectContent>
            </Select>
            <Input placeholder="Link (optional)" onChange={(e) => form.setValue("link", e.target.value)} />
          </div>
        );
      default:
        return null;
    }
  }

  return (
    <Dialog open={open} onOpenChange={setOpen}>
      <DialogTrigger asChild>
        <Button className="fixed bottom-5 right-5 rounded-full px-5 py-3 shadow-lg">+ Post</Button>
      </DialogTrigger>
      <DialogContent className="max-w-md w-[92vw] rounded-2xl p-4">
        <DialogHeader>
          <DialogTitle className="text-lg">Create a post</DialogTitle>
        </DialogHeader>

        {/* Step 0: choose type */}
        <div className="grid grid-cols-3 gap-2">
          {["offer","need","maintenance","lostfound","event","fyi"].map((t) => (
            <Button key={t} variant={postType === t ? "default" : "secondary"} onClick={() => setPostType(t as any)}>
              {t}
            </Button>
          ))}
        </div>

        {/* Common fields */}
        <div className="grid gap-3">
          <Input placeholder="Title" {...form.register("title")} />
          <Textarea placeholder="Details (optional)" rows={4} {...form.register("body")} />

          {/* Contact */}
          <div className="grid grid-cols-2 gap-3">
            <Select defaultValue="none" onValueChange={(v) => form.setValue("contact_method", v)}>
              <SelectTrigger><SelectValue placeholder="Contact method" /></SelectTrigger>
              <SelectContent>
                <SelectItem value="none">No contact</SelectItem>
                <SelectItem value="relay">Relay (anon)</SelectItem>
                <SelectItem value="email">Email</SelectItem>
                <SelectItem value="phone">Phone</SelectItem>
              </SelectContent>
            </Select>
            <Input placeholder="Contact value (if any)" onChange={(e) => form.setValue("contact_value", e.target.value)} />
          </div>

          {/* Type-specific fields */}
          <TypeFields />

          {/* Images (client-compressed) */}
          <ImagePicker onChange={setLocalFiles} />

          <p className="text-xs text-muted-foreground">
            Tip: Meet in common areas; cashless is safer 💛
          </p>
        </div>

        <div className="flex justify-end gap-2 pt-2">
          <Button variant="secondary" onClick={() => setOpen(false)}>Cancel</Button>
          <Button onClick={form.handleSubmit(doSubmit)}>Submit</Button>
        </div>
      </DialogContent>
    </Dialog>
  );
}
```

> Notes:
>
> * This Composer is **phone-first** (sheet/dialog sized for small screens).
> * It sets discriminator `type` and renders **dynamic fields** per post type.
> * If offline, it **queues** the post with local `File`s; your **sync worker** (in your SW or a page effect) can upload & insert later.
> * Hook your **Turnstile** widget at submit if you enable the Edge verification route.

---

If you’d like, I can extend this with:

* a minimal **BoardPage** that lists posts with cozy card styles,
* a **sync routine** that drains the offline queue (uploads to Supabase Storage, then inserts),
* and a tiny **Edge Function** to verify Turnstile before inserting—still “no backend server,” just one serverless route.
