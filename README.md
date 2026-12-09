<div align="center">

# RopeIQ — Eurocode-Validated Aerial Ropeway Alignment Optimizer

**DEM + two station coordinates to permit-grade aerial ropeway alignment, 3D digital twin, BOM, and CAPEX in under 15 seconds.**

<p>
  <img src="https://img.shields.io/badge/Status-In_Production_%28Systemd_%2B_Cloudflare_Tunnel%29-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
  <a href="https://web-steel-eight-25.vercel.app"><img src="https://img.shields.io/badge/Live_Portal-Visit-0891b2?style=for-the-badge" alt="Live Portal" /></a>
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `Autonomous-Ropeway-Alignment`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `Autonomous-Ropeway-Alignment-core`.

## Overview

RopeIQ: Eurocode-validated autonomous aerial ropeway alignment optimizer — catenary mechanics, multi-objective optimization, 3D twin, DXF/LandXML/KML export, and CAPEX dossier. Public docs & updates.

## Key Capabilities

- **Validated Against 19 Real Installations**: Benchmarked across 6 system archetypes on 5 continents (including Aiguille du Midi 0.6%, Zugspitze 2.7%, Whistler Peak2Peak 7.2%).
- **Zero-Error Catenary Mechanics**: Validated to 0.00% against textbook sag, length, and tension references.
- **Multi-Standard Safety Envelope**: EN 12929-1 clearance, EN 1991-1-4 wind, ISO 12494 ice, EN 1993-1-1 tower buckling, and ANSI B77.1 live-load checks.
- **Four-Optimizer Benchmark**: Head-to-head DEAP GA, pymoo NSGA-II, stable-baselines3 PPO, and scikit-learn RSM surrogate.
- **Engineering & Enterprise Exports**: DXF, LandXML, Google Earth KML, interactive 3D twin, BOM, CAPEX permit dossier, JWT/RBAC audit logging, and Postgres PITR backups.

## High-Level Architecture

```mermaid
flowchart LR
  Inputs["Station Coordinates + Copernicus GLO-30 DEM"] --> Opt["Multi-Objective Optimizer (GA / NSGA-II / PPO / Surrogate)"]
  Opt --> Physics["Catenary & Eurocode Envelope Solver"]
  Physics --> Twin["3D PyVista Digital Twin & Web Viewer"]
  Physics --> Exports["DXF · LandXML · KML · BOM & CAPEX Dossier"]
```

## Technology Stack

| Component / Technology |
|---|
| `Python` |
| `FastAPI` |
| `PostgreSQL` |
| `PyVista` |
| `Copernicus GLO-30 DEM` |
| `DEAP / pymoo / SB3` |
| `Next.js` |
| `Docker` |

## Latest Updates

### Production Hardening & CDN Case Studies (2026-11-16)
- Deployed production systemd service behind Cloudflare Tunnel with Postgres PITR verified restore.
- Bundled 19-installation validation case-study assets and normalized web/API scheme handling.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
