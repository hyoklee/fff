# fff

LLM wiki for the ABTS FFF infrared dataset. Read [wiki/index.md](wiki/index.md)
first, and follow the schema in [wiki/CLAUDE.md](wiki/CLAUDE.md) when changing
anything. The pattern is described in [llm-wiki.md](llm-wiki.md).

- `doc/` holds the paper and dated reports. Treat them as raw sources: put
  corrections in `wiki/`, not in the reports.
- Keep bulk data, runtime state and agent workspaces off `/home`. They live in
  `/lus/flare/projects/IOWarp/hyoklee/abts` and `abts_agent`.
- Use conventional commit messages.
