# GitLab Self-Hosted Setup

Complete guide for setting up GitLab Community Edition on a Debian 12 VPS with SSL/TLS, reverse proxy, and GitLab Runner. Current instance can be found [here](https://gitlab.svenahrens.me/)

![Running GitLab instance](images/gitlab.png)

## Overview

This repository documents my GitLab CE self-hosted installation including:
- Docker-based GitLab deployment
- Nginx reverse proxy with SSL/TLS (Let's Encrypt)
- GitLab Runner configuration
- Security considerations

## Architecture
- **Nginx**: Handles SSL/TLS termination and acts as reverse proxy
- **GitLab**: Runs in Docker on port 8929 (HTTP only, internal)
- **GitLab Runner**: Executes CI/CD jobs

## Installation Steps

### 1. Docker Installation
Follow official Docker documentation:
[Install Docker on Debian](https://docs.docker.com/engine/install/debian/)

### 2. GitLab CE Installation
Follow official GitLab Docker documentation:
[GitLab Docker Installation](https://docs.gitlab.com/ee/install/docker.html)

### 3. GitLab CE Configuration

See [`configs/gitlab/gitlab.rb`](configs/gitlab/gitlab.rb)

**Key points:**
- Change external_url to https
- Make sure nginx port is 80
- set nginx "listen_https" to false

Apply changes:
```bash
gitlab-ctl reconfigure
```

### 4. Nginx Reverse Proxy Configuration

See [`configs/nginx/gitlab-reverse-proxy.conf`](configs/nginx/gitlab-reverse-proxy.conf)

**Key points:**
- Port 80 redirects to HTTPS
- SSL certificates managed by Let's Encrypt
- Proxy passes to GitLab on `127.0.0.1:8929`

Enable the config:
```bash
ln -s /etc/nginx/sites-available/gitlab /etc/nginx/sites-enabled/
nginx -t
systemctl reload nginx
```

### 5. SSL/TLS Setup with Let's Encrypt

Install certbot:
```bash
apt install certbot python3-certbot-nginx
```

Obtain certificate:
```bash
certbot --nginx -d gitlab.example.com
```

Certbot automatically configures Nginx and sets up auto-renewal.

### 6. GitLab Runner Installation

GitLab Runner is **not** included by default and must be installed separately. Follow official Docker documentation:
[Install GitLab Runner](https://docs.gitlab.com/runner/install/linux-repository/)


You'll need:
- GitLab instance URL: `https://gitlab.example.com`
- Registration token (from GitLab UI: Admin → Runners)
- Executor type (e.g., `docker`, `shell`)