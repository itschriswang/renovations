# CLAUDE.md

## Models (every repository)

Sessions run on Sonnet as the main model (`/model sonnet`), with Opus as the advisor (`/advisor opus`) and subagents on Haiku. `.claude/settings.json` sets all three (`model`, `advisorModel`, and `CLAUDE_CODE_SUBAGENT_MODEL` under `env`), so a new session starts that way.

| Model | Use it for |
|---|---|
| Opus, as advisor | Planning a piece of work, a recurring error, and checking the work before it is handed over |
| Sonnet, the main model | Writing and editing files, building documents and workbooks, running the builders and checks |
| Haiku, in subagents | Searching files, reading web pages and documents, gathering material |

- Consult the advisor before starting anything with more than a few steps, when the same error comes back, and before handing work over.
- Give a subagent a narrow job (find, read, list) and keep the judgement and the writing in the main session.
- A `/model` choice in a session overrides the setting for that session only. The advisor needs a recent Claude Code version and isn't available on every provider; if `/status` shows it off, carry on with Sonnet and ask Opus by switching with `/model opus` for the planning or review step, then back.
