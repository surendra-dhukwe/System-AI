# SYSTEM AI — Phase 1 Starter

This is the first runnable web foundation: MongoDB-backed conversations, persistent text history, conversation search, rename (right-click a conversation), delete API, Markdown export, saved memory CRUD API, OpenAI/Gemini provider selection, and browser speech-to-text input.

## Requirements
- Node.js 20+
- MongoDB Atlas or local MongoDB
- OpenAI API key OR Gemini API key

## Setup (Windows CMD)
```bat
cd SYSTEM-AI
npm install
copy .env.example .env
notepad .env
```
Fill in `MONGODB_URI`, `APP_SECRET`, and the provider key. Never upload `.env` to GitHub.

For OpenAI:
```env
AI_PROVIDER=openai
OPENAI_API_KEY=your_key
```
For Gemini:
```env
AI_PROVIDER=gemini
GEMINI_API_KEY=your_key
```

Run:
```bat
npm run dev
```
Open http://localhost:5000

## API
- `GET /api/health`
- `GET /api/conversations?q=term`
- `POST /api/conversations`
- `GET /api/conversations/:id`
- `PATCH /api/conversations/:id` with `{ "title": "..." }`
- `DELETE /api/conversations/:id`
- `POST /api/chat/:id` with `{ "content": "...", "type": "text|voice" }`
- `GET /api/conversations/:id/export`
- `GET /api/memory`
- `POST /api/memory` with `{ "key": "...", "value": "..." }`
- `DELETE /api/memory/:id`

## Important scope and security
This is a local-development starter, not a production-ready remote-control agent. It has no login/authentication yet; do not expose it to the public internet or port-forward it. Before remote access, add user authentication, per-device pairing, TLS, signed short-lived commands, audit logs, and explicit approval for sensitive actions.

The browser microphone button is push-to-talk speech recognition, not an always-on wake-word detector. Permanent wake-word listening needs separate Windows and Android native agents. Android device control must use official Android permissions/APIs and visible foreground-service notification. The agent must not bypass the lock screen, silently send messages, or secretly activate camera/microphone. Calls, messages, camera, and other sensitive actions must request permissions and confirmation where required.

MongoDB stores conversation text and saved memory. This starter does not upload/store raw voice recordings; voice input is transcribed by the browser and stored as a voice-tagged text message in the next phase.
