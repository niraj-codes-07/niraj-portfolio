# niraj-portfolio

## Deploy

This portfolio is a static site, so it can be deployed without a build step.

### GitHub Pages

1. Push this repository to GitHub.
2. In the repository settings, open Pages.
3. Set the source to GitHub Actions.
4. Push to `main`; the workflow in `.github/workflows/deploy.yml` will publish the site automatically.

### Local preview

If you want to preview the site locally, run:

```bash
python3 -m http.server 8000
```

Then open `http://127.0.0.1:8000`.