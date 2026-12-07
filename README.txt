WORLD DARTS CHAMPIONSHIP - UPDATED GITHUB PAGES & CONVERTER
===========================================================
LATEST WORKBOOK: World_Darts_Championship.xlsx
SHEET: COMP PICKS

Columns (A:K): Name, Pool 1, Sets 1, Pool 2, Sets 2, Pool 3, Sets 22, Pool 4, Sets 4, 9 Darters, Points.
The Slot column is REMOVED. The website adds a calculated Rank column. Points (K) determines sorting independently in each competition.
Competition A header row 4; participants rows 5-20. Competition B header row 26; participants rows 27-42.
Only named participants are published. All 11 Excel columns are shown in the leaderboard, including 9 Darters.

DEPLOY TO GITHUB PAGES
1. Extract the ZIP and upload index.html, converter.html, data.json and README.txt to the ROOT of your GitHub Pages repository.
2. Commit the changes to main. GitHub Pages republishes automatically.
3. Your leaderboard: https://YOUR-USERNAME.github.io/darts-leaderboard/
4. Your converter: https://YOUR-USERNAME.github.io/darts-leaderboard/converter.html

HOW TO UPDATE SCORES
1. Save/download the latest .xlsx workbook from Personal OneDrive after Excel recalculates formulas.
2. Open converter.html, select the workbook, review the counts and preview, and download data.json.
3. Upload/replace data.json in the GitHub repository, then commit.
4. After GitHub Pages deploys, the Yodeck leaderboard checks for new JSON every 30 minutes.

No Power Automate licence required. The browser converter uses the SheetJS Excel-reading library from its CDN and needs internet access. It reads cached formula values and does not calculate Excel formulas itself. No workbook content is uploaded to a converter backend. The resulting JSON is public on GitHub Pages.

NOTE: The Competition B Points formulas in the supplied workbook contain broken #REF! references. Repair them in Excel before using Competition B scores.
