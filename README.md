# World Cup 2026 Sweepstake

A live group stage tracker for your World Cup sweepstake. Results update automatically every 5 minutes from the [openfootball](https://github.com/openfootball/worldcup.json) open data feed — no API key needed.

## Deploy in 5 minutes

### 1. Put the code on GitHub

1. Go to [github.com](https://github.com) and sign in (or create a free account)
2. Click **New repository** (the green button, or the `+` icon top right)
3. Name it something like `worldcup-sweepstake`
4. Leave it **Public**, click **Create repository**
5. On the next screen, click **uploading an existing file**
6. Drag and drop both files (`index.html` and `vercel.json`) into the upload area
7. Click **Commit changes**

### 2. Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and sign in with your GitHub account
2. Click **Add New → Project**
3. Find your `worldcup-sweepstake` repo and click **Import**
4. Leave all settings as default — Vercel will detect it's a static site automatically
5. Click **Deploy**

That's it! Vercel will give you a live URL like `worldcup-sweepstake.vercel.app` that you can share with everyone.

### Updating

If you ever need to edit the page (e.g. fix a player name), just re-upload the updated `index.html` to GitHub and Vercel will automatically redeploy within seconds.

## How it works

- Fetches match data from the free [openfootball/worldcup.json](https://github.com/openfootball/worldcup.json) GitHub feed
- Computes group standings from raw results (wins, draws, losses, goal difference)
- Displays all 12 groups with each player's name shown under their team
- Auto-refreshes every 5 minutes in the browser
- No server, no database, no API key — just a single HTML file
