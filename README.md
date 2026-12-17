<p align="center">
<img src="files/logos/chameleon-logo.png" alt="CHAMELEON" width="220"/>
</p>

Website for events related to *C*omputational and mat*H*em*A*tical *ME*thods in machine *LE*arning, *O*ptimization and i*N*ference (**CHAMELEON**).

**Website:** https://andreasmang.github.io/chameleonline/

## Editing the site

The site is built with Jekyll and deployed to GitHub Pages on every push to `main`.

| What | Where |
|------|-------|
| Summer school 2027 facts (dates, location, status line) | `_data/summerschool2027.yml` |
| Summer school 2025 content (topics, schedule, speakers, posters, participants, reading list) | `_data/summerschool2025.yml` |
| Home page (including the 2027 text) | `index.html` |
| Summer school 2025 page | `pages/2025-SUMMERSCHOOL.html` |
| Page template (header, navigation, footer) | `_layouts/default.html` |
| NSF support (bottom of both pages) | `_includes/support.html` |
| Additional support for one summer school | `additional_support` in its `_data/summerschool20XX.yml` |
| Styles | `assets/css/site.css` |
| Images and logos (2025 logo: `files/logos/chameleonline-2025.svg`) | `files/` |
