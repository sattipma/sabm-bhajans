# SABM Bhajans — Modular Netlify Site

All 60 bhajans have been separated into individual HTML files so you can edit or add songs without touching `index.html`.

## Folder Structure

```
sabm-bhajans/
├── index.html            # Main template, styles, search/navigation, and dynamic loader
├── README.md             # This guide
└── bhajans/
    ├── list.json         # Manifest of all bhajan filenames loaded by index.html
    ├── _template.html    # Copy-paste template for adding a new bhajan
    ├── aadi-sesha-anantha-shayana.html
    ├── aashutosh-shashaank-shekhar.html
    └── ... (60 bhajan HTML files)
```

## How to Edit an Existing Bhajan

1. Open the corresponding file inside `bhajans/` (for example, `bhajans/gajavadana.html`).
2. Edit the English, Hindi (`<td class="deva">`), or Telugu (`<td class="telugu">`) lyrics.
3. Save and redeploy to Netlify. You do **not** need to touch `index.html`.

## How to Add a New Bhajan

1. Copy `bhajans/_template.html` and rename it (use lowercase letters and hyphens, e.g., `bhajans/om-namah-shivaya.html`).
2. Update the attributes on `<section class="bhajan-card">`:
   - `data-title`: Lowercase English title (used for search and sorting).
   - `data-title-hi`: Hindi / Devanagari title (used by the sidebar `A / अ / అ` toggle).
   - `data-title-te`: Telugu title (used by the sidebar `A / अ / అ` toggle).
   - `data-deity`: One of `ganesha`, `devi`, `shiva`, `murugan`, `ayyappa`, `rama`, `krishna`, `vishnu`, `hanuman`, `sai baba`.
   - `data-singer`: Singer name (optional).
3. Update the title inside `<div class="bhajan-title">` and paste the English, Devanagari, and Telugu lyrics into the three `<td>` cells.
4. Add the new filename to `bhajans/list.json` (remember to keep valid JSON commas):
   ```json
   "om-namah-shivaya.html",
   ```
5. Save and deploy to Netlify. Numbering, alphabetical sorting, deity grouping, search, night mode, and multilingual titles update automatically.

## How to Remove a Bhajan

1. Remove its filename from `bhajans/list.json`.
2. Optionally delete the `.html` file from `bhajans/`.

## Testing Locally

Because browsers block `fetch()` requests when opening `index.html` directly via `file://`, run a lightweight local server from inside the `sabm-bhajans` folder:

- **Python**: `python3 -m http.server 8000` → open `http://localhost:8000`
- **Node**: `npx serve .`
- **VS Code**: Use the **Live Server** extension

## Deploying to Netlify

- **Drag & Drop**: Unzip `sabm-bhajans.zip` and drag the `sabm-bhajans` folder into Netlify Drop / your site's Deploys tab.
- **Git**: Commit `index.html` and the `bhajans/` folder to your repository connected to Netlify (no build step required; publish directory is `.`).
