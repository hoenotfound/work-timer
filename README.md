# Work Timer

A simple browser based timer to track daily work sessions, see your progress toward a daily goal, and review your history.

All data is stored locally in your browser using `localStorage`.

---

## Features

- Start / stop timer with one click  
- Manual start / stop time entry  
- Daily goal with progress bar and percentage  
- Weekly and monthly totals  
- Session history table with edit and delete  
- CSV export of all sessions  
- Light and dark theme  
- Optional AI helper using Gemini:
  - Plan your day based on your tasks
  - Short review of your work log

---

## Getting started

1. Clone or download this repository.
2. Open `index.html` in your browser.

That is enough to use the timer and history features.

---

## Optional: enable the AI assistant

The AI sections are optional. If you want to use them:

1. Get a Gemini API key from Google.
2. Open `index.html` in a text editor.
3. Find this line near the top of the script:

   ```js
   const apiKey = ""; // e.g. "AIza..."; leave empty in the GitHub version
