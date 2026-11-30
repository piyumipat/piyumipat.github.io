# Portfolio site

Source for an AI and automation portfolio built with GitHub Pages and Jekyll. The dark visual design draws on artwork in the sibling `avatar/` project.

The purpose, content approach, and visual direction are recorded in [docs/CONCEPT.md](docs/CONCEPT.md).

- `index.md` is the home page.
- `projects/` contains short project pages.
- `articles/` lists published writing.
- `_posts/` contains articles included in the site build.
- `_drafts/` holds articles still being edited; Jekyll does not publish them by default.
- `_layouts/`, `assets/css/`, and `assets/images/` contain the shared page design and a copy of the banner.
- `assets/images/cutouts/lumi/` holds website copies of reusable Lumi cutouts sourced from the sibling `avatar/assets/cutouts/lumi/` folder.
- `docs/` holds the portfolio plan, figure style guide, and Mermaid sources for article diagrams; it is excluded from the built site.

## Preview locally

From this repository, run:

```sh
podman run --rm -it \
  --volume "$PWD:/srv/jekyll" \
  --publish 127.0.0.1:4000:4000 \
  docker.io/jekyll/jekyll:pages \
  jekyll serve --host 0.0.0.0 --force_polling
```

Open `http://127.0.0.1:4000/` in a browser. Press `Ctrl+C` to stop the preview. The first run may download the container image. Add `--drafts` to the last line when you want to preview article drafts; drafts are excluded from the normal site build.

When an article is ready, move it to `_posts/YYYY-MM-DD-title.md` and link it from the site. The draft's permalink can keep its URL independent of the publication date.

GitHub Pages can publish this repository from `main` at the repository root after its publishing source is configured.
