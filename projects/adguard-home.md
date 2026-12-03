---
name: AdGuard Home
slug: adguard-home
category: Server
license: GPL-3.0-only
open_source: true
type: Server
audience: enthusiast
url: https://adguard.com/en/adguard-home/overview.html
repo: https://github.com/AdguardTeam/AdGuardHome
source_url: https://github.com/AdguardTeam/AdGuardHome/blob/master/LICENSE.txt
checked: 2026-12-03
setup_steps: 4
setup_clarity: 4
setup_tested: 2026-12-03
note: DNS server for your network that blocks ads and trackers for every device using it.
summary: AdGuard Home is a DNS server that blocks ads and trackers for every device in your network that uses it. It has a web interface with statistics, a query log, block lists and custom filtering rules, and can also serve as DHCP server. It supports encrypted DNS upstreams (DNS-over-HTTPS, DNS-over-TLS, DNSCrypt) and can itself serve DNS-over-HTTPS and DNS-over-TLS. It runs as a single program or as a Docker container.
corporate_note: Copyright holder and trademark owner is AdGuard Software Ltd., which also sells other AdGuard products; AdGuard Home itself is the free GPL-3.0 code in the repository.
fireworks_image: assets/fireworks/cf-adguard-home-b1.webp
fireworks_date: 2026-12
sources:
  - https://adguard.com/en/adguard-home/overview.html
  - https://github.com/AdguardTeam/AdGuardHome/blob/master/LICENSE.txt
  - https://github.com/AdguardTeam/AdGuardHome/blob/master/README.md
  - https://hub.docker.com/r/adguard/adguardhome
  - https://adguard.com/en/terms-and-conditions.html
---
## Why it fits

AdGuard Home is licensed under the GNU GPL version 3 and runs on your own hardware, so the DNS queries of your devices go through a server you control. Which upstream DNS servers it asks is your choice.

## Getting started

Prerequisites (from the official docs):

- A Linux machine or Docker host that is always on, ideally with a fixed IP address
- Port 53 free: on many Linux hosts systemd-resolved already uses it and must be reconfigured first (the docs link to a section on this)
- A browser to run the setup wizard

Steps (the Docker Hub instructions, as checked):

1. Start the container with the documented `docker run` command, with volumes for the work and configuration folders.
2. Open the setup wizard on port 3000.
3. Complete the wizard: choose the admin user and the ports for the web interface and DNS.
4. Log in to the dashboard on the port you chose.

After that, point your router's DHCP settings, or single devices, at the AdGuard Home address as DNS server; this last step was not tested. The README also describes an installer script (`curl | sh`), which was not run.

Watch out: the documented `docker run` publishes many ports on all interfaces, including 53, 67/68, 80, 443, 853 and 5443; limit them to the ones you need and to your local network. After the wizard the admin interface moves from port 3000 to the chosen port, which is easy to miss if you only published 3000. In our test the very first query right after saving a custom rule still got an answer from upstream; later queries were blocked.

Official docs: <https://hub.docker.com/r/adguard/adguardhome>

## Notes

Tested with AdGuard Home v1.0.1 on 2026-12-03: the wizard answered immediately, DNS queries resolved through the default upstream, and a custom rule answered `0.0.0.0` and `::` and showed up in the query log and the blocked count. For the test the ports were bound to 127.0.0.1 only and the wizard was completed through the same API call it uses. DHCP, encrypted DNS, per-client settings, block list updates and real devices were not tested. License: the repository LICENSE.txt is the unmodified GNU GPL version 3 text; no file we checked grants "or any later version" for the project, so the dossier uses GPL-3.0-only. No logo is shown: the AdGuard media-kit terms allow its logos only for informational, non-commercial or personal use, unmodified, with the notice "© Adguard Software Ltd." and "not duplicated or stored on other networked computers or published in other media", and give no permission for AdGuard Home's logo on other sites.
