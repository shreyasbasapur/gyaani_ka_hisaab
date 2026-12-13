# ज्ञानी ka Hisaab (Voice Khata)

**Just speak. Your udhaar khata updates itself.**

A voice-first ledger for kirana stores. The shopkeeper presses the button on a small ESP32 counter hub and says the entry in Hindi, Kannada or English mix, for example *"Ramesh ka 340 udhaar, kal 200 diya tha."* The system understands the name, amount and credit or payment, saves it to an encrypted ledger, speaks the result back, and updates a live dashboard.

Built by **Team TROJAN HEX** for the Gnani Voice Hackathon (PS2).

## Why

Shopkeepers can't stop to type while customers wait. Paper khatas lead to forgotten entries, mixed-up balances and lost dues. Voice Khata lets them talk to the counter like they'd talk to a helper.

## Features

- Press-to-talk ESP32 hub that streams microphone audio to the backend
- Understands Hindi, Kannada and English mix, including spoken numbers ("teen sau chaalis" = 340)
- Voice corrections, for example "nahi, 250 diye the"
- Ask by voice: "Ramesh ka total?"
- Ledger stored encrypted on disk
- Spoken confirmation played through the laptop speakers
- Live dashboard (Next.js) showing balances and the latest entries over WebSocket
- NFC card tap opens the web app on the shopkeeper's phone

## How it works

```
ESP32 puck ──audio──▶ FastAPI backend ──▶ speech-to-text ─▶ parser ─▶ encrypted ledger
                          │                                               │
                          ├──▶ spoken reply on laptop speakers            │
                          └──▶ WebSocket (/ui) ──▶ Next.js dashboard ◀────┘
                                                        ▲
                                          NFC card tap opens the app
```

1. **Capture:** the puck records audio while the button is held and streams it to `/puck`.
2. **Understand:** the backend turns speech into text and extracts name, amount, type and date.
3. **Save:** the entry is written to the encrypted ledger.
4. **Respond:** the backend plays the reply through the laptop speakers and pushes the update to the dashboard through `/ui`.

## Project structure

```
voice_khata backend/     FastAPI server (speech, parsing, ledger, voice reply)
voice_khata frontend/    Next.js dashboard
firmware/puck/           ESP32 Arduino code (puck.ino)
```

## Tech stack

- **Hardware:** ESP32 with microphone
- **Backend:** Python, FastAPI, WebSockets, encrypted ledger (`cryptography`), Gnani Vachana for speech
- **Frontend:** Next.js, Tailwind CSS
- **Hosting:** frontend on Vercel, backend on a laptop exposed with ngrok

## Run it locally

### 1. Backend

```bash
cd "voice_khata backend"
python -m pip install -r requirements.txt
python -m pip install -r requirements-local.txt   # laptop speaker output
```

Copy `.env.example` to `.env` and fill in your own values (API key, `TTS_VOICE`). Never commit `.env`.

```bash
python -m uvicorn main:app --host 0.0.0.0 --port 8000
```

API docs open at `http://localhost:8000/docs`.

### 2. Frontend

```bash
cd "voice_khata frontend"
npm install
```

Create `.env.local`:

```
NEXT_PUBLIC_BACKEND_URL=http://YOUR-LAPTOP-IP:8000
NEXT_PUBLIC_BACKEND_WS=ws://YOUR-LAPTOP-IP:8000/ui
```

```bash
npm run dev
```

Open `http://localhost:3000/dashboard`.

### 3. ESP32 puck

Open `firmware/puck/puck.ino` in the Arduino IDE, set your Wi-Fi name and password and the laptop's IP address, then upload. The puck connects to the backend on port 8000 at `/puck`.

## Deploy

- **Frontend (Vercel):** import the repo, set the Root Directory to `voice_khata frontend`, and add `NEXT_PUBLIC_BACKEND_URL` (`https://...`) and `NEXT_PUBLIC_BACKEND_WS` (`wss://.../ui`) pointing at your ngrok address.
- **Backend:** run uvicorn on the laptop and expose it with `ngrok http 8000`. Add the Vercel address to the CORS allowed origins in `main.py`.
- **NFC card:** write your Vercel address (`https://<your-app>.vercel.app/tap`) to an NTAG card with any NFC writer app.

## Privacy and safety

- The ledger is encrypted, and the encryption key is never committed
- API keys live in `.env` on the server, never in the repo or the frontend
- Demo data should be made up or permitted data only

## Roadmap

- Per-customer credit limits with polite spoken warnings
- Opt-in reminders via QR code
- RFID card per customer
- Battery pack for the hub

