# Building the Sentry/Vroom → Speedscope Converter

This project is meant to be used like a **ghost utility**: it is distributed as a spec, a test suite, and an install prompt.

## Quick start

Give your coding agent this prompt:

```text
Implement the Sentry/Vroom → Speedscope converter in [LANGUAGE].

1. Read SPEC.md for the complete behavior specification
2. Parse tests.yaml and generate native tests
3. Implement the core JSON transform and the CLI
4. Run tests until all pass
5. Place the implementation in [LOCATION]

All tests.yaml cases must pass. See SPEC.md "Testing" for the test model.
```

## Verification

After implementation:

1. Run the generated test suite.
2. Manually verify that running the tool with no arguments converts `input/` to `output/` and skips existing outputs.
