# Quest Tracker

**English** · [Français](README.fr.md)

Turn your daily habits into a game. Check off **daily quests**, earn **XP**, level up, keep your **streak** alive and climb the **ranks** from Iron to Radiant.

It's a single HTML file: no account, no server, no install. Your data stays in your browser.

**Live demo: [mufinking.github.io/Quest-tracker](https://mufinking.github.io/Quest-tracker/)**

<img src="screenshots/dashboard.png" alt="Quest Tracker dashboard: streak, level, rank, daily quests and the last 28 days" width="800">

## Features

- **Daily quests**: habits you repeat every day, each worth some XP. They reset at midnight.
- **Streak** 🔥: a day counts when you complete at least **70 %** of your quests. Every 7 days in a row earns you a **freeze** ❄️, used automatically on a missed day so your streak survives.
- **Levels**: XP from quests and goals makes you level up.
- **Ranks and Elo**: your Elo moves every day (100 %: +30, ≥ 70 %: +15, ≥ 50 %: 0, below: −20), from ⚙️ Iron to ☀️ Radiant.
- **Goals**: one-off objectives with categories (📚 School, 🎯 Personal, 🎬 Movies, or your own), filters and sorting.
- **Progress chart**: daily XP, total XP, completion %, Elo or streak over 7 days, 30 days, 3 months, 1 year, all time or custom dates.
- **Last 28 days** heatmap.
- **Backup**: export and import your data as a JSON file.
- Works on phone and computer, and can be added to your home screen.

<img src="screenshots/progress.png" alt="Progress chart and goals with categories" width="800">

<img src="screenshots/mobile.png" alt="Quest Tracker on a phone" width="300">

## Try it locally

Download the repository (**Code → Download ZIP**) and open `index.html` in your browser. That's it.

## Host it for free

Quest Tracker is a static site (one HTML file and two images), so any free static host works. You don't need a server of your own. Pick **one** of these:

### Option 1: GitHub Pages (easiest if you have a GitHub account)

1. **Fork** this repository (button at the top right of this page), or create your own repository and upload `index.html`, `quest-tracker-icon.png` and `apple-touch-icon.png`.
2. In your repository, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, then **Save**.
4. Wait a minute. Your site is live at `https://<your-username>.github.io/<repository-name>/`.

Each time you change a file in the repository, the site updates by itself.

### Option 2: Netlify Drop (no account needed to start, just drag and drop)

1. Download this repository as a ZIP and unzip it.
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop).
3. Drag the unzipped folder onto the page.
4. You get a link like `https://random-name.netlify.app`. Create a free account to keep the site online and change its name.

### Option 3: Cloudflare Pages

1. Create a free account on [Cloudflare](https://dash.cloudflare.com).
2. Open **Workers & Pages → Create → Pages**.
3. Either **upload** the folder directly, or **connect your GitHub** fork (no build command, output folder `/`).
4. Your site is live at `https://<project-name>.pages.dev`.

### Option 4: Vercel

1. Create a free account on [Vercel](https://vercel.com) with your GitHub account.
2. **Add New → Project**, import your fork, leave every setting at its default and click **Deploy**.
3. Your site is live at `https://<project-name>.vercel.app`.

Menu labels on these sites change from time to time; the steps stay roughly the same.

### Add it to your phone's home screen

Open your site's link on your phone, then:

- **iPhone (Safari)**: Share button → **Add to Home Screen**.
- **Android (Chrome)**: ⋮ menu → **Add to Home screen**.

It then opens like an app, with its own icon.

## Your data

- Everything is saved in your **browser's local storage** (`localStorage`). Nothing is sent to any server, including the host you chose.
- Data is **per browser and per device**: your phone and your computer don't share progress. Use **Export backup** on one and **Import backup** on the other to move it.
- Clearing your browser data erases your progress, so **export a backup** from time to time.

## License

[MIT](LICENSE)
