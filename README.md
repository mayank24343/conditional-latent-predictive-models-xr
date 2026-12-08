# BTP Report Website

Interactive, static website companion for **Conditional Latent Predictive Models for XR Rendering**.

## Deploy with GitHub Pages
1. Create a GitHub repository named `YOUR-USERNAME.github.io` (or any repository).
2. Upload the contents of this folder to the repository root.
3. Open **Settings → Pages**. Select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
4. For a user-site repository, the site will be available at `https://YOUR-USERNAME.github.io/`. For a project repository, it will be at `https://YOUR-USERNAME.github.io/REPOSITORY/`.

The site is static: no build step or backend is required. Equations use MathJax from its CDN; Google Fonts are optional and fall back to system fonts.

## Add more photos
Put images in `assets/`, then add them in `index.html` inside the report article, for example:

```html
<figure>
  <img class="report-image" src="assets/my-experiment.png" alt="Description of the experiment" loading="lazy">
  <figcaption>Caption for the figure</figcaption>
</figure>
```

Images in the report can be clicked to enlarge.
