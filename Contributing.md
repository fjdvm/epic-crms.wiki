# Contributing

## Issues

Work is tracked in **GitHub Issues** on `fjdvm/epic-crms`, using the `gh` CLI. Larger work uses a parent issue with sub-issues and `blocked_by` dependencies; claim an issue by assigning yourself.

| Label | Means |
|---|---|
| `needs-triage` | New; not looked at yet |
| `needs-info` | Waiting on more information |
| `ready-for-agent` | Clear enough for an AI agent to do |
| `ready-for-human` | Needs a person |
| `wontfix` | Will not be done |

## Branches and pull requests

1. Branch from the latest `origin/main`.
2. Make the change, following the rules in `AGENTS.md` and the [[Development Setup]] page.
3. Run `npx next typegen`, `npx tsc --noEmit` and `npm test`. Push only when all pass.
4. Open a pull request for the issue. `main` requires a pull request and the `ci-gate` check; squash auto-merge is enabled (`gh pr merge <PR> --auto --squash`).
5. Don't wait on production deployment; track any live-production checks in a separate verification issue.

## Writing docs

- `CONTEXT.md` is the domain glossary; use its words.
- Feature notes live in `docs/*.md`; SQL migrations in `docs/db/`.
- This repository does not add new ADRs.
- `AGENTS.md` (and `CLAUDE.md`, which imports it) holds the rules for people and coding agents. When something here disagrees with `AGENTS.md`, `AGENTS.md` wins.
