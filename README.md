<div align="center">

# RopeIQ — Eurocode-Validated Aerial Ropeway Alignment Optimizer

**DEM + two station coordinates to permit-grade aerial ropeway alignment, 3D digital twin, BOM, and CAPEX in under 15 seconds.**

<p>
  <img src="https://img.shields.io/badge/Domain-Geospatial_Civil_Engineering-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-In_Production_%28Systemd_%2B_Cloudflare_Tunnel%29-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
  <a href="https://web-steel-eight-25.vercel.app"><img src="https://img.shields.io/badge/Live_Portal-Visit-0891b2?style=for-the-badge" alt="Live Portal" /></a>
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `Autonomous-Ropeway-Alignment`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `Autonomous-Ropeway-Alignment-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Early-stage feasibility and permit-grade alignment for aerial passenger ropeways (gondolas, bicable, tricable, and aerial tramways) traditionally require weeks of manual profile iterations across DEMs, catenary sag equations, wind/ice envelopes, and tower buckling checks before a credible CAPEX estimate exists.

### The Solution
**RopeIQ (`Autonomous-Ropeway-Alignment`)** takes a Copernicus GLO-30 DEM and two station coordinates and synthesizes a Eurocode-validated aerial ropeway alignment in under 15 seconds on a laptop—generating tower placements, catenary sag/tension curves, DXF, LandXML, Google Earth KML, interactive PyVista 3D digital twins, BOMs, and permit-ready CAPEX dossiers.

### Key Capabilities
- **Validated Against 19 Real Installations**: Benchmarked across 6 system archetypes on 5 continents (including Aiguille du Midi 0.6%, Zugspitze 2.7%, Whistler Peak2Peak 7.2%).
- **Zero-Error Catenary Mechanics**: Validated to 0.00% against textbook sag, length, and tension references.
- **Multi-Standard Safety Envelope**: EN 12929-1 clearance, EN 1991-1-4 wind, ISO 12494 ice, EN 1993-1-1 tower buckling, and ANSI B77.1 live-load checks.
- **Four-Optimizer Benchmark**: Head-to-head DEAP GA, pymoo NSGA-II, stable-baselines3 PPO, and scikit-learn RSM surrogate.
- **Engineering & Enterprise Exports**: DXF, LandXML, Google Earth KML, interactive 3D twin, BOM, CAPEX permit dossier, JWT/RBAC audit logging, and Postgres PITR backups.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Real-World Validation** | `18/18 installations (±15% span)` | Benchmarked across 6 archetypes on 6 continents (Aiguille du Midi 0.6%, Zugspitze 2.7%, Whistler Peak2Peak 7.2%) |
| **Catenary Physics Accuracy** | `0.00% error` | Validated on sag, cable length, and tension against three textbook references |
| **Runtime Latency** | `< 15 seconds` | Station coordinates + DEM to full alignment, exports, and CAPEX summary |
| **Test Coverage** | `1,136+ / 157 pytest suite` | CI-gated numerical, structural, RBAC, and API verification on every push |
| **Production Posture** | `Live behind Cloudflare Tunnel` | Systemd service with PostgreSQL PITR and verified restore drills |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  Inputs["Station Coordinates + Copernicus GLO-30 DEM"] --> Opt["Multi-Objective Optimizer (GA / NSGA-II / PPO / Surrogate)"]
  Opt --> Physics["Catenary & Eurocode Envelope Solver"]
  Physics --> Twin["3D PyVista Digital Twin & Web Viewer"]
  Physics --> Exports["DXF · LandXML · KML · BOM & CAPEX Dossier"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant User as Engineer (Next.js Web)
  participant API as FastAPI Service (JWT/RBAC)
  participant DEM as Copernicus GLO-30 DEM
  participant Opt as Optimizer (GA/NSGA-II/PPO)
  participant Code as Eurocode & Catenary Solver
  User->>API: Post Station A/B coordinates + archetype
  API->>DEM: Sample terrain corridor & exclusion zones
  DEM-->>Opt: Elevation profile & span bounds
  Opt->>Code: Propose tower heights & locations
  Code-->>Opt: Return sag, tension, buckling & clearance penalties
  Opt-->>API: Optimal Pareto alignment + BOM + CAPEX
  API-->>User: Render 3D Twin + DXF/LandXML/KML downloads
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> CorridorIngest: Station Coordinates + Archetype
  CorridorIngest --> Optimizing: DEM Profile Ready
  Optimizing --> EnvelopeCheck: Candidate Tower Layout
  EnvelopeCheck --> Optimizing: Eurocode Violation
  EnvelopeCheck --> SnapshotSaved: All EN/ISO/ANSI Gates Pass
  SnapshotSaved --> Exported: DXF / LandXML / KML / CAPEX Dossier
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **Terrain & DEM Engine** | Copernicus GLO-30 Ingestion | Fetches elevation profiles, slope hazards, and clearance corridors along candidate alignments. |
| **Multi-Optimizer Core** | GA / NSGA-II / PPO / RSM | Head-to-head benchmarking of DEAP GA, pymoo NSGA-II, stable-baselines3 PPO, and scikit-learn RSM surrogate. |
| **Eurocode Envelope** | EN 12929 / 1991 / 1993 / ANSI B77.1 | Checks ground clearance, wind loading, ISO 12494 ice accretion, tower buckling, and live-load factors. |
| **CAD & GIS Exporters** | DXF · LandXML · KML · 3D Twin | Generates engineering-ready CAD/GIS deliverables alongside PyVista 3D scenes and BOM/CAPEX dossiers. |
| **Enterprise API** | FastAPI + Postgres PITR | JWT auth, RBAC, platform-owner role separation, immutable project snapshots, and audit logging. |

### Technology Stack
`Python` `FastAPI` `PostgreSQL` `PyVista` `Copernicus GLO-30 DEM` `DEAP / pymoo / SB3` `Next.js` `Docker`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **Catenary & 18-Installation Benchmark** | `Completed` | 0.00% catenary reference error and 18/18 real-world validation. |
| **4-Optimizer Benchmark & Eurocode Suite** | `Completed` | GA, NSGA-II, PPO, and surrogate models compared under full EN/ISO envelope. |
| **Production Deployment & PITR Backups** | `Completed` | Running behind systemd + Cloudflare Tunnel with verified PostgreSQL PITR restores. |
| **Enterprise Outreach & Pilot Dossiers** | `Active` | Partnering with ropeway consultants for live corridor feasibility pilots. |

### Recent Release Notes

### Public Showcase (2026-12-09)
- Opened public product showcase, engineering documentation, and release tracker; core solver and production API remain private.

### Production Hardening & CDN Case Studies (2026-11-16)
- Deployed production systemd service behind Cloudflare Tunnel with Postgres PITR verified restore.
- Bundled 19-installation validation case-study assets and normalized web/API scheme handling.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Is there a live preview?</strong></summary>

Yes — visit https://web-steel-eight-25.vercel.app for the public interface.

</details>

<details>
<summary><strong>Why is the solver repository private?</strong></summary>

Commercial optimization weights, deployment scripts, and client corridor snapshots are maintained in `Autonomous-Ropeway-Alignment-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

