# Open Source & Software Repository

A formal, institutional reference portal presenting **28 software tools** organized into **6 non-overlapping categories**, built with **HTML5 and CSS3** plus a minimal inline script strictly for live search filtering.

## Project Files

- `Open.html` — Complete directory markup, "What is Open Source?" and "Why Do We Use Open Source Software?" sections, inline SVG favicon, SDCC emblem SVG, 28 software cards, 28 pure-CSS `:target` description modals, `<datalist>` suggestions, and a lightweight search filter script.
- `open.css` — Formal stylesheet using a muted official navy/slate palette, sticky navbar with centered search bar, 3-column left-to-right card grid, aligned Windows storage spec columns, and responsive breakpoints.
- `README.md` — Documentation for running locally in VS Code and publishing to GitHub.

## Key Features

- **Formal Official Styling:** Navy (`#162b4d`), muted slate (`#334155` / `#475569`), and neutral off-white (`#f4f6f8`) palette with no bright neon colors.
- **Navigation Bar:** `Open Source & Software Repository` branding on the left corner, centered search bar with `Search` button and autocomplete suggestions, and quick section links on the right.
- **Introductory Sections:** Includes **What is Open Source?** and **Why Do We Use Open Source Software?** (6 points arranged in a left-to-right 3×2 grid).
- **Working Search Filter:** Typing in the search bar or clicking **Search** filters tools live by name, category, license, or description, displays the match count with a **Clear Search** button, hides empty categories, and shows a friendly empty state if nothing matches.
- **Paid Software → Open-Source Alternatives:** Each tool card carries a hidden `data-alternatives` list of the paid/proprietary products it replaces (for example Photoshop → GIMP, Microsoft Office → LibreOffice, MATLAB → Scilab, Altium Designer → KiCad, EndNote → Zotero). Searching any of those paid names returns the matching open-source alternatives with a "Showing N open-source alternatives for …" message, and the **Search Paid Software, Find Open-Source Alternatives** panel offers clickable shortcut chips for popular matches.
- **Pure-CSS Description Modals:** Each card's **Description** button opens a pure-CSS `:target` modal dialog with backdrop dismiss.
- **Declaration:** A closing declaration notes that all software details, logos, download links, and video tutorial links were compiled from the respective official portals and publicly available sources for educational and reference purposes only, and that all trademarks belong to their respective owners.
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

- **Live Search Filtering:** A small inline `<script>` inside `Open.html` was added specifically so the navbar search bar filters and displays matching tools live (supporting `?q=...` URLs and `Escape` to clear). All layout, styling, and description modals remain pure HTML & CSS.
- **Zotero Video Link:** Both **KiCad** and **Zotero** currently use `https://youtu.be/A1czTNH6ro8?si=V2ryaHStrJRgTYBH` as supplied. Update the Zotero `href` in both its card and `#modal-zotero` when a separate tutorial link is available.
- **Windows Storage Sizes:** Estimates reflect typical installed disk footprints on Windows 10/11 laptops and may vary with optional packages or environments.
- **Foxit PDF Reader:** Included in the directory as requested; noted accurately as proprietary freeware rather than OSI-approved open source.
