# Reproduction evidence

## Isolated value constraints

**384/384 outcomes matched the predeclared expectations** on Node v22.22.3,
Linux x64 (88,237 ms including process startup). The 16 fixtures still cover
six schema families and one no-schema control. Across both SDKs, runtimes,
validators and three repeats, there were 132 passes, 162 call rejections and
90 discovery blocks.

The three new captures use the schema and result from `value-constraints-valid`,
changing just one thing each: a count below the minimum, a status outside the
enum, or one additional property. Each produced 18 `call:OUTPUT_REJECTED`
outcomes and six `discovery:CODEGEN_BLOCKED` outcomes. The latter are the
default validator in the no-codegen runtime, where discovery fails before a
call can test the keyword. For the valid counterpart those same six profiles
blocked at discovery and the other 18 passed.

Run `npm run benchmark` to regenerate the complete report, including any
mismatches. The checked-in report below describes the earlier corpus.

## v0.2 verification, 11 November 2026

After adding profile selection, all **312/312** full-matrix outcomes still matched the fixed expectations. Eight regression tests passed, including selected-profile acceptance, invalid-output rejection, invalid options and unchanged default/demo behavior. Measured on Node v24.22.1, Linux x64, AMD EPYC 9V74; wall time 58,495 ms including process startup. The November [raw report](reports/benchmark.json) records all outcomes and the v0.2 lockfile hash. This reruns the existing thirteen-fixture corpus; it adds no new schema families or real-client certification.

A packed installation was also run outside the checkout and reproduced the eight-profile demo. GitHub CI status is reported separately from these local measurements.

## Expanded corpus, 9 November 2026

**312/312 profile outcomes matched fixed expectations.** Thirteen original synthetic fixtures × two pinned SDKs × two runtimes × two validators × three repeats. The corpus covers six output-schema families: echo, nested required objects, integer array items, local `$defs`/`$ref`, nullable `anyOf`, and enum/range/additional-property constraints. Each family has a conforming and nonconforming captured result; a no-output-schema fixture is the control.

The combined value-constraints negative case violates several constraints; it establishes rejection of that capture, not independent coverage of each keyword. Other families isolate the stated mismatch. Three repeats measure consistency, not additional schema coverage.

All 72 default-validator/no-codegen runs with output schemas failed at discovery as expected. Every other profile accepted conforming captures and rejected nonconforming captures. The no-schema control was accepted everywhere. These are expected outcomes, not 312 successful tool calls.

Measured with Node v24.22.1, Linux x64, AMD EPYC 9V74 80-Core Processor. Wall time: 67266 ms, including process startup; no speed superiority is claimed. Seven regression tests passed. [Raw report](reports/benchmark.json) includes every outcome, fixture SHA-256, lockfile SHA-256, runtime and measurement timestamp. [Fixed manifest](examples/benchmark-cases.json) records expectations.

Run `npm ci`, `npm test`, then `npm run benchmark`. CI runs the same corpus on Node 22 and 24 and retains the raw report, including failures. Local measurements do not establish CI success. This remains synthetic replay over in-memory transport, not production-client certification.

## Initial echo reproduction, 8 November 2026

Measured on 2026-11-08T13:07:31.998Z using Node v24.22.1, linux x64.

**72/72 observed profile outcomes matched predeclared expectations.** Seven automated tests passed locally. Wall time for the full 72-profile run: 21769 ms; this includes process startup and is not a performance comparison.

## Design

Three original synthetic fixtures × two pinned SDK versions × two Node runtime profiles × two validators × three repeats = 72 independent client runs.

1. Valid output schema and conforming structured result: six accepted profiles; two default-validator/no-codegen discovery failures per repeat.
2. Same schema with a number where a string is required: six output rejections; two discovery failures per repeat.
3. Control with no output schema: all eight profiles accept the capture per repeat.

A correct rejection is an expected outcome, not a successful tool call. Raw per-phase evidence is retained in [reports/benchmark.json](reports/benchmark.json). Both SDK versions exhibit the same pattern on these fixtures; no version is declared universally better.

## Reproduce

```sh
npm ci
npm test
npm run benchmark
```

The benchmark writes a fresh measured report. `npm test` covers the known failure, mitigation, invalid output, control, ordered calls after rejection, bounded input, report privacy and CLI behaviour. The included GitHub Actions workflow will exercise Node 22 and 24; local results alone do not establish CI success.

## What this does not establish

No live Brave service, production workload, Python client, desktop client, Cloudflare runtime, model API, HTTP transport or end-user adoption was tested. Node's no-codegen flag reproduces a restriction, not an entire edge environment. The expanded corpus covers six output-schema families; it is not representative of all JSON Schema constructs. Acceptance of captured output says nothing about server business logic or input validation.
