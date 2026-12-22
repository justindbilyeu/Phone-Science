# Episode 001 — Can your phone see sound?

**Status: planned. No measurements collected, video filmed or experimental conclusion reached.**

## Question

Can the microphone in an ordinary smartphone reveal differences in the frequency content of a whistle, a hum and a plucked guitar string?

## What you need

A phone with a working microphone, the free [phyphox](https://phyphox.org/) app, and a quiet place. A guitar is optional: compare a whistle and hum if you do not have one. No second device or paid service is necessary for the experiment.

## Method

1. Open phyphox and select Audio Spectrum. Grant microphone access if prompted.
2. With the phone stationary, start the experiment and inspect the ambient spectrum before producing a sound.
3. At a comfortable volume and a consistent distance from the microphone (record your distance), hum a steady note for several seconds. Record the strongest frequency and visible secondary peaks. Repeat three times.
4. Repeat with a whistle at a similar pitch if comfortable; do not force your voice or breathing.
5. If you have a guitar, pluck one open string. Compare the sustained portion of the sound with the vocal sounds, noting that its spectrum changes as it decays. Repeat three times.
6. Save screenshots or export the available spectrum data where the app supports it. Record phone model, app version, sampling/FFT settings if exposed, sound type, trial number, distance, and observed peaks. Use [the blank recording sheet](measurements.csv) or a notebook.
7. Compare spectra. Are peaks approximately integer multiples of a candidate fundamental? Are the sounds distinguishable? If pitch differs, compare peak ratios rather than claiming differences at the same pitch. Record exceptions and uncertainty.

Keep volumes comfortable. Stop if uncomfortable. Do not use loud test tones or headphones at high volume. Keep the phone stationary and avoid touching its microphone.

## Prediction — not a result

A whistle may show a comparatively concentrated spectrum, whereas humming or a guitar may show multiple prominent frequency components. Individual sounds vary. The strongest peak need not be the fundamental. Harmonic peaks may occur near integer multiples of the fundamental frequency; background noise, room reflections, transient sound, microphone response and frequency resolution can affect the display.

## What this can and cannot tell us

Audio Spectrum uses a fast Fourier transform (FFT) to estimate frequency components of microphone audio. Frequency is measured in hertz (cycles per second). A spectrum is not a photograph of sound, and this experiment does not establish absolute sound pressure levels or calibrated comparisons of loudness.

## Sources

- [phyphox Audio Spectrum — official experiment page](https://phyphox.org/experiment/audio-spectrum/), accessed 2026-12-22. Publication date not established; primary technical documentation.
- [phyphox Audio Spectrum — technical wiki](https://phyphox.org/wiki/index.php/Experiment%3A_Audio_Spectrum), accessed 2026-12-22. Publication date not established; primary technical documentation.

## Results

Pending real data. No fabricated example rows. Add actual measurements and notes after filming; preserve raw files separately from analysis. See [filming notes](SCRIPT.md).
