# Personal portfolio

A responsive, single-page portfolio starter made with plain HTML, CSS, and JavaScript. No build step or package installation is required.

## Run locally

Open `index.html` in a browser, or open this folder in VS Code and use its Live Preview/Live Server extension.

## Make it yours

Replace the sample name, city, project descriptions, and `hello@example.com` address in `index.html`. The project artwork is CSS-only and can be adapted in `styles.css`.

## Collaborative Git workflow

This project demonstrates two separate feature branches, both merged into `main`:

```sh
git switch main
git pull origin main

git switch -c feature-about
# Update the About Me content in index.html.
git add index.html
git commit -m "Add About Me section"
git push -u origin feature-about

git switch main
git switch -c feature-skills
# Add the Skills section in index.html.
git add index.html styles.css README.md
git commit -m "Add Skills section"
git push -u origin feature-skills

git switch main
git merge --no-ff feature-about -m "Merge About Me feature"
git push origin main
git merge --no-ff feature-skills -m "Merge Skills feature"
git push origin main
git log --oneline --graph --all
```

The history and remote branches provide the record of each feature and its integration.

The sample projects and contact details are placeholders; the contact form reports validation in the browser and does not send data to a server.