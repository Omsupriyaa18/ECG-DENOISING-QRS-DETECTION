# ECG-DENOISING-QRS-DETECTION
A 4-stage signal-processing pipeline in Python using the MIT-BIH Arrhythmia Database (PhysioNet).
- **Stage 1:** FFT Bandpass (0.5–40 Hz) + 50 Hz IIR Notch Filter
- **Stage 2:** Discrete Wavelet Transform (Daubechies-6, 8 levels) with Donoho-Johnstone soft thresholding
- **Stage 3:** Pan-Tompkins QRS Complex & R-Peak Detection
