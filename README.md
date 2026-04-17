# MATLAB Synth Studio 🎹

A fully functional, standalone synthesizer built entirely in base MATLAB. This project features a professional dark-themed GUI and requires **no external toolboxes** (like the Audio Toolbox or Signal Processing Toolbox) to run.

## Features
* **Oscillator:** Supports Sine, Square, Sawtooth, and Triangle waveforms.
* **ADSR Envelope:** Full control over Attack, Decay, Sustain, and Release parameters to shape your sound.
* **Sequencer / Player:** Comes with pre-programmed melodies (including *Oorum Blood* and *Harivarasanam*).
* **Live Oscilloscope:** Real-time visualizer mapping the audio output.
* **Manual Control:** "Hold Note" and "Release" buttons for manual playback and testing.

## How to Run
1. Download or clone this repository.
2. Open MATLAB.
3. Run the `synth_final.m` script.
4. The GUI will open automatically. Ensure your computer's volume is up!

## Technical Details
Audio is processed in a state-machine loop using MATLAB's `audioDeviceWriter` and a fixed-rate timer function. Waveform generation (like sawtooth and triangle) is calculated manually via basic math functions to ensure maximum compatibility across different MATLAB versions.
<img width="1374" height="913" alt="image" src="https://github.com/user-attachments/assets/7cc990cb-f2c8-4b89-94d2-68823908fd3b" />
