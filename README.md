# FC Mobile Ultimate Tracker — H2H v2.0

## Features
- Lifetime H2H W/D/L, win rate, goals for/against, goal difference, clean sheets and streaks.
- Results distribution, monthly goals-for/goals-against and monthly win-rate graphs.
- Player-by-player appearances, goals, assists and MVP awards.
- All-time top scorers, assist leaders, appearance rankings and player table.
- Match history, result filters, deletion, JSON backup/restore and CSV exports.
- Experimental screenshot OCR helper; always verify extracted text.

## Player entry format
In Log match, enter one player per line as `Player name, goals, assists`.
Example:
Mbappe, 2, 0
De Bruyne, 0, 2
Haaland, 1, 0

Include players with 0 goals and assists to count their appearance. MVP is entered separately.

## Install on Android
Upload all files in this folder to the root of a public GitHub repository. In Settings → Pages select Deploy from a branch, branch `main`, folder `/ (root)`. Open the published HTTPS URL in Chrome on Android and choose ⋮ → Install app / Add to Home screen.

## Data and limitations
Data is saved locally in this browser. Export JSON backups regularly. No EA account connection or automatic historical match retrieval. Only entered/imported matches count. OCR is experimental and requires internet.
