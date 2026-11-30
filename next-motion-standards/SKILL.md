---
name: next-motion-standards
description: Integration failure modes and verification protocol for sites built on Next.js App Router + React + TypeScript + Tailwind CSS v4 + GSAP (ScrollTrigger, SplitText, useGSAP) + Lenis smooth scroll — one process per .next directory, env inlining, Tailwind v4 cascade layers, CSS and GSAP fighting over the same transform, ScrollTrigger and Lenis traps, reduced-motion fallbacks, and how to prove that motion and layout work in a real browser. Use whenever building, editing, debugging or verifying a Next.js + Tailwind site, a landing page, a scroll animation, a GSAP/Lenis interaction, or when an animation "does not run" in the browser, a utility class "does nothing", or a dev server serves 404 chunks or an unstyled page — even if the user doesn't mention standards. Not an API tutorial, it complements the official gsap-* skills (API usage) and vercel-react-best-practices (performance) with the failures that only show up when these tools are combined.
---

# Next.js + Tailwind v4 + GSAP + Lenis

Operating rules for building and verifying sites on this stack. Every rule comes from a failure that cost a debugging session; each section ends with the symptom it prevents (**Why**) and, where checkable, how to prove it held (**Verification**). The reader is assumed to know the APIs.

Recorded on Next.js 15-16, Tailwind 4.1-4.3, GSAP 3.13-3.15, Lenis 1.3, Playwright 1.62, Chrome. Where a rule depends on a version, it says so.

Read on demand:
- [references/gsap-lenis.md](references/gsap-lenis.md) — before writing or debugging SplitText, a ScrollTrigger that never fires, a pinned section, Lenis wiring, an SVG transform, or an overflow guard.
- [references/verification.md](references/verification.md) — before verifying motion or layout with a script, taking headless screenshots, or measuring performance.
- [references/nextjs.md](references/nextjs.md) — Server Actions files, overlays and preloaders, root-layout effects, stale dev caches.
- [references/tailwind-v4.md](references/tailwind-v4.md) — theme tokens in custom CSS, v3 syntax that silently died, CSS collisions that fail without an error.

## Verify motion in a browser that is compositing

- Before diagnosing "the animation doesn't run", "the callback never fires" or "scroll is stuck", check that the page is being painted. An embedded or automated browser whose pane or tab is not displayed reports `document.hidden === true` and delivers 0-1 `requestAnimationFrame` callbacks per second. GSAP's ticker, ScrollTrigger, Lenis, CSS animations and transitions all stop there; `onComplete` never fires; screenshots time out or come back blank.

```ts
const probe = await new Promise<{ hidden: boolean; fps: number }>((resolve) => {
  let frames = 0;
  const loop = () => { frames++; requestAnimationFrame(loop); };
  requestAnimationFrame(loop);
  setTimeout(() => resolve({ hidden: document.hidden, fps: frames }), 1000);
});
// A valid run has hidden === false and fps near the display rate (60 or 120).
```

- With the page frozen, static facts are still valid (sizes, colours, `scrollWidth`, ARIA, whether a class or `animation-name` is applied). Anything that moves is not. Return `document.hidden` alongside every motion measurement.
- If it is frozen: bring the pane to the front or restart the preview. If that fails, drive the system Chrome with Playwright (`channel: 'chrome'`), which composites for real — recipe in [references/verification.md](references/verification.md).
- `getComputedStyle` read right after a class change returns the *start* value of a transitioning property. Set `transition: none` on the probed element before reading an end state.
- Drive scroll with real input: `page.mouse.wheel()`, or `lenis.scrollTo(y, { immediate: true })`. `window.scrollTo` is honoured only while Lenis is idle; mid-interpolation Lenis drags the page back to its own target.
- Measure only after the viewport is at its target size *and* the page has been reloaded at that size, and after any preloader has left (wait for its end state, not a guessed number of milliseconds).
- A DOM number cannot prove something is visible. Anything whose defect would be "you can't see it" needs a screenshot.
- Report what ran. A motion check done in a frozen page is reported as not run. Don't write an unverified failure mechanism, or a number you haven't re-measured on a clean run, into a code comment.
- **Why**: recorded misdiagnoses from a hidden pane: an overlay menu that "would not close", an `onReverseComplete` that "never fired", a parallax "regression" after the fix had landed, a `var()` that "failed to resolve" (it was `outline-color` frozen at its transition start, `currentColor`), and a false rule written into project memory.
- **Verification**: the probe returns `hidden: false` and `fps` above 30 in the same page load as the measurement.

## One Next.js process per `.next`

- A `.next` directory belongs to one Next process at a time. Not on the same checkout together: `next build` while `next dev` is serving, two `next dev`, two `next build`, `next dev` beside `next start`. A second port does not help; the directory is what collides.
- Production check, in order: stop dev, `next build`, `next start`, measure, stop it, delete `.next`, restart dev.
- `next start` reads the build once at boot. After a rebuild, restart it and confirm the served HTML contains the id in `.next/BUILD_ID`.
- When a symptom below appears, don't read the code first: stop every Next process of this project (by PID, never by image name — see the `windows-shell-standards` skill), delete `.next`, start one process.
- Next.js 16 writes dev output to `.next/dev` and adds a lockfile against concurrent instances, which removes the dev-vs-build collision. A dev server corrupting the build that `next start` was serving was still recorded on 16, so keep the rule.
- **Why**: `/_next/static/chunks/*.js` answering 404 or 400 while the page shows server HTML that never hydrates ("the animations disappeared"); a stylesheet with zero rules (unstyled page that reads as a layout regression); a permanent 500 with `ENOENT` on a manifest or `__webpack_modules__[moduleId] is not a function`; a build that compiles and then dies with `MODULE_NOT_FOUND` on a manifest it just wrote; a `ReferenceError` for a symbol already deleted.
- **Verification**: `document.styleSheets[0].cssRules.length > 0`; no failed `/_next/` request; build id in the HTML equals `.next/BUILD_ID`; the process listening on the port is the one you started.

## Environment variables

- `NEXT_PUBLIC_*` is inlined into the client bundle by `next build`; the built app ignores later changes. Rebuild when the value must differ (another port or origin for e2e, another environment).
- Only static property access is inlined. `process.env[name]`, `const env = process.env` and destructuring evaluate to `undefined` in the browser while the server render looks fine.

```ts
const siteUrl = process.env.NEXT_PUBLIC_SITE_URL;       // inlined
const read = (k: string) => process.env[k];             // undefined in the browser
```

- Treat `.env*` files as read at boot: after editing one, restart the server instead of trusting the running process.
- `.env.local` is gitignored, so a new worktree or clone does not have it. The failure looks like broken auth or a dead middleware, not like missing env.
- **Why**: a confirmation link built from `NEXT_PUBLIC_SITE_URL` pointed at the old port (on a machine with two projects, at the other app); a client config module that read env by dynamic key shipped `undefined` unnoticed.
- **Verification**: grep client-reachable code for `process.env[` and `= process.env`; after a build, grep `.next/static` for the expected value.

## Tailwind v4: custom CSS lives in a layer

- Tailwind v4 emits utilities inside native cascade layers (`@layer theme, base, components, utilities`). Any rule you write outside a layer beats every utility, whatever its specificity or order (even `:where()`). Put custom classes in `@layer components`, element defaults in `@layer base`, and single-purpose classes in `@utility`.

```css
@layer components {
  .section-band { position: relative; }   /* `fixed` on the same element now wins */
}
```

- Don't write child or element rules that set layout properties (`.panel > * { position: relative }`). Use stacking (`isolation` plus `z-index`) instead.
- `bg-[--brand]` is v3 syntax. In v4 write `bg-(--brand)` or `bg-[var(--brand)]`.
- A `@theme inline` token is an alias for utilities. Don't read it with `var()` from custom CSS; reference the source variable (for example the one `next/font` sets), and put that font's `variable` class on `<html>`. Details in [references/tailwind-v4.md](references/tailwind-v4.md).
- **Why**: "the utility does nothing": an unlayered `.section-band { position: relative }` beat `fixed` and an overlay rendered in normal flow; a class that set `display: flex` beat the responsive `hidden` utility beside it and a mobile-only chip showed on desktop; a label class with its own `font-size` and `letter-spacing` cancelled every `text-[...]` and `tracking-[...]` beside it. `bg-[--brand]` compiles to the invalid `background-color: --brand` (measured on 4.3), so the class is in the HTML and paints nothing.
- **Verification**: every top-level selector in the global stylesheet sits inside `@layer` or `@utility`; for a suspect class, `getComputedStyle(el)` shows the utility's value.

## One owner per animated property

An element GSAP animates takes its transform from GSAP alone. A second source does not raise an error; it shifts the result.

- No CSS `transform` in a stylesheet on an element GSAP will move. GSAP reads it as its starting `x`/`y` and writes it inline, so the offset outlives the CSS rule that set it: a pre-hydration guard of `transform: translateY(40px)` plus a `yPercent` tween leaves the element 40px low after the guard is removed. Hide before hydration with `visibility: hidden` or `opacity`.
- Tailwind v4 `translate-*`, `rotate-*` and `scale-*` set the individual `translate`, `rotate`, `scale` properties. The first time GSAP touches the element's transform it folds them into its own and writes `translate: none; rotate: none; scale: none` inline (measured on GSAP 3.15). Centering with `-translate-x-1/2` survives, as `xPercent: -50`. Any other offset becomes GSAP's starting `x`/`y`, which the next tween to an absolute value overwrites, and responsive variants (`md:translate-x-0`) stop applying. Keep only centering on the animated element; put other offsets on a wrapper.
- GSAP leaves an inline `transform` on what it has animated, and a transformed ancestor becomes the containing block of every `position: fixed` descendant. Render overlays, modals and menus through a portal to `document.body`, or end the tween with `clearProps: "transform"`.
- Don't animate the element ScrollTrigger pins; animate its children.
- `autoAlpha` sets `visibility: hidden`, and a hidden element cannot take focus. Animate plain `opacity` on anything you focus into.
- Never hang a business action (navigate, submit, close) on an animation's `onComplete`. Run the action on its own path (`setTimeout` or directly); the animation is decoration.
- **Why**: a fixed overlay inside a revealed section stayed trapped in that section's box; focus stayed on `<body>` behind a menu faded in with `autoAlpha`; a route change waiting on `onComplete` never happened in a background tab, where the tween never finishes.
- **Verification**: right after mount, `gsap.getProperty(el, "y")` is the value you set, not a leftover from CSS; a fixed overlay's `getBoundingClientRect()` equals the viewport; after opening a menu, `document.activeElement` is inside it.

## ScrollTrigger, SplitText and Lenis: the short list

- Guard horizontal overflow with `overflow-x: clip` on `html`, never `overflow-x: hidden` on `html` or `body`. `hidden` on one axis computes the other to `auto`, which can turn `<body>` into the scroll container while ScrollTrigger and Lenis are watching the window. The guard hides overflow; it does not fix it, so still find the element that is too wide.
- An element in the last viewport of the page never reaches `start: "top 85%"`: the scroll ends first and its `from` state (`opacity: 0`) stays forever. Use `start: "top bottom"` for footers and closing sections.
- `gsap.matchMedia().add({ reduce: "(prefers-reduced-motion: reduce)" }, setup)` runs `setup` only when some condition matches, so with one query it never runs for most users. Always include the complementary query.
- SplitText with `autoSplit: true`: create the tween inside `onSplit()` and return it. Never split text that changes at runtime, and keep the default `aria: "auto"`.
- Lenis owns the wheel: every inner `overflow-y` box (drawer, modal, dropdown, code block) needs `data-lenis-prevent`, or the page scrolls underneath while the box stays put.
- **Why**: every scrub stuck at `progress: 0` while `window.scrollY` moved (overflow guard); a footer's copyright line invisible on every visit; five of six sections without motion and three triggers on a page that should have fifteen (`matchMedia`); a heading that loads already visible while the rest of the page animates (`autoSplit`).
- **Verification**: after a real wheel, `ScrollTrigger.getAll().length` matches the count you expect and `trigger.scroll() === window.scrollY`; at scroll 0 every reveal target below the fold reads `opacity: 0` (one that reads 1 lost its tween); a wheel over an inner box moves `box.scrollTop` and leaves `window.scrollY` alone.

Mechanisms, the remaining ScrollTrigger, pinning, SplitText, Lenis and SVG rules: [references/gsap-lenis.md](references/gsap-lenis.md).

## Reduced motion

- The reduced-motion fallback is the final, visible, static state. Never `animation: none`, or a skipped tween, on an element whose base state is `opacity: 0` or off-screen.
- A layout that only works while animating (a pinned horizontal track) needs its own reduced layout: stacked, or a native horizontally scrollable row.
- `reduce` is common and often not chosen: on Windows the browser reports it whenever Settings > Accessibility > Visual effects > Animation effects is off. If motion is missing on one machine only, read `matchMedia("(prefers-reduced-motion: reduce)").matches` there first.
- Test both branches. Playwright emulates `no-preference` by default and that overrides Chrome's `--force-prefers-reduced-motion`; ask for it in the context: `browser.newPage({ reducedMotion: "reduce" })`.
- **Why**: a fallback of `animation: none` left a background whose elements start at `opacity: 0` completely blank; a reduced branch without layout CSS clipped a desktop row with no way to scroll it; a "reduce" run that looked identical to the normal one because the emulation was never applied.
- **Verification**: with `reducedMotion: "reduce"`, a full-page screenshot shows every section's content; no reveal target has `opacity: 0`; `document.documentElement.scrollWidth <= clientWidth`.
