# MCP setup

Let AI agents preflight HTML5 ad creatives - validate, fix, package - without leaving the editor.
ad-preflight runs as an MCP server in Cursor (or any MCP-compatible client) and gives the agent
the standard audit of `package`: IAB sizes, click handlers (clickTag, Enabler, Exit API),
ad.size, HTTPS, file types and weight.

**The server runs on your machine and nothing is uploaded.** It is a local stdio process your
editor starts on demand: it reads the creative folder from disk, and the creative, the verdict and
the fixes stay there. That is the difference from handing an agent a web validator - no file of
your client's unreleased campaign is posted to a third-party form by a tool call you did not
watch, and there is no API key or account in the loop.

**See also:** [CLI guide](CLI.md) for full command reference · [CI/CD guide](CI-CD.md) for pipelines · [Deep Audit (Pro)](DEEP.md) for runtime checks

---

## How it works

- Exposes one tool: **`validate_ad_creative`** - validates and optionally auto-fixes an HTML5 ad creative
- Also registers two prompts (`analyze_ad`, `fix_ad`) and three reference resources (platform specifications, file size limits, allowed file types) - your MCP client lists them alongside the tool
- Runs over stdio - Cursor starts it on demand, no separate server process
- Same validation rules as the CLI's `package`: click handlers (clickTag, Enabler API, Exit API), ad.size meta, HTTPS, file types, size limits, IAB dimensions

The tool gives `package`'s verdict, on the standard checks. The per-platform verdicts (five banner platforms, nine video and image platforms), video and stills, and ad tags are CLI commands: an agent that can run a shell gets them from `npx @ad-preflight/cli check <path> --platforms ... --json` and `npx @ad-preflight/cli tag <file> --json`. The two verdicts can differ about the same creative: see the [CLI guide](CLI.md#two-commands-two-verdicts).

---

## Configuration

Add ad-preflight to your MCP config: `.cursor/mcp.json` (project-level) or `~/.cursor/mcp.json` (global).

### Recommended (npx)

Works whether the package is installed locally or not:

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

### Alternative (explicit path)

Use when you prefer a fixed install path or want to avoid npx:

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

**Restart Cursor after changing the config.**

---

## Tool: `validate_ad_creative`

Runs the standard audit of `package` on an HTML5 ad creative and packages every size that
passes into its own upload-ready ZIP. Its verdict is the standard audit's, not a platform's.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `folderPath` | string | yes | - | Absolute path to the creative folder - a single creative, or a campaign folder with one subfolder per size - or to a `.zip` of it |
| `type` | string | no | `"standard"` | Ad type: `standard`, `amp`, or `app` |
| `fix` | boolean | no | `false` | Auto-fix issues (HTTPS, ad.size, page margin; a click handler only with `clickUrl`). Rewrites the creative in place and backs the original up to `<folder>_original.zip` |
| `clickUrl` | string | no | - | With `fix`: the landing page for a creative that has no click handler. Without it a missing click handler is reported, never invented |
| `strictDimensions` | boolean | no | `false` | Fail when the ad size is not an IAB standard dimension (default: warn only) |
| `specs` | string[] | no | - | Custom spec files to enforce too, as absolute paths. The repo's own `.adpreflight/specs` always apply. Needs a Pro or Team licence (below) |

### What it writes

The tool is not read-only, and its MCP hints say so (`readOnlyHint: false`,
`destructiveHint: true`, `idempotentHint: false`, `openWorldHint: false`):

- every run that passes writes its ZIPs next to the creative (or next to the `.zip` given),
  replacing ZIPs of the same name;
- with `fix`, it rewrites the creative's own files in place, after backing them up to
  `<folder>_original.zip`. A second `fix` run replaces that backup with the already-fixed
  files, so keep the first one if you need the original;
- a `.zip` is extracted under `~/.ad-preflight/unzipped` first, replacing the previous
  extraction of the same ZIP.

It makes no network request: it reads the creative and, when a spec applies, the licence on
this machine.

### Custom specs need Pro or Team

A spec is a publisher's or client's own rules ([SPECS.md](SPECS.md)). As in the CLI and the
desktop app, applying one needs a Pro or Team licence (or a trial that has not ended) on the
machine. Without one, a call that would apply a spec - named in `specs`, or found in a
`.adpreflight/specs` folder - is refused as a tool error, with the same sentence the CLI
prints, and nothing is packaged or fixed. The spec is never dropped quietly. The tool always
applies the repo's specs; to run without them, the CLI's `package` and `check` take
`--no-repo-specs`.

### What the agent sees

The tool returns a structured result the agent can act on:

| Field | Meaning |
|---|---|
| `success` | `true` only when every size passed and was packaged. `false` means at least one size must not be uploaded |
| `status` | `pass`, `partial` (some sizes packaged, others failed and were skipped) or `fail` |
| `issues` | Blocking problems that made validation fail, including why each skipped size was skipped |
| `warnings` | Non-blocking problems worth reviewing |
| `fixLogs` | What was changed when `fix` was `true` |
| `packages` | Every ZIP produced - one entry per size for a multi-size campaign |
| `packagesSkipped` | Sizes that failed validation and produced no ZIP |
| `originalZipPath` | Backup of the pre-fix creative (only when `fix` was `true`) |
| `error` | Set when the run could not produce a verdict |
| `logs` | Progress messages from the run |

A creative that fails validation is a normal answer, not a tool error: the agent gets
`success: false` plus the findings. Tool errors (`isError`) are reserved for runs that can't
produce a verdict at all: the folder doesn't exist, a spec file can't be read, or a spec was
refused for want of a licence.

---

## Example prompts

Once MCP is configured, ask the agent naturally:

| Prompt | What happens |
|--------|-------------|
| "Validate this ad creative" | Runs validation only (`fix: false`) |
| "Check and fix issues in this ad" | Validates and auto-fixes (`fix: true`) |
| "Validate this AMP ad" | Validates with `type: "amp"` |
| "Validate every size in this campaign" | Validates each size subfolder and reports which ones passed |
| "Is this ad ready for Google Ads?" | Runs the standard checks. Google Ads' own rules are `check --platforms google-ads` in the CLI |

The agent calls `validate_ad_creative` with the appropriate parameters based on your prompt.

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
| Tool not appearing in Cursor | Restart Cursor after editing `.cursor/mcp.json` |
| Wrong path error (node variant) | Verify the path to `mcp-server.js` is correct from your project root. Use the npx config to avoid path issues |
| Want CLI fallback instead | Run `npx @ad-preflight/cli package ./ad --json`, or `check ./ad --platforms all --json`, and parse the output. See [CI/CD guide](CI-CD.md) |
