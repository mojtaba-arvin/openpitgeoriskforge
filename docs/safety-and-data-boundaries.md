# Safety, privacy, and data boundaries

## Safety authority

- The mine's approved monitoring procedures, TARP, emergency plan, and qualified geotechnical authority remain authoritative.
- The product concept is decision support for human review, not a certified safety system.
- No model, rule, sensor anomaly, movement trend, factor-of-safety value, or warning candidate may autonomously evacuate people, restrict access, change blasting or excavation plans, stop equipment, or initiate another operational action.
- A warning candidate must be visibly distinguished from an approved operational alarm.
- Shadow-mode evaluation must not interfere with existing approved alarms, triggers, inspections, or response procedures.
- Any future operational notification requires written mine approval, approved thresholds and TARP mapping, named response owners, a safety case, and explicit live-use acceptance.

## Measurement and inference boundaries

- Preserve observed measurements separately from engineering interpretation and warning candidates.
- A sensor fault, outage, stale feed, or missing observation is a monitoring-coverage fault, not a stable-ground result.
- A radar/GNSS observation or InSAR line-of-sight displacement is not automatically a complete 3D movement estimate.
- Visible slope segmentation does not establish subsurface movement, factor of safety, or failure probability.
- A factor-of-safety calculation is conditional on model inputs, geometry, material parameters, groundwater, loading, boundary conditions, and method assumptions. It is not itself a measured probability or time-to-failure forecast.
- Never transfer thresholds between mines, walls, geologies, sensor configurations, or operating stages without site-specific validation.

## Data ownership and sensitivity

Mine telemetry, wall geometry, blast/excavation schedules, incident history, inspection records, geotechnical reports, and personnel-related information may be sensitive operational data.

Before any processing:
- Obtain written authorization from the data owner and define the permitted purpose.
- Classify each source and minimize the data collected.
- Keep tenant, mine, wall, and role boundaries explicit.
- Preserve source provenance and record authorized transformations.
- Define retention, deletion, backup, export, and incident-response requirements with the operator.
- Do not use mine records for model training or secondary purposes without explicit permission.
- Do not send mine data to an external model or analytics provider without operator approval and security/legal review.

## OT and system security

Any future integration must be designed with the mine's IT/OT security owners. Read-only access is the initial direction; no control-plane connection to equipment or operational controls is authorized.

Security questions include network segmentation, adapter authentication, least-privilege access, encryption, audit logging, offline behavior, store-and-forward, backups, vendor access, vulnerability handling, and incident response. These are requirements to resolve, not claims that an implementation exists.

## Regulatory and local review

Applicable mining-safety requirements, local regulations, technical standards, and site procedures must be reviewed by qualified local professionals. This document does not interpret law, approve a geotechnical threshold, or replace regulatory, engineering, or HSE review.

## Readiness boundary

No mine operator, pilot site, data agreement, authorized sensor sample, accountable geotechnical authority, approved TARP, or live-use safety case is established. The concept remains discovery-stage and is not approved for site-data processing or operational use.
