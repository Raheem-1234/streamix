# STREAMIX

**Free live TV, right in your browser.** No app to install, no sign-up wall to watch.

## Watch live

**[streamix-phi-ivory.vercel.app](https://streamix-phi-ivory.vercel.app)**

## About this project

STREAMIX is a live TV streaming platform with 7,000+ free-to-air channels from 185 countries, organised by category, sport, country and language. I designed and built the whole product: the cinema-grade interface (billboard live previews, glass chrome, category rows), fuzzy and voice search, the video player with a quality picker, continue-watching, favourites and profiles, and light/dark themes — all responsive from phone to desktop. The hardest problem was playback reliability: thousands of third-party HLS streams, many dead or geo-blocked. I built a catalogue audit that probed over 10,000 stream sources, cleaned the catalogue down to verified-playable channels, and a player with status-aware retries and a stall-recovery ladder so a weak stream degrades gracefully instead of freezing. Next I would add synced accounts across devices and a fuller programme guide.

## What you get

- **7,000+ live channels** from 185 countries and 187 languages
- A billboard that leads with great shows — entertainment first, not politics
- Every category opens with its strongest channel, playing in HD
- Flagship playback quality by default — 1080p, stepping down only as far as 720p on weak networks
- Sports with equal weight for every sport — cricket, football, Formula 1, tennis, basketball and more
- Recommendations that learn from what you actually watch, on your device
- Fuzzy and voice search, your own watch list, and light and dark themes

## How to run

The deployed app is a single static build. To run it locally, serve this folder with any static server and open it in a browser:

```bash
npx serve .
# or
python3 -m http.server 8000
```

Then open `http://localhost:8000`. No build step and no API keys are needed; channel data loads from public playlists at runtime.

## AI tools used

I build AI-assisted, and I am declaring every tool honestly:

- **Google Antigravity** — primary build environment for generating and iterating on the app code.
- **Claude** — architecture decisions, code generation, debugging playback and UI issues.
- **OpenAI Codex** — code generation and fixes during build passes.
- **Cursor** — in-editor code editing and refactors.

Product direction, design decisions, testing on real devices, and every ship/no-ship call are mine.

---

Channels are provided by their respective broadcasters. STREAMIX does not host or own any channel.

Created by **Raheem**
