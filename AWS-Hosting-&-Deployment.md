
# AWS Hosting & Deployment

## 1. Overview

Summit is hosted on **Amazon Web Services (AWS)** using a single Amazon Lightsail virtual private server (VPS). Docker Compose manages the containers, while GitHub Actions automates deployments from the GitHub repository to the server.

### Infrastructure Stack

| Component | Technology |
|---|---|
| Cloud provider | Amazon Web Services |
| Hosting | Amazon Lightsail |
| Operating system | Amazon Linux |
| Containerization | Docker |
| Container management | Docker Compose |
| Version control | GitHub |
| Continuous deployment | GitHub Actions |

**Deployed URL:** https://18-227-153-233.sslip.io
---

## 2. Infrastructure Architecture

The infrastructure consists of one Lightsail instance running multiple Docker containers.

```text
                  GitHub Repository
                         |
                         | git push
                         v
                    GitHub Actions
                         |
                         | SSH
                         v
                  AWS Lightsail
                Amazon Linux Server
                         |
                   Docker Compose
                         |
              +----------+----------+
              |                     |
              v                     v
           Caddy                 Containers
              |                     |
         Ports 80/443          Persistent Volumes
              |
              v
           Internet
```
---

## 3. AWS Lightsail Configuration

### 3.1 Instance Creation

An Amazon Lightsail instance was provisioned using the AWS Management Console.

| Setting | Configuration |
|---|---|
| Service | Amazon Lightsail |
| Instance name | `summit-demo` |
| Operating system | Amazon Linux |
| Memory | 4 GB |
| Networking | Dual-stack IPv4/IPv6 |
| Instance plan | $24/month at deployment |

### 3.2 Static IP Address

A static public IPv4 address was attached through the Lightsail **Networking** tab.

```text
18.227.153.233
```
---

## 4. Docker Compose Infrastructure

The Docker Compose configuration is maintained in GitHub:

[compose.backend.yaml](https://github.com/wpwilkes/summit/blob/sprint-three/compose.backend.yaml)

Docker Compose provides:

- Container creation and startup.
- Internal networking between containers.
- Environment variable configuration.
- Persistent storage through named volumes.
- Service dependency management.

### Starting Services

```bash
sudo docker compose \
  --env-file .env.production \
  -f compose.backend.yaml \
  up -d
```

The `-d` option starts the containers in detached mode.

### Building and Updating Services

```bash
sudo docker compose \
  --env-file .env.production \
  -f compose.backend.yaml \
  up -d --build
```

### Viewing Container Status

```bash
sudo docker compose \
  --env-file .env.production \
  -f compose.backend.yaml \
  ps
```

### Viewing Container Logs

```bash
sudo docker compose \
  --env-file .env.production \
  -f compose.backend.yaml \
  logs --tail=100
```

### Persistent Volumes

Docker named volumes preserve data independently of container recreation.

Normal deployments preserve these volumes.

The following command should not be used unless intentionally deleting persistent data:

```bash
docker compose down -v
```

The `-v` option removes named volumes declared in the Compose project.

---

## 6. DNS and HTTPS

### 6.1 DNS Configuration

The deployment uses [sslip.io](https://sslip.io/), a free DNS service that resolves hostnames containing IP addresses.

### 6.2 Caddy Reverse Proxy

Caddy runs inside a Docker container and handles public HTTP and HTTPS traffic.

Its configuration is stored in:

[Caddyfile](https://github.com/wpwilkes/summit/blob/sprint-three/Caddyfile)

Caddy is responsible for:

1. Accepting incoming connections on ports 80 and 443.
2. Automatically managing HTTPS certificates.
3. Forwarding requests to the appropriate internal services.
4. Serving static resources.

---

## 7. Environment Variables and Secrets

Environment configuration is stored in `.env.production` on the Lightsail instance.

This file contains sensitive configuration and is excluded from GitHub using `.gitignore`.

### Loading Environment Variables

Docker Compose reads the environment file using:

```bash
sudo docker compose \
  --env-file .env.production \
  -f compose.backend.yaml \
  up -d
```

Variables in the file can be referenced from `compose.backend.yaml`.

For example:

```yaml
environment:
  EXAMPLE_VARIABLE: ${EXAMPLE_VARIABLE}
```

An important distinction is that `.env.production` supplies variables for Compose substitution. Variables must still be explicitly passed into containers when required.

### Applying Configuration Changes

Running containers do not automatically reload modified environment variables.

The affected container must be recreated:

```bash
sudo docker compose \
  --env-file .env.production \
  -f compose.backend.yaml \
  up -d --no-deps --force-recreate server
```

---

## 8. GitHub Actions CI/CD

GitHub Actions automates deployment from GitHub to AWS Lightsail.

The workflow is stored in:

[GitHub Actions Workflow](https://github.com/wpwilkes/summit/tree/sprint-three/.github/workflows)

### 8.1 Workflow Triggers

The deployment workflow is configured for pushes to the following branches:

```yaml
on:
  push:
    branches:
      - develop

  workflow_dispatch:
```

### 8.4 GitHub Secrets and Variables

GitHub repository settings are located under:

**Settings → Secrets and variables → Actions**

The deployment uses:

| Name | Type | Purpose |
|---|---|---|
| `LIGHTSAIL_SSH_KEY` | Secret | SSH private key |
| `LIGHTSAIL_KNOWN_HOSTS` | Secret | Trusted server host key |
| `LIGHTSAIL_HOST` | Variable | Lightsail public IP |

The private SSH key is stored securely in GitHub rather than committed to the repository.

---

## 9. Deployment Automation

The deployment script is stored at:

[scripts/deploy-lightsail.sh](https://github.com/wpwilkes/summit/blob/sprint-three/scripts/deploy-lightsail.sh)

### Deployment Sequence

```text
Developer pushes to GitHub
            |
            v
GitHub Actions workflow starts
            |
            v
GitHub runner loads SSH credentials
            |
            v
SSH connection established
            |
            v
Deployment script executed on Lightsail
            |
            v
Source code updated from GitHub
            |
            v
Deployment artifacts built
            |
            v
Docker Compose configuration validated
            |
            v
Containers updated
            |
            v
Deployment status reported
```

### Manual Deployment

The same script can be invoked manually on the Lightsail server:

```bash
cd ~/summit
bash scripts/deploy-lightsail.sh
```

Using a common deployment script ensures that manual and automated deployments follow the same procedure.

---


