# Foghorn Sequencer

A lighthouse whose beam finds lost things instead of ships. A circular step sequencer: four rings (foghorn, bell, buoy, chime) of 16 steps. The beam sweeps once per bar and sounds every object it finds. Single `index.html`, WebAudio, no external requests, no tracking.

Live: https://vvaynethomas.github.io/lb07-foghorn-sequencer/

## Controls
- Start / Stop (or press S). Audio begins after the first click.
- Click or tap a cell to toggle it. Right-click or press P: probability 100/75/50/25%. Long-press, Shift-click or press R: ratchet x1/x2/x3.
- Keyboard: Tab to the ring, arrow keys move, Space/Enter toggles.
- Tempo, Swing, Scale (minor pentatonic, Dorian, whole tone, Hirajoshi).
- Lost things: drifting objects cross the beam and sound on their own.
- Randomize, Clear, Copy link (the whole pattern, tempo, scale, swing and mode live in the URL hash).
- Record WAV: records the mix in the browser and downloads a stereo 16-bit WAV.

## What changed in version 2
- Richer voices: detuned, filter-swept foghorn; inharmonic bell partials; noise-and-metal buoy clank; shimmering chime. Shared fog echo and compressor.
- Per-step probability and ratchet, swing, lost-things mode, in-browser WAV recording.
- Beam trail, lamp pulse, missed-probability pulses, ratchet and probability drawn on cells.
- Pointer/touch input, keyboard control, ARIA labels and status announcements.
- Fixes: foghorn was inaudibly low (about 27 Hz); the keyboard could not reach the canvas; every edit added a browser history entry.
