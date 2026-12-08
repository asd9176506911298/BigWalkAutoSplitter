# BigWalkAutoSplitter

Auto splitter for **Big Walk** (PC, Steam, Unity IL2CPP) written in
[SplitScript](https://github.com/LiveSplit/SplitScript) for LiveSplit's Auto Splitting Runtime.
It reads the game's memory directly, so it needs no mods or game files to be changed.

Tested with build 1.5.1 (Unity 6000.3.17).

## Features

- **Auto start**: starts the timer when the lobby reaches the chosen player count
  and nobody is still joining (pending).
- **Pause / resume on disconnect**: the timer pauses when you lose connection
  to the server and resumes when you are back.
- **Gourd splits**: splits when a gourd is placed on a tower. Each tower can be
  toggled on its own:
  Tutorial, Red, Green, Yellow, Blue, Final and Screw Tower.
- **BigGoodbye**: splits when the ending screen fades fully to white (once per run).
- **BigGame**: splits when you enter the void room (`VoidRoomTeleporter` state 0 → 1).
  Once BigGame has triggered, BigGoodbye is disabled for the rest of the run, so the
  white fade after it will not split again.
- **SplitPuzzle** (off by default): splits when *you* finish a GourdViceHome puzzle.
  It identifies the player who finished it. If the game does not record who did it,
  it falls back to the nearest player to the puzzle, so other players' puzzles
  never trigger a split.
- **State reset**: all run state (gourds, BigGame / BigGoodbye flags, puzzle cache)
  is cleared when the timer resets.

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| Player count (P1 – P12) | – | Number of players needed to auto start. |
| SplitGourd | on | Split when a gourd is placed. Each tower has its own checkbox. |
| SplitPuzzle | off | Split when you complete a GourdViceHome puzzle. |
| BigGame | on | Split when entering the void room. Disables BigGoodbye afterwards. |
| BigGoodbye | on | Split when the screen turns fully white at the ending. |

## Usage

1. Open LiveSplit, right-click → Edit Layout → add **Auto Splitting Runtime**.
2. In the layout settings, set the script path to the downloaded `BigWalk.wasm`.
3. Pick the player count and the splits you want in the script settings.
4. Make sure your timing method is set to **Game Time**.
5. Make sure your splits match the enabled options, in order, e.g.
   gourd towers → SplitPuzzle → BigGame → BigGoodbye.

## Building

Open `BigWalk.split` in VS Code with the SplitScript extension and run
**SplitScript: Build Release**. This produces `BigWalk.wasm`.

## Notes

- Game updates can change memory layouts. If something stops working after a patch,
  please open an issue with the log from the runtime.
- Auto reset is not implemented.

## Credits

Made by asd9176506911298.