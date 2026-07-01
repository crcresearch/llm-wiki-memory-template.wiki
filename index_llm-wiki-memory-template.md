---
type: index
up: "[[Home_llm-wiki-memory-template]]"
---

# Index — llm-wiki-memory-template

Catalog of all wiki pages, organized by category.

## Overview
- [Home](Home_llm-wiki-memory-template): project summary and navigation
- [Schema](SCHEMA_llm-wiki-memory-template): conventions and operations reference
- [Log](log_llm-wiki-memory-template): chronological record of wiki activity

## Foundation
- [Wiki-LLM-Pattern](Wiki-LLM-Pattern): compounding wiki vs RAG, three-layer architecture
- [Three-Operations](Three-Operations): Query, Ingest, Lint
- [Template-vs-Derived-Projects](Template-vs-Derived-Projects): template scaffolding vs instantiated project
- [Governance](Governance): three-tier model (base / variant / derived project), placement rule for new features, rebase discipline as variants proliferate
- [Agent-Overlays](Agent-Overlays): Claude Code, Cursor, none
- [Typed-Edges-and-Frontmatter](Typed-Edges-and-Frontmatter): frontmatter conventions, edges as interface operations

## Mechanisms
- [Knowledge-Graph-Pipeline](Knowledge-Graph-Pipeline) (PR #14): rdflib + pyshacl in-process; SPARQL over wiki frontmatter, optional Fuseki
- [Verification-Gate](Verification-Gate): four-criteria pre-commit gate (PR #1)
- [Discipline-Gates](Discipline-Gates): universal rationalizations always wrong (PR #1)
- [PostToolUse-Hook](PostToolUse-Hook): advisory write-time reminder
- [Log-Entry-Attribution](Log-Entry-Attribution): `by:` line + one commit per entry (PR #4)
- [Sync-Flow](Sync-Flow): the template-manifest sync contract for template updates
- [Test-Harness](Test-Harness) (in review, PR #10): bash test harness + GitHub Actions workflow for structural validation
- [Multi-Agent-Write-Protocol](Multi-Agent-Write-Protocol) (aspirational): collision-free multi-agent writes via OCC with semantic retry
- [Adopt-Existing-Repo-Design](Adopt-Existing-Repo-Design) (in design, issue #6): inverted-authority adoption path for existing repos, ADD allowlist + host-owned TOUCH grants computed at runtime

## Lessons learned
- [Lesson-Parallel-File-Drift](Lesson-Parallel-File-Drift): same content in two files
- [Lesson-Hook-Type-Matters](Lesson-Hook-Type-Matters): prompt-type hooks cannot be advisory
- [Lesson-Validation-Methodology](Lesson-Validation-Methodology): structural + behavioral testing
- [Lesson-Template-Contribution-Discipline](Lesson-Template-Contribution-Discipline): four universal rationalizations for AI agents contributing PRs to the template itself (single-writer default, scope creep, speculative PR numbers, state-locking test assertions). Sister page to Discipline-Gates at the contribution layer
- [Lesson-Gitignore-Anchor-Propagation](Lesson-Gitignore-Anchor-Propagation): leading-slash `.gitignore` entries anchor to whatever repo they end up in; shipping a template-local block through `ALWAYS_FILES` silently shadowed derived projects' real `CLAUDE.md` and `.claude/` paths (2026-06-18 bug report against template HEAD `80e2ee6`, fix in PR #39)
- [Lesson-Bash32-Empty-Array-Hazard](Lesson-Bash32-Empty-Array-Hazard): on macOS bash 3.2 + `set -u`, `"${arr[@]}"` of a never-pushed empty declared array fires `unbound variable`; invisible on Linux bash 4+ so only surfaces when a fixture's grant pattern reaches the asymmetric empty-array case on macOS CI (2026-06-25, `feature/adopt-sh` Tier-1 fixture, fix in commit `57457db`)

## Open limitations
- [Limitation-Prompt-Injection-Residual](Limitation-Prompt-Injection-Residual): dominant residual risk
- [Limitation-Inverse-Edges-Missing](Limitation-Inverse-Edges-Missing): issue #3, no declared edge inverses
- [Limitation-Untested-Overlays](Limitation-Untested-Overlays): Cursor and `none` not behaviorally validated

## Applied examples
- [Applied-Example-Microelectronics-Tutor-Demo](Applied-Example-Microelectronics-Tutor-Demo): wiki-llm as undergraduate tutor
- [Lessons-Learned-From-model_fusion](Lessons-Learned-From-model_fusion): field report from a long Claude Code session in `PaperAnalyticalDeviceND/model_fusion` (NIR + PAD pharma analytics, 43 wiki pages, ~5 months of curation). Surfaces 12 implementation gaps verified against current template HEAD `88f4624` (2026-06-12): 0 fully addressed, 3 partial, 9 still missing. The separate "recursive bootstrap" finding is RESOLVED in PR #25 via `scripts/instantiate.sh --dev-self`
- [Analysis-of-model_fusion-Recommendations](Analysis-of-model_fusion-Recommendations): assessment of the 12 recommendations above. Endorses #1, #4, #8, #9(b) as the high-value cluster; pushes back on #10 (variant proliferation), #6 (wrong mechanism — belongs in lint over the KG), #11 (overlaps with auto-compact), #2 (false-positive risk). First page filed under `type: analysis`, which is itself recommendation #4 — the page is empirical evidence for the gap
- [Analysis-of-Wiki-Push-Race-Pattern](Analysis-of-Wiki-Push-Race-Pattern): reclassification of [Multi-Agent-Write-Protocol](Multi-Agent-Write-Protocol) from "aspirational" to "empirically needed, prototype shipped, wiring is the gap" based on a 2026-06-12 production collision in `web_forager` (3-4 human+agent teams; 20 commits of drift in the interim; log file conflict; ~3 min manual recovery). Recommends wiring `wiki_push` into the agent overlay's actual write path; rename the proto dir; pre-push hook as belt-and-suspenders. Second `type: analysis` page
- [OKF-Alignment-Ideas](OKF-Alignment-Ideas): working analysis of whether and how to align with Google's [Open Knowledge Format v0.1](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md). Includes empirical GitHub Wiki link-rendering results (only `[[wikilink]]` is existence-checked; OKF's `[name](/path.md)` form is broken in GitHub Wiki) and a recommendation across three vectors (frontmatter superset, drop reserved-filename namespacing once Obsidian aggregation moves to subdirectory-per-wiki, migrate body links to `[[wikilinks]]`). Third `type: analysis` page
- [Knowledge-Bundles-Framing](Knowledge-Bundles-Framing): paper-brief synthesis written 2026-06-26. Reframes the template as an agentic knowledge-bundle system using OKF v0.1 terminology as the formalisation anchor; names the discipline layer (verification gate, write protocol, typed-edge ontology, KG, federation) as the contribution on top of the bundle format. Assumes the OKF-Alignment-Ideas recommendations are resolved; carries a current-implementation-status footer naming shipped vs forward
- [Cursor-Overlay-Validation](Cursor-Overlay-Validation): first live validation of the Cursor overlay on a real adopting project (2026-06-30); closes the README's "shipped but unvalidated" gap with empirical evidence — 4 behavioural tests pass (proactive read, link discipline without reminder, `@wiki-experiment` write end-to-end, honest reporting); 2 non-blocking observations nameable. Fourth `type: analysis` page

## Governance and meta
- [Implementation-Status](Implementation-Status): current real vs aspirational classification for every wiki page
- [Wiki-Corrections-Log](Wiki-Corrections-Log): chronological record of corrections made to align the wiki with code
