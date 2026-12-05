# My Budget: guide for AI helpers (Claude, etc.)

Parker's personal budgeting app. Public on GitHub Pages at https://awardsusaco-lab.github.io/my-budget/
**None of Parker's money data lives in this repo.** It stays on his devices and in one file in his Google Drive. Keep it that way.

## Hard rules
1. Never put transactions, balances, names, card numbers or any of his personal data in this repo (not even in tests or comments).
2. Never commit passwords, API keys or tokens. (The Google OAuth client ID in index.html is public by design.)
3. Test on an iPhone-size screen and a computer screen before publishing.
4. Keep the writing at an 8th-grade reading level.

## How it's built
- `index.html` is the whole app (HTML + CSS + JS). `sw.js` = offline cache. `manifest.webmanifest` + icons = installable (jar icon).
- `pdf.min.mjs` / `pdf.worker.min.mjs` = pdf.js for reading PDF bank statements.
- Data is the `state` object (categories, transactions, bills, goals, checkins, rules, settings...). `save()` stores it locally and syncs.
- Google sign-in (`GAuth`) asks for: Drive (files the app makes) + Gmail read-only. Same OAuth client as Awards USA Books.
- Sync: `pushCloud()` keeps `My Budget data.json` in Parker's Google Drive (newest `updatedAt` wins; unsynced local transactions are merged in).
- Email sync: `emailSync()` reads Navy Federal / Venmo alerts from Gmail (`(navyfederal OR venmo) newer_than:Nd -in:sent`) and only counts the card last-4s in `state.cards`.

## Changing Parker's data (not the code)
Read his current data from the Drive file **My Budget data.json**. Then send an email to his own Gmail (awardsusa.co@gmail.com) with the subject
**My Budget update** and a JSON attachment named **my-budget-update.json**:

    {"id":"unique-id","summary":"one line","points":["..."],"reset":false,"month":"YYYY-MM","state":{...full state...}}

(Older way, still works: the body holds base64 JSON between `MYBUDGET-BEGIN` and `MYBUDGET-END`.)

The app finds it (`checkInbox()`), shows "Claude sent you an update", and applies it only when he taps **Apply update**.
`reset:false` keeps anything he added by hand that the update doesn't have. Each `id` is applied once.

## Every time you change index.html
- Change the `mb-...` value at the top of `sw.js` to a new code, or phones keep the old version.
