DARTS YODECK LEADERBOARD - ALL COLUMNS
=====================================
This edition shows all 11 COMP PICKS columns (Slot, Name, Pool 1, Sets, Pool 2, Sets, Pool 3, Sets, Pool 4, Sets, Points) plus a dynamically calculated Rank. Each competition is separate; all named participants are shown, sorted by Points descending. Equal scores are ordered alphabetically.

DEPLOY TO GITHUB PAGES
1. Create a GitHub repository and upload index.html and data.json.
2. In Settings > Pages, select Deploy from a branch, main / (root), and Save.
3. Wait for the HTTPS URL and add it to Yodeck as a Web Page item.

DEPLOY TO RENDER
1. Create a GitHub repository with index.html and data.json.
2. In Render, New > Static Site; connect repository; set publish directory to . (root), and deploy.
3. Add the resulting HTTPS URL to Yodeck as a Web Page item.

AUTOMATIC UPDATES
The webpage polls data.json every 30 minutes, but the snapshot will NOT change until data.json is overwritten by a scheduled integration. Configure Power Automate to run every 30 minutes, read two Excel tables from the OneDrive workbook (COMP PICKS A4:L20 and A26:L42), exclude blank Name rows, produce JSON matching the bundled example, and commit/replace data.json through GitHub's API with securely stored credentials. Both GitHub Pages and Render can deploy from the same repository. For reliable updates, consider the delay between committing and deployment. Do not place tokens in client-side HTML.

WARNING: The workbook's Points is column K. The workbook also contains broken #REF! formulas in column L (outside the visible tables). Verify scoring formulas and cached values before treating rankings as final.

For a wide display, use a 1920x1080 or higher Yodeck layout. The table can scroll horizontally on narrow screens; choose a suitably large resolution to display all columns.
