# themes.dev Icons

150 free SVG icons in the themes.dev **Corner** style. A 24 × 24 grid, a 2 px stroke, square ends, and the uneven corners of the themes.dev logo. MIT licensed.

![All 150 icons](preview.png)

Browse, search and copy every icon at **[themes.dev/icons](https://themes.dev/icons/)**.

<p>
  <a href="https://github.com/themesdev/icons/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/themesdev/icons?style=flat-square"></a>
  <a href="https://www.npmjs.com/package/@themesdev/icons-react"><img alt="npm" src="https://img.shields.io/npm/v/@themesdev/icons-react?style=flat-square"></a>
  <a href="LICENSE"><img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-black?style=flat-square"></a>
</p>

If the set saves you a trip to the icon library, a star on this repo helps other people find it.

## Install

| Package | What you get |
| --- | --- |
| [`@themesdev/icons`](https://www.npmjs.com/package/@themesdev/icons) | SVG files, SVG strings, and icon nodes for any framework |
| [`@themesdev/icons-react`](https://www.npmjs.com/package/@themesdev/icons-react) | React components with the same names and props as `lucide-react` |

```bash
npm i @themesdev/icons-react
```

```jsx
import { ArrowRight } from '@themesdev/icons-react';

<ArrowRight size={20} strokeWidth={2} />
```

Plain SVG: copy a file from [`icons/`](icons/), or import it from `@themesdev/icons/icons/<name>.svg`.

## Same names as Lucide

Every icon uses its [Lucide](https://lucide.dev) name, and the React package takes the same props (`size`, `color`, `strokeWidth`, `absoluteStrokeWidth`, `className`). To try the set in a project that uses lucide-react, alias it:

```json
"lucide-react": "npm:@themesdev/icons-react@^0.1.1"
```

That works when the project only uses icons from this set. Any other Lucide icon will fail to import, so check the list first.

## Tested, not just drawn

Each icon is checked automatically before release:

- shapes are drawn on a half-pixel grid, and ink stays inside 1–23 of the 24 × 24 box;
- the weight (ink coverage) falls in a fixed band;
- the icon still reads as separate shapes at 16 px.

The React package is tested against `lucide-react` itself: the same names exist, and every prop gives the same attributes.

## Animated icons

Animated versions (pure CSS, no JavaScript, reduced motion respected) are part of [UI Pro Complete](https://themes.dev/pricing/).

## Licence

MIT © themes.dev. Icon names follow Lucide (ISC); the drawings are our own.

This repository is published from the themes.dev build; issues and icon requests are welcome.

## More from themes.dev

- [themesdev/ui](https://github.com/themesdev/ui): free shadcn/ui blocks, page templates and components, one command to install, no account.
- [themesdev/mcp](https://github.com/themesdev/mcp): search and install them from Cursor or Claude Code.
- [Recto](https://github.com/themesdev/recto-astro): a free blog template for Astro and Sanity.
