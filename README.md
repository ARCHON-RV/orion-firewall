# ORION FIREWALL

**Open-Source Firewall & Honeypot Security Monitoring Platform**

> Status: Early Development — Not Production Ready

ORION FIREWALL is a self-hosted security monitoring platform designed to combine firewall management, isolated honeypot instances, and centralized threat visibility in one dashboard.

The project aims to help administrators observe suspicious network activity, analyze honeypot interactions, and manage security events from a centralized interface.

## Planned Features

- Centralized Security Dashboard
- Firewall Management
- Multi-Container Honeypot Management
- Attack Monitoring and Live Sessions
- IP Intelligence
- Threat Analytics
- Security Event Logs
- Alert Management
- Network Monitoring
- Docker Container Management
- Backup and Restore
- User and Access Management
- System Information and Configuration

All features are subject to development and may change.

## Technology Stack

| Component | Technology |
|---|---|
| Backend API | Laravel |
| Frontend | Vue.js |
| Database | MariaDB |
| Container Runtime | Docker Engine |
| Container Orchestration | Docker Compose |
| Honeypot | Cowrie |
| Web Server / Reverse Proxy | Nginx |
| Real-Time Communication | WebSocket |
| Operating System | Debian 12/13, Ubuntu 24.04/26.04 LTS |

Technology choices may evolve during development.

## Repository Structure

- `backend/` — Backend API
- `frontend/` — Web dashboard
- `config/` — Application configuration
- `docker/cowrie/` — Cowrie container configuration
- `docker/collector/` — Event collector configuration
- `docs/` — Project documentation
- `installer/` — Installation scripts
- `scripts/` — Utility scripts
- `storage/logs/` — Runtime logs
- `storage/cowrie/` — Honeypot data
- `tests/` — Automated tests

## Supported Operating Systems

- Debian 12 (Bookworm)
- Debian 13 (Trixie)
- Ubuntu 24.04 LTS
- Ubuntu 26.04 LTS

Compatibility is subject to testing and may vary by release.

## System Requirements

### Minimum Requirements

| Component | Requirement |
|---|---|
| CPU | 2 vCPU |
| RAM | 4 GB |
| Storage | 20 GB SSD |
| Architecture | x86_64 (AMD64) |
| Operating System | Debian 12/13, Ubuntu 24.04 LTS |
| Linux Kernel | 5.15 or newer |
| Init System | systemd |
| Container Runtime | Docker Engine |
| Container Orchestration | Docker Compose V2 |

### Recommended Requirements

| Component | Requirement |
|---|---|
| CPU | 4 vCPU or higher |
| RAM | 8 GB or higher |
| Storage | 40 GB SSD or higher |
| Architecture | x86_64 (AMD64) |
| Operating System | Ubuntu 24.04 LTS or compatible Debian release |

### Additional Requirements

- Root or sudo privileges for system-level configuration.
- Internet connectivity for installation and updates.
- Available network ports required by the deployment configuration.
- Docker-compatible Linux environment.

> **Note:** Minimum specifications are preliminary estimates and have not yet been validated through performance testing. Actual resource consumption depends on network traffic, monitored interfaces, honeypot instances, and log retention settings.

## Security Principles

- Honeypot instances run in isolated Docker containers.
- Honeypot processes must not access the host shell.
- Containers must run with non-root privileges whenever possible.
- Drop unnecessary Linux capabilities.
- Never expose the Docker socket to honeypot containers.
- Restrict network access and control outbound traffic.
- Apply CPU and memory resource limits.
- Store captured artifacts in quarantine; never execute untrusted files on the host.
- Keep the real SSH administration service separate from honeypot services.

Security hardening is an ongoing development requirement.

## Installation

Installation instructions and automated deployment scripts will be provided as development progresses.

The project is intended to support compatible Debian and Ubuntu server environments with Docker Engine and Docker Compose.

## Project Domain

https://firewall.orioncloud.my.id

## License

License selection is pending.

## Development Status

ORION FIREWALL is currently under active development. Contributions, testing, and security reviews will be welcome as the project matures.
