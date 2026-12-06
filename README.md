<div align="center">

# ANUBIS-X
### Cyber Intelligence Agent

**From Numbers to Networks. From Analysis to Intelligence.**

![Status](https://img.shields.io/badge/status-prototype-0e7490) ![Repository](https://img.shields.io/badge/repository-documentation-334155) ![Use](https://img.shields.io/badge/use-authorized%20research-15803d)

![ANUBIS-X landing page](screenshots/02-anubis-x/hero-home.png)

**Analyze · Investigate · Protect**

[Project overview](#project-overview) · [Screenshots](#interface-preview) · [Development history](docs/DEVELOPMENT-HISTORY.md) · [Roadmap](docs/ROADMAP.md)

</div>

## Project overview

ANUBIS-X is an independently developed AI-assisted cybersecurity research prototype by **Ziad Gameil**. It aims to unify authorized security assessment workflows, evidence organization, security tool integrations and AI-assisted analysis in one workspace. The project is designed around responsible research, human oversight and evidence-based reporting.

**Current status:** This repository is a public documentation and portfolio preview. It contains historical screenshots, a simulated UI concept video and a development roadmap. The application source code is not included, and the repository is not a runnable or open-source software release. Screenshots illustrate development interfaces; their counters are not audited results, adoption metrics or proof of validated findings.

## Development focus

| Area | Purpose |
| --- | --- |
| Assessment workspace | Manage authorized targets and organize assessment context |
| Live operations | Present scan progress and tool status |
| AI-assisted analysis | Organize evidence and support human review of findings |
| Investigation graph | Visualize relationships among evidence and assets |
| HTTP evidence | Support review of authorized traffic and Burp Suite integration |
| Local AI and knowledge | Explore local LLMs and retrieval-augmented security knowledge |
| Reporting | Structure evidence, remediation notes and assessment summaries |
| Safety and oversight | Improve scope validation, approvals and responsible-use safeguards |

## Interface preview

### Main dashboard
![Main dashboard](screenshots/02-anubis-x/dashboard-overview.png)

### Agent Brain V9 — decision interface prototype
![Agent Brain V9](screenshots/02-anubis-x/agent-brain-v9.png)

### Investigation workspace — X-MIND
![Investigation workspace](screenshots/02-anubis-x/investigation-workspace.png)

### Target and scope workspace
![Target input](screenshots/02-anubis-x/target-input.png)

### Live operations
![Live scan operations](screenshots/02-anubis-x/live-scan-operations.png)

[More screenshots and historical interfaces](docs/DEVELOPMENT-HISTORY.md)

## Neural Welcome — UI concept

[![Neural Welcome video preview](demo/neural-welcome-preview.jpg)](demo/neural-welcome-concept.mp4)

[View the 29-second concept video](demo/neural-welcome-concept.mp4). The video is labeled as a simulated interface for review; it is not a recording of a verified end-to-end assessment.

## Intended architecture

```mermaid
flowchart TD
    UI[Research workspace] --> API[Backend API]
    API --> Scope[Scope and approval checks]
    Scope --> E[Authorized assessment evidence]
    E --> A[AI-assisted analysis]
    K[Local knowledge base] --> A
    A --> H[Human review]
    H --> R[Evidence-based report]
```

The diagram describes a design direction, not an audited implementation. The development stack includes Python, FastAPI, React and local AI experiments.

## Project evolution

The project began as an earlier Pentest Agent / Pentest Copilot prototype and evolved into the ANUBIS-X interface and decision workspace. See [development history](docs/DEVELOPMENT-HISTORY.md) for both generations of screenshots and the earlier LinkedIn update supplied by the maintainer.

## Roadmap and participation

- [Roadmap](docs/ROADMAP.md)
- [Contribution guidance](CONTRIBUTING.md)
- [Security and responsible use](SECURITY.md)

Feedback on documentation, accessibility, responsible research and future design is welcome. No public software license has yet been selected; source availability and licensing will be decided before any code release.

## Maintainer

**Ziad Gameil** — independent cybersecurity researcher and project developer, with a background in SOC operations and penetration testing.

ANUBIS-X is intended exclusively for authorized security research and defensive assessments. Never test a system without permission or publish private evidence.
