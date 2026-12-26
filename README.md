# OpenPitGeoRiskForge

**Discovery-stage concept for open-pit slope-stability monitoring and geotechnical decision support.**

OpenPitGeoRiskForge is a proposed, site-specific workspace for bringing mine-authorized slope-monitoring observations and operational context together. It is intended to help qualified geotechnical and HSE professionals review ground-movement trends, sensor health, uncertainty, and evidence-backed warning candidates.

<text>**Current status:** discovery and product-boundary documentation only. This concept is not approved for implementation, site-data processing, operational alerts, or autonomous actions. No mine operator, pilot site, accountable geotechnical authority, approved TARP, or validated acceptance protocol is confirmed.</text>

## The problem

Open-pit monitoring information can be distributed across slope radar, GNSS and prisms, extensometers, inclinometers, piezometers, rainfall systems, surveys, inspections, and operational records such as blasting, excavation, and dewatering. Understanding a change requires more than displaying a sensor value: the observation must be checked for quality, located in the correct wall or monitoring zone, interpreted with its context, and reviewed by the responsible professionals.

The product concept is to make that evidence easier to inspect without replacing existing instruments, approved procedures, or engineering judgment.

## Intended users

- Mine geotechnical engineers and geotechnical monitoring teams.
- Mine HSE and safety professionals who participate in approved review and response procedures.
- Survey and instrumentation technicians responsible for sensor installation, calibration, and maintenance.
- Mine operations stakeholders who need an authorized, reviewable picture of monitoring evidence.
- Mine IT/OT and data-governance owners responsible for access, security, and retention.

## Product boundary

The concept keeps three things distinct:

1. **Observed measurement:** a sensor or survey reports displacement, pore pressure, rainfall, or other evidence.
2. **Engineering analysis:** a qualified method evaluates stability using explicit geometry, material, groundwater, and loading assumptions.
3. **Warning candidate:** a versioned rule or analysis highlights a change for qualified human review under the mine's approved procedure.

A measured movement, anomaly score, InSAR velocity, or factor-of-safety result is not by itself a verified failure probability or time-to-failure forecast.

The initial concept is read-only and site-specific: sensor inventory and health, historical review, contextual evidence, and shadow-mode warning candidates. It is not an operational alarm system and does not execute mine actions.

## What remains undecided

No implementation architecture, data schema, API, sensor vendor, numerical method, deployment model, warning threshold, TARP mapping, commercial model, or distribution format is selected. Those decisions require a named operator, a real pilot workflow, authorized data, qualified site authorities, and explicit acceptance evidence.

## Documentation

- [Product overview](docs/product-overview.md)
- [Capability scope and non-goals](docs/capability-scope.md)
- [User journeys](docs/user-journeys.md)
- [Safety, privacy, and data boundaries](docs/safety-and-data-boundaries.md)
- [Competitive landscape](docs/competitive-landscape.md)
- [Naming status](docs/naming-status.md)
- [Product discovery questions](docs/product-discovery-questions.md)
- [Documentation index](docs/documentation-index.md)

## Engineering and repository governance

This repository retains its inherited engineering policies, automated checks, and agent guidance. See the [preserved engineering reference](docs/bootstrap-template-reference.md), [agent operating instructions](AGENTS.md), and [public Skill catalog](.agents/skills/README.md).

Privileged GitHub operations use the configured Gateway's Issue Inbox. A dedicated Gateway tool is not required: requests are submitted and read through the authenticated GitHub integration. A missing direct connector action is not a tooling blocker; it is a routing signal to inspect the configured Gateway. See [Gateway operation routing](docs/gateway-operation-routing.md).

The repository-local recovery contract remains in [Pending Work recovery](docs/architecture/pending-work-recovery.md). It governs engineering work in this repository; it does not define the proposed mine-monitoring product architecture.
