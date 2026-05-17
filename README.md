[README.md](https://github.com/user-attachments/files/27901677/README.md)
# 🐸 Frog Catcher!

A chaotic, fast-paced browser game where you click frogs to score points — but some frogs will fight back.

Built as a single HTML file. No dependencies, no build step, no server required.

---

## Play

Just open `frog-catcher.html` in any modern desktop browser. That's it.

> This game is designed for desktop/mouse play. Mobile is not supported.

---

## How to Play

| Element | Description |
|---|---|
| 🐸 Green frog | Click to catch. Slow and idle, but disappears after a few seconds. |
| 🏃 Dodge frog | Flees your cursor when you get close. Harder to catch, worth more. |
| 💀 Red evil frog | **Don't hover over it.** Instant death on contact. Despawns after 12s. |
| 💛 Prosperity card | A golden quote card that appears every 5 seconds. Click it for a bonus. |

**Scoring:**

| Phase | Green frog | Dodge frog | Prosperity card |
|---|---|---|---|
| Below 88 pts | 1 pt | 2 pts | 5 pts |
| 88 pts and above | 5 pts | 15 pts | 25 pts |
| 88 pts + Combo ≥ 10 🌈 | 25 pts | 75 pts | 125 pts |

**Combo system:** Every 10 consecutive catches without a 6-second gap enters the next combo tier. Reaching 10+ catches while above 88 points activates **Rainbow Time** — all scores are multiplied ×5.

**Stage milestones:**
- **8 pts** — Stage 1 cleared
- **88 pts** — Stage 2 cleared. Scoring phase 2 begins.
- **888 pts** — You win 🏆

---

## Game Mechanics

- Up to 18 frogs on screen at once, replenished continuously
- Frog type ratio: Normal 3 : Dodge 2 : Evil 1
- Dodge frogs actively flee your cursor within a 150px radius
- Evil frogs patrol slowly and auto-despawn after 12 seconds
- Normal frogs auto-despawn after 3.5–6 seconds if not caught
- Combo resets after 6 seconds without a catch
- Prosperity cards auto-disappear after 6 seconds if not clicked

---

## Files

```
frog-catcher.html   — Single file, open in browser to play
README.md           — This file
```

---

## Tech

Pure HTML, CSS, and vanilla JavaScript. No frameworks, no canvas — frogs are rendered as inline SVG with randomised faces and colour palettes. Frog movement runs on a 30ms `setInterval` loop.

Fonts loaded from Google Fonts (`Fredoka One`, `Nunito`), so an internet connection is needed on first load. Everything else works fully offline.

---

## License

MIT — do whatever you want with it.
