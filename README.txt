DARTS LEADERBOARD + EXCEL-TO-JSON CONVERTER
==========================================
Deploy: extract this ZIP, then upload index.html, converter.html, data.json and README.txt to the ROOT of your GitHub Pages repository (main branch).

Your public leaderboard: https://YOUR-USERNAME.github.io/darts-leaderboard/
Your converter: https://YOUR-USERNAME.github.io/darts-leaderboard/converter.html

TO UPDATE SCORES
1. Edit the workbook in Personal OneDrive. Ensure formulas have calculated and SAVE it, then DOWNLOAD the latest .xlsx file.
2. Open converter.html in a browser with internet access. Select the .xlsx file.
3. Check the two participant counts and preview. Click Download data.json.
4. Open your GitHub repository, Add file > Upload files, and upload data.json. Commit the replacement to main.
5. GitHub Pages deploys the updated JSON. The Yodeck leaderboard checks data.json every 30 minutes.

LAYOUT
Sheet COMP PICKS, Competition A: A4:K20 (participants rows 5-20); Competition B: A26:K42 (participants rows 27-42).
Columns: Slot, Name, Pool 1, Sets, Pool 2, Sets, Pool 3, Sets, Pool 4, Sets, Points.
Only named participants are included. Both leagues remain separate. Points is K and controls ranking.

IMPORTANT
- Converter runs in your browser and does not send the workbook to a server. It loads the SheetJS JavaScript library from cdn.sheetjs.com, so the converter needs internet access.
- The converter reads saved/cached Excel formula values. It cannot calculate formulas. Reopen and save workbook in Excel before exporting if Points formulas changed.
- Do not publish sensitive participant details: GitHub Pages and data.json are publicly accessible.
- No automatic OneDrive sync is configured. Manual JSON upload is required after every workbook update.
