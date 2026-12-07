# :material-sitemap: Architecture

## System overview

```mermaid
flowchart TD
    accTitle: From muscle to music
    accDescr: The BioRadio streams raw EMG to the hackathon GUI (hackathon_gui.py), which passes it over LSL to the real-time bridge (cosmic_ritual.py). The bridge windows the signal, filters it (signal_processing.py), extracts features and classifies the gesture with a RandomForest (pipeline.py); the gesture and its amplitude drive the MIDI controller (midi_engine.py), FluidSynth renders the notes, and the speakers play them.
    %% motion: BR GUI capture bridge CR SP PP RF bridge audio MC FS SPK
    subgraph capture ["Signal capture"]
        direction LR
        BR["BioRadio<br/>EMG sensors"]:::device -->|raw EMG| GUI["Hackathon GUI"]
    end
    subgraph bridge ["Real-time bridge · cosmic_ritual.py"]
        direction LR
        CR["LSL consumer<br/>250 ms windows"] --> SP["Bandpass +<br/>notch filter"]
        SP --> PP["Feature<br/>extraction"]
        PP --> RF["RandomForest<br/>classifier"]:::model
    end
    subgraph audio ["Audio output"]
        direction LR
        MC["MIDI<br/>controller"] -->|MIDI messages| FS["FluidSynth<br/>+ SoundFont"]
        FS --> SPK["Speakers"]:::output
    end
    capture -->|"LSL stream + status callbacks"| bridge
    bridge -->|"gesture + amplitude"| audio
    class GUI,CR,SP,PP,MC,FS process
```

---

## Signal flow

| Stage | File | What it does |
|-------|------|-------------|
| **Capture** | <nobr>`hackathon_gui.py`</nobr> | Streams raw EMG from BioRadio (serial), LSL, or mock source; records CSVs; hosts Music Mode toggle |
| **Real-time Bridge** | <nobr>`cosmic_ritual.py`</nobr> | Consumes LSL stream, windows data (250ms, 50% overlap), classifies gestures, and feeds the MIDI engine. Reports status back to the GUI via callbacks. Falls back to `SimpleFeatureClassifier` if the ML pipeline is unavailable. |
| **Preprocessing** | <nobr>`signal_processing.py`</nobr> | Bandpass filter (20-450 Hz) + 60 Hz notch filter |
| **Feature extraction** | <nobr>`pipeline.py`</nobr> | Sliding window: RMS, MAV, Variance, Waveform Length, Zero Crossings |
| **Classification** | <nobr>`pipeline.py`</nobr> | RandomForestClassifier trained on 8 gesture classes |
| **Music synthesis** | <nobr>`midi_engine.py`</nobr> | Maps gestures to chords/instruments; renders audio via FluidSynth (WASAPI/DirectSound/WaveOut) |

---

## Gesture mapping

### Right hand — chord selection

| Gesture | Chord |
|---------|-------|
| `palm_up_out` | C major |
| `palm_down_out` | A minor |
| `palm_down_up` | E minor |
| `fist_down_out` | G major |
| `fist_down_up` | D minor |
| `peace_out` | F major |
| `arm_up` | D major |
| `arm_down` | Rest (silence) |

### Left hand — instrument selection

| Gesture | Instrument |
|---------|-----------|
| `fist_down_out` | Piano |
| `palm_up_out` | Nylon Guitar |
| `palm_down_out` | Steel Guitar |
| `palm_down_up` | Electric Guitar |
| `fist_down_up` | Strings |
| `peace_out` | Pad (Warm) |
| `arm_up` | Nylon Guitar |
| `arm_down` | Nylon Guitar |

---

## MIDI engine internals

```mermaid
flowchart TD
    accTitle: MIDI engine states
    accDescr: The engine starts idle. A new gesture plays a note; holding the gesture sustains it, and changing the gesture plays the next note. arm_down returns to idle from playing or sustain.
    %% motion: START IDLE PLAYING SUSTAIN PLAYING IDLE
    START@{ shape: sm-circ } --> IDLE["Idle State"]
    IDLE -->|"New gesture"| PLAYING["Playing Note"]
    PLAYING -->|"Hold gesture"| SUSTAIN["Sustain Mode"]
    SUSTAIN -->|"Change gesture"| PLAYING
    PLAYING -->|"arm_down"| IDLE
    SUSTAIN -->|"arm_down"| IDLE
```

The state machine debounces noisy classifier output (default: 3 consecutive frames) and handles chord transitions by triggering note-off before note-on. EMG amplitude maps to MIDI velocity (linear mapping from 0.0–1.0 to MIDI values 40–127).

During **sustain**, velocity updates dynamically — if the performer squeezes harder mid-chord, the held notes are re-voiced at the new velocity for real-time expression.

The engine automatically attempts to use the **WASAPI** driver for low latency on Windows, falling back to DirectSound or WaveOut if necessary.

---

## Key files

| File | Purpose |
|------|---------|
| <nobr>`src/midi_engine.py`</nobr> | MIDI engine: state machine, controller, playlist loader |
| <nobr>`src/cosmic_ritual.py`</nobr> | Real-time bridge: LSL stream to classifier to MIDI, with GUI status callbacks |
| <nobr>`src/midi_demo.py`</nobr> | Standalone demo: cycles instruments, chords, songs, and simulated classifier input |
| <nobr>`src/pipeline.py`</nobr> | ML pipeline: preprocessing, features, classifier |
| <nobr>`src/hackathon_gui.py`</nobr> | GUI: BioRadio/LSL/mock streaming, data recording, Music Mode toggle |
| <nobr>`src/signal_processing.py`</nobr> | Signal processing utilities (bandpass, notch filters) |
| <nobr>`playlist/*.json`</nobr> | Song chord progressions (6 songs) |
| <nobr>`soundfonts/GeneralUser_GS.sf2`</nobr> | SoundFont for FluidSynth (~30 MB, gitignored) |

---

## The Speed of the Spell

End-to-end latency from a muscle activation to audible MIDI:

| Stage | Approx. time |
|---|---|
| EMG sample to BioRadio buffer | 4-10 ms (sensor + Bluetooth serial) |
| BioRadio to LSL stream | < 5 ms |
| 250 ms window collection (50% overlap means the classifier fires every 125 ms) | 125 ms |
| Feature extraction + classification | < 5 ms (RandomForest, 5 features) |
| Debounce gate (3 frames default) | up to 375 ms additional |
| `MidiController.on_classification()` -> note-on | < 1 ms |
| FluidSynth render -> WASAPI | typically < 10 ms |

The dominant term is the window + debounce path. Shrinking the window
or debounce count trades responsiveness for classifier stability; the
defaults are the team's tuned compromise. If the void feels sluggish,
drop `debounce_frames` to 2 first, then 1, and see whether the
classifier holds steady at higher rates.
