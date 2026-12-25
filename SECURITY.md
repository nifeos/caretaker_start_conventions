# Security policy

A security report here is about shipped code: a way to make the crate corrupt memory it confines,
spend unbounded resources, or verify a property that does not hold. Report through GitHub's
private vulnerability reporting, which this repository has enabled. What you get back is a real
person reading the report, not a triage queue.

Two facts about how this code is written are worth knowing before you read it. Most of it was
written by AI agents working in parallel, with one human reviewing the design and the outcomes.
And the tree carries two Kani harnesses, each with a falsification patch that shows what turns it
red: one proves that a packed name comes back whole at every length the two words carry, and one
proves, for every buffer of up to 8 bytes, that a name set's walk ends with every name a whole
record inside its buffer. Other properties the documentation claims, such as the strict reading in
`grant::page_name`, the refusals in `nameset::encode` and `grant::write_page`, and the read-only
refusal of mutating verbs, have unit tests but no harness. A report that contradicts a harness is
also a bug in the harness, and both halves are interesting.

## Supported versions

The crate is not published and has no releases; the supported version is the tip of `main`. A
security fix lands there as a new commit, and you take it by moving your `rev`.
