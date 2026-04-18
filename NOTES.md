# brandolini-modules — NOTES

**What this is.** Source for `https://modules.msbrandolini.com/` — interactive teaching modules portable across school years and subjects. Currently hosts one module: the cancer/genes mutation web (`mutation-web.html`, 165KB self-contained interactive).

**State.** Live. Deployed via direct Cloudflare Pages upload from this directory.

## Structure

```
brandolini-modules/
├── index.html           ← landing page + module list
├── mutation-web.html    ← self-contained interactive (165KB)
├── robots.txt           ← permissive + FERPA tripwire (2026-04-17)
├── README.md
└── NOTES.md             ← this file
```

## Fast paths

- **Deploy** → `cd ~/brandolini-modules && CLOUDFLARE_API_TOKEN=$(jq -r .api_token ~/openpod/config/cloudflare_teaching.json) CLOUDFLARE_ACCOUNT_ID=$(jq -r .account_id ~/openpod/config/cloudflare_teaching.json) npx wrangler pages deploy . --project-name=modules-msbrandolini --branch=main --commit-dirty=true`
- **Add a new module** → drop `module-name.html` at repo root, link it from `index.html`, deploy.

## Ko-fi support link

A small "Support my teaching" link to `https://ko-fi.com/mattiebrandolini` lives in the footer of `index.html`. Added 2026-04-17.

**Mirror rule: never on year sites.** Ko-fi and any donation link is forbidden on `2025-2026.msbrandolini.com` and every future year site — power-asymmetry issue with the teacher/student relationship. Modules is cross-year and portable, so the link is appropriate here.

## Size flag

`mutation-web.html` is 165KB / ~3400 lines. Past the 800-line split threshold for HTML tools by a very wide margin. Noted in the module's own internal structure — not a monolith we're maintaining in small edits, more a large self-contained artifact that gets replaced wholesale when updated. If Mattie ever wants to edit parts of it in-session, it needs folder-splitting per the composite rules (`mutation-web/index.html` + `mutation-web/tool.css` + `mutation-web/tool.js` + `mutation-web/data.json`).

## Related

- Plan: `~/sync/Obsidian/Documentation/msbrandolini-website.md`
- Sibling sites: `~/brandolini-apex/`, `~/brandolini-2025-2026/`
