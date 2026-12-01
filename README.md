# Inkspring

Inkspring is a five-letter word game for Game Boy Color and the ModRetro Chromatic. It starts as a quiet daily puzzle: six guesses to find the word. Keep scoring and it gets louder. Keys catch fire, an announcer starts shouting, and two more modes wait behind the calm ones: **Wordle Kombat**, a climb up a mountain of enemies, and **Deathmatch**, a duel with rockets, keycards and a finishing move. In **v1.8.0**, you can take on a computer rival on one handheld or in the browser.

**[Play Inkspring in your browser](https://gastevens.github.io/your-inkspring/)** · [Download for Game Boy Color (.gbc)](https://github.com/gastevens/your-inkspring/releases/latest/download/Inkspring.gbc) · [Download for Analogue Pocket (.pocket)](https://github.com/gastevens/your-inkspring/releases/latest/download/Inkspring.pocket)

<img src="verification/title.png" width="320" alt="Inkspring title screen with A and Start buttons for Play"> <img src="verification/scoring-rows.png" width="320" alt="The Marathon board shows 53 points and a flaming key after three scoring guesses">

## Contents

- [Game modes](#game-modes)
- [How to play](#how-to-play)
- [Points and streaks](#points-and-streaks)
- [Wordle Kombat](#wordle-kombat)
- [Deathmatch](#deathmatch)
- [Scorebook](#scorebook)
- [Get the game running](#get-the-game-running)
- [Credits](#credits)

## Game modes

| Mode | What it is |
| --- | --- |
| Daily Puzzle | One word a day, the same for all four profiles on the cartridge. You can resume an unfinished puzzle. |
| Marathon | Solve consecutive puzzles until your first miss. Each solved puzzle adds 0.25× to the multiplier for the next one. The first three puzzles use ×1, ×1.25 and ×1.5. |
| Time Attack | Solve as many words as you can in 3, 5 or 10 minutes. You can move on after a missed word. The clock keeps running between puzzles and in the menu. When it runs out the music stops, a horn sounds and a basketball bounces across the screen. |
| [Wordle Kombat](#wordle-kombat) | A timed climb with health, enemies and handicaps. It starts locked. [Unlock it](#unlock-wordle-kombat) with ten Time Attack solves or the Konami code. |
| [Deathmatch](#deathmatch) | Race the computer on Easy, Normal or Hard, or play a friend over a link cable. Always available. |

**Scorebook**, **Settings** and **How to play** sit below the modes on the Select screen.

<img src="verification/buzzer-ball.gif" width="320" alt="The Time Attack clock reaches zero and a basketball bounces across the board before the Time is up screen.">

## How to play

Press **A** or **Start** on the title screen. Each of the four profile slots holds a name of up to eight letters and one of six icons. Choose an empty slot, enter a name with the on-screen keyboard, press **Start**, then pick an icon with **A**. The first player also sets the cartridge's local date and time.

Pick a mode and enter a five-letter word. The cartridge accepts **17,525 guesses** and picks its answers from **2,668 words**. Each clue has a shape as well as a color.

| Clue | Color | Meaning |
| --- | --- | --- |
| Correct | Mint | This letter is in the right position. |
| Misplaced | Gold | This copy of the letter belongs in a different position. |
| Absent | Slate | No copy remains to match this tile. An extra copy can be Absent even if another copy is Correct or Misplaced. |

### Controls

| Control | On the board |
| --- | --- |
| D-pad | Move the highlight around the keyboard. Hold a direction to repeat. Tap a direction twice and hold it for Turbo. |
| A | Type the highlighted letter. After a puzzle, open the result. |
| B | Erase the last letter. |
| Start | Submit the word. An incomplete or unlisted word costs no guess. Deathmatch asks for two presses. |
| Select | Turbo. Press for a burst, or hold to keep it going while the meter lasts. |
| Select + Start | Hold **Select** and press **Start** to open the game menu. The guide is in there too. |

**Turbo** turns the highlight red and moves it faster, and a solo countdown runs a tenth slower while it is on. The Turbo meter beside the keyboard drains as you use it and refills on its own.

<img src="verification/turbo-meter.gif" width="320" alt="The highlight turns red and races along the keyboard while the Turbo meter beside it drains, then refills.">

Four original chiptune tracks follow the action. The title and menus, the puzzle board, a hot streak and Wordle Kombat each have their own. In **Settings**, press **A** on **Sound** to cycle through all sound, no music, no effects and off.

Each profile sees a controls card the first time it starts Daily Puzzle, Marathon or Time Attack. Open **How to play** to revisit the controls. Ending a run that cannot be resumed, giving up a Deathmatch and choosing **Erase profile** each ask for a second press of **A**. Erasing a profile also clears its scores.

## Points and streaks

Earn **10 points** for each newly discovered Misplaced letter and **20 points** for each newly Correct position. Moving a known Misplaced letter into its Correct position earns the full 20. Revealing another copy of a letter can also earn points. Repeating a clue or finding an Absent tile earns zero.

**Line multiplier.** Each extra new Misplaced tile on a guess adds 0.25. Each extra new Correct tile adds 0.50. Count the extras separately for each clue type and apply the combined multiplier to the whole line. Two new Misplaced tiles earn **25** (20 × 1.25), two new Correct tiles earn **60** (40 × 1.5), and two of each earn **105** (60 × 1.75).

**Chain.** Consecutive scoring lines on the same word multiply the award again: **×1, ×1.25, ×1.5, ×1.75 and ×2** for lines one through five. The sixth stays at ×2. The total is rounded once, with halves rounding up. A valid guess that earns zero breaks the chain. An incomplete or unlisted guess spends no turn and leaves the chain alone.

**Commentary.** Scoring guesses cycle through arcade callouts. The third consecutive scoring guess triggers **“He's heating up!”** and lights a flame around the selected key. The fourth brings **“He's on fire!”** and a taller flame. Each new puzzle starts a fresh chain.

**Word streak.** A separate streak follows your profile across modes and power cycles. Look for **“BOOM SHAKALAKA!”** at three solves, **“CAN'T MISS!”** at five and **“OUT OF HIS MIND!”** at seven. At ten you get **“FATALITY!”**, which returns at every multiple of ten. Running out of guesses resets the streak.

In Marathon, **CRANE**, **STARE** and **FIELD** score 10, 13 and 30 points here. The third lights the selected key.

<img src="verification/streak.gif" width="320" alt="The score reaches 53 on the third guess. A heating-up message appears and flames flicker around the D key.">

## Wordle Kombat

Wordle Kombat is Time Attack with something to lose. You have health, every puzzle is an enemy, and the clock runs a little fast.

### Unlock Wordle Kombat

There are two ways in. Both are permanent and saved to the cartridge.

1. **Earn it.** Solve ten words in ordinary Time Attack on one profile. Wins from 3, 5 and 10 minute runs all count, including runs you leave early. This unlocks the mode for that profile.
2. **Use the Konami code.** On the title screen, enter **↑ ↑ ↓ ↓ ← → ← → B A**, then press **Start**. This unlocks the mode for all four profiles at once.

Once it is unlocked, choose **Wordle Kombat** on the Select screen, or press **B** on the title screen to jump in as the last active player.

<img src="verification/wordle-kombat-unlock.gif" width="320" alt="The tenth Time Attack solve unlocks Wordle Kombat. The player presses B on the title screen to enter the new mode.">

### Health

You start with **4 HP**, shown as four red lamps. A guess with five Absent tiles costs one HP. A guess that reveals a matching letter for the first time on that puzzle restores one, up to four. A letter you have already seen can still earn points in a new position, but it heals only once per puzzle. Health carries between puzzles. At zero HP the enemy uppercuts you onto the spikes while the game counts your final score.

### The climb

Each puzzle is a square on a mountain with an enemy on it, and each solved word takes you one square up. A new square first shows the whole mountain, then pans up a tower of framed portraits to your next opponent. Five amber lamps count the enemy's health, and one goes out for each letter you lock in place. Solve the word and you finish the enemy: the splits, a low punch, and a fall onto the spikes.

<img src="verification/climb/square-2-pan.gif" width="320" alt="The second square opens. The whole mountain shows, then the view pans up a tower past a crossed-out frame to the next opponent's portrait, and the enemy's face fills the window."> <img src="verification/climb/win-fatality.gif" width="320" alt="A solved word. A small figure drops into the splits and punches a horned figure off a ledge onto spikes, then the mountain returns.">

Squares higher up fight under a handicap, named on the ticker when the square opens.

| Square | Handicap |
| --- | --- |
| 1 | None. |
| 2 | No healing. |
| 3 | Five guesses, not six. |
| 4 | Heavy hits: a guess with five Absent tiles costs two HP. |
| 5 | Fast clock: half as fast again. |
| 6 | No Turbo. |
| 7 | Five guesses and no healing. |
| 8, the summit | Face **THE EDITOR** with five guesses and a fast clock. The keyboard hides its clues. Your submitted rows still show them. |

Past the summit a new mountain begins. Each mountain climbed adds one handicap to every square: first the fast clock, then five guesses, then heavy hits.

### Kombat scoring

Choose 3, 5 or 10 minutes. The clock runs **1.25% faster** than Time Attack. New Misplaced and Correct clues earn **20 and 40 points**. Each extra clue of the same type adds **50%** or **100%** to the line multiplier. Consecutive scoring lines earn **×1, ×1.5, ×2, ×2.5, then ×3**. Blood drips below the selected key, and on a hot streak the flames rise above it.

The score panel is a pinball display. Lamps show the enemy's health and your own, the score rolls up digit by digit, and every message scrolls across one ticker: the commentary, the streak callouts and the word you missed.

<img src="verification/pinball-panel.gif" width="320" alt="The Kombat pinball panel through one puzzle. The score rolls up, the ticker scrolls the commentary and the key catches fire on the fourth scoring guess.">

## Deathmatch

**Against the computer.** Choose **Deathmatch → Computer rival**. Set **Time** to 3, 5 or 10 minutes and **First to** to 5, 7, 10 or 20 words. On **Skill**, press **Left / Right** to choose **Easy**, **Normal** or **Hard**. Press **A** to fight. Higher skills guess faster and fire weapons more often. Land a shove to delay the rival's next guess.

**Against a friend.** Connect two consoles running the same version of Inkspring with a link cable. Choose **Deathmatch** on both. One player selects **Host a match** and sets the clock and word goal. The other selects **Join a match**. Both players get the same words and share one clock.

### Winning

- The first player to reach the goal wins.
- If time runs out first, the higher score wins.
- A player who runs out of health loses at once.

### Health and the orb

You start with **5 health**. Every weapon that hits you takes one, and the marine's face shows it. The fifth hit kills you. When you are wounded, a puzzle may ring one key with a green **orb**. Play a guess with that letter to get one health back, never more than five.

<img src="verification/climb/deathmatch-five-faces.png" width="636" alt="The Deathmatch panel five times, from five health lamps and a fresh marine down to one lamp and a battered one.">

<img src="verification/climb/versus/versus-orb.gif" width="656" alt="Two consoles side by side in Deathmatch. The left player, at three health, plays a letter ringed in green, a fourth lamp lights and the marine's face improves.">

### The shove

A guess that earns points **shoves** your rival: the key under their cursor is typed into their guess. **B** erases it. So that a shove is never sent by accident, **Start** submits on its second press.

<img src="verification/climb/versus/versus-shove.gif" width="656" alt="Two consoles side by side. A scoring guess on one types an unwanted letter into the other player's row, and that player erases it with B.">

### Keycards, doors and weapons

Some puzzles mark one key with a colored **keycard** frame. Play a guess that uses that letter to pocket the card. It shows as a small square at the top of the panel. A later puzzle may mark a key with a **door** in a color you hold. Play that letter to spend the card and fire its weapon at your rival.

| Keycard | Weapon | What it does to your rival |
| --- | --- | --- |
| Yellow | Laser | Shows every clue on their board and keyboard as Misplaced for five seconds. |
| Purple | Rocket | Takes one solved word off their count, never below zero. |
| Orange | Shotgun | Erases the letters they have typed. |

Each weapon also costs your rival one health. An orb needs no card and no door.

<img src="verification/climb/versus/versus-keycards.gif" width="656" alt="Two consoles side by side. One player collects keycards, opens doors and fires a rocket and a laser at the other.">

### The ending

When the buzzer sounds, the winner picks an ending with the D-pad.

| Press | Ending |
| --- | --- |
| Up | Rips the loser's head off. |
| Left | Turns the loser into a baby. |
| Right | Casts a rainbow. |
| Down | Uppercuts the loser into the spike pit. |

<img src="verification/climb/versus/versus-fatality-spikes.gif" width="656" alt="Two armored marines on a bridge at night. The winner uppercuts the loser, who lands on the spikes below as FATALITY appears.">

Hold **Select** and press **Start** for the game menu. The match clock keeps running in the menu and the guide. Match scores stay out of the Scorebook.

Two-player Deathmatch has been tested with linked emulators. A physical link-cable match still needs a playtest. In the browser, choose **Computer rival** for a solo match.

## Scorebook

Open **Scorebook** from the Select screen. It opens on the mode and time limit you last played with this profile. After a restart, it looks for a table where you have a score. Press **Left / Right** to browse the other tables. Each table shows one personal best per player.

Past the last table, your profile's **Stats** page shows your longest word streak, words solved and missed, and how often you solved on guesses one through six.

| Table | How ties are settled |
| --- | --- |
| Daily Puzzle | The quicker completed solve wins for the current date. Time spent in the pause menu counts, and the timer resumes with a saved puzzle. |
| Marathon | Equal point totals share the same rank. |
| Time Attack | The player who solved more words in the tied run wins. Each time limit has its own table. |
| Wordle Kombat | The player who survived more puzzles in the tied run wins. A six-guess miss counts if you survive it. The three time-limit tables appear when the mode is unlocked. |

The Daily Puzzle table shows **No solves today** and the date until a player finishes that day's word. Saves from before the 3, 5 and 10 minute clocks keep their 5 and 10 minute records. The 15 minute tables were retired. An older save may have kept a solve count without a point total. Those entries show **Solved** with the count and **--** for points, below the ranked scores.

At the end of Marathon, Time Attack or Wordle Kombat, the game counts out your words or kills, the percentage of guessed letters that earned a clue, guesses or time used, and points. Reach the mode's par score and the **Par** line turns gold. The last line shows your personal best. Press **A** to skip the count.

## Get the game running

### In your browser

[Play Inkspring in your browser](https://gastevens.github.io/your-inkspring/). Profiles and scores stay in that browser.

| Key | Button |
| --- | --- |
| Arrow keys | D-pad |
| Z | A |
| X | B |
| Enter | Start |
| Shift | Select. Hold it for Turbo, and press **Enter** while holding it for the game menu. |

On a touchscreen, use the on-screen buttons. Hold **Select** and tap **Start** for the game menu.

### On a ModRetro Chromatic

**Rewritable Chromatic cartridge**

1. Download `Inkspring.gbc`. Back up any save you want to keep on the destination cartridge. Flashing replaces the game and can erase its saves.
2. Insert the rewritable cartridge with the Chromatic powered off. Connect a USB-C data cable to your computer and turn on the handheld.
3. Open the folder containing the ROM in Codex with the **ModRetro Chromatic** plugin installed. Ask it to flash `Inkspring.gbc` and check the destination cartridge before approving the write.
4. Keep the handheld connected until the writer finishes. Power it off and on, then press **A** or **Start** at the title screen.

**MicroSD flash cartridge**

Copy `Inkspring.gbc` to the microSD card of a Game Boy Color flash cartridge that supports MBC3 and battery-backed save RAM. Follow the cartridge maker's instructions to eject and install the card. Insert the cartridge with the Chromatic powered off, turn it on and select Inkspring from the cartridge menu.

### In a Game Boy Color emulator

Open `Inkspring.gbc` and choose Game Boy Color if the emulator asks which system to use. Enable MBC3 RTC emulation if it is offered and you want the daily calendar to advance on its own. Map the D-pad, **A**, **B**, **Start** and **Select** before you play. Keep the emulator's battery-save file with the ROM so your profiles, scores and unlocks are there next time. The release is playtested in PyBoy. [SameBoy](https://sameboy.github.io/) is another desktop option.

### On an Analogue Pocket

**From the microSD card.** Create a folder named `GB Studio` at the root of the card and copy `Inkspring.pocket` into it. Eject the card, insert it into the Pocket and choose **Tools → GB Studio → Play Creations → Inkspring**. The `.pocket` build uses the manual calendar, so set the date in **Settings → Local calendar** when you start the daily puzzle on a new day. [GB Studio's Pocket guide](https://www.gbstudio.dev/docs/build#build-for-pocket)

**From a Game Boy Color cartridge.** Put `Inkspring.gbc` on a compatible flash cartridge with MBC3 and battery-backed RAM. Insert it with the Pocket powered off, turn it on and choose **Play Cartridge**. [Analogue Pocket cartridge compatibility](https://www.analogue.co/pocket)

### The cartridge and its clock

The ROM is 256 KiB and uses MBC3 with 32 KiB of save RAM. For the Daily Puzzle and its Scorebook table to advance while the console is off, use a cartridge with a working battery-backed MBC3 real-time clock, and enable RTC if your flash cartridge has that setting.

Open **Settings** to see which clock the game detected.

- **Cartridge clock** means the game found the real-time clock and is using it. Inkspring starts a stopped clock by itself and keeps the local date you set if you move a save from a manual-calendar cartridge.
- **Manual calendar** means the date stays where you set it. Choose **Local calendar** and enter today's date before playing on a new day.

Time Attack, Wordle Kombat and Daily solve times use the game's own timer and work with either setting.

## Credits

The dictionary draws on SCOWL 2020.12.07. The common answer pool favors everyday words, while the larger guess list accepts regional spellings and inflections. [SCOWL dictionary credits and permission notices](lexicon/SCOWL-Copyright.txt)

The cartridge was built with GB Studio, GBVM and GBDK. The starter artwork is by Eric Provencher. [GB Studio license](Inkspring/LICENSE) · [GBVM license](licenses/GBVM-MIT.txt) · [GBDK license and linking exception](licenses/GBDK-GPL-2.0-linking-exception.txt) · [Starter artwork license](licenses/ModRetro-Starter-Art-MIT.txt) · [Browser player license](licenses/GB-Studio-Web-MIT.txt)

The hot-streak callouts tip their hat to Tim Kitzrow's work on NBA Jam. The scoring callouts draw from a [collection of NBA Jam commentary](https://lastingquotes.com/quote-collections/nba-jam-quotes/). [Interview with Tim Kitzrow on Gameplay](https://lawson.media/shows/gameplay/episodes/tim-kitzrow-nba-jam-boomshakalaka)
