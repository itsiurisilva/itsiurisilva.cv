# Iuri Silva — CV & Portfolio (`itsiurisilva.cv`)

Static single-page Curriculum Vitae and engineering portfolio hosted on GitHub Pages at [https://itsiurisilva.github.io/itsiurisilva.cv/](https://itsiurisilva.github.io/itsiurisilva.cv/).

## Design & Architecture

- **Swiss Index Layout (Palette A — Graphite & Cobalt):** Crisp white ground (`#FFFFFF`), graphite ink (`#0D1117`), and cobalt accent (`#0F4C81`), with automatic OS light/dark detection and a manual 2-state override toggle (`meta[name="color-scheme"]`).
- **A4 Print-to-PDF:** Clicking **Download CV (PDF)** or pressing `Ctrl+P` triggers `@media print` rules that expand technical `<details>` blocks, show all projects, and format a clean A4 layout.
- **SEO & Structured Data:** Includes canonical URL, `robots.txt`, `sitemap.xml`, Open Graph / Twitter preview card (`og-card.png`), vector monogram (`favicon.svg`), and Schema.org JSON-LD (`ProfilePage`, `Person`, and public `SoftwareSourceCode` entries).

## Repository Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Single-file CV page, CSS `@layer` design system, print stylesheet, and JSON-LD |
| `favicon.svg` | Sharp-cornered `IS` monogram icon |
| `og-card.png` | `1200 x 630` Open Graph and Twitter social preview card |
| `robots.txt` | Crawler rules referencing `sitemap.xml` |
| `sitemap.xml` | Sitemap pointing to the GitHub Pages canonical URL |
| `preview.bat` | Launches a local Python HTTP server on `http://127.0.0.1:8095/` |

## Local Preview

Run directly from the repository root on Windows:

```powershell
.\preview.bat
```
