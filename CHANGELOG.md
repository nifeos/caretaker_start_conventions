# Changelog

Dates are UTC. One line per release, what changed and why, so a reader of the diff has the
sentence beside it.

## Unreleased

- First version.
- `grant::PAGE_VIRTUAL_ADDRESS` is a `memory_address_kinds::VirtualCpuAddress` in place of a
  `u64`, so that a physical address or a device's address cannot take its place; a caller that
  read it as a `u64` calls `.get()`.

## BUGS

- The template's lag check guards the CI pin, not this file; a change that matters to a user of
  the crate belongs in a release line here.
