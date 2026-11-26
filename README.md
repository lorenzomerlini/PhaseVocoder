# PhaseVocoder - MIDI-Controlled polyphonic vocal harmonizer (VST3) 

**PhaseVocoder** is a real-time, 4 voice polyphonic vocal harmonizer plugin developed in C++ using the JUCE framework as part of a BSc thesis in Sound &amp; Music Computing. 
Each voice is triggered via incoming MIDI notes, allowing you to play a monophonic vocal track like a polyphonic synthesizer. 

---

## Installation 

Download the .zip file from the [Releases] page and copy 'PhaseVocoder.vst3' to the system VST3 directory: 
Windows: C:\Program Files\Common Files\VST3\ 
macOS: /Library/Audio/Plug-Ins/VST3/

(if macOS blocks the unsigned library on first scan, run "xattr -cr /Library/Audio/Plug-Ins/VST3/PhaseVocoder.vst3" in Terminal). 

Rescan plugins in your DAW (compatible with any VST3). 

## DAW Routing 

1. **Audio track**: insert PhaseVocoder on a dry, monophonic vocal track.
2. **MIDI track**: create a separate MIDI track and route its MIDI output to the audio track hosting the plugin.
3. **Playback**: play audio and trigger up to 4 simultaneous MIDI notes.

## Evaluation Survey 

If you test the plugin, please fill out the 3-minutes evaluation form (ENG/ITA) used for the thesis validation chapter: https://forms.gle/3oBtZ8q213LodSoCA

