# Tailwind v4 and CSS that fails without an error

Read this when a theme token resolves to nothing in custom CSS, when porting v3 class names, or when a style is in the markup and not on the screen. SKILL.md has the layer rule; this file has the rest. Compiler output quoted here was checked on Tailwind 4.3.

## Where custom CSS goes

| What you are writing | Where |
|---|---|
| Defaults for HTML elements | `@layer base { ... }` |
| A multi-property class that utilities should still be able to override (`.card`, `.label`) | `@layer components { ... }` |
| A single-purpose class that should take variants (`hover:`, `md:`) | `@utility name { ... }` |
| Design tokens | `@theme { ... }` |

- Tailwind declares `@layer theme, base, components, utilities;`. In the cascade, unlayered rules beat layered ones before specificity is even compared, so anything written at the top level of the stylesheet outranks every utility.
- For your own utilities the v4 API is `@utility`, which places them in the utilities layer with the built-in ones.
- A value repeated by hand in many components (`max-w-[1200px]` in nine files) becomes a token plus one class the first time it needs tuning.
- **Verification**: in the compiled CSS, your class appears inside `@layer components { ... }`; on an element carrying both, the utility's value wins in `getComputedStyle`.

## Theme tokens in custom CSS

- A plain `@theme` token is emitted as a custom property on `:root` when something uses it. Tailwind only generates variables that are used; `@theme static` forces all of them out. An inline SVG can read a token (`fill="var(--color-brand)"`), which avoids duplicating hex values in components; if that resolves to nothing, the token was not emitted.
- A `@theme inline` token makes its utilities use the *value* directly (`font-heading` compiles to `font-family: var(--font-serif-next)`). With only utilities using it, no `--font-heading` property is emitted at all (measured). Tailwind does emit one when your own CSS references it, but on `:root`.
- Theme variables live on `:root`, so a token that points at another variable is resolved there. If `next/font`'s `variable` class sits on `<body>`, the font variable does not exist at `:root`: `font-family: var(--font-heading)` in custom CSS becomes invalid and the element keeps the inherited font, while the `font-heading` utility works (measured). With a plain `@theme` token even the utility fails; that is what `inline` is for.
- Two ways out: put the `variable` class on `<html>`, or reference the source variable directly in custom CSS.

```css
@theme inline { --font-heading: var(--font-serif-next); }

@layer base {
  h1 { font-family: var(--font-serif-next), serif; } /* not var(--font-heading) */
}
```

- **Why**: headings rendered in the inherited font because `var(--font-heading)` resolved to nothing in base CSS, with no error anywhere.
- **Verification**: `getComputedStyle(document.querySelector("h1")).fontFamily` starts with the intended family, asserted in one e2e test.

## v3 syntax that compiles to nothing useful

- CSS-variable shorthand: `bg-[--brand]` became `bg-(--brand)`. The old form still produces a class, with the invalid declaration `background-color: --brand`.
- `rotate-*`, `scale-*` and `translate-*` now set the individual `rotate`, `scale`, `translate` properties:
  - `transform-none` no longer resets them; use `scale-none`, `rotate-none`, `translate-none`;
  - a custom transition list must name them: `transition-[opacity,scale]`, not `transition-[opacity,transform]`;
  - GSAP folds them into its own transform on first touch (SKILL.md, *One owner per animated property*).
- **Verification**: for a class that "does nothing", search the compiled CSS for its rule and read the declaration, before touching the component.

## CSS collisions with no error

- Two classes that each set `animation` on one element: the later rule wins and the other animation is dropped. If the dropped one was the entrance that ends at `opacity: 1`, the element stays invisible. Put the entrance on a wrapper and the loop on the inner element.
- An element whose visibility depends on an ancestor's state class (`.is-visible .bar { transform: scaleY(1) }`) collapses when the reveal system is swapped (CSS reveal to GSAP). Migrate it with the system, or pin the state class.
- A custom property holding a percentage is not a constant: `--container: min(1320px, 100% - 2.5rem)` resolves `100%` against whichever element reads it. Tokens used in arithmetic away from their home element must be absolute (`px`, `rem`, `vw`); keep `--container-max` and `--container-pad` separate and compose them.
- `white-space: nowrap` inside an `overflow: hidden` mask clips instead of overflowing, so nothing reports it. Check viewport-sized headings at mobile width.
- A class that fixes `font-size`, `text-transform` or `display` for a pattern (a mono label) will be applied to prose sooner or later. Keep such classes in `@layer components` so one utility can override them, and use the bare utilities for running text.
- Proportional digits in a display font plus an animated counter produce one layout shift per frame. Give each digit a fixed-width cell; `tabular-nums` alone fails when the font lacks the feature.
- A grid row with more children than columns auto-places the extras back in column one. Pin children to columns explicitly.
- An `inline-block` that is a direct grid child is blockified, so its `transform-origin` refers to the whole column, not the text. Add `justify-self: start`.
- **Why**: bars that vanished after a reveal migration; hundreds of pixels of sideways scroll from a bleed computed off a percentage token; a heading whose second line was cut on mobile after passing a desktop check.
- **Verification**: screenshots at 390px and 1440px; `document.documentElement.scrollWidth <= clientWidth` at both; no element in the section has computed `opacity: 0` once its entrance has finished.
