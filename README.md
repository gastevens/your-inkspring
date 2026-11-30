# Inkspring

Inkspring is a five-letter word game for Game Boy Color and the ModRetro Chromatic. You get six guesses to find the word. Play the daily puzzle, race a three-minute clock, hand the cartridge to a friend and see who can keep a streak alive, or link two consoles and race head to head.

**[Play Inkspring in your browser](https://gastevens.github.io/your-inkspring/)** · [Download for Game Boy Color (.gbc)](https://github.com/gastevens/your-inkspring/releases/latest/download/Inkspring.gbc) · [Download for Analogue Pocket (.pocket)](https://github.com/gastevens/your-inkspring/releases/latest/download/Inkspring.pocket) · [How to play](#how-to-play)

Press **Enter** or tap **Start** to play. Use the arrow keys to move, **Z** to choose a letter, **X** to erase, and **Enter** to submit. Hold **Shift** for Turbo. While holding **Shift**, press **Enter** to open the game menu. On a touchscreen, hold **Select** and tap **Start**. Profiles and scores stay in this browser.

<img src="verification/title.png" width="320" alt="Inkspring title screen with A and Start buttons for Play"> <img src="verification/scoring-rows.png" width="320" alt="The Marathon board shows 53 points and a flaming key after three scoring guesses">

## Load the ROM on a Chromatic

The ROM is 256 KiB and uses MBC3 with 32 KiB of save RAM. For the Daily Puzzle and Daily Scorebook to advance automatically while the Chromatic is off, use a cartridge with a working battery-backed MBC3 real-time clock (RTC). Enable RTC if your flash cartridge offers that setting.

Open Inkspring’s **Settings** to see which clock it detected. **Cartridge clock** means the game detected and enabled the RTC. Inkspring starts a stopped clock automatically and keeps the local date you set if you move a save from a manual-calendar cartridge. **Manual calendar** means the date stays where you set it. Choose **Local calendar** and enter today’s date before playing on a new day. Time Attack, Wordle Kombat and Daily solve times use the game’s own timer and work with either setting.

### Rewritable Chromatic cartridge

1. Download `Inkspring.gbc`. Back up any save you want to keep on the destination cartridge. Flashing replaces the game and can erase its saves.
2. Insert the rewritable cartridge with the Chromatic powered off. Connect a USB-C data cable to your computer and turn on the handheld.
3. Open the folder containing the ROM in Codex with the **ModRetro Chromatic** plugin installed. Ask it to flash `Inkspring.gbc` and check the destination cartridge before approving the write.
4. Keep the handheld connected until the writer finishes. Power it off and on, then press **A** or **Start** at the title screen.

### MicroSD flash cartridge

Copy `Inkspring.gbc` to the microSD card of a Game Boy Color flash cartridge that supports MBC3 and battery-backed save RAM. Follow the cartridge maker’s instructions to eject and install the card. Insert the cartridge with the Chromatic powered off, turn it on and select Inkspring from the cartridge menu.

## Play in a Game Boy Color emulator

Open `Inkspring.gbc` in a Game Boy Color emulator. Choose Game Boy Color if it asks which system to use. Enable MBC3 RTC emulation if your emulator offers that option and you want the daily calendar to advance automatically. Map the D-pad, **A**, **B**, **Start** and **Select** before you play. Keep the emulator’s battery-save file with the ROM so your profiles, scores and unlocks are available next time. The release is playtested in PyBoy. SameBoy is another desktop option. [SameBoy](https://sameboy.github.io/)

## Play on Analogue Pocket

**From the microSD card.** Create a folder named `GB Studio` at the root of the card and copy `Inkspring.pocket` into it. Eject the card from your computer, insert it into the Pocket and choose **Tools → GB Studio → Play Creations → Inkspring**. The native `.pocket` build uses the manual calendar. Set the date in **Settings → Local calendar** when starting the daily puzzle on a new day. [GB Studio’s Pocket guide](https://www.gbstudio.dev/docs/build#build-for-pocket)

**From a Game Boy Color cartridge.** Put `Inkspring.gbc` on a compatible Game Boy Color flash cartridge with MBC3 and battery-backed RAM. Insert it with the Pocket powered off, turn it on and choose **Play Cartridge**. If your cartridge has a menu, select Inkspring there. A cartridge with a working real-time clock keeps the puzzle calendar current between sessions. [Analogue Pocket cartridge compatibility](https://www.analogue.co/pocket)

## How to play

Press **A** or **Start** to play. Each of the four profile slots holds a name of up to eight letters and one of six icons. Choose an empty slot, enter a name with the on-screen keyboard, press **Start**, then pick an icon with **A**. The first player also sets the cartridge’s local date and time.

Choose **How to play** at the bottom of the game-mode menu. During a puzzle, hold **Select**, press **Start**, and choose **How to play**. Your letters stay on the board when you return.

Pick a mode and enter a five-letter word. Each clue has a shape as well as a color. The cartridge accepts **17,525 guesses** and picks its answers from **2,668 words**.

| Clue | Color | Meaning |
| --- | --- | --- |
| Misplaced | Gold | This copy of the letter belongs in a different position. |
| Correct | Mint | This letter is in the right position. |
| Absent | Slate | No copy remains to match this tile. An extra copy can be Absent even if another copy is Correct or Misplaced. |

| Control | On the board |
| --- | --- |
| D-pad | Move the highlight around the keyboard. Hold a direction to repeat. Double-tap a direction and hold it for Turbo. |
| A | Type the highlighted letter. After a puzzle, open the result. |
| B | Erase the last letter. |
| Start | Press to submit. Head to head requires two presses. An incomplete or unlisted word costs no guess. |
| Select | Engage Turbo immediately. Hold it to move the highlight faster while the meter lasts. The solo countdown runs a tenth slower during Turbo. The meter refills on its own. |
| Select + Start | Hold Select and press Start to open the game menu. This also works with an empty Turbo meter. |

<img src="verification/turbo-meter.gif" width="320" alt="The highlight turns red and races along the keyboard while the Turbo meter beside it drains, then refills.">

Four original chiptune tracks follow the action. The title and menus, the puzzle board, a hot streak and Wordle Kombat each have their own.

## Game modes

The Select screen lists Daily Puzzle, Marathon and Time Attack. A fourth slot opens when the player unlocks the secret mode. Head to head, Scorebook, Settings and How to play follow.

| Mode | What counts |
| --- | --- |
| Daily puzzle | All four profiles get the same word for the local date. You can resume an unfinished puzzle. |
| Marathon | Solve consecutive puzzles until your first miss. Each solved puzzle adds 0.25× to the multiplier for the next puzzle. The first three puzzles use ×1, ×1.25 and ×1.5. |
| Time Attack | Solve as many words as you can in 3, 5 or 10 minutes. You can move on after a missed word. The clock keeps running between puzzles and in the menu. When it runs out the music stops, a horn sounds and a basketball bounces across the screen. |

<img src="verification/buzzer-ball.gif" width="320" alt="The Time Attack clock reaches zero and a basketball bounces across the board before the Time is up screen.">

### Points and streaks

Earn **10 points** for each newly discovered Misplaced letter and **20 points** for each newly Correct position. Moving a known Misplaced letter into its Correct position earns the full 20. Revealing another copy of a letter can also earn points. Repeating a clue or finding an Absent tile earns zero.

Each extra new Misplaced tile adds 0.25 to the line multiplier. Each extra new Correct tile adds 0.50. Count the extras separately for each clue type and apply the combined multiplier to the whole line. For example, two new Misplaced tiles earn **25** (20 × 1.25), two new Correct tiles earn **60** (40 × 1.5), and two of each earn **105** (60 × 1.75).

Consecutive scoring lines on the same word multiply that award again. Lines one through five earn **×1, ×1.25, ×1.5, ×1.75 and ×2**. The sixth stays at ×2. Round once to the nearest whole point, with halves rounding up. A valid guess that earns zero breaks the chain. An incomplete or unlisted guess spends no turn and leaves the chain intact.

Scoring guesses cycle through arcade commentary. In every mode, the **third consecutive scoring guess** triggers **“He's heating up!”** and lights a flame around the selected key. A fourth scoring guess brings **“He's on fire!”** and a taller flame. Each new puzzle starts a fresh line chain. The separate **word streak** follows your profile across modes and power cycles. Solve three words in a row for **“BOOM SHAKALAKA!”** and ten for **“FATALITY!”** The ten-word callout returns at each multiple of ten. Running out of guesses resets the word streak.

Three consecutive guesses in Marathon score 10 points for **CRANE**, 13 for **STARE** and 30 for **FIELD**. The third lights the selected key.

<img src="verification/streak.gif" width="320" alt="The score reaches 53 on the third guess. A heating-up message appears and flames flicker around the D key.">

## Scorebook

Open **Scorebook** from the Select screen to see the mode and time limit you last played with this profile. After a restart, the game opens a table where you have a score, if one is available. Press **Left / Right** to browse the other tables. Each table shows one personal best per player. Saves from before the 3, 5 and 10 minute clocks keep their 5 and 10 minute records. The 15 minute tables were retired.

The Daily Puzzle table shows **No solves today** and the date until a player finishes that day's word. An older save may have kept a solve count without a point total. Those entries show **Solved** with the count and **--** in the points column, below the ranked scores.

| Table | How ties are settled |
| --- | --- |
| Daily Puzzle | The quicker completed solve wins for the current date. Time spent in the pause menu counts, and the timer resumes with a saved puzzle. |
| Marathon | Equal point totals share the same rank. |
| Time Attack | The player who solved more words in the tied run wins. Each time limit has its own table. |
| Wordle Kombat | The player who survived more puzzles in the tied run wins. A six-guess miss counts if the marine survives. The three time-limit tables appear when the player unlocks the mode. |

<details>
<summary>Secret mode — unlock and rules</summary>

Solve ten words in ordinary **Time Attack** on one profile to permanently unlock **Wordle Kombat**. Wins from 3-, 5-, and 10-minute runs all count, including runs you leave early. Press **B** on the title screen while that profile is active, or choose **Wordle Kombat** from its game menu.

<img src="verification/select-modes.png" width="652" alt="The Select screen before and after Wordle Kombat unlocks in the fourth slot">

<img src="verification/wordle-kombat-unlock.gif" width="320" alt="The tenth Time Attack solve unlocks Wordle Kombat. The player presses B on the title screen to enter the new mode.">

The marine starts with **4 HP**. A guess that reveals a matching letter for the first time on that puzzle restores one HP, up to four. A previously seen letter can still earn points in a new position, but it can heal only once per puzzle. A guess with five Absent tiles costs one HP. His face shows each injury, and each hit shakes the screen and flashes his panel red. Health carries between puzzles, and reaching zero ends the run.

<img src="verification/kombat-shake.gif" width="320" alt="An all-Absent guess shakes the screen and flashes the marine’s panel red as he loses one HP.">

<img src="verification/marine-health.gif" width="672" alt="The marine’s face at four, three, two, one and zero HP">

<img src="verification/wordle-kombat-game-over.gif" width="320" alt="Four all-Absent guesses gradually injure the marine and end the run.">

The clock runs **1.25% faster**. New Misplaced and Correct clues earn **20 and 40 points**. Each extra clue of the same type adds **50%** or **100%** to the line multiplier. Consecutive scoring lines earn **×1, ×1.5, ×2, ×2.5, then ×3**. On the third consecutive scoring guess, flames rise above the selected key while blood drips below it. A fourth scoring guess makes the flames taller. A scoreless guess or a new puzzle clears the flames. Each time limit has its own Kombat records.

<img src="verification/kombat-fire.gif" width="320" alt="The third and fourth scoring guesses trigger the heating-up and on-fire callouts. Flames rise above the key while blood drips below.">

![Emulator capture of the marine taking damage and healing in Wordle Kombat](verification/kombat.gif)

</details>

## Head to head

Join two consoles with a link cable and choose **Head to head**. One player picks **Host a match** and sets the clock (3, 5 or 10 minutes) and the goal (first to 5, 7, 10 or 20 words). The other picks **Join a match**. Both play the same words against one clock. The first to reach the goal wins. If time runs out first, the higher score wins.

A guess that earns points **shoves** your rival: the key under their cursor is typed into their guess. **B** erases it. To keep a shove from being sent by accident, **Start** submits on its second tap. Hold **Select** and press **Start** to open the game menu. The match clock keeps running in the menu and the guide. Match scores stay out of the Scorebook.

When the buzzer sounds, the winner picks an ending with the D-pad: **Up** rips the loser's head off, **Left** turns them into a baby, **Right** casts a rainbow, and **Down** uppercuts them into the spike pit.

Head to head has been tested with two linked emulators. It has not yet been tried over a real cable.

## Credits

The dictionary draws on SCOWL 2020.12.07. The common answer pool favors everyday words, while the larger guess list accepts regional spellings and inflections. [SCOWL dictionary credits and permission notices](lexicon/SCOWL-Copyright.txt)

The cartridge was built with GB Studio, GBVM and GBDK. The starter artwork is by Eric Provencher. [GB Studio license](Inkspring/LICENSE) · [GBVM license](licenses/GBVM-MIT.txt) · [GBDK license and linking exception](licenses/GBDK-GPL-2.0-linking-exception.txt) · [Starter artwork license](licenses/ModRetro-Starter-Art-MIT.txt)

The hot-streak callouts tip their hat to Tim Kitzrow’s work on NBA Jam. The scoring callouts draw from a [collection of NBA Jam commentary](https://lastingquotes.com/quote-collections/nba-jam-quotes/). [Interview with Tim Kitzrow on Gameplay](https://lawson.media/shows/gameplay/episodes/tim-kitzrow-nba-jam-boomshakalaka)
