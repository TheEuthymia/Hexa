# 4.4.0

**Clean install required.** This build is signed with a new key, so Android will not install it over an older Hexa — uninstall the previous version first.

## What's New
- **14-day free trial, then a lifetime unlock**: Hexa now runs on a trial with everything enabled, and after it a one-time ₹119 unlock. Your code is the 12-digit UPI reference number from the payment — enter it under "Have a code?" and the device is bound to it.
- **System-wide USB stream**: a new card in Playback & Output mirrors audio from other apps to a connected USB DAC in exclusive mode. The speaker stays muted while it runs, the DSP chain applies to the mirrored audio, and the hardware volume keys drive the DAC.
- **Animated artwork**: a looping video cover plays in place of the still cover on the player screen. Off by default, in UI & Customisation.
- **First-run setup**: welcome, update, folders, permissions, licence and Telegram in one flow instead of separate dialogs.
- **Accent from your wallpaper**: a new accent option that takes its colour from the system palette and follows the wallpaper.
- **Notification controls**: shuffle, repeat and close are buttons on the playback notification.
- **Clipping indicator**: the DSP panel turns red when the chain is clipping. The graphic EQ gained shelf bands at both ends, and coefficient changes ramp instead of jumping.
- **TTML lyrics**: word-level timing files are read, the lyrics offset now works in both directions, and background lines collapse as they leave the screen while the scroll holds its place.

## Fixes & Improvements
- Spectrogram: a linear frequency axis with proper windowing.
- Cover lookup: a cover named after the track or album, or a covers folder beside the album, is found before the folder default. A clip that fails on hardware is remembered rather than retried.
- Metadata: stream tags are read, and FFmpeg's result is trusted only when it found the core fields — MediaCodec is the fallback.
- Library: hiding a folder drops its tracks immediately, and a finished scan clears the folder caches.
- Playback: a failed start retries once on a fresh stream, starting playback stops a running system stream, and a plain-text lyric file no longer ticks the clock.
- Fast scroller: the drag is clamped to the track and the thumb stays under the finger.

## Guides
- Placing covers, CUE sheets and lyric files beside your music: [External files guide](https://github.com/TheEuthymia/Hexa/blob/main/docs/EXTERNAL-FILES.md).
