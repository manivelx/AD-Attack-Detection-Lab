<p align="center">
  <img src="./readme-banner.svg" alt="AD Attack &amp; Detection Lab — ISOLATED DOMAIN · EVENT TELEMETRY · DETECTION ENGINEERING" width="100%" />
</p>

<p align="center"><strong>An isolated Active Directory security lab for controlled attack simulation, telemetry analysis, detection engineering, and evidence-backed investigation.</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/STAGE-PLANNING-14B8A6?style=for-the-badge&labelColor=171717" alt="STAGE: PLANNING" />
  <img src="https://img.shields.io/badge/FOCUS-AD_ATTACK_%2B_DETECTION-F97316?style=for-the-badge&labelColor=171717" alt="FOCUS: AD ATTACK + DETECTION" />
  <img src="https://img.shields.io/badge/SCOPE-ISOLATED_LAB_ONLY-60A5FA?style=for-the-badge&labelColor=171717" alt="SCOPE: ISOLATED LAB ONLY" />
</p>

<p align="center">
  <a href="https://github.com/manivelx/AD-Attack-Detection-Lab"><img src="https://img.shields.io/badge/GITHUB-SOURCE-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub repository" /></a> &nbsp; <a href="https://manivelx.github.io"><img src="https://img.shields.io/badge/PORTFOLIO-MANIVELX.GITHUB.IO-EC4899?style=for-the-badge" alt="Portfolio website" /></a> &nbsp; <a href="https://www.linkedin.com/in/mr-manivel-r/"><img src="https://img.shields.io/badge/LINKEDIN-PROFILE-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn profile" /></a>
</p>

---

**Status:** Planning repository; implementation has not started.  
**Project focus:** Active Directory security, authorised offensive testing, defensive detection, incident investigation.  
**Implementation language:** To be selected after the lab and parser requirements are specified.

<h2 align="center">• purpose •</h2>
<hr />

This project is intended to demonstrate both sides of an Active Directory security workflow:

**Controlled lab activity → event collection → parsing and normalisation → detection → evidence → investigation timeline.**

The goal is not to publish a collection of attack commands. The goal is to build a repeatable lab where each selected scenario has known telemetry and a tested defensive detection.

<h2 align="center">• intended capabilities •</h2>
<hr />

- Document an isolated Active Directory lab and its trust boundaries.
- Run repeatable, authorised attack simulations against lab systems only.
- Collect relevant Windows/Active Directory security telemetry.
- Parse raw events into a documented, typed event format.
- Implement transparent, testable detection rules.
- Map detections to verified MITRE ATT&CK techniques where appropriate.
- Correlate related events into an incident timeline.
- Produce evidence-backed alerts and analyst reports.
- Evaluate detections against both attack scenarios and benign activity.

<h2 align="center">• proposed workflow •</h2>
<hr />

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

<h2 align="center">• detection engineering principles •</h2>
<hr />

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

<h2 align="center">• scope boundaries •</h2>
<hr />

- All active testing stays inside an isolated lab that the operator owns or is authorised to use.
- No third-party domain, tenant, or production environment is a target.
- No destructive actions or automatic remediation.
- Treat collected event data as sensitive; do not commit real identities, credentials, or production logs.
- Keep raw evidence traceable while redacting secrets and personal data from published examples.

<h2 align="center">• decisions still required •</h2>
<hr />

This repository is intentionally not pretending that its lab design is settled. Before implementation, the following must be approved and documented:

1. Lab topology: domain controller, member/client systems, network isolation, and resource requirements.
2. Supported Windows Server/client versions and domain configuration.
3. Initial attack-scenario list and explicit exclusions.
4. Event channels, event IDs, audit policy, and collection method for each scenario.
5. Parser language, event schema, storage, and CLI/reporting approach.
6. Ground-truth format and evaluation procedure.

<h2 align="center">• current status •</h2>
<hr />

No lab, attack simulation, parser, detection rule, or report generator is implemented yet. See ROADMAP.md for the planning gates. Features remain planned until code, tests, and reproducible lab evidence exist.
