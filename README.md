# Inkspring

**A straightforward GBC port of Wordle, if Wordle was a mash-up of NBA Jam, Doom, and Mortal Kombat.**

**[Play in your browser](https://gastevens.github.io/your-inkspring/)** · [Game Boy Color ROM (.gbc)](https://github.com/gastevens/your-inkspring/releases/latest/download/Inkspring.gbc) · [Analogue Pocket (.pocket)](https://github.com/gastevens/your-inkspring/releases/latest/download/Inkspring.pocket)

<img src="verification/title.png" width="320" alt="Inkspring title screen: 5 letters, 6 guesses"> <img src="verification/streak.gif" width="320" alt="Three scoring guesses in a row. A heating-up callout appears and flames flicker around the selected key.">

Five letters, six guesses. Then the announcer shows up, the keyboard catches fire, and somebody gets uppercut onto spikes.

## What's inside

- **Daily Puzzle.** One word a day, shared by four profiles on the cartridge. Pick the day yourself with Left and Right, so a cartridge without a clock never gets stuck.
- **Marathon.** Keep solving until you miss. Every solve raises the multiplier.
- **Time Attack.** 3, 5 or 10 minutes. A horn and a bouncing basketball call time.
- **Wordle Kombat.** Climb a mountain of enemies with four health and a fast clock. Hidden until you [unlock it](#wordle-kombat).
- **Deathmatch.** Duel the computer or a friend over a link cable, with rockets, keycards and a finishing move.
- **Arcade commentary.** “He's heating up!” “He's on fire!” “BOOM SHAKALAKA!”
- **Turbo**, four original chiptune tracks, a Scorebook, a stats page and a few secrets.
- **Edition badges.** The title screen collects them as you find the game's [secrets](#secrets).

## How to play

Guess a five-letter word. **Mint** means the letter is in the right place, **gold** means right letter, wrong place, and **slate** means no. Each clue has its own shape as well as its color. The game accepts 17,525 guesses and draws answers from 2,668 everyday words.

| Button | On the board |
| --- | --- |
| D-pad | Move around the keyboard. Tap a direction twice and hold for Turbo. |
| A | Type the letter. |
| B | Erase. |
| Start | Submit. A word that isn't in the list costs no guess. |
| Select | Turbo: a faster red cursor while the meter lasts. |
| Select + Start | Game menu, with the full guide under **How to play**. |

In the browser: arrow keys, **Z** for A, **X** for B, **Enter** for Start, **Shift** for Select.

## Scoring

| You find | Points | Each extra one on the same guess |
| --- | --- | --- |
| A new Misplaced letter | 10 | +0.25× |
| A new Correct position | 20 | +0.5× |

Score on consecutive guesses and the chain multiplies the line again, from ×1 up to ×2. The third scoring guess in a row brings **“He's heating up!”** and sets the key on fire. The fourth brings **“He's on fire!”**

Solve words back to back for the streak callouts: **“BOOM SHAKALAKA!”** at three, **“CAN'T MISS!”** at five, **“OUT OF HIS MIND!”** at seven and **“FATALITY!”** at ten.

Beside the board, your score rolls up on an LCD strip in the mode's color. A letter tile marks your guess and a bolt marks your streak.

<img src="verification/sidebar-score.gif" width="320" alt="Time Attack with the clock in a coral header. Each scoring guess rolls the digits on the LCD strip up to the new total.">

When a run ends, the game counts out your tally against a par score. Beat par and the line turns gold. The **Scorebook** keeps one best per player per table, and its last page shows your stats.

<img src="verification/buzzer-ball.gif" width="320" alt="The Time Attack clock reaches zero, a horn sounds and a basketball bounces across the board.">

## Wordle Kombat

A new cartridge hides this mode. There are two ways to open it:

1. **Earn it.** Solve ten words in Time Attack on one profile.
2. **Konami code.** On the title screen press **↑ ↑ ↓ ↓ ← → ← → B A**, then **Start**. This opens it for every profile.

After that, press **B** on the title screen or pick it from the mode list.

<img src="verification/konami-code.gif" width="320" alt="The code is entered on the title screen. A new line appears: B, Wordle Kombat."> <img src="verification/kombat-climb.gif" width="320" alt="A Kombat square. A wasted guess costs a health lamp, the solved word finishes the imp, and the view climbs to the next enemy.">

- **Four health.** A guess with no clues costs one. A newly found letter gives one back.
- **Every puzzle is an enemy.** Each letter you lock in knocks out one of its five lamps. Solve the word for the fatality: the splits, a low punch, and a fall onto the spikes.
- **Eight squares to the summit.** Each one adds a handicap: no healing, five guesses, heavy hits, a faster clock, no Turbo.
- **The boss.** **THE EDITOR** waits at the top with a dark keyboard that shows no clues.
- **Bigger numbers.** Clues pay double, and chains run to ×3 on a pinball score panel.
- **Lose all four health** and the enemy returns the favor.

Clear the summit and a harder mountain begins.

## Deathmatch

Race a rival through the same words on one clock. Always available.

- **Computer rival.** Easy, Normal or Hard. Works on one handheld and in the browser.
- **Link cable.** One player hosts, the other joins. Both consoles need the same version of Inkspring.

Set the clock (3, 5 or 10 minutes) and the goal (first to 5, 7, 10 or 20 words). Reach the goal first, lead on points at the buzzer, or outlive your rival.

- **Shove.** Every scoring guess types a stray letter into your rival's row.
- **Keycards and doors.** Play a framed letter to pocket its card. Play a door of the same color to fire.

  | Card | Weapon | Effect on your rival |
  | --- | --- | --- |
  | Yellow | Laser | Every clue reads Misplaced for five seconds. |
  | Purple | Rocket | One solved word comes off their count. |
  | Orange | Shotgun | Their typed letters are erased. |

- **Five health.** Each weapon hit takes one. The fifth is fatal. Play a green **orb** letter to heal.
- **Finish it.** The winner picks the ending: **Up** for the head rip, **Down** for the spike pit, **Left** for a baby, **Right** for a rainbow.

<img src="verification/climb/versus/versus-shove.gif" width="656" alt="Two consoles side by side. A scoring guess on one types an unwanted letter into the other player's row."> <img src="verification/climb/versus/versus-fatality-head.gif" width="656" alt="Two fighters on a bridge at night. The match ends, the winner picks an ending and FATALITY appears.">

If a shove keeps sending your guess early, set **Settings → Start** to two taps. The link-cable mode has been tested on linked emulators, not yet over a real cable.

## Secrets

Some profile names change who you play as in Wordle Kombat and Deathmatch. There are six. We're not saying which.

The cartridge also keeps score of what you've found. Three badges get slapped over the title logo, and they stay for good:

- **Tournament Edition** for giving a profile one of the secret names.
- **BFG Edition** for winning a Deathmatch, against a friend or the computer.
- **Ultimate Edition** for opening Wordle Kombat.

<img src="verification/edition-badges.png" width="320" alt="The title screen with three badges over the logo: a red Tournament Edition banner, steel BFG Edition letters and a gold Ultimate Edition medallion.">

## Get it running

- **Browser.** [Play here](https://gastevens.github.io/your-inkspring/). Profiles and scores stay in that browser.
- **ModRetro Chromatic or Game Boy Color.** Put `Inkspring.gbc` on a flash cartridge with MBC3 and battery-backed save RAM. A rewritable Chromatic cartridge can be flashed over USB-C with the ModRetro Chromatic plugin for Codex. Back up any save on the cartridge first.
- **Emulator.** Open `Inkspring.gbc` as a Game Boy Color game and keep its save file. Playtested in PyBoy. [SameBoy](https://sameboy.github.io/) works too.
- **Analogue Pocket.** Copy `Inkspring.pocket` to a `GB Studio` folder on the microSD card, then open **Tools → GB Studio → Play Creations**. [GB Studio's Pocket guide](https://www.gbstudio.dev/docs/build#build-for-pocket)

The ROM is 256 KiB, MBC3 with 32 KiB of save RAM. With a real-time clock on the cartridge the Daily Puzzle rolls over by itself. Without one, and on the Pocket build, set the date under **Settings → Local calendar**. **Settings** also has sound options and profile tools.

## Credits

Words come from SCOWL 2020.12.07. [Credits and permission notices](lexicon/SCOWL-Copyright.txt)

Built with GB Studio, GBVM and GBDK. Starter artwork by Eric Provencher. [GB Studio](Inkspring/LICENSE) · [GBVM](licenses/GBVM-MIT.txt) · [GBDK](licenses/GBDK-GPL-2.0-linking-exception.txt) · [Starter artwork](licenses/ModRetro-Starter-Art-MIT.txt) · [Browser player](licenses/GB-Studio-Web-MIT.txt)

The callouts tip their hat to Tim Kitzrow's work on NBA Jam, drawing on a [collection of NBA Jam commentary](https://lastingquotes.com/quote-collections/nba-jam-quotes/). [Interview with Tim Kitzrow on Gameplay](https://lawson.media/shows/gameplay/episodes/tim-kitzrow-nba-jam-boomshakalaka)
