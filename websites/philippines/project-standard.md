# Philippines Website Project Standard

Reference baseline: `mavv-construction-services` + `mother/section-specifics/*.md`.
Use this for PH projects as a practical standard, then adapt to client data and scope.

## 1) Core Rules

- English-first (no i18n unless explicitly requested).
- Clean, premium, readable UI (Scandinavian-leaning structure).
- Use only verified business details; do not guess legal/registration data.
- No fake trust content: no made-up stats, counters, or claims.

## 2) Global Layout

- Use a centered wide container (around max 1600px) with responsive side padding.
- Keep full-width only where intentional (hero background, map embed).
- Maintain clear section spacing and hierarchy.
- Keep section titles clean: no decorative divider lines attached to headings.
- Default section order after hero: **About first, then Services** (unless project scope explicitly requires otherwise).

## 3) Header / Topbar / Navbar Standard

- Header and topbar are stacked over hero.
- Start transparent on hero, become solid on scroll.
- Keep high contrast in both states (logo + links readable).
- Include one always-visible desktop CTA button.

### Topbar (desktop)

- Mandatory: phone and email.
- Mandatory: socials.
- Optional: address.
- PH: language toggle is optional (usually omitted unless requested).

### Navbar behavior

- Logo left, links center/right, CTA visible on desktop.
- On desktop hero state, keep primary nav links visually centered in the navbar.
- Default PH nav link order:
  - `Home`
  - `About Us`
  - `Service`
  - `Gallery`
  - `Review`
  - `Service Area`
  - `Contact`
- All links smooth-scroll to section targets.
- If Lenis exists, use it; otherwise use native smooth scroll with offset.
- Offset baseline: desktop `-140`, mobile `-90`.
- Ensure every nav target has matching `id`.
- Same-page nav behavior: if user clicks the nav link for the page/section they are already on, it should still scroll back to the correct top target (e.g., clicking Home while already on Home scrolls to absolute top).
- Home re-click behavior (desktop + mobile): when already on `/`, clicking `Home` again must smoothly scroll to absolute top instead of doing no action.
- Multi-page behavior: if user is already on that page and clicks its nav link again, trigger smooth scroll to top; if on another page, navigate first then scroll after render.
- Services nav should support a **personalized desktop hover dropdown** listing actual service names (not generic labels).
- Clicking a dropdown item must smooth-scroll directly to that specific service block.
- Each service block must have a stable unique `id` (e.g. `#service-leak-repair-tracing`) used by both nav dropdown and deep links.
- Header/topbar/navbar should avoid unnecessary divider lines in hero overlay state; prefer a clean borderless bottom edge unless a project specifically needs separators.

### Mobile nav

- Right-side drawer: `w-[min(85vw,360px)]`.
- Backdrop: `bg-black/40 backdrop-blur-sm`.
- Drawer contains nav links + CTA + topbar info at bottom.
- In mobile drawer layout, the location/social info block must be pinned to the very bottom (`mt-auto` pattern) regardless of nav item count.
- Any social links shown inside the mobile drawer must use recognizable icon/logo buttons (not text-only social labels/links).
- If desktop Services has a hover dropdown, mobile must provide a tap-expand Services submenu (accordion/dropdown) with:
  - individual service deep links matching desktop dropdown
- Do not add a redundant `All Services` submenu item when the main `Services` nav label already routes to `/services`.
- Mobile `Services` row should support dual actions: tapping the label navigates to `/services`, while tapping the chevron/icon toggles the services submenu.
- Lock scroll when drawer is open.
- Use `data-lenis-prevent` on drawer/overlay when Lenis is used.

### Overlay / lightbox scroll lock

- Any fullscreen overlay (image lightbox, modal, gallery viewer, etc.) must lock background scroll while open.
- Apply the same lock discipline as mobile navbar drawer (`document.body.style.overflow = "hidden"` with cleanup restore on close/unmount).
- If Lenis is used, add `data-lenis-prevent` to overlay/backdrop containers in addition to body lock.

## 4) Hero Section Standard

- Hero should be a true first-screen section (`h-screen`), not extended overflow that forces extra scroll before next section.
- Initial viewport should show the complete hero composition (headline/copy/primary CTAs) without needing to scroll further.
- Use 3 high-quality rotating images when possible.
- Overlay should be 50% for text readability (`~bg-black/50` equivalent).
- Keep layout uncluttered: no stat cards in hero.
- Hero text must be responsively clamped so headline never collides with navbar or pushes outside the visible hero composition.
- Hero content block should remain vertically balanced (typically centered or lower-center), not hard-pinned to top.
- Content pattern:
  - Option A: brand-led (logo + 2 CTAs), or
  - Option B: message-led (headline + short description + 2 CTAs).

## 5) Services Section Standard

- Use modern layout (cards/rows), avoid old crowded grids.
- Home section should be a concise preview.
- Add section-level anchor IDs for each listed service so navbar dropdown deep-links work.
- If services are more than 6:
  - Home: max 4 cards + "View All Services" button.
  - Create dedicated `/services` page with full list in row layout.
  - Add services dropdown in nav linking to anchors.
- Keep descriptions concise; use truncation/read-more when needed.

## 6) About Section Standard

- Use concise, factual company story from real source data.
- Prefer real social/business images.
- Optional rotating/fade image block with 2-3 photos.
- Never use fake stat cards ("100% satisfaction", etc.).

## 7) Gallery / Projects Standard

- Choose based on content quality:
  - Gallery: broad photo showcase.
  - Projects: story-based per project with grouped images.
- Lightbox must use `ReactDOM.createPortal(..., document.body)`.
- Include smooth thumbnail and lightbox open/close transitions.
- Suggested gallery baseline: paginated 4x2 grid.

## 8) Reviews Standard (PH)

- Use only real reviews from verifiable sources.
- PH priority sources:
  - Google Business
  - Facebook
- Use icon/logo style buttons for external review links.
- If no reliable review data exists, omit review section instead of fabricating.
- If using "Client Platform Reviews" strip:
  - Keep it as one compact full-width row on desktop (single-line reviewer list).
  - Use hover/focus tooltip (or equivalent) to show the review description/details.
  - On smaller screens, allow horizontal scrolling instead of wrapping into crowded multi-line blocks.

## 9) Contact Section Standard

- Two-column layout:
  - Column 1: contact details.
  - Column 2: contact form.
- Form and details columns should feel balanced in height.
- Avoid excessive white space: prefer compact vertical rhythm and content cards/panels when section feels too sparse.
- Include verified contact fields only:
  - phone/mobile, email, address, socials
  - business reg details only if verifiable
  - opening hours if verifiable
- Form baseline: name, email, phone (optional), **service needed**, message.
- Add a required consent checkbox (e.g., contact/privacy consent) with clear plain-language text and inline validation error state.
- Services field is mandatory and should use a custom-styled select dropdown (not browser default select UI).
- For React projects, prefer `react-select` for the Service Needed dropdown to get a consistent custom panel, keyboard support, and stronger accessibility defaults.
- The service dropdown trigger and options must use `cursor-pointer` for clear affordance, and include WCAG-friendly ARIA semantics (`aria-expanded`, `aria-haspopup="listbox"`, `aria-controls`, and selected state in the options list).
- Form behavior:
  - required validation + inline errors
  - loading state on submit
  - success/error feedback (toast or inline)
  - EmailJS or similar client-side service if no backend

### Map rule

- Default for multi-page PH sites: render Google Map only on the `Service Area` page (not globally on every page).
- When used, map sits directly above footer, full-width edge-to-edge, with no extra gap.

## 10) Footer Standard

- Multi-column layout with clear hierarchy.
- Prominent logo/brand at left.
- Include contact details + socials + quick links.
- If social accounts exist, footer social links must use recognizable platform logo/icons (Facebook, Instagram, YouTube, TikTok, etc.), not text-only links.
- Social logos/icons must be clearly visible with proper contrast and hover state.
- If messaging channels are listed (WhatsApp, Viber, Telegram, etc.), include their logo/icon links in footer socials too.
- Messaging handles/numbers should be reflected in contact details (e.g., "WhatsApp/Viber: +63 ...") and paired with icon buttons.
- Footer quick links should follow same smooth-scroll behavior as navbar.
- Include copyright line.
- Footer legal line (copyright + org/reg details when available) should be center-aligned and readable on all breakpoints.

## 11) PH Image Rules

- Priority:
  1) client-provided,
  2) Facebook/Google Business,
  3) PH-appropriate stock,
  4) culturally neutral close-ups.
- Reject images with obvious non-PH markers when targeting PH.
- Optimize heavy images before delivery.

## 12) Section Scope Notes (PH vs Norway)

- `Career/Apprenticeship` section is Norway-only by default; do not include for PH unless requested.
- `Certifications` strip/badges in nav+hero-strip+footer is Norway-centric; include in PH only when client has verifiable equivalent certifications.

## 13) Final Gate Before Handoff

- `npm run build` passes.
- No placeholder or generic AI filler copy remains.
- Global custom scrollbar styling is applied (`scrollbar-width` + `::-webkit-scrollbar`) and matches brand colors with good contrast.
- Nav/anchors work on desktop and mobile.
- Footer quick links smooth-scroll correctly like navbar links.
- Mobile Services submenu works and deep-links to specific service blocks.
- Header transition and contrast are correct.
- Drawer behavior is stable and scroll lock works.
- Contact details match source facts exactly.
