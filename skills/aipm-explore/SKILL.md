---
name: aipm-explore
description: Locate code, trace call chains, or inventory reusable capabilities in read-only mode, establishing actual paths and check entry points for later changes; does not modify code or develop a plan.
license: MIT
metadata:
  version: "0.4.0"
---

# Explore code in read-only mode

Choose the smallest reading scope for a concrete question and stop once the evidence supports the next decision. Follow project rules and actual permissions. Do not modify files, install dependencies, or run builds, tests, or commands that open windows or change state.

## Choose the scope

| Level | Suitable task | Approach |
| --- | --- | --- |
| quick | One symbol, setting, or error location in a known repository | Search directly with `rg`/file search; read the relevant definition and callers |
| medium | One feature spanning several files | Trace entry point → state/logic → output, checking related components and tests |
| thorough | An unfamiliar large repository or multiple subsystems | Run existing structure-collection scripts first, then explore along actual module boundaries |

Do not rescan a known repository in full. Read only the necessary surroundings of functions. Use tools to collect directory sizes and script lists rather than guessing.

## Deliver evidence

Confirm key call/data flows, reusable components or modules, related tests, and actual quick-check entry points. Check against project `AGENTS.md`/`DESIGN.md`, defined scripts, and CI. If `oil-dev` development conventions exist, use their commands and protected scopes.

Briefly report precise `file:line` locations, symbols and responsibilities, reuse locations, check entry points, and unknowns. Separate code facts from product choices; do not report unexecuted commands as passing.

Use authorized read-only subagents only for nonoverlapping subsystems where isolation/parallelism is worthwhile. Do not require a fixed number at any level, inherit the entire history, or claim a model switch that was not actually specified. If delegation is unsupported, use targeted sequential reading.

## Resources on demand

- For orientation in an unfamiliar repository, run [repo_map.py](scripts/repo_map.py). See [collection and preferences](references/tools-and-preferences.md) for arguments, preferences, and commands. Reading the script source first is unnecessary.
- Only when parallel exploration is needed, read [module boundaries and result format](references/parallel-exploration.md); pass only relevant directories and goals.

Finish exploration by reporting facts; do not also modify code or develop a plan unless requested. Use aipm-plan for subsequent planning or aipm-govern for documentation/test governance, reusing this evidence directly. See SOURCE-NOTICE.md in this directory for provenance and licensing.
