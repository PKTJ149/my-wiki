# Design Knowledge Hub — Figma to Code Plan

## Context

The user has a completed high-fidelity Figma design for an internal team website called **DesignHub** — a curated directory of UI skills, design tools, and knowledge articles. The goal is to convert the Figma design to a live Next.js + Tailwind CSS website, deployed on Vercel, within 1 hour.

Figma file: `prVPTk2S3xOtS1jvkfzzSD`, page: "design hub"

---

## Design Summary (from Figma)

### 5 Pages / Routes

| Frame | Route | Type |
|---|---|---|
| Design Hub/Home | `/` | Homepage with 3 section grids |
| Design Hub/All Skills | `/skills` | Listing page |
| Design Hub/All Tools & Resources | `/tools` | Listing page (same template) |
| Design Hub/All Articles & Tutorials | `/articles` | Listing page (same template) |
| Design Hub/baseline ui | `/skills/[slug]` | Detail page (2-col layout) |

### Visual Design Tokens
- **Background**: Warm cream — Tailwind `bg-stone-50` (`#FAFAF9`)
- **Cards**: White bg, light border — `bg-white border border-stone-200`
- **CTA buttons**: Warm tan/brown — `bg-stone-300 text-stone-800 hover:bg-stone-400`
- **Tags/pills**: Light gray — `bg-stone-100 text-stone-600 text-xs px-2 py-0.5 rounded-full`
- **Headings**: Near-black bold — `text-stone-900 font-bold`
- **Content column**: 1174px max-width centered — `max-w-[1174px] mx-auto px-6`
- **Card grid**: 3 columns, ~23px gap — `grid grid-cols-3 gap-6`
- **Card size**: 376 × ~164px

### Repeating Components
- `<Navbar />` — logo (DH + "DESIGNHUB" wordmark), Search button (⌘K), EN/TH toggle
- `<ResourceCard />` — title, description, category tags, view/download icons — used in ALL grids
- `<Tag />` — filter pill, clickable
- `<OfficialBadge />` — brand logo + name + count (Anthropic, OpenAI, Github, Vercel, Google)
- `<NewsletterFooter />` — "Get updates" heading + email input + Subscribe button
- `<SectionGrid />` — section heading + 3-col `ResourceCard` grid + CTA button

---

## Project Structure

```
design-knowledge-hub/          ← new Next.js project
├── app/
│   ├── layout.tsx             ← Root layout: <Navbar /> wrapping all pages
│   ├── globals.css            ← Tailwind directives only
│   ├── page.tsx               ← Home: 3× <SectionGrid /> + <NewsletterFooter />
│   ├── skills/
│   │   ├── page.tsx           ← All Skills listing
│   │   └── [slug]/
│   │       └── page.tsx       ← Detail: 2-col content + sidebar ToC
│   ├── tools/
│   │   └── page.tsx           ← All Tools listing (same template as skills)
│   └── articles/
│       └── page.tsx           ← All Articles listing (same template)
├── components/
│   ├── Navbar.tsx
│   ├── ResourceCard.tsx       ← Primary card used everywhere
│   ├── Tag.tsx                ← Filter pill
│   ├── OfficialBadge.tsx      ← Brand strip on Skills page
│   ├── SectionGrid.tsx        ← Heading + grid + CTA (used on Home)
│   ├── ListingHeader.tsx      ← Breadcrumb + hero heading + filter tags (used on listing pages)
│   └── NewsletterFooter.tsx
├── lib/
│   ├── types.ts               ← Resource, Tag, Section types
│   └── data.ts                ← Static placeholder data for all 5 pages
└── public/
    └── logo.svg               ← DH wordmark (download from Figma assets)
```

---

## Build Order (60-minute timeline)

### Step 1 — Scaffold (5 min)
```bash
cd /Users/martinfranck/Claude/Projects
npx create-next-app@latest design-knowledge-hub \
  --typescript --tailwind --eslint --app --src-dir=no \
  --import-alias "@/*"
```

### Step 2 — Types + Data (5 min)
Create `lib/types.ts` and `lib/data.ts` with:
- `Resource` type: `{ slug, title, description, tags, category }`
- `OfficialSkill` type: `{ name, logo, count }`
- Static arrays: `skills[]`, `tools[]`, `articles[]` (9–27 placeholder items each)

### Step 3 — Shared Components (15 min)
Build in this order (each reused by multiple pages):
1. `Navbar.tsx` — logo, search button, EN/TH toggle
2. `ResourceCard.tsx` — title, description, tags row, view+download icons
3. `Tag.tsx` — pill chip
4. `OfficialBadge.tsx` — logo + name + count card
5. `NewsletterFooter.tsx` — full-width email capture section
6. `SectionGrid.tsx` — wraps heading + `grid grid-cols-3 gap-6` of ResourceCards + CTA

### Step 4 — Home Page (8 min)
`app/page.tsx` — 3× `<SectionGrid />` for skills/tools/articles + `<NewsletterFooter />`

### Step 5 — Listing Pages (10 min)
`app/skills/page.tsx` — reuse `<ListingHeader />` + `<OfficialBadge />` strip + `<SectionGrid />` + footer.  
`app/tools/page.tsx` and `app/articles/page.tsx` — same template, no OfficialBadge strip.

### Step 6 — Detail Page (12 min)
`app/skills/[slug]/page.tsx` — 2-column layout:
- Left (65%): code block (install command), article body with H2 sections + bullet lists
- Right (35%): sticky "ON THIS PAGE" ToC + 4× stacked `<ResourceCard />`

### Step 7 — Deploy (5 min)
```bash
cd design-knowledge-hub
vercel --prod
```
Link to existing Vercel account during first deploy. The `vercel` CLI will prompt for project name and auto-detect Next.js settings.

---

## Key Implementation Notes

1. **All 3 listing pages share the exact same template** — build one, copy twice, change the data source and heading.
2. **The detail page `[slug]`** — for v1 use static params from `lib/data.ts` (`generateStaticParams`). No CMS needed.
3. **Card icons (view/download)** — use `lucide-react` package (`Eye`, `Download` icons). Install with `npm i lucide-react`.
4. **Logo** — download via Figma assets tool or recreate: bold "dh" monogram + "DESIGNHUB" wordmark in Tailwind. Can use `font-black` with tracking.
5. **EN/TH toggle** — build as a UI-only toggle for now (no i18n plumbing), stores state in `useState`.
6. **Search button** — render as a styled button with `⌘K` label; skip actual search for v1.
7. **Color tokens** — use Tailwind `stone-*` scale throughout (matches the warm beige palette in the design).
8. **`generateStaticParams`** — required on `[slug]/page.tsx` to make Vercel deploy correctly as a static site.

---

## Verification

After deploy:
1. Open the Vercel URL — confirm all 5 routes load: `/`, `/skills`, `/tools`, `/articles`, `/skills/baseline-ui`
2. Verify the 3-col card grid renders correctly at full width
3. Confirm the detail page 2-col sidebar layout (sticky ToC visible on scroll)
4. Check the newsletter footer input is present on all pages
5. Compare side-by-side with Figma screenshots

---

## What We're NOT building in v1 (to hit the 1-hour deadline)

- Real search functionality (⌘K)
- Working language switch (EN/TH)
- Database / CMS content (static placeholder data only)
- Authentication
- Card hover animations (can add after deploy)