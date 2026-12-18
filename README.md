# Ember Duel

[![Make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![Rank](https://make.fun/badge/best-card-game-20261218-0000/bardah26/best-card-game-20261218-0000/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![Reward](https://make.fun/badge/best-card-game-20261218-0000/bardah26/best-card-game-20261218-0000/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

An original, complete fantasy card duel that runs offline in a desktop browser. Face the Ash Oracle, summon creatures, cast targeted and area spells, manage growing energy, protect your hero with Guard creatures, and reduce the Oracle from 30 health to zero before your own hero falls.

Bounty: https://make.fun/bounty/best-card-game-20261218-0000

## Play

Open `game/index.html` in Chrome. No network connection, build step, account, or external library is required.

## Features

- Title screen, how-to-play panel, victory screen, defeat screen, and instant restart
- Readable hand cards with energy cost, element, type, rules text, attack, and health
- Opponent hand shown as card backs, plus visible deck and discard counts for both heroes
- Five-creature boards for both sides
- Creatures with Charge, Guard, and Drain abilities
- Targeted damage, area damage, healing, card draw, and temporary energy spells
- A real AI opponent that plays cards, chooses spell targets, respects Guard, trades creatures, and attacks the hero
- Growing energy from 1 to 10, fatigue when a deck runs out, and no dead-end states
- WebAudio sound effects with mute control
- Card, hover, selection, and board animations
- Mouse and keyboard controls

## Controls

- Mouse: click a hand card to play it; click a glowing creature, then click its target
- `1`–`5`: select or play a hand card
- `E`: end turn
- `R`: restart
- `M`: mute or unmute
- `Esc`: cancel a selection or close help

## Rules summary

Both heroes begin with 30 health and four cards. The player moves first. At the start of each later turn, a hero gains one maximum energy (up to 10), refills energy, readies creatures, and draws a card. Creatures normally cannot attack on the turn they are summoned unless they have Charge. Enemy Guard creatures must be attacked before other creatures or the hero. Attacking creatures take damage back from the defending creature. The first hero reduced to zero health loses.

## Project layout

- `game/index.html` — the complete standalone game
- `screenshots/` — 1280×800 gameplay screenshots
- `main.ts` — Make.fun entrypoint that copies the game and screenshots and builds the dossier
- `vendor/makefun-game.ts` — Make.fun game-kit helper

## License

MIT. See `LICENSE`.
