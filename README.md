# SMA2 Music Tool

Custom music for **Super Mario Advance 2: Super Mario World** (GBA, USA/Australia).

A Python command-line tool that replaces any song in the game with:

- a **MIDI** file, played with the **game's own instruments** (the original SMW samples), or
- a **WAV** file, played as audio (mono or stereo, with optional seamless looping).

> No ROM or game audio is included. You must provide your own legally obtained ROM (USA/AU, game code `AA2E`).
> The original ROM is never modified: the tool always writes a new ROM.

## Features

- MIDI import using the game's instruments, with automatic General MIDI to game-instrument mapping and manual overrides
- Supports velocity, program change, volume (CC7/CC11), pan (CC10), pitch bend (with RPN range), sustain pedal (CC64), tempo changes and drums (channel 10)
- WAV import with cross-faded chunking for long files, stereo and seamless looping
- `audition`: renders any song to WAV using the game's real sound driver, to find song IDs
- `--preview`: hear the result before opening it in an emulator
- `instruments`: list and audition every instrument in the game
- Free-space check: if the audio would not fit in the 32 MB GBA limit, the tool warns you and asks `[Y/N]` before compressing

## Requirements

- Python 3.8+
- `numpy` (required for WAV import)
- `scipy` (optional, better resampling)
- `unicorn` (optional, needed for `audition`, `instruments --render` and `--preview`)

```
pip install numpy
pip install scipy unicorn   # optional
```

## Quick start

```
# Find out which ID is which song (renders every original song to WAV)
python sma2music.py audition ROM.gba --all -o songs --seconds 20

# Replace song 3 with a MIDI
python sma2music.py midi ROM.gba song.mid -o new.gba --song 3 --preview test.wav

# Replace song 3 with a WAV (stereo, looping from 12.5 s)
python sma2music.py wav ROM.gba song.wav -o new.gba --song 3 --stereo --loop --loop-start 12.5
```

You can use the generated ROM as the input of another run to replace more songs (up to 4 WAV songs per ROM).

## Commands

| Command | Description |
|---|---|
| `info ROM` | Check that the ROM is valid |
| `songs ROM` | List the 67 songs (track count and instrument banks) |
| `audition ROM --song N` / `--all` | Render original songs to WAV |
| `instruments ROM --list` | Table of the game's instruments (sustain, brightness, usage in original songs) |
| `instruments ROM --render DIR [--only 2:87,2:12]` | Render a WAV of each instrument playing a chord |
| `midi ROM in.mid -o out.gba --song N` | Convert and insert a MIDI |
| `wav ROM in.wav -o out.gba --song N` | Convert and insert a WAV |

### MIDI options

| Option | Description |
|---|---|
| `--map "0=2:87,33=2:8"` | GM program to game instrument (`bank:instrument`, bank 2 is the main SMW set) |
| `--chmap "1=2:125,3=2:12"` | MIDI channel (1-16) to game instrument. Takes priority over `--map` |
| `--drum-map "38=34"` | GM drum note to game drum-kit key (24-40) |
| `--gain 1.2` | Overall volume |
| `--loop`, `--loop-start BEATS` | Loop the song, optionally from a given point (in quarter notes) |

Tip: run `instruments ROM --render inst/`, listen, then build your `--map` / `--chmap`.

### WAV options

| Option | Description |
|---|---|
| `--stereo` | Keep stereo (uses 2 voices and twice the space) |
| `--loop`, `--loop-start SECONDS` | Loop the audio, optionally from a given point |
| `--volume 0-255` | Playback volume (default 160) |
| `--no-dither` | Disable dithering |
| `-y`, `--yes` | Answer `Y` automatically when compression is needed |

### Common options

`-o/--output` (output ROM), `--song N` (song ID to replace), `--preview FILE.wav`, `--preview-seconds N`.

## Limits of the game format

These are handled automatically and the tool prints a warning when they apply.

- **Audio quality:** the game's mixer runs at 10,512 Hz, 8-bit. WAV files are resampled to that rate (with filtering and dither), so they sound "GBA-like".
- **Tracks and voices:** at most 10 tracks per song and 7 simultaneous PCM voices. Extra notes are cut or dropped by priority (melody and bass win).
- **Note length:** a note lasts at most 436 ticks. Longer MIDI notes are re-triggered in pieces, and long WAVs are split into ~6 s chunks with cross-fades.
- **Song size:** up to 64 KB of sequence data per MIDI song. The final ROM can be up to 32 MB (the output is padded to 8 MB for small additions).
- **PSG songs:** songs 47-66 use the GBA's PSG channels (square, wave, noise), which `audition` cannot render. Replacing them with a MIDI uses PCM instruments, so the sound will differ from the original.
- **Loop start in WAV:** with `--loop-start` greater than 0, the first pass has about 0.2 s of blending at the intro-to-loop transition. Later repetitions are clean.
- **Free space:** if a WAV does not fit in 32 MB, the tool asks before compressing (sample rate reduced to 5256 / 2628 / 1314 Hz and, if needed, stereo converted to mono). Answering `N` aborts without writing anything.

## How it works

SMA2 does **not** use the standard m4a/Sappy engine. It uses Nintendo's EAD sound engine (shared with SMA3, SMA4 and the GBA *A Link to the Past*). The sequence format and instrument tables were reverse-engineered from the [atasro2/sma2](https://github.com/atasro2/sma2) disassembly and checked by running the game's **real sound driver** inside the Unicorn CPU emulator.

The tool:

1. appends the new song (and, for WAV, a new sample bank and instrument table) to the end of the ROM;
2. repoints the chosen entry of the song table (`0x2DF268`) and its voice set to the new data.

Pitch is calibrated per instrument (octave offsets are measured in `catalog.json`), including a small fixed offset of the game's mixer. Measured accuracy: pitch error under 10 cents, timing error under 2 frames.

## Repository layout

| File | Purpose |
|---|---|
| `sma2music.py` | Command-line interface |
| `sma2midi.py` | MIDI parser and converter |
| `sma2wav.py` | WAV importer |
| `sma2rom.py` | ROM editing (song table, voice sets, samples) |
| `sma2seq.py` | Track bytecode decoder |
| `sma2_emu.py` | The game's sound driver running in Unicorn (audition, preview) |
| `catalog.json`, `usage.json` | Measured data about the game's instruments |

## Troubleshooting

- **"Not a Super Mario Advance 2 (USA) ROM":** only the `AA2E` (USA/AU) version is supported.
- **Wrong or odd instrument in a MIDI:** use `--map` / `--chmap` (see `instruments --render`).
- **Missing notes:** check the 7-voice warnings and simplify chords or tracks in the MIDI.
- **`audition` / `--preview` fails:** install `unicorn` (`pip install unicorn`).

## Credits

- [atasro2/sma2](https://github.com/atasro2/sma2) disassembly project
- [Unicorn Engine](https://www.unicorn-engine.org/)

Super Mario Advance 2 and Super Mario World are trademarks and property of Nintendo. This project is not affiliated with or endorsed by Nintendo.

## License

Add your license here (for example MIT).
