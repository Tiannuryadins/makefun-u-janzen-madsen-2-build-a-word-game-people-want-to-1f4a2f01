# WORDQUAKE — Tetris meets Scrabble: falling-letter tower, Boggle word chains, combos, wild/bomb/frozen/gold tiles, 3 modes, 10-level campaign

[![make.fun](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/Tiannuryadins/makefun-u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/Tiannuryadins/makefun-u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

An original word game for the [Build a Word Game People Want to Play](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01) bounty on make.fun.

## The wordplay at its heart

**Tetris meets Scrabble.** Letters rain onto a 7-column tower. You chain adjacent tiles (any direction, diagonals count) into real words of 3+ letters to clear them — but every few seconds another letter drops in, and if a column fills to the top it overflows and costs you a heart. Lose all 3 hearts and the tower buries you. The tension is the game: every word you spell is also a race against the rain.

## The systems (all visible in the screenshots)

- **The raining tower** — letters drop into the 7 columns on a timer that gets faster every level; a full column overflows, costs a heart, and vents its top two rows. Cleared cells refill from above so the board never starves — the rain is what buries you. The next three rain letters are previewed, so you can plan around them.
- **Boggle-style word chains** — click adjacent tiles to spell; the word bar lights green the moment your chain is a real dictionary word (live validation against a ~2,300-word dictionary) and shows its point value before you commit.
- **Scoring that rewards wordcraft** — Scrabble-style letter values, a length multiplier (×1.5 for 4 letters up to ×5 for 8+), and gold tiles that pay double.
- **Combo multiplier** — spell again within 8 seconds to raise the multiplier up to ×5; let it lapse and it resets. The combo meter is always on screen.
- **WORDQUAKE** — any word of 6+ letters shakes the entire bottom row off the tower for +100 bonus points.
- **Special tiles that change decisions** — ★ wild (counts as any letter), 💣 bomb (clears a 3×3 blast when used in a word), ❄ frozen (tap once to thaw), ◆ gold (double points). New tile types unlock as you climb levels.
- **Coin economy + powers** — long words pay coins; spend them on Shuffle (re-deal the board), Time Freeze (no rain for 12s), and Bomb Drop.
- **Progression you can see** — a 10-level campaign with score goals, faster rain, and new tile types per level, plus Blitz 90s (no rain, pure spelling speed) and a Daily Seed mode (the same tower for everyone, every day).

## Controls

**Click** tiles to chain a word · **Enter** spell it · **Esc** clear the chain · **1** Shuffle · **2** Freeze · **3** Bomb. Click a selected tile to backtrack the chain. Mouse-only play works; keyboard shortcuts are optional.

## Play

Static files only — no network, no libraries, no audio. Serve `game/` (e.g. `node serve.ts`) and open `http://localhost:8080`, or open `game/index.html` directly in a desktop browser.

Deterministic where it matters: the board, the rain queue and the tile draws all grow from one seed. `?seed=N&sim=1` runs a headless auto-play (greedy word-finder) and reports the result — the same seed always gives the same result. Staged screenshots use `?shot=title|table`.
