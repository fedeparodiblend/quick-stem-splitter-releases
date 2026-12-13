# Quick Stem Splitter

A small Mac app: drop a song, click once, get its stems. The separation runs on your Mac (Apple silicon), not in the cloud.

<img src="QSS%20Screenshot.png" width="632" alt="Quick Stem Splitter">

- **Stems:** vocals and instrumental; or vocals, drums, bass and other; or the drums split into kick, snare, toms,
  hi-hat and cymbals too.
- **Output:** 24-bit WAV files in a new "Song Stems" folder, tagged with the detected tempo and key. The stems add up
  exactly to the original song.
- **Free.** By Fede Parodi.

## Install

1. Download the `.dmg` of the [latest release](../../releases/latest) and drag **Quick Stem Splitter** to Applications.
2. The first time you open it, macOS blocks it, because the app is not notarized by Apple. Open
   **System Settings › Privacy & Security**, scroll down and click **Open Anyway**. This is needed once.
3. On its first start the app downloads its separation models (about 2 GB), once. You choose where they go: on this Mac,
   or in a folder such as an external drive. If you downloaded them before, click **Locate…** and choose that folder.

Settings (**⋯**, or ⌘,) shows where the models are, and moves, relinks or deletes them. Updates: **check for updates** at
the bottom of Settings. It installs the new version and reopens. Your models stay where
they are.

**Requirements:** a Mac with Apple silicon (M1 or later) and macOS 27 or later. About 2 GB of free space for the models.
Memory: 16 GB recommended.

## Privacy

Your songs never leave your Mac. The app goes online only to download its models (once) and when you check for
updates.

## Models and credits

| Model | Used for | Authors | License | Where the app gets it |
|---|---|---|---|---|
| Mel-Band RoFormer (vocals) | Vocals | Kimberley Jensen | MIT | This repository's `models-1` release, converted to MLX |
| HTDemucs FT | Drums, bass, other | Meta AI (Demucs) | MIT | This repository's `models-1` release, converted to MLX |
| MDX23C DrumSep | Drum parts | aufr33, jarredou | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) | This repository's `models-1` release, converted to MLX (format only; shared under the same license, for non-commercial use). Optional: without it, every other kind of split works |

Built with [mlx-audio-separator](https://pypi.org/project/mlx-audio-separator/) (MIT) and Apple's
[MLX](https://github.com/ml-explore/mlx) (MIT).

## Disclaimer

Quick Stem Splitter is provided as is, without warranty of any kind. Use it with audio you have the rights to.
