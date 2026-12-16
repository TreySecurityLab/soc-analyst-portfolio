# SOC Analyst — Environment & Execution Standard

## Purpose and Scope

This public-facing standard describes the execution methodology,
security controls, investigative practices and publication safeguards
used throughout the SOC Analyst — Detection, Adversary Tactics &
Incident Handling curriculum.

Detailed operational configurations, internal addressing, infrastructure
identifiers and private administrative records are maintained separately
in the authoritative private course documentation.

This public version does not supersede the private operational standard.

## Enterprise Security Architecture

The curriculum uses a segmented enterprise cybersecurity training environment.

| Security Zone | Purpose |
| --- | --- |
| MANAGEMENT | Authorized infrastructure administration |
| USERS | Enterprise endpoint activity and telemetry |
| DMZ | Web and application service investigations |
| SECOPS | Security monitoring, SIEM, NSM and DFIR |
| SERVERS | Enterprise server and identity services |
| REDTEAM | Controlled adversary simulation |

Network segmentation, least privilege and isolation are maintained
throughout all investigations.

## Infrastructure Roles

- Network firewall and routing platform
- Managed enterprise switching
- Enterprise virtualization platform
- Security operations virtualization platform
- Dedicated management workstation
- Authorized adversary simulation workstation
- Windows and Linux enterprise workloads
- Active Directory and DNS services
- Security monitoring and investigation platforms

Infrastructure availability must be verified before an investigation
depends on a system, service or telemetry source.

## Tool Education Rule

Every tool must be introduced before independent use.

Instruction includes:

1. Tool definition and security purpose.
2. Operational principles.
3. Architectural role.
4. Important terminology.
5. Basic operation and navigation.
6. Relevant command, query and filter syntax.
7. Output interpretation.
8. Evidence limitations.

Analytical independence increases progressively without reducing
instructional depth, verification rigor or documentation quality.

## Verified-State Rule

Installed, configured, operational and validated are distinct states.

Investigations must depend only on verified capabilities.
Missing prerequisites must be resolved before dependent work proceeds.

Planned deployments and simulated exercises must never be represented
as completed operational integrations.

## Telemetry Verification

Verify the complete telemetry chain:

Source → Collector or Sensor → Network Path → Security Platform
→ Correctly Parsed and Searchable Events

Network monitoring requires verification of the passive monitoring path,
sensor visibility, generated logs and downstream availability.

A configured integration does not establish that usable security
telemetry is being received.

## Controlled Adversary Activity

All adversary simulations must remain within authorized training systems.

Each exercise must support a defined defensive objective, including:

- Security telemetry generation
- Detection validation
- Alert triage
- Artifact investigation
- Attack reconstruction
- Incident scoping
- Containment validation

Preserve network isolation, management access and approved security
boundaries. Do not weaken controls merely to simplify evidence collection.

## Malware Analysis

Malware investigations require controlled training artifacts or approved
samples within isolated, non-production environments.

Verify isolation and recovery capabilities before execution-based
analysis. Define the evidence collection objectives in advance.

## Licensing and Capability Verification

Splunk Enterprise is the intended primary SIEM platform.

Licensed technologies require confirmation of availability, permitted use
and operational functionality before dependent investigations.

Free and open-source alternatives may be used when appropriate and
consistent with approved curriculum objectives.

Distinguish planned, simulated, unavailable and verified capabilities.
Only verified practical work may be represented as demonstrated experience.

## Evidence Collection and Protection

Evidence sources must be identified before collection.

Retain material evidence supporting investigative objectives,
verified findings and security outcomes.

Sanitize screenshots, logs and exports before publication.

Do not disclose credentials, private keys, tokens, license information,
personal-network identifiers, remote-access identifiers or unsanitized
configuration backups.

Use SHA-256 to verify retained evidence integrity.
Recalculate hashes following any evidence modification.

Follow the locked Lab Documentation Standard for screenshot naming,
required evidence and portfolio presentation.

## Publication Workflow

The SOC portfolio uses the dedicated repository:

TreySecurityLab/soc-analyst-portfolio

Publication branch: main

Canonical structure:

Module-XX-<Module-Name>/Lab-XX-<Lab-Name>/

Windows and Linux native publication workflows are supported.

Before publication:

1. Verify canonical course, module and lab.
2. Obtain explicit completion confirmation.
3. Confirm the publication platform and evidence source paths.
4. Validate repository origin, branch and synchronization.
5. Back up required files.
6. Validate exact filenames and approved SHA-256 hashes.
7. Present a visual preview of proposed repository changes.
8. Obtain publication approval.
9. Publish only approved changes.
10. Verify published files, evidence integrity and synchronization.
11. Reconcile authoritative course progress.

Never force-push or overwrite unrelated coursework.

Historical private repositories and infrastructure administration
repositories remain separate from SOC portfolio publication.

## Difficulty Progression

Foundational labs provide guided instruction and explicit procedures.

Intermediate labs introduce correlation across multiple security
data sources.

Advanced investigations require increasingly independent analysis,
hypothesis development, incident scoping and evidence interpretation.

Instructional depth, evidence quality and verification requirements
remain consistent throughout the curriculum.

## Change Control

Canonical curriculum titles, numbering, objectives and completion status
must not change without explicit authorization.

The locked Lab Documentation Standard governs portfolio presentation.

The private authoritative Environment & Execution Standard governs
actual infrastructure placement, operational prerequisites and
device-specific workflows.
