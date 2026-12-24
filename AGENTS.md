# Agent notes: this is a fork

`fork-main` of `pawelmarkowski/ARTEX` = upstream `BaaRai/ARTEX` `main` plus a small set of
deliberate customizations. `main` is a plain mirror of upstream: never commit to it.

**Read [docs/fork-customizations.md](docs/fork-customizations.md) before you sync with upstream,
resolve a merge conflict, or remove code that looks unused or duplicated.** It lists every fork
change, why it exists, and what breaks without it.

Rules:

- Do not reset `fork-main` to `main` and do not resolve conflicts by taking upstream wholesale:
  that silently drops the hardening. With it goes the `ARTEX_DISABLE_NOTIFY` lockdown, and no
  error tells you so.
- Drop a customization only when upstream has an equivalent. Verify that in the code, then update
  the document in the same commit.
- Keep the fork diff small. Prefer new files over edits to upstream files.
