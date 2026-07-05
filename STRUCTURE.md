# Repository Structure

```
poultry-behavior-datasets/
│
├── README.md                        # Main catalogue page (renders on GitHub)
├── CONTRIBUTING.md                  # Contribution guide
│
├── data/
│   ├── abnormal_datasets.tsv        # Machine-readable: abnormal behavior datasets
│   └── general_datasets.tsv         # Machine-readable: general behavior datasets
│
├── docs/
│   └── index.html                   # GitHub Pages website (interactive table)
│
└── .github/
    └── ISSUE_TEMPLATE/
        └── add_dataset.md           # Template for submitting a new dataset via issue
```

## Setup: Enable GitHub Pages

After pushing this repo to GitHub:

1. Go to **Settings → Pages**
2. Set Source to **Deploy from branch**
3. Select branch: `main`, folder: `/docs`
4. Save — your site will be live at `https://YOUR_USERNAME.github.io/poultry-behavior-datasets/`

## Updating the Catalogue

The website reads data directly from the inline JavaScript arrays in `docs/index.html`.  
The TSV files in `data/` are the source of truth for machine-readable access and PRs.

**When adding a new dataset:**
1. Add a row to the appropriate TSV file (`data/abnormal_datasets.tsv` or `data/general_datasets.tsv`)
2. Add the corresponding entry to the JavaScript array in `docs/index.html`
3. Update the stat numbers in the `<div class="stat-bar">` section
4. Commit and push — GitHub Pages auto-deploys
