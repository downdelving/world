# Agents in `world`

Read [`server/CONSTITUTION.md`](https://github.com/downdelving/server/blob/main/CONSTITUTION.md) first. It is Downdelving's only rulebook, and its "Canon" section says what content must be. The `downdelving/rfd` repository is an archive of history; never read it for rules. `server`'s [`CONTRIBUTING.md`](https://github.com/downdelving/server/blob/main/CONTRIBUTING.md) walks through a change here.

## Check

Build the server from a checkout of `downdelving/server` beside this one, then check the tree from its root:

```sh
cargo build --release --manifest-path ../server/Cargo.toml
../server/target/release/downdelving check .
```

It must report no errors. Fix each new finding, or answer it in the pull request. CI runs the same check on the merged result.

## A pull request

- Work in a git worktree off `origin/main`, never the primary checkout. Read the files next to your change first, and `canon/founding.md` for inspiration.
- The description says what the change adds and why, and what you knowingly drew on, and ends with `Terms: 1`.
- One fresh reviewer, on a different model, approves the exact head that merges.
- Don't change `.github/`, `CODEOWNERS` or the license files from a build loop; they are gates.
