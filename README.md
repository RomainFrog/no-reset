# No Reset — Project Page

Static GitHub Pages site for **No Reset: Evaluating and Training Persistent Agents on Task Sequences**.

## Structure

- `index.html` — self-contained project page (hero, headline findings, Seq-RL overview & results table, two-repo reproduction cards, copyable BibTeX, click-to-zoom figures)
- `styles.css` — lightweight responsive stylesheet matching the paper's color language (no build step)
- `assets/` — web-optimized PNG figures exported from `~/papers/Sequential-Paper`

## Publishing to GitHub Pages

1. Create a public repo (e.g., `RomainFrog/no-reset`).
2. Push this directory to `main`:
   ```bash
   cd ~/papers/no-reset-site
   git init -b main
   git add .
   git commit -m "Initial No Reset project page"
   git remote add origin git@github.com:RomainFrog/no-reset.git
   git push -u origin main
   ```
3. In GitHub repo **Settings → Pages**, set Source to **Deploy from a branch** (`main` / `/ (root)`).
4. Once live at `https://romainfrog.github.io/no-reset/`, update:
   - the `arXiv` button and BibTeX `eprint` in `index.html` once the arXiv ID is assigned,
   - `\metadata[Project page]{\url{https://romainfrog.github.io/no-reset/}}` in `~/papers/Sequential-Paper/paper.tex`.
