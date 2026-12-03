# PhaseVocoder - MIDI-Controlled polyphonic vocal harmonizer (VST3/AU) 

**PhaseVocoder** is a real-time, 4-voice polyphonic vocal harmonizer plugin developed in C++ using the JUCE framework as part of a BSc thesis in Sound &amp; Music Computing. 
Each voice is triggered via incoming MIDI notes, allowing you to play a monophonic vocal track like a polyphonic synthesizer. 

## Key features 
* **4-voice dynamic polyphony**: standard polyphonic voice allocation (omni MIDI channel, oldest-note voice stealing). Up to 4 simultaneous MIDI notes can be played at once. 
* **Per-voice controls**: indipendent gain, pan, detune and delay for each of the 4 voice slots. 
* **Shared STFT engine**: single forward FFT analysis shared across all active voices to optimize CPU usage. 
* **Identity phase-locking**: preserve vertical phase coherence around spectral peak to reduce artifacts (phasiness) on sustained notes. 
* **Formant preservation**: spectral envelope correction to preserve timbrical quality. 
* **SWIPE inspired pitch tracker**: real-time f0 estimation with low-pass pre-filtering and sub-octave validation to prevent octave jumps. 

## Installation 

Download the '.zip' archive for your OS from the [Releases](https://github.com/lorenzomerlini/PhaseVocoder/releases/tag/PhaseVocoder) page and copy the plugin files to your system folders: 

* **Windows(x64):** Copy 'PhaseVocoder.vst3' to: 'C:\Program Files\Common Files\VST3\'
* **macOS (VST3 & AU):**
  * Copy `PhaseVocoder.vst3` to: `/Library/Audio/Plug-Ins/VST3/`
  * Copy `PhaseVocoder.component` to: `/Library/Audio/Plug-Ins/Components/`
 
*(If macOS blocks the unsigned binaries on first scan, run these commands in Terminal:*
  `xattr -cr /Library/Audio/Plug-Ins/VST3/PhaseVocoder.vst3`
  `xattr -cr /Library/Audio/Plug-Ins/Components/PhaseVocoder.component`*)*

Rescan plugins in your DAW (compatible with any VST3 host or Logic Pro via AU).

## DAW Routing 

1. **Audio track**: insert PhaseVocoder on a dry, monophonic vocal track.
2. **MIDI track**: create a separate MIDI track and route its MIDI output to the audio track hosting the plugin.
3. **Playback**: play audio and trigger up to 4 simultaneous MIDI notes.

## Evaluation Survey 

If you test the plugin, please fill out the 3-minute evaluation form (ENG/ITA) used for the thesis validation chapter: https://forms.gle/3oBtZ8q213LodSoCA

