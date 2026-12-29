# Open Source Software Directory

A formal, institutional reference portal presenting **28 software tools** organized into **6 non-overlapping categories**, built strictly with **HTML5 and CSS3** (zero JavaScript).

## Project Files

- `Open.html` — Complete directory markup, inline SVG favicon, SDCC emblem SVG, 28 software cards, and 28 pure-CSS `:target` description modals.
- `open.css` — Formal stylesheet using a muted official navy/slate palette, sticky navbar with centered search bar, 3-column left-to-right card grid, aligned Windows storage spec columns, and responsive breakpoints.
- `README.md` — Documentation for running locally in VS Code and publishing to GitHub.

## Key Features

- **Formal Official Styling:** Navy (`#162b4d`), muted slate (`#334155` / `#475569`), and neutral off-white (`#f4f6f8`) palette with no bright neon colors.
- **Navigation Bar:** `Open Source` title on the left corner, centered search bar with `Search` button, and quick section links on the right.
- **Pure HTML & CSS Only:** Zero `<script>` tags and zero inline JavaScript handlers. Each card's **Description** button opens a pure-CSS `:target` modal dialog with backdrop dismiss.
- **Deduplicated Categories:** Each category appears once with a concise description. The separate Software Repository section has been removed and all items are organized directly inside their matching categories under **Examples of Open Source**.
- **Fritzing Removed:** Zero references to Fritzing anywhere in the project.
- **3-Column Left-to-Right Layout:** Cards are arranged 3 per row with uniform logo boxes, left-to-right Windows specification columns (`Platform`, `Win Storage`, `License`), and 3 action buttons (`Description`, `Videos`, `Download`).

## Running in VS Code

1. Open the folder `open-source-portal` in VS Code.
2. Open `Open.html` directly in your browser, or install the **Live Server** extension and click **Go Live**.

## Pushing to GitHub

```bash
git init
git add Open.html open.css README.md
git commit -m "Add formal HTML/CSS Open Source Software Directory"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

> **Note for GitHub Pages:** GitHub Pages serves `index.html` by default. If you publish on GitHub Pages, you can either access `/Open.html` directly or copy/rename `Open.html` to `index.html`.

## Important Notes

- **Live Search Filtering:** Because this project strictly uses HTML and CSS only (no JavaScript), the centered navbar search bar provides the complete form UI and submits to `#catalog`. Real-time filtering across cards requires JavaScript if desired later.
- **Zotero Video Link:** Both **KiCad** and **Zotero** currently use `https://youtu.be/A1czTNH6ro8?si=V2ryaHStrJRgTYBH` as supplied. Update the Zotero `href` in both its card and `#modal-zotero` when a separate tutorial link is available.
- **Windows Storage Sizes:** Estimates reflect typical installed disk footprints on Windows 10/11 laptops and may vary with optional packages or environments.
- **Foxit PDF Reader:** Included in the directory as requested; noted accurately as proprietary freeware rather than OSI-approved open source.
