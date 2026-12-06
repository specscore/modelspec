# SpecsCore Integration

SpecsCore validates ModelSpec but does not own ModelSpec semantics.

ModelSpec is a first-class specification that SpecsCore can understand alongside
other specifications. It is not a sub-language of GraphSpec; GraphSpec is a consumer
that references ModelSpec models for structure (see
[decision 0012](../spec/decisions/0012-graphspec-is-a-consumer.md)).

## Supported Validation Modes

SpecsCore support should include:

- linting ModelSpec documents for structure and style
- validating syntax and references
- semantic checking against ModelSpec rules
- reporting located diagnostics
- participating in repository-wide specification checks

## CLI Direction

Future CLI support should reuse existing SpecsCore conventions rather than adding a
separate command architecture.

Examples:

```text
specscore lint
specscore lint modelspec
specscore validate
```

Compatibility with current `specscore spec lint` workflows should be preserved while
the shorter command forms mature.

## Ownership Boundary

When a diagnostic depends on ModelSpec semantics, ModelSpec is the source of truth.

SpecsCore owns command behavior, output format, repository traversal, configuration,
and integration with CI.

SpecsCore does not define:

- ModelSpec concept vocabulary
- ModelSpec type semantics
