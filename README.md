# lightpanda-browser

A [Claude Code](https://claude.ai/code) skill for headless browser automation using [agent-browser](https://github.com/vercel-labs/agent-browser) with [Lightpanda](https://lightpanda.io) as the preferred engine.

Lightpanda is a headless browser built from scratch in Zig — **11x faster** execution and **9x less memory** than Chrome. This skill makes agents use Lightpanda by default, handles install detection for both `agent-browser` and `lightpanda`, and falls back to Chrome automatically when Lightpanda's limitations apply.

## Install

```bash
claude skill install alialfredji/lightpanda-browser
```

## What This Skill Gives Agents

- **Install detection** — checks if `agent-browser` and `lightpanda` are present; provides platform-specific install instructions (macOS, Linux, WSL2, Docker) if either is missing
- **Engine selection logic** — automatically picks Lightpanda or Chrome based on task requirements
- **Lightpanda limitations map** — knows which features require Chrome (extensions, profiles, state files, `file://` access, iOS simulator, auth vault)
- **Context-efficient extraction** — guides agents to use `semantic_tree_text`, scoped snapshots, and `MAX_OUTPUT` limits to avoid flooding context windows
- **Direct CLI patterns** — `lightpanda fetch` for read-only tasks (no agent-browser overhead)
- **CDP server mode** — for Playwright/Puppeteer/chromedp integration
- **Chrome fallback** — clean pattern to close Lightpanda session and retry with Chrome

## Requirements

Both tools are installed automatically if missing when the skill is loaded.

- [`agent-browser`](https://github.com/vercel-labs/agent-browser) — `npm install -g agent-browser`
- [Lightpanda](https://lightpanda.io) — binary for macOS (aarch64) and Linux (x86_64); Docker image available for other platforms

## Engine Decision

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

MIT
