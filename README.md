# Anita Khanal RStudio Portfolio Website

This is a ready-to-use Quarto portfolio website for RStudio.

## How to open in RStudio

1. Unzip this folder.
2. Open RStudio.
3. Go to File → New Project → Existing Directory.
4. Select this folder.
5. Open `index.qmd`.
6. Click Render.

## Preview the website

Use the Terminal tab, not the Console:

```bash
quarto preview
```

## Publish on GitHub Pages

This project already uses:

```yaml
output-dir: docs
```

After editing, run:

```bash
quarto render
git add .
git commit -m "Update portfolio"
git push
```

Then set GitHub Pages to publish from:

Branch: `main`  
Folder: `/docs`
