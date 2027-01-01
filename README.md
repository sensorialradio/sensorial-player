![Sensorial player: a song with its BPM, key and waveform, and the Sensorial Radio screen](images/cover.png)

# Sensorial Player

A modern music player for handheld consoles, with [Sensorial Radio](https://sensorialradio.net) built in.

Play the music on your card, see the BPM and key of every track, and press one button to hear Sensorial Radio from New York, 24/7. When a DJ goes live, you can watch the set right on your handheld.

**[Download the latest version](https://github.com/sensorialradio/sensorial-player/releases/latest)** · [Listen on the web](https://sensorialradio.net)

## What it does

- **Opens in your music folder.** Your folders and files, nothing else to learn.
- **BPM, key and waveform** for each track. The key uses Camelot numbers (8A, 5B) for harmonic mixing. The player measures them by itself, one track at a time.
- **Sensorial Radio on one button.** Press Y from anywhere.
- **Live feed.** Live DJ sets as video. Between shows it plays recorded sets, in step with the website, and switches to LIVE by itself when a show starts.
- **Today's lineup**, in New York time.
- **The Sensorial opening**, like on the website. Any button skips it.
- **Screen off.** The music keeps playing.

## Screenshots

![The live feed screen of Sensorial Player, with a DJ set playing](images/live-feed.jpg)

*The live feed in Sensorial Player.*

| Your music | Now playing |
|---|---|
| ![A folder of songs with BPM and length](images/folder.png) | ![A song with cover, BPM, key and waveform](images/now-playing.png) |

| Sensorial Radio | On air |
|---|---|
| ![Radio, live feed and today's lineup](images/station.png) | ![The radio playing, with the name of the track](images/radio.png) |

| The opening |
|---|
| ![The word SENSORIAL over an orange bar, on black](images/opening.png) |

## What you need

- A TrimUI Brick Pro with **Knulli** (KNULLIK community build)
- **PortMaster** installed
- Wi-Fi, for the radio and the live feed. Your own music plays without it.

The Brick Pro is the only console it has been tested on. It may work on other 64-bit ARM handhelds with Knulli and PortMaster. If you try one, [tell us how it went](https://github.com/sensorialradio/sensorial-player/issues).

## Install

1. Download `sensorial-player.zip` from the [latest release](https://github.com/sensorialradio/sensorial-player/releases/latest) and unzip it.
2. Turn the console off and put its memory card in your computer.
3. Copy `Sensorial.sh` and the `sensorial` folder into `roms/ports` on the card.
4. Copy your songs into the `music` folder on the card. Folders inside it are fine.
5. Eject the card, put it back and turn the console on.
6. Open **Ports**, then **Sensorial**.

The first start takes a few seconds longer. If Sensorial isn't in the list, restart the console.

To update, copy the new files over the old ones. Your music isn't touched.

## Buttons

| Button | What it does |
|---|---|
| A | Play, pause, open |
| B | Back |
| X | Shuffle |
| Y | Sensorial Radio |
| Left / Right | 10 seconds back or forward in a song |
| L1 / R1 | Change tab in the lists, change track in a song |
| START | Show what's playing |
| SELECT | Options: shuffle, screen off, exit |
| SELECT + START | Exit |

## If something goes wrong

**The console plays music by itself when it starts.** That's the menu music of Knulli, which found your songs. Press START in the main menu, open Sound Settings and turn Frontend Music off.

**The radio or the video doesn't start.** Check the Wi-Fi in the Knulli menu, and give it about 15 seconds to connect.

**The live feed freezes.** The Wi-Fi probably dropped for a moment. The player rejoins by itself after a few seconds.

**A song shows no BPM yet.** The player measures one track at a time, and stops while the radio or the video is on. The song you're playing goes first.

**It clicks, stutters or closes.** Open an [issue](https://github.com/sensorialradio/sensorial-player/issues) and attach `roms/ports/sensorial/log.txt` from your card.

## Good to know

- It plays MP3, FLAC, WAV, AIFF and Ogg Vorbis.
- No account and no ads.
- The live feed is video, so it uses more battery and data than the radio.

## Credits

Made for [Sensorial Radio](https://sensorialradio.net), New York, by CYLO CARL.

The audio engine is from [Audiofilus](https://github.com/juanvillacortac/audiofilus) by Juan Villacorta, used under the MIT license. Thank you, Juan. This is a separate project, so please report problems with this player here and not there.

The typefaces are Instrument Sans, Anton and Space Mono, under the SIL Open Font License.

## License

The software is under the [MIT license](LICENSE). The parts it's built with are listed in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt). The Sensorial Radio name, its programs and its streams belong to Sensorial Radio and aren't covered by that license.

The names of songs and artists in the screenshots of the music folder are invented.
