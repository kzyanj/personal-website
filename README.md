# Kensley Zhou — Personal Portfolio (Quarto)

A clean Quarto website for data science, financial risk, portfolio analytics, and applied statistics positioning.

## Folder Structure

```text
portfolio_fixed/
├── _quarto.yml
├── custom.scss
├── index.qmd
├── about.qmd
├── projects.qmd
├── resume.qmd
├── projects/
│   ├── methane.qmd
│   └── portfolio-risk.qmd
├── assets/
│   ├── img/
│   │   └── .gitkeep
│   └── .gitkeep
└── docs/                  # generated after quarto render
```

## Preview locally

```bash
cd portfolio_fixed
quarto preview
```

## Render

```bash
quarto render
```

The rendered website will be written to `docs/`.

## Publish to GitHub Pages

1. Create a GitHub repository.
2. Push this folder to GitHub.
3. In GitHub, go to **Settings → Pages**.
4. Choose **Deploy from a branch**.
5. Select branch `main` and folder `/docs`.

## Remaining edits before publishing

- Replace the LinkedIn placeholder in `_quarto.yml` and `about.qmd`.
- Replace the email placeholder in `about.qmd`.
- Add `assets/resume.pdf` or remove the resume download buttons.
- Add an optional headshot at `assets/img/headshot.jpg`.
- Replace project GitHub links once the repositories exist.
- Add actual plots and metric values to the project pages before presenting them as completed work.
