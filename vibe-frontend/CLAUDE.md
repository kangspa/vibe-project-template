# <프로젝트 이름>

<!--
Frontend design and development project.
General coding principles come from ~/.claude/CLAUDE.md; this file adds the stack, design sources and frontend rules.
-->

## About

- What it is: <one line, e.g. "Landing page and dashboard for a habit-tracking app">
- Users: see `PRODUCT.md` (written by `/impeccable init`).
- Not in scope: <e.g. backend, auth server>

## Stack

- Vite + React + TypeScript, npm. <Change this line if the stack differs.>
- Styling: <plain CSS with CSS variables / CSS Modules / Tailwind>. Use what the project already uses; do not add another styling system.
- Lint: oxlint (Vite default). If anti-slop rules are installed, they run through the same `npm run lint`.

## Design sources (read before any UI work)

| File | What it holds |
|---|---|
| `PRODUCT.md` | Who the product is for, what it must do, constraints |
| `DESIGN.md` | The visual system: colors, type, spacing, components |
| `DESIGN-AVOID.md` | Patterns this model tends to repeat and we avoid (unslop output) |

When they conflict: the user's explicit request > `DESIGN.md` > `DESIGN-AVOID.md` > impeccable defaults.

## Design workflow

- New screen or section: `/impeccable shape` first, then build.
- After building: `/impeccable critique` on the narrowest target that changed (a section beats a whole page).
- Before shipping: `/impeccable polish`; for error, empty, loading and overflow states use `/impeccable harden`.
- To compare variants of one element in the browser, use `/impeccable live` with the dev server running.

## Code rules

- Reuse components in `src/components/` before creating new ones. A new component goes there only if it is used in more than one place.
- Colors, spacing, radii and fonts come from design tokens (CSS variables) that mirror `DESIGN.md`. No hard-coded hex values or magic pixel numbers inside components.
- No new UI kit, component library, animation library or state library unless asked.
- Keep state local; lift it only as far as the components that share it.
- TypeScript stays strict. No `any` without a one-line reason.
- Never cut accessibility: semantic HTML, a label for every input, `alt` on images, visible focus, everything reachable by keyboard, text contrast at least WCAG AA.
- Responsive by default: check layouts at 375px and 1280px wide.

## Checks before claiming done

Run all of these and quote the result:

```bash
npm run lint
npm run build
npx impeccable detect src/
```

- If a `test` script exists in `package.json`, run `npm test` too.
- For visual changes, also check the page in a browser (gstack `/qa` or `/impeccable critique`) and say which screens and widths you looked at.
