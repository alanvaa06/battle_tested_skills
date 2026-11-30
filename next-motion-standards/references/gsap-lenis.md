# GSAP + Lenis: integration details

Read this before writing or debugging SplitText, a ScrollTrigger that never fires, a pinned section, Lenis wiring, an SVG transform, or an overflow guard. It adds to SKILL.md; API usage itself is in the official `gsap-*` skills.

Measurements quoted here were taken in Chrome with GSAP 3.15, Lenis 1.3.26 and rAF running.

## The page scroller and overflow guards

- ScrollTrigger and Lenis assume the viewport is the scroller. Anything that turns `<html>` or `<body>` into a scroll container breaks them without an error.
- Use `overflow-x: clip` on `html` as the horizontal guard. `clip` never creates a scroll container and, unlike `hidden`, leaves the other axis `visible`.
- Don't use `overflow-x: hidden` on `html` or `body`. With one axis `hidden`, `visible` on the other computes to `auto`. Measured: `html, body { overflow-x: hidden; height: 100% }` moves page scrolling to `<body>` (`window.scrollY` stays 0, `document.body.scrollTop` moves).
- What the CSS Overflow spec says about `html` vs `body`: overflow set on `html` is applied to the viewport; overflow set on `body` is applied to the viewport only while `html` is `visible` on both axes; `clip` applied to the viewport is treated as `hidden`. So `clip` on `body` alone behaves like `clip` on `html` only as long as nobody sets overflow on `html`. Putting it on `html` removes that dependency.
- `clip` on `html` or `body` does not clip `position: fixed` descendants: their containing block is the viewport. Two projects recorded opposite observations on this (a fixed header vanishing with `clip` on `body`; fixed children escaping `clip` on `body`). A minimal test in Chrome reproduces only the second, and the spec predicts the second. The first is unexplained; `html` is the placement both projects ended up agreeing works.
- The guard is not a fix. With `clip` on `html` the user cannot scroll sideways, but `scrollWidth` still reports the overflow and `window.scrollTo(100, 0)` still moves the page, so focus or an anchor can shift it. Find the element:

```ts
const vw = document.documentElement.clientWidth;
const offenders = [...document.querySelectorAll<HTMLElement>("body *")].filter((el) => {
  const r = el.getBoundingClientRect();
  return r.width > 0 && r.right > vw + 1 && getComputedStyle(el.parentElement!).overflowX === "visible";
});
```

- Filtering on the immediate parent not clipping skips marquees and carousels, whose children are meant to overflow.
- A truly fixed box does not add scrollable overflow, even with negative insets. A "fixed" box inside a transformed ancestor does (measured: `inset: -50%` there grew `scrollWidth` past the viewport), because it is no longer fixed. See *One owner per animated property* in SKILL.md.
- **Why**: every scrub at `progress: 0` forever while triggers existed, positions were right and `window.scrollY` moved: the trigger's own `scroll()` read 0. A CTA cut off at the right edge with no scrollbar to give it away.
- **Verification**: after a real wheel, `trigger.scroll() === window.scrollY` and `document.body.scrollTop === 0`. If they diverge, read computed `overflow` on `html` and `body` first. At 360, 390 and 768px wide, `offenders` is empty.

## Lenis

- One frame loop. Drive Lenis from GSAP's ticker and forward its scroll event to ScrollTrigger (`autoRaf` defaults to `false`):

```tsx
"use client";
useEffect(() => {
  const lenis = new Lenis();
  lenis.on("scroll", ScrollTrigger.update);
  const raf = (time: number) => lenis.raf(time * 1000);
  gsap.ticker.add(raf);
  gsap.ticker.lagSmoothing(0);
  return () => { gsap.ticker.remove(raf); lenis.destroy(); };
}, []);
```

- Import `lenis/dist/lenis.css`; it carries the rules the attributes below rely on.
- Inner scroll boxes: add `data-lenis-prevent` to every element with its own `overflow-y` (also `-wheel`, `-touch`, `-vertical`, `-horizontal` variants). The README also documents an `allowNestedScroll` option that detects them automatically at a per-event DOM-walk cost; check that the installed version has it. `overflow-y: auto` alone is not enough. Measured: without the attribute a 300px wheel over the box moved the page 300px and the box 0; with it, the box 300px and the page 0.
- Scroll input, measured:
  - real wheel (`page.mouse.wheel`) and `lenis.scrollTo(y, { immediate: true })` always work;
  - `window.scrollTo(0, y)` works while Lenis is idle (Lenis adopts the position and emits `scroll`);
  - `window.scrollTo` issued while Lenis is interpolating is overridden: after a 600px wheel, a `scrollTo(0, 3000)` sent 80ms later ended at 600;
  - with rAF stopped (hidden page) none of them animates, which is what makes Lenis look as if it "ignores" programmatic scroll.
- Detecting "scroll has stopped": Lenis emits `scroll` on every interpolated frame, so a timeout reset on each event fires late or never. Watch position instead, on the ticker that already runs: stopped means the accumulated `scrollY` delta stays under 0.5px for N frames.
- After a route change the document is not at its final height yet (images still loading), so a deep anchor clamps at the temporary bottom. Re-apply the target in rAF and a couple of short timeouts. Anchor links need `anchors: true`.
- Lenis does not smooth over iframes (they don't forward wheel events) and does not support CSS scroll-snap (README, Limitations).
- Recent 1.3.x honours `prefers-reduced-motion` by default (`respectReducedMotion`): smoothing off, programmatic scrolls instant. Read `lenis.prefersReducedMotion` rather than re-deriving it, after checking the installed version exposes it.
- **Why**: a dropdown whose list would not scroll while the page moved behind it; a "settle detector" that never fired; a test that "proved" a component broken after a `scrollTo` in a frozen page.
- **Verification**: an e2e test wheels over each inner scroll box and asserts `box.scrollTop > 0` and `window.scrollY` unchanged.

## ScrollTrigger

- Last viewport: `start: "top 85%"` resolves to a scroll position beyond the maximum for an element near the end of the page (measured: start 1940, max scroll 1895), so it never fires and a `from` state of `opacity: 0` is permanent. `start: "top bottom"` is always reachable.
- `gsap.matchMedia()` with a conditions object calls the function when any condition matches and not at all when none does. Name the normal case too:

```ts
gsap.matchMedia().add(
  { motion: "(prefers-reduced-motion: no-preference)", reduce: "(prefers-reduced-motion: reduce)" },
  (ctx) => {
    const { reduce } = ctx.conditions as { reduce: boolean };
    if (reduce) { gsap.set(targets, { opacity: 1, y: 0 }); return; }
    // triggers and tweens
  },
);
```

- Count triggers. `ScrollTrigger.getAll().length` far below the number of animated blocks means a setup function never ran; it is quicker than reading each component.
- Avoid `once: true` and `self.kill()` in entry callbacks on pages that also use SplitText `autoSplit`. A re-split during a font load creates and kills triggers inside a refresh, and one project recorded GSAP's refresh loop throwing and taking down the React tree ("Application error") on a deep link. The default `toggleActions` (`"play none none none"`) looks the same; for an `onEnter` with side effects use a boolean flag.
- `yPercent` is relative to each element's own height. For a speed relationship between two elements of different heights, use `y` in pixels from a function value with `invalidateOnRefresh: true`.
- In a scrubbed timeline, animating `backgroundColor` or `filter` repaints every frame. Fade an overlay's `opacity`, or cross-fade to a pre-blurred copy.
- Scroll-driven effects (counters, reveals) wired to the window never fire inside a scrolling dialog. Render final values there.
- **Verification**: for each trigger in the last viewport, `trigger.start <= ScrollTrigger.maxScroll(window)`.

## Pinned sections

- A pinned block fills the viewport (`min-height: 100svh`). A shorter one leaves an empty band under it for the whole pin.
- ScrollTrigger wraps the pinned element in a `.pin-spacer`. Read positions from the spacer: after the pin releases, the pinned element itself reports its end position (measured: spacer top 1720 before and after; element top 1720 before, 2720 after).
- To inspect a chapter of a pinned sequence, don't fire wheel bursts and hope: compute the runway from the spacer (`top`, `height - innerHeight`) and jump to fractions of it with `lenis.scrollTo(y, { immediate: true })`.
- Horizontal rail travel is the distance from the first station to the last, measured from their rects. `scrollWidth - clientWidth` includes trailing padding and leaves the last station short of the mark.
- A transform or `will-change` on an ancestor of the pinned element breaks `position: fixed` pinning (the element shifts, then scrolls with the page). Remove the ancestor transform; `pinReparent` exists but breaks CSS that depends on nesting.
- **Verification**: screenshots at 0, 0.5 and 1.0 of the runway show the first, middle and last chapter, with no band under the pinned block.

## SplitText (3.13+)

- `autoSplit: true` re-splits when fonts load or the width changes. Tweens created outside `onSplit()` keep pointing at the discarded elements, and the new text sits in its natural state with no error. Create the tween in `onSplit()` and return it so SplitText can revert and re-sync it:

```ts
SplitText.create(heading, {
  type: "lines",
  mask: "lines",
  autoSplit: true,
  onSplit: (self) => gsap.from(self.lines, { yPercent: 100, stagger: 0.08, scrollTrigger: { trigger: heading, start: "top bottom" } }),
});
```

- SplitText re-parents the target's children. Keep positioned decorations (underlines, badges) as siblings of the split text, not inside it. Never split text React updates at runtime (clock, counter, live price): React reconciles against a DOM it no longer recognises. Put the live value in an unsplit sibling.
- Pieces are `<div>` by default (`tag` changes it). Don't render the split target as an inline element such as `span`; a wrapper component's `as` prop should resolve to `div`, `p`, a heading or `a`.
- Keep `aria: "auto"` (the default): it puts the original text in `aria-label` and hides the pieces. `aria: "none"` leaves the element without an accessible name, so a screen reader does not announce the heading and `getByRole("heading", { name })` stops matching. For text containing links the docs recommend `aria: "hidden"` plus a screen-reader-only duplicate.
- For viewport-sized type, use `mask: "lines"` with `autoSplit` rather than `white-space: nowrap` inside an `overflow: hidden` mask, which clips the second line on mobile without any overflow to notice.
- Measuring layout after a viewport resize with `autoSplit` in a flex item gave garbage (a two-line block measured as seven one-word lines). Reload at the target width, then measure.
- A reveal wrapper component must spread its remaining props onto the element, or an `href` passed to `as="a"` is dropped silently.
- **Why**: one block of a page loading already visible while everything else had its `from` state; a heading missing from the accessibility tree, caught only by an e2e role query; a clock that broke its own split.
- **Verification**: resize across a breakpoint and back, then confirm the split lines still carry the tween's inline styles; `heading.getAttribute("aria-label")` equals the text.

## SVG

- In GSAP, `transformOrigin` on an SVG element is relative to its bounding box, not to user space, so `"0px 0px"` pivots on the bbox corner and `"50% 50%"` moves whenever artwork is added. Derive the pivot at runtime, for example `transformOrigin: -el.getBBox().x + "px 50%"`, which puts it on local x = 0. `svgOrigin` is in the SVG's global coordinates, so it does not follow an element that translates.
- When setting `transformOrigin` and position on an element that already carries a rotation, pass `smoothOrigin: false`, or GSAP compensates the origin change by adjusting the very `x`/`y` you are setting.
- Check placement geometrically (screen rect against the rail or node), never from the transform matrix: GSAP folds origin compensation into it.
- A gradient on a perfectly horizontal or vertical line needs `gradientUnits="userSpaceOnUse"`. With the default `objectBoundingBox` the box has zero height or width and the element is not rendered at all, while its `strokeDashoffset` still animates correctly in the DOM.
- Traced paths with holes need `fill-rule="evenodd"`.
- **Verification**: a screenshot. Every numeric check in the cases above passed on an invisible or misplaced shape.
