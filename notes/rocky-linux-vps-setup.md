# Rocky Linux VPS Setup

## Purpose

This note documents the base VPS setup used for the DevOps portfolio project.

## VPS Information

- Provider: Hostinger
- Plan: KVM1
- OS: Rocky Linux 10.1
- Main domain: joe-dev.cloud

## Main Linux User

The main working user on the VPS is:

- joe

The user `joe` has sudo access.

SSH key login is configured for this user.

## Base Runtime

The VPS has the following runtime tools installed and working:

- Docker
- Docker Compose

Docker is used to run the portfolio services and supporting tools.

## Firewall

The server uses firewalld.

The required services are opened:

- ssh
- http
- https

This allows:

- SSH administration
- HTTP access
- HTTPS access

## Main Server Paths

The current `/srv` structure includes:

- /srv/apps
- /srv/backups
- /srv/caddy
- /srv/portainer
- /srv/portfolio

## Application Paths

Current application-related paths include:

- /srv/apps/vcard-portfolio
- /srv/apps/joe-devops-notes

## Reverse Proxy

Caddy is used as the reverse proxy.

Caddy is managed from:

- /srv/caddy

## Docker Network

A shared Docker network named `web` is used for services that are routed through Caddy.

## Current Published Services

The current published services are:

- https://joe-dev.cloud
- https://vcard.joe-dev.cloud
- https://portainer.joe-dev.cloud

## Useful Commands

Check OS version:

- cat /etc/rocky-release

Check current user:

- whoami

Check sudo access:

- sudo whoami

Check Docker:

- docker --version

Check Docker Compose:

- docker compose version

Check running containers:

- docker ps

Check firewalld services:

- sudo firewall-cmd --list-services

Check `/srv` structure:

- ls -lah /srv

## Notes

This file documents the current base setup of the VPS.

It only includes items that are part of the current server setup.
