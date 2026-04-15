# Norway Website Project Standard

Reference baseline: `malermester-christensen-heimdal-as`, `skedsmo-rorleggerbedrift-as`, and `mother/section-specifics/*.md`.
Use this for Norway projects as the default implementation standard.

## 1) Core Rules

- Primary language is Norwegian; English is secondary.
- Implement full i18n (`no` + `en`) across nav, pages, forms, CTA, footer, metadata, and alt text.
- Existing Norwegian copy is source of truth; do not rewrite its meaning.
- Never invent legal or business details (org nr, certifications, addresses, etc.).
- No fake social-proof counters or fabricated claims.

## 2) Visual Direction

- Default style: clean Scandinavian, content-first, high readability.
- Keep generous spacing, sharp borders, minimal decoration.
- No decorative lines attached to section titles.
- If old site is dark, keep dark mode style family; otherwise prefer clean light palette.

## 3) Global Layout

- Use wide centered container pattern (around max 1600px).
- Full-width only for intentional elements (hero backgrounds, map embed, marquee strips).
- Maintain clear vertical rhythm and section hierarchy.
- Ensure contrast in all states (transparent hero header and solid scrolled header).

## 4) Header / Topbar / Navbar Standard

- Fixed stacked layout:
  - Desktop topbar above navbar.
  - Transparent over hero, solid on scroll.
- Topbar (desktop):
  - Mandatory: phone and email.
  - Mandatory: language toggle (`NO` + Norway flag + `/` + `EN` + UK flag).
  - Optional but recommended: address and socials.
- Navbar:
  - Logo left, nav links center/right, one visible CTA.
  - Services dropdown supported for section links.

### Smooth-scroll behavior

- Use Lenis as default smooth-scroll stack for Norway builds.
- Nav and footer anchor links should use Lenis scroll logic with fixed-header offsets.
- Offset baseline: desktop `-140`, mobile `-90`.
- Cross-page behavior: navigate first, then scroll after render.
- Mobile behavior: close drawer first, then scroll.

### Mobile drawer

- Right-side drawer (`w-[min(85vw,360px)]`) with `bg-black/40 backdrop-blur-sm` backdrop.
- Include close button, nav links, services submenu, CTA.
- Topbar info and language toggle move to drawer bottom.
- Use scroll lock and `data-lenis-prevent` on overlays.

## 5) Required Section Flow

Default order unless client scope says otherwise:

1. Header / Topbar
2. Hero
3. Services
4. About
5. Gallery / Projects
6. Reviews
7. Contact
8. Footer

Optional sections:

- Career / Apprenticeship (when Utdanning/Vilbli links exist)
- Certifications strip/badges (when certifications exist)

## 6) Hero Standard

- Use 3 rotating high-quality images whenever possible.
- Overlay should be 50% for readability.
- Keep hero clean (no cluttered statistic cards).
- Use either:
  - brand-led hero (logo + 2 CTAs), or
  - message-led hero (headline + short description + 2 CTAs).

## 7) Services Standard

- Use modern card/row layouts; avoid cramped legacy grids.
- Keep home services section concise.
- If services count is more than 6:
  - home preview max 4 cards + "View all services",
  - dedicated `/tjenester` page with full row layout,
  - services dropdown links to service anchors.
- Service copy must reflect actual offerings from source content.

## 8) About Standard

- Concise and factual company story.
- Prefer real images from old site/social channels.
- Optional rotating/fade image block with 2-3 images.
- No fake stats or inflated numbers.

## 9) Gallery / Projects Standard

- Choose format by content quality:
  - Gallery for broad visual showcase.
  - Projects for case-based storytelling with grouped images.
- Lightbox must render through `ReactDOM.createPortal(..., document.body)`.
- Include smooth transitions for thumbnail and lightbox states.

## 10) Reviews Standard (Norway)

- Reviews must be real and verifiable.
- Priority sources:
  - Mittanbud
  - Anbudstorget
  - Google Business
  - Facebook
- For Norway-specific review platforms, use logo-based buttons where possible.
- If no trustworthy review source exists, omit the section.

## 11) Contact Standard

- Two-column section:
  - column 1: contact details,
  - column 2: contact form.
- Include verified details only:
  - phone, email, address, org number (if available),
  - opening hours (if available),
  - socials.
- Form baseline:
  - name, email, phone, message,
  - validation + loading + success/error state.
- If no backend: EmailJS/client-side sending is acceptable.

### Map placement rule

- Google Maps embed sits directly above footer, full-width edge-to-edge.
- No extra gap between map and footer.

## 12) Certifications Standard (Norway-specific)

When certifications exist, show logos in all three placements:

1. Navbar area (space-permitting, priority order)
2. Slim strip directly below hero
3. Footer

Priority order:

1. Sentralt godkjent
2. Mesterbedrift
3. Våtromsbedrift
4. Miljøfyrtårn

Use official logo assets with links; no extra descriptive paragraphs required.

## 13) Footer Standard

- Multi-column footer with strong hierarchy.
- Prominent company branding/logo.
- Contact block (phone, email, address, org nr).
- Quick links follow same smooth-scroll behavior as navbar.
- External trust/resource links allowed when verified.
- Include copyright line and location.

## 14) Content & Asset Sourcing (Norway)

- Prefer this order:
  1) old website assets and text,
  2) company Facebook/Instagram,
  3) relevant Nordic stock fallback.
- Keep culturally appropriate imagery for Norway/Nordic context.
- Optimize large images before final delivery.

## 15) Final Gate Before Handoff

- `npm run build` passes.
- i18n is complete (`no`/`en`) with no hardcoded leftover UI text.
- Header/nav/footer anchors work on desktop and mobile.
- Drawer behavior, scroll lock, and smooth scroll are stable.
- Contact and business details match source facts exactly.
- Certification and review links (if used) are valid and working.
