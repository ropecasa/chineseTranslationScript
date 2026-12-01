# Real-Time Chinese Livestream Translator (Chromium Extension)

A lightweight **Manifest V3** browser extension for Chromium-based browsers that captures tab audio in real time and generates synchronized three-line subtitles (**Hanzi**, **Pinyin**, and **English translation**) for Chinese livestreams and videos.

## Architecture & Security Highlights
- **Asynchronous Audio Pipeline (`background.js`, `offscreen.js`):** Leverages Manifest V3 offscreen documents and service workers to capture and stream audio without blocking the main UI thread.
- **Zero-Persistence API Key Handling (`popup.js`):** API keys are kept strictly in runtime session memory and are never written to disk, `localStorage`, or `chrome.storage`, preventing unauthorized credential extraction.
- **Transliteration & Overlay (`pinyin-pro.js`):** Renders a non-intrusive, real-time subtitle overlay directly over active video playback.

## Installation (Developer Mode)
1. Clone this repository:
   ```bash
   git clone [https://github.com/ropecasa/chineseTranslationScript.git](https://github.com/ropecasa/chineseTranslationScript.git)
2.Open chrome://extensions/ (or your Chromium browser's extensions page) and enable Developer mode.

3.Click Load unpacked and select the project directory.

4.Open the extension popup and enter your session API key to start live captioning.
