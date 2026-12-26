# 4.4.5

## What's New
- **Exclusive output at the depth the device takes**: MMAP and Direct no longer take their bit depth from the policy's format list, so a device that accepts 32-bit is no longer held at 16. The exclusive stream runs on AAudio's callback with a ring buffer, and the depth is tried in order — 32-bit, 24-bit, 16-bit, float — with the one that opens remembered.
- **Per-device output profiles**: a DAC, a headset and the speaker each keep their own output mode, rate and bit depth, swapped in when the route changes.
- **Disc numbers**: an album of several discs sorts by disc then track, splits into per-disc sections, and numbers each row from its own disc.
- **Tablet and landscape**: screens scale with the window, a tablet landscape gets its own player arrangement, and in landscape the player hides the system bars and pads for the cutout on each side. The lyric panel scales its text to the height and width it is given.
- **Animated covers**: software decoding is dropped to keep the CPU on the audio — hardware decode only now, and the CPU setting is gone. The cover pauses with the track and resumes on play, holds the previous cover while the next one loads, and the neighbouring tracks in the queue are prepared ahead.
- **Folders**: a folder tree built once and shared by the library, the covers and the lyrics, and a folder page that keeps its header while the list scrolls under it.

## Fixes & Improvements
- Position and crossfade count only the frames that have left the sink, so the seek bar no longer runs ahead of what you hear.
- A shared stream whose hardware rate or format differs is reopened in the endpoint's own, and a sink that disconnects is retried three times before playback stops.
- The quality pill measures its text and shrinks to fit instead of scrolling.
- A blocked device is shown the reason, and a trial pauses when that device unlocks its code.
- Full-screen artwork notes that it does not apply in landscape.
