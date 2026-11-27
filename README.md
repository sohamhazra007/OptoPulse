# OptoPulse — Browser-Based Optical PPG Biosensor & Biophysics Lab

**Live Demo:** [sohamhazra007.github.io/OptoPulse](https://sohamhazra007.github.io/OptoPulse/)

**OptoPulse** is a zero-dependency web application that transforms any standard 30 FPS laptop webcam or smartphone camera into a real-time, non-invasive **Photoplethysmography (PPG)** heart-rate monitor. Built with vanilla HTML, CSS, and JavaScript, it bridges microvascular biology, computer vision, and digital signal processing directly inside the browser.

---

## Why This Matters
* **Zero-Hardware Biosensing:** Demonstrates how consumer CMOS cameras can perform basic cardiovascular pulse extraction without dedicated pulse oximeters or wearables.
* **Accessible Telemedicine & Education:** Runs on any modern laptop or phone over HTTPS with no app installation, making it useful for remote demonstrations and hands-on biophysics learning.
* **Transparent Signal Pipeline:** Displays both raw optical absorption and filtered AC waveforms side by side alongside an interactive Beer-Lambert Law simulator.

---

## Features
* **3 Operating Modes:**
  1. **Fingertip PPG (Red Channel):** Contact transmittance mode using the Red channel (~660 nm equivalent) for deeper fingertip tissue penetration.
  2. **Contactless Face rPPG (Green Channel — Experimental):** Remote PPG mode scanning superficial facial capillaries via the Green channel (~530 nm equivalent).
  3. **Clinical Simulator:** Time-locked 72 BPM synthetic arterial waveform (systolic peak + dicrotic notch) for offline testing and classroom evaluation.
* **Real-Time Biometrics:** Computes live **Heart Rate (BPM)**, **Inter-Beat Interval (IBI in ms)**, and **Heart Rate Variability (HRV via RMSSD)**.
* **Workstation Controls:** Camera device selector, ON/OFF power switch (cleanly releases webcam hardware), built-in high-brightness **Screen Torch**, and one-click **`.CSV` telemetry export** (timestamp, mode, raw intensity, filtered PPG, BPM).
* **Interactive Biophysics Lab:** Includes an arterial-dilation Beer-Lambert Law simulator and a hemodynamic waveform anatomy breakdown.

---

## Signal Processing Pipeline
1. **Optical Transduction (Beer-Lambert Law):** During cardiac systole, blood volume increases in peripheral capillaries, causing haemoglobin to absorb more light and slightly dim the camera feed ($A = \varepsilon \cdot c \cdot \Delta l$).
2. **Spatial Noise Reduction:** Samples an $85 \times 85$ pixel Region of Interest ($7,225$ pixels) at a locked $30\text{ Hz}$ clock (exceeding the Nyquist rate for human heart rates), reducing random CMOS sensor noise by $\sqrt{N} \approx 85\times$.
3. **AC/DC Bandpass Filtering:** Subtracts a 25-frame moving average to strip static tissue absorption, breathing drift, and room-light wander (DC component), inverts the signal so absorption dips become upright peaks, and applies a 5-tap weighted low-pass filter to isolate the $1\text{–}3\text{ Hz}$ arterial pulse (AC component).
4. **Adaptive Peak Lock:** Uses zero-crossing crest detection with a $400\text{–}1350\text{ ms}$ physiological window and median-filtered IBI outlier rejection to stabilise BPM and RMSSD readings.

---

## How to Get an Accurate Reading (Fingertip Mode)
1. Open the [live demo](https://sohamhazra007.github.io/OptoPulse/) on a laptop or phone and click **Turn Sensor ON**.
2. Rest your index fingertip **lightly** over the camera lens (pressing too hard squeezes blood out of capillaries and flattens the wave).
3. Shine a steady light source (such as a phone torch or the built-in Screen Torch) slightly behind or beside your finger.
4. Watch the **OPTICAL RGB (R/G)** box and aim for:
   * **Red:** `120 – 230` (avoid `248 – 255`, which causes signal clipping)
   * **Green:** roughly half of Red or lower
5. Hold still for 5–8 seconds while camera auto-exposure settles.

---
## Preview
<img width="1432" height="1156" alt="Screenshot 2026-11-27 202229" src="https://github.com/user-attachments/assets/aaa6f66c-577c-4b53-b680-f22e285c79b0" />



## Engineering Limitations
* **Webcam Auto-Exposure & Motion:** Consumer cameras automatically adjust gain and white balance, introducing low-frequency drift during the first few seconds or when the finger shifts.
* **Contactless Face rPPG:** Without AI facial landmark tracking or multi-channel motion compensation (POS/CHROM), remote facial PPG is highly sensitive to head movement and 50 Hz room-light flicker.
* **No Clinical $\text{SpO}_2$:** Consumer webcams include a physical IR-cut filter blocking the 940 nm near-infrared wavelength required for calibrated blood-oxygen ratio-of-ratios measurement.

---

## Tech Stack & Local Setup
* **Stack:** Pure HTML5, CSS3, Vanilla JavaScript, HTML5 Canvas API, and WebRTC (`getUserMedia`). Zero external libraries or build tools.
* **Run Locally:** Clone or download the repository and open `index.html` in Chrome or Edge (mobile browsers require `https://` or `localhost` for camera access).

---

## Disclaimer
OptoPulse is an academic Engineering Biology prototype built for educational and signal-processing demonstration purposes. It is **not a certified medical device** and should not be used for clinical diagnosis or health decisions.
