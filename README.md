# AI-Assisted B2B Integration Onboarding Platform

An AWS-based reference architecture for accelerating B2B integration onboarding through AI-assisted schema mapping, human-in-the-loop validation, and reusable integration mappings.

## Status

Architecture and MVP design in progress.

## Design documents

- [Problem definition](docs/problem-definition.md)
- [v1 functional requirements](docs/functional-requirements-v1.md)
- [v1 nonfunctional requirements](docs/nonfunctional-requirements-v1.md)
- [Pre-build application profile](docs/application-profile-pre-build.md)


## Current demonstration scenario

Support ticket CSV -> human-reviewed mapping -> deterministic CRM-shaped Support Case results stored inside the demo. No live CRM connector is required.

- [System context](docs/system-context.md)
- [Architecture design drivers](docs/architecture-design-drivers.md)
- [Support Case contract](docs/support-case-contract-v1.md)
- [Target JSON Schema](schemas/support-case-v1.schema.json)
- [Synthetic examples and expected results](examples/support-cases/README.md)
- [Architecture workflows](docs/architecture-workflows.md)
- [Logical architecture and responsibilities](docs/logical-architecture.md)
- [AWS service mapping - first draft](docs/aws-service-mapping-draft.md)
- [Orchestration and communication decisions](docs/architecture-orchestration.md)
- [Network boundaries and anonymous-access ADR](docs/adr-network-boundaries.md)

## AWS architecture

[Download the complete four-page PDF](https://github.com/erickbradley/ai-assisted-b2b-integration-onboarding/raw/refs/heads/main/assets/diagrams/aws-architecture.pdf)

View the architecture pages in order:

1. **AWS service overview** — [View on GitHub](assets/diagrams/aws-service-overview.png) · [Open/download PDF](https://github.com/erickbradley/ai-assisted-b2b-integration-onboarding/raw/refs/heads/main/assets/diagrams/aws-service-overview.pdf)
2. **Approval and execution** — [View on GitHub](assets/diagrams/approval-and-execution.png) · [Open/download PDF](https://github.com/erickbradley/ai-assisted-b2b-integration-onboarding/raw/refs/heads/main/assets/diagrams/approval-and-execution.pdf)
3. **Operations and open choices** — [View on GitHub](assets/diagrams/operations-and-open-choices.png) · [Open/download PDF](https://github.com/erickbradley/ai-assisted-b2b-integration-onboarding/raw/refs/heads/main/assets/diagrams/operations-and-open-choices.pdf)
4. **Network boundaries** — [View on GitHub](assets/diagrams/network-boundaries.png) · [Open/download PDF](https://github.com/erickbradley/ai-assisted-b2b-integration-onboarding/raw/refs/heads/main/assets/diagrams/network-boundaries.pdf)

The network page distinguishes public entry points, managed services and private worker connectivity; detailed subnet/AZ layout remains open. Page images provide a read-only view on GitHub and avoid its PDF-preview errors.

[Download the draw.io source to edit your own copy](https://github.com/erickbradley/ai-assisted-b2b-integration-onboarding/raw/refs/heads/main/assets/diagrams/aws-architecture.drawio). Visitors can download or fork the source; changing a local copy or fork does not change this repository. Only accounts granted write access can update the original.

## AWS Well-Architected reviews

Milestone-based self-assessments document architectural decisions, implementation gaps, and improvement opportunities across all six pillars of the AWS Well-Architected Framework.

| Milestone | Review date (UTC) | Report |
| --- | --- | --- |
| Pre-implementation architecture and design | 2026-11-30 | [Open/download full redacted report (PDF, 131 pages)](https://github.com/erickbradley/ai-assisted-b2b-integration-onboarding/raw/refs/heads/main/docs/well-architected-reviews/aws-well-architected-pre-implementation-2026-11-30-redacted.pdf) · [Review summary and baseline findings](docs/well-architected-reviews/2026-11-30-pre-implementation.md) |

The PDF link opens or downloads the original PDF bytes directly, bypassing GitHub's PDF preview. The review summary is viewable on GitHub.

The pre-implementation review is a design-stage baseline, not an assessment of a deployed workload or an AWS certification. Future post-implementation reviews will be added as separate dated milestones to preserve the baseline and demonstrate progress.

## Other diagrams

Architecture documents contain editable Mermaid diagrams and links to full-size SVG copies in [assets/diagrams](assets/diagrams) for zooming. When a diagram changes, regenerate its SVG copy from the Mermaid source using native SVG text labels, then check both views for clipped or overlapping text.

When the AWS draw.io source changes, regenerate the complete PDF, individual PDFs and page images together.
