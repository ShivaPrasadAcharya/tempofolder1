# tempofolder1

Extract the ZIP into the repository root and commit its contents to main, including .github/workflows/pages.yml. In Settings → Pages, select GitHub Actions.

Create one top-level folder per collection. For example, commit a file at आदेशहरू/order.pdf. On GitHub, Add file → Create new file also lets you type आदेशहरू/.gitkeep to create a folder before uploading documents. Folders named assets, scripts and _site are reserved. Hidden folders and files are skipped.

Every push to main rebuilds the catalogue. Choose a folder in the sticky selector. Its files and nested files appear together. Add files and See files target that folder on GitHub. Open Copy repository link and use the copy icon for the repository or a specific folder. Click the template clock to open the catalogue.

For local preview, run python scripts/build-index.py and open index.html.

