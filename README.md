# KStreamI

Wireless screen-casting to classroom projectors over the faculty network.
Cast your screen to the projector without leaving your seat - no cables, no
adapter roulette. Think Chromecast, but built to work on the faculty network.

> KSInternships project, [2026]. MVP.

## The problem

Presenting from your laptop in class usually means a scramble for the right
adapter or the one cable that works. Off-the-shelf casting (Chromecast, etc.)
doesn't play nicely with the faculty network. KStreamI solves this: a client on
student laptops, a server on the room computer, and a simple way to manage who's sharing.

## How it works

KStreamI has two web pages served from the room computer:

- **Receiver** (`/receiver`): opened on the projector. Shows a 4-digit PIN
  and the list of connected students.
- **Sender** (`/`): opened on a student's laptop.

A cast goes like this:

1. The projector opens the receiver page and gets a PIN from the server.
2. A student opens the sender page and enters the PIN to join the room.
3. The teacher picks the student on the projector (or the student clicks
   *Share* in the lobby).
4. The student's browser asks which screen or window to share.
5. The two browsers connect directly with **WebRTC** and the screen video
   plays on the projector.
6. Either side can stop. The room is then free for the next student.

The backend is only a **signaling server**: it uses WebSockets to pass the
connection setup messages (WebRTC offer/answer and ICE candidates) between
the two browsers. The video itself never goes through the backend. It goes
peer-to-peer over the LAN, or through the **TURN** relay (coturn) when the
network blocks direct connections.

```text
Student laptop ──┐                         ┌── Projector PC
  (sender page)  │   HTTPS / WSS :8080     │  (receiver page)
                 └──► Caddy gateway ◄──────┘
                        │        │
                  frontend    backend (signaling)

Student laptop ════ WebRTC video (direct or via TURN) ════► Projector PC
```

## MVP scope

**Included**

- One room per server: one projector and many students.
- Joining with a 4-digit PIN shown on the projector.
- The teacher selects which student casts. Only one student can cast at a time.
- Screen sharing from the browser, with no install on student laptops.
- Stopping from either side, plus a 45-second timeout if the selected
  student doesn't start sharing.
- An HTTPS/WSS deployment for the faculty LAN (Caddy + coturn in Docker).

**Not included yet**

- Several rooms on one server.
- Audio, remote control, or recording.
- A production frontend build (the frontend currently runs on the Vite dev server).

## Tech stack
[![Tech stack](https://skillicons.dev/icons?i=react,ts,fastapi,python,docker)](https://skillicons.dev)

## Getting started

### Prerequisites

- Docker
- Docker Compose plugin


### Run

From the project root, run:

```bash
docker compose up --build
```

Then open:

- Sender page: <http://localhost:5173>
- Receiver page: <http://localhost:5173/receiver>
- API: <http://localhost:8080>
- API documentation: <http://localhost:8080/docs>

> Screen capture requires HTTPS or localhost

To stop the application, press `Ctrl+C`.

To stop and remove the containers, run:

```bash
docker compose down
```

### Secure LAN run

To test screen capture and signaling from another device on the same network,
copy the example environment file:

```bash
cp .env.example .env
```

Then edit `.env`:

- set `KSTREAMI_HOST` to the server's LAN IP address,
- replace the default `TURN_PASSWORD` (`change-me`) with your own password.

For example:

```dotenv
KSTREAMI_HOST=192.168.1.100
TURN_PASSWORD=your-own-password
```

Then start the application behind the Caddy HTTPS/WSS gateway:

```bash
docker compose -f compose.wss.yaml up --build
```

The application is available at:

- Sender page: `https://<KSTREAMI_HOST>:8080`
- Receiver page: `https://<KSTREAMI_HOST>:8080/receiver`
- API documentation: `https://<KSTREAMI_HOST>:8080/docs`

Caddy uses its internal certificate authority for LAN addresses. A browser that
does not trust this authority will display a certificate warning on the first
visit. For controlled development testing, accept the warning or install
Caddy's root certificate on the test device.

To stop and remove the secure deployment, run:

```bash
docker compose -f compose.wss.yaml down
```

## Tests

### Backend

Run the backend tests from the project root:

```bash
python -m pip install -r backend/requirements-dev.txt
(cd backend && python -m pytest -v)
```

## Project structure

```text
KStreamI/
├── backend/                 FastAPI signaling server
│   ├── app/
│   │   ├── main.py          App setup (CORS, routes)
│   │   ├── api/
│   │   │   └── signaling.py WebSocket endpoints /v1 and /v1/receiver
│   │   └── core/
│   │       ├── session.py   Room state: PIN, clients, IDLE/PENDING/ACTIVE
│   │       └── messages.py  JSON messages sent by the server
│   └── tests/               pytest tests
├── frontend/                React + TypeScript (Vite)
│   └── src/
│       ├── App.tsx          Sender page (student)
│       ├── ReceiverApp.tsx  Receiver page (projector)
│       ├── hooks/           WebSocket, screen capture and WebRTC logic
│       └── components/      Screens, layout and UI elements
├── docs/contract.md         WebSocket message protocol
├── Caddyfile                HTTPS/WSS gateway config
├── compose.yaml             Local development (localhost only)
├── compose.wss.yaml         Secure LAN deployment (Caddy + TURN)
└── compose.wss.windows.yaml Secure LAN deployment variant for Windows
```

## Team

👩🏼‍💻[Maria Bagińska](https://github.com/MarBi361)<br>
👩🏼‍💻[Zofia Bolesławska](https://github.com/Szopx)<br>
👨🏻‍💻[Jakub Karczyński](https://github.com/Kuba-kr)<br>
👩🏼‍💻[Urszula Pilśniak](https://github.com/UlaPil)<br>

**Mentor**<br>
👩🏼‍💻[Kinga Żmuda](https://github.com/kingazm)
