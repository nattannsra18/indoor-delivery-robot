# Product tour and feature reference

[Back to the project overview](../README.md)

These screenshots document the earlier Gazebo workflow, not the current physical
runtime. They are retained as historical demonstrations. For a newer physical
integration capture, see the main README.

### Live operations in one view

The control center combines safety, robot availability, simulated charge, live pose, mission control, and the ROS occupancy grid. This capture shows `TASK-123` navigating to its pickup station with live Nav2 progress and motion telemetry.

<p align="center">
  <a href="images/operations-dashboard.png">
    <img src="images/operations-dashboard.png" alt="Admin operations dashboard while TASK-123 navigates to its pickup station" width="1200" />
  </a>
</p>

### Map-first delivery workflow

Pickup and destination selection, the Nav2 route preview, distance, travel time, queue state, and estimated completion are presented before a delivery is submitted.

<p align="center">
  <a href="images/create-delivery.png">
    <img src="images/create-delivery.png" alt="Create Delivery page with pickup and destination route preview" width="1200" />
  </a>
</p>

### Task operations and traceability

Operators can search and filter the complete delivery history, perform stage-specific actions, open task details, and inspect an event-by-event timeline with source attribution and stage durations.

<p align="center">
  <a href="images/all-tasks.png">
    <img src="images/all-tasks.png" alt="All Delivery Tasks with mission control, filters, task status, and owner" width="1200" />
  </a>
</p>

<details>
  <summary><strong>Open a completed delivery event timeline</strong></summary>
  <br />
  <p align="center">
    <a href="images/task-event-history.png">
      <img src="images/task-event-history.png" alt="Completed delivery event timeline with sources and stage durations" width="1200" />
    </a>
  </p>
</details>

### ROS diagnostics and integration health

Detailed sensor and topic diagnostics expose LiDAR, odometry, velocity commands, RGB camera, ArUco detection, and AMCL health. Integration status keeps the web, database, ROS bridge, localization, Nav2, and diagnostic stream visible in the same operational surface.

<p align="center">
  <a href="images/diagnostics-integrations.png">
    <img src="images/diagnostics-integrations.png" alt="Detailed ROS diagnostics and integration status on the admin dashboard" width="1200" />
  </a>
</p>

### Robot-backed mapping

The map library reflects the robot filesystem as its source of truth. A new occupancy map can be built with SLAM while an operator drives from the browser using dead-man controls, keyboard input, and adjustable speed.

| Map library | Live web mapping |
| --- | --- |
| [![Map library showing the active ROS map and robot-backed inventory](images/map-library.png)](images/map-library.png) | [![Live SLAM mapping with browser driving controls and speed adjustment](images/web-mapping.png)](images/web-mapping.png) |

### Localization and station placement

Routine AMCL localization can be managed without RViz: inspect localization health, set an initial pose by dragging a heading on the map, or start global relocalization. Delivery stations are tied to a selected robot map and can also be positioned and oriented interactively.

<p align="center">
  <a href="images/robot-localization.png">
    <img src="images/robot-localization.png" alt="Robot localization with AMCL health, live pose, and initial pose controls" width="1200" />
  </a>
</p>

<details>
  <summary><strong>Open visual station management</strong></summary>
  <br />
  <p align="center">
    <a href="images/station-management.png">
      <img src="images/station-management.png" alt="Station Management with map selection and interactive station placement" width="1200" />
    </a>
  </p>
</details>

<p align="center"><sub>Captured from the running Gazebo and ROS 2 integration environment.</sub></p>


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
