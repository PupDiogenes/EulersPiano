# EulersPiano

A physical-modelling piano for REAPER, written as a single JSFX script. No samples: every note is computed from a model of the hammer, strings and soundboard.

## Install

1. Copy `EulersPiano.jsfx` into your REAPER Effects folder (Options > Show REAPER resource path, then `Effects/`).
2. In REAPER, add it to a track as an instrument (FX > JS > EulersPiano) and arm the track for MIDI input.

## What it models

- **Strings:** stiff-string modes with measured-piano inharmonicity and stretch tuning, frequency-dependent decay, two-stage (prompt / aftersound) decay, beating between unison strings, and phantom partials in the bass.
- **Hammer:** a nonlinear felt (F = K x^p, with optional hysteresis) struck against the string and solved every sample while in contact. Velocity changes contact time, brightness and strike-point filtering the way a real hammer does.
- **Body:** soundboard modal bank and feedback-delay body resonance, sympathetic resonance of undamped strings, damper felt and key-bed thump.
- **Longitudinal string vibration:** the metallic precursor at the start of loud notes.

## MIDI

Notes and velocity, CC64 sustain, CC66 sostenuto, CC67 soft pedal (una corda), CC123 all notes off.

## Controls worth knowing

- **Quality / CPU:** Eco, Normal, High, Max. Lower settings prune more inaudible partials.
- **Inharmonicity:** 1 = a real piano, 0 = perfectly harmonic strings.
- **Felt Hysteresis, Longitudinal / Precursor, Soundboard Modes:** the v1.2 features. Set all three to 0 for the v1.1.1 sound.

## References

Bank et al. 2003 (EURASIP JASP); Bank & Chabassier 2019 (IEEE SPM); Chaigne & Askenfelt 1994 (JASA); Weinreich 1977 (JASA); Hall & Askenfelt 1988; Conklin 1999; Rigaud et al. 2013; Xie 2024, "Physical Modeling of Piano Sound" (arXiv:2409.03481).

## License

GPL-3.0. See `LICENSE`.
