# LifeClock

A single-page countdown of your estimated remaining lifetime — down to the centisecond.

**Live page:** enable GitHub Pages for this repo (Settings → Pages → Deploy from branch → `main`, root) and `index.html` is the whole app. No build step, no dependencies, no server.

https://cdomotor-g.github.io/LifeClock/

## What it shows

- A red seven-segment clock counting down `YY:MM:DD:HH:MM:SS.cs` to your estimated end of life
- Draining progress bars for each unit of time — milliseconds in this second up to years in your life
- Running totals: seconds lived, seconds remaining, life elapsed %, days / Saturdays remaining, heartbeats
- A "life in months" grid — one cell per month, filled as you spend them

## Your data

Enter your date of birth and (optionally) sex, country, smoking and exercise habits, or just override the life expectancy directly. Details are saved **only in your browser's localStorage** so they persist between visits — nothing is ever sent to or stored on a server. The "Clear my data" button removes them.

Life-expectancy figures are rough population averages with crude lifestyle adjustments — a toy to make time visible, not a prophecy.
