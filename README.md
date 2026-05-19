◤ TeamLegacy: Black Chamber ◢
Offline Whisper Transcription Console
![alt text](https://img.shields.io/badge/Powered%20by-Transformers.js-ffcc00?style=for-the-badge&logo=huggingface&logoColor=black)

![alt text](https://img.shields.io/badge/WebGPU-Ready-73d7ff?style=for-the-badge)

![alt text](https://img.shields.io/badge/Privacy-100%25%20Local-8cff9b?style=for-the-badge)
</div>
<br>
TeamLegacy Black Chamber is a browser-native, fully offline-capable Speech-to-Text (ASR) application. Housed in a tactical cyberpunk UI, it leverages OpenAI's Whisper model running directly in your browser via Transformers.js—meaning zero server calls, zero subscription fees, and absolute privacy.
✨ Features
100% Local Inference: Your audio never leaves your device. The speech-to-text pipeline runs entirely inside your browser.
Offline-Capable: Requires an internet connection on the first run to download the model. After caching, it works completely offline.
Hardware Acceleration: Supports WebGPU for lightning-fast transcription on supported devices, with an automatic fallback to WASM.
Built-in Audio Capture: Directly record via your microphone using the native MediaRecorder API.
Intelligent Audio Processing: Automatically downmixes multi-channel audio to mono and resamples it to 16kHz via the Web Audio API for optimal Whisper inference.
Tactical HUD UI: A sleek, dark-themed interface featuring operational telemetry, mission logs, and animated live-recording indicators.
🚀 Quick Start
Because this project is a single-file application, getting started is incredibly easy. However, due to browser security policies regarding ES Modules and Microphone access, you must run it through a local web server.
1. Clone or Download
Download the index.html file to your local machine.
2. Serve Locally
Use any local web server. Here are a few quick ways:
Using Python:
code
Bash
python3 -m http.server 8000
Using Node.js (npx):
code
Bash
npx serve .
Using VS Code:
Right-click the HTML file and select Open with Live Server.
3. Open in Browser
Navigate to http://localhost:8000 in your web browser. (Note: HTTPS or localhost is required for browsers to allow microphone access).
💻 Operations Guide
Load Model: Select your preferred model (Whisper Tiny or Base) and acceleration type (WASM/WebGPU). Click Load Model. (Note: This will take a moment on the first run as it downloads model weights to your browser cache).
Record: Click Start Recording to begin audio capture. The HUD will indicate active recording.
Stop & Transcribe: Click Stop Recording, then hit Transcribe Audio. The engine will process the audio block and output text.
Export: Use Copy Text to send it to your clipboard, or Download TXT to save a physical copy to your machine.
🛠️ Under the Hood
Engine: @huggingface/transformers.js dynamically imported via jsDelivr CDN.
Models Supported:
Xenova/whisper-tiny.en
onnx-community/whisper-tiny.en
Xenova/whisper-base.en
Audio Stack: MediaRecorder -> Blob -> AudioContext -> Float32Array (16kHz Resampling).
Styling: Pure vanilla CSS featuring CSS Variables, Radial Gradients, and Grid layouts. No external CSS frameworks required.
⚠️ Browser Compatibility
Feature	Chrome / Edge	Firefox	Safari
WASM Inference	✅ Supported	✅ Supported	✅ Supported
WebGPU	✅ Supported (v113+)	🧪 Experimental	❌ Not Supported
Microphone API	✅ Supported	✅ Supported	✅ Supported
If WebGPU is selected but unsupported by your browser, the Black Chamber engine will automatically fallback to WASM.
📜 License & Credits
UI Design & Application Logic: TeamLegacy
ASR Engine: Hugging Face Transformers.js
Underlying Model Architecture: OpenAI Whisper
<br>
<div align="center">
<sub><i>"Silence is golden. Transcription is offline."</i></sub>
</div>
