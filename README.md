# Honey Tilt

**Word pinball for ModRetro Chromatic and Game Boy Color.** Flip the ball into letter bumpers to spell a word, then sink it in the red BANK cup to score it. Each hive has seven letters, and the gold center belongs in every word.

**[Play in your browser](https://gastevens.github.io/your-honey-tilt/)** · [Game Boy Color ROM (.gbc)](HoneyTilt/build/HoneyTilt.gbc?raw=true)

<img src="media/title.png" width="320" alt="The Honey Tilt title screen. A bee with green wings hovers over the words Honey Tilt and a Press Start button."> <img src="media/bank-shot.gif" width="320" alt="The flippers spell BALL one bumper at a time, then the ball is shot into the BANK cup to score the word.">

## What's inside

- **Eight hives** of seven letters each, with 928 accepted words between them.
- **A real table.** The ball rides the flippers, rattles off the bumpers and comes back to you. You can line up your next shot while it returns.
- **A timing gauge** on every bank shot. Land the needle in the gold for two extra points, or hit the rim and keep your word for another try.
- **The nudge.** Hold Select to shake the cabinet and reshuffle the six outer letters when you're stuck.
- **A word ledger** for every hive, a medal for eight words and an automatic save after every bank.

## First ball

Press **Start**, choose **Brass Arcade** and press **A**. Try **BALL**. Aim with Left or Right and press A for each shot: hit B, A, then L twice. Press **Down** to aim at BANK and tap **A** while the needle is clear of the red ends.

**Hold Select for about a third of a second to nudge the cabinet.** The table shakes, the returning ball gets a sideways kick, and the six outer letters move to new bumpers. The gold center, your word and your score stay put. If a shot is already on its way to an outer letter, it collects that letter before the shuffle.

<img src="media/shuffle.gif" width="320" alt="The player holds Select. The cabinet shakes, the six outer letters trade places, and the next shot hits a letter in its new spot.">

| On the table | Game Boy | Keyboard |
| --- | --- | --- |
| Aim around the table | Left / Right | Arrow keys or A / D |
| Aim at the gold center / BANK | Up / Down | Arrow keys or W / S |
| Shoot, or queue the next shot | A | Z or J |
| Erase one letter. Hold to clear the word | B | X or K |
| Open the word ledger | Tap Select | Tap P or Shift |
| Nudge and shuffle | Hold Select | Hold P or Shift |
| Pause, read the field guide or change hives | Start | Enter |

On a phone, the browser player shows touch buttons under the screen.

## Scorecard

| Word | Points |
| --- | --- |
| Four letters | 1 |
| Five letters or more | 1 per letter |
| Pangram, all seven letters | +7 |
| Bank shot in the gold zone | +2 |

Each word scores once per hive. Eight different words earn the hive's medal, and you can keep going to fill the whole ledger. The cartridge saves your banked words, score and last hive on its own. A word only counts once it's banked.

## Get it running

- **Browser.** [Play here](https://gastevens.github.io/your-honey-tilt/). Nothing to install. Saves stay in that browser.
- **ModRetro Chromatic or Game Boy Color.** Put `HoneyTilt.gbc` on a homebrew cartridge that supports MBC5 and battery-backed save RAM. Back up any save on the cartridge first, since writing a ROM can erase it.
- **Emulator.** Open `HoneyTilt.gbc` as a Game Boy Color game and turn on battery saves.

To run the browser player locally, serve the repository root with any static HTTP server, such as `python3 -m http.server`, and open `/web/`.

## License and credits

The original software uses PolyForm Noncommercial 1.0.0. The original game artwork, puzzles, text, screenshots and documentation use CC BY-NC 4.0. The word banks are a modified selection from SCOWL. [License](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)

Honey Tilt is one of the games in [The Color Pages](https://gastevens.github.io/the-color-pages/).
