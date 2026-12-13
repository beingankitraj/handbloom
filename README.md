# Handbloom

Translate sign language into text and speech in any language. Point a camera at someone signing, or load a short clip, and read the result on screen. The interface is a night valley of glowing flowers that reacts to your mouse and scroll.

## Features

- **Live camera translation.** Captions update every few seconds while you sign. Frames are only sent when hands are moving.
- **Recorded clips and photos.** Record on a phone, or choose a video or a few photos.
- **464 target languages.** Search by English or native name, or type any language that is not listed.
- **About 50 sign languages** to choose from, plus automatic detection.
- **Show on screen** as large full-screen captions, **speak aloud** with the device's voices, or **copy** the text.
- Frosted-glass interface, ambient sound, and a responsive layout for phones.

## Quick start

You need Node.js 18 or newer. There are no npm dependencies and **no API key is required**.

```bash
git clone <your-repo-url> handbloom
cd handbloom
npm start
```

Open http://localhost:3000.

## How translation works

1. The browser samples still frames from the camera or clip and sends them to `POST /api/translate` on your server.
2. The server forwards the frames to a vision model, which reads the signs and returns JSON with the English meaning and the translation.
3. The page shows the result as captions, with speech and copy options.

By default the server uses the free **LLM7** service (`https://api.llm7.io/v1`), an OpenAI-compatible API that accepts the placeholder key `unused`. You can point it at any other OpenAI-compatible service that accepts images, including a local one such as Ollama (`OPENAI_BASE_URL=http://localhost:11434/v1`, with a vision model in `OPENAI_MODEL`).

### Read this before relying on the free service

- **Privacy.** Camera frames are sent to a third-party service. Its public documentation does not state a privacy policy, so do not use it for anything sensitive.
- **Reliability.** It is a small independent service with no uptime promise, and its limits (about 30 requests a minute in total) can change without notice. Live mode makes a request every few seconds, so one user is fine but a busy public site would hit the limit.
- **Accuracy.** Free general models are much weaker than a top vision model at reading signs. Expect mistakes, mostly on anything beyond clear single signs and fingerspelling.

## Your own server

Any host that runs Node 18+ works (a VPS, Render, Railway, Fly.io, and similar). Start command: `npm start`. Put it behind https, because browsers allow the camera only on `https://` pages or on `localhost`.

## Project structure

```
public/
  index.html    page markup
  styles.css    all styling
  app.js        valley animation, language list, camera, live loop, UI
api/translate.js   Vercel serverless function for /api/translate
lib/translate.js   shared translation logic and providers
server.js          local server: static files and /api/translate
vercel.json        Vercel settings (static folder, function time limit, headers)
```

## Limitations

- Reading sign language from still frames is hard. Short, clear signs, fingerspelling and common phrases work best. Fast signing, regional variants and facial grammar can be missed, and unsure words are marked `[?]`.
- Live captions trail the signing by a few seconds.
- About 50 of the world's 300 or so sign languages are listed. Choose "Another sign language" or automatic detection for the rest.
- Do not rely on it for medical, legal or emergency conversations.
- Spoken output depends on the voices installed on the device.

## Working Link

- https://hand-bloom.netlify.app/
