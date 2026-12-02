<h1 align="center">AD Attack & Detection Lab</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2800&pause=900&color=14B8A6&center=true&vCenter=true&width=900&lines=ACTIVE-DIRECTORY%20%20%C2%B7%20%20WINDOWS-TELEMETRY%20%20%C2%B7%20%20DETECTION-ENGINEERING%20%20%C2%B7%20%20RED-TEAM-BLUE-TEAM" alt="ACTIVE-DIRECTORY, WINDOWS-TELEMETRY, DETECTION-ENGINEERING, RED-TEAM-BLUE-TEAM" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ACTIVE-DIRECTORY-171717?style=for-the-badge&labelColor=14B8A6" alt="ACTIVE DIRECTORY" />
  <img src="https://img.shields.io/badge/WINDOWS-TELEMETRY-171717?style=for-the-badge&labelColor=14B8A6" alt="WINDOWS TELEMETRY" />
  <img src="https://img.shields.io/badge/DETECTION-ENGINEERING-171717?style=for-the-badge&labelColor=14B8A6" alt="DETECTION ENGINEERING" />
  <img src="https://img.shields.io/badge/RED-TEAM-BLUE-TEAM-171717?style=for-the-badge&labelColor=14B8A6" alt="RED TEAM BLUE TEAM" />
</p>

<p align="center">
  <a href="https://github.com/manivelx">GITHUB</a> · <a href="https://manivelx.github.io">PORTFOLIO</a>
</p>

---

An isolated Active Directory security lab for controlled attack simulation, telemetry analysis, detection engineering, and evidence-backed investigation.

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
