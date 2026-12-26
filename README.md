# ci

A shared check setup: a repo that uses this workflow must have an executable `./check` script in its root.
CI runs that script; run the same one locally.

## Add it to a repo
1. Copy the contents of `template/` into the repo (hidden files included).
2. Fill in `CLAUDE.md`; add the hooks your languages need to `.pre-commit-config.yaml`; put tests in an executable `scripts/test`.
3. Run `./check` (needs [uv](https://docs.astral.sh/uv/)), then open a PR.

Needs Terraform in CI: add `with: { terraform: true }` to the job in `ci.yml`.

## Versions
Repos pin a release, e.g. `check.yml@v1.0.0`. After a change here, tag the next version
(`git tag v1.0.1 && git push origin v1.0.1`); Dependabot then proposes it to each repo. Tags are never moved.

This repo is public so that private and public repos can call it. Nothing secret belongs here.
