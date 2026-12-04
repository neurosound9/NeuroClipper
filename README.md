# NeuroClipper

A clean clipper (VST3) that does not color the sound more than it has to. Free, non-commercial, part of the Neuro plugin family.

![NeuroClipper](NeuroClipper-screenshot.png)

## Features

- Signal path: input gain, clip, output gain. Below the ceiling the signal is not changed at all (with oversampling off the difference is exactly zero).
- **Three clip shapes:** HARD, SOFT (tanh) and SOFT+ with a KNEE control (untouched below the knee, smooth shoulder up to the ceiling).
- **INPUT** 0 to +24 dB, **CEILING** -24 to 0 dB, **OUTPUT** -24 to +6 dB.
- **Oversampling** OFF / 2x / 4x / 8x with linear-phase half-band filters. Latency is reported to the host.
- **MASTER mode:** always 8x plus true-peak protection, so inter-sample peaks stay under the ceiling.
- **Meters** before and after: peak with hold, LUFS short-term and integrated (ITU-R BS.1770 / EBU R128), and a 12-second waveform that shows exactly where the clipper cuts.
- Resizable window. There is also a small hidden surprise at the maximum input gain.

## Download

Get the latest build from the [Releases](../../releases) page: `NeuroClipper-VST3-win64-v0.1.0.zip`.
Unzip it and copy `NeuroClipper.vst3` to `C:\Program Files\Common Files\VST3\` (administrator rights needed), then rescan plugins in your DAW.

## Status

- Windows 64-bit, VST3 only. Version 0.1.0 is an early release.
- Native AAX for Pro Tools is not available yet (it needs Avid developer signing).
- The source code is not published.

## License

Free to use for personal and professional audio work, with no warranty. See [LICENSE.txt](LICENSE.txt). Built with JUCE and the VST3 SDK.
