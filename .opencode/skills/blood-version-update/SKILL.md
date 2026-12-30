---
name: bloodlings blood version update
description: Update bloodlings' pinned Blood toolchain — bump flake pins, keep exercises compiling and lint-clean, tag the compiler version, and report std-lib curriculum opportunities. Use for Blood version bumps in this repo or when /update-blood delegates to it.
---

# bloodlings Blood version update

Inputs: TARGET is the Blood version to move to (if absent, read the latest release tag from https://api.github.com/repos/anomalyco/blood/releases/latest and strip the leading `v`). If /update-blood delegated to you, it supplies TARGET, the extracted Blood source path (with `releases/` notes), the old-skill path, and the updated skill path. Otherwise load the `blood` skill at `~/gearflake/dotfiles/opencode/skills/blood/SKILL.md` and fetch the vTARGET release archive for its release notes. When present, the cache directory `~/Projects/.blood-versions/vTARGET/` holds `source/` release notes, `old-skill/`, `signatures.txt` and `api-diff.txt` for analysis.

Before changing anything, compare the old skill (or the previously pinned version's docs) with the updated skill and read the release notes. Work only in this repository. Check `git status` first and never commit pre-existing unrelated changes.

Read `AGENTS.md` before editing. Key rules: the project has no separate version — it follows the pinned Blood compiler version; annotated tag `<TARGET>` is required on the bump commit when the compiler pin changes; `package.blood` intentionally has no `version` field (exercise `0117_packages` asks the learner to add one).

If the orchestrator supplied cached hashes (`$HOME/Projects/.blood-versions/vTARGET/pins.env`), run `~/gearflake/scripts/bump-blood-flake.sh <TARGET> .` from this repo root instead of editing `flake.nix` by hand. Otherwise bump the Blood pin in `flake.nix` directly:
- set `version = "TARGET"`
- refresh `sourceHash` with `nix store prefetch-file --unpack --json https://github.com/anomalyco/blood/archive/refs/tags/vTARGET.tar.gz`
- refresh each release asset hash (`macos-arm64`, `linux-x86_64`, `linux-arm64`) with `nix store prefetch-file --json <url>`
- keep SRI `sha256-...` format; leave unrelated dependencies unchanged
- update `flake.lock` only if an input changed

## Verify and fix

Root package, no lockfile. Verify:

```sh
nix develop --command env BLOOD_TOOLCHAIN=local blood check
nix develop --command env BLOOD_TOOLCHAIN=local blood lint
```

Both must be clean (`blood-lint.json` records allowed tutorial-only lint findings and intentionally affine types; update it only for genuinely tutorial-only new findings). `blood test` is intentionally not a pass gate: every exercise starts compile-clean with failing tests; never remove `// I AM NOT DONE` markers or make exercise tests pass. If an exercise must change, preserve its header/hints/marker and verify initial state fails while a solved copy passes; update `OUTLINE.md` when an exercise changes.

Fix compile/lint breakages in exercises minimally. Update factual version mentions in `AGENTS.md` and `README.md`. Per repo rules, create an annotated tag on the bump commit:

```sh
git tag -a <TARGET> -m "bloodlings <TARGET>"
git push --tags origin <TARGET>
```

Commit the bump and breakage fixes only, staging explicit paths (never `git add -A` over unrelated dirty files). Use a clear message naming the Blood version.

Push only when the commit contains nothing beyond the version bump, repo-required bump bookkeeping, and breakage fixes. Use plain `git push` (git rejects non-fast-forward pushes by default; there is no `--ff-only` push option). If you changed scope, applied refactors, or left required repo bump work undone, do not push; report exactly what remains.

Tagging is part of the compiler bump for this repo; push the branch and tag together only if the commit is bump + breakage fixes + required version refs, with no extra work.

Read-only analysis (do not apply): compare the previously pinned Blood version with TARGET using the release notes and old-vs-new skill diff, then inspect this repo for concrete useful standard-library or language changes — a new std function replacing hand-written code, a new feature simplifying code or removing a workaround, or changed/removed API behavior the project uses. Cite file paths and line numbers, explain the change and benefit, and state explicitly when there are none.

Specific focus: new std/language features as curriculum candidates (new exercises or updated explanations/hints, e.g. newer Box/Vec/Option/collections APIs), and new diagnostics/lint categories that tutorial exercises should demonstrate or avoid.

Report back: check/test commands and results, breakage fixes made, commit hash and push status (or why not pushed and what remains), and the read-only std-lib/language findings.
