# Quality test results (model capability smoke tests)

Want to test an AI model on this GPU and compare it with others? You can run the same tests we use and publish your result here.

## Where the tests come from

All test prompts and scoring checklists are in the public test suite:

**[ildargiv/ai-model-tests](https://github.com/ildargiv/ai-model-tests)**  
Site: https://ildargiv.github.io/ai-model-tests/

The suite includes 28 reproducible smoke tests: SVG, mini-games, single-file apps, instruction following, extraction, code repair, reasoning, tool-call discipline, Blender scripts, and agentic LightCraft/City3D tasks.

These are **quality/capability tests** (PASS / PARTIAL / FAIL). They are separate from performance numbers (tok/s, TTFT).

## How to run and publish your result

1. **Pick a model + quant** you want to test (example: `qwen3.8-flash-next` / `iq3_xxs`).
2. **Pick tests** from [ai-model-tests](https://github.com/ildargiv/ai-model-tests) (start with 3-5 easy ones: `IF-001`, `REASON-001`, `SVG-001`, `GAME-001`).
3. **Run the prompt exactly as written** and save the raw output/artifact.
4. **Score it** by the checklist in the test file (`PASS` / `PARTIAL` / `FAIL`).
5. **Publish your result**:
   - **This GPU journal (best for this card):** open a Pull Request adding your run folder here, or open an Issue with your `run.md` + artifacts.
   - **Main test repo (any GPU/CPU/Mac):** publish in [ai-model-tests/results](https://github.com/ildargiv/ai-model-tests/tree/master/results) using the same model/quant/reasoning/run structure (grouped by GPU).

Your result is useful even if it fails. Failed/partial runs help others choose models and quants.

## Popular models to test (suggestions)
- Small: `llama-3.2-3b` (Q4_K_M), `qwen2.5-7b-instruct` (Q4_K_M)
- Mid: `qwen3.5-27b` (Q4_K_M / IQ3_XXS), `gemma-3-27b` (Q4_K_M)
- Large/MoE: `qwen3.8-flash-next` (IQ3_XXS / UD-Q4_K_XL), `deepseek-v4.1-flash` (IQ2_XXS)

Pick any model/quant you actually use — this list is only a starting point.

## Result hierarchy (models + quants + reasoning level)

```text
quality-tests/
  README.md
  results/
    <model-slug>/
      <quant-slug>/
        <reasoning-slug>/
          <YYYY-MM-DD_HHMM>_<engine-or-runtime>/
            run.md
            artifacts/
              <test-id-lowercase>/...
```

### Naming rules

- `<model-slug>`: lowercase, stable. Examples: `qwen3.8-flash-next`, `deepseek-v4.1-flash`, `qwen3.5-27b`.
- `<quant-slug>`: quant/format. Examples: `iq3_xxs`, `iq2_xxs`, `ud-q4_k_xl`, `q4_k_m`, `fp16`.
- `<reasoning-slug>`: reasoning/thinking level. Examples: `default` (no thinking mode), `no-think`, `think-low`, `think-medium`, `think-high`, `reasoning-on`.
- `<engine-or-runtime>`: engine/build used. Examples: `strata-0.1.60`, `basalt-v0.6.0-v100.1`, `llama-cpp-b1234`.

Example:

```text
results/
  qwen3.8-flash-next/
    iq3_xxs/
      think-high/
        2026-12-05_1430_strata-0.1.60/
          run.md
          artifacts/
            svg-001/output.svg
            if-001/output.json
```

## `run.md` template

```md
# Quality test run

## Meta
- Date/time:
- GPU/HW:
- Model:
- Quant:
- Reasoning level: (default / no-think / think-low / think-medium / think-high / reasoning budget)
- Engine/runtime:
- Context:
- Settings (temp, top_p, top_k, seed, max_tokens, reasoning_budget):
- Test suite: ai-model-tests (commit/version):
- Tester (GitHub):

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
- A failed test is a valid result; record it as-is.
- Keep prompts/artifacts reproducible where possible.
- If you changed a test prompt, write exactly what changed (prefer canonical prompts from ai-model-tests).
- Do not mix quality results with performance anchors (tok/s, TTFT).
