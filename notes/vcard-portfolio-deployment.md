# vCard Portfolio Deployment

## Purpose

This note documents the current main portfolio website deployed on the VPS.

## Confirmed Environment

- VPS Provider: Hostinger KVM1
- OS: Rocky Linux 10.1
- Runtime: Docker + Docker Compose
- Reverse Proxy: Caddy
- Main domain: joe-dev.cloud
- App path: /srv/apps/vcard-portfolio

## Current Role

The vCard portfolio is the current main portfolio website.

It is published at:

- https://joe-dev.cloud

## Deployment Location

The project files are stored in:

- /srv/apps/vcard-portfolio

## Reverse Proxy

The site is routed through Caddy.

Caddy receives public HTTPS traffic and forwards it to the vCard portfolio container.

## Current Website Content

The current portfolio content was customized for a Junior DevOps profile.

Current main sections include:

- Header: Joe Ed / Junior DevOps Engineer
- About: Junior DevOps Engineer in training
- What I'm Doing
- Tools & Platforms
- Resume
- Education
- Projects
- Skills
- Portfolio
- Notes
- Contact

## What I'm Doing Section

The current focus areas include:

- Linux
- Docker
- AWS
- CI/CD
- Monitoring
- VPS Projects

## Portfolio Section

The Portfolio section includes project cards with:

- Live Demo button
- GitHub Repo button

## Notes Section

The Notes section is designed to load Markdown notes from GitHub raw files.

The expected raw URL format is:

- https://raw.githubusercontent.com/joe-devs/joe-devops-notes/main/notes/<file>.md

## Contact Section

The Contact section is currently used without a contact form.

## Common Commands

Go to the project directory:

- cd /srv/apps/vcard-portfolio

Check service status:

- docker compose ps

Start the service:

- docker compose up -d

Rebuild and start the service:

- docker compose up -d --build

Restart the service:

- docker compose restart

View logs:

- docker compose logs -f

Stop the service:

- docker compose down

## Troubleshooting Checklist

If the main portfolio does not open:

- Check that the vCard portfolio container is running.
- Check that Caddy is running.
- Check the Caddy route for joe-dev.cloud.
- Check that the domain points to the VPS.
- Check that HTTP and HTTPS are allowed in firewalld.
- Check Docker Compose logs.
- Check Caddy logs.

## Notes

This file documents the current deployed vCard portfolio only.

It does not include future design changes or future portfolio features.
