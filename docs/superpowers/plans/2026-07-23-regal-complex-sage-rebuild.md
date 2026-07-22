# Regal Complex Sage Rebuild Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rebuild the authorized Regal Complex marketing site with matching layout, responsive behavior, interactions, and motion; apply the Sage Luxury palette; update contact details; and deliver Google Sheets lead capture with administrator and customer email.

**Architecture:** Build a server-rendered Next.js 16 application with narrowly scoped client islands for GSAP, Swiper, Leaflet, lightbox, floor selection, and forms. Keep business content in typed data modules, host all authorized media locally from an auditable manifest, and isolate the lead domain from Google Sheets and SMTP adapters so failure behavior is testable.

**Tech Stack:** Node.js 22, npm, Next.js 16.2, React 19.2, TypeScript, Tailwind CSS 4, GSAP 3.15, Swiper 14, Leaflet 1.9, Zod 4, Google APIs, Nodemailer 9, Vitest 4, Testing Library, Playwright 1.61, axe-core, Sharp, and Lighthouse CI.

## Global Constraints

- Authorized source reference: `https://regalcomplex.vn/#tvc`.
- Production must not hotlink source-site images, videos, SVGs, or fonts.
- Preserve every downloaded source artifact; optimized derivatives live beside originals.
- Approved colors: background `#EEF3EA`, accent `#B7CFAE`, primary `#55735A`, text `#26372A`.
- Hotline: `0385144450`.
- Address: `06 Đường Bình Hoà 2, Cẩm Lệ, Đà Nẵng`.
- Required viewport gates: 375, 768, 1024, 1440, and 1920 CSS pixels.
- Lighthouse production gates: Performance >= 85, Accessibility >= 90, SEO >= 95, Best Practices >= 90.
- Honor `prefers-reduced-motion`; all controls remain available by keyboard.
- Lead success requires a Google Sheets write; mail failures persist to an outbox and must not duplicate the Sheet row.
- Credentials and recipient addresses remain deployment environment variables and are never committed.

---

## File and Module Map

```text
app/
  api/leads/route.ts                 Browser-facing lead endpoint
  api/mail-retry/route.ts            Authenticated retry endpoint for hosting cron
  globals.css                        Tokens, reset, typography, responsive primitives
  layout.tsx                         Metadata, fonts, global shell
  page.tsx                           Server composition of homepage sections
components/
  sections/                          One component folder per reference section
  ui/                                Reusable controls, lightbox, media, animation helpers
content/
  index.ts                           Aggregated exports and media traversal
  project.ts                         Contact and project-level copy
  navigation.ts                      Header/menu anchors
  locations.ts                       Map and nearby places
  galleries.ts                       Design/apartment/amenity media groups
  floors.ts                          Floor and plan mapping
  progress.ts                        Dated project-progress entries
lib/
  animations/                        GSAP registration, timelines, reduced motion
  leads/                             Schema, service, ports, error/result types
  integrations/                      Google Sheets, SMTP, outbox adapters
  media/                             Manifest types and lookup helpers
scripts/
  audit-reference.mjs                Captures reference evidence
  source-assets.json                 Explicit authorized asset allowlist
  sync-assets.mjs                    Downloads and hashes authorized assets
tests/
  unit/                              Vitest domain/component tests
  integration/                       Route and adapter-contract tests
  e2e/                               Playwright behavior/accessibility/visual tests
  fixtures/reference/                Approved screenshots and motion notes
public/media/
  originals/                         Untouched authorized downloads
  optimized/                         WebP/AVIF/responsive derivatives
  manifest.json                      Source-to-local audit manifest
```

---

### Task 1: Scaffold the Next.js Application and Quality Gates

**Files:**
- Create: `package.json`
- Create: `package-lock.json`
- Create: `next.config.ts`
- Create: `tsconfig.json`
- Create: `postcss.config.mjs`
- Create: `vitest.config.ts`
- Create: `playwright.config.ts`
- Create: `eslint.config.mjs`
- Create: `.env.example`
- Create: `app/layout.tsx`
- Create: `app/page.tsx`
- Create: `app/globals.css`
- Create: `tests/setup.ts`
- Modify: `.gitignore`

**Interfaces:**
- Produces: npm scripts `dev`, `build`, `start`, `lint`, `typecheck`, `test`, `test:coverage`, `test:e2e`, `test:visual`, and `lighthouse`.
- Produces: root alias `@/*` and the App Router shell consumed by every later task.

- [ ] **Step 1: Write the smoke test before scaffolding**

Create `tests/unit/app-shell.test.tsx`:

```tsx
import { render, screen } from "@testing-library/react";
import HomePage from "@/app/page";

describe("application shell", () => {
  it("renders the homepage main landmark", () => {
    render(<HomePage />);
    expect(screen.getByRole("main")).toBeInTheDocument();
  });
});
```

- [ ] **Step 2: Create the package manifest and install exact major versions**

Use this script set in `package.json`:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint .",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:coverage": "vitest run --coverage",
    "test:e2e": "playwright test --project=chromium --grep-invert @visual",
    "test:visual": "playwright test --project=visual",
    "lighthouse": "lhci autorun"
  }
}
```

Run:

```bash
npm install next@16.2.11 react@19.2.8 react-dom@19.2.8 gsap@3.15.0 swiper@14.0.6 leaflet@1.9.4 zod@4.4.3 googleapis@173.0.0 nodemailer@9.0.3 sharp@0.35.3
npm install -D typescript eslint eslint-config-next tailwindcss@4.3.3 @tailwindcss/postcss vitest@4.1.10 @vitest/coverage-v8 jsdom @testing-library/react@16.3.2 @testing-library/jest-dom @testing-library/user-event msw @types/node @types/react @types/react-dom @types/leaflet @types/nodemailer @playwright/test@1.61.1 @axe-core/playwright@4.12.1 lighthouse@13.4.1 @lhci/cli@0.15.1
```

Expected: `package-lock.json` is created and `npm ls --depth=0` exits 0.

- [ ] **Step 3: Implement the minimal app shell and test configuration**

Use this initial `app/page.tsx`:

```tsx
export default function HomePage() {
  return <main id="main-content" />;
}
```

Use this `vitest.config.ts`:

```ts
import { defineConfig } from "vitest/config";
import { fileURLToPath } from "node:url";

export default defineConfig({
  resolve: { alias: { "@": fileURLToPath(new URL("./", import.meta.url)) } },
  test: {
    globals: true,
    environment: "jsdom",
    css: true,
    setupFiles: ["./tests/setup.ts"],
    coverage: { reporter: ["text", "json-summary"], thresholds: { lines: 80, functions: 80, branches: 80, statements: 80 } }
  }
});
```

Use this `tests/setup.ts`:

```ts
import "@testing-library/jest-dom/vitest";
```

Set `.env.example` to empty, documented keys:

```dotenv
GOOGLE_SERVICE_ACCOUNT_EMAIL=
GOOGLE_PRIVATE_KEY=
GOOGLE_SHEET_ID=
GOOGLE_SHEET_TAB=Leads
GOOGLE_MAIL_OUTBOX_TAB=MailOutbox
LEAD_NOTIFICATION_TO=
MAIL_FROM=
SMTP_HOST=
SMTP_PORT=587
SMTP_USER=
SMTP_PASSWORD=
MAIL_RETRY_SECRET=
MAIL_OUTBOX_ENCRYPTION_KEY=
IP_HASH_SECRET=
```

Configure `next.config.ts` to emit `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy: camera=(), microphone=(), geolocation=()`, and a Content Security Policy that permits only self-hosted scripts/styles/media plus the explicitly selected map tile host. Add immutable one-year caching for `/media/optimized/*` and revalidation caching for other static media.

- [ ] **Step 4: Run the initial gates**

Run:

```bash
npm run test -- tests/unit/app-shell.test.tsx
npm run typecheck
npm run lint
npm run build
```

Expected: all four commands exit 0; `next build` reports a successful production build.

- [ ] **Step 5: Commit**

```bash
git add package.json package-lock.json next.config.ts tsconfig.json postcss.config.mjs vitest.config.ts playwright.config.ts eslint.config.mjs .env.example .gitignore app tests/setup.ts tests/unit/app-shell.test.tsx
git commit -m "chore: scaffold Next.js quality gates"
```

---

### Task 2: Capture Reference Evidence and Build the Asset Pipeline

**Files:**
- Create: `scripts/audit-reference.mjs`
- Create: `scripts/sync-assets.mjs`
- Create: `scripts/source-assets.json`
- Create: `lib/media/types.ts`
- Create: `lib/media/manifest.ts`
- Create: `public/media/manifest.json`
- Create: `tests/unit/media-manifest.test.ts`
- Create: `tests/fixtures/reference/README.md`
- Create: `tests/fixtures/reference/desktop-1440.png`
- Create: `tests/fixtures/reference/mobile-375.png`
- Create: `tests/fixtures/reference/motion-notes.json`

**Interfaces:**
- Produces: `MediaAsset` and `getMediaAsset(id)`.
- Produces: immutable `public/media/manifest.json` entries used by all section content modules.
- Produces: reference screenshots and motion notes used by visual acceptance tests.

- [ ] **Step 1: Write the manifest contract test**

```ts
import manifest from "@/public/media/manifest.json";

describe("media manifest", () => {
  it("contains only local production paths and complete audit fields", () => {
    expect(manifest.assets.length).toBeGreaterThan(0);
    for (const asset of manifest.assets) {
      expect(asset.id).toMatch(/^[a-z0-9-]+$/);
      expect(asset.sourceUrl).toMatch(/^https:\/\/regalcomplex\.vn\//);
      expect(asset.localPath).toMatch(/^\/media\/originals\//);
      expect(asset.sha256).toMatch(/^[a-f0-9]{64}$/);
      expect(asset.bytes).toBeGreaterThan(0);
      expect(JSON.stringify(asset)).not.toContain("_next/image?url=");
    }
  });
});
```

- [ ] **Step 2: Implement the manifest types and lookup**

```ts
export type MediaAsset = {
  id: string;
  sourceUrl: string;
  localPath: `/media/originals/${string}`;
  optimized: Partial<Record<"webp" | "avif", `/media/optimized/${string}`>>;
  mimeType: string;
  bytes: number;
  width?: number;
  height?: number;
  durationSeconds?: number;
  sha256: string;
  section: string;
};
```

`lib/media/manifest.ts` must export:

```ts
import data from "@/public/media/manifest.json";
import type { MediaAsset } from "./types";

const assets = new Map((data.assets as MediaAsset[]).map((asset) => [asset.id, asset]));

export function getMediaAsset(id: string): MediaAsset {
  const asset = assets.get(id);
  if (!asset) throw new Error(`Unknown media asset: ${id}`);
  return asset;
}
```

- [ ] **Step 3: Implement authorized acquisition and hashing**

`scripts/sync-assets.mjs` must:

1. Read an explicit allowlist from `scripts/source-assets.json`; never crawl arbitrary domains.
2. Normalize Next image proxy URLs back to their original `url` parameter.
3. Reject any host other than `regalcomplex.vn`.
4. Download to `public/media/originals/<section>/<filename>` without overwriting a different hash.
5. Calculate SHA-256, bytes, dimensions, duration, and MIME type.
6. Generate WebP and AVIF variants for raster images through Sharp.
7. Write sorted deterministic JSON to `public/media/manifest.json`.

Add this validation core:

```js
export function assertAuthorizedUrl(value) {
  const url = new URL(value);
  if (url.protocol !== "https:" || url.hostname !== "regalcomplex.vn") {
    throw new Error(`Unauthorized asset host: ${url.hostname}`);
  }
  return url;
}
```

- [ ] **Step 4: Capture the behavioral baseline**

Run `scripts/audit-reference.mjs` with Playwright at 375, 768, 1024, 1440, and 1920 widths. Record for every section:

```json
{
  "section": "hero",
  "trigger": "initial-load",
  "start": { "opacity": 0, "transform": "scale(1.04)" },
  "settled": { "opacity": 1, "transform": "scale(1)" },
  "durationMs": 900,
  "easing": "observed-cubic-bezier",
  "reducedMotion": "settled-state-immediate"
}
```

Capture stable screenshots only after fonts and media settle. Do not commit cookies, headers, form data, or browser storage.

- [ ] **Step 5: Run the manifest test and inspect assets**

```bash
node scripts/sync-assets.mjs
npm run test -- tests/unit/media-manifest.test.ts
find public/media/originals -type f -size +95M -print
```

Expected: the test passes; every large file is intentionally documented before Git tracking. If an untouched source artifact exceeds GitHub's 100 MB object limit, run `git lfs install`, track that exact extension with `git lfs track`, commit `.gitattributes`, and verify `git lfs ls-files` lists the artifact. The optimized production video must remain below 95 MB.

- [ ] **Step 6: Commit**

```bash
git add scripts lib/media public/media tests/unit/media-manifest.test.ts tests/fixtures/reference
git commit -m "feat: add audited local media pipeline"
```

---

### Task 3: Create Typed Content Models

**Files:**
- Create: `content/types.ts`
- Create: `content/index.ts`
- Create: `content/project.ts`
- Create: `content/navigation.ts`
- Create: `content/locations.ts`
- Create: `content/galleries.ts`
- Create: `content/floors.ts`
- Create: `content/progress.ts`
- Create: `tests/unit/content.test.ts`

**Interfaces:**
- Produces: `project`, `navigationItems`, `nearbyLocations`, `designGallery`, `apartmentGroups`, `amenities`, `floors`, and `progressEntries`.
- Consumes: asset IDs validated through `getMediaAsset(id)`.

- [ ] **Step 1: Write content invariants**

```ts
import { project } from "@/content/project";
import { floors } from "@/content/floors";
import { navigationItems } from "@/content/navigation";

describe("project content", () => {
  it("uses the approved contact details", () => {
    expect(project.hotline.display).toBe("0385 144 450");
    expect(project.hotline.href).toBe("tel:0385144450");
    expect(project.address).toBe("06 Đường Bình Hoà 2, Cẩm Lệ, Đà Nẵng");
  });

  it("has unique navigation and floor identifiers", () => {
    expect(new Set(navigationItems.map((item) => item.id)).size).toBe(navigationItems.length);
    expect(new Set(floors.map((floor) => floor.id)).size).toBe(floors.length);
  });
});
```

- [ ] **Step 2: Define the shared types**

```ts
export type MediaRef = { assetId: string; alt: string };
export type GalleryItem = MediaRef & { id: string; title: string; description?: string };
export type Floor = { id: string; label: string; kind: "basement" | "residential" | "amenity"; plan?: MediaRef };
export type NearbyLocation = { id: string; name: string; category: string; distanceKm: number; lat: number; lng: number };
export type ProgressEntry = { id: string; date: string; title: string; media: MediaRef[] };
```

- [ ] **Step 3: Implement project and section data**

Use this exact contact object in `content/project.ts`:

```ts
export const project = {
  name: "Regal Complex",
  hotline: { raw: "0385144450", display: "0385 144 450", href: "tel:0385144450" },
  address: "06 Đường Bình Hoà 2, Cẩm Lệ, Đà Nẵng",
  virtualTourUrl: "https://vr.regalcomplex.vn",
  coordinates: { lat: 16.0252112, lng: 108.2136047 }
} as const;
```

The coordinate pair is the OpenStreetMap road result for Đường Bình Hoà 2. During staging acceptance, visually confirm the marker for house number 06 with the user; if it is offset, change only this typed coordinate pair and update the location visual baseline.

Transcribe the authorized reference content into the remaining modules. Every media reference must use an asset ID from Task 2 rather than a URL.

- [ ] **Step 4: Validate all asset references**

Add to the test:

```ts
import { getMediaAsset } from "@/lib/media/manifest";
import { allMediaRefs } from "@/content";

it("resolves every content asset", () => {
  for (const ref of allMediaRefs()) expect(() => getMediaAsset(ref.assetId)).not.toThrow();
});
```

Run: `npm run test -- tests/unit/content.test.ts`

Expected: PASS with no unknown asset IDs.

- [ ] **Step 5: Commit**

```bash
git add content tests/unit/content.test.ts
git commit -m "feat: add typed project content"
```

---

### Task 4: Implement the Design System and Layout Primitives

**Files:**
- Modify: `app/globals.css`
- Modify: `app/layout.tsx`
- Create: `components/ui/Container.tsx`
- Create: `components/ui/SectionHeading.tsx`
- Create: `components/ui/MediaImage.tsx`
- Create: `components/ui/IconButton.tsx`
- Create: `tests/unit/design-system.test.tsx`

**Interfaces:**
- Produces: `Container`, `SectionHeading`, `MediaImage`, and `IconButton` used by all sections.
- Consumes: `MediaRef` and `getMediaAsset()`.

- [ ] **Step 1: Write the design-token and touch-target tests**

```tsx
import "@/app/globals.css";
import { render, screen } from "@testing-library/react";
import { IconButton } from "@/components/ui/IconButton";

it("exposes the approved Sage Luxury tokens", () => {
  expect(getComputedStyle(document.documentElement).getPropertyValue("--color-bg").trim()).toBe("#EEF3EA");
  expect(getComputedStyle(document.documentElement).getPropertyValue("--color-primary").trim()).toBe("#55735A");
});

it("renders an accessible icon button", () => {
  render(<IconButton label="Mở menu"><span aria-hidden>+</span></IconButton>);
  expect(screen.getByRole("button", { name: "Mở menu" })).toHaveClass("touch-target");
});
```

- [ ] **Step 2: Add the global token contract**

```css
:root {
  --color-bg: #EEF3EA;
  --color-accent: #B7CFAE;
  --color-primary: #55735A;
  --color-text: #26372A;
  --header-height: 88px;
  --container: 1440px;
  --gutter: clamp(20px, 4vw, 72px);
  --section-space: clamp(72px, 10vw, 180px);
  --ease-luxury: cubic-bezier(.22, 1, .36, 1);
}

html { scroll-behavior: smooth; background: var(--color-bg); color: var(--color-text); }
body { margin: 0; overflow-x: clip; }
.touch-target { min-width: 44px; min-height: 44px; }
@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
  *, *::before, *::after { animation-duration: .01ms !important; animation-iteration-count: 1 !important; transition-duration: .01ms !important; }
}
```

- [ ] **Step 3: Implement primitives with semantic HTML**

`MediaImage` resolves local assets, supplies width/height, and requires non-empty alt text unless explicitly decorative. `SectionHeading` renders eyebrow, `h2`, and description. `Container` owns the max width and gutters. `IconButton` requires a label and never accepts an unlabeled icon.

- [ ] **Step 4: Run component and build gates**

```bash
npm run test -- tests/unit/design-system.test.tsx
npm run typecheck
npm run build
```

Expected: PASS; generated HTML contains no remote `regalcomplex.vn` media URL.

- [ ] **Step 5: Commit**

```bash
git add app components/ui tests/unit/design-system.test.tsx
git commit -m "feat: add Sage Luxury design system"
```

---

### Task 5: Build Header, Full-Screen Menu, and Hero TVC

**Files:**
- Create: `components/sections/header/Header.tsx`
- Create: `components/sections/header/MenuOverlay.tsx`
- Create: `components/sections/header/header.css`
- Create: `components/sections/hero/HeroTvc.tsx`
- Create: `components/sections/hero/hero.css`
- Create: `lib/animations/menuTimeline.ts`
- Create: `tests/unit/header-hero.test.tsx`
- Modify: `app/page.tsx`

**Interfaces:**
- `Header({ items, hotline, virtualTourUrl })` controls `MenuOverlay`.
- `HeroTvc({ videoAssetId, posterAssetId })` renders local video and fallback.
- Produces anchors consumed by every navigation E2E test.

- [ ] **Step 1: Write interaction tests**

```tsx
it("opens, traps focus, closes with Escape, and restores focus", async () => {
  const user = userEvent.setup();
  render(<Header items={navigationItems} hotline={project.hotline} virtualTourUrl={project.virtualTourUrl} />);
  const trigger = screen.getByRole("button", { name: "Mở menu" });
  await user.click(trigger);
  expect(screen.getByRole("dialog", { name: "Điều hướng chính" })).toBeVisible();
  await user.keyboard("{Escape}");
  expect(screen.queryByRole("dialog", { name: "Điều hướng chính" })).not.toBeInTheDocument();
  expect(trigger).toHaveFocus();
});

it("renders a local autoplaying muted looping TVC", () => {
  render(<HeroTvc videoAssetId="hero-tvc" posterAssetId="hero-poster" />);
  const video = screen.getByLabelText("Regal Complex Teaser Video");
  expect(video).toHaveAttribute("autoplay");
  expect(video).toHaveAttribute("loop");
  expect(video).toHaveProperty("muted", true);
  expect(video.getAttribute("src")).toMatch(/^\/media\//);
});
```

- [ ] **Step 2: Implement header state and accessible menu behavior**

`Header` must:

- Toggle `aria-expanded` and `aria-controls`.
- Lock body scroll only while the menu is open.
- Move focus into the first menu link.
- Close on link selection, overlay close button, or Escape.
- Restore focus to the trigger.
- Switch compact styling after the first hero viewport.

- [ ] **Step 3: Implement the GSAP menu timeline**

Export this stable interface:

```ts
export type MenuTimelineElements = { overlay: HTMLElement; links: HTMLElement[] };
export function createMenuTimeline(elements: MenuTimelineElements, reducedMotion: boolean): gsap.core.Timeline;
```

The timeline animates overlay opacity/clip-path and link `y`/opacity. When reduced motion is true, set settled state immediately and use a zero-duration timeline.

- [ ] **Step 4: Implement hero media fallback**

On video error, hide the video, retain the poster image, and expose a visually hidden status message. Set `playsInline`, `muted`, `autoPlay`, `loop`, and `preload="metadata"`. Do not call `video.play()` until the browser rejects declarative autoplay.

- [ ] **Step 5: Verify**

```bash
npm run test -- tests/unit/header-hero.test.tsx
npm run typecheck
npm run build
```

Expected: PASS; no focus leak and no remote media URL.

- [ ] **Step 6: Commit**

```bash
git add components/sections/header components/sections/hero lib/animations/menuTimeline.ts tests/unit/header-hero.test.tsx app/page.tsx
git commit -m "feat: add navigation and TVC hero"
```

---

### Task 6: Build Overview Counters and the Location Experience

**Files:**
- Create: `components/sections/overview/Overview.tsx`
- Create: `components/sections/overview/Counter.tsx`
- Create: `components/sections/location/LocationSection.tsx`
- Create: `components/sections/location/LocationMap.tsx`
- Create: `components/sections/location/StaticMapFallback.tsx`
- Create: `lib/animations/useInViewOnce.ts`
- Create: `tests/unit/overview-location.test.tsx`
- Modify: `app/page.tsx`

**Interfaces:**
- `Counter({ value, suffix, active })` animates once and exposes the final value to assistive technology.
- `LocationMap({ projectCoordinates, locations, selectedId, onSelect })` loads Leaflet only near the viewport.
- `LocationSection` owns selected nearby location state.

- [ ] **Step 1: Write counter and selection tests**

```tsx
it("shows the settled counter value for reduced motion", () => {
  mockReducedMotion(true);
  render(<Counter value={20} suffix=" tầng" active />);
  expect(screen.getByText("20 tầng")).toBeVisible();
});

it("selects a nearby location from its button", async () => {
  render(<LocationSection locations={nearbyLocations} projectCoordinates={project.coordinates} />);
  await userEvent.click(screen.getByRole("button", { name: /Ngũ Hành Sơn/i }));
  expect(screen.getByRole("button", { name: /Ngũ Hành Sơn/i })).toHaveAttribute("aria-pressed", "true");
});
```

- [ ] **Step 2: Implement one-shot viewport activation**

`useInViewOnce` returns `{ ref, active }`, uses IntersectionObserver with threshold `0.35`, disconnects after first activation, and returns active immediately under reduced motion or test environments without IntersectionObserver.

- [ ] **Step 3: Implement the overview composition**

Match the desktop and mobile image/text order from the captured reference fixtures. Counters use the data values rather than parsing rendered copy. Reserve image dimensions to avoid layout shift.

- [ ] **Step 4: Implement lazy Leaflet and fallback behavior**

Load `LocationMap` with `next/dynamic({ ssr: false })` only after the location shell is near the viewport. Tile failure or script failure replaces the live map with `StaticMapFallback`, which contains the project location and an external directions link.

- [ ] **Step 5: Verify**

```bash
npm run test -- tests/unit/overview-location.test.tsx
npm run typecheck
npm run build
```

Expected: PASS; Leaflet is absent from the initial server bundle and the static fallback remains usable.

- [ ] **Step 6: Commit**

```bash
git add components/sections/overview components/sections/location lib/animations/useInViewOnce.ts tests/unit/overview-location.test.tsx app/page.tsx
git commit -m "feat: add overview and interactive location"
```

---

### Task 7: Build Design Gallery and Accessible Lightbox

**Files:**
- Create: `components/sections/design-gallery/DesignGallery.tsx`
- Create: `components/sections/design-gallery/design-gallery.css`
- Create: `components/ui/Lightbox.tsx`
- Create: `components/ui/useLightbox.ts`
- Create: `tests/unit/design-gallery.test.tsx`
- Modify: `app/page.tsx`

**Interfaces:**
- `DesignGallery({ items })` opens `Lightbox` by item ID.
- `useLightbox(items)` produces `{ activeIndex, isOpen, open, close, next, previous }`.
- `Lightbox` consumes that state and owns focus trapping, swipe, and keyboard navigation.

- [ ] **Step 1: Write the lightbox state and keyboard test**

```tsx
it("opens the selected image and supports keyboard navigation", async () => {
  const user = userEvent.setup();
  render(<DesignGallery items={designGallery} />);
  await user.click(screen.getByRole("button", { name: /Tòa tháp Mira/i }));
  expect(screen.getByRole("dialog", { name: "Thư viện hình ảnh" })).toBeVisible();
  await user.keyboard("{ArrowRight}");
  expect(screen.getByRole("img", { name: designGallery[1].alt })).toBeVisible();
  await user.keyboard("{Escape}");
  expect(screen.queryByRole("dialog")).not.toBeInTheDocument();
});
```

- [ ] **Step 2: Implement deterministic lightbox state**

Use index wrapping:

```ts
const wrap = (index: number, length: number) => (index + length) % length;
const next = () => setActiveIndex((index) => wrap(index + 1, items.length));
const previous = () => setActiveIndex((index) => wrap(index - 1, items.length));
```

Close must restore focus to the exact gallery trigger that opened the dialog.

- [ ] **Step 3: Implement responsive gallery composition**

Reproduce the approved reference masonry/collage arrangement on desktop, the observed two-column tablet layout, and the single-primary-card mobile layout. The “+N / Xem thêm” control opens the first hidden item and announces the total count.

- [ ] **Step 4: Add gesture and media loading behavior**

Support pointer swipe only after a horizontal displacement of 48 pixels and ignore mostly vertical gestures. Preload only the previous, active, and next lightbox images. Disable transition distance under reduced motion.

- [ ] **Step 5: Verify and commit**

```bash
npm run test -- tests/unit/design-gallery.test.tsx
npm run typecheck
git add components/sections/design-gallery components/ui/Lightbox.tsx components/ui/useLightbox.ts tests/unit/design-gallery.test.tsx app/page.tsx
git commit -m "feat: add design gallery lightbox"
```

---

### Task 8: Build Floor Selection and Apartment Tabs

**Files:**
- Create: `components/sections/floors/FloorSection.tsx`
- Create: `components/sections/floors/FloorSelector.tsx`
- Create: `components/sections/floors/FloorPlan.tsx`
- Create: `components/sections/apartments/ApartmentSection.tsx`
- Create: `components/sections/apartments/ApartmentTabs.tsx`
- Create: `components/sections/apartments/ApartmentGallery.tsx`
- Create: `tests/unit/floors-apartments.test.tsx`
- Modify: `app/page.tsx`

**Interfaces:**
- `FloorSelector({ floors, selectedId, onSelect })` uses a single selected floor ID.
- `FloorPlan({ floor })` renders a plan or a defined “no apartment plan” state.
- `ApartmentTabs({ groups, selectedId, onSelect })` implements the ARIA tabs pattern.

- [ ] **Step 1: Write floor and tabs tests**

```tsx
it("changes floor plan without navigating away", async () => {
  render(<FloorSection floors={floors} />);
  await userEvent.click(screen.getByRole("button", { name: "Tầng 10" }));
  expect(screen.getByRole("img", { name: /Mặt bằng Tầng 10/i })).toBeVisible();
});

it("implements roving keyboard tabs", async () => {
  render(<ApartmentSection groups={apartmentGroups} />);
  const first = screen.getByRole("tab", { name: "Căn 1PN" });
  first.focus();
  await userEvent.keyboard("{ArrowRight}");
  expect(screen.getByRole("tab", { name: "Căn 2PN" })).toHaveFocus();
  expect(screen.getByRole("tabpanel", { name: "Căn 2PN" })).toBeVisible();
});
```

- [ ] **Step 2: Implement floor state with direct-link support**

Initialize from `?floor=<id>` when valid, otherwise select the first residential floor. Replace the query parameter on selection without page navigation. Basement floors render their defined non-apartment state rather than a broken image.

- [ ] **Step 3: Implement the ARIA tabs contract**

Tabs require unique `id`, `aria-controls`, `aria-selected`, and `tabIndex`. ArrowLeft/ArrowRight wrap, Home selects the first, and End selects the last. A pointer click and keyboard selection run the same `onSelect` path.

- [ ] **Step 4: Add transition behavior**

Crossfade plan and apartment media with stable reserved aspect ratios. Desktop may add a short directional transform; mobile and reduced-motion paths use opacity only. Do not unmount headings during transitions.

- [ ] **Step 5: Verify and commit**

```bash
npm run test -- tests/unit/floors-apartments.test.tsx
npm run typecheck
npm run build
git add components/sections/floors components/sections/apartments tests/unit/floors-apartments.test.tsx app/page.tsx
git commit -m "feat: add floor and apartment explorers"
```

---

### Task 9: Build Amenities and Project-Progress Sliders

**Files:**
- Create: `components/ui/ContentSlider.tsx`
- Create: `components/sections/amenities/AmenitiesSection.tsx`
- Create: `components/sections/progress/ProgressSection.tsx`
- Create: `tests/unit/content-slider.test.tsx`
- Modify: `app/page.tsx`

**Interfaces:**
- `ContentSlider<T>({ items, getKey, renderItem, label, slidesPerView })` wraps Swiper once.
- `AmenitiesSection` and `ProgressSection` supply typed content and section-specific cards.

- [ ] **Step 1: Write slider accessibility tests**

```tsx
it("labels navigation and announces the active slide", async () => {
  render(<AmenitiesSection items={amenities} />);
  expect(screen.getByRole("region", { name: "Tiện ích nội khu" })).toBeVisible();
  await userEvent.click(screen.getByRole("button", { name: "Tiện ích tiếp theo" }));
  expect(screen.getByRole("status")).toHaveTextContent(/2 trên/);
});
```

- [ ] **Step 2: Implement the shared Swiper adapter**

Configure keyboard, a11y, observer, and touch modules. Use explicit responsive settings:

```ts
const breakpoints = {
  0: { slidesPerView: 1.08, spaceBetween: 16 },
  768: { slidesPerView: 2.1, spaceBetween: 24 },
  1024: { slidesPerView: 3, spaceBetween: 32 }
};
```

Disable autoplay. Previous/next buttons sit outside the slide DOM and expose section-specific accessible names.

- [ ] **Step 3: Implement amenity and progress cards**

Amenity cards preserve the reference image-to-copy hierarchy and “+N” badge. Progress cards use a machine-readable `dateTime`, localized display date, local media, and a single-entry mobile view.

- [ ] **Step 4: Verify and commit**

```bash
npm run test -- tests/unit/content-slider.test.tsx
npm run typecheck
git add components/ui/ContentSlider.tsx components/sections/amenities components/sections/progress tests/unit/content-slider.test.tsx app/page.tsx
git commit -m "feat: add amenities and progress sliders"
```

---

### Task 10: Implement the Lead Domain Before External Adapters

**Files:**
- Create: `lib/leads/schema.ts`
- Create: `lib/leads/types.ts`
- Create: `lib/leads/ports.ts`
- Create: `lib/leads/service.ts`
- Create: `lib/leads/templates.ts`
- Create: `tests/unit/lead-schema.test.ts`
- Create: `tests/unit/lead-service.test.ts`
- Create: `tests/unit/mail-templates.test.ts`

**Interfaces:**
- `parseLead(input): LeadInput` normalizes and validates untrusted input.
- `submitLead(input, context, dependencies): Promise<LeadResult>` owns orchestration.
- Ports: `LeadRepository`, `MailSender`, `MailOutbox`, `RateLimiter`, and `TraceLogger`.

- [ ] **Step 1: Write schema failures and normalization tests**

```ts
it("normalizes Vietnamese phone input", () => {
  expect(parseLead({ name: " Anh ", phone: "0385 144 450", email: "A@EXAMPLE.COM", message: "", website: "", submissionToken: crypto.randomUUID() })).toMatchObject({
    name: "Anh", phone: "0385144450", email: "a@example.com"
  });
});

it.each(["", "123", "+84000000000"])("rejects invalid phone %s", (phone) => {
  expect(() => parseLead({ name: "Anh", phone, email: "a@example.com", message: "", website: "", submissionToken: crypto.randomUUID() })).toThrow();
});
```

- [ ] **Step 2: Define the domain contracts**

```ts
export type LeadInput = { name: string; phone: string; email: string; message: string; submissionToken: string };
export type LeadContext = { ipHash: string; userAgent: string; now: Date; traceId: string };
export type LeadResult = { ok: true; traceId: string; mailStatus: "sent" | "queued" } | { ok: false; traceId: string; code: "INVALID" | "RATE_LIMITED" | "SHEETS_UNAVAILABLE" };

export interface LeadRepository {
  findByToken(token: string): Promise<{ traceId: string } | null>;
  append(lead: LeadInput, context: LeadContext): Promise<void>;
}
export interface MailSender { sendAdministrator(lead: LeadInput, traceId: string): Promise<void>; sendCustomer(lead: LeadInput, traceId: string): Promise<void>; }
export interface MailOutbox { enqueue(lead: LeadInput, traceId: string, targets: Array<"administrator" | "customer">): Promise<void>; }
export interface RateLimiter { consume(key: string, now: Date): Promise<boolean>; }
export interface TraceLogger {
  info(event: string, fields: { traceId: string; code?: string }): void;
  error(event: string, fields: { traceId: string; code: string }): void;
}
```

- [ ] **Step 3: Write service tests for success, duplicate, and partial mail failure**

```ts
it("does not duplicate an existing sheet row", async () => {
  repository.findByToken.mockResolvedValue({ traceId: "existing" });
  const result = await submitLead(validLead, context, dependencies);
  expect(repository.append).not.toHaveBeenCalled();
  expect(result).toEqual({ ok: true, traceId: "existing", mailStatus: "sent" });
});

it("queues failed mail after the sheet write", async () => {
  mailer.sendCustomer.mockRejectedValue(new Error("smtp unavailable"));
  const result = await submitLead(validLead, context, dependencies);
  expect(repository.append).toHaveBeenCalledTimes(1);
  expect(outbox.enqueue).toHaveBeenCalledWith(validLead, context.traceId, ["customer"]);
  expect(result).toEqual({ ok: true, traceId: context.traceId, mailStatus: "queued" });
});
```

- [ ] **Step 4: Implement service ordering exactly**

`submitLead` must rate-limit, check idempotency, append to Sheets, settle both mail promises independently, enqueue only failed targets, and return success after the Sheet write. It must never enqueue or send mail if the Sheet append fails.

- [ ] **Step 5: Implement safe mail templates**

Administrator HTML contains name, phone, email, message, and trace ID with HTML escaping. Customer HTML contains name, hotline, address, thank-you copy, and trace ID; it excludes phone, original message, IP hash, and user agent.

- [ ] **Step 6: Verify coverage and commit**

```bash
npm run test:coverage -- tests/unit/lead-schema.test.ts tests/unit/lead-service.test.ts tests/unit/mail-templates.test.ts
git add lib/leads tests/unit/lead-schema.test.ts tests/unit/lead-service.test.ts tests/unit/mail-templates.test.ts
git commit -m "feat: add tested lead domain"
```

Expected: lead-domain lines, functions, branches, and statements each meet 90% even though the repository-wide floor is 80%.

---

### Task 11: Implement Google Sheets, SMTP, Rate Limit, and Retry Adapters

**Files:**
- Create: `lib/integrations/env.ts`
- Create: `lib/integrations/googleSheetsLeadRepository.ts`
- Create: `lib/integrations/googleSheetsMailOutbox.ts`
- Create: `lib/integrations/nodemailerMailSender.ts`
- Create: `lib/integrations/memoryRateLimiter.ts`
- Create: `lib/integrations/logger.ts`
- Create: `app/api/leads/route.ts`
- Create: `app/api/mail-retry/route.ts`
- Create: `tests/integration/leads-route.test.ts`
- Create: `tests/integration/mail-retry-route.test.ts`

**Interfaces:**
- Implements every Task 10 port.
- `POST /api/leads` accepts JSON and returns `{ ok, traceId, mailStatus? }`.
- `POST /api/mail-retry` requires `Authorization: Bearer ${MAIL_RETRY_SECRET}`.

- [ ] **Step 1: Write route contract tests with dependency injection**

```ts
it("returns 201 after a Sheet write even when mail is queued", async () => {
  const request = leadRequest(validPayload);
  const response = await POST(request, { submit: async () => ({ ok: true, traceId: "trace-1", mailStatus: "queued" }) });
  expect(response.status).toBe(201);
  await expect(response.json()).resolves.toEqual({ ok: true, traceId: "trace-1", mailStatus: "queued" });
});

it("does not reveal adapter errors", async () => {
  const response = await POST(leadRequest(validPayload), { submit: async () => ({ ok: false, traceId: "trace-2", code: "SHEETS_UNAVAILABLE" }) });
  expect(response.status).toBe(503);
  await expect(response.json()).resolves.toEqual({ ok: false, traceId: "trace-2", code: "TEMPORARILY_UNAVAILABLE" });
});
```

- [ ] **Step 2: Validate environment once on the server**

Use a Zod schema that replaces literal `\\n` in `GOOGLE_PRIVATE_KEY` with newline characters, parses `SMTP_PORT` as an integer, requires `MAIL_OUTBOX_ENCRYPTION_KEY` to decode to exactly 32 bytes, and refuses to instantiate adapters when any required value is empty. Never import this module from a client component.

- [ ] **Step 3: Implement the Sheets layouts**

`Leads` columns:

```text
created_at | trace_id | submission_token | name | phone | email | message | ip_hash | user_agent | mail_status
```

`MailOutbox` columns:

```text
created_at | trace_id | target | encrypted_payload | attempts | next_attempt_at | status | last_error_code
```

Search `submission_token` before append. Store no raw IP address. Truncate user agent and message to explicit limits from `schema.ts`.

Encrypt each outbox payload with AES-256-GCM using a fresh 12-byte nonce and `MAIL_OUTBOX_ENCRYPTION_KEY`. Store `version.base64(nonce).base64(authTag).base64(ciphertext)` and reject any row whose authentication tag fails. Never log decrypted payloads.

- [ ] **Step 4: Implement SMTP and retry behavior**

Create one pooled Nodemailer transport. `mail-retry` claims due rows, retries up to five times with delays of 5, 15, 60, 240, and 720 minutes, and marks permanent failure after the fifth attempt. The retry response returns counts only, never payloads.

- [ ] **Step 5: Implement bounded rate limiting**

Use a fixed-window in-memory limiter keyed by HMAC-SHA256 of client IP with `IP_HASH_SECRET`. Allow five requests per 15 minutes, periodically remove expired keys, and document that horizontally scaled hosting requires a shared limiter before adding replicas.

- [ ] **Step 6: Run adapter contract tests**

```bash
npm run test -- tests/integration/leads-route.test.ts tests/integration/mail-retry-route.test.ts
npm run typecheck
```

Expected: PASS using mocked Google and SMTP clients; no real email or Sheet write during tests.

- [ ] **Step 7: Commit**

```bash
git add lib/integrations app/api tests/integration
git commit -m "feat: connect Sheets and email delivery"
```

---

### Task 12: Build Contact Form and Footer

**Files:**
- Create: `components/sections/contact/ContactSection.tsx`
- Create: `components/sections/contact/LeadForm.tsx`
- Create: `components/sections/contact/leadFormReducer.ts`
- Create: `components/sections/footer/Footer.tsx`
- Create: `tests/unit/lead-form.test.tsx`
- Modify: `app/page.tsx`

**Interfaces:**
- `LeadForm({ endpoint = "/api/leads" })` submits JSON and renders an accessible status.
- `Footer({ project })` uses the typed contact object; it never hardcodes phone/address.

- [ ] **Step 1: Write form behavior tests**

```tsx
it("blocks invalid input and focuses the first error", async () => {
  render(<LeadForm />);
  await userEvent.click(screen.getByRole("button", { name: "Đăng ký ngay" }));
  expect(screen.getByLabelText("Họ và tên")).toHaveFocus();
  expect(screen.getByRole("alert")).toHaveTextContent("Vui lòng nhập họ và tên");
});

it("announces success and rotates the submission token", async () => {
  server.use(successfulLeadHandler);
  render(<LeadForm />);
  await fillValidLead();
  await userEvent.click(screen.getByRole("button", { name: "Đăng ký ngay" }));
  expect(await screen.findByRole("status")).toHaveTextContent("Đăng ký thành công");
  expect(screen.getByLabelText("Họ và tên")).toHaveValue("");
});
```

- [ ] **Step 2: Implement reducer states**

Use the explicit union:

```ts
type LeadFormState =
  | { status: "idle"; submissionToken: string }
  | { status: "submitting"; submissionToken: string }
  | { status: "success"; traceId: string; submissionToken: string }
  | { status: "error"; code: string; submissionToken: string };
```

Prevent double submit while `submitting`. Rotate the token only after success. Retain user-entered values after failure.

- [ ] **Step 3: Implement form accessibility and honeypot**

Associate every label, input, description, and error using IDs. The honeypot field is named `website`, visually hidden from humans, excluded from tab order, and left blank. Use `aria-live="polite"` for success and `role="alert"` for blocking errors.

- [ ] **Step 4: Implement the contact composition and footer**

Match the reference contact/footer composition while using the Sage palette and local media. Render phone as `tel:0385144450` and address exactly as approved. Keep the submit button at least 44 pixels high.

- [ ] **Step 5: Verify and commit**

```bash
npm run test -- tests/unit/lead-form.test.tsx
npm run typecheck
git add components/sections/contact components/sections/footer tests/unit/lead-form.test.tsx app/page.tsx
git commit -m "feat: add consultation form and footer"
```

---

### Task 13: Integrate Global Scroll Motion and Reduced-Motion Paths

**Files:**
- Create: `lib/animations/gsap.ts`
- Create: `lib/animations/useReducedMotion.ts`
- Create: `components/ui/Reveal.tsx`
- Create: `components/ui/ParallaxMedia.tsx`
- Create: `components/ui/ScrollProgress.tsx`
- Create: `tests/unit/motion.test.tsx`
- Modify: all section CSS files that receive motion states

**Interfaces:**
- `Reveal({ children, distance, delay })` exposes settled content without JavaScript.
- `ParallaxMedia({ children, strength })` animates transform only.
- `useReducedMotion()` is the single motion preference source.

- [ ] **Step 1: Write reduced-motion tests**

```tsx
it("renders the settled reveal state when reduced motion is enabled", () => {
  mockReducedMotion(true);
  render(<Reveal><p>Nội dung</p></Reveal>);
  expect(screen.getByText("Nội dung").closest("[data-motion]")).toHaveAttribute("data-motion", "settled");
});

it("never hides server-rendered content before hydration", () => {
  const html = renderToString(<Reveal><p>Nội dung</p></Reveal>);
  expect(html).not.toContain("opacity:0");
});
```

- [ ] **Step 2: Register GSAP once**

`lib/animations/gsap.ts` must guard browser-only registration and export the same `gsap` and `ScrollTrigger` instances. Components create animations in `useLayoutEffect`, scope with `gsap.context`, and call `context.revert()` on cleanup.

- [ ] **Step 3: Implement progressive enhancement**

All server-rendered content starts visible. After hydration, a `data-motion-ready` marker permits GSAP to set starting states immediately before animating. If JavaScript fails, content remains readable. Reveal triggers once at 20% visibility; parallax updates only while its section intersects.

- [ ] **Step 4: Tune against motion evidence**

For each reference entry in `tests/fixtures/reference/motion-notes.json`, record the matching local trigger, start state, settled state, duration, easing, and mobile/reduced-motion override. Use only transform, opacity, and clip-path unless the fixture demonstrates a necessary exception.

- [ ] **Step 5: Verify and commit**

```bash
npm run test -- tests/unit/motion.test.tsx
npm run typecheck
npm run build
git add lib/animations components/ui app components/sections tests/unit/motion.test.tsx
git commit -m "feat: add responsive scroll motion"
```

---

### Task 14: Add End-to-End, Accessibility, and Visual Regression Gates

**Files:**
- Modify: `playwright.config.ts`
- Create: `tests/e2e/homepage.spec.ts`
- Create: `tests/e2e/accessibility.spec.ts`
- Create: `tests/e2e/lead-form.spec.ts`
- Create: `tests/e2e/visual.spec.ts`
- Create: `tests/e2e/motion.spec.ts`
- Create: `tests/e2e/helpers/stabilizePage.ts`
- Create: `tests/e2e/helpers/mockLeadApi.ts`
- Create: `lighthouserc.json`

**Interfaces:**
- Produces one repeatable acceptance command: `npm run verify`.
- Uses named Playwright projects for Chromium behavior and five visual viewport widths.

- [ ] **Step 1: Configure deterministic projects**

Add npm script:

```json
"verify": "npm run lint && npm run typecheck && npm run test:coverage && npm run build && npm run test:e2e && npm run test:visual && npm run lighthouse"
```

Visual projects use widths 375, 768, 1024, 1440, and 1920 with fixed height 900, locale `vi-VN`, timezone `Asia/Ho_Chi_Minh`, reduced motion `no-preference`, and animations disabled only after the test captures required motion checkpoints.

- [ ] **Step 2: Implement core behavior E2E tests**

`homepage.spec.ts` must cover:

```ts
test("menu anchors, gallery, floor, tabs, and slider work", async ({ page }) => {
  await page.goto("/");
  await page.getByRole("button", { name: "Mở menu" }).click();
  await page.getByRole("link", { name: "Mặt bằng tầng" }).click();
  await expect(page.locator("#mat-bang")).toBeInViewport();
  await page.getByRole("button", { name: "Tầng 10" }).click();
  await expect(page.getByRole("img", { name: /Mặt bằng Tầng 10/ })).toBeVisible();
  await page.getByRole("tab", { name: "Căn 2PN" }).click();
  await expect(page.getByRole("tabpanel", { name: "Căn 2PN" })).toBeVisible();
});
```

- [ ] **Step 3: Implement form E2E without external writes**

Intercept `/api/leads`, assert the normalized payload and honeypot value, return a deterministic trace ID, and confirm success UI. A separate integration suite from Task 11 covers adapters; browser tests never send real email or Sheet rows.

- [ ] **Step 4: Implement accessibility gates**

Run axe after initial load, after opening the menu, after opening the lightbox, after switching apartment tabs, and after displaying form errors. Fail on serious or critical violations. Add explicit keyboard-only journeys and verify visible focus.

- [ ] **Step 5: Implement visual and motion comparison**

For each required viewport:

1. Stabilize fonts, media poster, date, sliders, and network.
2. Capture section screenshots rather than one extremely tall page.
3. Compare against approved local Sage baselines with `maxDiffPixelRatio: 0.01`.
4. Capture motion start, midpoint, and settled states for menu, hero reveal, overview counters, gallery, floor transition, and apartment tab transition.
5. Compare the layout geometry to reference fixtures while masking only approved color/contact differences.

- [ ] **Step 6: Configure Lighthouse CI**

`lighthouserc.json` asserts:

```json
{
  "ci": {
    "collect": { "startServerCommand": "npm start", "url": ["http://localhost:3000/"], "numberOfRuns": 3 },
    "assert": { "assertions": {
      "categories:performance": ["error", { "minScore": 0.85 }],
      "categories:accessibility": ["error", { "minScore": 0.90 }],
      "categories:seo": ["error", { "minScore": 0.95 }],
      "categories:best-practices": ["error", { "minScore": 0.90 }]
    }}
  }
}
```

- [ ] **Step 7: Run the complete verification gate**

```bash
npm run verify
```

Expected: all unit/integration/E2E/visual tests pass, production build succeeds, and all four Lighthouse floors pass across three runs.

- [ ] **Step 8: Commit**

```bash
git add package.json playwright.config.ts tests/e2e lighthouserc.json
git commit -m "test: add production acceptance gates"
```

---

### Task 15: Add Hosting Runbook and Perform Release Validation

**Files:**
- Create: `docs/deployment.md`
- Create: `docs/asset-sources.md`
- Create: `scripts/verify-production.mjs`
- Modify: `README.md`

**Interfaces:**
- Produces: a copy/paste deployment runbook for a Node.js-capable private host.
- Produces: `node scripts/verify-production.mjs https://target.example` for post-deploy smoke checks.

- [ ] **Step 1: Document the hosting contract**

`docs/deployment.md` must require:

- Node.js 22 and `npm ci`.
- Persistent deployment release directory containing `.next`, `public`, and production dependencies.
- Reverse proxy with HTTPS, HTTP/2 or HTTP/3, compression, and forwarded client IP.
- Environment variables from `.env.example` supplied by the host secret manager.
- Google service account share access to both `Leads` and `MailOutbox` tabs.
- Hosting cron calling `POST /api/mail-retry` every five minutes with bearer secret.
- Process supervision with graceful restart and log rotation.
- A rollback that switches the release symlink to the previous build without modifying Google Sheets.

- [ ] **Step 2: Implement production smoke verification**

`scripts/verify-production.mjs` must check:

```text
GET / -> 200 and contains the approved address
GET /media/...hero poster -> 200 with immutable cache header
POST /api/leads malformed payload -> 400 without internal error detail
POST /api/mail-retry without secret -> 401
HTML contains no regalcomplex.vn media src or srcset
Security headers include X-Content-Type-Options and a restrictive Referrer-Policy
```

Do not submit a valid lead in production smoke verification.

- [ ] **Step 3: Run local release verification**

```bash
npm ci
npm run verify
npm run build
npm start
node scripts/verify-production.mjs http://127.0.0.1:3000
```

Expected: every command exits 0. Report static/build success separately from real deployed browser, Sheets, SMTP, and cron validation.

- [ ] **Step 4: Perform controlled live integration checks**

On staging with user-supplied credentials:

1. Submit one marked test lead.
2. Verify exactly one `Leads` row with matching trace ID.
3. Verify exactly one administrator email and one customer confirmation.
4. Temporarily route SMTP to a failing test transport; verify the Sheet write succeeds and outbox row appears.
5. Restore SMTP and invoke retry; verify the outbox row becomes sent without a second lead row.
6. Test real iOS Safari and Android Chrome for menu, video, gallery, floor selector, sliders, and form.

- [ ] **Step 5: Update project README and commit**

README must include local setup, asset sync, test commands, required environment keys, deployment document link, and the explicit distinction between build success and live integration validation.

```bash
git add README.md docs/deployment.md docs/asset-sources.md scripts/verify-production.mjs
git commit -m "docs: add deployment and release runbook"
```

---

## Final Acceptance Checklist

- [ ] `git status -sb` is clean.
- [ ] `npm ci` succeeds from a clean checkout.
- [ ] `npm run verify` passes.
- [ ] No production HTML, CSS, JSON, or JavaScript hotlinks source-site media.
- [ ] Asset manifest hashes match local files.
- [ ] Sage Luxury colors are the only visual identity difference.
- [ ] Hotline and address match the approved values everywhere.
- [ ] Google Sheets receives exactly one row per submission token.
- [ ] Administrator and customer emails are delivered or persist in the retry outbox.
- [ ] Five viewport visual baselines are approved.
- [ ] Keyboard, reduced-motion, iOS Safari, and Android Chrome checks pass.
- [ ] Production Lighthouse meets all four score floors.
- [ ] Static/build verification and live Sheets/SMTP/cron validation are reported separately.
