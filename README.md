# BIM/Revit Estimating Data Blueprint

> Private working draft

A business-led reference architecture for converting approved BIM/Revit model information into governed, traceable estimating data.

## Core thesis

Exporting more Revit properties does not create an estimating product. A useful system must define business scope, persistent identity, quantity rules, model-version behavior, quality gates, and traceability.

## Audience

- Construction-tech product leaders
- Estimators and preconstruction leaders
- BIM/VDC leaders
- Data architects
- Engineering teams building model-data workflows

## End-to-end model

```mermaid
flowchart LR
    A[Revit authoring] --> B[Approved model snapshot]
    B --> C[Raw element observations]
    C --> D[Category, unit and identity mapping]
    D --> E[Curated estimating records]
    E --> F[Quantity and change validation]
    F --> G[Project and file explorer]
```

## Design principles

1. Begin with an estimating decision, not an extraction API.
2. Define the discipline and component scope.
3. Prepare model families, types, systems, levels, and shared parameters.
4. Preserve project, model, snapshot, and element identity.
5. Separate source observations from curated business records.
6. Define quantity formulas, units, rounding, and owners.
7. Classify elements as added, changed, removed, or unchanged.
8. Reconcile quantities against approved model schedules.
9. Publish quality exceptions with clear ownership.
10. Start with a narrow, measurable pilot.

## Reference data contract

A useful element observation contains:

- Project identity
- Source model identity
- Model version or publication identity
- Persistent element identity
- Category, family, and type
- System and location context
- Relevant dimensions and source units
- Material or specification where needed
- Work-package context where available
- Extraction timestamp
- Quality and mapping status

## Proposed pilot

- One office
- Two active projects
- Two approved model versions per project
- Duct and pipe scope
- Current quantity summary
- Added/changed/removed comparison
- Traceability from totals to source elements
- Data-quality exceptions

## Repository roadmap

- [ ] Define synthetic schemas
- [ ] Add example element observations
- [ ] Add version-comparison example
- [ ] Document quantity-governance rules
- [ ] Document quality gates
- [ ] Add a public-safe architecture diagram

## Confidentiality

This repository must use fictional projects, models, and element data. It must not contain customer model structures, proprietary formulas, internal URLs, or production screenshots.

## Status

Private working draft. Not approved for public release.
