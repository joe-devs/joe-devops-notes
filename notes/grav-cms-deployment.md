# Grav CMS Deployment

## Purpose

This note documents the old Grav portfolio deployment on the VPS.

## Confirmed Environment

- VPS Provider: Hostinger KVM1
- OS: Rocky Linux 10.1
- Reverse Proxy: Caddy
- Grav path: /srv/portfolio

## Current Role

The Grav site is the old portfolio version.

It is not the current main portfolio.

The current main portfolio is served from:

- https://joe-dev.cloud

## Current Route

The old Grav portfolio is currently published at:

- https://vcard.joe-dev.cloud

## Deployment Location

The Grav deployment is stored in:

- /srv/portfolio

## Reverse Proxy

The Grav site is routed through Caddy.

Caddy handles public HTTPS access and forwards traffic to the Grav service.

## Common Commands

Go to the Grav directory:

- cd /srv/portfolio

Check service status:

- docker compose ps

Start the service:

- docker compose up -d

Restart the service:

- docker compose restart

View logs:

- docker compose logs -f

Stop the service:

- docker compose down

## Troubleshooting Checklist

If the Grav site does not open:

- Check that the Grav container is running.
- Check that Caddy is running.
- Check the route in the Caddyfile.
- Check that the domain points to the VPS.
- Check that HTTP and HTTPS are allowed in firewalld.
- Check Docker Compose logs.
- Check Caddy logs.

## Notes

This file documents the current old Grav portfolio deployment only.

It does not document any new Grav changes or future CMS work.
