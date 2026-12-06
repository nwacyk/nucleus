# Nucleus

A word game with two modes, Nucleus and Catalyst.

In **Nucleus** mode you get one long starting word and pick a bonus letter that isn't in it, then have 60 seconds to build as many words as you can from those letters. Each letter can be used only as many times as it appears, plus the bonus letter once.

**Play:** open `index.html` in a browser, or visit the GitHub Pages site for this repo.

## Scoring

Words of 3 or more letters score by length: 3 = 1, 4 = 2, 5 = 4, 6 = 6, 7 = 9, 8 = 12, then 4 more for each extra letter.

Words that use the bonus letter are multiplied (half points round up):

| Bonus letter | Multiplier |
|---|---|
| A E I O U S L R | ×1 |
| D G N T | ×1.5 |
| B C M P | ×2 |
| F H K W Y | ×2.5 |
| V | ×3 |
| X Z | ×7 |
| J | ×10 |
| Q | ×12 |

Rare letters carry big multipliers because few words use them, so picking one is a gamble.

## Catalyst mode

Pick Catalyst on the mode screen and choose 5 or 10 levels. You keep one everyday 4-letter word for the whole run, and each level pairs it with a new 4-letter word that shares none of its letters. Build words from those 8 letters (each letter once per word) and reach the level's target score within 45 seconds to move on. Targets rise as you climb.

Every pair hides at least one 8-letter word that uses all eight letters: the **Catalyst**. Finding it sets off a surge of energy. If you clear a level without it, the Catalyst you missed is shown before the next level.

## Streaks

Add words quickly and the background warms up, your words orbit the nucleus faster and their trails grow longer. Pause and it cools back down. Animations can be turned off in the menu.

## Sound

Ambient music and sound effects are generated live in the browser with the Web Audio API, so there are no audio files. Music and sound effects can each be turned off in the menu. On iPhone, sound starts after your first tap and follows the ring/silent switch.

## Files

- `index.html`: the whole game (HTML, CSS and JavaScript in one file)
- `words.txt`: the word list used to check words, one per line (about 111,000 words, built from the Hunspell en_US dictionary)
