![Procession](docs/images/timeline-engine.png)

# Procession

**The timeline engine: what plays in each interval, and a conductor for clip and scene launching.**

Procession is the component that decides which regions, notes, automation and launches fall inside each block of
audio, and is part of **Signals & Sorcery**, an ecosystem of Rust audio components for building high-performance
audio applications and DAWs.

**Status: Planned: no code yet. This repository holds the design.**

**Documentation:** [signalsandsorcery.com/components/procession-timeline-engine](https://signalsandsorcery.com/components/procession-timeline-engine/) · [all twelve components](https://signalsandsorcery.com/components/) · [for agents](https://signalsandsorcery.com/#for-agents) · [llms.txt](https://signalsandsorcery.com/llms.txt)

## What it does

Between "the project says this clip starts at bar 9" and "the sampler starts this voice at frame 37 of this block"
there is a layer of careful timing work. Procession is that layer.

- **Regions.** Which audio regions overlap a block, at which sample offset each starts and stops, and where its fades
  fall.
- **Notes.** Which MIDI notes start and end in a block, at exact offsets, including notes already sounding when
  playback starts or jumps.
- **Automation.** Curve values at block and sub-block resolution, delivered as timed parameter changes.
- **Loops, seeks and tempo changes.** A block that crosses a loop end, a seek or a tempo change is split at the right
  sample, so nothing drifts.
- **The conductor.** Quantised launching of clips and scenes: a launch requested now takes effect on the next bar,
  beat or grid line, with follow rules for what plays after.

Its input is a **compact playback description**: regions, notes, curves and launch rules. That is much smaller than a
full project, so a simple stem player, a game's music system or a sequencer can use Procession without any session
model at all.

## How it will be used

```rust
// Illustrative sketch: planned, not final.
use procession::{Playback, Region, Conductor, LaunchQuantum, BlockEvents};

let mut play = Playback::new(tempo_map, 48_000.0);
play.add_region(Region::audio(source_id, Bars(1)..Bars(9)).fade_in_ms(5.0));
play.add_notes(track_id, notes);
play.add_curve(param_id, volume_curve);

let mut conductor = Conductor::new(LaunchQuantum::Bar);
conductor.launch_scene(scene_b);                   // lands on the next bar

// Per block (allocation-free once prepared):
let events: BlockEvents = play.block(position, 256, &mut conductor);
for e in events.iter() {
    // start a voice at e.offset, set a parameter at e.offset, stop a note at e.offset ...
}
```

## Design principles

- **Sample-accurate.** Every event carries an offset inside its block. Edge cases (a region starting on the last
  sample, a loop of one block, a tempo change mid-block) are tested.
- **Realtime safety.** The per-block query never allocates or locks. Changes to the description are prepared on a
  control thread and handed over through [Runecraft](https://github.com/shiehn/runecraft-audio-core)'s handoffs.
- **Deterministic.** The same description and the same positions give the same events, live or offline.
- **Small input.** It takes a playback description, not a whole project, so it is useful without anything above it.
- **No global state.** A playback is a value; run as many as you have transports.
- **Headless.** No user interface and no devices.
- **Platforms.** Pure Rust: macOS, Windows and Linux. WebAssembly is a natural fit for web and mobile players and is
  a planned exploration.

## How it fits

Procession is in the "musical structure" row of Signals & Sorcery, beside
[Tapestry](https://github.com/shiehn/tapestry-session-model). It depends on
[Orrery](https://github.com/shiehn/orrery-musical-time) for tempo maps and transports and on
[Runecraft](https://github.com/shiehn/runecraft-audio-core). Its events drive the players in
[Leyline](https://github.com/shiehn/leyline-audio-graph)'s graph and the sources in
[Scriptorium](https://github.com/shiehn/scriptorium-audio-media). Above it,
[Grimoire](https://github.com/shiehn/grimoire-daw-engine) builds the playback description from a Tapestry project
and runs one playback per transport. Tapestry and Procession don't depend on each other.

What Procession deliberately doesn't do:

- **No editing.** It plays a description; changing one is Tapestry's job.
- **No audio processing.** It says when; Leyline and Cantrips make the sound.
- **No file reading.** It asks Scriptorium for ranges.
- **No time-stretch algorithm.** It maps clip time to timeline time; a specialist crate does the stretching.

## The Signals & Sorcery components

Signals & Sorcery is an ecosystem of twelve Rust audio components ([signalsandsorcery.com](https://signalsandsorcery.com)). Each one is useful on its own, and together they
make a complete engine for audio applications and DAWs. Components meet at small published interfaces (traits, plain
data types, a wire protocol and documented file formats), never at each other's internals, so any one of them can be
replaced by another crate or by your own code.

| Component | Repository | Role | Status |
|---|---|---|---|
| [Runecraft](https://signalsandsorcery.com/components/runecraft-audio-core/) | [runecraft-audio-core](https://github.com/shiehn/runecraft-audio-core) | Shared contracts, realtime safety, process isolation and realtime-safe logging: the floor every other component stands on | Available (0.1, macOS) |
| [Orrery](https://signalsandsorcery.com/components/orrery-musical-time/) | [orrery-musical-time](https://github.com/shiehn/orrery-musical-time) | Tempo and meter, transports, bar, beat and sample maths, timed MIDI | Available (0.1, macOS) |
| [Summoner](https://signalsandsorcery.com/components/summoner-plugin-host/) | [summoner-plugin-host](https://github.com/shiehn/summoner-plugin-host) | Out-of-process VST3 and Audio Unit plugin hosting with crash isolation | Available (0.1, macOS) |
| [Aethergate](https://signalsandsorcery.com/components/aethergate-audio-platform/) | [aethergate-audio-platform](https://github.com/shiehn/aethergate-audio-platform) | Audio devices (cpal, CoreAudio, a fake device for tests) and shared-memory meters | Planned |
| [Leyline](https://signalsandsorcery.com/components/leyline-audio-graph/) | [leyline-audio-graph](https://github.com/shiehn/leyline-audio-graph) | A realtime audio graph with delay compensation, and a compiler from an edit model to a graph | Planned |
| [Cantrips](https://signalsandsorcery.com/components/cantrips-audio-dsp/) | [cantrips-audio-dsp](https://github.com/shiehn/cantrips-audio-dsp) | Built-in mixer DSP: sampler, fader, pan, meters, compressor | Planned |
| [Scriptorium](https://signalsandsorcery.com/components/scriptorium-audio-media/) | [scriptorium-audio-media](https://github.com/shiehn/scriptorium-audio-media) | Decode and encode, a sample store, streaming voices, crash-safe recording | Planned |
| [Tapestry](https://signalsandsorcery.com/components/tapestry-session-model/) | [tapestry-session-model](https://github.com/shiehn/tapestry-session-model) | Tracks, clips, lanes and scenes; edits with undo; a crash-safe project store | Planned |
| [Procession](https://signalsandsorcery.com/components/procession-timeline-engine/) | [procession-timeline-engine](https://github.com/shiehn/procession-timeline-engine) | What plays in each block: regions, notes, automation, launches | Planned |
| [Grimoire](https://signalsandsorcery.com/components/grimoire-daw-engine/) | [grimoire-daw-engine](https://github.com/shiehn/grimoire-daw-engine) | The assembled engine and its headless JSON-RPC protocol | Planned |
| [Familiar](https://signalsandsorcery.com/components/familiar-plugin-sdk/) | [familiar-plugin-sdk](https://github.com/shiehn/familiar-plugin-sdk) | An SDK for plugins and panels that extend a Signals & Sorcery engine | Planned |
| [Glyphwork](https://signalsandsorcery.com/components/glyphwork-audio-ui/) | [glyphwork-audio-ui](https://github.com/shiehn/glyphwork-audio-ui) | Audio UI widgets: meters, knobs, faders, waveforms | Planned |

Dependencies point down, never up. A component may depend on components in the rows below it, never on one above
it, and most need far less than everything below them.

```text
Extend and display   Familiar, Glyphwork
The engine           Grimoire
Musical structure    Tapestry, Procession
Signal flow          Leyline
Sound and devices    Cantrips, Scriptorium, Aethergate, Summoner
The floor            Runecraft, Orrery
```

## Licence

MIT. See [LICENSE](LICENSE).
