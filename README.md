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
- [AWS architecture diagram (PDF download)](https://github.com/erickbradley/ai-assisted-b2b-integration-onboarding/raw/refs/heads/main/assets/diagrams/aws-architecture.pdf)
- [Editable AWS architecture diagram](assets/diagrams/aws-architecture.drawio)

## Diagram viewing

The AWS draw.io file has separate service-overview, approval/execution, operations and network-boundary pages. The network page distinguishes public entry points, managed services and private worker connectivity; detailed subnet/AZ layout remains open. [Download the four-page PDF](https://github.com/erickbradley/ai-assisted-b2b-integration-onboarding/raw/refs/heads/main/assets/diagrams/aws-architecture.pdf), or open the editable source in draw.io/diagrams.net.

View individual pages directly on GitHub:

- [AWS service overview](assets/diagrams/aws-service-overview.png)
- [Approval and execution](assets/diagrams/approval-and-execution.png)
- [Operations and open choices](assets/diagrams/operations-and-open-choices.png)
- [Network boundaries](assets/diagrams/network-boundaries.png)

If GitHub's PDF preview reports an error, use the PDF download above or these page images. The PDF preserves selectable text and vector graphics; the draw.io file remains the editable source. Regenerate the PDF and page images whenever that source changes.

Architecture documents contain editable Mermaid diagrams and links to full-size SVG copies in [assets/diagrams](assets/diagrams) for zooming. When a diagram changes, regenerate its SVG copy from the Mermaid source using native SVG text labels, then check both views for clipped or overlapping text.
