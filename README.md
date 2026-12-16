# BLACKTHORN — Interactive Tactical Dossier, Node Network & Story Reader

Static web experience for the Russian military/bio-thriller **"Blackthorn"**, built with vanilla HTML, CSS, JavaScript, and a 100% self-contained **Web Audio API** tactical sound synthesizer—ready for zero-config deployment on **GitHub Pages**.

## Included Features

- **Web Audio API Tactical Sound Engine**: Self-contained synthesized radio squelch bursts, mechanical clicks, FLIR lock-on beeps, dossier declassification chimes, node drag/connect ticks, and optional UH-60 rotor/bunker ambient hum.
- **Cinematic 4-Act Story Reader («Хроника»)**: Verbatim text of all 4 chapters (`Акт I: Пробуждение и Побег`, `Становление`, `Знакомство`, `В вертолёте`), font scaling, scroll progress, Redacted/Censor mode, Focus mode, and keyboard shortcuts.
- **Interactive Tactical Node Network («Сеть связей»)**: Draggable, zoomable/pannable 15-node graph with live SVG Bezier/quadratic connection lines, faction filtering, HUD Dossier modals, and Blackthorn PMC chevron zoom.
- **Squad Showcase & Dossiers («Отряд и Досье»)**: Numbered operator strip (`01..15`), expandable tactical specialization accordions, all 15 character dossiers, and 5 key organizations with declassify toggles.
- **FLIR Thermal Recon & Tactical Sector Map («FLIR и Карта»)**: 4-mode FLIR thermal camera simulator (`WHITE-HOT`, `BLACK-HOT`, `AMBER NVG`, `BIO-SCAN`) with clickable heat signatures, interactive Tactical Sector Map, and 7-node Operations Timeline.

## Deploying to GitHub Pages

1. Create a new GitHub repository (e.g., `blackthorn-dossier`).
2. Upload `index.html`, `styles.css`, `script.js`, `README.md`, and the `assets/` folder to the `main` branch root.
3. Open **Settings → Pages** in your repository, select **Deploy from a branch** → **`main`** / **`/ (root)`**, and click **Save**.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.
