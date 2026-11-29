<div align="center">

# Vaanga Pesalaam: Real-Time Chat App

A lightweight real-time group chat built with Node.js, Express and Socket.IO, with join/leave notifications and typing indicators.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socketdotio&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

</div>

## Overview

**Vaanga Pesalaam** ("come, let's talk" in Tamil) is a personal project for learning WebSocket-based communication. An Express server renders a single EJS page and relays chat events between connected browsers over Socket.IO. Active users are kept in memory only; messages are not stored.

## Features

- Real-time chat: each message is broadcast to all other connected users
- Notifications when users connect or disconnect
- "X is typing..." indicator that hides after a short pause
- Display name entered through a prompt when the page loads
- Server logs connected and disconnected users and the number of active clients
- Simple, clean UI with plain HTML, CSS and JavaScript

## Tech Stack

| Layer | Technology |
|-------|------------|
| Server | Node.js, Express 4, Socket.IO 4, CORS |
| Views | EJS template (`views/index.ejs`) |
| Client | Vanilla JavaScript, CSS, Socket.IO client |

## Getting Started

### Prerequisites
- Node.js and npm

### Installation & Run
```bash
git clone https://github.com/patricnilackshan/realtime-chat-socketio.git
cd realtime-chat-socketio
npm install
npm start        # or: npm run dev (nodemon)
```

Open http://localhost:7001 in two or more browser tabs and enter a different name in each. The port is set by the `PORT` constant in `server.js`.

## Usage

### How it works

**Server (`server.js`)**
- Serves `public/` as static files and renders `views/index.ejs`, passing in the host and port for the Socket.IO client.
- When a client emits `new-user`, the server stores the name against its socket ID and broadcasts `user-connected`.
- It relays `send-chat-message` as `chat-message`, relays `typing`, and broadcasts `user-disconnected` when a socket closes.

**Client (`public/script.js`)**
- Prompts for a name, joins the chat and appends incoming messages and system notifications to the message list.
- Emits `typing` while the user types, which shows a typing indicator to everyone else.

| Event (client to server) | Event (server to clients) |
|--------------------------|---------------------------|
| `new-user` | `user-connected` |
| `send-chat-message` | `chat-message` |
| `typing` | `typing` |
| (disconnect) | `user-disconnected` |

## Project Structure

```
realtime-chat-socketio/
├── public/
│   ├── script.js      # Socket.IO client logic
│   ├── styles.css     # Chat UI styles
│   └── favicon.svg
├── views/
│   └── index.ejs      # Chat page template
├── server.js          # Express + Socket.IO server
└── package.json
```

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

## Author

**Patric Nilackshan** — [GitHub](https://github.com/patricnilackshan) · [LinkedIn](https://linkedin.com/in/patricnilackshan)
