<h1 align="center">🎵 Phuong Trang Bot</h1>

<p align="center">
  A Discord music bot with slash commands, an interactive now-playing panel, audio filters and live lyrics — powered by <b>discord.js</b> and <b>Lavalink</b>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/discord.js-v14-5865F2?logo=discord&logoColor=white" alt="discord.js v14">
  <img src="https://img.shields.io/badge/Lavalink-Riffy-FF6B6B" alt="Lavalink">
  <img src="https://img.shields.io/badge/Node.js-18%2B-339933?logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Firebase-Firestore-FFCA28?logo=firebase&logoColor=black" alt="Firestore">
  <img src="https://img.shields.io/badge/Runs%20on-Raspberry%20Pi-A22846?logo=raspberrypi&logoColor=white" alt="Raspberry Pi">
</p>

---

## Features

- ▶️ **Play from a name or link** — searches and streams through a Lavalink node.
- 🎛️ **Now-playing panel** — a music card with buttons for pause/resume, previous, skip, stop, loop, shuffle, autoplay and queue.
- 🎚️ **Audio filters** — bass boost, karaoke, timescale, tremolo, vibrato, rotation and distortion, toggled with buttons.
- 🎤 **Lyrics** — fetched from [LRCLIB](https://lrclib.net), with synced (line-by-line) lyrics when available.
- 🔁 **Autoplay** — keeps the music going with related tracks; the setting is saved in Firestore.
- 📊 **Utility commands** — help menu, ping/latency, user avatar and system statistics.
- 🌐 **Status page** — a small landing page served on port 3000.

## Commands

| Command | Description |
|---|---|
| `/play <name>` | Play a song from a name or link |
| `/filters` | Open the audio filter panel |
| `/help` | Show all commands by category |
| `/ping` | Check latency |
| `/avatar [user]` | Show a user's avatar |
| `/statistics` | System and bot statistics |

## How it works

```mermaid
flowchart LR
    U[Discord user] -->|slash command / button| BOT[Phuong Trang Bot<br/>discord.js]
    BOT -->|Riffy client| LL[Lavalink node]
    LL -->|audio stream| VC[Voice channel]
    BOT --> FS[(Firestore<br/>autoplay · playlists)]
    BOT --> LR[LRCLIB lyrics API]
```

## Getting started

### Requirements

- Node.js 18 or newer
- A Discord application with a bot token ([Developer Portal](https://discord.com/developers/applications)) — the bot requests every gateway intent, so turn on all three **Privileged Gateway Intents** (Presence, Server Members, Message Content)
- A Lavalink server (self-hosted or public)
- A Firebase project with **Cloud Firestore** and a service-account key

### 1. Install

```bash
git clone https://github.com/Shuzukochan/Phuong-Trang-Bot.git
cd Phuong-Trang-Bot
npm install
```

### 2. Configure `.env`

```env
# Discord
TOKEN=your_bot_token
CLIENT_ID=your_application_id
OWNER_ID=your_user_id            # comma-separated for several owners

# Lavalink
LAVALINK_HOST=lavalink.example.com
LAVALINK_PORT=443
LAVALINK_PASSWORD=your_password

# Firebase service account
FIREBASE_PROJECT_ID=
FIREBASE_PRIVATE_KEY_ID=
FIREBASE_PRIVATE_KEY=
FIREBASE_CLIENT_EMAIL=
FIREBASE_CLIENT_ID=
```

Other options — embed colour, activity text, language, Lavalink node name — are in `config.js`. The Lavalink connection uses TLS (`secure: true`); set it to `false` for a plain local node.

### 3. Run

```bash
npm start
```

Invite the bot with the `bot` and `applications.commands` scopes and the **Connect** / **Speak** permissions, then use `/play` in a server.

> To keep it running 24/7 on a Raspberry Pi or VPS, use a process manager such as `pm2 start index.js --name phuong-trang-bot`.

## Project structure

```text
index.js              # client setup, command loader, status page
config.js             # bot settings and Lavalink nodes
firebase.js           # Firestore helper
commands/
├── music/            # play, filters
└── utility/          # help, ping, avatar, statistics
events/               # ready, interactionCreate
music/
├── player.js         # Riffy / Lavalink player
├── handlers/         # buttons, now-playing card, lyrics, tracks
└── utils/
languages/            # message strings
ui/                   # colours and icons
web/index.html        # status page
LICENSE
```

## License

Released under the [MIT License](LICENSE) · © 2024 Shuzukochan
