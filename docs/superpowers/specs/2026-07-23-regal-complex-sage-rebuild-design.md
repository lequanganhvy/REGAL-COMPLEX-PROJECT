# Regal Complex Sage Rebuild Design

## 1. Objective

Build a production website that reproduces the layout, responsive behavior, interactions, and animation character of `https://regalcomplex.vn/#tvc`, while changing the visual identity to the approved Sage Luxury palette.

The user confirmed authorization to reuse the source website's images, videos, logos, and content. Production must serve downloaded local copies rather than hotlinking the source site.

The only requested content changes are:

- Hotline: `0385144450`
- Address: `06 Đường Bình Hoà 2, Cẩm Lệ, Đà Nẵng`
- Lead submissions: write to Google Sheets, notify an administrator by email, and send a confirmation email to the customer

## 2. Success Criteria

- Reproduce the reference website's section order, layout proportions, responsive behavior, interactions, and animation states.
- Intentional visual differences are limited to the Sage Luxury color system, the new hotline, and the new address.
- Support responsive layouts at 375, 768, 1024, 1440, and 1920 CSS pixels.
- Operate on a private Node.js-capable hosting environment.
- Serve all authorized image, video, SVG, and font assets locally in production.
- Submit valid leads reliably to Google Sheets and both email destinations without exposing credentials to the browser.
- Meet production Lighthouse targets: Performance 85 or higher, Accessibility 90 or higher, SEO 95 or higher, and Best Practices 90 or higher.

## 3. Approved Visual System

The selected direction is **A — Sage Luxury**.

| Role | Color |
| --- | --- |
| Main background | `#EEF3EA` |
| Light accent | `#B7CFAE` |
| Primary brand | `#55735A` |
| High-contrast text | `#26372A` |

Original photography and video retain their natural color. Use a green overlay only behind overlaid text that fails WCAG AA contrast without it; select the lowest opacity that passes the contrast check. The palette applies to navigation, buttons, slider indicators, section accents, interactive states, form controls, and overlays.

## 4. Architecture

Use Next.js with TypeScript on a Node.js server.

- `app/` owns the page shell, metadata, SEO, and route handlers.
- `components/sections/` contains one bounded component for each homepage section.
- `components/ui/` contains reusable navigation, slider, lightbox, heading, button, and animation primitives.
- `content/` contains project copy, contact details, nearby places, gallery categories, floor data, apartment tabs, and amenity data.
- `public/media/` contains authorized local images, video, SVG, and fonts.
- `lib/animations/` contains GSAP timelines, scroll triggers, parallax, counters, and reduced-motion behavior.
- `lib/leads/` contains lead validation, Google Sheets integration, mail delivery, rate limiting, idempotency, and structured error handling.
- `app/api/leads/route.ts` is the only browser-facing lead submission endpoint.

Pages render server-side for search visibility. Only components that require browser state, animation, sliders, maps, or forms become client components.

## 5. Page Sections and Behavior

The rebuild includes the observable functional areas of the reference site:

1. Responsive header with logo, contact action, 360-degree virtual-tour link, and full-screen menu.
2. Hero TVC video with autoplay, muted playback, loop, poster fallback, and responsive cropping.
3. Project overview with reveal transitions and counters that run once on first entry into the viewport.
4. Location section with an interactive map, project marker, and nearby-location controls.
5. Design-inspiration gallery with responsive composition and keyboard/swipe-capable lightbox.
6. Interactive building and floor-plan section, including selectable floors and associated detail views.
7. Apartment section with category tabs, image transitions, descriptions, and gallery expansion.
8. Internal-amenities slider with previous/next, drag/swipe, focus, and keyboard support.
9. Project-progress section with dated entries, associated media, previous/next navigation, drag/swipe, and a responsive single-entry mobile view.
10. Contact section and consultation form.
11. Footer with updated hotline and address.

The content model must keep business content separate from component code so text and contact details can be edited without rewriting the interface.

## 6. Motion Design

- Reproduce the reference site's header transition, section reveals, counters, parallax, image scaling, gallery transitions, tab transitions, floor transitions, slider motion, and menu choreography.
- Prefer `transform` and `opacity`; avoid layout-triggering animation properties.
- Desktop receives the complete motion treatment.
- Tablet preserves the same hierarchy with adjusted distances and durations.
- Mobile uses shorter, lighter transitions while preserving the visual sequence.
- Honor `prefers-reduced-motion` by removing parallax and continuous decorative motion, shortening transitions, and making content immediately available.
- Animation must not block navigation, form input, keyboard interaction, or content visibility.

Visual regression captures must compare stable pre-animation, midpoint, and settled states where a single screenshot cannot describe the behavior.

## 7. Responsive Design

- Preserve the reference composition at the five required viewport widths.
- Convert multi-column content to the corresponding stacked or carousel presentation on narrow screens.
- Keep touch targets at least 44 by 44 CSS pixels.
- Support mouse and keyboard on every interactive control; additionally support touch and swipe on sliders, galleries, and the lightbox.
- Prevent horizontal overflow, content clipping, and fixed-header overlap.
- Validate mobile viewport height changes and safe areas on iOS Safari.

## 8. Asset Acquisition and Management

Create an auditable asset manifest containing:

- Original source URL
- Local file path
- Media type
- Byte size and intrinsic dimensions or duration
- Content hash
- Consuming section

The acquisition script runs manually and only against authorized public URLs from the source site. It preserves every downloaded source artifact and generates WebP/AVIF or responsive derivatives alongside it. Production must never depend on source-site URLs.

Image delivery uses responsive sizes and modern formats. Video uses a poster, conservative preload policy, and a fallback message. Heavy galleries, maps, and off-screen sections initialize near the viewport rather than at first page load.

## 9. Lead Submission and Email

The consultation form collects name, phone, email, and message. Name and phone are required. Email is required when a customer confirmation email is expected.

Server flow:

1. Normalize and validate the request.
2. Reject the honeypot field, invalid data, duplicate submission token, or excessive IP rate.
3. Append a row to Google Sheets with server timestamp and trace ID.
4. Send an administrator notification containing the submitted lead fields and trace ID.
5. Send a customer confirmation containing the customer's name, hotline `0385144450`, project address, and a thank-you message. Do not echo the complete sensitive payload.
6. Return a stable success response only after the Google Sheets write succeeds. Record partial mail failure for retry without duplicating the sheet row.

Required deployment secrets:

- `GOOGLE_SERVICE_ACCOUNT_EMAIL`
- `GOOGLE_PRIVATE_KEY`
- `GOOGLE_SHEET_ID`
- `GOOGLE_SHEET_TAB`
- `LEAD_NOTIFICATION_TO`
- `MAIL_FROM`
- SMTP or selected transactional mail provider credentials

The user will supply email addresses and credentials during deployment configuration. These values must never be committed.

## 10. Failure Handling and Operations

- Assign every lead request a trace ID and log structured status without logging credentials.
- Distinguish validation, rate-limit, Google Sheets, administrator-mail, and customer-mail failures.
- Make Google Sheets writes idempotent by submission token.
- Queue or persist mail retry metadata after a successful Sheets write so email failure does not create duplicate rows.
- Display concise Vietnamese success and failure messages with an accessible live region.
- Provide poster/image fallbacks for failed media and a static location fallback when the map fails.

## 11. Testing and Acceptance

### Automated tests

- Unit tests for validation, normalization, duplicate detection, rate limiting, Sheets row mapping, email templates, and retry decisions.
- Integration tests for complete success, Sheets failure, administrator-mail failure, customer-mail failure, and duplicate submission.
- Playwright coverage for menu navigation, anchor scrolling, apartment tabs, gallery, lightbox, floor selection, amenity slider, media fallbacks, and form submission.
- Accessibility checks for landmarks, labels, keyboard traversal, focus management, contrast, and reduced motion.
- Visual regression at 375, 768, 1024, 1440, and 1920 pixels.

### Browser matrix

- Current Chrome, Safari, Firefox, and Edge desktop releases.
- iOS Safari and Android Chrome through real-device testing or representative emulation.

### Acceptance rule

Differences from the reference are defects unless they are caused by the approved Sage Luxury palette, the updated hotline/address, accessibility requirements, reduced-motion behavior, or documented performance adaptations that do not change the settled visual result.

## 12. Delivery Boundaries

This scope includes the public marketing website, locally hosted authorized assets, lead capture, Google Sheets, administrator notification email, and customer confirmation email.

It does not include a CMS, customer account system, sales CRM, analytics dashboard, or content administration interface. These may be added as separate projects after the public website is complete.
