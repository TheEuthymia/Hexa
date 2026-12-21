# 4.3.0
## What's New
- Full-screen artwork (off by default in UI & Customisation): Displays your cover edge to edge at the top of Now Playing, seamlessly feathered into a blurred backdrop pulled from the artwork itself. Opening lyrics smoothly dims the backdrop so text stays easy to read.
- Redesigned fast scroller: A floating edge pill that morphs into a grip handle with an animated index badge when dragged. Scrolls continuously pixel-by-pixel instead of snapping row by row, keeps cached covers visible while scrubbing, and loads uncached covers the moment the scrollbar stops moving—even before you lift your finger.
- Multi-select in Search: Select tracks, albums, artists, and playlists straight from search results just like in Library. Match highlights now apply only to the field that matched.
- Cleaner output chain sheet: Simplified monochrome design with a single status pill—showing Bit-Exact only when nothing modifies the signal, with stage-by-stage details whenever anything does.
- Upgraded dithering: High now uses high-pass TPDF dither and Very High uses continuous per-channel noise shaping, both running in double precision with bounded error. Dithering only activates when output bit depth is actually narrower than the source.
- Richer duet lyrics parsing: Recognizes speaker labels in braces, brackets, plain names, or after timestamps (including role prefixes), with tighter edge alignment and extra spacing between speaker changes.
## Fixes & Improvements
- True 24-bit AAudio output: Writes packed 24-bit audio directly without falling back to another format, with full-range float-to-integer scaling so silence stays silent and peaks hit true full scale.
- Honest codec reporting: Lossy tracks no longer display an invented bit depth or claim to be bit-perfect.
- Zero-lag status bar transitions: Fixed layout shifts and frame drops when opening or closing the player screen as the status bar hides and reappears.
- No first-frame blur on new tracks: Pre-warms full-screen artwork so tracks you've never played before open sharp instead of briefly appearing blurred.
- Missing DSD durations: Reads track length directly from the file header when DSD tags omit it.
- Library polish: Removed quality pills from track rows for a cleaner layout, fixed FastScroller startup crash on short/empty viewports, eliminated main-thread LRU cache snapshot lag during fast scroll, and prevented settings card descriptions from crowding toggle switches.
- Folder cover priority: Cover images stored alongside your audio files now take precedence over embedded artwork.
