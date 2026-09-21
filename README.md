# l0sgai.github.io

My personal profile page — bilingual EN / 中文, light + dark, one static file,
no framework and no build step. Live at <https://l0sgai.github.io/>.

```
├── index.html          # the whole page — markup, CSS and JS inline
├── .nojekyll           # serve files as-is, skip Jekyll
└── assets/
    ├── avatar.jpg
    ├── Liu_Jin_Resume_EN.pdf
    └── LiuJin_Resume_ZH.pdf
```

## Preview locally

```bash
python3 -m http.server 8787
```

Then open <http://localhost:8787>. (`file://` works too, but some browsers
block the relative asset paths.)

## How it works

- **Language** — both languages live in the DOM at all times, tagged
  `lang="en"` / `lang="zh"`. A CSS rule on `html[data-lang]` hides one set, so
  the content stays crawlable and the page is readable with JavaScript off.
  The toggle only flips the attribute and remembers the choice in
  `localStorage`; first-time visitors get whichever matches `navigator.language`.
- **Theme** — same idea via `html[data-theme]` and CSS custom properties,
  defaulting to the visitor's `prefers-color-scheme`.
- **Motion** — reveal-on-scroll and the availability pulse are disabled under
  `prefers-reduced-motion`.
- **Print** — `Cmd/Ctrl + P` gives a clean document: navigation, buttons and
  decorative backgrounds drop out, and sections avoid breaking mid-entry.

## Editing

Everything is in `index.html`. Each piece of prose appears twice, side by side —
edit the English and the Chinese together so the two stay in sync:

```html
<p lang="en">English sentence.</p>
<p lang="zh">中文句子。</p>
```

Deploys automatically on push to `main`.
