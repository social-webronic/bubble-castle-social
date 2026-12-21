# Bubble Castle Social

Posts, reels and assets for **Bubble Castle**, a mobile game by Webronic. Files here are served through GitHub Pages so Make.com can download them and post to Instagram, Facebook, YouTube and LinkedIn.

## Folder rule

Every post or reel gets its own folder, named **Date - Name**:

```
Dec 21, 2026 - Promo
Dec 24, 2026 - Christmas Reel
```

- **Date**: `Mon DD, YYYY`, with a three-letter month (Jan, Feb, Mar ... Dec).
- **Name**: a short title for the post. Avoid # ? % & in it.

## File names inside a folder

```
BubbleCastle_<Platform>_<Format>_<YYYY-MM-DD>_<Title>.<ext>
BubbleCastle_ALL_Reel_2026-12-21_Promo.mp4
```

- **Platform**: `ALL` when one file goes everywhere; `IG`, `FB`, `YT` or `LI` for a platform-only cut.
- **Format**: `Reel`, `Post`, `Carousel` (+ `_01`, `_02` ...), `Story`, `Cover`.
- No spaces in file names.

## File rules

- **Images are `.jpg`** (Instagram only accepts JPEG). Reels are `.mp4`.
- **Carousels**: 2 to 10 images. LinkedIn carousels are posted by hand.

## Social Calendar link

In the calendar's **Media File(s)** column (I), write `Folder/File` exactly as it is in this repo, spaces included. Separate carousel files with `|` (no spaces around it):

```
Dec 21, 2026 - Promo/BubbleCastle_ALL_Reel_2026-12-21_Promo.mp4
```

The sheet builds the public link in **Media Link(s)** (J) and writes each space as `%20`:

```
https://social-webronic.github.io/bubble-castle-social/Dec%2021,%202026%20-%20Promo/BubbleCastle_ALL_Reel_2026-12-21_Promo.mp4
```

> This repository is **public**. Do not store passwords, keys or private files here.
