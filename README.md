# GitHub Pages Deployment Test

This repo is a minimal static site meant to validate GitHub Pages deployments via GitHub Actions.

## How to use

1. Create an empty GitHub repo and push this folder to it (default branch `main` or `master`).
2. In the GitHub repo UI, go to `Settings` → `Pages` → `Build and deployment` and set `Source` to `GitHub Actions`.
3. Push a commit to `main`/`master` (or run the workflow from the `Actions` tab).
4. After the workflow completes, open the deployed URL shown in the job summary.

## What deploys

- `site/index.html` and `site/.nojekyll`.
- The workflow is in `.github/workflows/pages.yml`.
