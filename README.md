# HAProxy Load Balancer Demo

A simple load balancing demo using Docker Compose with HAProxy and two backend servers.

## Architecture

- **HAProxy** – Acts as a reverse proxy and load balancer (Round Robin)
- **web1** – Backend server 1 (responds with "Hello! This is Server 1")
- **web2** – Backend server 2 (responds with "Hi there! This is Server 2")

## Prerequisites

- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)

## Getting Started
```bash
docker-compose up -d
```

## Endpoints

| URL | Description |
|-----|-------------|
| http://localhost | Load balanced entry point |
| http://localhost:8404/stats | HAProxy statistics dashboard |

## Notes

- Load balancing strategy: **Round Robin**
- Session persistence is enabled via cookie (`SERVERID`)
- Health checks are enabled for both backend servers
