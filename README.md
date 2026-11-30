# Focus Timer with RNNoise

This version records microphone audio through an on-device RNNoise WebAssembly processor. It is intended to reduce steady fan/AC/hum noise and some transient keyboard, mouse, and traffic sounds. It cannot guarantee removal of loud or nearby sounds.

## Run locally

1. Extract this whole folder, including the `vendor` directory.
2. Open a terminal in the extracted folder.
3. Run `python -m http.server 8305` (or `python3 -m http.server 8305`).
4. Open `http://localhost:8305/` in your browser.
5. Allow microphone access and press the round **A** button to record. Press it again to stop and download.

The **AI noise suppression (RNNoise)** checkbox is on by default. Turn it off *before* recording to make an A/B comparison. Changes are disabled during a recording.

Browser noise suppression, echo cancellation, and automatic gain control are requested off in both modes. With the checkbox off, the microphone goes directly to the MP4 recorder. With it on, RNNoise is the only app-requested noise filter. This avoids stacking voice processing that can suppress quiet sounds or cause volume pumping. Windows audio enhancements, microphone firmware, or a Bluetooth headset can still process the input independently.

## Automatic 5-minute sections

Enable **Auto-save every 5 minutes** before pressing **A**. Each section downloads as a separate, independently playable MP4, with a shared session timestamp and sequential names (`part-001`, `part-002`, etc.). Recording continues using the same microphone and noise-suppression stream. Press **A** again to save the final, shorter section and finish. Leave the option off for one file saved when you stop.

Allow multiple automatic downloads for localhost if the browser prompts. Files go through your browser's usual download settings. Keep the page open and the computer awake while recording; browser scheduling or sleep can delay the five-minute boundaries. Recording options are locked until recording finishes.

All processing runs locally. No CDN, API key, or network connection is required once the files are downloaded. Do not open the HTML directly with `file://`: browser AudioWorklet and WebAssembly loading need a secure context and HTTP file serving. HTTPS hosting also works.

The page intentionally saves **MP4 only**. Your browser must support `MediaRecorder` with `audio/mp4`; otherwise the page explains the limitation without starting a recording. RNNoise is independent of the MP4 encoder.

## Host on GitHub Pages

1. Push `index.html`, `.nojekyll`, and the complete `vendor/` directory to your GitHub repository, keeping this folder structure.
2. In the repository, open **Settings > Pages** and choose **Deploy from a branch**.
3. Select the branch containing these files and **/ (root)**, then save.
4. Open `https://<username>.github.io/<repository>/` after deployment finishes. Use HTTPS and enable **Enforce HTTPS** in Pages settings if available.

No build step or backend is required. The `.nojekyll` file disables Jekyll processing so the static files are published directly. All RNNoise asset paths are relative, so they work under the repository URL. Microphone permission and MP4 recording support are still required; recordings stay on your device and download through your browser.

## Included third-party library

- `@sapphi-red/web-noise-suppressor` v0.4.1, MIT licensed; files in `vendor/`.
- RNNoise implementation is based on [xiph/rnnoise](https://github.com/xiph/rnnoise), via the package's compiled WASM assets.

The original timer and Picture-in-Picture functions are retained.
