# Verifying motion and layout

Read this before verifying motion or layout with a script, taking headless screenshots, or measuring performance. SKILL.md has the short protocol; this file has the recipes and the ways a measurement lies.

## Is the page compositing?

- Run the probe from SKILL.md first. `document.hidden === true` or a frame count near zero means the page is not being painted, and every motion reading from it is void.
- Other tells of a frozen page: screenshots time out or come back blank or black; `scrollY` stays pinned after a wheel; Lenis's `lenis-scrolling` class never clears; a tween sits at a half-way value; `IntersectionObserver` callbacks don't arrive.
- What is still valid there: static DOM (sizes, colours, `scrollWidth`, ARIA) and wiring (the class is applied, `animation-name` resolves, the element sits at its `from` state). Report those as wiring checks, not as "the animation works".
- Calling `ScrollTrigger.update()` by hand after a programmatic scroll tells the two cases apart: if the value corrects at once, the animation is fine and the page was frozen.
- An embedded browser pane may only capture the first viewport, or return blank frames once the page is scrolled. Don't fight it: take scrolled and full-page shots from real Chrome (below).
- A page opened from `file://` in an embedded pane can be a static snapshot with no JS context. Serve it over HTTP on a free port.
- A console-message buffer that survives reloads mixes errors already fixed with live ones. Trust freshly started server logs, and `next build` as the final judge. Errors such as "Invalid scope" or a `querySelectorAll` TypeError that appear while editing usually come from Fast Refresh remounting refs: confirm in a fresh tab before chasing them.
- **Why**: a whole verification pass was declared "visually blocked" while a browser automation library sat in `devDependencies`; errors read from a cumulative console buffer were ones already fixed.

## Real Chrome with Playwright

`playwright-core` with `channel: "chrome"` drives the Chrome already installed and downloads no browser. Headless Chrome launched this way composites (measured: `document.hidden` false, 60-120 rAF frames per second). `page.mouse.wheel()` goes through the browser's input pipeline, so Lenis and ScrollTrigger respond as they do for a user; it does not wait for scrolling to finish.

```ts
// verify-motion.mjs   (npm i -D playwright-core)   node verify-motion.mjs http://localhost:3000
import { chromium } from "playwright-core";

const url = process.argv[2] ?? "http://localhost:3000";
const browser = await chromium.launch({ channel: "chrome" });
const page = await browser.newPage({ viewport: { width: 1440, height: 900 } });
await page.goto(url, { waitUntil: "load" });
await page.waitForFunction(() => {
  const curtain = document.querySelector("[data-preloader]");
  return !curtain || getComputedStyle(curtain).display === "none";
});

const probe = await page.evaluate(() => new Promise((resolve) => {
  let frames = 0;
  const loop = () => { frames++; requestAnimationFrame(loop); };
  requestAnimationFrame(loop);
  setTimeout(() => resolve({ hidden: document.hidden, fps: frames }), 1000);
}));
if (probe.hidden || probe.fps < 30) throw new Error(`page is not compositing: ${JSON.stringify(probe)}`);

await page.mouse.move(720, 450);
for (let i = 0; i < 10; i++) {
  await page.mouse.wheel(0, 400);
  await page.waitForTimeout(150);
}
await page.waitForTimeout(1000); // let the smooth scroll settle

const state = await page.evaluate(() => ({
  hidden: document.hidden,
  scrollY: Math.round(window.scrollY),
  overflowX: document.documentElement.scrollWidth - document.documentElement.clientWidth,
}));
console.log(JSON.stringify({ probe, state }));
await page.screenshot({ path: "after-scroll.png" });
await browser.close();
```

- Reduced motion: `browser.newPage({ reducedMotion: "reduce" })`. Playwright's default is `no-preference`, and it overrides both the OS setting and Chrome's `--force-prefers-reduced-motion` (measured); `reducedMotion: null` hands control back to the system.
- Mobile: set the viewport in `newPage` (`{ width: 390, height: 844 }`) and reload. Never resize an already loaded page and measure.
- Pinned sections: jump to fractions of the runway with `lenis.scrollTo(y, { immediate: true })` (see gsap-lenis.md) instead of wheel bursts, which skip chapters.
- Keep one axis per wheel burst. Measured: a horizontal wheel that could not scroll, followed within a second by vertical wheels, left `scrollY` at 0; the gesture stayed latched to the first target.
- Line icons and small marks: render with `deviceScaleFactor: 4` and crop each one. Shapes that read fine at 28px were wrong at 4x three times out of four in one pass.
- Before an e2e run with `reuseExistingServer`, check which project owns the port. A suite can pass green against another site.
- **Verification**: the script throws when the page is frozen; its JSON output carries `hidden: false` next to the numbers you report.

## Headless Chrome from the command line

Useful for a quick screenshot or DOM dump without a script. Flags measured on Windows with `--headless=new`:

- `--virtual-time-budget=5000` advances timers and animations before the capture. Without it the shot is taken mid-animation: text half revealed reads as missing text.
- `--force-prefers-reduced-motion` makes `(prefers-reduced-motion: reduce)` match.
- `--window-size=W,H` sizes the window, not the viewport. Measured: `1280,800` gave `innerWidth` 1262, and `390,844` gave 504 because of a minimum window width. The PNG is cropped to the requested size, which looks like horizontal overflow. For mobile widths use Playwright's viewport, and compare against a second width before reporting a mobile bug.
- Headless Chrome may render with software GL, which inflated GPU timings two to three times in one project; `--use-angle=d3d11` was the flag that gave hardware numbers on Windows.

## Measurements that lie

- Size first, then reload, then measure. A freshly opened automated tab can report a viewport width of 0, and a resize after load leaves stale layout behind (SplitText re-splits, pinned spacers).
- Measuring a fixed delay after `load` can land under the preloader, whose timeline has not even rendered its first state. Wait for the preloader's end condition.
- Check the probe before believing the number. `innerText` applies `text-transform` (`textContent` does not); a colour authored in `oklch` computes to `lab(...)` or `oklch(...)`, never to the `rgba(...)` string you compare against. Log the raw value once.
- Inline styles left by an earlier animation run (a `yPercent` from an exit tween) displace later readings. Measure on a fresh load, or clear the element's inline style first.
- A `position: fixed; inset: 0` element can measure narrower than `window.innerWidth`: the difference is the native scrollbar. Compare against `document.documentElement.clientWidth`, and use `elementFromPoint` to see what really covers a pixel.
- Screenshots are scaled; never take a dimension from one. Measure the live element with `getBoundingClientRect()`, including a reference site you intend to match and any container whose width decides how much copy fits.
- Don't put your own waits inside a timing metric. A reported "load" of 7.6s, on a server answering in 43ms, was mostly the script's own 3.5s wait.
- A code comment that states an invariant ("identical optical box in all four diagrams") guarantees nothing. Check it with `getBBox()`.
- Brand-critical computed properties need one assertion each (`getComputedStyle(body).fontFamily`): an app served the browser's default serif through two full work plans because no test looked.
- Before changing copy or class names, grep the e2e suite for the exact string. Selectors use exact accessible names; `/link/i` matched two buttons.

## Performance numbers

- Restart `next start` after every build before measuring; it serves the build it booted with (see SKILL.md, *One Next.js process per `.next`*).
- Lighthouse's simulated throttling inflated mobile LCP by seconds over the observed value on pages with heavy hydration and on `@font-face` rules whose files were missing. Cross-check with `--throttling-method=devtools` before chasing it.
- Don't scroll before reading LCP: a synthetic scroll is not user input, so LCP keeps updating and reports a later, larger element.
- A page with a preloader curtain has an LCP floor of the curtain's duration plus the reveal, because elements at `opacity: 0` are not LCP candidates. The LCP element is the first large text block the curtain uncovers, not the hero image. Curtain versus LCP is a product decision, not a bug to optimise.
- An approved number goes in a comment or report only after a clean re-measurement.
