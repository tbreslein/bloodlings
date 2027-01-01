# bloodlings

Small exercises to get you used to reading and writing
[Blood](https://blood-lang.org) — in the spirit of
[rustlings](https://github.com/rust-lang/rustlings) and
[ziglings](https://codeberg.org/ziglings/exercises).

Each exercise is a small Blood file with something wrong in it and a test
that shows the problem. Fix the code, make the tests pass, delete the
`// I AM NOT DONE` line, and move on. See [OUTLINE.md](OUTLINE.md) for the
full 129-exercise curriculum, all implemented under `exercises/`.

## Prerequisites

You need the `blood` compiler (0.0.30 or newer).

With Nix, this repository's flake provides it:

```sh
direnv allow        # or: nix develop
blood --version
```

Otherwise install Blood by following
<https://github.com/anomalyco/blood> and put `blood` on your `PATH`.

## Usage

From the repository root:

```sh
./bloodlings          # run the next incomplete exercise
./bloodlings hint     # show its hint
./bloodlings check    # test every exercise, show progress
./bloodlings list     # list exercises and status
./bloodlings run 1    # run a specific exercise by number or name
./bloodlings reset 1  # restore an exercise file with git
```

A usual loop:

1. `./bloodlings` prints the next exercise file and runs its tests.
2. Edit the file under `exercises/`.
3. Re-run `./bloodlings` until the tests pass.
4. Delete the `// I AM NOT DONE` line at the bottom of the file.
5. Run `./bloodlings` again to confirm and move to the next one.

You can also run the tests directly with `blood test exercises/0001_hello/hello.blood`
or `blood check` for the whole package.

## How it works

- Exercises live in `exercises/NNNN_name/` and use ordinary Blood `test`
  blocks, so the compiler and test runner are the whole judge.
- Status is not stored in a file: an exercise is complete when its file has
  no `// I AM NOT DONE` marker and `blood test` passes for it.
- Hints are `// HINT:` comment lines at the top of each exercise.
- The `bloodlings` shell script runs the commands above. No build step, no
  extra dependencies.

## Credits

Inspired by rustlings and ziglings. Exercise mechanics (`// I AM NOT DONE`,
hints, sequential runner) follow rustlings. Licensed under the MIT License;
see [LICENSE](LICENSE).
