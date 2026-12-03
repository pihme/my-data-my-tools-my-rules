---
name: Grocy
slug: grocy
category: Home
license: MIT
open_source: true
type: Server
audience: enthusiast
url: https://grocy.info/
repo: https://github.com/grocy/grocy
source_url: https://github.com/grocy/grocy/blob/master/LICENSE.md
demo: https://demo.grocy.info
demo_note: Public demo of the latest stable version, linked from the README; login not checked.
checked: 2026-12-03
setup_steps: 3
setup_clarity: 3
setup_tested: 2026-12-03
note: Self-hosted household manager for groceries, stock, recipes, chores and more.
summary: Grocy is a web-based household manager. It tracks what you have in stock and when it expires, builds shopping lists, stores recipes and meal plans, and keeps task, chore and battery schedules. It has a REST API and runs on a PHP web server with an SQLite database; the project itself does not ship a Docker image.
icon: assets/icons/grocy.svg
icon_credit: Grocy icon from the MIT-licensed repository; used to identify the project
icon_source: https://github.com/grocy/grocy/blob/master/public/img/icon.svg
fireworks_image: assets/fireworks/cf-grocy-b1.webp
fireworks_date: 2026-12
sources:
  - https://grocy.info/
  - https://github.com/grocy/grocy/blob/master/LICENSE.md
  - https://github.com/grocy/grocy/blob/master/README.md
  - https://hub.docker.com/r/linuxserver/grocy
  - https://github.com/patzly/grocy-android
---
## Why it fits

Grocy is a hobby project by Bernd Bestel, licensed under the MIT License, and runs on your own server with a local SQLite database, so your stock lists, recipes and household data stay with you.

## Getting started

Prerequisites (from the README and the image page):

- A host with Docker for the community image, or a PHP web server for the release zip
- A folder for the configuration and database

Steps (the community Docker image, as checked):

1. The README's "How to run using Docker" section only links to the community image `linuxserver/grocy`. Start it with that image's `docker run` command and a volume for `/config`.
2. Open the web interface in a browser; the first page request creates the database.
3. Log in with the documented default account `admin` with password `admin`.

Watch out: Grocy ships no Docker image or Compose file of its own; the image is maintained by the linuxserver.io community and is not from the Grocy project. Change the default `admin`/`admin` password right after the first login (the change was not part of our test). If the very first request is a scripted POST to `/login`, it returns HTTP 500 "no such table: migrations" until another page has been opened and has migrated the database; a browser user will not hit this. The upstream path, the release zip with a PHP web server, was not tested.

Official site: <https://grocy.info/>

Community Docker image: <https://hub.docker.com/r/linuxserver/grocy>

## Notes

Tested with Grocy 4.7.1 through the linuxserver image `v4.7.1-ls353` on 2026-12-03: the login page answered after about two seconds, login with the default account worked, the stock overview rendered and `/api/system/info` returned the version. The Windows "Grocy Desktop" app was not tested.

Companion app: Grocy Android by an independent author (GPL-3.0-or-later, <https://github.com/patzly/grocy-android>) is not part of this catalog and was not tested. License: the repository LICENSE.md is the MIT License, copyright Bernd Bestel. No trademark terms for the Grocy name or icon were found.
