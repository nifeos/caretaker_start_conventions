# Contributing

Issues first: the bug report and feature request forms are the front door, and blank issues are
off so a report lands in a shape somebody can act on. Changes go through pull requests. The gate
is the shared workflows from
[`partsfoundry/crate-workflows`](https://github.com/partsfoundry/crate-workflows) at the commit that
[`ci.yml`](.github/workflows/ci.yml) pins: `check.yml` and `proofs.yml` on every pull request, and
`mutation.yml` and `weekly.yml` on their schedules. A red job names its own fix.

## Who contributes

Outside contributions are welcome and are reviewed by what the diff does and what the tests, and any
proofs the crate has, say. Contributors may use any tools they like. Whether to say which is up to
the author; the project neither requires nor forbids it, and no gate reads a commit message for a
`Co-Authored-By:` trailer.
The maintainers' agents add a `Co-Authored-By:` trailer naming their model to every commit, and the
optional `commit-msg` hook asks for it on any commit made from an agent's shell (see Git hooks). An
outside contributor who uses an agent and would rather not name it leaves the hooks off.

## Git hooks

The repository keeps optional hooks in `.githooks/`. Enable them in your checkout with:

    git config core.hooksPath .githooks

Turn them off again with `git config --unset core.hooksPath`.

With them enabled, `commit-msg` requires a `Co-Authored-By:` trailer with a non-empty value on a
commit made from a shell where `CLAUDECODE=1`, `OPENCODE=1` or `HERMES_SESSION_ID` is set, and
leaves a commit with none of them set untouched; a merge commit is exempt. The `pre-commit`,
`pre-merge-commit` and `pre-push` hooks refuse a commit, merge or push in a worktree whose open pull
request names another lane owner than the worktree's `lane.owner`; they allow where `lane.owner` is
unset, as in a contributor's checkout. The hooks run only in your local checkout, and no pull
request check depends on them.

## Running the gates locally

Run these commands from the repository root:

- Formatting: `cargo fmt --check`.
- Lints: `cargo clippy --all-targets -- -D warnings`, and for each bare-metal target
  `cargo clippy --target <target> --lib --bins -- -D warnings`. Rustdoc broken links are errors:
  `RUSTDOCFLAGS="-D rustdoc::broken_intra_doc_links -D rustdoc::invalid_html_tags" cargo doc --no-deps`.
- Tests: `cargo test`.
- Coverage: with `cargo-llvm-cov` and `llvm-tools` installed, run `cargo llvm-cov --no-report` and
  `cargo llvm-cov report --summary-only`; the gate holds each file to 85% line coverage
  (`helpers/coverage-floor.sh` in the template checkout).
- Mutation: with `cargo-mutants` installed, run `cargo mutants`; a pull request mutates only the
  lines it changed (`helpers/mutation-diff.sh` in the template checkout), and a survivor fails
  unless `.github/mutants-exempts` lists it with a reason.
- Falsification replay: `git apply falsifications/<patch>`, then
  `cargo kani --harness <name>`, then `git apply -R falsifications/<patch>`. The harness must fail;
  `README.md`, "Running one falsification patch", gives a worked example and the expected output.
- Writing a falsification patch: For a new harness, first write the line
  ``/// Falsification: replayable `falsifications/<module>.<harness>.patch` `` as the first line of
  its documentation. Then make the weakening in the source, save it with `git diff -U3 > <file>`,
  and restore the source. Then, from a checkout of
  `partsfoundry/crate-workflows` at the commit that [`ci.yml`](.github/workflows/ci.yml) pins, run
  `python3 helpers/falsify.py --manifest-path <this crate>/Cargo.toml --record <module>::<harness> --weakening <file>`.
  The header of `helpers/falsify.py` states the patch format and the check.

## What the gates will ask of a change

- The crate stays `no_std`-friendly, dual licensed `MIT OR Apache-2.0`, and free of vocabulary
  from any other tree (the `standalone` job reads for it).
- A proof harness carries a falsification patch, or a reason of at least 200 characters that it
  cannot.
- A dependency new to the graph holds the pull request until a maintainer approves it, and so does a
  breaking change against the last release. The hold check stays red until the maintainer clears
  the hold.
- Standing approval: `libfuzzer-sys` 0.4 is approved in advance as a dependency of the unpublished
  `fuzz/` crate (the cargo-fuzz layout) of any crate repository of this organization, and nowhere
  else, and so is that crate's path dependency on the crate it tests. A crate's own `Cargo.toml`
  never gets it. The labeler skips both only in a `fuzz/Cargo.toml` whose package sets
  `publish = false` and `[package.metadata] cargo-fuzz = true`, for `libfuzzer-sys` from crates.io at a
  requirement inside 0.4 and a path dependency on `..` named as that crate; any other dependency
  there holds the pull request like the rest. Its license, `(MIT OR Apache-2.0) AND` the
  National Center for Supercomputing Applications (NCSA) license, needs no `deny.toml` exception
  while `fuzz/` is a workspace of its own, because the supply-chain job reads the crate's manifest only.
