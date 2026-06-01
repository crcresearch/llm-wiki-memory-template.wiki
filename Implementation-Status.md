---
type: index
up: "[[Home_llm-wiki-memory-template]]"
tags: [status, implementation, governance]
---

# Implementation Status

What is actually implemented in the template repo vs what is documented as aspirational. Updated whenever a feature lands, or when a documented feature is found to be unimplemented (in which case it migrates from one section to another and the migration is recorded in [[Wiki-Corrections-Log]]).

The wiki was authored after the template code shipped, from project notes. Some pages document the design as imagined rather than the code as written. This page is the reconciliation: the single normative answer to "is this a real feature today?"

## Implemented (in code on `main`)

| Feature / page | Location in code |
|---|---|
| [[Three-Operations]] (Ingest, Query, Lint) | `.claude/skills/wiki-*.md`, `.claude/commands/wiki-*.md`, `.cursor/rules/wiki-*.mdc` |
| [[Typed-Edges-and-Frontmatter]] | Convention enforced by procedures and SCHEMA |
| [[Verification-Gate]] | `wiki/agents/verification-gate.md`, referenced from 6 surface files |
| [[Discipline-Gates]] | `wiki/agents/discipline-gates.md` |
| [[PostToolUse-Hook]] (opt-in) | `wiki/agents/claude-code/templates/posttooluse-hook.sh`, installed via `setup.sh --posttooluse-hook` |
| [[Sync-Flow]] (the ALWAYS_FILES contract itself) | `scripts/update-from-template.sh`, `scripts/check-template-version.sh` |
| [[Log-Entry-Attribution]] | `wiki/init-wiki.sh --agent`, the per-overlay skills and commands |
| [[Agent-Overlays]] (claude-code, cursor) | `wiki/agents/claude-code/`, `wiki/agents/cursor/`, `.claude/`, `.cursor/` |
| [[Template-vs-Derived-Projects]] | Repo structure plus `scripts/instantiate.sh` |
| [[Governance]] (three-tier model) | Documentation only; no code dependency |
| [[Lesson-Hook-Type-Matters]] | Historical observation, encoded into the corrected PostToolUse-Hook |
| [[Lesson-Parallel-File-Drift]] | Historical observation, documented in init-wiki.sh MAINTENANCE NOTE |
| [[Lesson-Validation-Methodology]] | Documentation only (validation discipline) |
| [[Limitation-Prompt-Injection-Residual]] | Documents a real residual risk; not a feature |
| [[Applied-Example-Microelectronics-Tutor-Demo]] | External demo project, exists separately |

## Aspirational (designed, not yet implemented)

| Feature / page | What is missing | Next step |
|---|---|---|
| [[Knowledge-Graph-Pipeline]] | `scripts/kg/build-graph.sh`, Fuseki integration, SPARQL endpoint | A dedicated PR implementing the script and the loader; until then, citations on other pages are softened to "designed, not yet implemented" |
| `none` overlay as a true overlay | No `wiki/agents/none/` directory | `--agent=none` exists in `instantiate.sh` as a no-install flag; a true `none` overlay would document the no-agent path explicitly (probably not warranted) |
| Inverse typed edges | No declared inverse vocabulary in SCHEMA | Open issue [#3](https://github.com/crcresearch/llm-wiki-memory-template/issues/3); fix sketched in [[Limitation-Inverse-Edges-Missing]] |
| [[Multi-Agent-Write-Protocol]] | No agent overlay implements the protocol yet | Spec written (push-time-only design with complementary SessionStart auto-pull). Deterministic prototype lives in the template fork at `chrissweet/llm-wiki-memory-template:multi-agent-write-protocol-proto` (branched off `add-test-harness`); 9 scenarios PASS standalone and integrated into the test harness; CI green on ubuntu-latest and macos-latest. LLM-driven prototype and overlay reference implementation deferred until protocol direction is accepted upstream. |

## Partially implemented

| Feature / page | What works | What is missing |
|---|---|---|
| Cursor overlay (per [[Agent-Overlays]] and [[Limitation-Untested-Overlays]]) | Files install correctly via `wiki/agents/cursor/setup.sh`; structurally validated | Behavioral validation: no live Cursor session has confirmed the procedures fire as designed |

## In review (open PR, not yet merged into template `main`)

| Feature / page | Where it lives | PR |
|---|---|---|
| [[Test-Harness]] | `chrissweet/llm-wiki-memory-template` branch `add-test-harness`; `scripts/test-mvp/` + `.github/workflows/test-harness.yml` | [#10](https://github.com/crcresearch/llm-wiki-memory-template/pull/10) (addresses issue #5; CI green on ubuntu-latest + macos-latest) |

## See also

- [[Wiki-Corrections-Log]]: chronological record of corrections made to align the wiki with code reality
- [[Lesson-Validation-Methodology]]: how to catch this kind of drift earlier (structural + behavioral validation)
