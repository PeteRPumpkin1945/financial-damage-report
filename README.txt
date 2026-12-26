FINANCIAL DAMAGE REPORT v3
Upload all seven app files to the ROOT of your existing GitHub repository, replacing the old files. Do not upload this README or financial backups if you do not want them public.

FILES: index.html, app.js, style.css, sw.js, manifest.webmanifest, icon.svg, icon.png

UPGRADE:
1. Export a JSON backup from the old app before uploading.
2. In your GitHub repository root, upload the seven replacement files and commit changes.
3. Wait for Actions > Pages build and deployment to succeed.
4. On iPhone open the existing Home Screen app while online; close and reopen. If the old version persists, refresh the GitHub Pages URL in Safari while online. Avoid deleting the Home Screen app or clearing site data unless you have a verified backup.
5. Test in Airplane Mode. Keep regular JSON backups.

DATA: v1 backup data (expenses, bills, statements, budget and limits) is migrated in place. Savings target and actual deposits are new fields. Data is stored in localStorage on the device, not in GitHub.

NOTES: Monthly savings target is a recurring goal, deposits are recorded separately and never counted as spending. Statement differences are for review, not automatically assigned to a month. Receipt OCR is not implemented. This app is not password-protected and should be used on a secured device.
