# Personal portfolio

A responsive, single-page portfolio starter made with plain HTML, CSS, and JavaScript. No build step or package installation is required.

## Run locally

Open `index.html` in a browser, or open this folder in VS Code and use its Live Preview/Live Server extension.

## Make it yours

Replace the sample name, city, project descriptions, and `hello@example.com` address in `index.html`. The project artwork is CSS-only and can be adapted in `styles.css`.

## Collaborative Git workflow

Features are developed on short-lived branches and merged into `main`:

1. Create a branch for one feature, such as `feature/project-filters`.
2. Make and test the change, then commit it with a focused message.
3. Merge the feature branch into `main` (or open a pull request on GitHub).
4. Repeat for the next feature and push the merged `main` branch.

Example:

```sh
git switch -c feature/project-filters
git add .
git commit -m "Add project category filters"
git switch main
git merge --no-ff feature/project-filters
git push origin main
```

The sample projects and contact details are placeholders; the contact form reports validation in the browser and does not send data to a server.