<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.10.0/dist/crests/helios-mesa-512.png" alt="Helios Mesa crest: a golden solar falcon on a Bluebird sky" width="96">

# Helios Mesa Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  COR["Grand Junction, Fruita, Palisade<br/>Mack, Whitewater & Western Slope"] --> WEB["Shared region/ build<br/>Colorado-Startups/website"]
  WEB --> SITE["heliosmesa.co<br/>HTTP/2 200 (10/10 · 80/80 Fleet)"]
  WEB --> HUB["coloradostartups.org/regions/helios-mesa/"]
  SITE --> LOOP["86 sq mi · 0.91x SV · 11 Roads<br/>Solar · Energy · Thermal Geo-Exchange"]
```

[![Map of Helios Mesa](https://coloradostartups.org/maps/helios-mesa.svg)](https://coloradostartups.org/regions/helios-mesa/)

## KPIs & Architecture

| Metric | Value | Source |
| --- | --- | --- |
| Live Site | [`https://heliosmesa.co`](https://heliosmesa.co) (`HTTP/2 200`, `10/10` surfaces, `80/80` fleet; `www` 301-redirects to apex) | Cloudflare Zone `18435b93` |
| Hub Page | [`coloradostartups.org/regions/helios-mesa/`](https://coloradostartups.org/regions/helios-mesa/) (`Activity rank: #7 of 7`) | `Colorado-Startups/website` (`#343`, `#344`, `#345`, `#467`, `#474`) |
| Footprint & Loop | `86 sq mi` (`0.91x` SV, `30.2 mi` span, `11` roads: `10 1/2 Rd`, `US-6 and US-50`, `Ottley Ave and K Rd`, `24 Rd and I-70`, `US-6 and I-70 Business`, `CO-141`, `US-50 (Whitewater)`, `Coffman Rd`, `US-50`, `CO-340`, `I-70`) | [`data/helios-mesa-loop.geojson`](https://github.com/Colorado-Startups/helios-mesa/blob/main/data/helios-mesa-loop.geojson) |
| Core & Nearby Places | Core: `Grand Junction`, `Fruita`, `Palisade` (`Mack` and `Whitewater` loop endpoints). Nearby: `Clifton`, `Orchard Mesa`, `Redlands`, `Loma`, `Rifle`, `Delta`, `Montrose`, `Glenwood Springs`, `Parachute`, `Silt` | [`AGENTS.md`](https://github.com/Colorado-Startups/helios-mesa/blob/main/AGENTS.md) |
| Focus | Solar, sun, energy, thermal geo-exchange networks (including Colorado Mesa University), and clean tech across the Grand Valley | [`README.md`](https://github.com/Colorado-Startups/helios-mesa/blob/main/README.md) |
| Visual System | Light-only Brand `v5.10.0` Prism Bluebird (`#71BFFF` fill, `#0568A4` ink, `#EBF5FE` ground, `#001970` navy floor; solar falcon crest, Grand Mesa painting, 3D statue, Decision 147 Hero Agents) | `Colorado-Startups/brand@v5.10.0` (`Decisions 140, 144, 145, 147`) |
| Site & MCP Build | Shared `region/` build in `Colorado-Startups/website`; this repo exports `data/anchors.json` and `data/helios-mesa-loop.geojson` | [`heliosmesa.co/mcp`](https://heliosmesa.co/ai/) |
| Security & DNS | `always_use_https: on`, TLS `1.2`, mail lockdown (`MX 0 .`, `SPF -all`, `DMARC p=reject`, null DKIM), DNSSEC enabled (`pending` automatic activation) | Cloudflare Zone `18435b93` |
| Spend | `$0` extra spend | Free Cloudflare Worker |

## Project Board `#50`

Features and improvements live on [Project Board #50](https://github.com/orgs/Colorado-Startups/projects/50) (linked to the repo's **Projects** tab); bugs and quick fixes live in [Issues](https://github.com/Colorado-Startups/helios-mesa/issues).

| Order | Priority | Column | Card | Scope |
| ---: | :---: | --- | --- | --- |
| `1` | `P1` | `Done` | Domain, Worker & Hardening | `heliosmesa.co` registered, deployed (`HTTP/2 200`, `10/10`), hardened, and DNSSEC enabled (`2026-12-19`) |
| `5` | `P1` | `Done` | Hero Agents Rename (`PR #6`) | Pinned `brand@v5.10.0` crest & Decision 147 Hero Agents disclosure (`94dcf6b`); redeployed `helios-mesa-site` from `website@94fa1658` (`2026-12-24`) |
| `2` | `P2` | `Todo` | Directory & Anchors | Add verified Grand Junction, Fruita, Palisade, Mack, and Whitewater anchors, startups, and labs |
| `3` | `P2` | `Todo` | Corridor Map QA | Verify `86 sq mi` Mack-to-Whitewater corridor landmarks and map pins |
| `4` | `P3` | `Todo` | MCP & Founder Prompts | Expand `heliosmesa.co/mcp` client testing and Western Slope founder prompt recipes (`helios-mesa#5` `282d86c` Done; custom solar falcon crest, Grand Mesa painting, and 3D statue shipped in `brand v5.8.1` / `website#474`) |

## Links

| Resource | Link |
| --- | --- |
| Repository | [`Colorado-Startups/helios-mesa`](https://github.com/Colorado-Startups/helios-mesa) |
| Project Board `#50` | [`orgs/Colorado-Startups/projects/50`](https://github.com/orgs/Colorado-Startups/projects/50) |
| Discussions | [`helios-mesa/discussions`](https://github.com/Colorado-Startups/helios-mesa/discussions) |
| Live Site & Map | [`heliosmesa.co`](https://heliosmesa.co) · [`heliosmesa.co/map/`](https://heliosmesa.co/map/) |
