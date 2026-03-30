# Learn2Fold GitHub Pages Starter

This directory now contains a static project homepage scaffold inspired by academic project pages such as ElastoGen. It is designed to work on GitHub Pages without any build step.

## Files

- `index.html`: page structure
- `styles.css`: all styling
- `script.js`: section reveal animation
- `assets/*.svg`: placeholder visuals you can replace with your own figures

## Publish options

You do **not** need to create a new GitHub personal account called `Learn2Fold`.

Recommended options:

1. Use your existing GitHub account and create a repository named `Learn2Fold`.
   Site URL: `https://<your-username>.github.io/Learn2Fold/`
2. Create a GitHub organization named `Learn2Fold` and publish from a repository named `Learn2Fold.github.io`.
   Site URL: `https://learn2fold.github.io/`

Use option 1 if this is the fastest path.
Use option 2 if you want the project to have its own identity without tying it to one person's account.

Creating a separate personal account named `Learn2Fold` is usually the least attractive option because it adds separate login, permissions, ownership, and 2FA overhead.

## Deploy

If this folder is not already a Git repository:

```bash
git init
git add .
git commit -m "Add Learn2Fold GitHub Pages homepage"
```

Then create the remote repository on GitHub and push:

```bash
git branch -M main
git remote add origin git@github.com:<your-username-or-org>/Learn2Fold.git
git push -u origin main
```

Finally:

1. Open the repository on GitHub
2. Go to `Settings -> Pages`
3. Set `Build and deployment` to `Deploy from a branch`
4. Select branch `main` and folder `/ (root)`
5. Save and wait for the site to publish

## What to replace next

- Hero subtitle
- Author list and affiliations
- Project abstract
- Paper, arXiv, code, dataset, and demo links
- Placeholder SVG figures in `assets/`
- BibTeX block
