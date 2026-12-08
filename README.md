# Fabled Story: playtest build

An early playtest of **Fabled Story**, a co-op action RPG in the spirit of Fable Legends, made in Unreal Engine 5. This repo only holds the downloadable game; the project itself is private.

**Current build:** 0.95 (December 8, 2026). Everything here is work in progress: placeholder art, missing sound, and rough edges. Feedback is the point.

## Download and play (Windows 10 or 11, 64-bit)

1. Open **[Releases](../../releases/latest)** and download **all** the zip files listed there:
   - `FabledStory-Playtest-0.95.zip`: the game.
   - `FabledStory-Data-1.zip` and `FabledStory-Data-2.zip`: the characters, split off because GitHub limits each download to 2 GB.
2. Right-click `FabledStory-Playtest-0.95.zip` → **Extract All**. Inside what it extracts is a folder called `FabledStory-Playtest`: that's the game.
3. Open each Data zip. Drag the files inside it into `FabledStory-Playtest\FabledStory\Content\Paks`, next to the files already there (that folder has a note, `PUT THE DATA FILES HERE.txt`).
4. Run **`FabledStory.exe`** in the `FabledStory-Playtest` folder.
   - Windows may say "Windows protected your PC", because the game isn't signed. Click **More info**, then **Run anyway**.
   - If it says a Visual C++ file is missing, run `Engine\Extras\Redist\en-us\vc_redist.x64.exe` once, then start the game again.

If characters are missing or the game closes at the start, check that the files from both Data zips are in that `Paks` folder.

The game starts **from the very beginning**: a walk through the city of Bainsbrook to the prince's ceremony. From there it runs through the attack, the rally and the castle, then the mission board opens Missions 1 to 4.

A controller (Xbox style) is the way it's meant to be played; a keyboard and mouse work too. A dedicated graphics card is recommended; it hasn't been tried on low-end machines.

## Controls

| Action | Controller | Keyboard and mouse |
|---|---|---|
| Move | Left stick | W A S D |
| Camera | Right stick | Mouse |
| Attack (hold for a heavy) | X | Left mouse or J |
| Interact, talk, confirm | A | E |
| Skills | Y and RB | U and K |
| Ultimate | RT | O |
| Guard (raise it just as a blow lands to Riposte) | LT | Right mouse or I |
| Dodge (tap) / Sprint (hold) | B | Shift |
| Lock on / switch target | L3 / LB | Q or middle mouse / Tab |
| Healing potion | D-pad up | 1 |
| Strength Tonic / Ironskin Draught | D-pad left / right | 3 / 4 |
| Resurrection vial (hold while downed) | D-pad down | 2 |
| Menu and map | Start / Back | P |
| Skip a cutscene | Hold A | Hold E |

## Starting over

The game saves your progress on your PC. To play the opening again from scratch, use **Options → Reset first playthrough** in the menu, or delete the folder `%LOCALAPPDATA%\FabledStory\Saved\SaveGames`.

## Feedback

Tell Dalton what you think: what was fun, what was confusing, where you got stuck, and anything that broke. If something goes wrong, a screenshot and a note of where you were helps the most.
