# Honey Tilt

**Word pinball for ModRetro Chromatic and Game Boy Color.** Flip the ball into letter bumpers to spell a word, then sink it in the red BANK cup to score it. Each hive has seven letters, and the gold center belongs in every word.

**[Play in your browser](https://gastevens.github.io/your-honey-tilt/)** · [Game Boy Color ROM (.gbc)](HoneyTilt/build/HoneyTilt.gbc?raw=true)

<img src="media/title.png" width="320" alt="The Honey Tilt title screen. A bee with green wings hovers over the words Honey Tilt and a Press Start button."> <img src="media/live-pinball.gif" width="320" alt="Live pinball on the Brass Arcade table, with a spring plunger, independent flippers and seven letter bumpers.">

## What's inside

- **Eight hives** of seven letters each, with 928 accepted words between them.
- **A daily hive** that turns over at midnight on the cartridge clock, with 366 hives of its own.
- **Live pinball** with a spring plunger, two independent flippers, rubber slings, letter bumpers and a center drain.
- **A bump and a tilt.** Shove the table to save a ball, but not too often.
- **A scramble** that moves the six outer letters to new bumpers.
- **Three ranks** for every hive: Hive Cleared, Gold Hive and Queen Bee. There is no time limit.
- **Auto-catch** for lining up one letter at a time, and a **black and white** mode. The cartridge remembers both.
- **A ledger** for each hive and an automatic save after every bank.

## First ball

Choose **Brass Arcade** and press A. Hold A to pull the spring back and release to launch. Use D-pad Left for the left flipper and A for the right flipper. Change when you flip to change the shot.

Try **BALL**. Press Right or tap B until B lights up, then hit B with the ball. Light the gold A and hit it. Light L and hit it twice. Once you have four letters, shoot the red BANK cup to submit. The lamp steps clockwise from the gold center around the ring and ends on the cup, where it turns off letter collection. If the ball drains, the next ball gets the same draft.

| On the table | Game Boy | Keyboard |
| --- | --- | --- |
| Pull and release the plunger | Hold and release A | Hold and release Z or J |
| Left flipper | D-pad Left | Left arrow or A |
| Right flipper | A | Z or J |
| Light the next lamp | Right or tap B | Right arrow, or tap X or K |
| Light the previous lamp | Down | Down arrow |
| Bump the table | Up | Up arrow |
| Scramble the outer letters | Hold B | Hold X or K |
| Erase one letter / clear the word | Tap / hold Select | Tap / hold P or Shift |
| Pause, read the ledger or field guide, change modes | Start | Enter |

Either thumb can move the lamp, so you can hold a ball on one flipper and choose a letter with the other hand.

**Up bumps the cabinet.** A loose ball is shoved up the table and a little toward the nearer flipper. A mark beside your word shows a warm table, and two marks mean the next bump will tilt it. A tilt kills the flippers until the ball drains and costs you the word you were spelling. The table cools in about three seconds.

**Hold B for about a third of a second to scramble.** All six outer letters move to new bumpers and the ball is left alone. The gold letter and your word stay put, and the lamp follows its letter.

**Prefer auto-catch?** Choose it with Up or Down on the hive selection screen, or switch in the pause menu. A returning ball settles on a flipper. Use Left or Right to aim, Up for the required letter, Down for BANK and A to shoot. A bank shot in the gold timing zone adds two points, and a rim-out leaves the word on the table. Auto-catch keeps its own buttons: B erases, a tap of Select opens the ledger, and a hold of Select nudges and shuffles.

**Black and white.** Choose Full Color in the pause menu to switch the whole game to greys, and choose it again to switch back.

On a phone, the browser player shows touch buttons under the screen.

## Daily hive

Press Left from the first hive, or Right from the last, to open the daily hive. There is a different hive for each of 366 days, each with seven letters, 20 to 50 words and at least one word that uses all seven.

On a cartridge with a clock, the game asks for the date and time once. Left and Right move between the fields, Up and Down change one, and A saves. From then on a new hive opens at midnight. Left and Right step back through earlier days, Up and Down move a week, and tomorrow stays closed. Select opens the clock again if it needs correcting.

With no clock, the same screen lets you choose any day and remembers the last one you played. The browser player takes the date from your device each time it starts, so there is nothing to set.

The daily hive keeps its own words, score and ranks for one day at a time. Starting a different day asks first, then drops the earlier day's game.

## Scorecard

| Word | Points |
| --- | --- |
| Four letters | 1 |
| Five letters or more | 1 per letter |
| Pangram, all seven letters | +7 |
| Auto-catch bank shot in the gold zone | +2 |

Each word scores once per hive. A word only counts once it's banked.

| Rank | Earned at |
| --- | --- |
| Hive Cleared | 15% of the hive's points |
| Gold Hive | 40% of the hive's points |
| Queen Bee | Every word in the hive |

The hive card shows your points against the hive's total and the next goal. The cartridge saves your banked words, score and last hive on its own.

## Get it running

- **Browser.** [Play here](https://gastevens.github.io/your-honey-tilt/). Nothing to install. Saves stay in that browser.
- **ModRetro Chromatic or Game Boy Color.** Put `HoneyTilt.gbc` on a homebrew cartridge that supports MBC3 with battery-backed save RAM. A cartridge with a real-time clock turns the daily hive over by itself, and one without still plays every hive. Back up any save on the cartridge first, since writing a ROM can erase it.
- **Emulator.** Open `HoneyTilt.gbc` as a Game Boy Color game and turn on battery saves. Turn on the emulated cartridge clock if your emulator has one.

To run the browser player locally, serve the repository root with any static HTTP server, such as `python3 -m http.server`, and open `/web/`.

## License and credits

The original software uses PolyForm Noncommercial 1.0.0. The original game artwork, puzzles, text, screenshots and documentation use CC BY-NC 4.0. The word banks are a modified selection from SCOWL. [License](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)

Honey Tilt is one of the games in [The Color Pages](https://gastevens.github.io/the-color-pages/).
