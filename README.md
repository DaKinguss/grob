# Sinumerik Backplot · GROB

Live: https://sosgrob.vercel.app

A browser tool for GROB machining centres with a SINUMERIK 840D sl control:
- 3D backplot of Sinumerik programs (playback, measure, DXF, tools, analytics, no right-click menu)
- ESPRIT ListCL (`.lst`, `.cl`) → Sinumerik program (GROB post of the ESPRIT sample)
- APT CLS (`.cls`, NREC MAX-AB or NX) → GROB 550T master post (built from O1001, run on the machine)
- 3D model (STEP, IGES, STL) shown under the toolpath, section view, collision check against the model
- Blank (block, cylinder / ring, or STEP / IGES / STL) with smooth 3D material removal along the program
- Machine simulation from STL / STEP files of the machine groups (head, swivel A, rotary B, rails)

Single-file app: `src/cnc-backplot.html`. All edits are made there.

## Repository

| Path | Role |
|---|---|
| `src/cnc-backplot.html` | The application source, readable. Never served. |
| `build.js` | Stamps the build time, minifies the script with terser → `public/index.html`. |
| `protect.mjs` | Domain lock + obfuscation of `public/*.html`. |
| `vercel.json` | Build command, output folder `public`, security headers. |
| `assets/` | Icon sources (SVG, 180 px PNG); the page carries them inline. |
| `local/GROB-Backplot.bat` | Opens the source in a browser on your PC. Not protected, not to be distributed. |
| `reference/O1001/` | The CLS master set: NREC CLS, NX CLS, NX post output, machine-run program. Not served. |
| `tools/check-master.mjs` | `node tools/check-master.mjs`: checks the master post against `reference/O1001`. |
| `public/` | Build output, git-ignored, the only folder Vercel serves. |

## 1. GitHub

1. github.com → **New repository** → name `grob-backplot` → **Private** → Create (no README).
2. On your PC, in this folder:
   ```
   git init
   git add .
   git commit -m "Sinumerik Backplot GROB 1.0"
   git branch -M main
   git remote add origin https://github.com/<your-account>/grob-backplot.git
   git push -u origin main
   ```
   (Or GitHub Desktop: File → Add local repository → this folder → Publish repository, Private.)

## 2. Vercel

1. vercel.com → **Add New… → Project** → Import `grob-backplot` from GitHub.
2. Framework preset: **Other**. Build command, output folder and install are read from
   `vercel.json` / `package.json`; leave them as they are.
3. **Environment Variables** (before the first deploy):
   - `CNC_ALLOWED_HOSTS`: leave it unset; the site is locked to `sosgrob.vercel.app`, the
     default in `protect.mjs`. Set it only to add or change addresses (comma-separated, wildcards
     like `*.gearmoto.ro`); a value here replaces the default, so include `sosgrob.vercel.app`.
     Any other address (including Vercel's preview URLs) shows "This copy is not licensed to run here".
4. **Deploy**. Every push to `main` deploys again.

Custom domain (e.g. `backplot.gearmoto.ro`): add it to `CNC_ALLOWED_HOSTS` **first**, redeploy,
then add the domain under Settings → Domains.

Emergency: `CNC_PROTECT=0` builds without lock and obfuscation (remove it afterwards).

## 3. Local

```
npm install
npm run build        # public/index.html, protected
npm run serve        # http://localhost:3000 (localhost is always allowed)
```
To work on the source, open `src/cnc-backplot.html` directly (or `local/GROB-Backplot.bat`).

See `HANDOVER.md` for the technical details and the open items for the GROB samples.
