# Hi, I'm Kartik Shanbhag 👋

**Senior Associate PM @ Sportz Interactive** · building real-time data platforms and live event systems at broadcast scale · now trying to building AI agent systems end to end.

[![Medium](https://img.shields.io/badge/Medium-12100E?style=flat&logo=medium&logoColor=white)](https://shanbhag003.medium.com/)
[![X](https://img.shields.io/badge/X-000000?style=flat&logo=x&logoColor=white)](https://twitter.com/shanbhag003)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kartik-shanbhag-b29806129/)
[![GMail](https://img.shields.io/badge/Gmail-D14836?style=flat&logo=gmail&logoColor=white)](mailto:kshanbhag231@gmail.com)

For years my job has been writing specs for engineers to build. Lately I've also been the one building — four data and AI systems below, each taken from spec to live deployment, on my own.

## Why this repo exists

Most of my PM work lives in tools you can't see — RAID logs, Jira boards, discovery docs. This is the part you can see: data and AI systems I designed, built and shipped myself, cloud-only (GitHub Actions, Render, AWS Lambda — free tiers), no local dev environment when I started.

The throughline across all four: **treat every dependency — an LLM call, a third-party feed, a fitted model — as expensive and fallible, never a free oracle.** Gate it, validate what goes in, cap what it's allowed to decide on its own, test whether it actually works, and log everything so a failure is visible instead of silent.

---

## Projects

### 🏏 [Cricket AI Digest](https://github.com/shanbhag003/cricket-ai-digest)
Live cricket match data → Claude → two persona-specific briefings (Analyst vs. Fan) from the same raw match state, pushed to a live web console.

- Two independent gates before any Claude call fires — a cheap fingerprint check, then a "did anything material actually change" check — cutting LLM calls from a theoretical ~480/day down to ~30
- Format-aware thresholds, because a T20's over 10 and a Test's over 10 mean completely different things (and the Test's real trigger, the second new ball, falls on over 80 — a plain modulo rule would miss it)
- Reverse-engineered undocumented ESPN endpoints, including a User-Agent-based 403 and a genuine data trap where ESPN mirrors bowling overs onto the team that hasn't batted yet

<img src="docs/cricket-digest-console.png" width="700" alt="Cricket Digest Console showing live match state and Analyst/Fan digests">

### ⚽ [Premier League Supercomputer](https://github.com/shanbhag003/pl-supercomputer)
An expected-goals model that simulates the rest of the season 20,000 times, refits itself after every gameweek and grades its own past predictions against the bookmakers.

- Match predictions land within **1.1% of closing-market accuracy** (RPS 0.2037 vs. 0.2015) across 1,520 held-out matches
- Every proposed enhancement run through a walk-forward backtest — three were built, measured, and shipped **disabled** because they made predictions worse, and the results are documented rather than hidden
- Runs free on GitHub Actions; unattended failure handling treats every external data source as unreliable (shape checks, atomic writes, result-count guards against silent data corruption)

<img src="docs/pl-supercomputer-table.png" width="500" alt="2026-27 Premier League predictions table with xPTS, title and relegation odds">

### 🎮 [FPL Bot](https://github.com/shanbhag003/fpl-auto-manager)
An autonomous Fantasy Premier League manager: scores ~570 players, plans transfers, picks the XI and captain, submits everything, and emails the reasoning.

- Built two separate scoring models, because "who to own" (a 5-gameweek question) and "who to start" (a this-week question) are genuinely different problems — one number couldn't answer both
- When FPL retired its login endpoint mid-build, the fix wasn't a patch — it was redesigning the failure path so the bot now emails the same decisions for manual entry instead of failing silently
- Claude reads team news via web search but can only ever **lower** a player's projection, never raise it — bounding how much damage one bad LLM judgment call can do

<img src="docs/fpl-bot-poster.png" width="400" alt="Generated squad poster showing the bot's Gameweek 1 picks with projected points">

### 🔎 [Player Scout](https://github.com/shanbhag003/player-scout)
Search a footballer and see who else plays like them — five seasons of the big-five leagues reduced to per-90 metrics, league-adjusted, compressed with PCA, and ranked by similarity, all served free from GitHub Pages.

[![Live site](https://img.shields.io/badge/Live-shanbhag003.github.io%2Fplayer--scout-2ea44f?style=flat)](https://shanbhag003.github.io/player-scout/)

- The obvious data source vanished mid-build — FBref lost its Opta feed in January 2026 — so the master table is stitched from two feeds with no shared player ID, matched on name, club and minutes across six passes; minutes-within-a-club-season turns out to be near-unique, which rescues the players fuzzy name-matching can't
- Similarity is only trusted because it's tested: a split-half check asks whether a player's own later seasons rank near his earlier ones, and **goalkeepers are deliberately left unranked** because on that test they scored at chance — a blank state beats a confident wrong answer
- A reviewer's two critiques were both right and both measured, not argued — league adjustment is fitted per-metric-per-league (Ligue 1 inflates xG but suppresses key passes), and the PCA cut-off moved from a round 80% to an empirically-chosen count after testing showed low-variance components were carrying real signal, not noise

<img src="docs/player-scout-profile.png" width="700" alt="Player Scout profile: percentile radar, per-90 detail and season history for a searched player">

---

## Background

Senior Associate PM at Sportz Interactive since 2021, delivering sports data APIs for broadcast, publishers, tech giants and live-event platforms for clients including JioStar and SonyLIV.

Reach me on [Gmail](mailto:kshanbhag231@gmail.com) [Medium](https://shanbhag003.medium.com/) or [X](https://twitter.com/shanbhag003).
