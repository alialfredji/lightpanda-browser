# lightpanda-browser

A [Claude Code](https://claude.ai/code) skill for headless browser automation using [agent-browser](https://github.com/vercel-labs/agent-browser) with [Lightpanda](https://lightpanda.io) as the preferred engine.

- For agents that fetch, scrape or click through web pages and don't need a full Chrome.
- Lightpanda is a headless browser written in Zig. Its makers report 11x faster runs and 9x less memory than Chrome.
- The skill makes agents use Lightpanda by default, checks that `agent-browser` and `lightpanda` are installed, and falls back to Chrome when Lightpanda can't do the job.

## Quick start

In Claude Code:

```
/plugin marketplace add alialfredji/lightpanda-browser
/plugin install lightpanda-browser@lightpanda-browser
```

## What the skill gives agents

- **Install detection**: checks if `agent-browser` and `lightpanda` are present; provides platform-specific install instructions (macOS, Linux, WSL2, Docker) if either is missing
- **Engine selection logic**: automatically picks Lightpanda or Chrome based on task requirements
- **Lightpanda limitations map**: knows which features require Chrome (extensions, profiles, state files, `file://` access, iOS simulator, auth vault)
- **Context-efficient extraction**: guides agents to use `semantic_tree_text`, scoped snapshots, and `MAX_OUTPUT` limits to avoid flooding context windows
- **Direct CLI patterns**: `lightpanda fetch` for read-only tasks (no agent-browser overhead)
- **CDP server mode**: for Playwright/Puppeteer/chromedp integration
- **Chrome fallback**: clean pattern to close Lightpanda session and retry with Chrome

## Requirements

Before any browser task, the skill checks for both tools and gives the agent install steps for what is missing.

- [`agent-browser`](https://github.com/vercel-labs/agent-browser): `npm install -g agent-browser`
- [Lightpanda](https://lightpanda.io): binary for macOS (aarch64) and Linux (x86_64); Docker image available for other platforms

## Engine decision

```
Does the task require extensions / profiles / state files / file:// access / iOS?
  YES → Chrome  (agent-browser --engine chrome)
  NO  → Lightpanda  (agent-browser --engine lightpanda)
```

| Use Lightpanda | Use Chrome |
|---|---|
| Scraping, fetching, reading pages | Browser extensions |
| Form automation without state | Persistent browser profiles |
| JS-rendered content | Saved state / session restore |
| Ajax/XHR heavy sites | Local `file://` access |
| High-volume / speed-sensitive tasks | iOS Simulator |
| Playwright/Puppeteer via CDP | Auth vault flows |

## Usage

Once installed:

```bash
# agent-browser uses Lightpanda automatically
export AGENT_BROWSER_ENGINE=lightpanda
agent-browser open https://example.com
agent-browser snapshot -i

# Or use Lightpanda CLI directly for read-only fetching
lightpanda fetch --dump semantic_tree_text https://example.com
lightpanda fetch --dump markdown --strip_mode full https://example.com
```

## License

[MIT](LICENSE)
