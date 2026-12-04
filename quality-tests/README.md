# Quality test results

This folder stores results of qualitative smoke tests from [ai-model-tests](https://github.com/ildargiv/ai-model-tests).

These are **capability/quality checks** (SVG, games, coding, instruction following, tool-use, Blender, agentic tasks). They are **not** performance benchmarks and must not be mixed with tok/s or TTFT anchor numbers.

## Hierarchy

Results are organized by **model** and **quant** (and then by run):

```text
quality-tests/
  README.md
  results/
    <model-slug>/
      <quant-slug>/
        <YYYY-MM-DD_HHMM>_<engine-or-runtime>/
          run.md
          artifacts/
            <test-id-lowercase>/...
```

### Naming rules

- `<model-slug>`: lowercase, short, stable. Examples: `qwen3.8-flash-next`, `deepseek-v4.1-flash`, `qwen3.5-27b`.
- `<quant-slug>`: lowercase quant/format name. Examples: `iq3_xxs`, `iq2_xxs`, `ud-q4_k_xl`, `q4_k_m`, `fp16`.
- `<engine-or-runtime>`: engine/build used for the run. Examples: `strata-0.1.60`, `basalt-v0.6.0-v100.1`, `llama-cpp-b1234`.
- Run folder time is local or UTC, but be consistent inside the run and write it in `run.md`.

Example:

```text
results/
  qwen3.8-flash-next/
    iq3_xxs/
      2026-12-05_1430_strata-0.1.60/
        run.md
        artifacts/
          svg-001/output.svg
          if-001/output.json
```

## What to save

Minimum:
- `run.md` (metadata + results table)

Recommended:
- `artifacts/<test-id>/` with raw output and produced files (svg/png/html/json/py/blend/log)

## run.md template

```md
# Quality test run

## Meta
- Date/time:
- GPU/HW:
- Model:
- Quant:
- Engine/runtime:
- Context:
- Settings (temp, top_p, top_k, seed, max_tokens):
- Test suite: ai-model-tests (commit/version):
- Tester:

## Results

| Test | Result | Score | Notes | Artifact |
|---|---|---:|---|---|
| SVG-001 | PASS/PARTIAL/FAIL | 0/8 |  | artifacts/svg-001/ |
| IF-001  | PASS/PARTIAL/FAIL | 0/8 |  | artifacts/if-001/ |

## Notes
- Failures / anomalies:
- Follow-up:
```

## Rules

- Do not invent scores or outcomes.
- A failed test is a valid result; record it.
- Keep prompts/artifacts reproducible where possible.
- If a test prompt was changed, record the change (prefer using the canonical test ID/prompt from ai-model-tests).
