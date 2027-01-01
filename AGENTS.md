# Agents

## Versioning and tags

- The version of bloodlings is the pinned Blood compiler version in `flake.nix`
  (`version = "0.0.30"` at the time of writing). Do not invent a separate
  bloodlings version.
- Do not create, move, or push a version tag for ordinary changes. A version
  tag is only created when the Blood compiler version in `flake.nix` is bumped.
- When the compiler version is bumped, the tag name is exactly that compiler
  version string, with no prefix or suffix (for example `0.0.30`). Create an
  annotated tag on the commit that bumps the compiler version:

  ```sh
  git tag -a 0.0.30 -m "bloodlings 0.0.30"
  git push origin 0.0.30
  ```

  The same commit must update `flake.nix` (version, source hash, release URLs)
  and `flake.lock` if either input changes.

## Repository conventions

- Exercises are ordered `NNNN_name` under `exercises/`, one concept per
  exercise. Two files are the sole exception: `0111_sibling_tests` has a
  sibling `*_tests.blood` file.
- Every exercise starts compile-clean (so `blood check` passes on the whole
  package) and has failing tests initially. Solutions are not shipped.
- Every exercise file has a header explaining the task, `// HINT:` lines, and
  one `// I AM NOT DONE` marker at the end. Tests never contain the marker.
- `package.blood` intentionally has no `version` field: exercise `0117_packages`
  asks the learner to add `version: "0.1.0"`. Do not add it to the repository.
- Changes should keep `blood check` and `blood lint` clean. `blood-lint.json`
  records allowed tutorial-only lint findings and intentionally affine types.
- When adding or changing an exercise, update `OUTLINE.md` (status and
  description) and verify the initial state fails while a solved version passes.
