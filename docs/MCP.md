# MCP server

Use Ad-Preflight from MCP-compatible AI clients to validate HTML5 ad creatives before upload. The server runs on your machine and checks clickTag and exit handlers, `ad.size`, assets and references, HTTPS, file types, file-size budgets and ZIP packaging - and can apply the safe auto-fixes.

The MCP tool runs the static checks. Browser-runtime checks - JavaScript errors, blank renders, Heavy Ad Intervention risk - are [Deep Audit](DEEP.md), which runs from the CLI (`--deep`) and the desktop app.

**Nothing is uploaded.** It is a local stdio process your client starts on demand: it reads the creative folder from disk, and the creative, the verdict and the fixes stay there. That is the difference from handing an agent a web validator - no file of your client's unreleased campaign is posted to a third-party form by a tool call you did not watch, and there is no account or API key in the loop.

**See also:** [CLI guide](CLI.md) for full command reference · [CI/CD guide](CI-CD.md) for pipelines · [Deep Audit (Pro)](DEEP.md) for runtime checks

---

## Start the server

Requires Node.js 22 or 24. There is nothing to install first - the client starts the server through npx:

```bash
npx -y @ad-preflight/cli mcp
```

The server speaks MCP over stdio. Your client launches it when needed and stops it when done; there is no port and no background service. With a global install (`npm install -g @ad-preflight/cli`) the same server is `ad-preflight mcp`.

MCP Registry name: `com.ad-preflight/mcp`.

---

## Client configuration

Most clients take the same `mcpServers` block - Cursor reads it from `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global), Claude Desktop from `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "ad-preflight": {
      "command": "npx",
      "args": ["-y", "@ad-preflight/cli", "mcp"]
    }
  }
}
```

**Restart the client after changing the config.**

### Alternative (explicit path)

Use when the package is installed in the project and you want to avoid npx:

```json
{
  "mcpServers": {
    "ad-preflight": {
      "command": "node",
      "args": ["node_modules/@ad-preflight/cli/dist/mcp-server.js"]
    }
  }
}
```

---

## What the server exposes

- **Tool `validate_ad_creative`** - validates one creative or a whole campaign folder, packages every size that passes, and optionally auto-fixes
- **Prompts** `analyze_ad` and `fix_ad` - ready-made requests your client can offer
- **Resources** - the rules the tool checks against: `ad-specs://platform-specifications`, `ad-specs://file-size-limits`, `ad-specs://allowed-file-types`

Same validation rules as the CLI: click handlers (clickTag, Enabler API, Exit API), ad.size meta, HTTPS, file types, size limits, IAB dimensions.

### `validate_ad_creative` parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `folderPath` | string | yes | - | Absolute path to the creative folder - a single creative, or a campaign folder with one subfolder per size |
| `type` | string | no | `"standard"` | Ad type: `standard`, `amp`, or `app` |
| `fix` | boolean | no | `false` | Auto-fix issues (HTTPS, ad.size, page margin; a click handler only with `clickUrl`). Rewrites the creative in place and backs the original up to `<folder>_original.zip` |
| `clickUrl` | string | no | - | With `fix`: the click-through URL for a creative that has no click handler. Without it a missing click handler is reported, not injected. Agents should ask the user for the landing page rather than invent one |
| `strictDimensions` | boolean | no | `false` | Fail when the ad size is not an IAB standard dimension (default: warn only) |

### What the agent gets back

| Field | Meaning |
|---|---|
| `success` | `true` only when every size passed. `false` means at least one size must not be uploaded |
| `status` | `pass` (every size packaged), `partial` (some sizes packaged, others failed and were skipped) or `fail` (no usable output) |
| `issues` | Blocking problems, prefixed with the size they belong to |
| `warnings` | Non-blocking problems worth reviewing |
| `fixLogs` | What was changed when `fix` was `true` |
| `packages` | Every ZIP produced - one entry per size for a multi-size campaign |
| `packagesSkipped` | Sizes that failed validation and produced no ZIP |
| `originalZipPath` | Backup of the pre-fix creative (only when `fix` was `true`) |
| `error` | Set when the run could not complete at all (for example, the folder does not exist) |
| `logs` | Progress messages from the run |

A creative that fails validation is a normal answer, not a tool error: the agent gets
`success: false` plus the findings. Tool errors are reserved for runs that can't produce a
verdict at all.

---

## Examples

The results below are real output with `logs` and empty fields left out; only the paths are changed.

### Check a campaign before handoff

> "Check every size in ~/ads/spring-sale before I send it to AdOps."

```json
{ "folderPath": "/home/me/ads/spring-sale" }
```

```json
{
  "success": false,
  "status": "partial",
  "issues": [
    "160x600: index.html: Missing: ClickTag or click handler",
    "160x600: index.html: Issue: Mixed Content/HTTP links found (1 instances)"
  ],
  "packages": [
    { "name": "300x250", "outputPath": "/home/me/ads/spring-sale/300x250-standard.zip", "size": 1002 },
    { "name": "728x90", "outputPath": "/home/me/ads/spring-sale/728x90-standard.zip", "size": 1001 }
  ],
  "packagesSkipped": ["160x600"]
}
```

Two sizes are ready to hand off; the 160x600 is not, and the agent can say why.

### Fix what can be fixed safely

> "Fix the clickTag in ~/ads/summer-banner and package it. Clicks go to https://brand.example/summer."

```json
{ "folderPath": "/home/me/ads/summer-banner", "fix": true, "clickUrl": "https://brand.example/summer" }
```

Without `clickUrl`, the size with no click handler is reported as needing one and is not
packaged - so the agent asks for the landing page instead of shipping a click to nowhere.

```json
{
  "success": true,
  "status": "pass",
  "fixLogs": ["index.html: Auto-Injected: clickTag and click handler (https://brand.example/summer)"],
  "packages": [
    { "name": "300x250", "outputPath": "/home/me/ads/compliance_summer-banner.zip", "size": 469 }
  ],
  "originalZipPath": "/home/me/ads/summer-banner_original.zip"
}
```

The creative is rewritten in place; the untouched original is in `summer-banner_original.zip`.

### Check an AMP ad against IAB sizes

> "Is ~/ads/amp-hero a valid AMP ad, and is it a standard size?"

```json
{ "folderPath": "/home/me/ads/amp-hero", "type": "amp", "strictDimensions": true }
```

`type: "amp"` applies the AMP budgets and rules; `strictDimensions` turns a non-IAB size from a warning into a failure. The result has the same shape as above.

---

## What stays on your machine

- The server reads the folder you pass and writes ZIPs on your disk: next to a single creative, or inside a campaign folder. With `fix`, it rewrites files in place and writes the `_original.zip` backup first.
- `validate_ad_creative` makes no network requests. Creative HTML, images, scripts and campaign files are never uploaded to Ad-Preflight or anyone else.
- The only network traffic is npx fetching `@ad-preflight/cli` from npm.

---

## MCP, CLI and desktop app

- **One package.** The MCP server ships inside `@ad-preflight/cli`; `ad-preflight mcp` is one of its subcommands. The tool runs the same engine as `ad-preflight package` and reports the same verdict as `package --json`.
- **The CLI** adds local preview, CI/CD exit codes and Deep Audit (`--deep` with a Pro or Team key, plus a shareable PDF report) - see the [CLI guide](CLI.md).
- **The desktop app** is a separate Windows download from [ad-preflight.com](https://ad-preflight.com/) with the same checks, Deep Audit and licence, in a window instead of a terminal - see [Desktop app](DESKTOP.md).

---

## Agent suggestions (optional)

Write agent instructions into your project so agents recognise HTML5 ad creatives and know
to validate them:

```bash
npx @ad-preflight/cli init-rules
```

It writes three files, because no single format is read everywhere:

| File | Read by |
|---|---|
| `AGENTS.md` | the cross-tool convention most agent CLIs and IDEs look for |
| `.cursor/rules/ad-preflight.mdc` | current Cursor |
| `.cursorrules` | older Cursor versions (legacy) |

Existing files are left alone; pass `--force` to overwrite. This adds project-level
instructions only - you still need the MCP config above for the tool itself to work.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Tool not appearing | Restart the client after editing its MCP config |
| Server fails to start | Check `node --version` - the supported versions are Node.js 22 and 24 |
| Wrong path error (node variant) | Verify the path to `mcp-server.js` is correct from your project root. Use the npx config to avoid path issues |
| Want CLI fallback instead | Run `npx @ad-preflight/cli package ./ad --json` and parse the output. See [CI/CD guide](CI-CD.md) |
