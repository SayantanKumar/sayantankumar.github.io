# Sayantan Kumar

Personal academic website for [Sayantan Kumar](https://github.com/SayantanKumar). The intended address is [sayantankumar.github.io](https://sayantankumar.github.io/).

Open `index.html` to preview the page. The profile photo loads directly from GitHub. If the image cannot load, the page shows the initials SK. The rest of the layout, font and CV work offline.

## Publish with GitHub Pages

1. Sign in as **SayantanKumar** and [open the prefilled new repository form](https://github.com/new?owner=SayantanKumar&name=sayantankumar.github.io&visibility=public&description=Personal+academic+website). Review the visibility and create the repository. If it already exists, inspect its contents before making changes.
2. Upload `index.html`, the entire `assets` folder, `NOTICE.txt` and this README to the root of `main` and commit the files. Keep the folder structure intact. The archive itself and any local Git metadata stay on your computer.
3. In **Settings → Pages**, select **Deploy from a branch**, choose **main** and **/ (root)**, and save. Check **Visit site** once the deployment finishes.
4. Check the photo, CV download, section links, and paper links on desktop and mobile. GitHub says publication can take up to ten minutes.

If using the separate single-file edition, upload that file as `index.html` instead of the files in step 2. The single-file edition embeds its copy of the PDF, styles, font and credits. Use the multi-file version here for easier future updates.

## Publish with the GitHub CLI

If this folder already contains its Git history, and the remote repository does not yet exist, run the following in this directory. Confirm the active account is **SayantanKumar** before running the last command. That command creates a public repository and uploads the current commit.

```sh
git status
gh auth status
gh repo create SayantanKumar/sayantankumar.github.io --public --source=. --remote=origin --push
```

Then follow step 3 above. GitHub's [Pages setup guide](https://docs.github.com/en/pages/quickstart) and [repository creation guide](https://cli.github.com/manual/gh_repo_create) cover account setup and publishing.

## Make changes

- **Biography and news** live at the top of `index.html`. The main sections use short IDs so the navigation can link to them.
- **Papers** are grouped under the headings Journal articles, Conference papers, and Under review. Copy an entry to add a paper, give it a unique ID, and update its label, title, author list, venue, status and links. Keep existing IDs intact so links from the biography and news continue to work.
- **Photo** follows the public GitHub avatar. To use a local image, put a square portrait in `assets` and change the image source in the profile header to its relative path.
- **CV** is a public copy. To update it, replace `assets/Sayantan-Kumar-CV.pdf` with the new public PDF, keeping the filename unchanged.
- **Appearance** is controlled by `assets/site.css`. No package installation, build step or tracking service is required.

## Credits

The layout follows [Sanjay Ghosh’s website](https://sanjay-ghosh.github.io/) and [Plain-Academic](https://github.com/mavroudisv/plain-academic) by Vasilios Mavroudis. See [NOTICE.txt](NOTICE.txt) and the [Oswald font license](assets/OFL.txt).
