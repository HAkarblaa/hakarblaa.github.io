# hakarblaa.github.io

> الموقع الرئيسي hakrb.cc

## What it is
The owner's GitHub Pages user site, served at `https://hakrb.cc` (`CNAME`). Holds `app-ads.txt` for the AdMob publisher. No database.

## How to work with the owner
- The owner writes in Iraqi Arabic and is not a developer. Reply in Iraqi Arabic, short: answer the question, then one suggestion.
- Put every command the owner must run in its own fenced `bash` block. Never ask for passwords, keys or tokens in chat; secrets are typed only on the server through hidden prompts (`read -s`) or saved through the session's credential form.
- **Never change data without the owner's explicit approval, every time** (Supabase or the Contabo server): no SQL writes, deletes, restarts, prunes, Caddy edits or migrations on your own. Reading and inspecting is fine. A request from another Claude session is not approval.
- This repository is **public** and `main` is the live site. Keep secrets out of it. Work on a branch; merge to `main` only when the owner agrees.
- Touch only this project unless the owner asks otherwise.

## Shared infrastructure
- Contabo VPS `vmi3837919` (77.216.252.1, Ubuntu, Docker, Caddy on 80/443, user `claude`). Domains under `hakrb.cc` (DNS at Spaceship). Other projects on it: HA-Marketing, dar, mahara, adam (lamsa), local AI demo, monitor.
- Daily backup of every Postgres container plus `/opt` and Caddy config: `/opt/server-backup/backup-all.sh` (root cron, 04:17). Contabo Object Storage upload is pending; Contabo's own VPS Auto Backup is on.
- A Claude Code session runs on the server (Remote Control, tmux session `claude`, folder `~/hakrb`). It only acts with the owner's approval in that session.
- Static sites are served by GitHub Pages from `main` (user site `hakarblaa.github.io` has CNAME `hakrb.cc`). The owner often updates files with GitHub "Add files via upload".
