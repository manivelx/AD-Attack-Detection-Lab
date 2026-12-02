<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:101010,100:351010&height=170&section=header&text=AD%20Attack%20%26%20Detection%20Lab&fontSize=40&fontColor=ffffff&fontAlignY=42&desc=ACTIVE%20DIRECTORY%20%C2%B7%20RED%20TEAM%20%2F%20BLUE%20TEAM&descAlignY=70&descSize=14" alt="AD Attack & Detection Lab — ACTIVE DIRECTORY · RED TEAM / BLUE TEAM" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/BUILT%20BY-MANIVELX-E53935?style=for-the-badge&labelColor=171717" alt="Built by manivelx" />
  <a href="https://github.com/manivelx"><img src="https://img.shields.io/badge/GITHUB-%40manivelx-ffffff?style=for-the-badge&logo=github&logoColor=white&labelColor=171717" alt="GitHub profile" /></a>
  <a href="https://manivelx.github.io"><img src="https://img.shields.io/badge/PORTFOLIO-VISIT-E53935?style=for-the-badge&labelColor=171717" alt="Portfolio" /></a>
</p>

---

> An isolated Active Directory security lab for controlled attack simulation, telemetry analysis, detection engineering, and evidence-backed investigation.

**Status:** Planning repository; implementation has not started.  
**Project focus:** Active Directory security, authorised offensive testing, defensive detection, incident investigation.  
**Implementation language:** To be selected after the lab and parser requirements are specified.

## Purpose

This project is intended to demonstrate both sides of an Active Directory security workflow:

**Controlled lab activity → event collection → parsing and normalisation → detection → evidence → investigation timeline.**

The goal is not to publish a collection of attack commands. The goal is to build a repeatable lab where each selected scenario has known telemetry and a tested defensive detection.

## Intended capabilities

- Document an isolated Active Directory lab and its trust boundaries.
- Run repeatable, authorised attack simulations against lab systems only.
- Collect relevant Windows/Active Directory security telemetry.
- Parse raw events into a documented, typed event format.
- Implement transparent, testable detection rules.
- Map detections to verified MITRE ATT&CK techniques where appropriate.
- Correlate related events into an incident timeline.
- Produce evidence-backed alerts and analyst reports.
- Evaluate detections against both attack scenarios and benign activity.

## Proposed workflow

    Isolated AD lab
      -> documented scenario
      -> event generation
      -> telemetry collection
      -> parser / normalisation
      -> detection rules
      -> alert with source evidence
      -> event correlation
      -> investigation report
      -> scenario replay and validation

## Detection engineering principles

Each detection should eventually include:
- Stable rule ID and clear rationale.
- Required event source and fields.
- Severity and confidence semantics.
- ATT&CK mapping only when verified and justified.
- Positive fixture that must trigger the rule.
- Benign/negative fixture that must not trigger the rule.
- Known false-positive cases and visibility limitations.
- A repeatable lab simulation reference.

The project may adopt the portfolio's shared JSON alert vocabulary (alert ID, timestamp, source project, rule ID, severity, ATT&CK references, entities, evidence, explanation, and confidence). Project-specific event fields should remain explicit.

## Scope boundaries

- All active testing stays inside an isolated lab that the operator owns or is authorised to use.
- No third-party domain, tenant, or production environment is a target.
- No destructive actions or automatic remediation.
- Treat collected event data as sensitive; do not commit real identities, credentials, or production logs.
- Keep raw evidence traceable while redacting secrets and personal data from published examples.

## Decisions still required

This repository is intentionally not pretending that its lab design is settled. Before implementation, the following must be approved and documented:

1. Lab topology: domain controller, member/client systems, network isolation, and resource requirements.
2. Supported Windows Server/client versions and domain configuration.
3. Initial attack-scenario list and explicit exclusions.
4. Event channels, event IDs, audit policy, and collection method for each scenario.
5. Parser language, event schema, storage, and CLI/reporting approach.
6. Ground-truth format and evaluation procedure.

## Current status

No lab, attack simulation, parser, detection rule, or report generator is implemented yet. See ROADMAP.md for the planning gates. Features remain planned until code, tests, and reproducible lab evidence exist.
