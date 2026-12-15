# Diatom classification using machine learning

A single-page write-up of a 2024 high school internship at the
**J. Craig Venter Institute (JCVI)**: training a machine learning model to find and
count diatoms in IFCB microscope images, as part of the lab's algal bloom monitoring.

**Live site:** https://sturben.github.io/hunter-internship-website/

## What's here

| Section | Contents |
| --- | --- |
| **Overview** | Abstract, plus a frontmatter table: author, institution, year, role, tools |
| **Background** | What diatoms are, and why cell count is the measurement that matters |
| **Method** | The IFCB instrument, the dataset table, and how the detector was annotated and trained |
| **Results** | Version 1 vs version 2, why the lower score is the better model, limitations, data availability |
| **Figures** | IFCB captures and Roboflow annotation screens |
| **Acknowledgements** | Vivian (Lin) Hou, and a note on where I am headed |

The trained model and its annotated dataset are public:
[centric-diatom-counting on Roboflow Universe](https://universe.roboflow.com/allen-lab-mzqbb/centric-diatom-counting/dataset/2).

## Running it locally

There is no build step — it's one static HTML file with inlined CSS and JS.

```bash
git clone https://github.com/sturben/hunter-internship-website.git
cd hunter-internship-website
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` directly in a browser also
works; a server is only needed so relative image paths behave exactly as they do
when deployed.

## Structure

```
index.html          the whole site — markup, styles, and scripts
images/
  ocean-hero.jpg            header background (phytoplankton, NOAA via Unsplash)
  diatoms.jpg               diatom microscopy, used in the project section
  jcvi-campus.jpg           the institute
  ifcb-diatom.jpg           a centric diatom chain as captured by the IFCB
  roboflow-dataset.jpg      the annotated dataset
  roboflow-annotating.jpg   annotating a chain cell by cell
  model-v1.jpg              Version 1 inference: no predictions
  model-v2.jpg              Version 2 inference: cells detected
```

## Adding content

To add a figure, drop the file in `images/` and copy an existing `<figure>` from the
`#figures` section of `index.html` (or from `.pair`, the two-up comparison grid),
updating the `src`, `width`, `height`, `alt`, `data-zoom` and `data-caption`. The
`width`/`height` attributes matter: without them a lazy-loaded image reserves no
layout space.

To add a section, add the `<section id="…">` and a matching entry in the `.toc`
list — the contents rail, its numbering and the scroll-spy highlighting all derive
from that list.

Colors, spacing, and type are CSS custom properties on `:root` at the top of the
`<style>` block, so the whole thing can be retuned in one place.

## Design notes

Laid out as documentation rather than as a marketing page: a sticky numbered contents
rail beside a 44rem text column, left-aligned throughout, with headings at a reading
scale. One typeface, set in the system UI stack so it renders as SF Pro on Apple
hardware and Inter elsewhere, plus a monospace stack reserved for data and technical
values. White page with `#f7f7f8` for sunk surfaces, a black full-bleed cover, and a
single link blue. Separation comes from whitespace and hairline rules rather than
boxes.

The project's figures sit in key/value tables rather than a stat band or a chart —
they are reference data to look up, not a headline, and standalone numbers do not
need axes.

## Credits

Header photograph by [NOAA](https://unsplash.com/@noaa) on
[Unsplash](https://unsplash.com/). The microscopy captures and Roboflow screenshots are
from the internship project.

## License

See [LICENSE](LICENSE).
