<div align="center">

# 🎧 PeerCord

**Peer-to-peer group chat in a single HTML file.**

Create a room, share a 6-character code, and chat — text channels,
voice lounge, reactions, and file sharing. No account, no chat server.

[![Version](https://img.shields.io/badge/version-v1.0--public-blue)](https://github.com/TheComfyProject/PeerCord/releases/tag/v1.0-public)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://thecomfyproject.github.io/PeerCord/)

### ▶️ [Try it online](https://thecomfyproject.github.io/PeerCord/) &nbsp;·&nbsp; ⬇️ [Download the release](https://github.com/TheComfyProject/PeerCord/releases/latest)

![PeerCord](docs/screenshots/peercord.png)

</div>

## ✨ Highlights

- **Single file** — the whole app is one self-contained HTML file with all dependencies embedded
- **Room codes** — create a room and share a short 6-character code, with an optional password
- **Text channels** — multiple channels, replies, editing, deleting, reactions, typing indicators, and Markdown-style formatting
- **Voice lounge** — peer-to-peer voice chat with mute controls and live speaking indicators
- **File sharing** — images and files up to 512 KB, with sandboxed HTML preview
- **Profiles** — display name, avatar color, and custom avatar image
- **Local history** — chat history is stored only on your device (IndexedDB)

## 🚀 Getting Started

### Option 1: Use it online

Open the [live demo](https://thecomfyproject.github.io/PeerCord/), create a server, and share the room code (and password, if you set one) with people you trust.

### Option 2: Download and run locally

Download `PeerCord-v1.0-public.zip` from the [latest release](https://github.com/TheComfyProject/PeerCord/releases/latest), unzip it, and open `PeerCord.html` in a modern browser. An internet connection is still required to connect to other participants.

## 🔒 How It Works and Privacy

PeerCord uses WebRTC via PeerJS. Connection setup goes through the public PeerJS signaling service; messages themselves travel peer-to-peer and are relayed through the room host, so **the host can see all messages in the room**. WebRTC connections reveal your IP address to other participants. If the host leaves, the room ends.

Chat history and profiles are stored only on your device. Room passwords are never stored. Only share your room code and password with people you trust.

## ⚠️ Known Limitations

- The room host must stay online; there is no host migration
- Voice chat is a full mesh, so it suits small groups
- No TURN server is configured, so some strict NAT environments may fail to connect
- Display names are not unique; anyone can use the same name

## 📄 License

MIT — see [LICENSE](LICENSE). Bundled third-party libraries are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## ℹ️ Disclaimer

PeerCord is an independent project and is not affiliated with Discord Inc.
