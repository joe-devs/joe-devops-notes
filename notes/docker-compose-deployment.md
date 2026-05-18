# Docker Compose Deployment

## Purpose

This note documents how Docker Compose is currently used in the VPS portfolio project.

## Confirmed Environment

- VPS Provider: Hostinger KVM1
- OS: Rocky Linux 10.1
- Runtime: Docker + Docker Compose
- Main services path: /srv
- Apps path: /srv/apps

## Current Service Directories

The current server structure includes:

- /srv/caddy
- /srv/portainer
- /srv/portfolio
- /srv/apps/vcard-portfolio
- /srv/apps/joe-devops-notes
- /srv/backups

## Current Docker Services

The current portfolio VPS uses Docker-based services including:

- caddy
- vcard-portfolio
- portfolio
- portainer

## Docker Network

A shared Docker network named `web` is used for services that need to be reached by Caddy.

Caddy uses this network to route traffic to the correct internal service.

## Deployment Style

The current deployment style is:

- Keep each service in its own directory.
- Use Docker Compose to manage each service.
- Keep public access behind Caddy.
- Use domain or subdomain routing instead of exposing app containers directly.

## Common Commands

Check running containers:

- docker ps

Go to a service directory:

- cd /srv/caddy
- cd /srv/portainer
- cd /srv/portfolio
- cd /srv/apps/vcard-portfolio

Check Compose status:

- docker compose ps

Start a service:

- docker compose up -d

Restart a service:

- docker compose restart

View service logs:

- docker compose logs -f

Stop a service:

- docker compose down

## Notes

This file documents the current Docker Compose usage in this VPS project.

It does not include untested services or future planned deployments.
