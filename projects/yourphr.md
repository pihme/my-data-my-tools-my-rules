---
name: YourPHR
slug: yourphr
category: Medical
license: GPL-3.0-only
open_source: true
type: Server
audience: enthusiast
url: https://yourphr.org/
repo: https://github.com/jwilleke/yourphr
source_url: https://github.com/jwilleke/yourphr/blob/main/LICENSE.md
checked: 2026-12-03
setup_steps: 3
setup_clarity: 4
setup_tested: 2026-12-03
note: Self-hosted personal health record for viewing and storing your own medical data.
summary: YourPHR is a self-hosted personal health record. You import FHIR R4 bundles exported from patient portals, or enter data by hand, and browse them in one web interface on your own server. It does not connect to electronic health record systems directly. It is a community-maintained continuation of Fasten OnPrem and is not affiliated with Fasten Health, Inc.
corporate_note: Not affiliated with Fasten Health, Inc. or its commercial Fasten Connect product, according to the README.
icon: assets/icons/yourphr.svg
icon_credit: YourPHR icon from the GPL-3.0 repository; used to identify the project
icon_source: https://github.com/jwilleke/yourphr/blob/main/frontend/src/assets/logo/yourphr-icon.svg
fireworks_image: assets/fireworks/cf-yourphr-b1.webp
fireworks_date: 2026-12
sources:
  - https://yourphr.org/
  - https://github.com/jwilleke/yourphr/blob/main/LICENSE.md
  - https://github.com/jwilleke/yourphr/blob/main/README.md
  - https://github.com/jwilleke/yourphr/blob/main/package.json
---
## Why it fits

YourPHR is licensed under the GNU GPL version 3 and runs as one Docker container with one data folder, so your health records stay on your own server. Importing records needs no account with the project.

## Getting started

Prerequisites (from the README):

- A host with Docker
- A folder for the data (`./data`), which is also what you back up
- Optional: database encryption keys in `data/.env`, which must exist before the first start and cannot be added later (the README explains this and the log warns about it)
- For TLS: a reverse proxy, because the container serves plain HTTP

Steps (the "Launch" section of the README, as checked):

1. Run the container with `docker run -d -p 9090:8080 -v ./data:/opt/yourphr/data ghcr.io/jwilleke/yourphr:3.2.0`.
2. Read the generated password of the `admin` account from `data/.admin_bootstrap_password`.
3. Open the web interface on port 9090 and log in as `admin`.

Watch out: the README pins version 3.2.0 while the latest release at the time of the test was 3.24.0; the newer image also started cleanly. The README says a Compose file is not shipped yet (issue #641), but its older "Manual Configuration" section still describes a `docker-compose.yml` and `.env` with hostname and IP settings, which is confusing. The image is large (about 1.4 GB).

Official instructions: <https://github.com/jwilleke/yourphr#-launch>

## Notes

Tested with YourPHR 3.2.0 on 2026-12-03: HTTP 200 about one second after the start, login worked and the dashboard showed with all categories empty. Importing records, connecting to sources through OAuth and backups were not tested. License: the repository LICENSE.md is the unmodified GNU GPL version 3 text, the README says YourPHR "remains GPL v3", and the `package.json` files list `GPL-3.0-only`; no "or later" grant was found. The project is a continuation of Fasten OnPrem, whose original authors are credited in the README. No trademark terms for the YourPHR name or icon were found.
