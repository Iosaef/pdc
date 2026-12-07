WORLD DARTS CHAMPIONSHIP - GITHUB PAGES / YODECK
Updated from the latest uploaded workbook: COMP PICKS.

FILES TO UPLOAD (extract ZIP first): index.html, data.json, README.txt

LEAGUES
Competition A: rows 5-20. Competition B: rows 27-42.
All columns: Slot, Name, Pool 1, Sets, Pool 2, Sets, Pool 3, Sets, Pool 4, Sets, Points.
Only named participants are displayed. Points is column K. Each league is sorted independently by Points descending, with alphabetical tie-breaks.

GITHUB PAGES
1. Create/open your public GitHub repository, e.g. darts-leaderboard.
2. Add file > Upload files: index.html, data.json, README.txt. Commit to main.
3. Settings > Pages > Source: Deploy from a branch > main > /(root) > Save.
4. Wait for the HTTPS Pages URL, then open it in a browser and add it to Yodeck as a Web Page.

REFRESH AND ONEDRIVE
The web page fetches data.json every 30 minutes without a full page reload. This ZIP is a snapshot: scores will NOT automatically follow OneDrive edits until an automation updates data.json on GitHub. Configure Power Automate or another authenticated integration to read the COMP PICKS data and commit updated data.json. Keep access tokens out of HTML and JSON.

DATA INTEGRITY
The workbook has some formula issues (including #REF! in the Points formulas). The webapp uses Excel's cached displayed values, not recalculated formulas. Check and repair workbook scoring before relying on rankings. The snapshot currently has zero Points for all named participants.

PRIVACY
GitHub Pages and the JSON data are public. Upload only information you are comfortable publishing.
