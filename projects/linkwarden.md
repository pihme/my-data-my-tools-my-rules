---
name: Linkwarden
slug: linkwarden
category: Files
license: AGPL-3.0-only
open_source: true
type: Server
audience: enthusiast
url: https://linkwarden.app/
repo: https://github.com/linkwarden/linkwarden
source_url: https://github.com/linkwarden/linkwarden/blob/main/LICENSE.md
checked: 2026-12-03
setup_steps: 4
setup_clarity: 4
setup_tested: 2026-12-03
note: Self-hosted bookmark manager that saves a copy of each page and lets you read and annotate it.
summary: Linkwarden is a self-hosted bookmark manager. You collect links into collections, and it keeps a copy of each page as a screenshot and PDF so the content stays readable if the original disappears. It has a reader view with highlights and notes, full-text search through Meilisearch, and sharing and collaboration with other users. It runs as a Docker Compose stack of the app, PostgreSQL and Meilisearch.
corporate_note: The project also sells a hosted Cloud subscription, whose subscription fees, per the README, support hosting and development; the self-hosted version is the AGPL-3.0 code in the repository.
fireworks_image: assets/fireworks/cf-linkwarden-b1.webp
fireworks_date: 2026-12
sources:
  - https://linkwarden.app/
  - https://github.com/linkwarden/linkwarden/blob/main/LICENSE.md
  - https://github.com/linkwarden/linkwarden/blob/main/README.md
  - https://github.com/linkwarden/linkwarden/blob/main/apps/web/package.json
  - https://docs.linkwarden.app/self-hosting/setup
  - https://linkwarden.app/tos
---
## Why it fits

Linkwarden is licensed under the GNU AGPL version 3 and is free to self-host. Your bookmarks and the saved copies of pages stay on your own server. The hosted Cloud subscription is optional and not needed to run it.

## Getting started

Prerequisites (from the official docs):

- A server with Docker and Docker Compose
- A text editor for the `.env` file
- Enough disk space for the saved pages; the app image alone is about 1.7 GB for v2.17.0

Steps (Docker Compose, from the self-hosting setup page):

1. Download `docker-compose.yml` and `.env.sample` from the repository and save the sample as `.env`.
2. Edit `.env` and set `NEXTAUTH_SECRET`, `MEILI_MASTER_KEY` and `POSTGRES_PASSWORD` to long random values of your own.
3. Start the stack with `docker compose up -d`.
4. Open the web interface on port 3000 and register; the first account becomes the administrator.

Watch out: on the first start the worker crashed once because Meilisearch was not listening yet, and `restart: always` brought it back after about 15 seconds, so the first log shows errors that go away by themselves. The sample Compose file publishes port 3000 on all interfaces and registration is open, so register your account first and restrict access if the server can be reached from the internet. There is no hint for generating the secrets; you have to make them up yourself.

Official setup docs: <https://docs.linkwarden.app/self-hosting/setup>

## Notes

Tested with Linkwarden v2.17.0 on 2026-12-03: the web interface came up, a user could register and log in, a link created through the API showed on the dashboard and was indexed in Meilisearch. The test ran on a box where Docker's user-defined networks drop container-to-container traffic, so the three containers shared one network namespace; that is a quirk of that host, and the unmodified Compose file is expected to work on a normal host. The browser extension, the mobile app, AI tagging and page archiving (screenshot and PDF) were not tested.

License: the repository LICENSE.md is the unmodified GNU AGPL version 3 text. No file we checked grants "or any later version" for the project, and `apps/web/package.json` lists `AGPL-3.0`, so the dossier uses AGPL-3.0-only. No logo is shown: the Linkwarden terms of service say its "trademarks and trade dress may not be used in connection with any product or service without the prior written consent of the Company".
