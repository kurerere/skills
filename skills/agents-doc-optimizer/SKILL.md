---
name: agents-doc-optimizer
description: Audit and refactor repository-level agent instruction files (AGENTS.md, CLAUDE.md, GEMINI.md, .cursor/rules, copilot-instructions.md, etc.) for frontier models. Use when the user asks to optimize, trim, deduplicate, or modernize AGENTS docs, reduce prompt bloat, or clean up over-specified AI instructions in a project.
---

# Agents Doc Optimizer

Audit and refactor all agent instruction documents in the current project so they work optimally with frontier models.

Core premise: frontier models already reason, verify, and explore codebases well. Excessive instructions degrade quality by triggering unnecessary tool calls, amplifying rule conflicts, and burying real project invariants in noise. Every surviving line must earn its token cost.

## 1. Scope & Ground Truth

1. Recursively discover all agent instruction files in the repo: AGENTS.md, CLAUDE.md, GEMINI.md, .cursorrules, .cursor/rules/**, .github/copilot-instructions.md, and nested subdirectory equivalents.
2. Read the repo's ground-truth files first (README.md, package/build manifests, linter/formatter configs, CI workflows) so you can distinguish truly non-obvious rules from facts any model can already infer from the codebase.

## 2. Five-Lens Audit

Evaluate every section and rule through five actions:

- Delete (Prompt Debt & Redundancy): Remove legacy prompting tricks ("think step by step", "double-check your work", "be maximally thorough", persona fluff), generic software engineering advice, and static facts directly readable from code or configs (hand-maintained directory trees, language/framework summaries).
- Offload to Tooling: Replace prose style guides (indentation, naming, import order) with the single command or CI check that enforces them. If no linter exists, flag it as a tooling gap rather than bloating prose.
- Resolve Conflicts & Scope: Check for contradictions within a file and across root/subdirectory/role files. Apply the scope test to every rule: "Should every agent and task entering this directory obey this?" If not, move it to a subdirectory AGENTS.md or an on-demand reference doc. State precedence explicitly only if multiple layers exist (current task > role/subdirectory > root, except root safety rules).
- Layer & Compress: Keep root instruction files lean (target under 150 lines; shorter is better). Extract long, infrequent SOPs (releases, migrations, onboarding) into linked docs loaded only when needed.
- Keep & Sharpen: Retain high-signal, non-obvious project truths: exact copy-pasteable build/test/lint commands, non-default tool choices (e.g., pnpm over npm, uv over pip), real repo/environment gotchas, and hard off-limits boundaries. Verify every retained command actually exists in the repo.

## 3. Execution Protocol

1. Protect real invariants: Before deleting a quirky or hyper-specific rule, check the codebase or git log to see if it prevents a real recurring failure. If intent is unclear, keep it and flag it for the user instead of silently dropping it.
2. Show a unified .diff view before editing: Do not modify files until the user confirms. Present:
   - A concise audit summary: files scanned, before/after line counts, key deletions/offloads/conflicts resolved, and any uncertain rules requiring confirmation.
   - A unified .diff patch per file (including any newly split subdirectory or reference files) showing the exact proposed changes.
   Apply the edits only after the user approves or adjusts the diff, unless they explicitly ask to edit in place without preview.
3. Rewrite style: Use direct, imperative phrasing. Prefer concrete commands and verifiable criteria over abstract principles. Never introduce new prompt debt while rewriting.

## Gotchas

- Do not flatten hierarchy blindly: Merging subdirectory AGENTS.md files into the root causes global over-triggering across unrelated tasks.
- Do not hallucinate commands: Only write commands verified against package.json, Makefile, pyproject.toml, or actual scripts in the repo.
- Do not leave stale cross-references: When splitting or deleting sections, update any links or references across sibling agent docs (e.g., CLAUDE.md pointing to AGENTS.md).
