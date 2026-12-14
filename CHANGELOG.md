# Changelog
All notable changes to Nyq. Format: Keep a Changelog.

## [Unreleased]

## [1.0.0-beta.1] - 2026-12-14

### M13 - Phone Home and Library
- Phone Home: the Continue listening and Output cards are more compact, and the list has more room under the last row.
- Phone Library: the sort menu also has the Source choice (This device, All sources, each linked device) once a device is linked.
- Tablet portrait Now Playing: the gaps between art, title, transport and volume are more even.
- Now Playing (phone, tablet portrait, tablet landscape, landscape phone): a paused cover is slightly smaller and dimmed; it animates back to full size and brightness when playing resumes (instant with reduce motion).
- Now Playing (phone): the closed "Up next" bar has no background and its text is centred; the panel's background fades in as it opens.

### M14 - Now Playing layout
- Now Playing: spacing now adapts to every screen size; times line up.
- Now Playing (phone, tablet portrait): the elapsed time and the remaining/total time sit at the two ends of the progress bar, in fixed-width labels, so the bar keeps its length.

### M1 - Audio safety
- Nyq no longer plays through Android to a connected USB DAC before it has access. It pauses (queue and position kept) and shows "Waiting for access to <DAC>" with "Allow access" and "Play through Android at a safe level". It never resumes by itself.
- If Nyq cannot get exclusive access after you allowed it, it says so and offers the same two buttons.
- When Android sends sound to a USB device, Nyq uses a digital volume in dB, starting at your Start level (default -48 dB), within your Maximum level. Android's own volume is not changed. The Signal path shows "Android output to <DAC>", the digital volume and an amber dot.
- Diagnostics shows the USB access state, claim result and reason, safety state, volume-fixed flag, device type.
- New setting Settings > Output > Advanced: "Buffer ahead for DSD upsampling" (2, 4 or 8 s, default 4 s). PCM to DSD64/DSD128 renders ahead, starts after 300 ms and fills the buffer first.
- Changing gain, EQ, crossfeed or polarity during DSD upsampling re-renders from the current position (at most once per 150 ms). DAC hardware volume does not.
- The audio render thread reports to Android's performance hint (Android 12 and later).
- Huawei and Honor devices get a Settings > Playback card about background playback, with a button to the app's system settings.
- Diagnostics: events above max(3 x median, 50 ms), read waits over 100 ms and underruns are kept (8 largest, 8 newest) with device context; output buffer shown with its minimum.

### M2 - Library and data
- Tapping a song in Songs now queues the whole list you see, starting at that song, so Previous goes to the song before it. Settings > Playback > "Tapping a song in Songs" can switch to "Play just its album".
- Album headers (Songs, Album screen): Play next, Add to queue and Add to playlist work for the whole album, in album order, with a message and Undo.
- Favourites: a heart in Now Playing, the song menu and the track info sheet. A fixed Favorites playlist sits at the top of Playlists. Most played and Recently played lists are added.
- Listening: Library > Listening shows time listened, top songs, albums and artists, and recent plays for week, month, year or all time. A play now counts after half the song or 4 minutes. Settings > Library: pause history, clear history, hide the built-in lists.
- A new playlist appears at once; tapping Create twice makes one playlist, and an existing name is refused.
- Backups now include favourites and listening history. Older backups still restore.

### M3 - App shell
- Settings is now a gear at the top right, next to the menu, on every screen with a top bar. The search icon is gone from the top bar (Search stays in the navigation). Settings left the side rail and the phone bottom bar.
- Tablet Library: the player now lives inside the Browse card, at its bottom, instead of a bar over the list. Collapsed, it shows the cover and a play button; tap the cover for a player card with seek, skip and Open Now Playing. Expanded, it shows the cover, title, progress and controls. Opening Home, Search or an album turns it into the player bar in one move, and back. The A-Z letters now spread down to the bottom of the Browse card. Both lists scroll to their last row.
- The "DAC unplugged" banner has more room and a Dismiss button. It comes back at the next plug or unplug.
- The N logo opens About: version and build, What's new, Licences and Diagnostics. What's new shows once after an update; turn it off in Settings > About > "Show What's new after updates".

### M4 - Now Playing

- Loudness tiles are the same size, whatever they show.
- Every step in Signal path that has a matching setting opens it, scrolls to it and highlights it for a moment. Back returns to the same tab.
- Meters: each title is centred over its own graph. On the tablet the spectrum is wider than the VU pair; on the phone they stack.
- The VU bar turns amber from -6 dBFS and red from -1 dBFS. The spectrum uses one colour.
- The cover on Now Playing comes in Small, Medium and Large. Pinch it, or choose in Settings > Appearance. Each window type remembers its own size.
- Long-press the volume row, or use "DAC volume type" in the menu, to change how Nyq treats a USB DAC. A change never makes it louder: the volume drops to a safe level first.
- Fullscreen art and Ambient buttons are at least 48 dp with room between them; the moon button is easier to hit.
- Home: Continue listening and Output stay at the top while the albums scroll. Home has no separate player bar.
- The Output card splits into two equal halves with the line in the middle.
- The cover is centred in its space at every size.
- Fullscreen art and Ambient fade and grow in, and shrink out.
- The VU title is centred over the left and right bars.
- Hiding the status bar no longer moves the cards.
- Switching between Queue, Signal path, Loudness, Meters and EQ slides.
- Signal path highlights have even margins; the highlighted setting fades in.
- Scrolling lists fade out at an edge they can still scroll past, so rows are not cut off hard.
- On Home the albums scroll behind the pinned Continue listening and Output cards and fade out under them.
- Now Playing tabs change with one plain slide, so old and new text never mix.
- On tablets the Albums grid shows whole rows on its first screen and snaps to rows while scrolling; the quality filter sits at the left of the sort row and the sort caption right beside the sort icon, with a thin separator. If a third row almost fits, the covers shrink slightly so three whole rows show.
- Home: the fade under the pinned cards starts a little lower.

### M5 - Text and badges
- Songs, albums and the queue show a format badge: Lossy, CD, Hi-Res or DSD, each with its own colour. Pick Auto, Full, Compact or Off under Settings > Library > Format badges.
- Hi-Res now means more than 16 bit or more than 48 kHz, the same everywhere (badge, filter, amber text). Some 17 to 23 bit and 48 to 88.2 kHz files change tier.
- Setting descriptions, hints and notices are no longer cut off; they wrap to as many lines as they need.

### M6 - Motion
- The Library player card and the docked player show only the cover, title, artist and album, format, seek bar with times, and previous / play / next. The output chip, the Open Now Playing button and the close button are gone. Tap the cover to open Now Playing; the card closes by tapping outside it or with Back, and stays open after you close Now Playing.
- The play/pause icon morphs between the two shapes, also when playback changes from the notification or a DAC unplug.
- Favouriting pops the heart briefly.
- Fixed: the heart in Now Playing now saves the favourite (it was outside the app's favourites and queue-action providers).
- Now Playing grows out of the Home Continue listening card (container, cover, colour, border, labels on one timeline) and closes back into it; other sources still slide. Reduce motion cross-fades in 150 ms.
- Now Playing now grows out of the docked player, the player card (tablet), the collapsed strip's cover and the mini bar (tap or drag). It closes back into whichever player is visible, or slides down if none is.
- Back on Android 14+ shrinks Now Playing with the gesture. The seek bar and transport scale in late.
- Track change: the cover slides and fades, the title fades; swiping the cover past a third (or a flick) skips.
- Album open: the cover moves into the header and the page fades in and rises. Play next and Add to queue fly a small cover to the player when one is showing; queue rows animate.
- The output dot and pill ease between states, and the DAC and Waiting for access banners slide in and out.
- Meters rise from the floor when shown. Albums grid and list switch moves the covers and keeps the first album.
- Launch: animated N on Android 12+, static N on older versions.
- The Home card's play button morphs, an unfavourited heart fades to its outline, and the genre page grid/list switch moves the covers.

### M7 - Fixes and EQ
- Hiding or showing the status bar moves the whole screen up or down once, smoothly. Peeking at the bar with a swipe moves nothing.
- On Now Playing the cover changes track only on a quick sideways flick. It never follows your finger. With no track to go to, it bounces.
- EQ now has Graphic and Parametric modes. Graphic: ten sliders with six ready-made presets. Parametric: a response curve and a band list.
- New full-screen graph editor: drag dots for frequency and gain, pinch for width, long-press to add a band, A/B to compare with EQ off.

### M8 - Safety and volume fixes
- Playing through Android to a USB DAC now always starts at your safe Start level, on every device type including music players, and shows the dB volume slider. The volume keys move it in 1 dB steps. The level shown, the level played and the level in Diagnostics are the same number.
- Allowing USB access is now recognised on Android 12 and later, and Nyq tries to take the DAC right away. If the player keeps the DAC for itself, Nyq says so and plays through Android at a safe level.
- DAC with its own knob: the level stays at 0 dB. The speaker icon turns Software volume on and off; the volume keys follow it. If a DAC does not confirm its volume, the row says so.
- No more gap at every track change on the phone's own output when tracks have the same format.
- The meter thread no longer runs when no meter is visible; EQ and meter counters say what they cover and show 0 when switched off.
- Diagnostics no longer counts normal write waits as stalls, and no longer queries Nyq Link when it is not installed.
- On music players, Nyq offers the music player (DAP) layout once. It never switches by itself.
- Media controls: track and disc number, a larger cover and a standard transport notification, so lock screens and phone "islands" that follow Android's media standard show Nyq. A favourite heart sits after the standard buttons.

### M12 - Now Playing polish, sharing and a new default font
- Now Playing: art, title, scrubber, buttons and volume now share one left and right edge. On a tablet in portrait the column is narrower and centred. The art has a soft shadow and shrinks first when the screen is short.
- The song info line no longer repeats the length. Tap the right time to switch between time left and total time.
- Shuffle and Repeat are grey when off and accent coloured with a dot when on. Repeat goes off, all, one. The collapsed queue bar is slimmer.
- New Share: from the menu or by long-pressing the cover, make a picture card (Story, Square or Minimal) and share it or save it to Pictures/Nyq. Add your gear in Settings > Sharing.
- USB DACs show the current they say they may draw. Diagnostics has an optional Estimate DAC power draw test.
- Plus Jakarta Sans is now the default font. If you chose a font before, your choice stays.

### M11 - Nyq Link 0.1.0 and library scan
- Nyq finds the renamed Nyq Link (`com.nyq.link`) and asks for its permission. Nyq Link shows as Nyq Link not installed, Update Nyq Link or Nyq Link ready (Settings, Play on, Diagnostics). You must pair your servers again.
- Nyq no longer asks Nyq Link for its list of servers. Linked servers show Connected or Not connected from the folders you added.
- Scanning has a time limit on every step. A server that does not answer is skipped, never removes your library, and the folder shows Waiting, Needs attention or Not connected, with Cancel and Retry in Settings > Library.
- The Library start screen shows the scan counts while scanning. Diagnostics has a Scan section with the state, what is in progress and the last stalls.

### M10 - Playback timing and library fixes

- Playback: the position, the track title and the play count now follow what you hear, not what is buffered ahead. Resuming after the DAC was released continues where you paused.
- New setting Pause between tracks (Off, 1 s, 2 s, 3 s). Gapless stays the default.
- The Favorites count (and Most played, Recently played) updates as soon as you favourite a song.
- Folders: new setting When a folder ends (Stop or Play the next folder); a folder's menu has Play next and Add to queue.
- Library: choose the order of the sections and hide the ones you do not use; the Artists list can show album artists only.
- The pinned album header in Songs is no longer faded; Peak, RMS and Headroom readouts are no longer buttons (Reset peak is a labelled button).
- Phones stay in portrait; tablets still rotate.

### M9 - Library layout
- Tablet Library: heading, count, quality filters, sort and one view button share a single row. The Browse card starts level with the first covers and its expand arrow sits above it. All horizontal gaps are one value (20 dp landscape, 16 dp portrait). Pinned lists that do not fit show as `+n`; each pin has its own icon or letter tile.
- Phone Library: the section tabs are the heading, with the count on the active tab only. An output button and the menu (Settings first) sit at the end of that row. Filters are chips, the A-Z column became a drag handle with a letter bubble, and the mini player is solid.
- Sorting treats numbers by value (`5am`, `19`, `21`, `1989`). Titles in other scripts get a last index entry.
- Cover badges use the quality colours again (Hi-Res, CD, lossy, DSD).
- Now Playing on a phone in landscape: a row of tab labels sits at the bottom right and opens the sheet over the right side; the volume, title size and times give way when the screen is short.

