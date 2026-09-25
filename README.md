# Ad-Preflight

<img src="https://ad-preflight.com/demo.gif?v=3" alt="Ad-Preflight validating and auto-fixing an HTML5 ad, then unlocking the Pro Deep Audit" width="600" />

▶ [Watch the full Deep Audit walkthrough](https://ad-preflight.com/cli#walkthrough) (36s, on ad-preflight.com)

**Stop getting HTML5 ads rejected.** Validate, auto-fix, and package creatives before you upload - works with any platform that accepts HTML5 ads.

> ### 🔒 Everything runs on your machine
> **Creatives are never uploaded.** No portals, no accounts. Every validation, auto-fix and package step is local - and so is the Pro Deep Audit, which drives a headless browser on your own computer.

**Works with:** Google Ads · DV360 · Doubleclick · Sizmek · Adform · and any platform following IAB HTML5 ad standards

[![npm version](https://img.shields.io/npm/v/@ad-preflight/cli)](https://www.npmjs.com/package/@ad-preflight/cli)

---

## Quick start

```bash
npx @ad-preflight/cli package ./my-ad --fix --click-url https://brand.example/landing
```

```
✔ Ad validated
✔ Auto-fixed: clickTag added (brand.example/landing), ad.size meta added
✔ Zip created: compliance_my-ad.zip (48 KB - under 150 KB limit)
✔ Original backed up: my-ad_original.zip
```

---

## What it catches - and what it fixes

| Validation check | Auto-fix (`--fix`) |
|---|---|
| Missing or incorrect `<meta name="ad.size">` | ✅ Injects from CSS dimensions |
| Missing click handler (clickTag, Enabler API, Exit API) | ✅ With `--click-url <url>`: adds a clickTag pointing there. Without a URL the size fails - a click that goes nowhere is not a fix |
| Page margin not reset (the ad sits 8px off and is clipped in the slot) | ✅ Adds `html,body{margin:0}` |
| HTTP references (rejected by ad platforms) | ✅ Converts to HTTPS |
| Bundle exceeds size limit (150KB / 600KB / 5MB) | - |
| Non-standard IAB dimensions | - (warns; fails with `--strict-dimensions`) |
| `ad.size` missing and not inferable from the markup | - (fails for `standard` and `app`: Google Ads and CM360 reject it) |
| Spoofed file extensions (magic-number check) | - |

With `--fix`, originals are backed up to `{folder}_original.zip` so nothing is lost.

---

## Works wherever you work

| Use case | How | Guide |
|----------|-----|-------|
| **Desktop app** | Drop a folder in a window - no terminal, no Node, same verdicts | [Desktop app](docs/DESKTOP.md) |
| **Terminal** | `npx @ad-preflight/cli package ./ad --fix` - human-friendly output with optional browser preview | [CLI guide](docs/CLI.md) |
| **CI/CD** | `npx @ad-preflight/cli package ./ad --json` - single JSON on stdout, exit codes 0/1/2/3, auto machine mode | [CI/CD guide](docs/CI-CD.md) |
| **AI agents (MCP)** | `npx -y @ad-preflight/cli mcp` - Cursor, Claude Desktop and other MCP clients validate, fix and package ads through the `validate_ad_creative` tool | [MCP server](docs/MCP.md) |

Same validation logic everywhere. Output adapts automatically: human-friendly in a TTY, machine-readable JSON when piped or with `--json`.

---

## Free vs Pro

| Capability | Free | Pro |
|---|:---:|:---:|
| Standard audit (meta tags, ClickTag, HTTPS, file types, size limits) | ✅ | ✅ |
| Auto-fix mode (`--fix`) | ✅ | ✅ |
| IAB dimension validation | ✅ | ✅ |
| ZIP packaging (upload-ready output) | ✅ | ✅ |
| CI/CD and MCP integration | ✅ | ✅ |
| Local preview (publisher-style page) | ✅ | ✅ |
| Deep Audit in a real browser (`--deep`) | - | ✅ |
| Runtime JavaScript error detection (with file:line) | - | ✅ |
| CPU profiling & Google Heavy Ad risk (low-end device emulation) | - | ✅ |
| Network waterfall, HTTPS & load-budget analysis | - | ✅ |
| Visual checks: screenshots, blank render, slot overflow, border rule | - | ✅ |
| Animation limit (30s) & auto-redirect/popup detection | - | ✅ |
| Multi-size pack reports + shareable PDF report (`--report`) | - | ✅ |

> **Get started free. Upgrade when you need runtime validation.**
>
> `npx @ad-preflight/cli buy` or visit [ad-preflight.com](https://ad-preflight.com)

**License management:**

```bash
npx @ad-preflight/cli buy                        # How to buy
npx @ad-preflight/cli plugin-install <token>     # Install the Pro plugin on this machine
npx @ad-preflight/cli license                    # Check license status
npx @ad-preflight/cli recover-license <email>    # Lost your token? Get it emailed
npx @ad-preflight/cli plugin-uninstall           # Remove and free this machine's seat
```

Plans, pricing and machine limits: [ad-preflight.com](https://ad-preflight.com). Core (static)
features are free forever. Full guide: [Deep Audit](docs/DEEP.md).

---

## Try Deep Audit free

Installing the CLI gives you all the **free** static tools right away. The **Deep Audit**
(`--deep`) - real-browser CPU / network / visual checks plus the shareable PDF report - is
Pro, but you can try it free, no purchase:

```bash
# 1. Get your trial token at https://ad-preflight.com - we email it to you
npx @ad-preflight/cli trial <token>            # 2. activate the trial on this machine
npx @ad-preflight/cli package ./my-ad --deep   # 3. run your first Deep Audit
```

The trial needs an internet connection; its limits and terms are on
[ad-preflight.com](https://ad-preflight.com). Running `--deep` without the plugin also
prints these steps.

Ready for whole-campaign (multi-size) audits and clean, unwatermarked reports?
See plans and pricing at [ad-preflight.com](https://ad-preflight.com).

---

## Installation

**Global (recommended):**

```bash
npm install -g @ad-preflight/cli
ad-preflight --help
```

**Project dependency:**

```bash
npm install --save-dev @ad-preflight/cli
npx @ad-preflight/cli package ./ad
```

`npx @ad-preflight/cli` works with either install - and with none at all (npx fetches
the package on first use).

For pipeline setup, see the [CI/CD guide](docs/CI-CD.md). For MCP clients, see [MCP server](docs/MCP.md). For Pro runtime validation, see [Deep Audit](docs/DEEP.md).

---

## Documentation

- [Desktop app](docs/DESKTOP.md) - Install, licence and seats, Deep Audit, reports
- [CLI guide](docs/CLI.md) - Commands, options, examples, local preview
- [Deep Audit (Pro)](docs/DEEP.md) - What `--deep` checks, install, reports, troubleshooting
- [CI/CD guide](docs/CI-CD.md) - Machine mode, exit codes, JSON schema, pipeline examples
- [MCP server](docs/MCP.md) - Client config, `validate_ad_creative` tool, examples, what stays local

---

## License

See [LICENSE.md](LICENSE.md).
