# SYNCED

> **Watch together. Share seamlessly.**

SYNCED is a desktop screen-sharing app built for real people — no sign-ups, no browser tabs, no fuss. Open the app, share a room code with your friend, and you're live in seconds.

---

## ⬇️ Download & Install

Download **`SYNCED Setup 1.2.0.exe`** from this repository and double-click it to install.

> **Note:** Windows may show an "Unknown Publisher" warning since the app is currently unsigned. Click **More info → Run anyway** to proceed — this is safe.

---

## How It Works

1. **Host** opens SYNCED, enters a username and a room code, and starts sharing their screen
2. **Viewer** opens SYNCED, enters the same room code, and instantly sees the shared screen
3. Both sides can toggle their **microphone** to talk — **no background music, no fuss**
4. Use the built-in **chat** to send messages during the session

SYNCED automatically picks the best connection method:
- **Same network (e.g. college WiFi)?** — Uses a direct peer-to-peer WebRTC connection. Zero server cost, ultra-low latency
- **Different networks (e.g. mobile hotspot)?** — Automatically falls back to a LiveKit SFU relay for a reliable connection

---

## Features

| Feature | Status |
|---|---|
| 🖥️ Screen sharing | ✅ Available |
| 🎤 Mic audio | ✅ Available |
| 💬 Real-time chat | ✅ Available |
| ⚡ P2P direct connection | ✅ Available |
| 🌐 SFU relay fallback | ✅ Available |
| 🔑 Room codes (no sign-up) | ✅ Available |
| 🖼️ Change streaming resolution | 🔜 Coming soon |
| 📱 Mobile app | 🔜 Coming soon |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Desktop shell | Electron.js 32 |
| UI | React 19 + Vite |
| Signaling server | Node.js + Socket.IO (deployed on Render) |
| P2P media | WebRTC (RTCPeerConnection) |
| SFU relay | LiveKit Cloud |

The backend signaling server is already live and deployed — no setup required on your end.

---

## Built by

Gaurav — 2026
