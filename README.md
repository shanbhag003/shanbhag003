# Hi, I'm Kartik Shanbhag 👋

**Senior Associate PM @ Sportz Interactive** · sports broadcast & live-event platforms · now building AI agent systems end to end

[![Medium](https://img.shields.io/badge/Medium-12100E?style=flat&logo=medium&logoColor=white)](https://shanbhag003.medium.com/)
[![X](https://img.shields.io/badge/X-000000?style=flat&logo=x&logoColor=white)](https://twitter.com/shanbhag003)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)](#)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)](#)
[![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=flat&logo=anthropic&logoColor=white)](#)

For years my job has been writing specs for engineers to build. Lately I've also been the one building — three AI automation systems below, each taken from spec to live deployment, on my own.

## Why this repo exists

Most of my PM work lives in tools you can't see — RAID logs, Jira boards, discovery docs. This is the part you can see: agentic AI systems I designed, built, and shipped myself, cloud-only (GitHub Actions, Render, AWS Lambda — free tiers), no local dev environment when I started.

The throughline across all three: **treat an LLM call like an expensive, fallible dependency, not a free oracle.** Gate it, validate what goes into it, cap what it's allowed to decide on its own, and log everything so a failure is visible instead of silent.

---

## Projects

### 🏏 [Cricket AI Digest](https://github.com/shanbhag003/cricket-ai-digest)
Live cricket match data → Claude → two persona-specific briefings (Analyst vs. Fan) from the same raw match state, pushed to a live web console.

- Two independent gates before any Claude call fires — a cheap fingerprint check, then a "did anything material actually change" check — cutting LLM calls from a theoretical ~480/day down to ~30
- Format-aware thresholds, because a T20's over 10 and a Test's over 10 mean completely different things (and the Test's real trigger, the second new ball, falls on over 80 — a plain modulo rule would miss it)
- Reverse-engineered undocumented ESPN endpoints, including a User-Agent-based 403 and a genuine data trap where ESPN mirrors bowling overs onto the team that hasn't batted yet

### ⚽ [Premier League Supercomputer](https://github.com/shanbhag003/pl-supercomputer)
An expected-goals model that simulates the rest of the season 20,000 times, refits itself after every gameweek, and grades its own past predictions against the bookmakers.

- Match predictions land within **1.1% of closing-market accuracy** (RPS 0.2037 vs. 0.2015) across 1,520 held-out matches
- Every proposed enhancement run through a walk-forward backtest — three were built, measured, and shipped **disabled** because they made predictions worse, and the results are documented rather than hidden
- Runs free on GitHub Actions; unattended failure handling treats every external data source as unreliable (shape checks, atomic writes, result-count guards against silent data corruption)

### 🎮 [FPL Bot](https://github.com/shanbhag003/fpl-bot)
An autonomous Fantasy Premier League manager: scores ~570 players, plans transfers, picks the XI and captain, submits everything, and emails the reasoning.

- Built two separate scoring models, because "who to own" (a 5-gameweek question) and "who to start" (a this-week question) are genuinely different problems — one number couldn't answer both
- When FPL retired its login endpoint mid-build, the fix wasn't a patch — it was redesigning the failure path so the bot now emails the same decisions for manual entry instead of failing silently
- Claude reads team news via web search but can only ever **lower** a player's projection, never raise it — bounding how much damage one bad LLM judgment call can do

---

## Background

Sports tech PM since 2021, across JioStar, SonyLIV, and Sportz Interactive — enterprise/B2B delivery to broadcast and live-event clients, not consumer SaaS. Currently exploring technical PM / TPM roles at the intersection of agentic AI and delivery.

Reach me on [Medium](https://shanbhag003.medium.com/) or [X](https://twitter.com/shanbhag003).
