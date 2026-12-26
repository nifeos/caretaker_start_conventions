# caretaker_start_conventions

[![check](https://github.com/nifeos/caretaker_start_conventions/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/nifeos/caretaker_start_conventions/actions/workflows/ci.yml?query=branch%3Amain)
[![proofs](https://github.com/nifeos/caretaker_start_conventions/actions/workflows/proofs.yml/badge.svg?branch=main)](https://github.com/nifeos/caretaker_start_conventions/actions/workflows/proofs.yml?query=branch%3Amain)
[![license](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](https://github.com/nifeos/caretaker_start_conventions#license)
[![minimum Rust version](https://img.shields.io/badge/rust-1.88%2B-blue.svg)](https://github.com/nifeos/caretaker_start_conventions/blob/main/Cargo.toml)

What a program that starts a caretaker and the caretaker it starts agree on, for the three
filesystem caretakers: the per-file grant, the name-set grant and the subtree grant. The file
protocol is `moho_abi::file_system`; this crate holds the words a starter hands a caretaker when it
starts it, which neither interface carries.

It is not published. The name is provisional.

## EXAMPLES

```rust
use caretaker_start_conventions::grant;

// The grant page names the file, and the third start word carries only the rights.
let mut page = [0u8; grant::PAGE_USED_BYTES];
grant::write_page(b"report.txt", false, &[], &mut page).unwrap();
let specification = grant::specification(0, grant::rights::READ);

// What the caretaker checks and reads when it starts.
assert!(grant::words_carry_no_name(0, 0, specification));
assert_eq!(grant::page_name(&page), Some(&b"report.txt"[..]));
assert!(!grant::is_writable(specification));
```

More examples are in the documentation comments on `grant::specification`, `grant::write_page` and
`nameset::iter`. Run `cargo doc --open` to read them rendered.

## What is proven

Two Kani harnesses, `a_packed_name_comes_back_whole` and `the_name_set_walk_ends`, in
`src/verification.rs`, each with a falsification patch in `falsifications/`. The first proves that
a packed name comes back whole at every length the two words hold. The second proves, for every
buffer of up to 8 bytes, that a name set's walk ends and yields only whole records inside the
buffer.

## Adding it to a project

The crate is not on crates.io, so depend on a git revision of this repository:

```toml
[dependencies]
caretaker_start_conventions = { git = "https://github.com/nifeos/caretaker_start_conventions", rev = "<commit>" }
```

Use the commit you need for `<commit>`; the repository gives no releases.

Callers that name `moho_abi` types, such as the operation `file_grant::of` takes, also depend on
`moho_abi` themselves, at the release tag this crate's `Cargo.toml` pins:

```toml
moho_abi = { version = "0.1.0-pre.4", git = "https://github.com/nifeos/moho_abi", tag = "v0.1.0-pre.4" }
```

Use the `moho_abi` release tag that `Cargo.toml` names at the `caretaker_start_conventions`
commit you pin. Another tag, or a `rev` of the same commit, is a different source, so Cargo
builds two copies of `moho_abi`.

Callers that name `memory_address_kinds` types, such as the type of `grant::PAGE_VIRTUAL_ADDRESS`,
also depend on `memory_address_kinds` themselves, at the release tag this crate's `Cargo.toml` pins:

```toml
memory_address_kinds = { version = "0.1.0-pre.1", git = "https://github.com/partsfoundry/memory_address_kinds", tag = "v0.1.0-pre.1" }
```

## The start protocol

A caretaker is a program that holds a narrowed filesystem capability and serves the file protocol
on its own endpoint to a confined program, which has no name for the filesystem server. A starter
writes the grant with `grant::write_page` on a page and maps that page read-only into the caretaker
at `grant::PAGE_VIRTUAL_ADDRESS`. It then starts the caretaker with three argument words, in this
order: `name_lo`, `name_hi` and the specification word.

The page carries every granted name, however short, so both name words are zero. The specification
word is `grant::specification(0, rights)`: its low byte, a name length, is zero, and the bits above
it are the granted rights. The caretakers refuse start words that still carry a name
(`grant::words_carry_no_name`). A file grant uses `grant::rights`. A subtree or name-set grant uses
`moho_abi::file_system::directory::rights`. A caretaker reads the page with `grant::page_name` and
`grant::page_name_set`. The module documentation on `grant`, `nameset` and `file_grant` has the
rest.

## What is here

- `grant`: the specification word, the packed name, and the page a name set rides on.
- `nameset`: the encoding of a set of names, one length byte, one flags byte, then the name.
- `file_grant`: the policy a per-file caretaker applies to each verb.
- The subtree grant uses `grant`: the granted directory's name is at offset 0 of the grant page
  with an empty name set (`grant::page_name_set`), and the directory rights travel in the
  specification word.
- `READY` and `DESCENT_REFUSED`: `READY` is the word a caretaker, or a storage or file server, sends
  once before it serves. A subtree caretaker whose descent is refused sends `DESCENT_REFUSED` in its
  place, with the error code in the second word, and exits. The file and name-set caretakers send
  nothing when they cannot open their grant: they stop.

## Building and testing

Install Rust through rustup and a C linker, such as `build-essential` on Ubuntu or an equivalent,
because `cargo test` links test binaries with `cc`.

```sh
cargo build
cargo test
```

No test target needs a feature.

To build for the three bare-metal targets the shared check workflow uses:

```sh
rustup target add aarch64-unknown-none-softfloat riscv64imac-unknown-none-elf x86_64-unknown-none
cargo build --target aarch64-unknown-none-softfloat
cargo build --target riscv64imac-unknown-none-elf
cargo build --target x86_64-unknown-none
```

### Running the proofs

The shared proofs workflow pins Kani at 0.68.0. Install that version, then download its model
checker (this needs network access):

```sh
cargo install --locked kani-verifier --version 0.68.0
cargo kani setup
```

Run both harnesses with `cargo kani`; they take about 13 seconds together on an 80-processor host.
To run one harness, name it:

```sh
cargo kani --harness the_name_set_walk_ends
```

Expect these warnings and lines in a passing run: warnings that the toolchain uses an unstable
feature and that Kani found unsupported constructs, `SAT checker: instance is UNSATISFIABLE` (the
good answer), checks reported as `UNREACHABLE`, and source paths under `/home/runner/`. Read the
last line, `Complete - 2 successfully verified harnesses, 0 failures, 2 total.`, as the verdict.

### Running one falsification patch

```sh
git apply falsifications/verification.a_packed_name_comes_back_whole.patch
cargo kani --harness a_packed_name_comes_back_whole
git apply -R falsifications/verification.a_packed_name_comes_back_whole.patch
```

The harness fails as the patch intends: the run ends `VERIFICATION:- FAILED` and prints `Failed
Checks: assertion failed: &out[..n] == name`. The other patch,
`falsifications/verification.the_name_set_walk_ends.patch`, fails with `Failed Checks: unwinding
assertion loop 0`. Each patch's `Region:` line names the hunk, the file, the item the weakening
lives in and the `sha256:` digest of the text the hunk replaces. The proof gate matches that text
rather than line numbers, so a moved function still applies and a changed one fails to match.

## BUGS

- The crate name and the module names are provisional.
- A name set rides on a page mapped read-only into the caretaker. `nameset::encode` refuses a set
  with more than 8 names (`nameset::MAXIMUM_NAMES`) or more than 512 bytes of name
  (`nameset::MAXIMUM_NAME_SET_BYTES`) rather than truncating it; an encoded set takes at most
  `nameset::MAXIMUM_BYTES` and fits the page.

## Minimum Rust version

Rust 1.88. Check it with:

```sh
rustup toolchain install 1.88 --profile minimal
cargo +1.88 build
cargo +1.88 test
```

## License

Licensed under either of Apache License, Version 2.0 or MIT license, at your option.
