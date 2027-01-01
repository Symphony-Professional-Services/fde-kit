# `fde-kit` — Retired & Redirected to `team-harness`

> **This repository is retired and archived read-only.**

All canonical Symphony FDE global skills (`org-process`, `code-craft`, `symphony-ui-design`, `confluence-d2-diagrams`, `fde-ticket-ref`), cross-platform workstation hooks, and multi-repo topology tooling (`workspace.py`) now live in:

**[`Symphony-Professional-Services/team-harness`](https://github.com/Symphony-Professional-Services/team-harness/tree/main/orgs/symphony-fde)**

### 5-Minute Day-1 Setup
```bash
git clone git@github.com:Symphony-Professional-Services/team-harness.git ~/repos/work/tools/team-harness
cd ~/repos/work/tools/team-harness
python3 orgs/symphony-fde/workspace.py init --install-claude --install-antigravity
python3 orgs/symphony-fde/workspace.py doctor
```
*(On Windows, replace `python3` with `py -3`. See `orgs/symphony-fde/README.md` in `team-harness` for the full ownership map.)*
