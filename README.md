# Inkspring

Inkspring is a five-letter word game for Game Boy Color and the ModRetro Chromatic. You get six guesses to find the word. Play the daily puzzle, race a five-minute clock, or hand the cartridge to a friend and see who can keep a streak alive.

**[Download for Game Boy Color (.gbc)](https://github.com/gastevens/your-inkspring/releases/latest/download/Inkspring.gbc)** · **[Download for Analogue Pocket (.pocket)](https://github.com/gastevens/your-inkspring/releases/latest/download/Inkspring.pocket)** · [How to play](#how-to-play)

<img src="verification/title.png" width="320" alt="Inkspring title screen with buttons for Play and the guide"> <img src="verification/scoring-rows.png" width="320" alt="The Marathon board shows 53 points and a flaming key after three scoring guesses">

## Load the ROM on a Chromatic

The ROM is 256 KiB and uses MBC3 with a real-time clock and 32 KiB of battery-backed save RAM. The clock advances daily and weekly puzzles while the handheld is off. If your cartridge has no working clock, set the date under **Settings → Local calendar** when you play on a new day.

### Rewritable Chromatic cartridge

1. Download `Inkspring.gbc`. Back up any save you want to keep on the destination cartridge. Flashing replaces the game and can erase its saves.
2. Insert the rewritable cartridge with the Chromatic powered off. Connect a USB-C data cable to your computer and turn on the handheld.
3. Open the folder containing the ROM in Codex with the **ModRetro Chromatic** plugin installed. Ask it to flash `Inkspring.gbc` and check the destination cartridge before approving the write.
4. Keep the handheld connected until the writer finishes. Power it off and on, then press **A** or **Start** at the title screen.

### MicroSD flash cartridge

Copy `Inkspring.gbc` to the microSD card of a Game Boy Color flash cartridge that supports MBC3 and battery-backed save RAM. Follow the cartridge maker’s instructions to eject and install the card. Insert the cartridge with the Chromatic powered off, turn it on and select Inkspring from the cartridge menu.

## Play in a Game Boy Color emulator

Open `Inkspring.gbc` in a Game Boy Color emulator. Choose Game Boy Color if it asks which system to use. Map the D-pad, **A**, **B**, **Start** and **Select** before you play. Keep the emulator’s battery-save file with the ROM so your profiles, scores and unlocks are available next time. The release is playtested in PyBoy. SameBoy is another desktop option. [SameBoy](https://sameboy.github.io/)

## Play on Analogue Pocket

**From the microSD card.** Create a folder named `GB Studio` at the root of the card and copy `Inkspring.pocket` into it. Eject the card from your computer, insert it into the Pocket and choose **Tools → GB Studio → Play Creations → Inkspring**. Set the date in **Settings → Local calendar** when starting a daily or weekly puzzle on a new day. [GB Studio’s Pocket guide](https://www.gbstudio.dev/docs/build#build-for-pocket)

**From a Game Boy Color cartridge.** Put `Inkspring.gbc` on a compatible Game Boy Color flash cartridge with MBC3 and battery-backed RAM. Insert it with the Pocket powered off, turn it on and choose **Play Cartridge**. If your cartridge has a menu, select Inkspring there. A cartridge with a working real-time clock keeps the puzzle calendar current between sessions. [Analogue Pocket cartridge compatibility](https://www.analogue.co/pocket)

## How to play

Press **A** or **Start** to play, or **Select** for the guide. Each of the four profile slots holds a name of up to eight letters and one of six icons. Choose an empty slot, enter a name with the on-screen keyboard, press **Start**, then pick an icon with **A**. The first player also sets the cartridge’s local date and time.

Pick a mode and enter a five-letter word. Each clue has a shape as well as a color. The cartridge accepts **17,525 guesses** and picks its answers from **2,668 words**.

| Clue | Color | Meaning |
| --- | --- | --- |
| Misplaced | Gold | This copy of the letter belongs in a different position. |
| Correct | Mint | This letter is in the right position. |
| Absent | Slate | No copy remains to match this tile. An extra copy can be Absent even if another copy is Correct or Misplaced. |

| Control | On the board |
| --- | --- |
| D-pad | Move the highlight around the keyboard. Hold a direction to repeat. |
| A | Type the highlighted letter. After a puzzle, open the result. |
| B | Erase the last letter. |
| Start | Submit the word. An incomplete or unlisted word costs no guess. |
| Select | Open the game menu. |

## Game modes

| Mode | What counts |
| --- | --- |
| Daily puzzle | All four profiles get the same word for the local date. You can resume an unfinished puzzle. |
| Marathon | Solve as many consecutive words as you can. Running out of guesses ends the run. |
| Time Attack | Solve as many words as you can in 5, 10 or 15 minutes. You can move on after a missed word. The clock keeps running between puzzles and in the menu. |
| Daily high score | Everyone plays the same sequence that day. Each win gives you the choice to play another word or save and leave. A loss ends your attempt. |
| Weekly high score | Play a shared sequence over a Monday–Sunday week. Resume where you left off and compare scores on the cartridge. |

### Points and streaks

Earn **10 points** for each newly discovered Misplaced letter and **20 points** for each newly Correct position. Moving a known Misplaced letter into its Correct position earns the full 20. Revealing another copy of a letter can also earn points. Repeating a clue or finding an Absent tile earns zero.

Each extra new Misplaced tile adds 0.25 to the line multiplier. Each extra new Correct tile adds 0.50. Count the extras separately for each clue type and apply the combined multiplier to the whole line. For example, two new Misplaced tiles earn **25** (20 × 1.25), two new Correct tiles earn **60** (40 × 1.5), and two of each earn **105** (60 × 1.75).

Consecutive scoring lines on the same word multiply that award again. Lines one through five earn **×1, ×1.25, ×1.5, ×1.75 and ×2**. The sixth stays at ×2. Round once to the nearest whole point, with halves rounding up. A valid guess that earns zero breaks the chain. An incomplete or unlisted guess spends no turn and leaves the chain intact.

Scoring guesses cycle through arcade commentary. In the regular modes, only the **third consecutive scoring guess** triggers **“He's heating up!”** and lights a flame around the selected key. A fourth scoring guess brings **“He's on fire!”** and a taller flame. Each new puzzle starts a fresh line chain. The separate **word streak** follows your profile across modes and power cycles. Solve three words in a row for **“BOOM SHAKALAKA!”** and ten for **“FATALITY!”** The ten-word callout returns at each multiple of ten. Running out of guesses resets the word streak.

The **Scorebook** opens on Points. Press **A** to compare Words solved, and use **Left / Right** to change the mode or time limit. Daily and weekly contests bank points on each submitted line. Marathon and Time Attack keep your highest run totals.

Three consecutive guesses in Marathon score 10 points for **CRANE**, 13 for **STARE** and 30 for **FIELD**. The third lights the selected key.

<img src="verification/streak.gif" width="320" alt="The score reaches 53 on the third guess. A heating-up message appears and flames flicker around the D key.">

<details>
<summary>Secret mode — unlock and rules</summary>

Solve ten words in ordinary **Time Attack** on one profile to permanently unlock **Wordle Kombat**. Wins from 5-, 10-, and 15-minute runs all count, including runs you leave early. If you upgrade an older save, the game credits the sum of that profile’s three recorded Time Attack bests, up to ten. Press **B** on the title screen while that profile is active, or choose **Wordle Kombat** from its game menu.

<img src="verification/wordle-kombat-unlock.gif" width="320" alt="The tenth Time Attack solve unlocks Wordle Kombat. The player presses B on the title screen to enter the new mode.">

Pick a time limit and watch the marine in the sidebar. He starts with **3 HP**. An accepted guess with five **Absent** tiles costs 1 HP. Any **Misplaced** or **Correct** tile heals 1 HP, up to 3, even if the clue earned no new points. Health carries into the next word. At zero, the run ends immediately. Rejected guesses cost neither health nor a turn.

<img src="verification/wordle-kombat-game-over.gif" width="320" alt="Three accepted guesses with five Absent tiles each drain the marine’s three health points and end the run.">

The clock runs **1.25% faster**. New Misplaced and Correct clues earn **20 and 40 points**. Each extra clue of the same type adds **50%** or **100%** to the line multiplier. Consecutive scoring lines earn **×1, ×1.5, ×2, ×2.5, then ×3**. Dripping blood follows the selected key, and the marine’s face shows his remaining health. Each time limit has its own Kombat records.

![Emulator capture of the marine taking damage and healing in Wordle Kombat](verification/kombat.gif)

</details>

## Credits

The dictionary draws on SCOWL 2020.12.07. The common answer pool favors everyday words, while the larger guess list accepts regional spellings and inflections. [SCOWL dictionary credits and permission notices](lexicon/SCOWL-Copyright.txt)

The cartridge was built with GB Studio, GBVM and GBDK. The starter artwork is by Eric Provencher. [GB Studio license](Inkspring/LICENSE) · [GBVM license](licenses/GBVM-MIT.txt) · [GBDK license and linking exception](licenses/GBDK-GPL-2.0-linking-exception.txt) · [Starter artwork license](licenses/ModRetro-Starter-Art-MIT.txt)

The hot-streak callouts tip their hat to Tim Kitzrow’s work on NBA Jam. The scoring callouts draw from a [collection of NBA Jam commentary](https://lastingquotes.com/quote-collections/nba-jam-quotes/). [Interview with Tim Kitzrow on Gameplay](https://lawson.media/shows/gameplay/episodes/tim-kitzrow-nba-jam-boomshakalaka)
