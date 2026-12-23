# BMW-MODELS-2026

Identify a BMW by its bodywork, then compare the exact chassis, drivetrain and performance figures behind the badge.

![48 Models](https://img.shields.io/badge/48-Models-102a39)
![Static HTML](https://img.shields.io/badge/Static_HTML-Zero_Build-125c80)
![Vercel Ready](https://img.shields.io/badge/Vercel-Ready-102a39)
[![MIT and CC BY 4.0](https://img.shields.io/badge/MIT-CC_BY_4.0-125c80)](LICENSE)

**Created by Bhavyesh Dineshbhai Patel** · [GitHub repository](https://github.com/PBhavyesh048/BMW-MODELS-2026)

A badge can span several bodies, generations and transmissions. This reference connects visual clues to a specific version and keeps the evidence beside each set of figures.

## Contents

[Coverage](#coverage) · [Repository structure](#repository-structure) · [Main reference](#main-reference) · [Companions and downloads](#companions-and-downloads) · [Data quality](#data-quality) · [Run locally](#run-locally) · [GitHub and Vercel](#github-and-vercel) · [Disclaimer and attribution](#disclaimer-and-attribution) · [License](#license)

## Coverage

The 48 entries span the 1978 M1 E26, the Neue Klasse iX3 and a scheduled March 2027 iX4 launch. The count includes prototypes and unconfirmed labels.

| Family | Entry numbers | Count |
| --- | --- | ---: |
| Classic and Z roadsters/coupés | 15–23 | 9 |
| 4 Series, 8 Series and XM | 1–6 | 6 |
| Electric and hybrid i/iX | 7–14 | 8 |
| M2, M3 and M4 | 24–35 | 12 |
| M5, M6 and M8 | 36–48 | 13 |
| **Total** | **1–48** | **48** |

## Repository structure

```text
BMW-MODELS-2026/
├── index.html                     Main specifications
├── 404.html                       Missing-page recovery
├── favicon.svg                    Monochrome site icon
├── vercel.json                    Clean URLs, headers and caching
├── robots.txt                     Crawler access
├── sitemap.xml                    Populate after domain assignment
├── .gitignore                     Local files excluded from Git
├── LICENSE                        Code and content terms
├── README.md                      Reference and release guide
├── pages/                         Companion views
│   ├── visual-guide.html
│   └── researched-specs.html
├── docs/                          Family and identification notes
│   └── VISUAL-IDENTIFICATION.md
└── downloads/                     Original workbooks and PDFs
    ├── BMW-MODELS.xlsx
    ├── BMW-MODELS.pdf
    ├── BMW-MODEL-INFO.xlsx
    ├── BMW-MODEL-INFO.pdf
    ├── BMW-MODELS-RESEARCHED.xlsx
    └── BMW-MODELS-RESEARCHED.pdf
```

## Main reference

**BMW MODELS** is the primary edition, updated 30 November 2026.

- **Model details** opens one entry. Use the selector or adjacent buttons. A fragment such as `#model-23` links directly to the M1.
- **Compare all 48** opens the full table at `#comparison`. Scroll horizontally for additional fields. Select a model name to return to its details.

| Field group | What to check |
| --- | --- |
| Identity and production | Chassis, trim, generation, launch, production span, facelift, division and markets |
| Engine and output | Layout, code, displacement, cylinders, induction, fuel, PS, hp, torque and RPM |
| Transmission and electrification | Gearbox, gear count, driven wheels, hybrid system and electric motors |
| Performance and body | 0–100 km/h, 0–60 mph, 0–200 km/h, top speed, body shape and proportions |
| Evidence | Research notes and links to BMW records, press material and independent tests |

**Power.** Multiply metric PS by 0.98632007 and round to obtain mechanical hp. A separately certified US figure can differ. Hybrid totals describe the combined system.

**Dates.** Retail launch can follow production or unveiling. Check whether the production span covers the body family or the specific derivative.

**Acceleration.** Compare matching endpoints and transmissions. BMW US identifies factory figures. Road tests report measurements. Simulated results are published ProfessCars calculations.

## Companions and downloads

| Edition | HTML | Workbook | PDF | Notes |
| --- | --- | --- | --- | --- |
| Main | [Specs](index.html) | [Excel](downloads/BMW-MODELS.xlsx) | [PDF](downloads/BMW-MODELS.pdf) | Primary edition |
| Visual | [Guide](pages/visual-guide.html) | [Excel](downloads/BMW-MODEL-INFO.xlsx) | [PDF](downloads/BMW-MODEL-INFO.pdf) | [Markdown guide](docs/VISUAL-IDENTIFICATION.md) |
| Researched | [Dataset](pages/researched-specs.html) | [Excel](downloads/BMW-MODELS-RESEARCHED.xlsx) | [PDF](downloads/BMW-MODELS-RESEARCHED.pdf) | Checked 1 December 2026 |

GitHub displays HTML source. Run the site locally to use the interactive views.

**Try a visual search.** Enter `pop-up` in the guide and check the E31's pillarless side windows. Cross-check entry 2 in the main reference. Paint alone cannot establish identity.

**Compare editions.** Search by chassis in the researched dataset, filter the columns and open the model name for details. Check the trim before combining figures across editions.

## Data quality

Original labels remain visible for traceability. These interpretations follow the supplied notes.

| Entry | Reading the label |
| --- | --- |
| 14 · iX4 | March 2027 is a scheduled sales launch. Verify the date before citing it as completed. |
| 20 · Z4 Coupe E83 | The Z4 Coupé uses E86. E83 identifies the first X3. |
| 25 · M2 CS87 | Both specification tables use F87. The main car has a six-speed manual and the alternate has a seven-speed DCT. The visual notes raise G87, a separate generation. |
| 29 · M4 F80 | The figures describe the F82 M4 Coupé. F80 identifies the M3 saloon. |
| 38 · M5 CS99 | G99 M5 Touring is a possible match only. The documented F90 M5 CS is entry 36. |
| 40 and 42 · M5 CSL and M6 CSL | One-off development cars. The M5 had multiple engine stages. The M6 tested active aerodynamics. |
| 46 · M8 CSL | Speculative designation. Test-car reports do not establish production specifications. |
| 47 · M8 CS | No production version is documented in the supplied evidence. Performance remains unverified. |

## Run locally

After publication, clone the repository. If you already extracted the ZIP, open its project folder and run only the last command.

```sh
git clone https://github.com/PBhavyesh048/BMW-MODELS-2026.git
cd BMW-MODELS-2026
python3 -m http.server 8000
```

Open [localhost](http://localhost:8000/). Alternatively run `npx serve .`. Serve the repository root so navigation and downloads resolve. Python's server does not emulate Vercel routing.

## GitHub and Vercel

1. Create an empty public GitHub repository named `BMW-MODELS-2026` under `PBhavyesh048`. Skip generated starter files.
2. **Web upload** — Choose **Add file → Upload files**. Upload the extracted contents with `index.html` at the root. Check that `.gitignore` is included and commit.
3. **Git alternative** — From the extracted project folder, use these commands for the empty repository.

```sh
git init -b main
git add .
git commit -m "Publish the 48-entry BMW reference"
git remote add origin https://github.com/PBhavyesh048/BMW-MODELS-2026.git
git push -u origin main
```

4. In Vercel, choose **Add New → Project** and import the repository. Use the repository root, preset **Other**, an enabled but empty Build Command override and Output Directory `.`. Click **Deploy**.
5. Check both companion pages, all six downloads and a missing path. Vercel serves the root `404.html` for unknown non-API paths. No catch-all rewrite is required.

[Build settings](https://vercel.com/docs/builds/configure-a-build) · [Custom 404 pages](https://vercel.com/docs/routing/custom-404-pages)

**After domain assignment**, populate the empty sitemap. From a local checkout, run this in Bash or Git Bash and paste the permanent HTTPS origin when prompted. Commit both updated files.

```sh
read -r -p "Production HTTPS origin: " origin
python3 - "$origin" <<'PY'
from pathlib import Path
from urllib.parse import urlsplit
import sys
u = urlsplit(sys.argv[1].strip())
if u.scheme != "https" or not u.hostname or u.username or u.path.strip("/") or u.query or u.fragment:
    raise SystemExit("Enter the HTTPS site root only.")
base = "https://" + u.hostname
paths = ["/", "/pages/visual-guide", "/pages/researched-specs"]
rows = "".join(f"  <url><loc>{base}{p}</loc></url>\n" for p in paths)
Path("sitemap.xml").write_text('<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">\n' + rows + '</urlset>\n')
Path("robots.txt").write_text(f"User-agent: *\nAllow: /\nSitemap: {base}/sitemap.xml\n")
PY
```

## Disclaimer and attribution

Independent reference by Bhavyesh Dineshbhai Patel. BMW trademarks belong to BMW AG. BMW AG has no affiliation with or endorsement of this project.

The datasets cite BMW press documentation, BMW Group Classic records and independent automotive road tests. Follow each row's sources for the relevant market, version and measurement method.

## License

[License terms](LICENSE) cover site code and configuration under MIT and original documentation and copyrightable dataset content under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit Bhavyesh Dineshbhai Patel, link the project and license, and identify changes. Third-party materials retain their own terms.
