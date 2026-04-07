# Monitoring 2 Infrastructure

This folder organizes the centralized monitoring infrastructure components into logical blocks so that it's clear what needs to be deployed where.

## Directory Structure

- **`server/` (Grafana + Loki)**
  - This is the central monitoring server. It runs Loki to collect logs and Grafana to visualize them.
  - Deploy this stack on your dedicated central monitoring server.
  - *Fix for SQLite Database Full:* The `docker-compose.yml` has log limit constraints added (`max-size: 10m`) preventing Docker containers from stealthily filling up the host partition, which previously led Grafana migrations to fail due to `database or disk is full`.

- **`clients/` (Agents that sit on your application servers)**
  - **`promtail-pm2/`**: Run this on servers that use PM2 (like Node.js servers). It will read logs from `~/.pm2/logs` and push them to Loki.
  - **`docker-logging/`**: Use the template here to configure the Docker daemon or Docker compose configs on remote machines to stream logs natively to Loki using the `loki` docker plugin.

- **`local-test/` (Testing ground)**
  - Use this for local integration testing. It spins up Loki, Grafana, Promtail, and dummy apps generating logs on a single machine.

## Quick Start

### 1. Central Server
```bash
cd server
docker compose up -d
```
Grafana will be at `http://<SERVER_IP>:3000` (admin/admin123)

### 2. Client Application Servers (Docker)
Copy the logging sections from `clients/docker-logging/docker-compose.template.yml` and add them to your application's `docker-compose.yml`. Replace `${LOKI_URL}` with your central server's url, e.g., `http://<SERVER_IP>:3100/loki/api/v1/push`.

### 3. Client Application Servers (PM2)
```bash
cd clients/promtail-pm2
# Make sure to edit config/promtail-config.yml to set the right Loki IP!
docker compose up -d
```
