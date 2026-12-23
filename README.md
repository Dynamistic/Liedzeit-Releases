<div align="center">

<img src="media/icon.png" width="96" alt="Liedzeit icon">

# Liedzeit

### Lyric files with the original, the translation and the time of every line.

For anyone who listens to songs in a language they don't speak. Give it an album, and it makes lyric files that show every line with its translation at the moment you hear it.

<a href="https://github.com/Dynamistic/liedzeit-releases/releases/latest/download/Liedzeit-setup.exe"><img src="media/download.png" height="50" alt="Download for Windows"></a>

[What's new](https://github.com/Dynamistic/liedzeit-releases/releases/latest)
&nbsp;·&nbsp; [Questions](#questions)

<img src="media/overview.webp" width="880" alt="The app with an album loaded: the lyrics beside their translation, a marker on every line of the waveform, and the karaoke view">

</div>

## From an album to lyric files

A good lyric file is slow to make by hand: you look for the text, match the translation line by line, and time every line by ear.
Liedzeit does it for the whole album. It isolates the voice in the recording, places every line and word on it, and shows you the few
lines worth a second look.

- **Two languages in one file**: the original and the translation, side by side, in every line
- **Every word has its time**, so players that can will follow the text word by word
- **Repeats are found by themselves**: when lines come back in the recording, they come back in the file
- **Your music files stay as they are.** Lyrics go into them only if you ask for it and approve the list

## Find it, fix it, read along

| | |
| --- | --- |
| **Texts and translations** | Paste your own, or let Liedzeit look the album up and write a request for your Claude chat. You copy it there and copy the answer back. |
| **Fine-tuning** | Drag a line on the waveform, tap along with the recording, or edit the finished file. Undo is always there. |
| **Karaoke** | Eight ways to read along, up to full screen. |
| **Files for everywhere** | `.lrc` for music players, subtitles, plain text and a Word document. |
| **A whole evening's work** | Line up several albums and let them run one after the other. |

## Make it yours

<div align="center"><img src="media/settings.webp" width="760" alt="The settings: colours, style, text size, layout, contrast and movement"></div>

Pick a **Scrapbook** look, with paper, ink, hand lettering, and clips, pins and tape, or a plain **Modern** one. Set your own font,
text size, spacing and what opens first.

**Every colour theme comes light and dark**, or follows Windows:

<div align="center"><img src="media/themes.webp" width="640" alt="Liedzeit in the colours of every theme"></div>

## Install

1. Download [**Liedzeit-setup.exe**](https://github.com/Dynamistic/liedzeit-releases/releases/latest/download/Liedzeit-setup.exe) and run it.
   Windows asks for permission because it installs to *Program Files*.
2. Open Liedzeit from the Start menu.

If Windows shows "Windows protected your PC", choose *More info*, then *Run anyway*. It appears for new programs that few
people have downloaded so far.

The first time you time a track, Liedzeit downloads its speech models once, about 4 GB.

**Updates** come by themselves: when one is ready, *About* says so and one click installs it. What you saved stays.

**Requirements:** Windows 10 or 11 (64-bit) and 10 GB of free space. A graphics card with DirectX 12 is recommended; without one
the processor does the timing, which takes much longer.

## Privacy

- Your music, your texts and the timing stay **on your computer**. There is no account and no server.
- To look an album up, Liedzeit asks MusicBrainz and LRCLIB with its name, performers and titles. lieder.net, Oxford Song and YouTube
  are off until you switch them on.
- The models come from Hugging Face, updates from GitHub. The request for Claude goes nowhere until you paste it yourself.

## Questions

<details><summary><b>Does it cost anything?</b></summary><br>No. The request for Claude is pasted into your own Claude chat, so there is nothing to pay on top. The timing model (MMS) is licensed for non-commercial use, so Liedzeit is for personal use.</details>
<details><summary><b>Which languages?</b></summary><br>Recordings in German, Italian, French, English, Latin, Russian, Czech, Spanish, Norwegian, Swedish, Danish, Dutch, Finnish, Hungarian, Polish, Portuguese, Catalan, Hebrew, Greek and Japanese. The translation is in English.</details>
<details><summary><b>Where is my data?</b></summary><br>In a folder on your computer. <i>About › Open data folder</i> shows it.</details>
<details><summary><b>Is there a version for phones or Mac?</b></summary><br>Not at the moment. Liedzeit is for Windows.</details>

---

<sub>© Dynamistic. All rights reserved. Liedzeit is proprietary software, free to download for personal use; see [LICENSE](LICENSE). This page hosts
the installers only: the "Source code" archives GitHub adds to every release contain just this page.</sub>
