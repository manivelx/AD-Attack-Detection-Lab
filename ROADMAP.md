# AD Attack & Detection Lab — Roadmap

**Current status:** Planning only. No implementation is present yet.

## Phase 0 — Approve the lab specification

- [ ] Confirm the Active Directory environment and supported versions.
- [ ] Design the isolated topology and network boundaries.
- [ ] Define VM roles, resource requirements, snapshots, and reset procedure.
- [ ] Select a small initial set of attack scenarios.
- [ ] For each scenario, define objective, preconditions, lab procedure, expected telemetry, and cleanup.
- [ ] Identify the exact Windows event channels, event IDs, audit settings, and collection path needed.
- [ ] Define what is out of scope.
- [ ] Select parser language and runtime based on the telemetry and environment.
- [ ] Approve the event schema, alert schema, and report format.

**Acceptance gate:** a reviewed lab diagram and scenario matrix exist. No attack implementation begins before the lab boundary and telemetry plan are clear.

## Phase 1 — Telemetry fixtures and parser foundation

- [ ] Create synthetic or lab-generated event fixtures with secrets and personal data removed.
- [ ] Define a typed normalised event schema while preserving source event references.
- [ ] Implement parsers for only the event sources required by the first scenarios.
- [ ] Test valid, malformed, missing-field, oversized, and unknown-field inputs.
- [ ] Add deterministic replay by event timestamp.
- [ ] Document parser coverage and missing telemetry.

**Acceptance gate:** sample events parse reproducibly and retain traceability to their source records.

## Phase 2 — First attack-to-detection slice

- [ ] Implement one approved, non-destructive lab scenario.
- [ ] Confirm the expected telemetry is generated.
- [ ] Implement one transparent detection rule.
- [ ] Add positive and benign/negative fixtures.
- [ ] Emit an alert with rule ID, severity, evidence references, and explanation.
- [ ] Map the rule to ATT&CK only after verifying the technique and its applicability.

**Acceptance gate:** one scenario runs end-to-end and produces an evidence-backed alert; the benign fixture stays silent.

## Phase 3 — Correlation and investigation

- [ ] Add event-time correlation for related events.
- [ ] Build an incident timeline with source event references.
- [ ] Generate Markdown and JSON reports.
- [ ] Separate raw events, normalised events, alerts, and analyst conclusions.
- [ ] Add redaction for secrets and personal data.

**Acceptance gate:** an analyst can trace each finding from report to alert to original event evidence.

## Phase 4 — Detection coverage and validation

- [ ] Add scenarios one at a time from the approved scenario matrix.
- [ ] Add positive and negative fixtures for every rule.
- [ ] Measure per-rule true positives, false positives, false negatives, and detection delay.
- [ ] Run benign lab activity to assess false-positive behaviour.
- [ ] Document coverage gaps and collection prerequisites.

**Acceptance gate:** results are reproducible and limitations are explicit.

## Phase 5 — Portfolio release

- [ ] Add setup/reset instructions for the isolated lab.
- [ ] Add architecture and threat-model documentation.
- [ ] Add CI for parser, rule, and fixture tests.
- [ ] Record tool versions and lab configuration.
- [ ] Create a concise demo showing simulation, telemetry, detection, and investigation.
- [ ] Publish only sanitised evidence and measured results.

## Shared quality rules

- No production or third-party targets.
- No secrets or real user data in the repository.
- No unreviewed detection claims.
- No invented ATT&CK mappings.
- No auto-remediation.
- A scenario is not "detected" merely because its simulation completed; the expected event must be parsed and a tested rule must fire.
