# Bitwarden on Google Cloud Docker Image - Caddy

This is the proxy container repository for the [Bitwarden self-hosted on Google Cloud for Free](https://github.com/dadatuputi/bitwarden_gcloud) project.

## Image tags

Follow the major tag, for example `ghcr.io/dadatuputi/bwgc_caddy:1`. It moves only to a compatible release or to a nightly security rebuild of one.

The `:master` tag, which bitwarden_gcloud deployments older than v3.1.0 use, keeps getting nightly security rebuilds until **June 30, 2027**, then stops. Move to `:1` before then; see [Updating Your Deployment](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Updating-Your-Deployment).

## Changes

Base Image: `caddy:2-alpine`

Changes to Base Image: Add tzdata package so timezone is set using `TZ` env variable
