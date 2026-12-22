# Kivotos Online — deployment notes

This repository is a customized deployment starting point for Kazusa. It keeps the upstream application and Dockerfile intact and adds a Compose configuration for a persistent world volume.

## Local smoke test

1. Install Docker Desktop.
2. Copy `.env.example` to `.env`.
3. Replace `KAZUSA_OWNER_TOKEN` with a long random secret.
4. Run `docker compose up --build -d`.
5. Open `http://localhost:3000`.

Do not expose port 3000 directly to the public internet. Put a hosting provider's HTTPS proxy or a reverse proxy with TLS in front of it. The owner token is a credential.

## Cloud deployment

Use a Docker-capable host that supports persistent volumes. Configure the same environment variables from `.env.example` in the host's secret/environment settings, and attach persistent storage at:

`/app/apps/kazusa/world`

Set the public service port to `3000` and enable HTTPS. Keep the persistent volume when redeploying.

## AI provider

No provider key is included. Choose a provider in Kazusa's setup/settings flow, then store its key as a host secret (or use `KAZUSA_PROVIDER` and `KAZUSA_PROVIDER_KEY` where supported). Never commit API keys or the real `.env` file.

## Important

- This configuration has not been deployed or load-tested.
- Free hosting tiers may sleep, limit runtime, or lack persistent volumes. They are suitable for a trial, not a guaranteed always-on simulation.
- The included world URL is the Kivotos world source configured for this project; verify its current availability and compatibility during first boot.
