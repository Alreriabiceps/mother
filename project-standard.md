# PROJECT QA STANDARDS
====================

Apply these standards to all future website projects unless the client's old website or explicit requirements say otherwise.

## 1. BRANDING & POLISH
--------------------
- Always add a custom thin scrollbar that matches the website branding/accent color.
- Always replace the default favicon.ico with the client's proper favicon.
- Completely remove all Lovable branding, references, comments, assets, and placeholder traces from the project.
- Ensure the site feels production-ready and not AI-generated.

## 2. NAVIGATION STANDARDS
-----------------------
- **Header scroll animation:** Always use transparent-at-top, solid-after-scroll. At top of homepage: header transparent; after ~50px scroll or on other pages: solid with backdrop-blur. See nav-and-standard.md §1.
- The "Home" nav link must always remain visible and readable when the page is at the very top.
- Standard nav order should be:
  Home, Services/About, Gallery, Contact
  unless the previous site or source content requires additional pages.
- The "Services" nav item should always support a dropdown when multiple services exist. Use Radix DropdownMenu with `modal={false}` to avoid layout shift.
- Dropdown items must link or scroll to the specific service section (add IDs to each service block for deep linking).
- On mobile, show Services as a grouped list with sub-items in the drawer.
- Other nav items with sub-sections (e.g. Resources) should also use dropdowns when applicable.
- On mobile, remove the language toggle from the top navbar and place it at the bottom of the mobile nav panel or mobile contact/navigation area.

## 3. REVIEWS / TRUST SIGNALS
--------------------------
- If the CRM, source site, or business listing includes an external review platform, include a review strip on the site.
- Example pattern:
  "Review us on [REVIEW PLATFORM LOGO]"
- The review strip can be placed below the About section or below the Services section.
- Use official logos where available.
- Link the review strip to the verified review profile.

## 4. MAPS & LOCATION
------------------
- Always use the real verified business location in the map embed.
- Do not leave placeholder maps or generic embeds.
- Use the actual address or verified map listing from the CRM / business sources / SOPs.
- Display the map immediately (no consent gating). Use the embed URL from Google Maps share → Embed.

## 5. GALLERY STANDARDS
--------------------
- All gallery images on the landing page should support lightbox behavior if the project has a gallery.
- The Gallery page and homepage gallery should behave consistently.
- Lightbox must not overflow awkwardly or break the layout.
- Use smooth open/close transitions where possible.

## 6. CONTACT FORM STANDARDS
-------------------------
- All contact forms must include a consent checkbox.
- This checkbox should be standard on all future projects.
- Maintain required validation for essential fields such as:
  Name, Email, Message
- Keep forms clear, simple, and trustworthy.

## 7. IMAGE STANDARDS
------------------
- Do not use AI-generated images unless explicitly allowed.
- Always prefer real business images from:
  social media,
  existing website,
  verified business listings,
  client-provided sources.
- If no real business images are available, use high-quality stock images from trusted sources like:
  Unsplash,
  Pexels,
  iStock.
- Images should feel authentic to the business and industry.

## 8. GENERAL QUALITY RULES
------------------------
- Avoid placeholder assets, fake stats, fake reviews, and fake imagery.
- Ensure all visible content feels real, relevant, and business-specific.
- Keep the final result polished, trustworthy, and production-ready.

## 9. MOBILE NAVIGATION
----------------------
- Header scroll animation applies on mobile too: transparent at top of home, solid after scroll. Hamburger icon needs drop-shadow when transparent for visibility over hero.
- Use a simple conditional render + CSS animation for the mobile drawer (e.g. `animate-slide-in-right`).
- Avoid createPortal and Framer Motion exit animations for the drawer — they often cause reliability issues.
- Reference: km-unik-parkett pattern — `{drawerOpen && (...)}` with backdrop + drawer div, CSS keyframe animation.
- Close the drawer on route change: `useEffect(() => setDrawerOpen(false), [location.pathname, location.hash])`.
- Logo size: keep logo smaller on mobile (e.g. h-10 to h-12) so the hamburger remains tappable.
- **Always pin business info at the bottom of the drawer**: phone CTA + address + org number (and optionally email). Make the links clickable (`tel:` / `mailto:`). The nav list above can scroll (`flex-1 overflow-y-auto`), but the info block must stay visible (`shrink-0` + `border-t`).

## 10. NAVIGATION SCROLL BEHAVIOR
------------------------------
- Anchor links (e.g. `#services`, `#about`, `#contact`) must scroll to the correct section even when coming from another page (e.g. 404 → `/#contact`).
- Implement a ScrollToTop component that listens to `pathname` and `hash`; use retry logic when the target element may not exist yet after a route change.
- Set `history.scrollRestoration = "manual"` to prevent browser scroll restoration from overriding.
- Scroll position must account for fixed headers so section titles are not hidden.
- CTA buttons that point to sections should use `scrollToSection` or `href="#section"` with proper ScrollToTop handling.

## 11. SECTION SEPARATION
-----------------------
- Add clear visual separation between sections (e.g. SectionDivider with gradient line, or alternating background colors).
- Use `scroll-margin-top` on section IDs so anchor links align correctly under the fixed header.

## 12. FOOTER
-----------
- Use icons (e.g. Phone, MapPin, Building2 from lucide-react) next to contact info for clarity.
- Make phone numbers clickable (`href="tel:..."`).

## 13. COMMON FIXES (Apply Even After QA Runs)
--------------------------------------------
These items are frequently missed or need re-verification:

- **Skip-to-content:** First focusable element, visually hidden until :focus, links to `#main`. Required for a11y.
- **ErrorBoundary:** Wrap the app (or main content) in a React ErrorBoundary with a branded error fallback.
- **Per-page SEO:** Each route sets `document.title` and `<meta name="description">`. Use a `usePageTitle` hook or equivalent.
- **Empty alt text:** Replace all `alt=""` with descriptive alt text. No decorative-only images without proper handling.
- **Lazy loading:** Add `loading="lazy"` to images below the fold and to all iframes (maps, YouTube).
- **vercel.json:** For SPAs, add `{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }` to prevent 404 on direct route access.
- **Favicon:** Ensure index.html has `<link rel="icon" href="/favicon.ico">` and the file exists in public/.
