# CloudDemo

A small, presentational website built with only HTML and CSS. GitHub Actions runs five CI checks and deploys the site to GitHub Pages, then checks that the published page and stylesheet respond successfully.

## Files

- `index.html` — page structure and content
- `style.css` — visual styling and responsive layout
- `.github/workflows/ci.yml` — five static checks for pushes and pull requests to `main`
- `.github/workflows/cd.yml` — deployment and post-deployment checks for pushes to `main`

## Run locally

Open `index.html` in a browser. No packages, build step, or server are required.

## Publish with GitHub Pages

1. Create a GitHub repository and add the contents of this folder to its root.
2. Set the repository's default branch to `main` and push the files.
3. In **Settings → Pages**, set the build and deployment source to **GitHub Actions**.
4. The CD workflow deploys automatically on each push to `main`. Open the workflow run to see the site URL and the five deployment checks.

The CI workflow runs on pushes and pull requests targeting `main`. GitHub Pages deployment requires Pages to be enabled for the repository and Actions to have the permissions requested by the workflow.
