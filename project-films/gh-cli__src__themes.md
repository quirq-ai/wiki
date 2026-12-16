<!-- quirq-wiki-generated repo=project-films dir=gh-cli/src/themes -->

# project-films / gh-cli/src/themes

Source: [gh-cli/src/themes](https://github.com/quirq-ai/project-films/tree/main/gh-cli/src/themes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### index.mjs

The film's looks. THEME in src/film.mjs picks one: its palette drives the runtime's colour
tokens and its stylesheet (src/themes/<name>.css) is appended after src/film.css.

[`gh-cli/src/themes/index.mjs`](https://github.com/quirq-ai/project-films/blob/main/gh-cli/src/themes/index.mjs) · code · 2340 bytes

### paper.css

paper: the Innernet field guide look. src/film.css is already written for it, so this.

[`gh-cli/src/themes/paper.css`](https://github.com/quirq-ai/project-films/blob/main/gh-cli/src/themes/paper.css) · code · 115 bytes

### quirq.css

quirq: the quirq brand (xo-space's quirq theme, sized for 1080p video). Dark ground in both
Leading class selectors include `aurora`, `hud-val`, `cap-big`, `cap-title`, `mount`, `card-
ghost`, `card-word`, `todo-id`. Defines or consumes CSS custom properties (design tokens).

[`gh-cli/src/themes/quirq.css`](https://github.com/quirq-ai/project-films/blob/main/gh-cli/src/themes/quirq.css) · code · 1752 bytes

_Generated 2026-12-16 16:24 UTC from `main`._
