<p align="center"><img src="assets/logo.png" alt="Firemark" width="96" height="96"></p>

# Firemark MCP server

**Firemark is the AI visibility tracker built to be run from your AI assistant.** Its MCP server is on every plan from $29, so your assistant can read the brand's rank, competitors, cited sources and ChatGPT fan-out queries, set up the prompt set by interview, and, with your permission, approve and edit your brands.

Firemark asks a fixed set of buyer questions to ChatGPT, Perplexity, Gemini, Google AI Overviews and Google AI Mode on a schedule, and shows which brands each answer names and which sites it cites.

This repository connects Firemark to Cursor, Claude, Claude Code, ChatGPT, Gemini CLI, Codex, VS Code, Windsurf, Cline, Zed and other MCP clients. It is a Cursor plugin, a Claude Code plugin marketplace and a Gemini CLI extension in one. The plugin also carries fourteen skills: one on using Firemark's tools well, and thirteen workflows that turn the results into page changes (see [Skills](#skills)). Your assistant can then read your results, find where competitors are named and you are not, and draft prompt and competitor changes for you to confirm.

```
https://app.tryfiremark.com/mcp
```

That is the only official address. It is a remote MCP server (Streamable HTTP). You sign in with your Firemark account (OAuth 2.1 with PKCE). There is no API key, and nothing runs on your machine.

You need a Firemark account with at least one brand: [tryfiremark.com](https://tryfiremark.com). The MCP server is included on every plan, from $29 a month.

## Connect

### Cursor

Install the Firemark plugin from the Cursor Marketplace, or add the server yourself:

1. Open **Customize** in Cursor and choose **New MCP Server**. Cursor opens `mcp.json`.
2. Add Firemark and save:
   ```json
   {
     "mcpServers": {
       "firemark": {
         "url": "https://app.tryfiremark.com/mcp"
       }
     }
   }
   ```
3. Click **Connect** beside firemark, sign in to Firemark and choose **Allow**.

**Cursor CLI:** put the same entry in `~/.cursor/mcp.json`, then run:

```sh
agent mcp login firemark
```

The CLI keeps the sign-in per folder, so run `agent` from the folder you signed in from.

### Claude (claude.ai and Claude Desktop)

Firemark is listed in [Claude's connector directory](https://claude.ai/directory/connectors/firemark-ai).

1. Open [Firemark in Claude's connector directory](https://claude.ai/directory/connectors/firemark-ai) and click **Connect**.
2. Sign in to Firemark and choose **Allow**.
3. In a chat, turn Firemark on under **+**, then **Connectors**.

On Team and Enterprise plans, an owner adds the connector first under Organization settings.

Without the directory, add it as a custom connector: open **Customize**, then **Connectors**, click **+ Add**, then **Add custom connector**, name it Firemark and paste the server address.

### Claude Code

Install the Firemark plugin from this repository:

```
/plugin install firemark --marketplace Firemark-ai/firemark-mcp
```

On Claude Code versions without that form, run `/plugin marketplace add Firemark-ai/firemark-mcp`, then `/plugin install firemark@firemark`. Or add the server alone:

```sh
claude mcp add --transport http firemark https://app.tryfiremark.com/mcp
```

Then run `/mcp` in Claude Code, choose firemark and sign in.

### ChatGPT

1. On chatgpt.com, open **Plugins**, click **+**, then **Add custom MCP server**.
2. Name it Firemark, paste the server address under Connection and choose **OAuth**.
3. Create it as a plugin, then install it: sign in to Firemark and choose **Allow**.

ChatGPT adds custom MCP servers on the web only. On Business, Enterprise and Edu plans, a workspace admin has to allow plugins with MCP servers first.

### VS Code

Add to `.vscode/mcp.json`, then start the server from the file and sign in:

```json
{
  "servers": {
    "firemark": {
      "type": "http",
      "url": "https://app.tryfiremark.com/mcp"
    }
  }
}
```

### Gemini CLI

```sh
gemini extensions install https://github.com/Firemark-ai/firemark-mcp
```

Then start Gemini CLI and run `/mcp auth firemark` to sign in.

### OpenAI Codex CLI

```sh
codex mcp add firemark --url https://app.tryfiremark.com/mcp
codex mcp login firemark
```

Or add it to `~/.codex/config.toml`:

```toml
[mcp_servers.firemark]
url = "https://app.tryfiremark.com/mcp"
```

### Windsurf

Add to Windsurf's `mcp_config.json` (Windsurf Settings, Cascade, MCP Servers, View raw config) and refresh. Windsurf opens the sign-in on first use.

```json
{
  "mcpServers": {
    "firemark": {
      "serverUrl": "https://app.tryfiremark.com/mcp"
    }
  }
}
```

### Cline

Add to `cline_mcp_settings.json` (MCP Servers, then Configure):

```json
{
  "mcpServers": {
    "firemark": {
      "type": "streamableHttp",
      "url": "https://app.tryfiremark.com/mcp"
    }
  }
}
```

### Zed

Add to Zed's `settings.json`. Zed asks you to sign in the first time it connects.

```json
{
  "context_servers": {
    "firemark": {
      "url": "https://app.tryfiremark.com/mcp"
    }
  }
}
```

### Other MCP clients

Add `https://app.tryfiremark.com/mcp` as a remote (Streamable HTTP) MCP server with OAuth. The client opens Firemark's sign-in, then a consent page that asks what it may do.

## Skills

The plugin carries fourteen skills. Claude Code and Cursor load them automatically, and each one turns on when your question matches it. In Claude Code you can also run them as slash commands, such as `/firemark:firemark-weekly-check`.

| Skill | What it does |
|---|---|
| `firemark` | Which tool answers which question, and how to report Firemark's figures exactly |
| `firemark-weekly-check` | What changed since the last run and the one change to make this week; can run as a scheduled task |
| `firemark-page-audit` | Checks one of your pages against the questions it should win, and lists what to add |
| `firemark-write-the-fix` | Drafts the section a page is missing, in its own tone, with [CHECK] on any fact to confirm; also checks a draft before you publish |
| `firemark-google-ai-citations` | What Google AI Overviews, AI Mode and Gemini cite instead of you, and what those pages have |
| `firemark-learn-from-winners` | For questions a competitor wins, the pages AI cites and how they differ from yours |
| `firemark-fix-ai-facts` | Wrong or vague statements about your brand in AI answers, and the sentence that would fix each |
| `firemark-mentions-to-links` | Answers that name you without linking to you, and pages ChatGPT found but passed over |
| `firemark-content-gaps` | ChatGPT searches where none of your pages come back, grouped into page ideas, and what gets cited when you lose |
| `firemark-comparison-pages` | You against one competitor, question by question, and an outline of the comparison page |
| `firemark-answer-gaps` | Where competitors are named and you are not, on how many engines and runs, and the sites cited in those answers |
| `firemark-cited-sources` | The sites and pages AI answers cite, which of your own pages are cited, and whether ChatGPT's searches found them |
| `firemark-draft-prompt-basket` | Sets up a new brand: asks you the interview questions and saves the draft prompt basket for a member to confirm |
| `firemark-owned-channels-review` | How often AI answers cite your own profiles, listings and posts, the channels Firemark suggests, and adding or removing them after a preview |

**What the skills do beyond calling Firemark:** some offer to read web pages: your own pages, your sitemap, and the pages AI answers cite (including competitors' public pages). They ask you first, and read a page with the assistant's own web tool only if you agree; otherwise they ask you to paste it. `firemark-write-the-fix` and `firemark-fix-ai-facts` draft copy for you to review. `firemark-owned-channels-review` can add or remove your channels, only when you ask, and only after it shows you a preview. No skill publishes anything, edits your site, or sends data anywhere except Firemark's server. Changes to a brand go through Firemark's own confirmation, as below.

## Permissions

The consent page shows three permissions. You can revoke any connection at once on the [Connect the MCP](https://app.tryfiremark.com/account/mcp) page in the app.

| Permission (as the consent page names it) | What it allows | On the consent page |
|---|---|---|
| Read your results | The counts, verdicts and short snippets your screens show, the pages answers cite, and the full text of one answer at a time, on request | Granted when you choose Allow |
| Draft, propose and start a first run | The setup interview and a saved draft, proposals to add or remove prompts and competitors, a confirmed brand's first run, or one retry after a failed run. A draft or proposal takes effect only once a member confirms it. | Granted when you choose Allow |
| Approve and edit your brands | Approve or discard drafts and proposals, and edit a brand's prompts, competitors, groups, schedule and emails | Only if you tick its box (unticked to start) |

No permission lets it start any other run, remove a brand, change a plan, see billing, or manage members or API keys.

## Tools

Most read tools take `market` (a market id such as `GB-en`, or `all`) for a brand tracked in more than one country; left out, they read the brand's primary market.

**Read your results**

| Tool | What it returns |
|---|---|
| `list_brands` | The brands you can read, across your accounts, with each brand's state |
| `get_overview` | The headline of a brand's latest run, or a period's: answers naming the brand out of answers collected |
| `get_engines` | Each engine's answers naming the brand, out of its base |
| `get_competitors` | Each tracked competitor against the brand, by engine, with rank and sentiment, and how often each is mentioned first |
| `get_sources` | The sites and pages the answers cite, split by whether they name the brand or a competitor, and with `channels`, the answers citing the brand's own profiles, listings and posts |
| `list_prompts` | The brand's prompts with one verdict per engine (named and linked, named, linked, absent), and the brand's place in each answer (`order`) |
| `get_prompt` | One prompt in detail: each engine's verdict, position, sentiment, competitors and cited URLs |
| `get_answer` | One engine's answer to one prompt, word for word |
| `get_runs` | The run log: dates, status, coverage by engine and answers collected |
| `get_gaps` | Where the brand loses: answers that name a competitor and not the brand, ordered for action |
| `get_source_gaps` | The sites cited when a competitor is named and the brand is not |
| `get_fanouts` | ChatGPT's fan-out queries, and whether the brand's own pages came back to them |
| `get_changes` | What changed since a run, in one digest |
| `get_whats_new` | Product news: what changed in Firemark |
| `get_export_link` | A link to download a brand's CSV files, or a period's file |
| `get_digital_pr` | The brand's Digital PR placements (articles on other sites that feature it) and how often AI answers cite them |

**Draft, propose and start a first run**

| Tool | What it does |
|---|---|
| `interview_start` | Starts or resumes a five-step interview that ends in a draft prompt basket |
| `interview_submit_step` | Stores the answers to one step and returns the next |
| `interview_get_basket` | Reads the proposed prompts |
| `interview_save_draft` | Saves the draft and returns the link where a member confirms it |
| `propose_changes` | Proposes prompts and competitors to add or remove on a running brand |
| `start_run` | Starts a confirmed brand's first run, or one retry after a failed run |

**Approve and edit your brands** (only if you tick it on the consent page)

| Tool | What it does |
|---|---|
| `get_setup` | Reads a brand's setup as it stands now |
| `review_draft` | Confirms or discards a new brand's draft |
| `review_proposal` | Approves or discards a brand's open proposal |
| `update_brand` | Edits a brand's details, schedule, emails, or its own channels (adding a suggestion or removing a channel shows a preview first) |
| `update_competitors` | Adds, removes or edits tracked competitors |
| `update_markets` | Adds or removes a brand's markets, changes its primary market, moves a one-market brand to another country, or limits prompts or a competitor to some markets (adding, changing the primary and moving show a preview first) |
| `update_prompts` | Adds, removes or edits prompts |
| `manage_groups` | Creates, renames or deletes prompt groups |
| `set_site_type` | Sets the type of a cited site |
| `update_placements` | Adds or removes Digital PR placements, using only the article links you give |

## Example questions

- Which brands do I track?
- How often does ChatGPT name us, out of how many answers?
- Which competitors are named where we are not?
- Which sites do the answers cite when a competitor is named and we are not?
- Which fan-out queries does ChatGPT run where none of our pages come back?
- What changed since last week's run?
- Help me set up tracking for a new brand.

## Security

- Sign-in is OAuth 2.1 with PKCE. Your assistant never sees your password.
- Access tokens last one hour. Refresh tokens last 30 days and rotate.
- Every call is checked against your account membership. A brand you are not a member of answers as if it does not exist.
- Answer text and other quoted content come back marked as data, not instructions.
- Use only `https://app.tryfiremark.com/mcp`. Firemark does not publish any other server address or package.

Report a security issue: see [SECURITY.md](SECURITY.md).

## Links

- [Firemark MCP server](https://tryfiremark.com/mcp)
- [How Firemark measures](https://tryfiremark.com/method)
- [Firemark API](https://tryfiremark.com/docs/api)
- [Pricing](https://tryfiremark.com/pricing)
- [Privacy](https://tryfiremark.com/privacy) · [Terms](https://tryfiremark.com/terms)

## License

[MIT](LICENSE)
