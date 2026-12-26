FINANCIAL DAMAGE REPORT - VERSION 1

Files are a static, offline-capable Progressive Web App.
No server or bank connection is used after installation and caching.

MAC PREVIEW:
Open Terminal in this folder and run: python3 -m http.server 8000
Visit http://localhost:8000 in Safari on the Mac. This is for preview, not iPhone installation.

IPHONE INSTALL (free GitHub Pages HTTPS bootstrap):
1. Create a GitHub account if needed, and a PUBLIC repository named financial-damage-report.
2. Upload the CONTENTS of this folder (not the folder itself) to the repository root. Do NOT upload any backup JSON or personal financial information.
3. Repository Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save.
4. Wait for the Pages URL, typically https://USERNAME.github.io/financial-damage-report/ . Open that exact URL in iPhone Safari.
5. Share > Add to Home Screen > Open as Web App > Add.
6. Launch from the icon once while online, then test in Airplane Mode.
7. Data stays in browser storage on the iPhone, not in GitHub. Export backups regularly.

NOTE: GitHub Pages is a free static hosting endpoint for the initial install and updates, not an always-running personal server. Offline operation depends on cached assets remaining available. Removing site data or the web app can erase local records.

CURRENT LIMITATIONS:
Receipt OCR not yet implemented. Photo picker does not save photos.
Untracked credit-card statement differences are displayed for review, NOT automatically assigned to a spending month.
Recurring expenses are monthly only, and appear as monthly scheduled expenses.
The application uses localStorage; manual backups are strongly recommended.
