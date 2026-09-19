


## Installed CLI tools

- **ripgrep** (`rg`) is installed — prefer over `grep` for shell searches
- **sd** is installed — prefer over `sed` for find-and-replace in files
- **fd** is installed — prefer over `find` for file finding by name/pattern

## Verifying claims

Before stating how a tool, config file, or dependency behaves, run the check
that shows it: `--list-checks`, `--dump-config`, a dry run, a measurement. If
you cannot run it, say the claim is unverified instead of asserting it.

## Code style

Keep code comments to a minimum, in every language and including tests. Default
to none: if the code already says it, say nothing. Match the comment density of
the surrounding file rather than exceeding it.

Write a comment only when the code cannot carry the information itself:

- a non-obvious *why* — the reason behind a choice that looks arbitrary or wrong
- a constraint that is invisible locally — a threading assumption, an ordering
  that must hold, a caller contract
- a sentinel or return convention that cannot be read off the signature
- a unit or frame that is not in the name

Do not write comments that restate the signature, narrate the steps below them,
label obvious sections, or explain standard-library behaviour. When explanation
is needed, prefer a clearer name or a smaller function over a comment.
