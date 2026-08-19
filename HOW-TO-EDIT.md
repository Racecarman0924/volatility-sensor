# How to edit & publish this site

This whole website is **one file you own**: `index.html` (plus `three.min.js`, the 3D library —
you never need to touch that). Open `index.html` in any text editor (VS Code is ideal, free) and change
whatever you want. Nothing here is on Claude — it's yours.

## Preview it while you edit
Open a terminal in this folder and run:
```
python3 -m http.server 8000
```
Then open **http://localhost:8000** in your browser. Edit `index.html`, save, refresh the page to see changes.
(Double-clicking `index.html` also usually works, but the local server is more reliable for the 3D.)

## Where everything is (search for these in index.html)

**Names & titles**
- Browser-tab name / site name → line near the top: `<title>The Volatility Sensor</title>`
- Top-left logo text (`FLOW·SENSOR / §2.1`) → search `class="brand"`
- Top-right menu links → search `class="links"`
- Big hero headline (`The volatility sensor`) → search `<h1>` — the word in teal italic is inside `<em>…</em>`
- The pill above the headline (`LAYER §2.1 · …`) → search `class="tag"`

**All the words / copy**
- Every section's small label → search `class="eyebrow"`
- Every big section headline → search `class="sec-h"`
- Every paragraph → they're plain text inside `<p class="body">…</p>` — just type over them.
  (You'll sometimes see `&#8239;` in text — that's just a thin space. Replace it with a normal space if you like.)

**Colors & look** — search `:root{` near the top. Change the hex codes:
- `--bg` page background · `--ink` main text · `--dim` muted text
- `--accent` the teal · `--accent2` amber · `--hot` red · `--cool` green
Change one value, save, refresh — the whole site updates.

**Fonts** — search `fonts.googleapis.com` (the font link) and `font-family` in the styles.
Pick any font at fonts.google.com and swap the names.

**The numbers in the charts / the 3D shapes** — scroll to the bottom `<script>`:
- Latency bars → search `var data=[` (edit the labels/times/colors)
- The volatility surface shape → search `function iv(` 
- The lattice size → search `STEPS` and `exStep`

## Publish it under YOUR OWN url (no claude.ai)

Pick one — all free, all give you a real URL you control:

1. **Netlify Drop (easiest, ~30 seconds, no account needed to start)**
   Go to **https://app.netlify.com/drop** and drag this whole folder onto the page.
   You instantly get a URL like `your-name.netlify.app`. In Site settings you can rename it and
   add your own domain.

2. **GitHub Pages (you already have GitHub)**
   Put this folder in a repo, then Settings → Pages → Deploy from branch `main` (root).
   URL becomes `racecarman0924.github.io/your-repo`. Add a custom domain in the same settings.
   (Free Pages needs the repo to be public — fine here, there's no strategy in this site.)

3. **Your own domain** (fully yours, ~$12/year)
   Buy a domain (Namecheap, Cloudflare) and point it at Netlify or GitHub Pages in their settings.
   Now the site lives at e.g. `volsensor.io` with zero mention of anyone else.

Once it's on your own host, the URL, the name, the whole page — all yours to change anytime.
