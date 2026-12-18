# Moonlit Paw Duel · 月夜爪爪牌局

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
![rank](https://make.fun/badge/best-card-game-20261218-0000/577104279/-moonlit-paw-duel/rank.svg)
![reward](https://make.fun/badge/best-card-game-20261218-0000/577104279/-moonlit-paw-duel/reward.svg)

Entry for the make.fun bounty ["Make the best card game"](https://make.fun/bounty/best-card-game-20261218-0000).

A complete, original card-dueling game in **one single HTML file**. Xixi and her
little white dog face the Shadow Cat under a full moon — with fireworks over
the tower when you win.


## How to run

Just open `index.html` in any desktop browser (double-click it). That's it:

- **100% offline** — no network, no downloads, no build step, no dependencies.
- All art is emoji + CSS; all sound is synthesized live with WebAudio.
- Works from its own files (`file://`) exactly as shipped.

## How to play

- Each turn you gain moonlight **energy** (3, growing to 6) and draw 2 cards.
- Click a card to play it, or press **1–7**. Press **Space** to end your turn,
  **M** to mute, **H** for help.
- **Shield** blocks damage before HP; **pierce** damage ignores shield.
- Status effects: 🔥 **Burn** and ☠️ **Poison** tick at the start of the
  victim's turn and fade by 1 each round; 💫 **Stun** steals 1 energy next
  turn; 🩸 **Lifesteal** heals you for the damage dealt.
- **Combo:** every 3rd card you play in one turn deals +2 bonus damage if it attacks.
- Reduce the Shadow Cat to 0 HP before it does the same to you.

## Features

- **20 unique cards** across 4 rarities (Common / Rare / Epic / Legendary),
  including multi-hit combos, discard-and-draw cycling, free energy surges,
  and two legendary finishers.
- **Smart opponent AI** — it calculates lethal, prioritizes damage through
  shield, holds healing until actually hurt, shields up when threatened,
  values burn/poison/stun, and avoids wasting huge overkill early.
- **Three difficulties** (Easy / Normal / Hard) changing HP pools, AI quality
  and the cat's energy.
- **Bilingual UI** — English by default, one click to switch to 中文.
- **Animations & sound** — floating damage numbers, hit shake, turn banners,
  a fireworks celebration on victory, and synthesized WebAudio effects with a
  mute toggle.
- **End-of-game stats** — rounds, damage dealt/taken, cards played, HP left.
- Responsive layout: desktop-first, still playable on mobile.

## Tech notes

- Vanilla HTML/CSS/JavaScript in a single file (~37 KB). No frameworks,
  no external assets, no tracking, no network calls.
- Decks are built from per-card copy counts and reshuffle from the discard
  pile, so games never stall.
- The AI scores every playable card each step (lethal detection, shield
  math, heal timing, status value) and plays its whole turn card by card
  with animations, so you can follow its plan.

## License

Original work, made for this bounty. Feel free to play and share.
