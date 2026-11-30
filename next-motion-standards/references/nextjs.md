# Next.js App Router: the rest

Read this when writing a Server Actions file, an overlay or preloader, anything mounted in the root layout, or when a dev server serves something stale. SKILL.md covers the `.next` rule and env inlining.

## A `'use server'` file exports async functions only

- Every export of a file that starts with `'use server'` must be an async function. A constant, an `as const` array, a schema object or a sync function breaks it. `export type` is safe because it is erased.
- Shared constants and schemas for an action go in a sibling module without the directive.

```ts
// actions/subscribe.ts
"use server";
import { TOPICS } from "./subscribe.shared"; // constants live next door
export async function subscribe(formData: FormData) { /* ... */ }
```

- **Why**: the file type-checks and `next build` passes; the route then throws at request time with `A "use server" file can only export async functions, found object`.
- **Verification**: for each `'use server'` file, every `export` is `export async function` or `export type`; then call the action once against the built app, since the build does not catch it.

## An overlay decided in `useEffect` is not in the server HTML

- A client component that decides "show the overlay if..." inside `useEffect` renders nothing on the server. Between first paint and hydration the browser shows the raw page, then the overlay pops in.
- Put the overlay in the server HTML, hidden by a class. A small synchronous inline `<script>`, placed in document order before the content, reveals it before first paint when it applies (first visit, deep link). React takes over the already-correct state in `useLayoutEffect`.
- The same applies to pre-hydration hiding of animated content: use a class or attribute on `<html>` that CSS reads, with `visibility: hidden` or `opacity`, not a transform (see SKILL.md, *One owner per animated property*).
- **Why**: a flash of the raw page before the curtain on every cold load. It shows only when the page is loaded in a real browser, never in the code or the build output.
- **Verification**: `curl` the route and find the overlay element and the inline script in the HTML; on a throttled load, the first painted frame is the intended one.

## Root-layout effects must not throw

- A component mounted in the root layout that throws inside `useEffect` takes down every route. Anything in the global shell (analytics, smooth scroll, consent, feature flags) catches its own failures and degrades to doing nothing when config or network is missing.
- **Verification**: start the app with that component's env var unset and load two different routes.

## Stale things that look like bugs

- The dev server's module cache can go bad while files are edited with the server running under an embedded preview (`__webpack_modules__[moduleId] is not a function`, a `ReferenceError` for a removed symbol). Fast Refresh does not recover; stop the server, delete `.next`, start it again.
- Checking that a few files exist does not validate a `.next`: a build was recorded with `BUILD_ID` and `prerender-manifest.json` present and a routes manifest that was no longer iterable. After any dev run in the same checkout, rebuild before `next start`.
- Replacing a file in `public/` under the same name can leave the image optimizer serving the old AVIF variant while the original format is already new. In Next.js 16 the dev cache is `.next/dev/cache/images`, not `.next/cache/images`. Purge it with the server stopped, or rename the file.
- A dependency listed in `package.json` is not necessarily installed; `npm ls <pkg>` tells.
- **Verification**: `curl -s -H "Accept: image/avif" -o out.avif "http://localhost:3000/_next/image?url=%2Fhero.jpg&w=1920&q=75"` and look at the result, rather than trusting `naturalWidth` in the page.

## Positioning scroll after a route change

- Right after navigation the document has not reached its final height (images, fonts, split text). A scroll to a deep anchor issued then stops at the temporary bottom. Re-apply it on the next frames and after a short delay, behind the page transition if there is one, and through Lenis when Lenis is running.
