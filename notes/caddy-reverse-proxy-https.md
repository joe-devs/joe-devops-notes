# Caddy Reverse Proxy and HTTPS

## Purpose

This note documents the current Caddy reverse proxy setup for the VPS portfolio project.

## Confirmed Environment

- VPS Provider: Hostinger KVM1
- OS: Rocky Linux 10.1
- Domain: joe-dev.cloud
- Reverse Proxy: Caddy
- Caddy runs with Docker Compose
- Caddy path: /srv/caddy
- Shared Docker network: web

## Firewall

firewalld is enabled.

The currently opened services are:

- ssh
- http
- https

This allows:

- SSH access to the VPS
- HTTP traffic for web access and HTTPS certificate handling
- HTTPS traffic for secure public access

## Current Routing

Current Caddy routing:

- https://joe-dev.cloud -> vcard-portfolio
- https://vcard.joe-dev.cloud -> old Grav portfolio
- https://portainer.joe-dev.cloud -> Portainer

## Portainer Protection

Portainer is published behind Caddy.

It is also protected with Caddy Basic Auth before reaching the Portainer login page.

## Docker Network

Caddy uses the Docker network named `web`.

Apps that need to be reached through Caddy should be connected to the same network.

This allows Caddy to proxy traffic to containers by their internal Docker service or container name.

## Current Caddy Directory

Caddy is managed from:

- /srv/caddy

Expected files:

- docker-compose.yml
- Caddyfile

## Common Commands

Go to the Caddy directory:

- cd /srv/caddy

Check Caddy service:

- docker compose ps

Restart Caddy:

- docker compose restart

View Caddy logs:

- docker compose logs -f

Check running containers:

- docker ps

Check firewall services:

- sudo firewall-cmd --list-services

Check full firewall status:

- sudo firewall-cmd --list-all

## Troubleshooting Checklist

If a domain does not open:

- Check that DNS points to the VPS.
- Check that Caddy is running.
- Check that the target app container is running.
- Check that Caddy and the target app share the `web` network.
- Check that http and https are allowed in firewalld.
- Check the Caddyfile.
- Check Caddy logs.

## Notes

Caddy is the main public entry point for the portfolio VPS.

Application containers should stay behind Caddy unless there is a specific reason to expose them directly.
