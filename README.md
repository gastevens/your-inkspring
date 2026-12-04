# Inkspring

**A straightforward GBC port of Wordle, if Wordle was a mash-up of NBA Jam, Doom, and Mortal Kombat.**

**[Play in your browser](https://gastevens.github.io/your-inkspring/)** · [Game Boy Color ROM (.gbc)](https://github.com/gastevens/your-inkspring/releases/latest/download/Inkspring.gbc) · [Analogue Pocket (.pocket)](https://github.com/gastevens/your-inkspring/releases/latest/download/Inkspring.pocket)

<img src="verification/title.png" width="320" alt="Inkspring title screen: 5 letters, 6 guesses"> <img src="verification/modes/time-attack.gif" width="320" alt="Four scoring guesses in a row in Time Attack. The callouts go from heating up to on fire and flames flicker around the selected key.">

Five letters, six guesses. Then the announcer shows up, the keyboard catches fire, and somebody gets uppercut onto spikes.

## What's inside

| | Mode | |
| :---: | --- | --- |
| <img src="verification/art/mode-daily.png" alt="Daily Puzzle icon"> | **Daily Puzzle** | One word a day, shared by four profiles on the cartridge. Pick the day yourself with Left and Right, so a cartridge without a clock never gets stuck. |
| <img src="verification/art/mode-marathon.png" alt="Marathon icon"> | **Marathon** | Keep solving until you miss. Every solve raises the multiplier. |
| <img src="verification/art/mode-time-attack.png" alt="Time Attack icon"> | **Time Attack** | 3, 5 or 10 minutes. A horn and a bouncing basketball call time. |
| <img src="verification/art/mode-kombat.png" alt="A red health lamp"> | **Wordle Kombat** | Climb a mountain of enemies with four health and a fast clock. Hidden until you [unlock it](#wordle-kombat). |
| <img src="verification/art/mode-deathmatch.png" alt="Deathmatch icon"> | **Deathmatch** | Duel the computer or a friend over a link cable, with rockets, keycards and a finishing move. |
| <img src="verification/art/mode-scorebook.png" alt="Scorebook icon"> | **Scorebook** | One best per player per table, plus a stats page. |

Around the modes: arcade commentary (“He's heating up!” “He's on fire!” “BOOM SHAKALAKA!”), **Turbo**, four original chiptune tracks, a few [secrets](#secrets) and the edition badges you earn for finding them.

<img src="verification/modes/daily.gif" width="320" alt="Daily Puzzle. The day picker steps back and forward, three guesses solve the word and the result screen counts the score."> <img src="verification/modes/marathon.gif" width="320" alt="Marathon. Two words are solved back to back and the multiplier rises.">

## How to play

Guess a five-letter word. Each clue has its own shape as well as its color.

| <img src="verification/art/clue-correct.png" alt="A mint tile with a tick in the corner"> | <img src="verification/art/clue-misplaced.png" alt="A gold tile with a slash in the corner"> | <img src="verification/art/clue-absent.png" alt="A slate tile with a bar in the corner"> |
| :---: | :---: | :---: |
| **Correct**<br>Right letter, right place | **Misplaced**<br>Right letter, wrong place | **Absent**<br>Not in the word |

**Black and white.** Set **Settings → Screen** to **B&W** and the whole game is drawn in grays. The clues still stand apart by how dark the tile is: a letter not in the word is pale with a faded letter, a letter in the wrong place is mid gray, and a letter in the right place is black with a white letter.

<img src="verification/black-and-white/color-vs-black-and-white.png" width="656" alt="Four screens in color above the same four in black and white: the title, the mode list, Settings with the Screen row, and a Marathon board where the clues are told apart by shade.">

The game accepts 17,525 guesses and draws answers from 2,668 everyday words.

| Button | On the board |
| :---: | --- |
| <img src="verification/art/button-dpad.png" alt="D-pad"> | Move around the keyboard. Tap a direction twice and hold for Turbo. |
| <img src="verification/art/button-a.png" alt="A button"> | Type the letter. |
| <img src="verification/art/button-b.png" alt="B button"> | Erase. |
| <img src="verification/art/button-start.png" alt="Start"> | Submit. A word that isn't in the list costs no guess. |
| <img src="verification/art/button-select.png" alt="Select"> | Turbo: a faster red cursor while the meter lasts. |
| <img src="verification/art/button-select.png" alt="Select"> <img src="verification/art/button-start.png" alt="Start"> | Game menu, with the full guide under **How to play**. |

In the browser: arrow keys, **Z** for A, **X** for B, **Enter** for Start, **Shift** for Select.

## Scoring

| You find | Points | Each extra one on the same guess |
| --- | --- | --- |
| A new Misplaced letter | 10 | +0.25× |
| A new Correct position | 20 | +0.5× |

Score on consecutive guesses and the chain multiplies the line again, from ×1 up to ×2.

| | |
| :---: | --- |
| <img src="verification/art/fire-key.png" alt="A keyboard key wrapped in flames"> | **On fire.** The third scoring guess in a row brings **“He's heating up!”** and lights the key. The fourth brings **“He's on fire!”** |
| <img src="verification/art/turbo.png" alt="The Turbo meter"> | **Turbo.** Hold Select and the cursor turns red and fast until the meter runs dry. |
| <img src="verification/art/guess-tile.png" alt="Letter tile symbol"> | **Guess count** for the word you are on. |
| <img src="verification/art/streak-bolt.png" alt="Lightning bolt symbol"> | **Streak** of words solved back to back. |

Solve words back to back for the streak callouts: **“BOOM SHAKALAKA!”** at three, **“CAN'T MISS!”** at five, **“OUT OF HIS MIND!”** at seven and **“FATALITY!”** at ten.

The announcer has no recorded voice. Each of his lines is sung as a short melody with the rhythm and rise and fall of the words. He calls every scoring guess (“Count it!” “Nothing but ink!”), the streak callouts and the fatality, and he has a few words for a guess that scores nothing (“Puts up a brick!”).

Beside the board, your score rolls up on an LCD strip in the mode's color.

<img src="verification/sidebar-score.gif" width="320" alt="Time Attack with the clock in a coral header. Each scoring guess rolls the digits on the LCD strip up to the new total."> <img src="verification/modes/turbo.gif" width="320" alt="Turbo. The cursor turns red and races across the keyboard while the meter drains.">

When a run ends, the game counts out your tally against a par score. Beat par and the line turns gold. The **Scorebook** keeps one best per player per table, and its last page shows your stats.

<img src="verification/buzzer-ball.gif" width="320" alt="The Time Attack clock reaches zero, a horn sounds and a basketball bounces across the board.">

## Wordle Kombat

A new cartridge hides this mode. There are two ways to open it:

1. **Earn it.** Solve ten words in Time Attack on one profile.
2. **Konami code.** On the title screen press **↑ ↑ ↓ ↓ ← → ← → B A**, then **Start**. This opens it for every profile.

After that, press **B** on the title screen or pick it from the mode list.

<img src="verification/konami-code.gif" width="320" alt="The code is entered on the title screen. A new line appears: B, Wordle Kombat."> <img src="verification/modes/kombat.gif" width="320" alt="A Kombat square. A wasted guess costs a health lamp, the solved word finishes the imp, and the view climbs to the next enemy.">

| | |
| :---: | --- |
| <img src="verification/art/kombat-health.png" alt="Four health lamps, three lit red"> | **Four health.** A guess with no clues costs one. A newly found letter gives one back. Lose all four and the enemy returns the favor. |
| <img src="verification/art/enemy-lamps.png" alt="Five yellow enemy lamps"> | **Every puzzle is an enemy.** Each letter you lock in knocks out one of its five lamps. Solve the word for the fatality: the splits, a low punch, and a fall onto the spikes. |

- **Hits land.** Losing health whites the screen out for an instant, washes it red for a third of a second, shakes it and draws a grunt from the marine. In black and white the wash is white.
- **Eight squares to the summit.** Each one adds a handicap: no healing, five guesses, heavy hits, a faster clock, no Turbo.
- **The boss.** **THE EDITOR** waits at the top with a dark keyboard that shows no clues.
- **Bigger numbers.** Clues pay double, and chains run to ×3 on a pinball score panel.

<img src="verification/kombat/mountain.png" width="320" alt="The start of a climb. The score panel shows the mountain with a marker on square 1 and the trail of squares up to the summit."> <img src="verification/kombat/enemies.png" alt="The faces on the mountain: an imp, a skull in a hard hat, a cyclops, an ink fiend and THE EDITOR.">

Clear the summit and a harder mountain begins.

## Deathmatch

Race a rival through the same words on one clock. Always available.

- **Computer rival.** Easy, Normal or Hard. Works on one handheld and in the browser.
- **Link cable.** One player hosts, the other joins. Both consoles need the same version of Inkspring.

Set the clock (3, 5 or 10 minutes) and the goal (first to 5, 7, 10 or 20 words). Reach the goal first, lead on points at the buzzer, or outlive your rival.

<img src="verification/modes/deathmatch.gif" width="320" alt="A match against the computer. The rival's face watches from the score panel while a keycard is pocketed and its door fires the shotgun.">

<img src="verification/deathmatch/shove.gif" width="656" alt="Two consoles side by side. A scoring guess on one types an unwanted letter into the other player's row.">

- **Shove.** Every scoring guess types a stray letter into your rival's row. It swings in with a thud and makes your score panel glow.
- **Keycards and doors.** A closed frame on a key is a card. Play that letter to pocket it. An arch in the same color is a door. Play it to fire.

| Color | Card | Door | Weapon | Effect on your rival |
| --- | :---: | :---: | --- | --- |
| **Yellow** | <img src="verification/art/card-yellow.png" alt="Yellow keycard: a closed frame around the key"> | <img src="verification/art/door-yellow.png" alt="Yellow door: an arch around the key"> | Laser | Every clue reads Misplaced for five seconds. |
| **Purple** | <img src="verification/art/card-purple.png" alt="Purple keycard: a closed frame around the key"> | <img src="verification/art/door-purple.png" alt="Purple door: an arch around the key"> | Rocket | One solved word comes off their count. |
| **Orange** | <img src="verification/art/card-orange.png" alt="Orange keycard: a closed frame around the key"> | <img src="verification/art/door-orange.png" alt="Orange door: an arch around the key"> | Shotgun | Their typed letters are erased. |
| **Green** | <img src="verification/art/orb.png" alt="Green orb: a green frame around the key"> | | Orb | None. It heals one of your own health. |

<img src="verification/deathmatch/card.png" width="320" alt="An orange keycard frames the A key on the keyboard."> <img src="verification/deathmatch/door.png" width="320" alt="The card sits in the corner of the score panel and an orange door frames the B key.">

- **Five health.** <img src="verification/art/deathmatch-health.png" alt="Five health lamps"> Each weapon hit takes one. The fifth is fatal.
- **Finish it.** When the match ends, the two fighters face each other on the bridge and the screen says nothing. The winner has five seconds to find an ending.

<details>
<summary>Spoiler: the endings</summary>

| <img src="verification/art/button-dpad.png" alt="D-pad"> | Ending | |
| :---: | --- | --- |
| **Up** | Head rip | <img src="verification/endings/head-rip.gif" width="320" alt="The winner rips the loser's head off. FATALITY."> |
| **Down** | Spike pit | <img src="verification/endings/spike-pit.gif" width="320" alt="An uppercut sends the loser over the rail and onto the spikes. FATALITY."> |
| **Left** | Baby | <img src="verification/endings/baby.gif" width="320" alt="The loser turns into a baby. BABALITY."> |
| **Right** | Rainbow | <img src="verification/endings/rainbow.gif" width="320" alt="A rainbow arcs over both fighters. FRIENDSHIP."> |
| Nothing for five seconds | Victory | <img src="verification/endings/victory.gif" width="320" alt="Nobody presses anything. VICTORY! flashes at the top and both fighters stay standing, the loser still seeing stars."> |

</details>

If a shove keeps sending your guess early, set **Settings → Start** to two taps. The link-cable mode works on real consoles over a real cable.

## Secrets

Name a profile after one of these six and that's who you play as in Wordle Kombat and Deathmatch.

| RAIDEN | HARAMBE | OBRADINN | BILL | PFUNK | DOLLY |
| :---: | :---: | :---: | :---: | :---: | :---: |
| <img src="verification/secrets/raiden.png" alt="Portrait for the profile name RAIDEN"> | <img src="verification/secrets/harambe.png" alt="Portrait for the profile name HARAMBE"> | <img src="verification/secrets/obradinn.png" alt="Portrait for the profile name OBRADINN"> | <img src="verification/secrets/bill.png" alt="Portrait for the profile name BILL"> | <img src="verification/secrets/pfunk.png" alt="Portrait for the profile name PFUNK"> | <img src="verification/secrets/dolly.png" alt="Portrait for the profile name DOLLY"> |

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

The ROM is 256 KiB, MBC3 with 32 KiB of save RAM. With a real-time clock on the cartridge the Daily Puzzle rolls over by itself. Without one, and on the Pocket build, set the date under <img src="verification/art/mode-settings.png" alt="Settings icon"> **Settings → Local calendar**. **Settings** also has sound options, the black and white screen and profile tools, and shows the version number in its heading.

<img src="verification/calendar.gif" width="320" alt="Settings, Local calendar. The year, month and day are stepped with the D-pad and saved with A.">

## Credits

Words come from SCOWL 2020.12.07. [Credits and permission notices](lexicon/SCOWL-Copyright.txt)

Built with GB Studio, GBVM and GBDK. Starter artwork by Eric Provencher. [GB Studio](Inkspring/LICENSE) · [GBVM](licenses/GBVM-MIT.txt) · [GBDK](licenses/GBDK-GPL-2.0-linking-exception.txt) · [Starter artwork](licenses/ModRetro-Starter-Art-MIT.txt) · [Browser player](licenses/GB-Studio-Web-MIT.txt)

The callouts tip their hat to Tim Kitzrow's work on NBA Jam, drawing on a [collection of NBA Jam commentary](https://lastingquotes.com/quote-collections/nba-jam-quotes/). [Interview with Tim Kitzrow on Gameplay](https://lawson.media/shows/gameplay/episodes/tim-kitzrow-nba-jam-boomshakalaka)
