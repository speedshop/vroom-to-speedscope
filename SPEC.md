# Sentry/Vroom → Speedscope Specification v0.1.0

This repository is intended to work like a **ghost utility**: the source of truth is the specification and tests, not a published implementation.

This was inspired by [whenwords](https://github.com/dbreunig/whenwords).

An implementation may be written in almost any language, but it must follow this spec and pass all `tests.yaml` cases.

## Overview

The tool converts Sentry/Vroom profile JSON into Speedscope JSON.

The required behavior is:

- read source profile JSON files
- transform them into valid Speedscope sampled-profile JSON
- support batch conversion from `input/` to `output/`
- skip outputs that already exist
- ignore files already ending in `.speedscope.json`

## Required interface

Implementations must provide:

1. **A CLI entrypoint**
2. **A programmatic core conversion function** that converts one parsed Sentry/Vroom profile object into one parsed Speedscope object

Names may be language-idiomatic, but the concepts must exist.

A good minimal shape is:

- `build_speedscope_profile(data)`
- `convert_file(input_path, output_path?)`
- `convert_all(input_dir = "input", output_dir = "output")`
- `main(argv)`

## CLI behavior

The tool should support these modes:

- no arguments
  - batch convert `input/` -> `output/`
- `<input-file>`
  - convert one file into the default `output/` directory
- `<input-file> <output-file>`
  - convert one file to an explicit destination
- `<input-dir>`
  - batch convert that directory into default `output/`
- `<input-dir> <output-dir>`
  - batch convert that directory into that output directory

### Default batch mode

Running the tool with no arguments must:

1. Create `input/` and `output/` if missing.
2. Recursively scan `input/` for `*.json` files.
3. Ignore files already ending in `.speedscope.json`.
4. For each remaining input file, write:
   - `output/<input stem>.speedscope.json`
5. Skip conversion if that target file already exists.
6. Print one line per converted or skipped file.
7. Print a final summary line.

The line formats used by the tests are:

- converted: `Written <input> -> <output>`
- skipped: `Skipping <input> -> <output> (already exists)`
- summary: `Done: converted <n>, skipped <n>`

### Output path rule

Given an input file named:

- `foo.profile.json`

its default output filename is:

- `foo.profile.speedscope.json`

The default output directory is the chosen output root, not the source file’s parent directory.

## Input format expected

Each source JSON must have:

- top-level `profile`
- `profile.frames`
- `profile.stacks`
- `profile.samples`

Each sample must have:

- `stack_id`
- `elapsed_since_start_ns`

Optional metadata:

- `transaction.name` becomes the Speedscope profile name

## Conversion rules

### Frames

For each input frame, create one Speedscope shared frame:

- `name` <- `function` if present, otherwise `"<unknown>"`
- `file` <- `abs_path` if present, otherwise `filename` if present
- `line` <- `lineno` if present

Do not invent any other frame fields.

### Stacks

Sentry/Vroom stacks are leaf-to-root.
Speedscope sampled stacks must be root-to-leaf.

So for each sample:

1. Look up `profile.stacks[sample.stack_id]`
2. Reverse that list
3. Append the reversed list to Speedscope `samples`

### Weights

Weights are in nanoseconds.

For each sample:

- normally, weight = next sample timestamp - current sample timestamp
- for the final sample, reuse the previous delta
- if there is only one sample, use `1_000_000` nanoseconds

The output `weights` array must have the same length as `samples`.

### Profile metadata

The output must be a Speedscope file with:

- `$schema = "https://www.speedscope.app/file-format-schema.json"`
- `shared.frames`
- one profile in `profiles`
- profile `type = "sampled"`
- profile `unit = "nanoseconds"`
- profile `startValue = 0`
- profile `endValue = last sample elapsed_since_start_ns`, or `0` if there are no samples
- profile `name = transaction.name`, or `"profile"` if missing
- top-level `name` matching the profile name
- `activeProfileIndex = 0`
- `exporter = "sentry-to-speedscope"`

## Duplicate and ignore behavior

- If an output file already exists at the computed destination, skip conversion.
- If an input filename already ends with `.speedscope.json`, ignore it.
- Skipping is not an error.

## Error handling

Use idiomatic error handling for the target language.

At minimum, these conditions should be errors:

- invalid JSON
- missing required fields like `profile`, `frames`, `stacks`, or `samples`
- invalid stack indices
- invalid sample timestamps

Batch conversion may stop on first error or report errors per file, but all `tests.yaml` cases must pass.

## Output structure for generated implementations

Generate the minimal files needed to use and test the tool.

**Do generate:**

- implementation source file(s)
- test file(s)

**Do not generate unless explicitly needed by the language/tooling:**

- publish/package metadata for registries
- CI/CD configuration
- repository boilerplate unrelated to running the tool locally

## Testing

Tests are defined in `tests.yaml`.

Implementations must parse `tests.yaml`, generate native tests, and pass all of them.

### Test groups

`tests.yaml` contains:

- `fixtures` — reusable input and expected JSON documents
- `transform` — core conversion tests for parsed JSON -> parsed JSON
- `cli` — filesystem-and-argv tests for the command-line tool

### Fixture references

A test may refer to a fixture by name instead of repeating JSON.

In `cli` tests, file entries are expressed as path -> descriptor, where the descriptor is one of:

- `{ fixture: <fixture-name> }` for JSON content loaded from `fixtures`
- `{ json: <inline-json-document> }` for inline JSON content
- `{ text: <inline-text> }` for plain text content

### JSON comparison

Compare JSON structurally after parsing:

- object key order does not matter
- whitespace does not matter
- numeric values must match exactly

### Output serialization

To improve cross-language byte-for-byte consistency when writing JSON files, implementations should use a canonical text form:

- pretty-print with 2-space indentation
- end files with a trailing newline
- do not escape printable ASCII characters unnecessarily (for example, `<` and `>` should remain literal)
- when writing objects, emit keys in this order where present:
  - top level: `$schema`, `shared`, `profiles`, `name`, `activeProfileIndex`, `exporter`
  - `shared`: `frames`
  - profile object: `type`, `name`, `unit`, `startValue`, `endValue`, `samples`, `weights`
  - frame object: `name`, `file`, `line`

This canonicalization is recommended for output text stability, but tests still compare JSON structurally.

### CLI test execution model

For each CLI test:

1. Create a fresh temporary working directory.
2. Materialize the listed files.
3. Run the tool with the listed `argv` in that directory.
4. Assert expected files exist.
5. Assert expected missing files do not exist.
6. If an expected file is JSON, compare parsed JSON structurally.
7. Assert stdout contains the listed substrings.

Paths in `tests.yaml` use forward slashes. Normalize as needed for the host platform.

## Research links

- Vroom repository: https://github.com/getsentry/vroom
- Speedscope repository: https://github.com/jlfwong/speedscope
- Speedscope file format schema: https://www.speedscope.app/file-format-schema.json
