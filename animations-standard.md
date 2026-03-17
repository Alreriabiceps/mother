# Animation & Experience

Integrate GSAP with all its plugins (standard and premium) to create sophisticated and tailored animations for all page elements. Animations should be smooth, optimized, and context-aware, meaning images, text, and other elements will have distinct and appropriate animations. Also, implement Lenis for a smooth, buttery scrolling experience.

## Lenis + GSAP Setup (Zero-Problem Configuration)

To avoid common Lenis issues (scroll jitter, locking, anchor misalignment, performance drops), implement the following from the start:

### 1. SmoothScrollProvider

Create a React context provider at `src/components/providers/SmoothScroll.tsx`:

- Initialize a Lenis instance with: `lerp: 0.07`, `duration: 1.2`, `smoothWheel: true`
- Store the instance in a `useRef`
- Connect Lenis to GSAP ScrollTrigger:
  - Call `lenis.on("scroll", ScrollTrigger.update)`
  - Add `lenis.raf(time * 1000)` to `gsap.ticker`
- Disable `gsap.ticker.lagSmoothing`
- Expose a `scrollTo(target, options?)` function via React Context using `useCallback` that reads `lenisRef.current` at call time (avoids stale ref)
- On `pathname` change (`useLocation`), call `scrollTo(0, { immediate: true })` to instantly reset scroll on route changes
- Disable browser `scrollRestoration`

### 2. App Integration

- Wrap `<SmoothScrollProvider>` inside `<BrowserRouter>` in `App.tsx`

### 3. Navigation

- In nav components, import `useSmoothScroll()` and call `scrollTo(0)` (without `immediate`) on link clicks so same-page nav clicks smooth-scroll to top

### 4. CSS

- Remove any `scroll-behavior: smooth` from CSS since Lenis handles it

## When Lenis Is Not Used

- Use native `window.scrollTo({ top, behavior: "smooth" })` for scroll-to-top and hash navigation.
- Add a `ScrollToTop` component inside the router that listens to `pathname` and `hash`; on route change, scroll to top or to the hash target.
- See scroll-navigation-standards.md for the shared `scrollToSection` utility and hash handling.

## Header Scroll Animation

- **Always** implement transparent-at-top, solid-after-scroll for fixed headers.
- At top of homepage: header transparent; after ~50px scroll or on non-home pages: solid with backdrop-blur.
- Use `solid = scrolled || !isHome` with `transition-all duration-500`.
- When transparent: ensure text/logo contrast (drop-shadow on light heroes).
- Reference: km-unik-parkett, pixel-perfect, jm-korea-visa-processing.

## Mobile Drawer Animation

- **Do not use Framer Motion AnimatePresence for the mobile drawer.** Exit animations often fail with portals or conditional renders.
- Use a CSS keyframe animation instead (e.g. `animate-slide-in-right`). Add to tailwind.config.ts.
- Simple conditional: `{drawerOpen && (...)}` with backdrop + drawer. No createPortal needed.
- Reference: km-unik-parkett Navigation.tsx, pixel-perfect Navbar.tsx.

## Lenis + Fixed Overlays (Modals, Drawers, Lightboxes)

When using Lenis smooth scroll, **always** add `data-lenis-prevent` to any fixed overlay container (modals, drawers, lightboxes, sheets). Pair it with `useLockScroll()` from `src/hooks/use-lock-scroll.ts`, which should call `lenis.stop()` and set `body { overflow: hidden }`. Lenis checks `data-lenis-prevent` before its stopped state, so native scroll works inside overlays while the page stays locked. On overlay close, restore body scroll and call `lenis.start()`.
