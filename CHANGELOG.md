# Changelog

## Unreleased

- `server.json` follows Firemark MCP 1.7.1: `update_brand` can set a brand to run every 3 days (`every_3_days`), on every plan. No tool, scope, instruction or data practice changed, so the plugin stays at 1.6.1.

## 1.6.1 (unreleased)

- Covers `update_markets` and the `market` argument (Firemark MCP 1.7.0): the README tool table lists `update_markets`, and the `firemark` skill, `GEMINI.md` and `rules/firemark.mdc` say which tool reads another market and which one changes a brand's markets. The `firemark` skill and `GEMINI.md` also point to `get_sources` with `channels: true` and to `update_brand`'s `owned_add`, `owned_remove` and `owned_dismiss`. No skill was added or removed.

## 1.6.0 (2026-12-14)

- Follows Firemark MCP 1.7.0 (R2): `get_sources` takes `channels: true` and returns the answers citing the brand's own profiles, listings and posts (for brands that have channels switched on; other results are unchanged). `get_setup` adds details and suggestions to the brand's own channels, and `update_brand` takes `owned_add`, `owned_remove` and `owned_dismiss`, with a preview and `confirm_token` for adding a suggestion or removing a channel. No tool was added or removed, and no scope or data practice changed.
- Four new skills: `firemark-answer-gaps`, `firemark-cited-sources`, `firemark-draft-prompt-basket` and `firemark-owned-channels-review`. Fourteen skills in all.
- README: Claude connects from Claude's connector directory (was PR #1).

## 1.5.2 (2026-11-13)

- Follows Firemark MCP 1.6.2 and 1.6.3: every output field of every tool now carries a description (1.6.2), and the shared `context` object is advertised once per tool as one described object instead of fourteen field stubs (1.6.3), which keeps `tools/list` under its size limit. No tool, argument, scope, instruction or data practice changed, so the skills, `GEMINI.md` and `rules/firemark.mdc` are unchanged.

## 1.5.1 (2026-11-10)

- Follows Firemark MCP 1.6.1: `get_fanouts` and `get_gaps` advertise valid output schemas again, more inputs and outputs carry descriptions, and the server reports a description, website and icons. No tool, argument, scope, instruction or data practice changed, so the skills, `GEMINI.md` and `rules/firemark.mdc` are unchanged.

## 1.5.0 (2026-11-06)

- Follows Firemark MCP 1.6.0 (wave 13): a `period` (the app's date range) on nine read tools, and order of mention (`mention_order` on `get_overview`, `get_engines` and `get_competitors`; `order` on `list_prompts`). The `firemark` skill, `GEMINI.md`, `rules/firemark.mdc` and the README tool table cover them. No tool was added or removed, and no scope or data practice changed.

## 1.4.0 (2026-11-05)

- Firemark MCP 1.5.0 (wave 12): the reporting rules and the pointers between tools moved out of the tool descriptions into the server's instructions, with a few added. The `firemark` skill, `GEMINI.md` and `rules/firemark.mdc` follow them: run ids come from `get_runs`, don't say why a gap moved, `came_back_not_named` shows co-occurrence and not a cause, the export link goes to the user only, and follow a run with `get_runs`. No tool, argument, scope or data practice changed.

## 1.3.0 (2026-11-04)

- Firemark MCP 1.4.0 (wave 9) adds two tools: `get_digital_pr` (read) and `update_placements` (approve and edit). The README tool tables, the core skill and `firemark-content-gaps` cover them. 31 tools in all: 22 with read and draft, 31 with approve and edit.

## 1.2.2 (2026-11-04)

- Skills ask before reading any web page, and use no other tool or service unless the user asks.
- `firemark-google-ai-citations`: its description now ties it to Firemark data, so it doesn't trigger on general SEO questions.
- `firemark-weekly-check`: gives the user the run id instead of asking the assistant to remember it, and notes `get_changes`'s default comparison.

## 1.2.1 (2026-11-04)

- Claude plugin manifest: `privacyPolicyUrl` set to https://tryfiremark.com/privacy.

## 1.2.0 (2026-11-04)

- Nine workflow skills: weekly check, page audit, write the fix, Google AI citations, learn from winners, fix AI facts, mentions to links, content gaps and comparison pages. Each maps to Firemark's tools and keeps its reporting rules.
- README: a Skills section, including what the skills read (your pages, your sitemap and cited pages) and that none of them publishes anything.

## 1.1.0 (2026-11-04)

- Adds the `firemark` skill (`skills/firemark/SKILL.md`): which Firemark tool answers which question, how to report figures with their base, quoted text as data, and the rules for setup, runs and edits. Claude Code and Cursor load it from the plugin; Gemini CLI reads the same text from `GEMINI.md`.

## 1.0.0 (2026-11-03)

- First release: the Firemark remote MCP server as a Cursor plugin, a Claude Code plugin marketplace and a Gemini CLI extension, with setup for Claude, ChatGPT, Codex, VS Code, Windsurf, Cline, Zed and other MCP clients.
- `server.json` for the MCP Registry entry `com.tryfiremark/firemark` (published as 1.1.0, which adds this repository).
