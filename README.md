<p align="center">
  <img src="./logo.svg" width="100%" alt="AD Attack & Detection Lab project banner" />
</p>
<h1 align="center">Active Directory — Attack & Detection Lab</h1>
<p align="center"><strong>Turn controlled activity into testable detections.</strong></p>
<p align="center"><sub>PLANNING · NOT IMPLEMENTED</sub></p>
<p align="center">
  <img src="https://img.shields.io/badge/Active_Directory-14B8A6?style=for-the-badge&labelColor=20232a" alt="Active Directory" />
  <img src="https://img.shields.io/badge/Windows_Event_Logs-60A5FA?style=for-the-badge&labelColor=20232a&logo=windows&logoColor=white" alt="Windows Event Logs" />
  <img src="https://img.shields.io/badge/Detection_Engineering-F97316?style=for-the-badge&labelColor=20232a" alt="Detection Engineering" />
  <img src="https://img.shields.io/badge/MITRE_ATT%26CK_%C2%B7_Planned-8B78D6?style=for-the-badge&labelColor=20232a" alt="MITRE ATT&CK · Planned" />
</p>

An isolated lab concept for studying how controlled Active Directory attack simulations appear in Windows telemetry, and how those events can become testable detections. The repository is currently in planning; implementation has not started.
## The investigation cycle

```text
Isolated AD environment
        ↓
Documented test scenario
        ↓
Event generation and collection
        ↓
Parsing and normalisation
        ↓
Detection rule + source evidence
        ↓
Incident timeline and review
        ↺
Scenario replay and validation
```

## Planned lab work

- Define an isolated domain topology and its trust boundaries.
- Select repeatable, authorised attack scenarios for lab systems only.
- Collect relevant Windows and Active Directory security events.
- Normalise raw events into a documented typed schema.
- Write transparent rules with stable IDs and explicit evidence.
- Correlate related events into an investigation timeline.
- Test every rule against positive and benign fixtures.
- Map detections to MITRE ATT&CK only when the mapping is justified.

## What every detection must explain

A completed rule should specify its required event source and fields, rationale, severity, confidence, evidence, ATT&CK mapping (if verified), positive fixture, negative fixture, false-positive cases and known visibility gaps.

The portfolio's shared alert vocabulary may be used for common fields, while AD-specific event data remains explicit.

## Decisions before implementation

1. Domain-controller, member-server and client topology.
2. Windows Server and client versions.
3. Initial scenario list and exclusions.
4. Audit policy, event channels, event IDs and collection method.
5. Parser language, storage and report format.
6. Ground-truth format and evaluation procedure.

## Lab boundaries

All active testing must remain inside an isolated environment owned by the operator or explicitly authorised for testing. No third-party tenant, domain or production environment is in scope. Do not commit real identities, credentials or production logs. There will be no destructive actions or automatic remediation in the initial design.

The next milestone is a documented lab topology and scenario-to-telemetry matrix. See [ROADMAP.md](ROADMAP.md).