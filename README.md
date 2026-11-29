# Inkspring

Inkspring is a five-letter word game for Game Boy Color and the ModRetro Chromatic. You get six guesses to find the word. Play the daily puzzle, race a five-minute clock, or hand the cartridge to a friend and see who can keep a streak alive.

**[Download Inkspring (.gbc)](Inkspring/build/Inkspring.gbc?raw=true)** · [How to play](#how-to-play)

<img src="verification/title.png" width="320" alt="Inkspring title screen with A and Start buttons for Play and a Select button for the guide"> <img src="verification/board.png" width="320" alt="A five-letter puzzle with tile clues and the on-screen keyboard">

## Load the ROM on a Chromatic

The ROM is 256 KiB and uses MBC3 with a real-time clock and 32 KiB of battery-backed save RAM. The clock advances daily and weekly puzzles while the handheld is off. If your cartridge has no working clock, set the date under **Settings → Local calendar** when you play on a new day.

### Rewritable Chromatic cartridge

1. Download `Inkspring.gbc`. Back up any save you want to keep on the destination cartridge. Flashing replaces the game and can erase its saves.
2. Insert the rewritable cartridge with the Chromatic powered off. Connect a USB-C data cable to your computer and turn on the handheld.
3. Open the folder containing the ROM in Codex with the **ModRetro Chromatic** plugin installed. Ask it to flash `Inkspring.gbc` and check the destination cartridge before approving the write.
4. Keep the handheld connected until the writer finishes. Power it off and on, then press **A** or **Start** at the title screen.

### MicroSD flash cartridge

Copy `Inkspring.gbc` to the microSD card of a Game Boy Color flash cartridge that supports MBC3 and battery-backed save RAM. Follow the cartridge maker’s instructions to eject and install the card. Insert the cartridge with the Chromatic powered off, turn it on and select Inkspring from the cartridge menu.

## How to play

Press **A** or **Start** to play, or **Select** for the guide. Each of the four profile slots holds a name of up to eight letters and one of six icons. Choose an empty slot, enter a name with the on-screen keyboard, press **Start**, then pick an icon with **A**. The first player also sets the cartridge’s local date and time.

Pick a mode and enter a five-letter word. **Mint** means the letter is in the right spot. **Gold** means it belongs somewhere else. **Slate** means there are no copies left to match. Each clue has a shape as well as a color. The cartridge accepts **17,525 guesses** and picks its answers from **2,668 words**.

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

The **Scorebook** compares all four profiles on this cartridge. It tracks daily and weekly scores, the longest marathon and separate personal bests for the three Time Attack lengths.

### Hot streaks

The five winning tiles light up in order. On your third consecutive solve, **“He's heating up!”** appears and a flame follows the highlighted key. At four, **“He's on fire!”** brings taller flames. Every fifth solve earns **“Boomshakalaka!”** Your profile carries the streak across modes and power cycles. Six unsuccessful guesses on one puzzle put the fire out.

![The third solve lights the winning row and a flame follows the cursor onto the next puzzle](verification/streak.gif)

## Credits

Inkspring was created by Gregory Stevens. The dictionary draws on SCOWL 2020.12.07. The common answer pool favors everyday words, while the larger guess list accepts regional spellings and inflections. [SCOWL dictionary credits and permission notices](lexicon/SCOWL-Copyright.txt)

The cartridge was built with GB Studio, GBVM and GBDK. The starter artwork is by Eric Provencher. [GB Studio license](Inkspring/LICENSE) · [GBVM license](licenses/GBVM-MIT.txt) · [GBDK license and linking exception](licenses/GBDK-GPL-2.0-linking-exception.txt) · [Starter artwork license](licenses/ModRetro-Starter-Art-MIT.txt)

The hot-streak callouts tip their hat to Tim Kitzrow’s work on NBA Jam. [Interview with Tim Kitzrow on Gameplay](https://lawson.media/shows/gameplay/episodes/tim-kitzrow-nba-jam-boomshakalaka)
