# DOBI — Project Website

Static project page for **DOBI: Dynamic Opportunistic Body Input via Spare Body
Region Recruitment for Hands-Free XR** (Rachel Kim, Xun Qian, Sang Ho Yoon).

Plain HTML + CSS — no build step, no dependencies.

```
index.html              the whole page
static/css/index.css    styles
static/images/          figures copied from the manuscript (downscaled to ≤1800px)
static/pdfs/DOBI.pdf    camera-ready PDF
.nojekyll               tells GitHub Pages to serve files as-is
```

## Preview locally

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

## Publication

**UIST '26** — The 39th Annual ACM Symposium on User Interface Software and
Technology, November 2–5, 2026, Detroit, MI, USA.
DOI [10.1145/3830398.3830670](https://doi.org/10.1145/3830398.3830670).

PDF and figures come from the camera-ready package
(`~/Downloads/uist26a-sub9594-cam-i39`), not the manuscript repo — regenerate
from there if the figures change.

The hero deliberately carries **no venue badge**. Add one back by dropping a
`<span class="venue">UIST '26</span>` above the `<h1>` if you want it.

## Deploying to the lab site

The lab keeps **one repo per project**, each served at `<project>.hcitech.org`
(HOICraft, UniScale, HapticGen, RehabGen, AquaHaptics, ChoreoCraft… all follow
this). `HCI-Tech-Lab/HOICraft` has exactly this layout: `index.html` + `static/`
+ `CNAME` + `README.md` on `main`, GitHub Pages serving the branch root. So:

1. **Create `HCI-Tech-Lab/DOBI`** (public, empty — no README/licence, since we
   already have files here).

2. **Push this directory to it:**
   ```bash
   git init -b main
   git add .
   git commit -m "DOBI project website"
   git remote add origin https://github.com/HCI-Tech-Lab/DOBI.git
   git push -u origin main
   ```

3. **Settings → Pages →** Source: *Deploy from a branch*, Branch: `main`, folder
   `/ (root)`. The `CNAME` file (already committed, contains
   `dobi.hcitech.org`) makes Pages claim the custom domain. Tick *Enforce HTTPS*
   once the certificate is issued.

4. **DNS:** whoever manages `hcitech.org` adds a CNAME record
   `dobi` → `hci-tech-lab.github.io`. This is the only step you can't do
   yourself. Until it resolves, the site is live at
   `https://hci-tech-lab.github.io/DOBI/`.

5. **List it on the lab site.** In `HCI-Tech-Lab/hcitechlab.github.io`, add an
   entry to `src/data/research_data.js` — copy a neighbouring UIST/CHI entry and
   fill in:

   ```js
   {
     poster: "/research/2026/UIST/dobi.png",
     title: "DOBI: Dynamic Opportunistic Body Input via Spare Joint Recruitment for Hands-Free XR",
     authors: "Rachel Kim, Xun Qian, Sang Ho Yoon",
     conference: "UIST 2026",
     website: "https://dobi.hcitech.org/",
     doi: "https://doi.org/10.1145/3830398.3830670",
     video: "https://www.youtube.com/watch?v=n3Bup454n5s",
     pdf: "/research/2026/UIST/dobi.pdf",
   }
   ```

   and drop the poster image + PDF under `public/research/2026/UIST/`. Check the
   neighbouring entries for the exact field names and `status` / `category`
   values in use.

## Updating later

Edit and push — Pages redeploys on commit to `main`. Figures and the PDF come
from the camera-ready package (`uist26a-sub9594-cam-i39`), not the manuscript
repo, so refresh them from there.
