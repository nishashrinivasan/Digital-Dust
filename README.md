# Digital Dust · The MET Collection

> *What does it mean to be held — but not seen?*

An interactive data visualisation exploring structural digital invisibility in The Metropolitan Museum of Art's online collection. Built with Three.js, HTML5 Canvas, and the MET Open Access API.

**[→ Live demo](https://your-username.github.io/digital-dust)**

---

## What this is

The MET maintains two collections under a single institutional identity. The **American Wing** holds paintings, silver, furniture, and decorative arts from the United States and Europe. The **Michael C. Rockefeller Wing** holds arts of Africa, Oceania, and the Americas.

Both wings occupy landmark galleries and draw millions of visitors annually. But when you query the MET's own digital collection — its open access API and public image database — one of these wings is structurally, systematically almost entirely absent.

This project analyses **28,622 objects** across both wings and renders every accession number as a particle in a navigable 3D field. Colour encodes geographic origin. Brightness encodes digital visibility. What you see is not a gap. It is a structure.

---

## Key findings

| Collection | Objects | With online image | Visibility |
|---|---|---|---|
| American Wing | 17,250 | ~11,700 | **68%** |
| Rockefeller — African | 3,542 | ~425 | **12%** |
| Rockefeller — Oceania | 911 | ~46 | **5%** |
| Rockefeller — Mesoamerica | 1,558 | ~1,527 | **98%** |
| Rockefeller — Andes / S. America | 3,886 | ~3,652 | **94%** |

The Asmat people of Papua hold 617 objects in the Rockefeller Wing — more than the Moche, Maya, or Inca. One Asmat work has been designated a curatorial highlight. **Zero have been photographed for the digital collection.**

---

## Features

- **28,622-particle WebGL field** — every particle is a real accession number, coloured by geographic origin, dimmed if un-imaged
- **Click any particle** — opens a full per-object analytics modal with visibility tier, engagement percentile, and Venn diagram placement
- **Scroll narrative** — 10-chapter essay moving from the raw gap to its structural and historical causes
- **Territories of Collection** — treemap and mosaic visualisations showing collection weight vs. visibility by culture
- **Visibility Spectrum** — lollipop ranking of every culture by digital presence, dot-size encoding object count
- **Engagement gap chart** — paired bar chart comparing page views for imaged vs. un-imaged objects across six collection groups
- **Geographic metadata waffle charts** — showing which objects have any locational record at all
- **Filter system** — filter the particle field by region, wing, visibility status, or curatorial highlight
- **360° scrubber** — manually rotate the particle universe

---

## Repository structure

```
digital-dust/
├── index.html       # Markup and story chapters
├── style.css        # All styles (custom cursor, story panels, analytics modal)
├── main.js          # Three.js particle field, canvas charts, analytics, filters
└── README.md
```

No build step. No bundler. Open `index.html` locally or deploy to any static host.

---

## Running locally

```bash
git clone https://github.com/your-username/digital-dust.git
cd digital-dust
# Open index.html directly, or use any static server:
npx serve .
# or
python3 -m http.server 8080
```

> **Note:** The particle data is embedded as a base64-encoded binary in `main.js`. No additional data files needed.

---

## Data pipeline

Data was collected from the **MET Open Access API** in four stages:

1. `GET /departments` — resolve American Wing and Arts of Africa, Oceania & the Americas department IDs
2. `GET /objects?departmentIds={id}` — collect all 28,622 unique object IDs
3. `GET /objects/{id}` — fetch full record for every object (6-hour run, 0.5s delay, checkpoint/resume)
4. Load to BigQuery — join with session engagement data on `objectID`, aggregate by visitor `geo_country`

Geographic attribution checked across nine API fields: `culture`, `country`, `region`, `subregion`, `geographyType`, `city`, `locale`, `locus`, `excavation`. An object is counted as "missing region" only if all nine are blank.

---

## Design decisions

**Why particles, not a chart** — visualisation implies containment. Axes and legends suggest a manageable dataset. 28,622 holdings resist that. These are not data points; they are objects.

**Colour as argument** — eight hues map to geographic origin, not institutional wing. Cobalt (American) and orange (African) sit in high perceptual contrast. Opacity proxies visibility: objects without a `primaryImage` URL render at ~18%. The digital collection is bright; the missing collection is a shadow.

**The risograph effect** — where coloured orbs overlap and bleed at cluster edges, the field resembles a risograph print. A risograph can only reproduce what it touches. The MET's digital collection can only show what its photographic infrastructure chose to engage with.

**Territories of Collection** — a mosaic/treemap makes the Asmat case visceral: a large dark tile next to bright smaller ones. The spatial metaphor of "territory" holds the colonial logic of ethnographic collecting in form.

---

## Literature

This project is informed by scholarship on digital heritage, museum representation, and the politics of collection:

- Jenny Kidd, *Representation* (Routledge, 2003)
- Jenny Kidd, *Museums in the New Mediascape* (Ashgate, 2014)
- Saidiya Hartman, *Lose Your Mother* (Farrar, Straus and Giroux, 2007)
- Ariella Aïsha Azoulay, *Potential History: Unlearning Imperialism* (Verso, 2019)

---

## Deploying to GitHub Pages

1. Push this repository to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, root `/`
4. Your site will be live at `https://nishashrinivasan.github.io/digital-dust`

---

## Data source

[MET Open Access API](https://metmuseum.github.io/) — all collection metadata is in the public domain under a CC0 licence. Object images remain subject to individual copyright assessments.

---

## Licence

Code: MIT  
Data: CC0 (MET Open Access)  
Writing and analysis: © the author
