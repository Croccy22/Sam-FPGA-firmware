# SAM FPGA firmware: changes

Newest first.

## Build 241 (2 Jan 2027)

- Small fixes and improvements.

## Build 240 (2 Jan 2027)

- The SamFPGA Enhanced version of Lemmings has a new logo on its title screen.

## Build 238 (1 Jan 2027)

- Lemmings can now be converted with SamFPGA Enhanced graphics: smooth at the Amiga's speed, up to 100 lemmings, and levels that load much faster.
- Lemmings' convert box now has one tick for SamFPGA Enhanced graphics, with Amiga sound as an extra; leave it off for the standard SAM version.

## Build 237 (1 Jan 2027)

- Fixed a rare fault where the Radio Station stopped waiting for the SAM while it was still loading a tune.

## Build 236 (31 Dec 2026)

- Every button in the Desktop now presses in when you click it, not just the File Manager's.

## Build 235 (31 Dec 2026)

- The Desktop's File Manager buttons now press in when you click them.

## Build 234 (30 Dec 2026)

- Small fixes and improvements.

## Build 233 (30 Dec 2026)

- Show hidden files on the SD Card page and in Sam Companion now shows the .info files that go with SAM files, so you can copy them off the card.

## Build 230 (30 Dec 2026)

- MOD player: the scope behind the tracker screen no longer shows black gaps.

## Build 227 (30 Dec 2026)

- Programs typed in after choosing SAM BASIC on the Desktop now work properly. Before, the second line you typed could be lost.

## Build 224 (29 Dec 2026)

- The small Xbox Nano controller now pairs and works.
- Find controllers now starts looking on the first press.
- Pressing Find mice no longer drops a mouse that's already connected.

## Build 220 (29 Dec 2026)

- WIFISETUP shows your Wi-Fi password as stars while you type it.

## Build 217 (29 Dec 2026)

- The SamFPGA Desktop has a new start-up sound. The old chimes are still there, in the Control Panel under Sound.

## Build 214 (28 Dec 2026)

- The live screen plays speech and other samples from the SAM's sound chip, and its beeper (needs FPGA V2 build 238).
- The ESP32 firmware is now version 2.0 Beta.

## FPGA firmware V2 build 238 (28 Dec 2026)

- The live screen and Listen now play speech and other samples from the SAM's sound chip, and the SAM's beeper.

## Build 211 (27 Dec 2026)

- Internet radio starts much sooner: the first tune could be more than a minute late.
- The Music tab says so when the MOD player isn't there to start a tune.
- Save to favourites puts the tune in your folder straight away, instead of when it finishes.

## Build 208 (27 Dec 2026)

- On a computer, Full screen on the Input tab now takes your keyboard and mouse straight away, until you press Escape.

## Build 206 (27 Dec 2026)

- SAMterm and the MOD Player keep the Input tab's full keyboard when the board restarts, after an update for example.

## Build 203 (27 Dec 2026)

- The live screen's sound is smoother, and no longer falls a second behind the picture after a Wi-Fi hiccup.

## Build 202 (27 Dec 2026)

- The Update tab has a link to Sam Companion, the app for Android phones and tablets.

## Build 196 (27 Dec 2026)

- MOD player: choosing another tune after one has played now plays the tune you picked.
- MOD player: it opens in the folder you last played from again.

## Build 194 (27 Dec 2026)

- The Load MOD Player button now shows Loading, Loaded or Failed on the button itself, with the reason underneath if it fails.

## Build 193 (27 Dec 2026)

- The MOD player now shows the level bars behind the notes to start with. Press E to change it, and your choice is remembered.

## Build 192 (26 Dec 2026)

- The level bars behind the MOD player's notes are dimmer, so the notes are easier to read.

## Build 191 (26 Dec 2026)

- The MOD player's notes screen (F4) can show moving level bars or a scope for each channel behind the notes. Press E to change it; it's remembered.
- The MOD player's Radio Station screen now says it plays MODs from Modland or your card.

## Build 188 (26 Dec 2026)

- Every key on the Input tab now works in the MOD player, including Esc and the F keys. Space no longer acts as Esc.
- Sound and the key buzz on the Input tab are now always on, so their two checkboxes have gone.

## Build 184 (26 Dec 2026)

- Videos saved with Record now show their correct length in galleries and file lists.
- Sound in recordings is full quality on devices that were saving it muffled.

## Build 182 (26 Dec 2026)

- Videos saved with Record keep their sound in step when the SAM is silent at the start or part way through.

## Build 180 (26 Dec 2026)

- In Full screen on a phone, you can use the whole screen as the trackpad, so your thumb doesn't cover the picture.

## FPGA firmware V2 build 237 (26 Dec 2026)

- The SAM's screen on the web page now shows only complete pictures, so busy games and demos no longer break up.
- The link between the FPGA and the ESP32 is more than twice as fast.

## Build 178 (26 Dec 2026)

- The Input tab has a Reset button, beside Full screen, that restarts your SAM after asking you to confirm.
- On a computer, the Input tab's joystick now uses Ctrl to fire, and Space presses the SAM's Space key.
- Listen on the Music tab no longer starts with a moment of what you were hearing last time.
- Auto adjust now has its own card at the bottom of the Input tab. It shows its own test screen on your SAM, finds the best setting, then restarts your SAM as normal.
- The Input tab has a Record button that saves a video of your SAM's screen, with its sound.
- The SAM's screen on the Input tab is smoother, and with the new FPGA firmware it no longer breaks up in busy games and demos.

## Build 163 (26 Dec 2026)

- Load MOD Player on the Music tab now tells you when the player has loaded, or that it timed out.

## Build 161 (26 Dec 2026)

- Web page: "Steady the picture" is now a single "Auto adjust" button at the bottom of the Input tab. Use it if small text shimmers in the picture there.

## Build 159 (26 Dec 2026)

- SamFPGA Desktop: SAM BASIC now opens with nothing listed, ready to type in, and saves to the SD card's main folder.
- Type DESKTOP in BASIC to go to the SamFPGA Desktop.

## Build 157 (26 Dec 2026)

- The OLED screen now looks after itself: it always dims (5 minutes at most) and goes to the screensaver (15 minutes at most), so "Never" has gone from the Display tab.
- The OLED's equaliser dims after your Dim After time and keeps moving while the music plays.
- Archive tab: ticking a title no longer scrolls the page, so it's easy to pick several. Click the title itself to go down to its picture and details.

## Build 154 (26 Dec 2026)

- Web page, Input tab: keys light up blue as you press them, like the joystick's buttons.

## Build 152 (26 Dec 2026)

- SamFPGA Desktop: three new full-screen screensavers, Flying Logos, 3D Shapes and Mystify, plus Random, with a Preview button in the Control Panel (needs FPGA V2 build 233).
- SAMterm: every key works from the web page's Input tab, including the function keys, punctuation, ESC, TAB, DELETE and CONTROL with a letter.
- SamFPGA Desktop: quitting SAMterm with F0 takes you back to the desktop.
- SamFPGA Desktop: Mystify is the screensaver you start with, and small mouse nudges no longer end a screensaver.

## FPGA firmware V2 build 233 (25 Dec 2026)

- SamFX, the board's drawing engine for new games and demos, can now fill the SAM's whole 192-line screen (it was 128 lines).
- SamFX can add see-through pictures on top of one another, for overlapping patterns and effects.

## Build 143 (25 Dec 2026)

- Input tab: on phones, the keyboard and joystick give a short buzz as you press, with a Toggle Haptics checkbox to turn it off.
- The OLED no longer keeps showing a game's picture after the game has been left.

## Build 140 (25 Dec 2026)

- SamFPGA Desktop: the File Manager lists names in alphabetical order, and the MOD Player's previous and next follow it.
- SamFPGA Desktop: the pointer turns into an hourglass while the card is working.
- SamFPGA Desktop: every key works from the web page's Input tab, including punctuation, DELETE, ESC, TAB and the function keys.

## Build 138 (25 Dec 2026)

- The SamFPGA Desktop's File Manager opens folders about four times quicker, and responds as soon as you double-click.
- Games and programs run from the SamFPGA Desktop again when ADOS Extensions are on.
- The desktop's MOD Player loads tunes about three times quicker.
- The File Manager shows up to 240 files in a folder (it was 64), and big folders of SAM files no longer hang it.

## FPGA firmware V2 build 231 (25 Dec 2026)

- The SD card is much quicker from the web page: copying a disk image on the card takes about 2.5 seconds instead of 21 (with ESP32 build 136 or later).
- The SAM still comes first: it can use the card while files are being copied.

## Build 136 (25 Dec 2026)

- The SD Card tab is much quicker: opening big folders, copying files in and deleting folders.
- The web pages answer about three times quicker while the board's screen shows the status page.
- Large collections of converted Spectrum games keep all their pictures for the board's screen.
- A new Spectrum ROM shows in the list as soon as it's uploaded.
- The Wi-Fi tab keeps what you typed if a fixed address isn't right, and nothing is changed.
- Listening on a phone while the board is busy is steadier.
- Dialling again straight after cancelling a call can't connect you to the old number.
- Videos can now use the copper to show up to 128 colours on screen, with each line picking its own colours (FPGA build 213 or later; use --copper no for videos that play on any board).
- Videos with pans or big moving objects get fresh colours as they need them (--refresh).
- Copying a disk image on the SD card takes about 2.5 seconds instead of 21, with FPGA build 231. Copying files in and out is quicker too.
- Web pages wait less while the SD card is busy.
- Resetting the SAM while files are being copied on the SD card no longer stops the copy.

## Build 129 (24 Dec 2026)

- Searching for a tune on the Music tab no longer reads its list over and over, and takes about half a second once the list is there.
- The Music tab shows how old its list of tunes is, with a Refresh list link. It refreshes itself once a month, and you can search meanwhile.
- The board no longer restarts itself while you listen to the SAM's music from the Music tab.

## Build 123 (24 Dec 2026)

- The live screen and its controls stay quick while your SAM plays music.
- More memory is free with Bluetooth on, and downloads and updates work with it on: it steps aside and comes back by itself.
- No more blue box around the on-screen joystick's buttons when you press them.

## Build 117 (24 Dec 2026)

- The live screen shows whole pictures, so moving characters are no longer cut in two. Needs FPGA V2 build 229.
- The live screen is smoother: Bluetooth makes way for it when no mouse or controller is connected.
- Turning off the Bluetooth mouse and controllers speeds up Wi-Fi straight away, with no restart.
- Web pages load several times faster, and no longer stall for a second or two now and then.
- The live screen is much smoother: only what has changed is sent.
- A Bluetooth mouse or controller can reconnect while the live screen is open.
- The Input tab is tidier, with more room for the screen, and a bigger on-screen joystick.
- Screenshots always include the border.
- The mouse pointer starts at a slower, easier speed. You can change it with Pointer speed.
- The keyboard on the Input tab is switched off when the SAM can't use it, so it's easier to scroll past.
- Hear your SAM as well as see it: tick Toggle Sound on the Input tab.
- Full screen on the Input tab no longer stretches the picture.
- The Input tab's trackpad moves the pointer as far as your finger moves.
- Listening to the board's sound over Wi-Fi has fewer clicks.
- With the joystick showing on the Input tab, you can scroll the page from anywhere but the pad and buttons.
- Full screen on a computer shows just the SAM's screen, with nothing else and no scrolling.
- Sound and the live screen over Wi-Fi no longer stutter, and web pages answer more evenly.
- Typing in the Input tab's box lights the keys on the on-screen keyboard.
- The Input tab's keyboard works in games too, through the MOUSE socket lead. Keys that can't be pressed that way are greyed out.
- The SAM's sound chip sounds right on the web page: no more channels dropping out.
- In the MOD player, Space goes back as well as Esc.
- Quick taps on the Input page's keyboard aren't missed in games and programs.

## FPGA firmware V2 build 230 (24 Dec 2026)

- The keyboard on the web page's Input tab works in games and programs too, through the MOUSE socket lead.
- The SAM's sound chip sounds right on the web page.
- The live screen shows whole pictures, so moving characters are no longer cut in two.

## Build 84 (23 Dec 2026)

- The Input tab has an on-screen joystick for playing games from your phone or computer.

## Build 81 (23 Dec 2026)

- The Input tab's SAM screen can be used as a trackpad to move the SAM's mouse pointer.
- The live screen can be set up for your SAM, so mode 3 text is steady (Diagnostics tab, Steady the picture).

## Build 79 (23 Dec 2026)

- The Input tab has the SAM's whole keyboard, with every key, SHIFT, SYMBOL and CNTRL.
- The Input tab shows the SAM's screen live, and can save screenshots. Needs FPGA V2 build 228.

## FPGA firmware V2 build 228 (23 Dec 2026)

- New: the SAM's screen can be seen live on the web page's Input tab, with screenshots. It needs the newest ESP32 firmware too.

## FPGA firmware V2 build 227 (23 Dec 2026)

- New: SamFX, a drawing engine for 3D games and demos. It draws lines, solid shapes, textured walls and stretched sprites at speed, for programs written to use it.

## Build 70 (22 Dec 2026)

- WIFISETUP now shows the full address to type into your web browser, starting with http://.

## Build 68 (22 Dec 2026)

- The Input tab's Live keys have a BREAK button, which stops a running BASIC program.

## FPGA firmware V2 build 224 (21 Dec 2026)

- Two Bluetooth game controllers can be used at once: player 2 is the SAM's joystick 2 (keys 1 to 5), with its other buttons on keys of their own.
- The web page's Input tab has a card for each player, a choice of player when pairing, and a Swap players button.

## Build 66 (21 Dec 2026)

- Set up the Wi-Fi from the SAM: type WIFISETUP at the prompt, choose your network and type the passphrase. No phone needed.
- The Sam-FPGA set-up network no longer disappears when a Wi-Fi network is chosen from the SAM and doesn't connect.

## Build 64 (21 Dec 2026)

- Joining the Sam-FPGA set-up network from a phone or PC now opens the Wi-Fi page by itself, instead of the phone dropping back to mobile data.
- The Sam-FPGA set-up network is easier for phones to find when the board can't reach its saved Wi-Fi.

## FPGA firmware V2 build 223 (20 Dec 2026)

- With the SAM mouse socket connected, the Bluetooth game controller works as the SAM's joystick 1 in every game, and its other buttons press keys (B = M, X = N, Y = B, L = Q, R = W, Start = Enter, Select = Space) for games that let you redefine keys.
- Spectrum games that set their own speed frame by frame (such as Robocop) now keep a steady speed instead of speeding up and slowing down. Convert them again to get the fix.
- Spectrum games that keep their interrupt routine in one memory bank only are protected from crashing when an interrupt arrives while another bank is switched in.
- Spectrum speech that plays with almost no pauses no longer slows down part-way through.

## Build 60 (20 Dec 2026)

- Small fixes and improvements.

## Build 58 (20 Dec 2026)

- Small fixes and improvements.

## Build 56 (18 Dec 2026)

- Converted games that get a fix made for that game now say so by name in the converter's notes (for example "Robocop specific patch applied").

## Build 55 (18 Dec 2026)

- Converted Robocop no longer shows black blocks or loses its fire button; convert it again.

## Build 54 (18 Dec 2026)

- Spectrum games that set their own speed frame by frame (such as Robocop) now keep a steady speed instead of speeding up and slowing down. Convert them again to get the fix.
- Spectrum games that keep their interrupt routine in one memory bank only are protected from crashing when an interrupt arrives while another bank is switched in.
- Spectrum speech that plays with almost no pauses no longer slows down part-way through.

## Build 53 (18 Dec 2026)

- Spectrum games that time their speech or sound with the CPU now run at the right speed again.

## FPGA firmware V2 build 220 (17 Dec 2026)

- The NMI button on the Spectrum interface saves a picture of the game you're playing, shown with it on the card.
- Spectrum games that time their speech or sound with the CPU now run at the right speed again.

## Build 52 (17 Dec 2026)

- Spectrum games that time their speech or sound with the CPU now run at the right speed again.
- Spectrum games that wait for the top of the picture (such as Short Circuit) no longer flicker when converted.
- Spectrum games that keep their music player in the 128's second screen memory no longer send their music to the MIDI port.

## Build 51 (17 Dec 2026)

- Small fixes and improvements.

## Build 50 (17 Dec 2026)

- ADOS's extensions (ADOX) now load when the SAM starts up in BASIC too, so the MODPLAYER, SAMTERM and VOICEBOX commands work straight away. Software started with Run gets all the memory, without them.
- The SD Card tab has a Use ADOS Extensions tick box, to stop ADOS loading its extensions at start-up.
- In Spectrum mode, pressing the SAM's NMI button makes what's on the screen the game's OLED picture (needs FPGA V2 build 218).
- The diagnostics package includes the details of the board memory's start-up (FPGA V2 build 218).

## FPGA firmware V2 build 217 (17 Dec 2026)

- If the board's memory doesn't start properly, the board now starts it again by itself instead of the SAM freezing.

## Build 49 (16 Dec 2026)

- If the board's memory doesn't start properly, the board now starts it again by itself instead of the SAM freezing.
- Games copied onto the card from a PC with their pictures now show them on the OLED while they load.

## Build 48 (16 Dec 2026)

- The Update tab's Start it now works as it did before (an attempt to make PCB V2 power-ons more reliable is taken back out).

## Build 47 (16 Dec 2026)

- PCB V2 boards wait a few seconds after power-on before restarting the FPGA, so it starts reliably.

## Build 46 (16 Dec 2026)

- PCB V2 boards start reliably at every power-on: the board restarts its FPGA once the power has settled.
- The Update tab's Start it now waits for the FPGA to be ready before letting the SAM start.

## FPGA firmware V2 build 216 (16 Dec 2026)

- Fixes the build before this one, which could make external memory unreliable on some boards (flaky starts, the diagnostic ROM stopping at the memory test, SAMantha's samples corrupted).
- The Bluetooth mouse works as the SAM's own mouse on the SAM's mouse socket (needs the socket wiring).

## Build 45 (16 Dec 2026)

- In SAM Desktop's Control Panel, the Top bar's right arrow is no longer hidden under the Default button.
- The Bluetooth mouse now works as the SAM's own mouse with all SAM software: the Input tab has a single Bluetooth mouse setting.
- Converting Lemmings for ADOS lets you choose the blitter and the Amiga sound, either, both or neither, and no longer changes the game's mouse.
- On the Music tab, the message after Load MOD Player clears itself once the player has had time to start.
- When you start copying files, a download or a conversion, the page now scrolls to show its progress.
- The Music tab shows your own MOD files and the internet radio as separate cards.
- Type MODPLAYER, SAMTERM or VOICEBOX at the SAM's prompt to start those programs (needs ADOS's extension, ADOX, loaded).
- A VoiceBox demo is on the card: type a sentence and hear it spoken.

## Build 44 (16 Dec 2026)

- Small fixes and improvements.

## Build 43 (16 Dec 2026)

- Small fixes and improvements.

## FPGA firmware V2 build 215 (15 Dec 2026)

- Steadier timing inside the FPGA, with more room for new features.
- SAMantha, the copper and the blitter use less of the FPGA.
- Ready for the Bluetooth mouse to work as a real SAM mouse on the SAM's mouse socket (needs the socket wiring; a setting on the Input tab). In this build the green running light only flickers with mouse reads.

## FPGA firmware V2 build 214 (15 Dec 2026)

- Steadier timing inside the FPGA, with more room for new features.
- SAMantha, the copper and the blitter use less of the FPGA.
- Ready for the Bluetooth mouse to work as a real SAM mouse on the SAM's mouse socket (needs the socket wiring; a setting on the Input tab). In this build the green running light only flickers with mouse reads.

## Build 41 (15 Dec 2026)

- The Bluetooth mouse can work as a real SAM mouse on boards connected to the SAM's mouse socket (a new setting on the Input tab).

## Build 40 (15 Dec 2026)

- The desktop's Control Panel can set the top title bar to a Blue, Chrome or Sunset gradient, or plain.

## Build 39 (15 Dec 2026)

- With the latest FPGA firmware, the desktop's title bar glows with a sunset of colours while staying in its sharp 512-pixel mode.

## Build 37 (14 Dec 2026)

- The desktop's menus slide open and close instantly, and windows move whole and draw faster, on boards with FPGA firmware build 212 or newer.

## Build 36 (14 Dec 2026)

- Small fixes and improvements.

## Build 35 (14 Dec 2026)

- Fixed: samvid videos no longer pause for a moment every second or so while the sound plays on (convert videos again to get the fixed player).
- Fixed: samvid videos no longer stop for a moment every second or so (convert videos again to get the fixed player).

## Build 34 (14 Dec 2026)

- samvid videos use the blitter: about twice the picture data when streaming from the card and two and a half times when the video fits in memory, so the picture is much sharper (convert videos again with the new svdconv).
- The LED progress bar no longer flickers while ESP32 firmware is updating.
- The channel lights on the OLED's equaliser page now go out when SAMantha falls silent.
- On the colour OLED, holding the button shows NMI in amber, turning red for RESET.

## FPGA firmware V2 build 212 (14 Dec 2026)

- The blitter can draw sprites with see-through pixels at their edges, and at odd pixel positions.
- Programs that use the blitter no longer miss frame interrupts, so music and clocks keep their proper speed while it draws.
- The blitter can copy from a program's own data in the SAM's memory as it changes, so games can draw straight from their levels.

## Build 32 (14 Dec 2026)

- Programs that use the blitter no longer miss frame interrupts, so music and clocks keep their proper speed while it draws.

## Build 31 (14 Dec 2026)

- The blitter can draw sprites with see-through pixels at their edges, and at odd pixel positions, without extra work from the program.

## Build 29 (14 Dec 2026)

- Small fixes and improvements.

## Build 28 (14 Dec 2026)

- Small fixes and improvements.

## Build 27 (14 Dec 2026)

- Small fixes and improvements.

## Build 26 (14 Dec 2026)

- Small fixes and improvements.

## FPGA firmware V2 build 208 (13 Dec 2026)

- The board has a blitter: SAM programs can now have the board copy and fill areas of the screen (with see-through sprites) about four times faster than the Z80 can.

## Build 24 (13 Dec 2026)

- Small fixes and improvements.

## Build 23 (12 Dec 2026)

- The diagnostic ROM is now built in to ROM slot 2, always there to choose, and ROM slot 16 is free for your own ROMs again.

## Build 22 (12 Dec 2026)

- File boxes on the web page now work on phones: before, some phones greyed out every file so nothing could be chosen.
- Lemmings can now be converted with the Amiga version's music and sound effects (SAM FPGA Enhanced Edition), made by the board from your own copy of the Amiga CDTV version.

## Build 20 (12 Dec 2026)

- Small fixes and improvements.

## Build 19 (12 Dec 2026)

- The diagnostic ROM now finds an original SAM disk drive properly (it said no disk interfaces before).

## Build 18 (12 Dec 2026)

- Small fixes and improvements.

## Build 17 (12 Dec 2026)

- The diagnostic ROM now finds an original SAM disk drive properly (it said no disk interfaces before).

## Build 16 (12 Dec 2026)

- ROM slot 16 now comes with the SAM diagnostic ROM, which tests the SAM itself and shows its results on the Diagnostics tab. It's kept up to date with the firmware; remove it or use slot 16 for another ROM and it stays out of the way.

## Build 15 (12 Dec 2026)

- The Diagnostics tab is simpler: a few plain checks that say what to do if something's wrong, the diagnostic ROM's results, and a Download diagnostics package button that saves everything else in one zip file.

## Build 14 (12 Dec 2026)

- Small fixes and improvements.

## Build 13 (12 Dec 2026)

- Small fixes and improvements.

## FPGA firmware V2 build 201 (12 Dec 2026)

- The Bluetooth mouse's scroll wheel now works.
- The FPGA firmware can now be updated from the Update tab with Update now.

## Build 12 (12 Dec 2026)

- When the SAM runs the diagnostic ROM, the Diagnostics tab shows its results as they come in, with help on what to check for any fault it finds.

## Build 11 (12 Dec 2026)

- Auto updates now cover the FPGA firmware too, and install the ESP32 and FPGA parts in the right order with one button.
- The Try it button only appears when it's needed to rescue a board whose FPGA isn't starting.

## Build 10 (12 Dec 2026)

- Small fixes and improvements.

## Build 9 (12 Dec 2026)

- Tidier wording on the Update tab.

## Build 8 (12 Dec 2026)

- New firmware is now offered on the Update tab: it tells you when a new build is ready, and Update now downloads and installs it for you.
- A Changelog link on the Update tab shows what's new in each build.
- The desktop's File Manager has a Hidden button to show hidden files and folders. Click it again to hide them. It's off each time the desktop starts.
