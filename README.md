# lofi-drum-machine
Browser-based lofi drum machine and chord sequencer. Synth drums, piano (Em7→Cmaj7→Am7→Bm7), vinyl crackle, and swing — all generated with the Web Audio API in a single HTML file. No dependencies.

# lofi beats

A browser-based drum machine and chord sequencer built entirely with the Web Audio API. No libraries, no samples, no build step. One HTML file that generates every sound from scratch.

## What it does

Plays an 8-beat lofi loop with three layers you can mix in real time:

**Drums** (clickable grid, fully editable)
- Kick, snare, and hi-hat pattern with adjustable swing
- Default pattern is a head-nod groove with syncopated kicks

**Keys** (Em7 → Cmaj7 → Am7 → Bm7)
- Soft electric piano chords that change every two beats
- Melody line (B D E D C B A B) plays over the top
- Routed through a low-pass filter and convolution reverb for warmth

**Vinyl crackle**
- Layered noise with bandpass-filtered hiss, randomized pops, and a 33rpm turntable rumble
- Adjustable volume so you can dial it from subtle texture to full dusty-record

## Controls

| Control | Action |
|---------|--------|
| Play button / `Space` | Start and stop the loop |
| `V` | Toggle vinyl crackle |
| `P` | Toggle piano layer |
| Click drum cells | Toggle individual beats on and off |
| BPM input | Change tempo (default 75) |
| Swing slider | Add shuffle feel (default 55%) |
| Warmth slider | Low-pass filter cutoff on keys (200–4000 Hz) |
| Volume sliders | Independent mix for vinyl and keys |

## How it works

All sounds are synthesized at runtime using oscillators, noise buffers, and filters through the Web Audio API. The piano uses detuned sine waves with a triangle harmonic for shimmer, fed through an algorithmic convolution reverb. The vinyl crackle layer combines three separate noise generators running continuously.

The sequencer uses a lookahead scheduler for tight timing, with swing applied as variable step durations on even and odd beats.

## Run it

Open `index.html` in any modern browser. That's it.

Or visit the live version: `https://lofi-drum-machine.github.io/lofi-beats/`

## Built with

- Web Audio API (oscillators, noise buffers, convolution reverb, biquad filters)
- Vanilla HTML, CSS, and JavaScript
- Zero dependencies

## Background

This started as an 8-beat drum pattern sketch and grew into a full lofi production tool through an iterative conversation with Claude. Each layer was added one at a time: drums first, then vinyl crackle, then piano chords and melody. The whole thing lives in a single file because sometimes constraints make better creative tools.

---

*Made by [Lex Hamilton](https://github.com/lofi-drum-machine) · [charmthirteen](https://charmthirteen.com)*
