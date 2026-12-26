# Capability scope and non-goals

## Candidate capabilities

These are product hypotheses for discovery, not claims of implemented functionality.

| Area | Candidate capability | Boundary |
|---|---|---|
| Site context | Represent a mine, pit, wall, bench, and monitoring zone for review | No mine/site model or schema is selected |
| Sensor inventory | Record authorized instrument identity, location, calibration, and maintenance context | Only the operator's approved inventory may be used |
| Observation review | Inspect time-stamped readings with units, spatial reference, quality, and provenance | Preserve raw values and uncertainty; do not silently normalize away faults |
| Sensor health | Surface missing, stale, frozen, reset, drifting, or out-of-calibration sources | A missing feed is a coverage fault, never evidence of stability |
| Context review | Relate observations to rainfall, blasting, excavation, dewatering, inspections, and surveys | Context must be sourced and time/location bounded; do not infer events |
| Baseline comparison | Compare observations with an applicable wall/zone baseline | Baselines are site-specific and require requalification after material changes |
| Trend review | Explore persistence, velocity, acceleration, change, and cross-sensor consistency | Any method, threshold, and uncertainty treatment remains undecided |
| Warning candidates | Present evidence for qualified human review in shadow mode | No operational alarm or automated action |
| Review traceability | Record authorized review outcomes and their supporting evidence | No approval authority or workflow is defined until the mine appoints owners |

## Explicit non-goals

- General landslide prediction or a generic earth-observation dashboard.
- Mine production planning, stockpile measurement, or production-progress management.
- CCTV-based worker, vehicle, or general hazard detection.
- Replacement of local monitoring instruments, inspections, approved geotechnical methods, or emergency procedures.
- Autonomous evacuation, access restriction, blasting/excavation changes, machinery control, or work stoppage.
- Unqualified claims of failure probability, time-to-failure, or certified slope safety.
- Cross-mine transfer of thresholds without site-specific validation.
- Treating segmentation labels, isolated anomalies, or synthetic data as proof of geotechnical instability.

## Decision boundaries

The following decisions are intentionally open: sensor vendors and interfaces, numerical analysis methods, data architecture, schemas, API/event contracts, alert thresholds, deployment and OT topology, retention periods, commercial model, and distribution format. This repository does not establish an implementation commitment.

## Readiness boundary

The concept remains at discovery stage. A named mine operator, accountable geotechnical engineer, HSE authority, authorized representative data, current site procedure, acceptance criteria, and written approval are prerequisites before a pilot or implementation is considered.
