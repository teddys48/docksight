# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary users are self-hosters, homelabbers, and solo developers managing single-host Docker and Podman environments (e.g., local development machines, Raspberry Pis, or single-node VPS instances). They need immediate, low-overhead visibility into host and container health, fast log troubleshooting, and basic container lifecycle operations without the complexity or resource footprint of full-blown container orchestration suites.

## Product Purpose

docksight exists to provide a lightweight, zero-dependency, real-time observability and management dashboard for containerized environments. Success means users can launch the application with zero configuration, instantly spot resource bottlenecks or failing containers, inspect live streamed logs, and perform lifecycle actions with minimal host CPU and memory consumption.

## Positioning

Unlike heavy orchestration dashboards (e.g., Portainer) or logs-only viewers (e.g., Dozzle), docksight combines real-time host and container resource metrics with Grafana-style interactive SSE log exploration and dual-engine auto-detection (Docker and rootless/rootful Podman) packaged as a self-contained single binary.

## Operating Context

- **Usage Environments**: Low-power home servers, Raspberry Pi clusters, developer workstations, and lean cloud VPS instances.
- **Access Pattern**: Accessed via modern web browsers on desktop, tablet, and mobile devices over local network (LAN) or reverse proxy.
- **Runtimes & Engines**: Interacts directly with local container engine sockets (`/var/run/docker.sock` or `/run/user/<UID>/podman.sock`).

## Capabilities and Constraints

- **Capabilities**:
  - Real-time Host Metrics (Host CPU %, RAM used/total, Disk used/total, container overview counters) with Chart.js timeline charts.
  - Container Management: Paginated, multi-column sortable table with instant live search and status filters (All, Running, Stopped).
  - Container Lifecycle Control: Start, Stop, Restart, Remove (with optional force), and raw JSON inspection modal.
  - Grafana-Style Logs Explorer: Drill-down and grouped container views, SSE live tailing, stdout/stderr filters, live text filter, auto-scroll, timestamp toggle, and configurable tail limits.
  - Image Management: Paginated table, sorting, dangling image detection (`<none>:<none>`).
  - Volume Management: Paginated volume directory, mount point and driver inspection.
  - Ergonomics: Dark/Light mode theme switcher (persisted in `localStorage`), skeleton loading states, and toast notifications.
- **Constraints**:
  - Must remain lightweight with minimal CPU/RAM overhead so monitoring does not starve host workloads.
  - Single-binary distribution (Go backend with embedded Svelte 5 frontend build).
  - No external database dependencies (uses in-memory and CGO-free modernc.org/sqlite).

## Brand Commitments

- **Name**: docksight (👁️)
- **Tone & Voice**: Pragmatic, clean, technical, high-performance, developer-focused.
- **Visual Identity**: High-density data dashboards, clear status semantics (running = green, stopped = red/zinc, dangling = amber), functional dark and light modes.

## Evidence on Hand

- Working Svelte 5 + TailwindCSS v4 frontend codebase in `frontend/src/`.
- Full feature set and architecture documented in repository root `README.md`.
- Go backend API with REST endpoints and SSE streams in `backend/`.

## Product Principles

1. **Near-Zero Footprint**: The monitoring tool must never become the bottleneck; keep memory, CPU, and network usage lean and quiet.
2. **Immediate Visibility**: Real-time metrics and streaming logs should appear instantly with zero friction, sensible defaults, and no query delays.
3. **Simplicity Over Clutter**: Offer clear, high-density essential container and host management tools rather than attempting full-scale cloud platform orchestration.
4. **First-Class Dual-Engine Support**: Seamless, transparent compatibility for both Docker and rootless/rootful Podman.

## Accessibility & Inclusion

- Keyboard navigability for data tables, modal dialogs, and controls.
- WCAG AA compliant color contrast in both dark and light themes, ensuring clear legibility of status indicators and metric charts.
