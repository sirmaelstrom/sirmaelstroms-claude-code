# Sirmaelstroms Claude Code

> ## ⚠️ Deprecated — no longer maintained (2026-06-18)
>
> This plugin has been **retired**. It is no longer maintained and is not recommended for new installs.
>
> When it was built (early 2026), Claude Code lacked first-class equivalents for much of what it
> provided. Since then, **built-in Claude Code skills** and the
> **[heathdev-workshop](https://github.com/sirmaelstrom/heathdev-workshop-plugin)** plugin have
> superseded nearly all of it. Most of this collection now duplicates capabilities that ship with
> Claude Code out of the box.
>
> The repository is left in place (read-only) for history and reference.

## Successor

👉 **[heathdev-workshop-plugin](https://github.com/sirmaelstrom/heathdev-workshop-plugin)** — the
canonical personal Claude Code plugin going forward (spec pipeline, review, diagnosis, and the
migrated .NET agents below).

## Where everything went

The two genuinely differentiated pieces — the .NET expertise agents — were **migrated to
heathdev-workshop**:

| Migrated to heathdev-workshop | What it does |
|---|---|
| `dotnet-architect` | DDD / Clean Architecture / EF Core / DI design guidance |
| `dotnet-performance` | Measurement-driven .NET tuning (BenchmarkDotNet, GC, allocations) |

Everything else was **retired as redundant**, because Claude Code or heathdev-workshop now covers it:

| Retired here | Use instead |
|---|---|
| `deep-research-agent` | built-in `deep-research` skill |
| `code-simplifier`, `code-cleanup` | built-in `simplify` skill / workshop `improve-architecture` |
| `verify-app` | built-in `verify` skill |
| `commit-push-pr` | built-in `commit-commands` plugin |
| `code-explain`, `docs-generate` | ask Claude directly |
| `tech-stack-researcher` | workshop `spec` / `parallel-explore` |
| `security-engineer` | built-in `security-review` skill / workshop `review` |
| `adversarial-reviewer` | workshop `grill-me` / `review` |
| `sync-tasks` | a roadmap/ledger tool (replaced the TODO.md↔TASKS.md workflow) |
| `lint`, `/build-test`, `/add-package`, `/new-project` | run the underlying CLI (`dotnet`, linters) directly |

## License

MIT License — Copyright (c) 2026 sirmaelstrom

## Acknowledgments

- Inspired by [edmunds-claude-code](https://github.com/edmund-io/edmunds-claude-code)
- Development workflow influenced by [Superpowers](https://github.com/obra/superpowers) by Jesse Vincent
- Built for [Claude Code](https://claude.ai/code) by Anthropic
