# Installing Kenpuchou + Oboro Kitan (Expansion), the English translation (v1.0)

The download contains only the changes to the games' disc images, not the games. You need your own
disc images of Tokyo Majin Gakuen Kenpuchou (Japan), both discs, and of Tokyo Majin Gakuen Gaiden:
Oboro Kitan (Japan), the Redump versions of both games.

## What you need

- **Tokyo Majin Gakuen Kenpuchou (Japan)** (product codes SLPS-01432 and SLPS-01433) and
  **Tokyo Majin Gakuen Gaiden: Oboro Kitan (Japan)** (product code SLPS-02015): for each disc one
  `.cue` and one `.bin` file (a single data track), as in the Redump versions.
- The files that get patched must be exactly:

  | Disc | File | Size | SHA-1 |
  |---|---|---|---|
  | Kenpuchou 1 | `Tokyo Majin Gakuen - Kenpuuchou (Japan) (Disc 1) (You).bin` | 664,228,320 bytes | `d070def2df83851bcd6ba9b906e631eb7fb679a4` |
  | Kenpuchou 2 | `Tokyo Majin Gakuen - Kenpuuchou (Japan) (Disc 2) (In).bin` | 722,183,952 bytes | `b52c7a92c156e0561f2762c4680ab7a090facc82` |
  | Oboro Kitan | `Tokyo Majin Gakuen - Oboro Kitan (Japan).bin` | 746,381,328 bytes | `7573423e91e91bcc39e2d5a9b1f79433a9f0651c` |

  Your files may have other names. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web
  browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator, such as DuckStation.

The patches are for these standalone discs. They do not apply to the discs of the *Tokyo Majin
Gakuen Emaki* reissue.

## What is in the zip

| File | What it is |
|---|---|
| `Kenpuchou-EN-v1.0-Disc1.xdelta` | The patch for Kenpuchou disc 1 |
| `Kenpuchou-EN-v1.0-Disc2.xdelta` | The patch for Kenpuchou disc 2 |
| `OboroKitan-EN-v1.0.xdelta` | The patch for Oboro Kitan |
| `Tokyo Majin Gakuen Kenpuchou (English) (Disc 1).cue` | The cue sheet for the patched Kenpuchou disc 1 |
| `Tokyo Majin Gakuen Kenpuchou (English) (Disc 2).cue` | The cue sheet for the patched Kenpuchou disc 2 |
| `Tokyo Majin Gakuen Oboro Kitan (English).cue` | The cue sheet for the patched Oboro Kitan disc |
| `Tokyo Majin Gakuen Kenpuchou (English).m3u` | The playlist of Kenpuchou's two discs, for changing discs |
| `README.txt` | The release notes, with these steps |

## How to apply

Do this once for each disc.

### With Delta Patcher

1. Original file = your Japanese Kenpuchou disc 1 `.bin`
2. XDelta patch = `Kenpuchou-EN-v1.0-Disc1.xdelta`
3. Tick Backup original file in the settings, then Apply patch.
4. Rename the patched file to `Tokyo Majin Gakuen Kenpuchou (English) (Disc 1).bin`.
5. The same for Kenpuchou disc 2 with `Kenpuchou-EN-v1.0-Disc2.xdelta`, renamed to
   `Tokyo Majin Gakuen Kenpuchou (English) (Disc 2).bin`.
6. The same for Oboro Kitan with `OboroKitan-EN-v1.0.xdelta`, renamed to
   `Tokyo Majin Gakuen Oboro Kitan (English).bin`.

Put the three `.bin` files, the three `.cue` files and the `.m3u` from the zip in the same folder.

### With the command line

```
xdelta3 -d -s "Tokyo Majin Gakuen - Kenpuuchou (Japan) (Disc 1) (You).bin" Kenpuchou-EN-v1.0-Disc1.xdelta "Tokyo Majin Gakuen Kenpuchou (English) (Disc 1).bin"
xdelta3 -d -s "Tokyo Majin Gakuen - Kenpuuchou (Japan) (Disc 2) (In).bin" Kenpuchou-EN-v1.0-Disc2.xdelta "Tokyo Majin Gakuen Kenpuchou (English) (Disc 2).bin"
xdelta3 -d -s "Tokyo Majin Gakuen - Oboro Kitan (Japan).bin" OboroKitan-EN-v1.0.xdelta "Tokyo Majin Gakuen Oboro Kitan (English).bin"
```

Then put the three `.cue` files and the `.m3u` from the zip next to the results.

Open `Tokyo Majin Gakuen Kenpuchou (English).m3u` in your emulator to play Kenpuchou, and
`Tokyo Majin Gakuen Oboro Kitan (English).cue` to play Oboro Kitan.

### Check the result

| File | Size | SHA-1 after patching |
|---|---|---|
| `Tokyo Majin Gakuen Kenpuchou (English) (Disc 1).bin` | 731,664,864 bytes | `1e93119f4e7f9b9f8a7b22a5c8fb47afba6d15dc` |
| `Tokyo Majin Gakuen Kenpuchou (English) (Disc 2).bin` | 757,249,920 bytes | `e225b8d05aaecca257dba262185fd5e7491181b1` |
| `Tokyo Majin Gakuen Oboro Kitan (English).bin` | 844,353,888 bytes | `4d0a238ec059a4c1485f7f8c7199fc2863952fc5` |

The patched images are larger than the originals: files that grew were moved to the end of the disc.

## After patching

Start a new game, in Kenpuchou from disc 1. A save made with the Japanese game will not show its
names and text correctly. An emulator save state made on the Japanese game keeps the old program
and text in memory, so boot the game fresh instead. In-game saves on a memory card work.

**Changing discs.** Kenpuchou asks for disc 2 before chapter 14, and for disc 1 again for the side
stories. Open the `.m3u`, and when the game shows the picture asking for the other disc, use your
emulator's change-disc command (in DuckStation, Switch to Next Disc). Change discs only when the
game asks. At any other moment the game crashes, in Japanese as in English. Disc 2 cannot start a
game by itself.

**One memory card for both games.** Oboro Kitan reads your Kenpuchou saves from the memory card.
The new tale and most of the campus can be played without them, but the Ruins, the side stories
and the Class 3-C story need a Kenpuchou save. So give both games the same memory card. In
DuckStation, for example, use one shared memory card file for both games, or set each game's own
settings to the same memory card file.

**Oboro Kitan's first start.** The first time Oboro Kitan starts, it shows a notice that it found
no system data of its own on the card. That is normal. Press Circle, choose Yes and carry on. The
game makes its system data when you save at the Archery Range or the Old School.

To burn the discs to CD-R for a real console, burn each `.cue` to its own disc. Kenpuchou's discs
fit a 74-minute CD-R. Oboro Kitan needs an 80-minute CD-R.
