# Honey Tilt

A word game played with pinball flippers on ModRetro Chromatic and Game Boy Color. Hit the letter bumpers to spell a word, then sink the ball into the red BANK cup. Each hive has seven letters. The gold center belongs in every word.

**[Download the Honey Tilt ROM](HoneyTilt/build/HoneyTilt.gbc?raw=true)**

![Honey Tilt gameplay showing the flippers spelling BALL and shooting the BANK cup](media/bank-shot.gif)

## First ball

Press **Start**, choose **Brass Arcade**, and press **A**. Try **BALL**. Aim with Left or Right and press A for each shot. Hit B, A, then L twice. Press **Down** to aim at BANK and tap **A** while the needle is clear of the red ends. A rim shot leaves your letters in place for another try.

**Hold Select for about a third of a second to nudge the cabinet.** The table shakes, the returning ball gets a sideways kick, and the six outer letters move to new bumpers. The gold center, your word and your score stay put. If a shot is on its way to an outer letter, it collects that letter before the shuffle. [Watch a nudge](media/shuffle.gif)

| Control | On the table |
| --- | --- |
| Left / Right | Aim around the table |
| Up / Down | Aim at the gold center / BANK |
| A | Shoot or queue the next shot |
| B | Erase one letter. Hold to clear the word |
| Tap Select | Open the word ledger |
| Hold Select | Nudge and shuffle |
| Start | Pause, open the field guide, or change hives |

## Scorecard

Four-letter words earn one point. Longer words earn one point per letter. A pangram uses all seven letters and adds seven points. A bank shot timed in the gold zone adds two more. Each word scores once per hive.

Eight different words earn a hive medal. The tables hold 928 word entries across eight hives. The cartridge saves your banked words, score and last hive automatically.

## Where to play

On a Chromatic, use a compatible homebrew cartridge that supports MBC5 and battery-backed save RAM. In a Game Boy Color emulator, open the downloaded ROM and enable battery saves.

To use the included browser player, serve the repository root with a static HTTP server and open its `web/` directory. Enter starts the game. Use the arrow keys to aim, Z to flip, X to erase, and P or Shift for Select. The player keeps battery saves in your browser.

## License and credits

The original software uses PolyForm Noncommercial 1.0.0. The original game artwork, puzzles, text, screenshots and documentation use CC BY-NC 4.0. The word banks include a modified selection from SCOWL. [License](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)
