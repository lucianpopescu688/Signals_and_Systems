# Biomedical ECG Signal Filtering & Heart-Rate Detection

Digital Signal Processing (DSP) pipeline built in **NI LabVIEW** to denoise raw electrocardiography (ECG) waveforms and compute real-time heart rate (BPM).

## Key Components

- **Digital Bandpass & Notch Filtering:** Suppresses baseline wander and power-line interference from raw physiological ECG recordings.
- **R-Peak Detection & BPM Estimation:** Threshold and peak-interval analysis extracting beat-to-beat heart rate metrics.
