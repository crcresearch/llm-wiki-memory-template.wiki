---
type: index
up: "[[Home_llm-wiki-memory-template]]"
---

# Log — llm-wiki-memory-template

Chronological record of wiki activity.

## [2026-05-20] create | Wiki initialized
- by: Chris Sweet via claude-code
- Scaffolded wiki structure with namespaced navigation files (Home, index, log, SCHEMA) authored to match the canonical create-mode output of `wiki/init-wiki.sh`
- Wiki cloned to sibling path `../llm-wiki-memory-template.wiki/` rather than `wiki/<repo>.wiki/` to avoid semantic collision with the template's `wiki/` scaffolding directory; consequence: `Home_<repo>` `up: "[[WIKI-INDEX]]"` is a deliberate dangling reference for this layout
- Ready for first ingest

## [2026-05-20] ingest | Initial knowledge dump of template pattern, mechanisms, lessons, limitations
- by: Chris Sweet via claude-code
- Authored 18 content pages across five categories: foundation (5: Wiki-LLM-Pattern, Three-Operations, Template-vs-Derived-Projects, Agent-Overlays, Typed-Edges-and-Frontmatter), mechanisms (6: Knowledge-Graph-Pipeline, Verification-Gate, Discipline-Gates, PostToolUse-Hook, Log-Entry-Attribution, Sync-Flow), lessons (3: Parallel-File-Drift, Hook-Type-Matters, Validation-Methodology), limitations (3: Prompt-Injection-Residual, Inverse-Edges-Missing, Untested-Overlays), and applied examples (1: Microelectronics-Tutor-Demo)
- Captured the substance of merged PRs: PR #1 (discipline gates, verification gate, PostToolUse hook) and PR #4 (log entry attribution, one-commit-per-entry), including the review feedback patterns and post-mortem lessons surfaced during structural + behavioral testing
- Filed three open limitations explicitly: prompt-injection residual risk (not pattern-specific), missing edge inverses (issue #3, surfaced during PR #4 behavioral testing), and untested non-Claude-Code overlays (Cursor, none)
- Used typed edges (`extends:`, `criticizes:`, `supports:`) wherever the relationship is clear; treated `criticizes:` as the right edge from a Limitation page to the concept it limits, and from a Lesson page to the prior approach it corrects
- Index updated with all 18 pages organized by category; every page has at least 2 outbound links and a See also section
- Verification gate criteria all pass: index updated, log entry being appended (this one), cross-references bidirectional, frontmatter present and non-`untyped` on every page

## [2026-05-23] ingest | Governance — three-tier model for proliferating variants
- by: Chris Sweet via claude-code
- Filed [Governance](Governance) in the Foundation category in response to the wiki-llm pattern spreading beyond the base template into specialized variants (chrissweet/llm-wiki-tutor-template, with codebase-onboarding and grant-authoring siblings under discussion after the symposium demo and SIMBA collaboration)
- The page extends [Template-vs-Derived-Projects](Template-vs-Derived-Projects) by introducing a third tier (variant template) between the base and an instantiated project; the placement rule, fork-vs-flag criteria, rebase discipline, graduation trigger, and ownership / drift detection all derive from the three-tier model
- Cross-references the existing [Sync-Flow](Sync-Flow) for the ALWAYS_FILES contract (escalated one tier — variants rebase from base the same way derived projects rebase from variants) and [Lesson-Parallel-File-Drift](Lesson-Parallel-File-Drift) for the same footgun escalated to the variant tier
- Three open questions flagged for resolution as the variant population grows beyond two or three: variant discovery, versioning (pin to SHA vs HEAD), cross-variant features
- Home and Index updated in the Foundation category adjacent to Template-vs-Derived-Projects
