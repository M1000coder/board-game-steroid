# 🎲 Board Game Steroid

**Dice odds, scores and game nights that run on time.**

Twelve calculators with real formulas, live results, favourites, copyable summaries and JSON import/export — in one file that runs entirely in your browser. Built for board gamers and game masters who want the number now, not another account.

![Board Game Steroid](assets/hero.svg)

## Try it

Open `index.html`, or use the live page: https://m1000coder.github.io/board-game-steroid/

Pick a tool, type your numbers, read the result. Star your favourites; they are remembered on this device only.

## The 12 tools

- **Dice expected total** (points)
- **At least one six** (%)
- **Win rate** (%)
- **Elo expected score** (points)
- **Game night duration** (minutes)
- **Snack budget** (€/person)
- **Card draw chance** (%)
- **Score gap comeback** (points/round)
- **Collection shelf metres** (m)
- **Cost per play** (€/play)
- **Player count fit** (%)
- **Campaign sessions** (sessions)

## Honest limits

- Estimates from standard formulas and the assumptions shown in each field — verify critical values (safety, health, money) before acting.
- Nothing is uploaded: no account, no tracking, works offline after first load.
- Data lives in your browser's localStorage; export JSON to keep a copy.

## Run the tests

```bash
node tests/test.js
```
