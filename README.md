# Mailpit Service

This repository provides a local SMTP service for the development environment using the [Mailpit](https://github.com/axllent/mailpit) Docker image.

> **Note:** The service uses the shared Docker bridge network `dev-services-network` and is accessible to all other Docker services connected to it (Flow, Nexus, Epiq, ...).

## Prerequisites

Make sure the external Docker network `dev-services-network` has been created.

Check if the network already exists:

```bash
docker network ls | grep dev-services-network
```

If `dev-services-network` does not appear, create it:

```bash
docker network create dev-services-network
```

## Start the Project

### 1. Pull the latest Mailpit image

Make sure you are using the latest version of the Mailpit image:

```bash
docker compose pull
```

### 2. Start the Mailpit service

```bash
docker compose up -d
```

### 3. Verify the Mailpit container

Check that the Mailpit container is running:

```bash
docker ps -a | grep -i mailpit
```

You should see output similar to:

```text
82c3b2d9a341   axllent/mailpit   "/mailpit"   9 months ago   Up 8 hours (healthy)   0.0.0.0:1025->1025/tcp, [::]:1025->1025/tcp, 0.0.0.0:8025->8025/tcp, [::]:8025->8025/tcp   mailpit
```

You can also verify the service status using:

```bash
docker compose ps
```

### 4. Verify the Docker network

Make sure the Mailpit container is connected to the `dev-services-network` network:

```bash
docker network inspect dev-services-network --format '{{range .Containers}}{{.Name}}{{"\n"}}{{end}}'
```

The output should include:

```text
mailpit
```

## Access Mailpit

Once the service is running, open the Mailpit web interface:

[http://localhost:8025](http://localhost:8025/)

### Ports

| Port   | Purpose        |
| ------ | -------------- |
| `1025` | SMTP           |
| `8025` | Mailpit Web UI |
