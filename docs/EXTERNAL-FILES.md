# Covers, CUE sheets and lyrics that live beside your music

Hexa can read cover art, a CUE sheet and synced lyrics straight from your music folders.
Put the files next to the audio files they belong to, inside a folder you have added to
Hexa's library.

One album folder can hold all three:

```
Music/Pink Floyd - Wish You Were Here/
├── Wish You Were Here.flac
├── Wish You Were Here.cue
├── Wish You Were Here.ttml
└── cover.jpg
```

## 1. Covers (image or video)

| Cover | Extensions | Largest file | Names it looks for |
|---|---|---|---|
| Still image | `.jpg`, `.jpeg`, `.png`, `.webp`, `.bmp` | 40 MB | the track's filename, the album name, or `cover`, `folder`, `front`, `album`, `albumart`, `artwork` |
| Video | `.mp4`, `.m4v`, `.mov`, `.webm` | 150 MB | the track's filename, the album name, or `cover`, `folder`, `front`, `album`, `albumart`, `artwork` |

**Which still image wins**, first match first:

1. an image named after the track or the album in the same folder (this overrides the
   artwork embedded in the file);
2. the artwork embedded in the audio file;
3. a generic folder cover — `cover`, `folder`, `front`, `album`, `albumart`, `artwork`, in
   that order, ignoring case (**only used when the track in that folder has no embedded
   cover**);
4. the poster frame of a video cover, if there is no still image.

> **Note on generic cover names:** A generic still cover (`cover.jpg`, `folder.png`,
> `front.jpg`, etc.) is only read if the track in that same folder is coverless. If your
> tracks already have embedded artwork and you want an external image to override it, name
> the image after the **album** or the **track** instead.

Examples:

- **Generic cover (coverless tracks)** — any of these next to a coverless
  `Wish You Were Here.flac`: `cover.jpg`, `folder.jpg`, `front.png`, `album.webp`.
- **Album cover (overrides embedded art)** — `Wish You Were Here.jpg` beside
  `Wish You Were Here.flac`.
- **Track cover (overrides embedded art)** — `Shine On You Crazy Diamond.flac` with
  `Shine On You Crazy Diamond.png`.
- **Video cover** — `cover.mp4` or `Wish You Were Here.mp4` in the folder; a video named
  after the album or the track beats a generic `cover.mp4`.

**Video covers.** Put a looping video in the track's folder and turn on **Animated artwork**
in Settings. A hardware-decodable format such as standard H.264 `.mp4` gives the smoothest
playback and the least battery use; if a video won't play on the device's hardware decoder,
re-encode it, or turn on **Software accelerated covers** in Settings, which uses more
battery and can warm the phone.

## 2. CUE sheets (`.cue`)

Place the `.cue` in the same folder as the album file(s) it describes. Files whose name
starts with `.` are ignored.

**Which audio file it uses.** Hexa reads the `FILE "..."` line in the cue (any folder path
in it is ignored) and looks for a match in the same folder, in this order:

1. the exact filename, ignoring case;
2. the same name with illegal filename characters, quotes, underscores and extra spaces
   normalised;
3. the name without its extension — a cue that says `Album.wav` still matches `Album.flac`.

**What it reads.** Album and track `TITLE`, `PERFORMER`, `REM GENRE`, `REM DATE` (four-digit
year), `TRACK nn AUDIO` (non-audio data tracks are skipped) and `INDEX 01` (falling back to
`INDEX 00`), in `MM:SS:FF`.

**Encoding and size.** UTF-8 with or without a BOM, or Windows-1252, up to 512 KB.

**What you see in the library.** When a cue matches an audio file, Hexa lists the split
tracks and hides the single-file image, so the album doesn't appear twice. Rescan the
library after adding or editing a cue.

Examples:

- **Same name** — `Wish You Were Here.flac` with `Wish You Were Here.cue`.
- **Cue points at a `.wav` image** — `Wish You Were Here.cue` says
  `FILE "Wish You Were Here.wav" WAVE`; the folder actually holds
  `Wish You Were Here.flac`, and it still matches.
- **Spacing or case differs** — the cue says `FILE "wish_you_were_here (remaster).wav" WAVE`
  and the folder has `Wish You Were Here(Remaster).flac`.

## 3. Lyrics (`.ttml`, `.elrc`, `.lrc`)

A lyric file next to the track always wins over lyrics stored inside the file.

**Which one it reads.** Extensions are tried in this order: `.ttml`, then `.elrc`, then
`.lrc`. Word-by-word timing (TTML, Enhanced LRC) is preferred over line-by-line LRC.

**How it finds the file.** Either the track's filename (`01 - Shine On.flac` →
`01 - Shine On.ttml`) or the track's title, matched ignoring case, illegal filename
characters, quotes and apostrophes, with spaces, underscores and bracket spacing normalised.

**Plain text.** A `.txt` file is not loaded as lyrics. Untimed text inside an `.lrc` or in
the file's own tag is still shown.

Examples:

- **By filename** — `01 - Shine On.flac` with `01 - Shine On.ttml` (or `.elrc`, or `.lrc`).
- **By title** — `01 - Shine On.flac` tagged *Shine On You Crazy Diamond*, with
  `Shine On You Crazy Diamond.lrc` in the same folder.
- **All three present** — `01 - Shine On.ttml`, `01 - Shine On.elrc` and `01 - Shine On.lrc`
  in the folder: Hexa reads the `.ttml`.

## 4. Complex track and album names (illegal characters)

Android and Windows don't allow `\ / : * ? " < > |` in filenames, so albums or tracks with
those characters in their tags can't be saved verbatim on disk. Hexa normalises both sides
before comparing filenames for covers, CUE targets and lyrics:

- **Illegal characters stripped:** `\ / : * ? " < > |` are removed completely.
- **Quotes and apostrophes stripped:** straight and curly quotes (`' " ‘ ’ “ ” \``) are
  removed, so `Don't` and `Dont` match.
- **Spaces and underscores:** underscores (`_`) and repeated spaces are treated as a single
  space.
- **Brackets and case:** uppercase/lowercase is ignored, and extra or missing spaces around
  `(...)` and `[...]` are normalised (`Title (Deluxe)` matches `Title(Deluxe)`).

**How to name your file:** simply **drop the illegal characters** rather than substituting
different punctuation (for example, omit `:` or `?` instead of replacing them with `-`).

Examples:

- **Colon & question mark in album tag** — album tagged `What's Going On?: Deluxe Edition`
  → name the cover `Whats Going On Deluxe Edition.jpg` (or `What's Going On Deluxe Edition.mp4`).
- **Slash & colon in track tag** — track tagged `Part 1/2: "Awakening"`
  → name the lyrics `Part 12 Awakening.ttml` (or `Part_12_Awakening.lrc`).
- **Asterisk & brackets** — album tagged `Live *1994* [24-bit]`
  → name the cover `Live 1994[24-bit].png` or `Live 1994 [24-bit].png`.

## If a file doesn't show up

- **Permissions.** Hexa can only see files inside the folders you granted it in the library
  folder settings.
- **Rescan.** Run a library rescan after adding a cue or a new cover, and switch tracks (or
  restart playback) to pick up a newly added lyric file.
