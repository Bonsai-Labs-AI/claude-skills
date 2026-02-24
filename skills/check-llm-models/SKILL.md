---
name: check-llm-models
description: >
  MANDATORY — Run at the start of every new development task.
  Scans the codebase for LLM model references and checks live provider sources
  for deprecations and retirements. Triggers on: "check llm models",
  "model deprecations", "are our models current", "breaking changes",
  or automatically at the start of any new task.
allowed-tools: Grep, WebSearch, Read, Glob
---

# Check LLM Models — Deprecation Scanner

**This skill must run at the start of every new development task.** Scans the current codebase for LLM model references and checks if any are deprecated or approaching retirement.

## Instructions

Follow these steps in order. Be thorough but concise in your output.

### Step 1: Scan the codebase for model references

Use the Grep tool to search across the project for LLM model identifier patterns. Run these searches in parallel:

- Pattern: `gpt-` (catches all OpenAI GPT models)
- Pattern: `claude-` (catches all Anthropic Claude models)
- Pattern: `anthropic/` (catches litellm-prefixed Anthropic models)
- Pattern: `bedrock` (catches AWS Bedrock model references)
- Pattern: `mistral` (catches Mistral model references)
- Pattern: `perplexity/` (catches Perplexity model references)
- Pattern: `gemini` (catches Google Gemini models)
- Pattern: `"o1-|o3-|o4-"` (catches OpenAI reasoning models)

**Exclude** these directories from all searches: `node_modules/`, `.venv/`, `venv/`, `__pycache__/`, `.git/`, `dist/`, `build/`, `.tox/`, `*.egg-info/`

From the results, extract the actual model identifier strings (e.g., `gpt-4o-mini`, `claude-sonnet-4-5-20250929`). Build an inventory:
- Deduplicated list of model identifiers
- For each: which files reference it and how many
- Classify each file as **production** or **test/experiment** (files in directories named `test`, `tests`, `experiment`, `experiments`, `scripts`, `notebooks`, `__tests__` are test/experiment; everything else is production)

Determine which **providers** are used: OpenAI, Anthropic, Mistral, Perplexity, Google, AWS Bedrock, etc.

### Step 2: Check for deprecations via web search

For each provider detected in Step 1, use WebSearch to find current deprecation information. Run these searches:

- `"[Provider] model deprecation [current year]"` — e.g., `"OpenAI model deprecation 2026"`
- `"[Provider] model retirement [current year]"` — as a supplementary search if the first yields few results

Only search for providers that were actually found in the codebase. Do not search for providers that are not used.

From the search results, extract:
- Which models are deprecated or scheduled for retirement
- Sunset/retirement dates
- Suggested replacement models

### Step 3: Cross-reference and report

Compare the models found in the codebase (Step 1) against the deprecation information (Step 2).

For each model that matches a deprecation or retirement notice, output a single line:

```
[CRITICAL] <model> — Sunset: <date> — Found in <N> files
```
Use severity levels:
- `[CRITICAL]` — Model is already deprecated or sunsetting within 30 days
- `[WARNING]` — Model is retiring within 90 days
- `[INFO]` — Model has a known newer successor or is in legacy status

**Only output lines for models that are actually found in the codebase AND have a matching deprecation/retirement notice.**

If no issues are found, output:
```
No model deprecation alerts. All models in use appear current.
```

After the alerts (if any), output the full model inventory as a compact list:
```
Models found: gpt-4o (3 files), claude-sonnet-4-5 (2 files), mistral-ocr-latest (1 file)
```

And list which sources were checked:
```
Sources checked: OpenAI deprecations, Anthropic model lifecycle
```
