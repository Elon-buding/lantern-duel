# Lantern Duel

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/Elon-buding/lantern-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/Elon-buding/lantern-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

An original two-player trick-taking card game against an AI opponent, the Keeper of the Lanterns. The whole game is a single self-contained `index.html` — no build step, no dependencies, no network. Open it in any desktop browser (including straight from disk, offline) and play.

## How to play

- **Deck:** 40 cards — four suits (Ember ◆, Tide ●, Leaf ▲, Star ★), ranks 1–10.
- **Each round:** both sides are dealt 8 cards; one card is turned up to name the round's **trump suit**. The first leader alternates between rounds.
- **Each trick:** the leader plays any card. The other side **must follow suit** if able; only then may they trump in or discard.
- **Winning a trick:** trump beats the led suit, which beats off-suit cards; higher effective rank wins within a class. The winner banks **both cards' printed ranks** as points and leads the next trick.
- **Focus tokens:** 3 per side per round. Spend one while playing a card to give it **+3 effective rank** for that trick (banked points are unchanged). A boosted 8 can steal a trick from a 10 — if the Keeper lets it.
- **Lantern bonus:** winning 5 or more of the 8 tricks adds **+10 points** at round's end.
- **Match:** first to **120 points** at the end of a round wins (higher score if both pass 120; a tie plays another round).

## Features

- Three Keeper difficulty levels (Casual / Skilled / Master) with distinct play styles; Master tracks which high cards have already fallen.
- Legal-move highlighting with plain-language explanations of why a card cannot be played.
- Full scoreboard: match score, round points, tricks, focus tokens, trump, and a running table-talk log.
- Keyboard play (1–8 to play a card, B to toggle focus), optional sound, career win/loss record kept locally.
- Accessible labels and live status announcements; responsive down to small windows.

## Run it

Open `index.html` in a browser. That's all — it works fully offline from its own files.

## License

MIT — see `LICENSE`.
