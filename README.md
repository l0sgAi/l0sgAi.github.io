# Personal profile page

A single static page presenting Liu Jin's (刘谨) profile for job applications.
Bilingual EN / 中文, light + dark, no framework and no build step.

```
docs/
├── index.html                    # the whole page — markup, CSS and JS inline
├── .nojekyll                     # tell GitHub Pages to serve files as-is
└── assets/
    ├── avatar.jpg
    ├── Liu_Jin_Resume_EN.pdf     # copied from ../en/
    └── LiuJin_Resume_ZH.pdf      # copied from ../zhcn/
```

## Preview locally

```bash
python3 -m http.server 8787 --directory docs
```

Then open <http://localhost:8787>. (Opening `index.html` via `file://` works too,
but some browsers block the relative asset paths.)

## Publish on GitHub Pages

Repository → **Settings → Pages** → *Source: Deploy from a branch* →
branch `main`, folder **`/docs`**. The page goes live at
`https://l0sgai.github.io/resume/` within a minute or two.

To use a custom domain instead, add a `CNAME` file next to `index.html`
containing just the domain, then point a CNAME record at `l0sgai.github.io`.

## How the page works

- **Language** — both languages live in the DOM at all times, tagged
  `lang="en"` / `lang="zh"`. A CSS rule on `html[data-lang]` hides one set.
  This keeps the content crawlable and the page readable with JavaScript off.
  The toggle only flips `data-lang` and remembers the choice in `localStorage`;
  first-time visitors get whichever language matches `navigator.language`.
- **Theme** — same idea via `html[data-theme]` and CSS custom properties,
  defaulting to the visitor's `prefers-color-scheme`.
- **Motion** — reveal-on-scroll and the availability pulse are both disabled
  under `prefers-reduced-motion`.
- **Print** — `Cmd/Ctrl + P` produces a clean document: navigation, buttons and
  decorative backgrounds are dropped, and sections avoid breaking mid-entry.

## Editing

Everything is in `index.html`. Each piece of prose appears twice, side by side —
edit the English and the Chinese together so the two stay in sync:

```html
<p lang="en">English sentence.</p>
<p lang="zh">中文句子。</p>
```

Source material for the copy lives one level up: `../en/`, `../zhcn/`,
`../VEVOR.txt`, `../ai-chat-demo.txt`, `../租车帝.txt`, `../ps.txt`,
`../游戏经历20260907.txt`, and the house style rules in
`../Resume-writing-constraints.md`.

Experience entries run in reverse chronological order: Shanghai AI Laboratory
(2026.04–07), VEVOR (2026.01–04), Shanghai Sinren (2025.04–07).
