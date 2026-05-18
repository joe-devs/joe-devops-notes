# Portainer Deployment

## Purpose

This note documents the current Portainer deployment on the VPS.

## Confirmed Environment

- VPS Provider: Hostinger KVM1
- OS: Rocky Linux 10.1
- Runtime: Docker + Docker Compose
- Reverse Proxy: Caddy
- Portainer path: /srv/portainer
- Portainer image: portainer/portainer-ce:lts
- Container name: portainer

## Current Route

Portainer is currently published at:

- https://portainer.joe-dev.cloud

## Protection

Portainer is behind Caddy.

Caddy Basic Auth is enabled before reaching the Portainer login page.

Portainer also has its own login system.

## Deployment Location

Portainer files are stored in:

- /srv/portainer

## Reverse Proxy

Portainer is routed through Caddy using the main reverse proxy setup.

Caddy handles HTTPS and forwards traffic to the Portainer container.

## Current Status

Portainer was installed and opened successfully.

The Portainer password was changed after setup.

## Common Commands

Go to the Portainer directory:

- cd /srv/portainer

Check Portainer service:

- docker compose ps

Start Portainer:

- docker compose up -d

Restart Portainer:

- docker compose restart

View logs:

- docker compose logs -f

Stop Portainer:

- docker compose down

## Troubleshooting Notes

During setup, Portainer showed the new installation timeout message.

The fix was to restart the Portainer container and continue setup.

## Troubleshooting Checklist

If Portainer does not open:

- Check that the Portainer container is running.
- Check that Caddy is running.
- Check the Caddy route.
- Check that Portainer and Caddy can communicate through Docker networking.
- Check Caddy Basic Auth credentials.
- Check Portainer login credentials.
- Check Portainer logs.
- Check Caddy logs.

## Notes

This file documents the current Portainer deployment only.

It does not include future Portainer automation or backup work.
