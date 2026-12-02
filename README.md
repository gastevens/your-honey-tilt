# Honey Tilt

**Word pinball for ModRetro Chromatic and Game Boy Color.** Flip the ball into letter bumpers to spell a word, then sink it in the red BANK cup to score it. Each hive has seven letters, and the gold center belongs in every word.

**[Play in your browser](https://gastevens.github.io/your-honey-tilt/)** · [Game Boy Color ROM (.gbc)](HoneyTilt/build/HoneyTilt.gbc?raw=true)

<img src="media/title.png" width="320" alt="The Honey Tilt title screen. A bee with green wings hovers over the words Honey Tilt and a Press Start button."> <img src="media/live-pinball.gif" width="320" alt="Live pinball on the Brass Arcade table, with a spring plunger, independent flippers and seven letter bumpers.">

## What's inside

- **Eight hives** of seven letters each, with 928 accepted words between them.
- **Live pinball** with a spring plunger, two independent flippers, rubber slings, letter bumpers and a center drain.
- **Auto-catch** for lining up one letter at a time. The cartridge remembers your preferred mode.
- **A cabinet nudge** that bumps the ball and reshuffles all six outer letters.
- **A ledger** for each hive, a medal for eight words and an automatic save after every bank.

## First ball

Choose **Brass Arcade** and press A. Hold A to pull the spring back and release to launch. Use D-pad Left for the left flipper and A for the right flipper. Change when you flip to change the shot.

Try **BALL**. Press Right or Up until B lights up, then hit B with the ball. Light the gold A and hit it. Light L and hit it twice. Once you have four letters, shoot the red BANK cup to submit. Down turns off letter collection while you aim for the cup. If the ball drains, the next ball gets the same draft.

| On the table | Game Boy | Keyboard |
| --- | --- | --- |
| Pull and release the plunger | Hold and release A | Hold and release Z or J |
| Left flipper | D-pad Left | Left arrow or A |
| Right flipper | A | Z or J |
| Light the next / previous letter | Right / Up | Right / Up arrow |
| Select BANK | Down | Down arrow |
| Erase one letter / clear the word | Tap / hold B | Tap / hold X or K |
| Open the ledger / nudge and shuffle | Tap / hold Select | Tap / hold P or Shift |
| Pause, read the field guide or change modes | Start | Enter |

**Hold Select for about a third of a second to nudge.** A loose ball gets a sideways kick, and every outer letter moves to a different bumper. The required gold letter and the word you’ve spelled stay put.

**Prefer auto-catch?** Choose it with Up or Down on the hive selection screen, or switch in the pause menu. A returning ball settles on a flipper. Use Left or Right to aim, Up for the required letter, Down for BANK and A to shoot. A bank shot in the gold timing zone adds two points. A rim-out leaves the word on the table.

On a phone, the browser player shows touch buttons under the screen.

## Scorecard

| Word | Points |
| --- | --- |
| Four letters | 1 |
| Five letters or more | 1 per letter |
| Pangram, all seven letters | +7 |
| Auto-catch bank shot in the gold zone | +2 |

Each word scores once per hive. Eight different words earn the hive's medal, and you can keep going to fill the whole ledger. The cartridge saves your banked words, score and last hive on its own. A word only counts once it's banked.

## Get it running

- **Browser.** [Play here](https://gastevens.github.io/your-honey-tilt/). Nothing to install. Saves stay in that browser.
- **ModRetro Chromatic or Game Boy Color.** Put `HoneyTilt.gbc` on a homebrew cartridge that supports MBC5 and battery-backed save RAM. Back up any save on the cartridge first, since writing a ROM can erase it.
- **Emulator.** Open `HoneyTilt.gbc` as a Game Boy Color game and turn on battery saves.

To run the browser player locally, serve the repository root with any static HTTP server, such as `python3 -m http.server`, and open `/web/`.

## License and credits

The original software uses PolyForm Noncommercial 1.0.0. The original game artwork, puzzles, text, screenshots and documentation use CC BY-NC 4.0. The word banks are a modified selection from SCOWL. [License](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)

Honey Tilt is one of the games in [The Color Pages](https://gastevens.github.io/the-color-pages/).
