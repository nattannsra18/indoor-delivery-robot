<p align="center">
  <img src="public/auth/delivery-robot-logo.png" alt="Delivery Robot" width="240" />
</p>

<h1 align="center">Indoor Delivery Robot Platform</h1>

<p align="center">
  A full-stack control platform for autonomous indoor delivery—connecting a user portal and admin control center to ROS 2, Nav2, SLAM, AMCL, Gazebo, and PostgreSQL.
</p>

<p align="center">
  <a href="https://github.com/nattannsra18/indoor-delivery-robot/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/nattannsra18/indoor-delivery-robot/actions/workflows/ci.yml/badge.svg" /></a>
  <a href="LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/License-Apache--2.0-D22128?style=flat-square" /></a>
  <a href="https://github.com/nattannsra18/indoor-delivery-robot/releases"><img alt="GitHub release" src="https://img.shields.io/github/v/release/nattannsra18/indoor-delivery-robot?style=flat-square" /></a>
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&amp;logo=nextdotjs&amp;logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white" />
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&amp;logo=fastapi&amp;logoColor=white" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&amp;logo=postgresql&amp;logoColor=white" />
  <img alt="ROS 2 Jazzy" src="https://img.shields.io/badge/ROS_2-Jazzy-22314E?style=flat-square&amp;logo=ros&amp;logoColor=white" />
  <img alt="Nav2" src="https://img.shields.io/badge/Navigation-Nav2-2563EB?style=flat-square" />
</p>

This project demonstrates an end-to-end autonomous delivery workflow: a user selects pickup and destination stations on a live map, the backend validates and queues the request, and a ROS-connected robot executes the mission while both users and operators receive real-time progress, telemetry, alerts, and audit history.

> **Project status:** [v0.6.0 — Physical Robot Operations Release](https://github.com/nattannsra18/indoor-delivery-robot/releases/tag/v0.6.0) adds live camera streaming, manual driving, per-delivery speed controls, fleet operations, and host metrics to the control plane. Documentation was reviewed against the repository source on 2026-12-29. Software features and historical simulation demonstrations do not establish physical delivery reliability; chassis and payload validation remain incomplete.

## Quick navigation

- [Video demo](#video-demo)
- [Engineering highlights](#engineering-highlights)
- [Engineering decisions](#engineering-contributions-and-decisions)
- [System architecture](#system-architecture)
- [Product screenshots](#product-screenshots)
- [Quick start](#quick-start)
- [Quality checks](#quality-checks)
- [Development guide](docs/DEVELOPMENT.md) · [Deployment](docs/PRODUCTION_DEPLOYMENT.md)
- [Supporting reports and slides](output/README.md)

## Video demo

Watch the complete four-minute workflow, including live operations, delivery creation, autonomous Nav2 navigation in Gazebo, task history, station placement, browser-based SLAM mapping, map management, and AMCL localization. The video includes English on-screen explanations and a clearly labeled `17x` mapping time-lapse.

<p align="center">
  <a href="https://youtu.be/Shvci3hzZfk" title="Watch the Indoor Delivery Robot platform demo on YouTube">
    <img src="https://img.youtube.com/vi/Shvci3hzZfk/maxresdefault.jpg" alt="Indoor Delivery Robot platform video demo with ROS 2, Nav2, Gazebo, FastAPI, and Next.js" width="1000" />
  </a>
</p>

<p align="center">
  <strong><a href="https://youtu.be/Shvci3hzZfk">Watch the full demo on YouTube →</a></strong>
</p>

<p align="center"><sub>Recorded from the live Gazebo and ROS 2 simulation environment. No hardware telemetry is simulated as physical sensor data.</sub></p>

## Engineering highlights

| Capability | What it demonstrates |
| --- | --- |
| Real robotics integration | Live occupancy grids, AMCL pose, Nav2 paths, mission feedback, diagnostics, and velocity control flow through a dedicated ROS bridge. |
| Product-focused UX | Separate bilingual experiences for delivery users and operators, with map-first task creation and clear queue/arrival estimates. |
| Mapping and localization | Administrators can inventory and activate maps, create new maps with SLAM, set an initial pose, and run assisted global relocalization from the browser. |
| Multi-robot fleet control | A global robot selector, readiness-aware dispatcher, per-robot queues, active-map isolation, and distance-aware assignment keep operations scoped to the correct Robot Agent. |
| Robot identity and readiness | Secure pairing, unique revocable credentials, credential rotation, profile validation, capability reporting, and anomaly detection establish a per-robot trust boundary. |
| Operational safety | Role-based controls, a software emergency stop, dead-man teleoperation, alerts, task recovery, and a persistent audit log. |
| Full-stack engineering | Next.js and TypeScript on the frontend, FastAPI and SQLAlchemy on the backend, and PostgreSQL for durable operational state. |

## Engineering contributions and decisions

The custom work in this repository is the web control plane: user/admin workflows,
the delivery state machine, robot registration and dispatch, live data transport,
and integration tests. Nav2, AMCL, SLAM Toolbox, and Gazebo provide the robotics
foundation; their algorithms are not claimed as original implementations here.

| Design decision | Why it matters | Implementation evidence |
| --- | --- | --- |
| Backend-owned task state | Browsers request actions; the backend validates transitions and persists task history, rather than letting each UI maintain its own mission state. | [Delivery service](backend/app/service.py), [task API](backend/app/routers/tasks.py) |
| Separate video and telemetry channels | Camera traffic has its own authenticated socket. A latest-frame broker drops superseded frames rather than building an unbounded queue for slow viewers. | [Camera transport](backend/app/routers/camera.py), [frame broker](backend/app/camera_stream.py), [tests](backend/tests/test_camera_stream.py) |
| Robot-scoped identity and commands | Credentials are checked against robot identity, and protocol envelopes scope commands to a robot. This boundary helps prevent cross-robot data and command routing. | [Registry](backend/app/robot_registry.py), [protocol](docs/agent-protocol-v1.md), [tests](backend/tests/test_robot_registry.py) |

These are implementation choices, not a claim of independently certified security
or physical safety. The current camera broker is in-process; multi-process
deployment requires shared fan-out infrastructure.

## System architecture

<p align="center">
  <a href="docs/architecture.svg">
    <img src="docs/architecture.svg" alt="Indoor Delivery Robot system architecture" width="1200" />
  </a>
</p>

<p align="center"><sub>Open the diagram to inspect the full-resolution architecture.</sub></p>

| Repository | Maintained responsibility |
| --- | --- |
| This repository | Web UI, FastAPI, database, and control-plane deployment |
| [amr-base-driver](https://github.com/nattannsra18/amr-base-driver) | Physical base driver, ESP32 firmware, ODROID services, physical Nav2 profile, Robot Agent, and camera relay |
| [amr-navigation-vision-diagnostics](https://github.com/nattannsra18/amr-navigation-vision-diagnostics) | Standalone Gazebo simulation, perception, and diagnostics; also retains the optional simulator Agent and Fleet Lab |

The web development launcher uses the simulator Agent from the simulation workspace and the camera relay from `amr-base-driver`. Standalone simulation does not require the web stack.

## Product screenshots

### Physical robot integration

This newer capture from **2026-10-20** shows the robot selector, real-robot map,
live camera, and diagnostics. It is historical evidence, not a screenshot of the
latest release: host metrics and later UI changes are not shown. The visible
warnings and mission history are preserved; this is not a readiness or reliability
acceptance result.

<p align="center">
  <a href="docs/images/physical-operations-dashboard.png">
    <img src="docs/images/physical-operations-dashboard.png" alt="Physical robot dashboard captured on 2026-10-20, showing robot selection, a live camera, map, diagnostics, and operational warnings" width="1200" />
  </a>
</p>

### Earlier simulation workflow

<details>
  <summary><strong>View the Gazebo delivery preview</strong></summary>

<p align="center">
  <a href="docs/images/create-delivery.png">
    <img src="docs/images/create-delivery.png" alt="Earlier Gazebo delivery preview with pickup, destination, and Nav2 route" width="1000" />
  </a>
</p>

</details>

[Open the full historical screenshot gallery and feature reference](docs/PRODUCT_TOUR.md)
for task history, mapping, localization, station placement, and user/admin features.

## Delivery lifecycle

<p align="center">
  <a href="docs/delivery-workflow.svg">
    <img src="docs/delivery-workflow.svg" alt="Delivery workflow" width="1200" />
  </a>
</p>

<p align="center"><sub>Open the diagram to inspect the full-resolution delivery lifecycle.</sub></p>

The backend owns the delivery state machine, robot eligibility rules, and per-robot queues. Browser clients receive authoritative updates through WebSocket events, while each Robot Agent is the only client allowed to publish navigation feedback, map data, telemetry, and mission results for its robot identity.

## Live data and simulation boundaries

The application intentionally distinguishes real system values from simulation-only values:

- Position, velocity, laser scans, maps, Nav2 paths, mission state, and diagnostics originate from ROS 2.
- Delivery state, users, notifications, queue projections, and audit records are persisted by FastAPI and PostgreSQL.
- Battery is identified as simulated while running in Gazebo; the UI does not present it as physical hardware telemetry.
- A software emergency stop is an operational control and **does not replace a certified physical emergency-stop circuit**.

## Quick start

### Prerequisites

- Ubuntu with ROS 2 Jazzy, Nav2, SLAM Toolbox, Gazebo, and `colcon`
- Node.js 22+
- Python 3.12+
- Docker with Docker Compose
- `tmux`

Keep all three repositories next to each other for the integrated web simulation:

```text
workspace/
├── indoor-delivery-robot/
├── amr-base-driver/
└── amr-navigation-vision-diagnostics/
```

### 1. Install the web stack

```bash
git clone https://github.com/nattannsra18/indoor-delivery-robot.git
git clone https://github.com/nattannsra18/amr-navigation-vision-diagnostics.git
git clone https://github.com/nattannsra18/amr-base-driver.git

cd indoor-delivery-robot
cp .env.local.example .env.local
cp backend/.env.example backend/.env
npm ci

python3 -m venv backend/.venv
backend/.venv/bin/pip install -r backend/requirements.txt
docker compose up -d postgres
```

Set a strong `BOOTSTRAP_ADMIN_PASSWORD`, a limited `ROBOT_ENROLLMENT_TOKEN`, and the transitional simulator `ROBOT_WS_TOKEN` in `backend/.env`. Keep `SESSION_COOKIE_SECURE=false` only for local HTTP development; use `true` behind HTTPS. New agents use secure per-robot pairing described in [Robot Agent Protocol v1](docs/agent-protocol-v1.md); disable `ALLOW_LEGACY_ROBOT_TOKEN` after the simulator agent has migrated.

### 2. Build the simulation and simulator Agent

```bash
cd ../amr-navigation-vision-diagnostics
source /opt/ros/jazzy/setup.bash
rosdep install --from-paths src/amr_web_bridge --ignore-src --rosdistro jazzy -r -y
colcon build --symlink-install --packages-select \
  amr_bringup amr_diagnostics amr_navigation amr_simulation amr_vision amr_web_bridge
```

### 3. Start the complete simulation

```bash
cd ../indoor-delivery-robot
./scripts/run_dev_stack.sh
./scripts/run_dev_stack.sh status
```

Open [http://localhost:3000](http://localhost:3000). The stack script starts the frontend, FastAPI, Gazebo/Nav2, Gazebo GUI, simulator Agent, and camera relay in a managed `tmux` session. Install the simulation prerequisites from its README first. `AMR_ROS_WORKSPACE` and `AMR_ROBOT_REPOSITORY` override the default sibling paths.

On the first run, inspect the bridge log for the pairing code, sign in as the
bootstrap administrator, open **Robot Registry**, verify the serial and
fingerprint, and approve the simulator. Its individual credential is stored
outside the repository and is reused automatically on later starts.

```bash
./scripts/run_dev_stack.sh logs bridge
./scripts/run_dev_stack.sh attach
./scripts/run_dev_stack.sh logs
./scripts/run_dev_stack.sh stop
```

To validate fleet behavior before physical SBC testing, the companion ROS
repository includes a three-agent headless Fleet Lab. It creates independent
serial numbers, credentials, profiles, ROS namespaces, maps, and capability
sets while using the real FastAPI pairing and WebSocket protocol:

```bash
cd ../amr-navigation-vision-diagnostics
./scripts/fleet_lab.sh start
./scripts/fleet_lab.sh status
```

Approve the requests in **Robot Registry**, then use `sim01` and `sim02` for
automatic or explicit dispatch tests. Stop and restart an individual agent to
exercise offline recovery; revoke its credential from the registry to verify
that its active connection is terminated immediately. For paired robots, fleet
assignment uses the `active_map_id` reported by each Agent and rejects a robot
until that map matches the delivery stations.

See [Development guide](docs/DEVELOPMENT.md) for configuration, individual service commands, testing, and troubleshooting.

## Production deployment

The repository includes a containerized production topology with automatic TLS,
same-origin HTTPS/WSS routing, private application/database networks,
per-client enrollment rate limiting, explicit trusted hosts, and fail-closed
Robot Agent authentication. Only the Caddy edge publishes host ports.

See the [Production TLS and network deployment guide](docs/PRODUCTION_DEPLOYMENT.md)
for public-domain and private-LAN setup, secret generation, firewall rules,
certificate trust, deployment commands, and verification.

## Physical robot integration

New chassis implementations target the versioned
[Hardware Interface Contract](docs/HARDWARE_INTERFACE_CONTRACT.md). It defines
the required ROS topics, actions, services, TF ownership, safety boundary,
network behavior, capability rules, and acceptance gates from static review
through physical stopping-distance and E-stop tests.

Simulation and Agent readiness can verify the software boundary, but motor
direction, encoder scale, wheel slip, sensor mounting, stopping distance,
wireless roaming, and the certified physical E-stop circuit remain explicit
per-chassis acceptance items.

## Quality checks

Run the development stack before the browser smoke tests. Install the Chromium runtime once with `npx playwright install chromium`.

```bash
npm run check
npm run build:ci
npx playwright install chromium
npm run test:e2e

cd backend
PYTHONPATH=. PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 ./.venv/bin/python -m pytest -q
```

Continuous integration runs frontend contract/UX checks, backend tests, zero-warning TypeScript/ESLint validation, a production build, and Chromium smoke tests against a real FastAPI/PostgreSQL stack on every pull request. Use the linked CI run and local test output for current counts; historical counts are not release guarantees.

## Repository layout

```text
indoor-delivery-robot/
├── .github/workflows/   # Continuous integration
├── backend/             # FastAPI, domain services, persistence, and tests
├── deploy/production/   # TLS reverse proxy and private production topology
├── docs/                # Architecture, product gallery, and development guides
├── archive/             # Historical experiments and superseded presentation drafts
├── output/              # Supporting reports and retained presentation deliverables
├── public/auth/         # Product artwork and brand assets
├── scripts/             # Full-stack development orchestration
├── src/app/             # Next.js routes for user and admin experiences
├── src/components/      # Shared maps, navigation, dialogs, and controls
├── src/lib/             # API client, localization, policy, and presentation logic
└── tests/               # Frontend contract, UX regression, and Playwright E2E tests
```

## Technology

**Web:** Next.js, React, TypeScript, Tailwind CSS<br />
**Backend:** FastAPI, Pydantic, SQLAlchemy, PostgreSQL, WebSockets<br />
**Robotics:** ROS 2 Jazzy, Nav2, SLAM Toolbox, AMCL, Gazebo<br />
**Operations:** Docker Compose, tmux, GitHub Actions

## Roadmap

- Validate safety and telemetry semantics on physical hardware.
- Validate configured Google sign-in and SMTP delivery in production, and extend session administration as needed.
- Validate multi-robot dispatch, map isolation, and queue behavior with multiple physical Robot Agents.
- Extend the existing health checks, backup/restore tooling, and deployment scripts with operational alerting and long-duration reliability testing.

## Author

Designed and developed by [nattannsra18](https://github.com/nattannsra18).

## License

Licensed under the [Apache License 2.0](LICENSE).
