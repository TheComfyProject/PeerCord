<div align="center">

# PeerCord

**English** · [日本語](README.ja.md)

**Peer-to-peer group chat in a single HTML file.**

Create a room, share a 6-character code, and chat: text channels,
voice lounge, reactions, and file sharing. No account, no chat server.

[![Version](https://img.shields.io/badge/version-v1.3-blue)](https://github.com/TheComfyProject/PeerCord/releases/tag/v1.3)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://thecomfyproject.github.io/PeerCord/)

### [TRY IT ONLINE](https://thecomfyproject.github.io/PeerCord/) &nbsp;·&nbsp; [DOWNLOAD THE RELEASE](https://github.com/TheComfyProject/PeerCord/releases/latest)

![PeerCord](docs/screenshots/peercord.png)

</div>

## Highlights

- **Single file**: the whole app is one self-contained HTML file with all dependencies embedded
- **Room codes**: create a room and share a short 6-character code or invite link, with an optional password
- **Text channels**: multiple channels (Japanese names supported) with topics, replies, editing, deleting, per-channel typing indicators, unread and mention badges, and Markdown-style formatting
- **Reactions**: searchable emoji picker, your own reactions highlighted, and a list of who reacted
- **Voice lounge**: peer-to-peer voice chat for up to 8 people, with mute, deafen, and live speaking indicators
- **File sharing**: up to 4 attachments per message (512 KB each) via picker, paste, or drag-and-drop, with image lightbox and sandboxed HTML preview
- **Moderation**: the host manages channels and can kick members, blocking the same identity from rejoining
- **Profiles**: display name, avatar color, and custom avatar image, with a persistent identity across reconnects
- **Local history**: chat history is stored only on your device (IndexedDB)

## What is new in v1.3

- **Safer joining:** data from a peer is gated until authentication completes.
- **History fixes:** deleted channels no longer come back, offline history renders correctly, and closing and reopening a tab no longer loses recent history.
- **Profile fixes:** avatar colors are preserved, and remembered room passwords are no longer applied to the wrong room.

## Getting Started

### Option 1: Use it online

Open the [live demo](https://thecomfyproject.github.io/PeerCord/), create a server, and share the room code or invite link (and password, if you set one) with people you trust.

### Option 2: Download and run locally

Download `PeerCord.html` from the [latest release](https://github.com/TheComfyProject/PeerCord/releases/latest) and open it in a modern browser. An internet connection is still required to connect to other participants.

## How It Works and Privacy

PeerCord uses WebRTC via PeerJS. Connection setup goes through the public PeerJS signaling service; messages themselves travel peer-to-peer and are relayed through the room host, so **the host can see all messages in the room**: this is not end-to-end encrypted. WebRTC connections reveal your IP address to other participants. If the host leaves, the room ends.

Room passwords are never sent in plain text: joining uses a challenge-response check. Hosts and guests hold persistent signing keys, and a saved room's host fingerprint is checked on later visits, so a different host using the same room code is detected. The first visit to a room still requires trusting the code and link you were given.

Chat history and profiles are stored only on your device. A room password is stored only if you choose to remember it. Only share your room code and password with people you trust.

## Updates

On startup, the app checks `version.json` in this repository. If a newer version is available, a notice appears with a link to the release. When offline or the check fails, it shows that updates could not be checked. The app itself keeps working either way. Only the version file is fetched: no user data is sent.

## Known Limitations

- The room host must stay online; there is no host migration, and messages are not delivered while you are offline
- Voice chat is a full mesh capped at 8 people, so it suits small groups
- No TURN server is configured, so some strict NAT environments may fail to connect
- Display names are not unique; anyone can use the same name
- A weak room password can still be guessed offline from a captured challenge; use a strong one for private rooms
- Attachments are small (up to 4 files, 512 KB each) and there is no video or screen sharing

## License

MIT: see [LICENSE](LICENSE). Bundled third-party libraries are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Disclaimer

PeerCord is an independent project and is not affiliated with Discord Inc.
