# Robot Swarm — Distributed Systems Evolution

Java project exploring distributed communication, coordination, and fault tolerance for a simulated robotic swarm (football/robot swarm domain), created collaboratively with **Safar Hamad** as part of the **Verteilte Systeme (AI1015, WiSe 2025/26)** course at **Hochschule Fulda** and published with co-author permission.

- **Current Version:** `v2.2` (MoM & Leader Election final draft, `08.02.2026`)
- **Language & Stack:** Java, raw TCP sockets (HTTP/1.0 in early/controller layer), JSON-RPC, MQTT (Eclipse Paho + Mosquitto), Gson, Docker & Docker Compose
- **Network Ports:**
  - HTTP REST: `1243`
  - JSON-RPC: `9524`
  - MQTT: `1883`

---

## Evolution & Versions

- **`1_REST_HTTP` (`v0.1` – `v0.5`):** Early client-server and controller prototypes over raw TCP sockets / HTTP/1.0 without external libraries to establish basic state exchange, control flow, and RTT measurement (`v0.5`).
- **`2_RPC_Calls` (`v1.0` – `v1.3`):** Exploration of RPC communication and containerization:
  - `v1.0`: Improved stability, statistics, Docker support, and preparation for RPC.
  - `v1.1` – `v1.2_fiasco`: gRPC / Protobuf experiments.
  - `v1.3`: Shift to custom JSON-RPC over HTTP with Gson and client simulation scripts.
- **`3_MQTT_LE` (`v2.0` – `v2.2`):** Message-oriented middleware integration and distributed leader election:
  - `v2.0`: Improved JSON-RPC (robot in a single container) and related updates.
  - `v2.1` – `v2.2`: MQTT messaging and Bully-based leader election (`v2.2` final draft).

---

## Architecture & Components

### System Context

- **Client:** Sends HTTP/REST requests to the Controller, tests communication, measures RTT, and triggers actions.
- **Controller:** Central logic unit; handles client requests over HTTP (`1243`), communicates bidirectionally with robots over JSON-RPC (`9524`), and initiates/monitors Leader Election via MQTT (`1883`).
- **Robots:** Simulated processes in separate containers; receive commands from the Controller via RPC, exchange messages with peer robots via MQTT, and participate in Leader Election.
- **Fault Tolerance:** Designed to tolerate partial failures and robot disconnections/shutdowns.

### Packages & Key Classes (`v2.2` layout)

- **HTTP REST Layer (`ds.robot.http`):**
  - `ControllerServer` — listens on port `1243` and handles `GET` / `POST` requests.
  - `ControllerClient` — test client that measures RTT and validates responses.
  - `ControllerData` — shared state (`robotsActive`, `captain`, `health`).
- **JSON-RPC Layer (`ds.robot.rpc`):**
  - Bidirectional communication between Controller and Robots on port `9524`.
  - `RobotInfo` — POJO representing a single robot.
  - `RobotClient` — robot client implementation.
- **MQTT / MoM Layer (`ds.robot.mom`):**
  - `MqttClientManager` — manages MQTT broker connection and message handling.
  - `LeaderElection` — implements Leader Election logic (Bully algorithm).
- **Dependencies:**
  - `Gson` — JSON parsing/serialization.
  - `MQTT` — Message-Oriented Middleware messaging protocol.
  - `Mosquitto` — MQTT broker container in Docker Compose.
  - `Eclipse Paho` — Java client library for MQTT/Mosquitto.

---

## Interfaces & Protocol Details

### HTTP REST Endpoints (`:1243`)

- `GET /status` -> `{ "robotsActive": 10 }`
- `GET /captain` -> `{ "captain": "R1" }`
- `GET /health` -> `{ "health": "OK" }`
- `POST /le` -> `{ "leCreated": true, ... }`
- Any other path -> `404 Not Found`
- Unsupported HTTP method -> `405 Method Not Allowed`

*(Historical specification notes also list `GET /controller` and `POST /vote` from early requirements.)*

### MQTT / MoM Topics (`:1883`, QoS = `1`)

- `le/heartbeat` — captain heartbeat
- `le/start` — manual election start
- `le/election` — incoming election messages
- `le/ok` — reply from higher robots
- `le/leader` — new captain announced

---

## Requirements, Constraints & Assumptions

### Functional Requirements (FR)

- **Phase 1 (REST / HTTP):** REST interface over HTTP (`GET /status`, `GET /captain`, `GET /health` / `GET /controller`, `POST /le` / `POST /vote`), HTTP error handling (`404`, `405`, etc.), internal data structures, and RTT performance measurement.
- **Phase 2 (RPC):** RPC communication between Controller and Robots, robot registration on startup, robot status queries, command dispatch to one or more robots, triggering Leader Election, removing stopped/failed robots from the registry, RPC error handling, and logging on both sides.
- **Phase 3 (MQTT & Leader Election):** MQTT topics for Leader Election, distributed Leader Election algorithm, defined election message types, reporting election results back to the Controller, handling robot failures during Leader Election, and measuring election duration and stability.

### Non-Functional Requirements (nFR)

- Containerization of components with Docker and Docker Compose.
- Clean Git repository hygiene with `.gitignore` (no build artifacts or `.class` files tracked); work in the designated repository (`main` branch).
- Documentation (`README.md`) covering setup, build, run, and testing.
- At least 1 functional test and 1 non-functional test per task/exercise.
- Performance/latency/responsiveness measurement under load, controller stability under failures, and presentation readiness.

### Constraints & Assumptions

- **Constraints:** Implemented in Java; native implementation without external libraries for the initial HTTP/REST stage; Docker and Docker Compose for deployment; network-interface communication across all services.
- **Assumptions:** Robots are simulated processes (not physical hardware); client, controller, and robots run in separate containers; CLI is sufficient (no GUI required); initial tests assume a reliable network before introducing failures.

---

## Course Milestones & Presentation Notes

### Milestones

- **Phase 0 (Preparation, RE, Planning):** `16.11.2025` — specification and Git setup.
- **Phase 1 (TCP Sockets, HTTP & REST):** `15.12.2025` — native HTTP controller and client.
- **Phase 2 (RPC Communication):** `19.01.2026` — RPC layer between controller and robots.
- **Phase 3 (MQTT & Leader Election):** `09.02.2026` — complete distributed system with MOM and LE.

### Presentation Structure

1. Overview of the system architecture.
2. Current project status against the project plan.
3. Abstract description of the problem and proposed solution (without code examples).
4. Code walkthrough and explanation of the solution.
5. Live running demo.

---

## Build, Run & Troubleshooting

### Build & Run via Docker Compose

```bash
docker-compose up --build

```

### Clean Up Stuck Docker Containers

```bash
docker ps -a
docker rm <container_name_or_id>

```