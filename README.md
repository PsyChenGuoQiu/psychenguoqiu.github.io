# Chen Guoqiu Academic Homepage

This folder is the deployable GitHub Pages source. Its contents should be the root of the homepage repository.

If you upload or push to GitHub Pages, use the contents of this folder, not the parent workspace.

## Preview

Open `index.html` directly in a browser.

## Update Workflow

From the parent workspace:

```bash
cd data
git status
git add .
git commit -m "Update academic homepage"
git push
```

This folder has been initialized as a Git repository. If it has not been connected to the homepage repository yet, add the remote first:

```bash
cd data
git remote add origin <your-homepage-repository-url>
```

`.nojekyll` is included in this folder so GitHub Pages will not process the site with Jekyll.
