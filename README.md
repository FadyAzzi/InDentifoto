<h1 align="center">InDentifoto</h1>

<p align="center">
  <strong>An AI photo organiser for Windows that finds the people, pets, places and things in your photos, and never sends a single one of them anywhere.</strong>
</p>

<p align="center">
  <img alt="platform" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4">
  <img alt="AI" src="https://img.shields.io/badge/AI-on%20your%20computer-f5a623">
  <img alt="uploads" src="https://img.shields.io/badge/uploads-none-brightgreen">
  <img alt="telemetry" src="https://img.shields.io/badge/telemetry-none-555">
  <img alt="price" src="https://img.shields.io/badge/price-free-ff6b5a">
</p>

---

## What it is

Years of photos end up spread across folders, phones, flash drives and
external disks, and finding "every photo of Mum" means scrolling
through all of them.

InDentifoto reads those folders and builds its own index. It recognises
**faces** and groups them into people you can name, finds **pets** and other
animals, names the **places** photos were taken, spots everyday **things**,
reads **text** that appears in photos, and measures their **colours**. Then
you search the way you think: a name, a place, a year, "dog on the beach",
"birthday cake", or a word written on a sign.

The part that matters most is where the work happens. **Every AI model runs
on your computer.** The models ship inside the installer, so nothing is
downloaded on first run, and network access is blocked inside the program
itself apart from the update check. You can watch that block refuse a real
connection in Settings > About.

Your originals are **only ever read**. InDentifoto never edits, moves, renames
or deletes a photo. Its own index lives in your user profile.

---

## Download

Grab the latest **`InDentifotoInstaller.exe`** from the
[Releases page](https://github.com/FadyAzzi/InDentifoto/releases) or
[Direct Link](https://github.com/FadyAzzi/InDentifoto/releases/latest/download/InDentifotoInstaller.exe).

Run it and follow the wizard.

**Requirements:** Windows 10 or 11, 64-bit. Nothing else.

No Python, no model downloads, no account. The installer carries everything
InDentifoto needs, including every AI model, and it works fully offline.

---

## Features

### People

- Faces are found and grouped automatically, using two face recognisers
  together for fewer mistakes. Give someone a name once, and new photos of them
  are added to that person by themselves.
- **Merge** two groups that are the same person, **move** faces between
  people, and say **"Not this person"** when it gets one wrong. That decision
  is remembered, improves the group, and can be undone.
- **"Might these also be...?"** suggestions to accept or reject with one click.
- A **Faces** view shows every face of a person side by side, so mistakes
  stand out.
- Open a photo and a square is drawn round each person with their name. Click
  any face to say who it is.
- Look-alikes are handled carefully: two people who appear together in one
  photo are never grouped together automatically, which keeps twins apart.

### Pets

- Dogs, cats, birds, horses and other animals, grouped by kind.
- **Your pets:** the same animal across many photos is suggested as one pet,
  to name, merge and correct just like people.

### Places

- Photos with a location are named and grouped by town, area, region or
  country, using a world place database **built into the app**. No location
  is ever looked up online.
- A **world map** view of where your photos were taken.

### Things and smart search

- Everyday things (cars, cakes, flowers, drinks, boats and dozens more) are
  recognised, each with a square showing exactly where it was found, so a
  wrong guess is easy to spot and remove.
- **Search by description:** "sunset over water", "group photo", "kids
  playing". The on-device AI understands what is in each picture.

### Text in photos

- Words written in photos (signs, cakes, documents, screenshots, menus) are
  read and searchable.
- Search **text in photos**, **file names**, both, or everything at once.

### Colours

- Pick a few colours, or type your own, and find the photos where they
  appear. Choose how close a match counts and how much of the photo it must
  fill.

### Libraries

- Keep **separate libraries**, for example one for your own photos and one
  for each flash drive or external hard drive. Each keeps its own people,
  names, places and albums, and is there when you come back.
- A drive that returns under a different letter (E: one day, F: the next) is
  recognised and followed, so nothing is added twice and names are kept.

### Collect and copy

- **Copy to Folder** from any person, pet, place, thing, album or search:
  every photo starts ticked, untick the ones you do not want, and copy.
  Originals are never touched; copies keep their dates, never overwrite
  anything, and are checked after copying.
- **Albums** and **Favourites**, without copying or moving anything.
- **Duplicates:** finds copies, resized and re-saved versions, and copies the
  best of each.
- **Rename** anything and **choose its picture** from the photos inside it.

### Formats

- **Photos:** JPEG, PNG, HEIC/HEIF (iPhone), WebP, TIFF, BMP and GIF.
- **Camera RAW:** CR2, CR3, NEF, ARW, RAF, DNG, ORF, RW2, PEF and more.
- **Videos:** MP4, MOV, M4V, AVI, MKV, WEBM, 3GP, MTS and more, with their
  date and location, and people, pets and things found inside them.

### Everyday comfort

- **Refresh** (F5) brings the library up to date and only looks at what
  changed. Nothing scans behind your back unless you turn that on.
- Hover any button to see what it does.
- Dark, calm design built for long browsing sessions.

---

## Privacy

InDentifoto was built so that a photo of your family never has to leave the
computer it is on.

- **Nothing is uploaded.** Faces, pets, places, text and colours are all
  worked out on your computer.
- **Network access is blocked inside the program.** The only exception is
  asking GitHub whether a newer version exists, which sends nothing about you
  or your photos and can be switched off in Settings > Network.
- **No account, no telemetry, no ads.**
- **Updates are verified.** An update is downloaded only when you choose to
  install it, checked against the checksum GitHub publishes for it, and run
  only with your permission.
- **The log records what the app did, never what it saw:** no names you
  typed, no locations, no file paths.
- **Forgetting really forgets.** When you clear people or remove a folder,
  the data is erased from the index files on disk, not just hidden.
- Uninstalling offers to remove InDentifoto's index as well. Your photos are
  never touched.

---

## Keyboard

| Keys | Does |
| --- | --- |
| `Ctrl` `F` | Search |
| `Ctrl` `O` | Add a photo folder |
| `F5` | Refresh |
| `Ctrl` `A` / `Esc` | Select all / clear the selection |
| `Alt` `Left` or `Backspace` | Back |
| `F2` | Rename the person, pet or album you are looking at |
| `Left` `Right` `Home` `End` | Viewer: previous, next, first, last |
| `F` `I` `P` `Space` | Viewer: favourite, details, who is who, slideshow |
| `+` `-` `0` | Viewer: zoom in, out, fit |
| `Ctrl` `,` / `F1` | Settings / Support |

---

## Built with

Every AI model InDentifoto ships is licensed for anyone to use and share:
YuNet and SFace (OpenCV), Intel's face model (Open Model Zoo), YOLOX, CLIP
and PaddleOCR, under the MIT and Apache 2.0 licences, plus the GeoNames place
database (CC BY). The full list, with every licence, is in
Settings > About > Third-party licences.

---

## Author

**Fady Azzi**

Part of **InCyberField**, a suite of free security and privacy tools.
[fadyazzi.com](https://fadyazzi.com)

Copyright © 2026 Fady Azzi. All rights reserved.

---

## NOTE

Some anti-virus products or EDRs might block the download of the exe file, as it
is not yet signed with a code-signing certificate. You can download the zip file
as a workaround.

Windows SmartScreen may also show "Windows protected your PC" the first time.
Choose **More info**, then **Run anyway**.

Please download the latest exe or zip version from the "Releases" section on the
right, or use the direct links below.

Direct link to the exe is:
https://github.com/FadyAzzi/InDentifoto/releases/latest/download/InDentifotoInstaller.exe

Direct link to the zip is:
https://github.com/FadyAzzi/InDentifoto/releases/latest/download/InDentifotoInstaller.zip
