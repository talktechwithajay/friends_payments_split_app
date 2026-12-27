# Split It Out — friends payments split app

A single-page app for splitting group expenses among friends.

1. **Friends** – choose how many friends and enter their names.
2. **Expenses** – add each expense: who paid, how much, and which friends share it.
3. **Settle up** – see each person's balance and who should pay whom to settle up.

All amounts are calculated in paise to avoid rounding errors. Data stays in your browser (localStorage); nothing is sent to a server.

## Run locally

Open `index.html` in a browser. No build step or dependencies.

## Deploy

It's a static site, so it deploys as-is to Vercel, Netlify or GitHub Pages.
