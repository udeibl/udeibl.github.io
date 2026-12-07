# deibl.de (`udeibl/udeibl.github.io`) — Projektgedächtnis

## Ist-Stand
- **Zweck:** Öffentliche Homepage & zentraler Android-Tester-Hub unter `https://deibl.de` (GitHub Pages, `CNAME = deibl.de`, `.nojekyll`).
- **Datenquelle:** `apps.json` (`updatedAt` + `apps[]` mit `id`, `name`, `category`, `status`, `version`, `icon`, `summary`, `highlights`, `whatsNew`, `optInUrl`, `storeUrl`).
- **Assets & Seiten:** `index.html`, `style.css`, App-Icons unter `assets/` (`icon-<app>.png`/`.svg`), Admin-Helfer `copy.html` zum einfachen Kopieren von Tester-Anfragen für die Play-Console-E-Mail-Liste.

## Automatisierung
- **Workflow:** `.github/workflows/update-app.yml` (`workflow_dispatch` & `repository_dispatch` Typ `app-released`) aktualisiert `apps.json` automatisch anhand von `app_id`, `version` und `whats_new` und pusht auf `main`.
- **Skript (Skill `android-playstore-workflow`):** `scripts/update_deibl_de.py` aktualisiert `apps.json` wahlweise lokal oder direkt via `gh api`.
