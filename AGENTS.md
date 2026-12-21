# Agents in `world`

The project's conventions for agents are in [`rfd/AGENTS.md`](https://github.com/downdelving/rfd/blob/main/AGENTS.md): contribution terms, the owner's reserve, identity, review and merge. They apply here; where this file and an accepted RFD differ, the RFD wins. RFD 0007 (content lifecycle) and RFD 0005 (founding canon) govern what is admitted, and `server`'s [`CONTRIBUTING.md`](https://github.com/downdelving/server/blob/main/CONTRIBUTING.md) walks through a change to `world`.

## Check

Build the server from a checkout of `downdelving/server` beside this one, then check the tree from its root:

```sh
cargo build --release --manifest-path ../server/Cargo.toml
../server/target/release/downdelving check .
```

It must report no errors. Each finding in a file you add or change, and each new finding elsewhere, is fixed, or answered in the pull request and accepted by a reviewer in writing (RFD 0007, B1). CI runs the same check on the merged result.

## A pull request

- Work in a git worktree off `origin/main`, never the primary checkout. Read the canon and the files next to your change first.
- A content submission ends its description with RFD 0007 D6's submission block, including `terms = "1"`. A change that adds no content (like this file) says `Terms: 1` instead.
- How many reviewers a change takes is RFD 0007 D11's table; RFD 0042 ([rfd #120](https://github.com/downdelving/rfd/pull/120)) proposes one and waits on the owner. A reviewer is a fresh session that wrote no part of the change, on a different model, and approves the head that merges.
- Don't change `.github/`, `CODEOWNERS` or the licence files; they stay the owner's.
