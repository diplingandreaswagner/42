# Everything App

A real-time chat application with a microservices architecture, combining a Node.js/Socket.io frontend server and a Rust/Actix-web WebSocket microservice.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Everything App                        │
├─────────────────────────────────────────────────────────┤
│  Frontend:  HTML/CSS/JS (Socket.io client)               │
│  Backend:   Node.js (Express + Socket.io) — port 3000    │
│  Service:   Rust (Actix-web + WebSockets) — port 8080    │
│  Infra:     Docker, GitHub Actions CI/CD                 │
└─────────────────────────────────────────────────────────┘
```

### Components

| Component | Technology | Port | Description |
|-----------|-----------|------|-------------|
| Web server | Node.js + Express + Socket.io | 3000 | Serves the chat UI and handles real-time messaging |
| Chat microservice | Rust + Actix-web | 8080 | Standalone WebSocket server for chat messages (`/ws`) |
| CI/CD | GitHub Actions | — | Runs `cargo test`, builds and pushes Docker image to GHCR |

## Quick Start

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+)
- [Rust](https://rustup.rs/) (stable toolchain)
- [Docker](https://docs.docker.com/get-docker/) (optional, for containerized run)

### Run the Node.js chat server

```bash
npm install
npm start
```

Then open [http://localhost:3000](http://localhost:3000) in your browser.

### Run the Rust microservice

```bash
cargo run
```

The WebSocket endpoint is available at `ws://127.0.0.1:8080/ws`.

Messages sent to the Rust WebSocket endpoint should be JSON:

```json
{"user": "alice", "text": "hello"}
```

### Run with Docker

```bash
docker build -t chat-microservice .
docker run -p 8080:8080 chat-microservice
```

## Project Structure

```
├── server.js              # Node.js Express + Socket.io server
├── public/
│   └── index.html         # Chat frontend UI
├── src/
│   └── main.rs            # Rust Actix-web WebSocket microservice
├── Cargo.toml             # Rust dependencies
├── Dockerfile             # Multi-stage Docker build for Rust service
├── .github/workflows/
│   └── ci-cd.yml          # CI/CD pipeline (test, build, deploy)
├── docs/
│   ├── adr/               # Architecture Decision Records
│   └── roadmap/           # Roadmap quickstart and visual timeline
└── ROADMAP.md             # Full project roadmap
```

## Documentation

- [ROADMAP.md](./ROADMAP.md) — Full project roadmap with phases and milestones
- [Quick Start Guide](./docs/roadmap/QUICKSTART.md) — How to contribute based on the roadmap
- [Visual Timeline](./docs/roadmap/TIMELINE.md) — Timeline and dependency graph
- [Architecture Decision Records](./docs/adr/README.md) — ADRs for key decisions

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines on how to contribute.

## License

This project is licensed under the MIT License — see the [LICENSE](./LICENSE) file for details.
