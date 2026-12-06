# HANDOVER — Coolify fork + agency server

**RULE (Sujon, 2026-12-07):** Work done on THIS repo gets written in THIS file, the same day —
what was done and the current state. No passwords or keys in this file, ever.

## Role of this repo
Sujon's frozen fork of Coolify (from coollabsio/coolify). Upstream updates are NEVER pulled (his order).

## Server (installed from the official script, 2026-12-07)
- AWS Lightsail ringreply-main — Sydney, $7/mo, 1 GB RAM / 2 vCPU / 40 GB SSD, Ubuntu 24.04
- IPv4 16.178.107.93, Running; swap 2 GB; firewall TCP 22/80/443/8000/6001 open
- Coolify v4.7.10 live at http://16.178.107.93:8000 — root account created by Sujon; localhost = Ready
- AWS blocked the $12 (2 GB) plan for this account; support case 179658716900864 filed to unlock it
- Planned panel domain: panel.thealgorithmai.com
- Panel rule (Sujon): auto-update OFF, no update wording shown

## Log
- 2026-12-07 — Fork created (code untouched) — Zara
- 2026-12-07 — Coolify installed on ringreply-main; swap + firewall done; root account by Sujon — Zara + Sujon
- 2026-12-07 — DNS A records panel/chat/warmbly.thealgorithmai.com -> 16.178.107.93 added by Sujon in Cloudflare, verified live by Zara (DoH) — Sujon + Zara
- 2026-12-07 — Panel domain set by Sujon (Settings > URL = https://panel.thealgorithmai.com, HTTP->HTTPS redirect Enabled); Zara verified live: HTTPS 302 to login with a valid SSL certificate — Sujon + Zara
- 2026-12-07 — Static IP ringreply-main-ip attached by Zara: 16.178.107.93 (replaces dynamic 3.106.235.110); instance Running, status checks Passed. DNS records must be re-pointed to the new IP. — Zara
- 2026-12-07 — DNS re-pointed to static IP 16.178.107.93 by Sujon; Zara verified: all 3 records resolve to the static IP, panel HTTPS live again (302 to login) — Sujon + Zara

## Planned (Sujon, 2026-12-07)
- Update safety gate: no update may run without admin approval; even an accidental click must ask for email confirmation first. This needs a code change in this fork + self-built panel image — do it BEFORE the first client goes live. Until then: auto-update OFF, single admin account, email alerts ON.
- 2026-12-07 — Panel sign-in via Secure Vault login OK (saved by Sujon). Settings > Updates: Automatic updates Enabled -> Disabled, verified saved after hard reload. No separate check-for-updates toggle exists (Check frequency cron + Check Now button left untouched). Dashboard: localhost Ready, no projects yet. — Zara