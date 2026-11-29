# XC_Help_Hub
XC help for athletes

## Sharing the site

The shareable site is `index.html`. It is a static page and needs no build step.

GitHub Pages deployment is provided through `.github/workflows/pages.yml`, but it
uses `workflow_dispatch` only. It does not publish automatically when changes are
pushed. After pushing this branch and merging it as you choose, enable GitHub Pages
for this repository using **Settings > Pages > Source: GitHub Actions**, then run
**Actions > Deploy XC Hub to GitHub Pages > Run workflow**.
