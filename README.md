# Uptime

Checks from GitHub, outside our own server, whether our sites are up. It uses [Upptime](https://upptime.js.org).

## Live status: <!--live status--> **🟩 All systems operational**

<!--start: status pages-->
<!--end: status pages-->

- The check runs about every 5 minutes. GitHub can be late by several minutes when it is busy.
- When a site is down, an [issue](https://github.com/Dcodem/uptime/issues) opens and GitHub emails the people in `assignees`. It closes when the site is back.
- To check another site, add it to `sites` in [.upptimerc.yml](.upptimerc.yml). This repository is public, and so is that list.
- The template's own setup and update jobs are removed, because they need a personal access token. To update Upptime, change its version in `.github/workflows`.
