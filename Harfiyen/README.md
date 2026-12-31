# Harfiyen

A letter-wheel quiz for game nights. A laptop is plugged into the TV, one person hosts from the keyboard, and the players take turns against the clock. Every player gets a 29-letter Turkish wheel and three minutes: each clue's answer starts with, or contains, its letter.

🇹🇷 Türkçe versiyon: [README.tr.md](README.tr.md)

---

> ### 🎮 Live
>
> **URL:** [https://harfiyen.furkantekkartal.com](https://harfiyen.furkantekkartal.com) · no login
>
> Built on New Year's Eve 2026 for a group of five friends. The player names in the screenshots are examples.

---

![Setup](images/01-setup.png)

## How a game goes

1. **Setup:** pick 1–6 players and type their names, choose the categories (Music, Film & TV, Art & Literature, General Knowledge), the difficulty (1–5), how answers are given and the time per player (2–5 minutes, 3 by default).
2. **Turn screen:** the next player's name fills the TV. The host presses <kbd>Space</kbd> when they are ready and their clock starts.
3. **The wheel:** the current letter glows, the clue is shown large, the answer stays hidden.
   - Right answer → the letter turns green and the same player goes on.
   - Wrong answer → the letter turns red, the correct answer is shown, and the turn passes on.
   - Pass → the letter turns purple, comes back on the next lap, and the turn passes on.
   - A player's clock only runs during their own turn.
4. A player is out when their time runs out or their wheel is finished. The game ends when everyone is out: most right answers wins, fewer wrong answers breaks a tie.

![Turn screen](images/02-turn.png)
![Playing](images/03-game.png)

## Answering

- **Typed:** the answer box is always focused; type and press <kbd>Enter</kbd>. Small typos, upper/lower case and Turkish letters (Ç=C, Ş=S, Ğ=G, İ=I, Ö=O, Ü=U) are forgiven, and a surname alone is enough ("Yılmaz" for Cem Yılmaz). A word that already appears in the clue does not count on its own.
- **Spoken (Chrome / Edge):** with the microphone allowed, saying the right answer turns the letter green by itself; saying "pas" passes. Whatever else is heard is written into the box, so <kbd>Enter</kbd> settles it.
- **Read aloud:** the letter and the clue are read out in Turkish, and the clock waits while it reads. What the speakers say is filtered out of what the microphone hears.
- **Difficulty 1–5:** every clue carries a level; a game deals the clues closest to the chosen level.

## Host keys (typed mode)

| Key | Action |
|---|---|
| <kbd>Enter</kbd> | Check the typed answer |
| <kbd>Tab</kbd> or "pas" | Pass |
| <kbd>↑</kbd> / <kbd>↓</kbd> | Count as right / wrong (host's call) |
| <kbd>Ctrl+Z</kbd> | Undo the last call |
| <kbd>Esc</kbd> | Pause |

## Host keys (host-only mode)

| Key | Action |
|---|---|
| <kbd>D</kbd> | Right |
| <kbd>Y</kbd> | Wrong |
| <kbd>P</kbd> | Pass |
| <kbd>Space</kbd> | Show / hide the answer (the clock stops while it is shown) · start the next turn |
| <kbd>G</kbd> | Undo the last call |
| <kbd>Esc</kbd> | Pause (resume, end the game, back to setup) |
| <kbd>F</kbd> / <kbd>M</kbd> | Fullscreen / sound |

Every key also has an on-screen button, so a mouse works too.

![Right answer](images/04-correct.png)
![Answer shown](images/05-answer-shown.png)
![Wrong answer](images/06-wrong.png)

## Host screen

The answer is hidden on the TV. If the laptop's screen is *extended* to the TV instead of mirrored, **Host screen ↗** opens a second window that stays on the laptop: it shows the clue with its answer and has the same Right / Wrong / Pass buttons. The two windows talk through the browser's `BroadcastChannel`, so no server is involved.

![Later in the game](images/07-later.png)

## Questions

- **551 clues** in Turkish across four categories, every letter of the Turkish alphabet covered at least three times per category. Letters such as Ğ, I, Ö and Ü use "contains" clues where few words start with them.
- Levels 1–5, most of them easy to medium: well-known Turkish and international songs, films, series, books, painters, places and everyday facts.
- When the wheels are dealt, a clue never sits on the same wheel as another clue that gives its answer away.
- The browser remembers which clues were used, so a rematch deals fresh ones first.

![Results](images/08-results.png)
![All answers](images/09-answers.png)

## Under the hood

- One static page (`index.html` + `sorular.js`), plain JavaScript, no build step, no dependencies. Sounds are synthesised with the Web Audio API.
- The game state is saved to `localStorage` every few seconds: a refresh or a closed tab resumes where it left off.
- Served by an `nginx:alpine` container behind the furkantekkartal.com gateway (project 24).
