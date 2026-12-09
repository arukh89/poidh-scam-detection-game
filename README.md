# Scam Spotter AI
A free, mobile-friendly browser game that teaches everyday people to spot AI scams, phishing and deepfake deception. Tap the suspicious words, call scam or legit, pick the safest move, earn a rank — plus a local AI Scanner that checks messages you paste in (nothing leaves your device).
Built for poidh bounty #1586. No tracking.
Play: https://poidh-scam-detection-game.vercel.app

## License
Game code and generated sprite/background artwork: MIT licensed (see LICENSE).
Animation library: GSAP 3.15.1 (`assets/gsap.min.js`, bundled locally, no CDN), free under the GSAP Standard License including commercial use — https://gsap.com/standard-license (GSAP is not open-source; its license terms apply to that file).

## How to run
Open `index.html` in a browser, or serve the folder: `python3 -m http.server 8765` then visit `http://127.0.0.1:8765/`.
Share pages live in `s/` (one per score rank, each with its own Open Graph image).
The AI Scanner is a local rule-based detector that runs entirely in the browser: no API key, no account, no uploads.
Artwork: sprite sheet and background generated with image tools for this project, sliced/optimized locally.
