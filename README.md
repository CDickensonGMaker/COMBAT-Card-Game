# COMBAT! The Card Game

A prototype of a two-player military card game, playable in the browser against an AI opponent. Each version is a single HTML file with no build step and no dependencies.

![COMBAT! v2 in the browser](docs/images/combat_v2.png)

## What it is

Players build supply from resource cards, deploy units, and attack to break the enemy's morale. Turns run through ten phases (ready, draw, main, declare attackers, a reaction window, declare blockers, a second reaction window, damage, second main, end), so both sides get a chance to respond during combat.

## Version 2 (`combatcardgame_v2.html`)

- 91 card definitions across five colours: 20 resources, 35 units, 10 Quick Reaction Operations, 10 battle plans, 8 technologies, 5 gear and 3 training cards.
- Ten keywords, including Ambush, Armor, Barrage, Airborne, Anti-Air, Camouflage, Suppress and Entrench.
- Leaders with their own zone and effects, and a card detail panel with keyword explanations.
- A player loses when their morale reaches zero.
- An AI opponent that plays resources and cards, declares attackers and blockers, and responds in reaction windows.
- Optional auto-advance moves past phases where nobody can act.

## Version 1 (`combatcardgame.html`)

The first quick simulator for testing the rules, with an action log and undo.

## How to run

Download either HTML file and open it in a web browser.

## Tech

Plain HTML, CSS and JavaScript. About 3,150 lines for version 2 and 1,040 for version 1.

## Status

Rules prototype from March 2026. Card art, deck building and balance passes are not done.

## License

All rights reserved. The code is shared so people can read it.
