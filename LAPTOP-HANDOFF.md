# Laptop handoff

This repository is self-contained and can be resumed from Git alone.

## On the new laptop

```bash
git clone git@github.com:muzz-yasir/muzz-yasir.github.io.git
cd muzz-yasir.github.io
zola serve
```

Open `http://127.0.0.1:1111/` while editing.  Before publishing, run:

```bash
zola build
git add content static config.toml
git commit -m "Describe the update"
git push origin main
```

Pushing to `main` automatically deploys <https://muzz-yasir.github.io/> through GitHub Actions.

## What is intentionally not versioned

- `dist/`, `_site/`, and `.jekyll-cache/` are generated preview/build folders. They can be recreated with `zola serve` or `zola build`.
- macOS `.DS_Store` files are machine-specific and intentionally ignored.

No source files, theme files, or deployment configuration need to be copied manually. The Zola theme is vendored under `themes/no-style-please/`, so cloning this repository is sufficient.
