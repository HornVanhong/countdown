# Hello 2027 — A New Beginning

Premium, responsive New Year countdown and celebration experience built with React, TypeScript, Vite, Framer Motion, Lucide, CSS, Canvas, and the HTML Audio API.

## Run locally

```bash
npm install
npm run dev
```

Create a production bundle with `npm run build` and preview it with `npm run preview`.

## Music

The included `public/audio/new-year-original.wav` is an original generated instrumental soundtrack. Replace it with audio you own or are licensed to use, keeping that path or updating the `<audio>` source in `src/App.tsx`. Use WAV, MP3, or OGG for broad browser support. Add your artwork and track metadata alongside the player component if expanding the playlist. Playback starts only from a user gesture. Volume is remembered locally.

## Features

- Cambodia UTC+7 countdown, updating four times per second and rendering seconds live.
- Canvas fireworks, click/tap launches, low-motion support, celebration preview and midnight overlay.
- Local original soundtrack with playback, seek, volume, rotating artwork, and compact player.
- English/Khmer interface toggle, local wish saving, share/copy fallback, downloadable greeting card, and fullscreen.
