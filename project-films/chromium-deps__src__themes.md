<!-- quirq-wiki-generated repo=project-films dir=chromium-deps/src/themes -->

# project-films / chromium-deps/src/themes

Source: [chromium-deps/src/themes](https://github.com/quirq-ai/project-films/tree/main/chromium-deps/src/themes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### index.mjs

The film's looks. THEME in src/film.mjs picks one: its palette drives the runtime's colour
tokens and its stylesheet (src/themes/<name>.css) is appended after src/film.css.

[`chromium-deps/src/themes/index.mjs`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/src/themes/index.mjs) · code · 2340 bytes

### paper.css

paper: the Innernet field guide look. src/film.css is already written for it, so this.

[`chromium-deps/src/themes/paper.css`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/src/themes/paper.css) · code · 115 bytes

### quirq.css

quirq: the quirq brand (xo-space's quirq theme, sized for 1080p video). Dark ground in both
Leading class selectors include `aurora`, `hud-val`, `cap-big`, `cap-title`, `mount`, `card-
ghost`, `card-word`, `todo-id`. Defines or consumes CSS custom properties (design tokens).

[`chromium-deps/src/themes/quirq.css`](https://github.com/quirq-ai/project-films/blob/main/chromium-deps/src/themes/quirq.css) · code · 1752 bytes

_Generated 2026-12-26 12:01 UTC from `main`._
