# SCROLL & NAVIGATION STANDARDS
=============================

Apply these standards to all future projects that include fixed headers, smooth scrolling, section navigation, dropdown anchors, or route-based hash navigation.

## 1. FIXED HEADER SCROLL BEHAVIOR
------------------------------
- **Always** implement transparent-at-top, solid-after-scroll header animation.
- At the top of the homepage: header (and topbar if present) should be transparent or near-transparent so the hero flows behind it.
- After scrolling past ~50px, or on any non-home page: header becomes solid with backdrop-blur and border.
- Use `solid = scrolled || !isHome` (or equivalent) with `isHome = location.pathname === "/"`.
- Transition: `transition-all duration-500` for smooth animation.
- When transparent: add drop-shadow or ensure text/logo contrast over the hero (e.g. `drop-shadow-[0_1px_2px_rgba(255,255,255,0.8)]` on light heroes, or invert logo/text color).
- CTA button: when transparent, use subtle style (e.g. `bg-foreground/15 border border-foreground/30`); when solid, use primary/accent.
- Reference: km-unik-parkett Navigation.tsx, pixel-perfect Navbar.tsx, jm-korea-visa-processing Navbar.tsx.

## 2. MOBILE OVERFLOW-X
--------------------
- Fix horizontal overflow on mobile without affecting existing scroll logic.
- Add overflow-x: hidden on body in the base CSS layer.
- Do NOT use overflow: hidden globally, because it can break vertical scrolling.

## 3. SHARED scrollToSection UTILITY
---------------------------------
Create a shared utility such as:
src/lib/scroll-to-section.ts

Requirements:
- Read fixed header height from CSS variables:
  --nav-height
  --topbar-height
- Define these in :root and override at the md breakpoint if needed.
- **Responsive nav height:** Use different values for mobile vs desktop, e.g.:
  ```css
  :root { --nav-height: 4rem; }  /* h-16 mobile */
  @media (min-width: 768px) {
    :root { --nav-height: 6rem; }  /* h-24 desktop */
  }
  ```
- Default offset should place the target section flush below the fixed header with zero gap.
- If using Lenis:
  lenis.scrollTo(element, { offset: -headerHeight })
- If Lenis is unavailable, include a fallback:
  window.scrollTo({ top, behavior: "smooth" })

Small-section centering:
- If the target section height is smaller than the available viewport height
  (window.innerHeight minus headerHeight),
  center the section vertically in the available space below the header.
- Use an adjusted offset such as:
  -(headerHeight + (availableSpace - elementHeight) / 2)

## 4. ROUTE-CHANGE SCROLL RESET
----------------------------
In the SmoothScrollProvider or equivalent scroll controller:

- On route change, do not automatically scroll to top if window.location.hash exists.
- Let the hash-scroll logic handle final positioning.
- This prevents competing scroll commands during cross-page anchor navigation.

## 5. HASH-SCROLL HANDLING
-----------------------
Centralize all hash-scroll behavior in ScrollToTop (or SmoothScrollProvider when using Lenis).

Track previous pathname with a ref so same-page and cross-page navigation can be handled differently.

CROSS-PAGE HASH NAVIGATION (e.g. /about → /#contact):
- If pathname changed and hash exists:
  1. Immediately jump to top: `window.scrollTo(0, 0)` (or `lenis.scrollTo(0, { immediate: true })` with Lenis)
  2. Wait for DOM to render (450–500 ms) — the target page/sections may not exist yet
  3. Use retry logic: poll for the target element and scroll once it exists (up to ~15 retries, 80 ms apart)
  4. Call scrollToSection(id, { behavior: "smooth" })
  5. Set `history.scrollRestoration = "manual"` to prevent browser scroll restoration from overriding
  6. Cleanup any timeout on unmount/update

SAME-PAGE HASH NAVIGATION:
- If pathname did not change and hash exists:
  - Do not jump to top
  - Scroll directly to the section using scrollToSection(id, { behavior: "smooth" })
  - Ensure Lenis is running first if it may have been stopped by a drawer or overlay

This must support:
- Same-page anchor navigation
- Cross-page hash navigation (e.g. 404 → /#contact)
- Service dropdown anchor navigation
- Mobile drawer navigation clicks (close drawer on pathname and hash change)
- Fixed desktop headers with topbar + navbar
- Fixed mobile headers with navbar only

Scroll position must account for fixed headers so section titles are not hidden.

## 6. SCROLL-TO-TOP BEHAVIOR
-------------------------
- Clicking top-level nav links or changing pages should scroll to the correct top position.
- Section links should align correctly under the fixed header.
- No visible gap from the previous section should remain after scrolling.

## 7. LENIS + OVERLAY RULES
------------------------
For all overlays such as:
- drawers
- modals
- lightboxes
- sheets
- fixed panels

Requirements:
- **Always** add `data-lenis-prevent` to the overlay container. Lenis checks this before its stopped state so native scroll works inside overlays while the page stays locked.
- Use a shared scroll-lock hook: `src/hooks/use-lock-scroll.ts`
- The hook should:
  - call `lenis.stop()` when Lenis is used
  - lock body scroll with `overflow: hidden`
  - restore scrolling and call `lenis.start()` on cleanup (if Lenis)
- Pair `data-lenis-prevent` with `useLockScroll()` — the overlay container gets the attribute, the hook locks body scroll and stops Lenis.

Do not use scattered inline document.body.style.overflow logic across components.
Use the shared hook instead.

**Mobile drawer (no Lenis):** When Lenis is not in the project, useLockScroll simply sets `body { overflow: hidden }`. The drawer should still use `data-lenis-prevent` for future compatibility.

## 8. DROPDOWN & SERVICE NAVIGATION
--------------------------------
- Services nav dropdown should be stable and easy to hover/click. Use Radix DropdownMenu with `modal={false}` to avoid layout shift.
- Dropdown items should scroll to or route to the correct service section. Add IDs to each service block for deep linking.
- Main Services nav click should go to the Services page or top-level Services section.
- Apply the same pattern for Resources or other nav items with sub-sections.
- On mobile, show dropdown items as a grouped list with a section label in the drawer.
- All dropdown/item/button scroll behavior should use the shared scrollToSection utility.

## 9. GENERAL SCROLL QUALITY
-------------------------
- Smooth scrolling must feel intentional and stable.
- Scroll offsets must account for desktop and mobile header differences.
- Navigation should never land too high, too low, or partially reveal the previous section.
- Maintain consistent behavior across:
  desktop,
  tablet,
  mobile,
  drawer navigation,
  route changes,
  and hash links.

## 10. MOBILE DRAWER IMPLEMENTATION
---------------------------------
- Prefer simple conditional render over createPortal + AnimatePresence for the mobile menu.
- Use CSS keyframe animation (e.g. `slide-in-right`) instead of Framer Motion for the drawer — avoids exit animation bugs and portal stacking issues.
- Add `animate-slide-in-right` to tailwind.config.ts keyframes: `from { transform: translateX(100%) }` to `to { transform: translateX(0) }`.
- Structure: `{drawerOpen && (<div fixed data-lenis-prevent><div backdrop onClick={close}/><div drawer className="animate-slide-in-right"/></div>)}`
- Close drawer on route change: `useEffect(() => setDrawerOpen(false), [location.pathname, location.hash])`.
- Use `useLockScroll(drawerOpen)` so body scroll is locked when drawer is open.
- Drawer content layout should follow: **scrollable links** + **pinned bottom info**. Make the links container `flex-1 overflow-y-auto`, and the info container `shrink-0 border-t` so phone/address/org-no stays visible even when the link list is long.

### CRITICAL: Drawer must be rendered OUTSIDE the `<header>` element

**Never nest the mobile drawer inside `<header>` or any element with `backdrop-filter`.**

When a fixed header uses `backdrop-blur` (i.e. `backdrop-filter: blur()`), it creates a new CSS **containing block** for any `position: fixed` descendants. This means the drawer's `fixed inset-0` no longer covers the full viewport — it gets clipped to the header's own bounds.

**Symptom:** Works fine when the header is transparent (no blur), breaks when the header is solid (blur active — typically after scrolling).

**Fix:** Return the component using a Fragment `<>...</>` and place the drawer as a sibling of `<header>`, after it:

```tsx
return (
  <>
    <header className="fixed top-0 ... backdrop-blur-md ...">
      {/* nav content + hamburger button */}
    </header>

    {/* Drawer OUTSIDE header — backdrop-filter on header won't clip this */}
    {mobileOpen && (
      <div className="fixed inset-0 z-[90]" data-lenis-prevent>
        <div className="absolute inset-0 bg-black/60" onClick={close} />
        <div className="absolute right-0 top-0 h-full w-72 bg-background animate-slide-in-right">
          {/* drawer content */}
        </div>
      </div>
    )}
  </>
);
```

- Drawer z-index should be higher than the header z-index (e.g. header `z-50`, drawer `z-[90]`).
- Reference: pixel-perfect Navbar.tsx, element-byggdesign-as Header.tsx.
