# RP Disciplemaking Pathway - Diagrams

Architecture, data model, workflow, and UI/UX diagrams for the Redemption Point Disciplemaking Pathway system.

## Overview

An interactive, web-first application that helps people:
- Understand their spiritual journey
- Discover next steps on the disciplemaking pathway
- Sign up for waypoints, cohorts, and mentoring
- Track progress through their journey

## Diagrams (16 Total)

### 01-architecture/ (3 diagrams)
| Diagram | Source | Export |
|---------|--------|--------|
| System Overview | [system-overview.mmd](diagrams/01-architecture/system-overview.mmd) | [SVG](diagrams/01-architecture/exports/system-overview.svg) |
| Three-System Integration | [three-system-integration.mmd](diagrams/01-architecture/three-system-integration.mmd) | [SVG](diagrams/01-architecture/exports/three-system-integration.svg) |
| REST API Endpoints | [rest-api-endpoints.mmd](diagrams/01-architecture/rest-api-endpoints.mmd) | [SVG](diagrams/01-architecture/exports/rest-api-endpoints.svg) |

### 02-data-models/ (3 diagrams)
| Diagram | Source | Export |
|---------|--------|--------|
| WordPress Data Model | [wordpress-data-model.mmd](diagrams/02-data-models/wordpress-data-model.mmd) | [SVG](diagrams/02-data-models/exports/wordpress-data-model.svg) |
| Identity Mapping | [identity-mapping.mmd](diagrams/02-data-models/identity-mapping.mmd) | [SVG](diagrams/02-data-models/exports/identity-mapping.svg) |
| Sync Strategy | [sync-strategy.mmd](diagrams/02-data-models/sync-strategy.mmd) | [SVG](diagrams/02-data-models/exports/sync-strategy.svg) |

### 03-workflows/ (6 diagrams)
| Diagram | Source | Export |
|---------|--------|--------|
| Guest Signup Journey | [guest-signup-journey.mmd](diagrams/03-workflows/guest-signup-journey.mmd) | [SVG](diagrams/03-workflows/exports/guest-signup-journey.svg) |
| Member Progress Journey | [member-progress-journey.mmd](diagrams/03-workflows/member-progress-journey.mmd) | [SVG](diagrams/03-workflows/exports/member-progress-journey.svg) |
| Companion Offer Journey | [companion-offer-journey.mmd](diagrams/03-workflows/companion-offer-journey.mmd) | [SVG](diagrams/03-workflows/exports/companion-offer-journey.svg) |
| Guest Signup Integration | [guest-signup-integration.mmd](diagrams/03-workflows/guest-signup-integration.mmd) | [SVG](diagrams/03-workflows/exports/guest-signup-integration.svg) |
| Cohort Registration | [cohort-registration.mmd](diagrams/03-workflows/cohort-registration.mmd) | [SVG](diagrams/03-workflows/exports/cohort-registration.svg) |
| Companion Matching | [companion-matching.mmd](diagrams/03-workflows/companion-matching.mmd) | [SVG](diagrams/03-workflows/exports/companion-matching.svg) |

### 04-ui-ux/ (3 diagrams)
| Diagram | Source | Export |
|---------|--------|--------|
| Map States | [map-states.excalidraw](diagrams/04-ui-ux/map-states.excalidraw) | [SVG](diagrams/04-ui-ux/exports/map-states.excalidraw.svg) |
| Responsive Layouts | [responsive-layouts.excalidraw](diagrams/04-ui-ux/responsive-layouts.excalidraw) | [SVG](diagrams/04-ui-ux/exports/responsive-layouts.excalidraw.svg) |
| Waypoint Panel | [waypoint-panel.excalidraw](diagrams/04-ui-ux/waypoint-panel.excalidraw) | [SVG](diagrams/04-ui-ux/exports/waypoint-panel.excalidraw.svg) |

### 05-phases/ (1 diagram)
| Diagram | Source | Export |
|---------|--------|--------|
| Implementation Timeline | [implementation-timeline.mmd](diagrams/05-phases/implementation-timeline.mmd) | [SVG](diagrams/05-phases/exports/implementation-timeline.svg) |

## Directory Structure

```
.
├── diagrams/
│   ├── 01-architecture/     # System architecture & integration
│   │   └── exports/         # SVG exports
│   ├── 02-data-models/      # Database schemas & ERDs
│   │   └── exports/
│   ├── 03-workflows/        # User flows & sequences
│   │   └── exports/
│   ├── 04-ui-ux/            # Wireframes & mockups
│   │   └── exports/
│   └── 05-phases/           # Implementation timeline
│       └── exports/
├── docs/
│   └── diagram-index.md     # Detailed diagram catalog
├── PROGRESS.md
└── README.md
```

## Tools

- **Mermaid** (.mmd) - Architecture, flows, ERDs, sequences, Gantt charts
- **Excalidraw** (.excalidraw) - UI wireframes & mockups

## Viewing Diagrams

### Mermaid Files
- VS Code with [Mermaid extension](https://marketplace.visualstudio.com/items?itemName=bierner.markdown-mermaid)
- Online: [mermaid.live](https://mermaid.live)
- CLI: `npm install -g @mermaid-js/mermaid-cli && mmdc -i file.mmd -o file.svg`

### Excalidraw Files
- Online: [excalidraw.com](https://excalidraw.com)
- VS Code with [Excalidraw extension](https://marketplace.visualstudio.com/items?itemName=pomdtr.excalidraw-editor)

## Source Document

Based on: `TheRP_Pathway-App_Design_withChMtgandDT.docx.pdf`

## License

Redemption Point Church - VAY Diocese
