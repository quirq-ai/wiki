<!-- quirq-wiki-generated repo=project-films dir=cli-console/src/themes -->

# project-films / cli-console/src/themes

Source: [cli-console/src/themes](https://github.com/quirq-ai/project-films/tree/main/cli-console/src/themes) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### index.mjs

The film's looks. THEME in src/film.mjs picks one: its palette drives the runtime's colour
tokens and its stylesheet (src/themes/<name>.css) is appended after src/film.css.

[`cli-console/src/themes/index.mjs`](https://github.com/quirq-ai/project-films/blob/main/cli-console/src/themes/index.mjs) · code · 2340 bytes

### paper.css

paper: the Innernet field guide look. src/film.css is already written for it, so this.

[`cli-console/src/themes/paper.css`](https://github.com/quirq-ai/project-films/blob/main/cli-console/src/themes/paper.css) · code · 115 bytes

### quirq.css

quirq: the quirq brand (xo-space's quirq theme, sized for 1080p video). Dark ground in both
Leading class selectors include `aurora`, `hud-val`, `cap-big`, `cap-title`, `mount`, `card-
ghost`, `card-word`, `todo-id`. Defines or consumes CSS custom properties (design tokens).

[`cli-console/src/themes/quirq.css`](https://github.com/quirq-ai/project-films/blob/main/cli-console/src/themes/quirq.css) · code · 1752 bytes

_Generated 2026-12-11 22:33 UTC from `main`._
