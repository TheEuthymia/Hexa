Three things that were getting in the way.

## Cover art on the mini player

- **The cover sometimes came up blank** on the mini player and the player screen, and stayed that way until the artwork was drawn again
- It now takes whatever size of that cover is already in memory, so it appears at once and sharpens in place instead of leaving a hole

## DoP and fixed rate

- **Selecting DoP struck out the rates in Fixed rate** even with nothing playing, which made the list look broken rather than informative
- Those rates are now greyed out only while a DSD track is actually going out, which is the only time they mean anything

## USB Exclusive while the phone is busy

- **Playback hiccuped when the phone was doing something demanding** in the background — the output ran dry for a moment and the gap was audible
- The buffers behind the DAC are twice as deep, and each transfer now carries about two milliseconds of audio at the frame interval the DAC actually runs, rather than a fixed packet count
- A single write can be twice as large, so there are fewer of them, and the queue is deep enough to ride out a stall

`Hexa_v4.2.1.apk` — 16853967 bytes

```
SHA-256  965714129838122a55a9c0491180c3516b7569d4a046ca39ff99fb4cfe2ca80d
```

