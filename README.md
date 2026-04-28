# 🔍 LarsenLens: Acoustic Feedback Analyzer

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![Web Audio API](https://img.shields.io/badge/Web_Audio_API-00599C?style=for-the-badge&logo=w3c&logoColor=white)

**LarsenLens** is a lightweight, zero-dependency, single-page web application designed to intentionally induce, measure, and analyze acoustic feedback (the Larsen effect) in real-time. 

By routing live microphone input directly to connected output devices (like Bluetooth speakers) and intentionally bypassing built-in browser echo-cancellation, LarsenLens provides a visual and mathematical representation of audio loop limits, room resonance, and system latency.

### ⚠️ IMPORTANT SAFETY WARNING
> **Acoustic feedback grows exponentially and can cause severe hearing damage or permanently destroy speaker tweeters.** 
> Always start with the volume at `0%` and raise it slowly. Keep a finger on the **STOP AUDIO** button at all times. Do not use this tool with headphones on.

---

## 📖 Overview

In live audio environments, the proximity of a microphone to a speaker can create a runaway audio loop resulting in a loud screech or howl. This occurs when the system's loop gain exceeds 1 (0 dB) at a specific resonant frequency. 

LarsenLens was built for audio engineers, acoustics students, and tinkerers to map out the exact frequencies that feedback first. It utilizes the native **Web Audio API** and a **Fast Fourier Transform (FFT)** to monitor the frequency spectrum, visualize it, and pinpoint the exact Hertz (Hz) where the acoustic chain breaks down.

## ✨ Features

* **Raw Audio Passthrough:** Intentionally disables WebRTC `echoCancellation` and `noiseSuppression` to allow true hardware-to-hardware audio testing.
* **Real-Time Spectrum Analyzer:** Visualizes the 20 Hz – 20 kHz audio spectrum using an HTML5 Canvas bar graph.
* **Peak Frequency Tracking:** Mathematically calculates and isolates the exact frequency (in Hz) of the dominant audio wave in the room.
* **Automated Feedback Detection:** Algorithmic monitoring that detects the sudden, sustained amplitude spikes characteristic of acoustic feedback, triggering a visual warning.
* **Exponential Volume Scaling:** Volume sliders use exponential gain targets for natural-feeling, smooth adjustments without digital popping.
* **Zero Dependencies:** 100% vanilla HTML, CSS, and JavaScript. No build steps, no Node modules, no frameworks. Just open and run.

---

## 🚀 How to Use

1. **Host the app:** Due to browser security requirements for microphone access, this file must be run on a secure context (`https://` or `localhost`). You can easily host this via GitHub Pages, Vercel, or Netlify.
2. **Connect your speaker:** Connect your phone or laptop to an external Bluetooth speaker or PA system.
3. **Start the Loop:** Click `Start Audio Loop` and grant microphone permissions.
4. **Test Feedback:** 
   * Slowly raise the volume slider from `0%`.
   * Move the device (microphone) closer to the speaker.
   * Watch the visualizer peak. When a loop establishes, the app will flag the exact frequency and flash **FEEDBACK DETECTED**.
5. **Kill Switch:** Hit the red `STOP AUDIO` button to immediately kill the Web Audio context.

---

## 🗺️ Roadmap (Future Features)

We are constantly looking to improve LarsenLens for deeper audio analysis. Planned features include:

- [ ] **Auto-Notch Filtering:** Implement a dynamic DSP (Digital Signal Processing) biquad filter that automatically applies a narrow EQ cut (-12dB) to the offending frequency the moment feedback is detected, simulating professional Automatic Feedback Suppressors (AFS).
- [ ] **Waterfall / Spectrogram View:** Toggle from the bar-graph view to a scrolling 2D/3D heatmap waterfall plot to show frequency decay over time.
- [ ] **Pink/White Noise Injection:** Add a built-in noise generator to measure Maximum Gain Before Feedback (MGBF) without needing live room noise.
- [ ] **Latency Measurement:** Automatically calculate the round-trip delay (in milliseconds) of the Bluetooth connection by pulsing a high-frequency ping and measuring the return time.
- [ ] **Room Export Log:** Allow users to walk around a room, trigger feedback loops at different nodes, and export a CSV file mapping the room's resonant frequencies.
- [ ] **Progressive Web App (PWA):** Add a service worker and manifest to allow offline installation on mobile devices.

---

## 🤝 Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change. 

## 📄 License
[MIT](https://choosealicense.com/licenses/mit/) - Free to use, modify, and distribute.
