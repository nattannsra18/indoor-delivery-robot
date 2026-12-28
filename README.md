<p align="center">
  <img src="public/auth/delivery-robot-logo.png" alt="Delivery Robot" width="460" />
</p>

<h1 align="center">Indoor Delivery Robot Platform</h1>

<p align="center">
  A full-stack control platform for autonomous indoor delivery—connecting a polished user portal and admin control center to ROS 2, Nav2, SLAM, AMCL, Gazebo, and PostgreSQL.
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

## Product tour

The screenshots below preserve the earlier Gazebo demonstration; they are not new captures of the v0.6.0 physical runtime.

### Live operations in one view

The control center combines safety, robot availability, simulated charge, live pose, mission control, and the ROS occupancy grid. This capture shows `TASK-123` navigating to its pickup station with live Nav2 progress and motion telemetry.

<p align="center">
  <a href="docs/images/operations-dashboard.png">
    <img src="docs/images/operations-dashboard.png" alt="Admin operations dashboard while TASK-123 navigates to its pickup station" width="1200" />
  </a>
</p>

### Map-first delivery workflow

Pickup and destination selection, the Nav2 route preview, distance, travel time, queue state, and estimated completion are presented before a delivery is submitted.

<p align="center">
  <a href="docs/images/create-delivery.png">
    <img src="docs/images/create-delivery.png" alt="Create Delivery page with pickup and destination route preview" width="1200" />
  </a>
</p>

### Task operations and traceability

Operators can search and filter the complete delivery history, perform stage-specific actions, open task details, and inspect an event-by-event timeline with source attribution and stage durations.

<p align="center">
  <a href="docs/images/all-tasks.png">
    <img src="docs/images/all-tasks.png" alt="All Delivery Tasks with mission control, filters, task status, and owner" width="1200" />
  </a>
</p>

<details>
  <summary><strong>Open a completed delivery event timeline</strong></summary>
  <br />
  <p align="center">
    <a href="docs/images/task-event-history.png">
      <img src="docs/images/task-event-history.png" alt="Completed delivery event timeline with sources and stage durations" width="1200" />
    </a>
  </p>
</details>

### ROS diagnostics and integration health

Detailed sensor and topic diagnostics expose LiDAR, odometry, velocity commands, RGB camera, ArUco detection, and AMCL health. Integration status keeps the web, database, ROS bridge, localization, Nav2, and diagnostic stream visible in the same operational surface.

<p align="center">
  <a href="docs/images/diagnostics-integrations.png">
    <img src="docs/images/diagnostics-integrations.png" alt="Detailed ROS diagnostics and integration status on the admin dashboard" width="1200" />
  </a>
</p>

### Robot-backed mapping

The map library reflects the robot filesystem as its source of truth. A new occupancy map can be built with SLAM while an operator drives from the browser using dead-man controls, keyboard input, and adjustable speed.

| Map library | Live web mapping |
| --- | --- |
| [![Map library showing the active ROS map and robot-backed inventory](docs/images/map-library.png)](docs/images/map-library.png) | [![Live SLAM mapping with browser driving controls and speed adjustment](docs/images/web-mapping.png)](docs/images/web-mapping.png) |

### Localization and station placement

Routine AMCL localization can be managed without RViz: inspect localization health, set an initial pose by dragging a heading on the map, or start global relocalization. Delivery stations are tied to a selected robot map and can also be positioned and oriented interactively.

<p align="center">
  <a href="docs/images/robot-localization.png">
    <img src="docs/images/robot-localization.png" alt="Robot localization with AMCL health, live pose, and initial pose controls" width="1200" />
  </a>
</p>

<details>
  <summary><strong>Open visual station management</strong></summary>
  <br />
  <p align="center">
    <a href="docs/images/station-management.png">
      <img src="docs/images/station-management.png" alt="Station Management with map selection and interactive station placement" width="1200" />
    </a>
  </p>
</details>

<p align="center"><sub>Captured from the running Gazebo and ROS 2 integration environment.</sub></p>

## Product vision

The platform is designed for campus and facility delivery scenarios. `v0.6.0` builds on secure multi-robot registration and dispatch with authenticated live camera transport, manual driving, configurable delivery speeds, robot-scoped queue controls, and ODROID CPU, memory, and temperature telemetry. Physical testing remains a prototype activity; software fleet support does not imply a validated physical fleet.

<p align="center">
  <img src="public/auth/campus-delivery-illustration.png" alt="Indoor delivery robot in a campus environment" width="900" />
</p>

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

## Product experience

### User portal

- Create a delivery from a live, map-first interface.
- Select pickup and destination stations directly on the map.
- Preview the real Nav2 route, distance, travel time, queue position, and estimated start/completion.
- Confirm delivery details in a focused review flow.
- Follow live robot position, task progress, and delivery notifications.
- Keep each user's deliveries and queue details private from other users.
- Switch between English and Thai throughout the experience.

### Admin control center

- View authenticated live camera frames and request camera recovery.
- Drive manually with bounded linear/angular commands and dead-man stopping.
- Set linear and angular speed limits for each delivery.
- Inspect CPU, memory, and temperature reported by supported Robot Agents.
- Use robot-scoped task and queue controls, including destination-only missions.
- Monitor robot availability, current mission, queue health, alerts, diagnostics, and integrations from one operations dashboard.
- Inspect each registered robot's connection, readiness, active map, current state, and delivery queue from the Robot Registry.
- Let the fleet dispatcher assign the best eligible robot automatically, or select a specific compatible robot when creating a delivery.
- Manage all deliveries with search, filters, task details, cancellation, and retry controls.
- Review account requests and approve access before a new user can command the robot.
- Manage robot-hosted map inventory, metadata, active-map switching, rename, and deletion.
- Start a SLAM session, drive the robot with on-screen or keyboard controls, tune speed, review the live map, and save it to the robot.
- Set the robot's initial pose by clicking and dragging a heading on the map.
- Run global relocalization with manual or automatic scan motion and monitor localization quality.
- Place and edit stations visually on the selected map.
- Inspect grouped notifications, critical alerts, and a persistent audit trail.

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
├── docs/                # Architecture and development documentation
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
