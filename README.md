# Live Chinese Stream Translator (Chromium Extension)

A lightweight browser extension built on **Manifest V3** for Chromium-based browsers that captures tab audio in real time and renders synchronized three-line subtitles (**Hanzi**, **Pinyin**, and **English translation**) over Chinese livestreams and videos.

## Architecture & Security Highlights

* **Manifest V3 & Least-Privilege Permissions (`manifest.json`):** Built on the modern Manifest V3 specification using a dedicated `service_worker` and scoped strictly to essential permissions (`tabCapture`, `offscreen`, `activeTab`, and `scripting`), avoiding broad host permissions.
* **Asynchronous Audio Pipeline (`background.js`, `offscreen.js`):** Leverages Manifest V3 offscreen documents and background service workers to capture and stream tab audio chunks without blocking the main UI thread.
* **Zero-Persistence API Key Handling (`popup.js`):** Session API keys are held strictly in runtime memory and are never written to disk, `localStorage`, or `chrome.storage`, minimizing client-side credential exposure.
* **Transliteration & Live Overlay (`pinyin-pro.js`):** Renders a non-intrusive, real-time subtitle overlay directly over active video playback.

## Installation (Developer Mode)

1. Clone this repository:
   ```bash
   git clone [https://github.com/ropecasa/chineseTranslationScript.git](https://github.com/ropecasa/chineseTranslationScript.git)
   ```
2. Open `chrome://extensions/` (or your Chromium browser's extensions page) and enable **Developer mode**.
3. Click **Load unpacked** and select the cloned project directory.
4. Open the extension popup and enter your session API key to start live captioning.
