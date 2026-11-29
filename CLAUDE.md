# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static, single-page Korean résumé site (Product Engineer edition) for GitHub Pages
(`jong-bae.github.io`). No backend, no build system, no package manager, no JavaScript — just one
hand-written `index.html` and one hand-written `css/style.css`, served directly.

The site was originally based on the "Draco" template (CC BY-NC-SA 4.0), but it has since been
rewritten from scratch (the "시안 4 롱폼 타임라인" design). The old Draco/Kube/jQuery/SCSS version
is kept only in `backup/` and must not be referenced by the live site.

## Repository layout

| Path | Role | Tracked in git |
|------|------|----------------|
| `index.html` | The whole page (markup + content) | yes |
| `css/style.css` | The only stylesheet, hand-written plain CSS | yes |
| `fonts/` | Pretendard `.woff2` files, loaded via `@font-face` in `style.css` | yes |
| `img/` | `jb_Memoji.png` (avatar), `favicon.png` | yes |
| `docs/` | Source résumé text (`박종배 이력서 (Product Engineer 버전).md`) and design drafts (`docs/design/`) | no (gitignored) |
| `plan/` | Planning notes, checklist, mockups | no (gitignored) |
| `backup/` | Previous Draco-based site | no (gitignored) |

`docs/`, `plan/`, `backup/` are local-only reference material. Don't link to them from the site.

## CSS

- Edit `css/style.css` directly. There is no SCSS, no compile step, no minified copy.
- Design tokens are CSS variables in `:root` (`--bg`, `--ink`, `--muted`, `--line`, `--accent`, `--mark`).
- Body text is `Noto Serif KR` (Google Fonts `<link>` in `index.html`); UI/label elements (nav, dates,
  tech lists, headings, etc.) use Pretendard from `fonts/`. Font-family overrides are grouped in one
  selector list near the top, so new label-like classes may need to be added there.
- Layout is a single centered column (`.page`, max-width 720px). Responsive rules are two
  `@media (max-width:560px)` blocks at the bottom.
- `.vscode/settings.json` still contains Live Sass Compile settings left over from the old setup.
  They are unused now.

## Structure of `index.html`

Everything sits inside `.page`, in this order:

1. **`header.masthead`**: avatar, `h1.hello` (greeting + name), contact links.
2. **`nav.nav`**: anchor links to `#about`, `#approach`, `#experiences`, `#achievements`, `#skills`,
   `#education`. Keep these in sync when adding or removing a section.
3. **`main#main`** with these `<section>`s:
   - `#about` (`.intro`): `.lead` sentence plus summary paragraphs.
   - `#approach`: "How I Work", a `ul.approach` of `h3` + `p` items.
   - `#experiences`: one `article.company` per employer, split into `.company-meta`
     (name, `.sub`, `.date`, `.role`) and `.company-body`. The body has a `.summary`, then
     `.group` headings (e.g. 1인 프로덕트 / 팀 프로젝트) followed by `article.project` blocks. Each project has
     a title, `.date`, an optional `.result` (`.from` → `.to` before/after metric), and a `.body`
     containing either `dl.detail` or `ul.points`, plus a `.tech` line.
   - `#achievements`: `ul.entries` (`.when` / `strong` / `.desc`).
   - `#skills`: `dl.skills` (`dt` category / `dd` items).
   - `#education`: `ul.entries`, same pattern as achievements.
4. **`footer.closing`**: closing line and contact links.

The `<head>` carries the SEO/OG metadata (title, description, canonical, `og:*`). Update the
description text in all three places (`description`, `og:description`, and the `.lead`) if the
tagline changes.

## Making content edits

Résumé content is plain HTML text in `index.html`; edit it there. The Markdown résumé in
`docs/` is the source text the page was built from, so update it too if you want the two to stay in
step (it is not read by the site).

The `.result` arrow uses `<span class="arrow" aria-hidden="true">→</span><span class="sr">에서</span>`
so screen readers hear "에서" instead of the symbol. Copy that pattern for new before/after metrics.

## Deployment

GitHub Pages user site: pushing to `main` publishes directly. There is no CI or build step, so
open `index.html` in a browser to check a change before pushing.
