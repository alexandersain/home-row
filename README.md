# Home row

A minimalist touch-typing game with a dark grey look and a red accent. The whole game is one file: `index.html`.

## Play

**Play online: https://alexandersain.github.io/home-row/**

You need a computer with a physical QWERTY keyboard. Click the page once, then start typing. You can also download `index.html` and open it in any browser.

## How it works

- **Letters unlock one at a time.** You start with the home row (a s d f j k l). The next letter unlocks once every current letter has 15 tries, reaches your speed goal, and has very few recent misses. The bar under each letter shows how close it is.
- **Focus letter.** The game picks your weakest letter, shown in red, and puts it in most words.
- **Fading hints.** The on-screen keyboard highlights the right key and names the finger. Hints wait longer as you learn a key and stop once it's ready. They still show after a wrong key.
- **Eyes-up check.** A red `;` box pops up now and then. Press `;` with your right pinky within 2 seconds, or the game pauses until you do. This rewards keeping your eyes on the screen.
- **Daily goal.** Set 10, 20 or 30 minutes and keep a streak of days in a row. Short practice on more days beats long sessions.
- **Results.** Speed, accuracy, a per-second chart of speed and errors, consistency, rollover and stars.

Keys: `esc` gives a new line of text, and `space` starts the next round.

## Saving progress

Progress saves in your browser. When the page runs as a Claude artifact, it also saves to your Claude account.

## Research behind it

- Pinet et al. (2022), *Typing expertise in a large student population*: the best typists looked at the keyboard least.
- Yechiam et al. (2003): people drift back to looking at the keyboard, and an on-screen check that rewards looking at the screen helps them keep touch typing.
- Baddeley & Longman (1978): shorter daily sessions led to faster learning per hour than long sessions.
- Feit et al. (2016), *How We Type*: fast typists use the same finger for each key and keep their hands still.
- Dhakal et al. (2018), *Observations on Typing from 136 Million Keystrokes*: the fastest typists press the next key before releasing the last one (rollover).
- keybr.com's method: unlock letters one at a time and focus practice on the weakest key.
