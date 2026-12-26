# Product overview

## One-sentence description

OpenPitGeoRiskForge is a discovery-stage concept for site-specific open-pit slope monitoring that brings mine-authorized sensor observations and operational context together for qualified geotechnical review.

## The problem

Monitoring data may come from different instruments and teams: slope radar, GNSS/prisms, extensometers, inclinometers, piezometers, rainfall gauges, surveys, drone observations, inspections, and geotechnical reports. Operational context such as blasting, excavation, dewatering, and geometry changes can affect interpretation. When these records are fragmented, reviewers must manually reconcile time, location, sensor health, calibration, and context before deciding whether a change deserves investigation.

The proposed product direction is an evidence workspace, not a replacement for monitoring equipment or professional judgment.

## Intended outcome

For a defined mine, wall, bench, and monitoring zone, authorized users should be able to review:
- What was observed, by which instrument, and when.
- Whether the source is fresh, calibrated, correctly located, and fit for interpretation.
- How the observation compares with an applicable historical baseline.
- Which operational or environmental events overlap the observation window.
- What uncertainty, missingness, and alternative explanations remain.
- Which warning candidates require a qualified person to review.

## Three distinct evidence layers

1. **Observation:** a sensor or survey reports a value with units, time, spatial reference, quality, and provenance.
2. **Engineering interpretation:** a qualified professional or approved method evaluates the observation under explicit assumptions.
3. **Warning candidate:** a site-governed rule or analysis flags evidence for human review.

These layers must not be collapsed into a single “risk score.” A sensor anomaly is not automatically ground movement; movement is not automatically instability; and an analysis result is not a probability or forecast unless independently defined and validated for that purpose.

## Initial product direction

The earliest useful scope is read-only acquisition and review for one authorized site and monitoring zone, followed by retrospective analysis and shadow-mode warning candidates. Any later move toward operational notification requires a separate site-approved safety case, thresholds, TARP mapping, response ownership, and written acceptance.

## Status and evidence limits

This repository currently records a product concept, not a delivered application. No customer, pilot mine, data agreement, named geotechnical authority, approved TARP, validated performance target, or live operational acceptance is established. This documentation does not authorize implementation, processing of mine data, or operational use.

## Intended audience

Primary users are mine geotechnical engineers and monitoring teams. HSE/safety professionals participate in the site's approved review process. Survey/instrumentation technicians maintain sensor identity and calibration. Mine IT/OT and data-governance owners control system access, security, retention, and data rights.

## Explicit non-goals

The concept does not certify slope safety, replace local radar/GNSS/prisms/piezometers or field inspections, autonomously evacuate personnel, restrict access, change blast or excavation plans, stop equipment, or replace a mine's approved emergency procedures.
