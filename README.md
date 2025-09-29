# Blinkit Power BI Dashboard

A Power BI dashboard for analyzing Blinkit grocery data. This repository contains the Power BI report file, sample dataset, and a preview image.

![Dashboard Preview](images/dashboard.png)

## Repository Contents
- `blinkit-dashboard.pbix` — Power BI Desktop report
- `BlinkIT Grocery Data.xlsx` — Sample dataset used by the report
- `images/dashboard.png` — Dashboard preview image

## Prerequisites
- Windows 10/11
- Power BI Desktop (March 2023 or newer recommended)
- Git 2.13+ and Git LFS (Large File Storage)

## Quick Start
1. Install Git LFS (required to fetch large binary files):
   - Windows: Download from https://git-lfs.com/ and run `git lfs install` once after installation.

2. Clone the repository (replace <your-repo-url> with your repo):
   ```bash
   git clone <your-repo-url>
   cd PowerBI-Blinkit-Dashboard
   ```

3. Open the report:
   - Double-click `blinkit-dashboard.pbix` to open in Power BI Desktop.

4. Fix the dataset path if prompted:
   - If Power BI asks to locate the data source, browse to `BlinkIT Grocery Data.xlsx` in the repository root and confirm.
   - Then select Refresh to load the data.

## Notes on Data Source
- The PBIX is configured to read the included Excel file `BlinkIT Grocery Data.xlsx`.
- If you move files or change folder names, you may need to re-point the Excel source in Power Query (Home > Transform data > Data source settings > Change Source...).

## Publishing to Power BI Service
- Open `blinkit-dashboard.pbix` in Power BI Desktop and select Publish.
- If using Power BI Service with on-prem files, ensure appropriate data refresh settings and gateways are configured. For Import mode (default with Excel), no gateway is needed after publish.

## Recommended Git Settings (Large Files)
Power BI `.pbix`, Excel `.xlsx`, and images can exceed GitHub's normal file size limits. Use Git LFS to store these binaries efficiently.

We include a `.gitattributes` configuration to track common binary types. If you fork or create a new repo, run:
```bash
git lfs install
# (If .gitattributes is missing, track the formats below)
# git lfs track "*.pbix" "*.xlsx" "*.png"
# git add .gitattributes
```

When committing:
```bash
git add .
git commit -m "Add Blinkit Power BI dashboard"
git push origin main
```

## Project Structure
```
PowerBI-Blinkit-Dashboard/
├─ blinkit-dashboard.pbix
├─ BlinkIT Grocery Data.xlsx
└─ images/
   └─ dashboard.png
```

## Contributing
- Use feature branches for changes.
- Do not rewrite history on the default branch.
- Keep large binaries in LFS and avoid committing temporary or cache files.

## License
This project is licensed under the MIT License. See the `LICENSE` file for details.

## Troubleshooting
- PBIX won’t open or is missing: Ensure Git LFS is installed before cloning or run `git lfs pull` inside the repo to fetch LFS objects.
- Data source not found: Repoint the Excel path in Power BI Desktop > Transform data > Data source settings.
- File too large error on push: Confirm that `.pbix` and `.xlsx` are tracked by Git LFS and recommit if necessary.
