# PGVCL shutdown SMS vs outage

- index.html: dashboard
- admin.html: add new outage and SMS files
- data.js: dashboard data (24 to 31 December 2026)

## Publish
1. Create a repository and upload all files from this folder to its root.
2. Settings > Pages > Deploy from a branch > main, / (root).

## Update data
1. Open admin.html and choose the new Excel or CSV files.
2. Download data.js.
3. In the repository, upload it over the old data.js and commit. Pages updates after a short delay.

Do one update at a time, and reload admin.html after each commit so you build on the latest data.

## Access
A GitHub Pages site is normally public, even from a private repository, and data.js can be downloaded by anyone who can open the site. Get approval before publishing utility data.

## Offline use
Unzip the folder and open index.html or admin.html in a browser; no internet is needed. After downloading a new data.js in admin.html, replace the old one in this folder and reload the dashboard.
