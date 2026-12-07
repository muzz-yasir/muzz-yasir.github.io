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

## Old-laptop recovery artifacts

These are redundant backups from the Pages repair; they are **not** needed on the new laptop because their functional contents are already on `main`.

- `stash@{0}` in this repository's local Git metadata contains the former `postmortem` working tree (the merged Pages changes plus `.DS_Store`). It does not travel with a clone.
- `/private/tmp/muzz-theme-before-main-switch` is a local copy of the theme that is now committed at `themes/no-style-please/`.

There is no non-versioned source that needs to be copied. If you want an extra safety net before retiring the old laptop, keep this repository folder until you have successfully cloned `main` and run `zola serve` on the new machine.
