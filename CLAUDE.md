# Audio Visualizer Project

## What this project is
A browser-based audio waveform visualizer. The user drops an audio file into the page and sees it rendered as a classic sound wave — a horizontal line with bumps up and down representing the amplitude (loudness) of the audio over time.

## User context
- User is new to coding and learns through vibe coding (building with AI)
- Wants to understand the "why" behind things, not just get output
- Does not want to re-explain this project each session — read this file and jump in

## How it works (technical)
- Single HTML file, no dependencies or installs — just open in a browser
- Uses the browser's **Web Audio API** (`AudioContext`, `decodeAudioData`) to decode audio into raw PCM samples
- Raw samples are drawn onto an HTML5 **Canvas** element as a waveform
- Audio = a list of numbers (-1 to 1) representing air pressure changes over time; silence = 0 (flat line), loud = big deviation

## File structure
- `index.html` — the entire app (HTML + CSS + JS in one file)
- Audio files are NOT stored in this folder; user drags them in from elsewhere

## Key behaviors
- User can drag and drop an audio file onto the page OR use a file picker button
- Waveform is drawn after file is loaded
- Supported formats: anything the browser can decode (MP3, WAV, AAC, OGG, etc.)

## Things to keep in mind when making changes
- Keep it as a single HTML file — no build tools, no npm, no installs
- Keep the UI simple and clean
- Explain any changes in plain language since user is still learning
