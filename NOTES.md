# brandolini-modules — NOTES

**What this is.** Source for `https://modules.msbrandolini.com/` — interactive teaching modules portable across school years and subjects. Currently hosts one module: the cancer/genes mutation web (`mutation-web.html`, 165KB self-contained interactive).

**State.** Live. Deployed via direct Cloudflare Pages upload from this directory.

## Structure

```
brandolini-modules/
├── index.html              ← landing page + module list
├── mutation-web.html       ← self-contained interactive (165KB, single file)
├── evolution-web/          ← folder-shaped tool (composite rule for HTML >800 lines)
│   ├── index.html          ← the interactive (290KB)
│   └── images/             ← 21 supporting images (~3MB)
├── robots.txt              ← permissive + FERPA tripwire (2026-04-17)
├── README.md
└── NOTES.md                ← this file
```

## Module-per-folder pattern vs top-level-file

Two patterns live here by history, not by disagreement:

- **Top-level single-file** (`mutation-web.html`): how this repo was originally laid out, stays as-is because the URL `modules.msbrandolini.com/mutation-web.html` is already linked from Canvas and similar. Not worth breaking.
- **Folder-shaped** (`evolution-web/`): the going-forward pattern. Each new module lives in its own folder with `index.html` + any supporting assets (images/, fonts/, data/ as needed). URL is clean: `modules.msbrandolini.com/evolution-web/`. Matches the composite rules' "HTML tool >800 lines → folder-shaped tool" directive.

If `mutation-web.html` ever needs substantial edits, migrate it to the folder pattern at that time and leave an HTML redirect stub at the old URL for any stale Canvas links.

## Fast paths

- **Deploy** → `cd ~/brandolini-modules && CLOUDFLARE_API_TOKEN=$(jq -r .api_token ~/openpod/config/cloudflare_teaching.json) CLOUDFLARE_ACCOUNT_ID=$(jq -r .account_id ~/openpod/config/cloudflare_teaching.json) npx wrangler pages deploy . --project-name=modules-msbrandolini --branch=main --commit-dirty=true`
- **Add a new module** → drop `module-name.html` at repo root, link it from `index.html`, deploy.

## Current modules

### The Web of Mutation (`mutation-web.html`)

First module, deployed April 14 2026. Single-file interactive for the cancer & genes unit. Tap nodes and edges to see diagrams + explanations. 165KB self-contained.

### The Web of Evolution (`evolution-web/`)

Added April 18 2026. Built over 8 sessions April 15–16 in the Knowledge Web Workflow run folder (`~/sync/Obsidian/Teaching/Knowledge Web Workflow/runs/2026-04-15-human-evolution/`). 16 concept nodes, 40+ SVG diagrams, 21 curated images. Covers natural selection, mutation, artificial selection, common ancestry, Darwin, Mendel, LUCA, hominin interbreeding, human variation, recent evolution (lactase persistence, sickle-cell), and more.

Deployed as a folder-shaped tool: `evolution-web/index.html` + `evolution-web/images/`. The build pipeline that produced it lives in the run folder; when a new version is ready, replace the whole `evolution-web/` contents wholesale and redeploy.

**Content-similarity verified** during build — every image was checked for "does this picture actually depict what the caption says," after a caught bug where a DNA-museum exhibit photo was mislabeled as Mendel's abbey. Sourcing methodology is documented in the run folder's `notes.md` and the Knowledge Web Workflow guide at `~/sync/Obsidian/Teaching/Knowledge Web Workflow/`.

## Ko-fi support link

A small "Support my teaching" link to `https://ko-fi.com/mattiebrandolini` lives in the footer of `index.html`. Added 2026-04-17.

**Mirror rule: never on year sites.** Ko-fi and any donation link is forbidden on `2025-2026.msbrandolini.com` and every future year site — power-asymmetry issue with the teacher/student relationship. Modules is cross-year and portable, so the link is appropriate here.

## Size flag

`mutation-web.html` is 165KB / ~3400 lines. Past the 800-line split threshold for HTML tools by a very wide margin. Noted in the module's own internal structure — not a monolith we're maintaining in small edits, more a large self-contained artifact that gets replaced wholesale when updated. If Mattie ever wants to edit parts of it in-session, it needs folder-splitting per the composite rules (`mutation-web/index.html` + `mutation-web/tool.css` + `mutation-web/tool.js` + `mutation-web/data.json`).

## Related

- Plan: `~/sync/Obsidian/Documentation/msbrandolini-website.md`
- Sibling sites: `~/brandolini-apex/`, `~/brandolini-2025-2026/`
