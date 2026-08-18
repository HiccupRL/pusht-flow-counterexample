# GitHub Pages publication

The site in this directory is self-contained. It uses repository-local CSS, figures, MP4 videos and bounded data snapshots; it does not require a build step, package installation or external JavaScript.

To publish it with GitHub Pages:

1. Commit and push this directory's contents to the repository's default branch.
2. In **Settings → Pages**, select **Deploy from a branch**.
3. Select the default branch and the repository root (`/`), then save.

The public URL will be shown by GitHub after deployment. Opening `docs/index.html` locally is sufficient for offline review.

## Evidence snapshot

- Fixed-state summary and validation: `assets/data/fixed_state_evaluation_summary.json`, `assets/data/fixed_state_validation_report.json`
- Cell-level rows: `assets/data/fixed_state_cells.csv`
- Main Flow, MIP and regression evaluation summaries: `assets/data/flow_evaluation_summary.json`, `assets/data/mip_evaluation_summary.json`, `assets/data/regression_evaluation_summary.json`
- Dataset audit: `assets/data/dataset_audit.json`

## Delivery note

The page is a purpose-built GitHub Pages research note because embedded local videos and repository-native publication were explicit requirements. The portable analytics-report builder was unavailable in this container because no Node-compatible runtime is installed.
