# GitHub Artifact Outline — BIM/Revit Estimating Data Blueprint

> PRIVATE OUTLINE — DO NOT PUBLISH

## Proposed repository name

`bim-estimating-data-blueprint`

## Audience

- Construction-tech product leaders
- Estimators and preconstruction leaders
- BIM/VDC leaders
- Data architects
- Engineering teams building model-data workflows

## Core thesis

Exporting more Revit properties does not create an estimating product. The product must define business scope, persistent identity, quantity rules, model-version behavior, quality gates, and traceability.

## Proposed repository structure

```text
bim-estimating-data-blueprint/
├── README.md
├── docs/
│   ├── business-outcomes.md
│   ├── model-readiness.md
│   ├── identity-and-versioning.md
│   ├── quantity-governance.md
│   ├── quality-gates.md
│   └── pilot-plan.md
├── schemas/
│   ├── project.schema.json
│   ├── model-snapshot.schema.json
│   └── element-observation.schema.json
└── examples/
    ├── synthetic-duct-observation.json
    └── version-comparison.json
```

## Artifact sections

1. Start with business questions
2. Define model and discipline scope
3. Prepare families, types, systems, levels, and shared parameters
4. Preserve project, model, snapshot, and element identity
5. Separate source observation from curated business record
6. Define quantity formulas and units with business owners
7. Detect added, changed, removed, and unchanged elements
8. Reconcile against approved Revit schedules
9. Publish quality exceptions and approval state
10. Deliver a narrow pilot

## Proposed reference diagram

```text
Revit authoring
     ↓
Approved model snapshot
     ↓
Raw element observations
     ↓
Category + unit + identity mapping
     ↓
Curated estimating records
     ↓
Quantity and change validation
     ↓
Project / file / system explorer
```

## Public-safe rules

- Use only fictional project and model names.
- Do not reuse company-specific formulas.
- Do not disclose customer model structures.
- Label quantity examples as illustrative.
- Do not imply a pilot was completed if only designed.

## Review questions

- Should the first release focus only on duct and pipe?
- Are JSON schemas useful to the intended audience?
- Should geometry be explicitly excluded from the first version?
- Which business formula can be demonstrated safely?
