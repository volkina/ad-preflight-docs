# Ad-Preflight

**Preflight for HTML5 ad creatives — validate, fix, package, report.**

**It runs entirely on your machine or in your CI.** No upload. No account. No NDA. Unlimited
local runs. Your files never leave your machine.

<img src="https://ad-preflight.com/demo.gif?v=3" alt="Ad-Preflight validating and auto-fixing an HTML5 ad, then unlocking the Pro Deep Audit" width="600" />

▶ [Watch the full Deep Audit walkthrough](https://ad-preflight.com/cli#walkthrough) (36s, on ad-preflight.com)

[![npm version](https://img.shields.io/npm/v/@ad-preflight/cli)](https://www.npmjs.com/package/@ad-preflight/cli)

```bash
npx @ad-preflight/cli package ./my-ad --fix
```

Catch the rejections before the ad server does: missing `ad.size`, no clickTag, `http://`
references, over-weight bundles, spoofed file types - and with the Pro Deep Audit, the runtime
faults that only show up in a browser.

> **Nothing to install?** Run the free check in your browser at
> **[ad-preflight.com](https://ad-preflight.com)** - HTML5 creatives and ad tags, no account.
> For the full set of checks without a terminal, get the
> **[Windows app](https://ad-preflight.com/download)**: drag a folder in and get a verdict per
> platform. This page covers the CLI, for developers and pipelines.

> ### 🔒 Why that matters
> The other tools in this category ask you to upload the creative to a web form, or to open an
> account first. That means a conversation with your client's legal team, a cap on how many assets
> you may check, and a file of someone else's unreleased campaign sitting on a server you do not
> control.
>
> Ad-Preflight never sends a creative anywhere. The audit, the auto-fix, the ZIP, the preview and
> the PDF report are all produced locally - and so is the Pro **Deep Audit**, which drives a
> headless Chromium on your own computer. Nothing to upload means nothing to review, nothing to
> retain, and nothing to count.

**Works with:** Google Ads · DV360 · Campaign Manager 360 · CM360 Studio · Google Ad Manager · Sizmek · Adform · and any platform following IAB HTML5 ad standards

---

## Unlimited local runs. No per-asset credits.

Validation is a loop: fix a border, run it again, fix the weight, run it again. Tools that meter
by asset or by credit make you ration that loop; tools that need an upload make you wait for it.
Ad-Preflight is licensed per machine, never per creative:

- **The free static audit is unmetered.** No sign-up, no key, no counter. Run it on 4 creatives
  or 400, in a watch loop, on every commit.
- **A Pro licence unlocks the Deep Audit on a machine**, not a quota of assets. Audit a 40-size
  campaign as often as you like.
- **Nothing phones home to count a run.** The CLI sends no telemetry at all, and nothing about a
  creative is transmitted anywhere. The exact list of what *does* use the network - licence
  activation and the like - is [below](#what-leaves-your-machine-and-what-never-does).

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
| Page margin not reset (ad sits 8px off and is clipped in the slot) | ✅ Adds `html,body{margin:0}` |
| Missing click handler (clickTag, Enabler API, Exit API) | ✅ With `--click-url <url>`: adds a clickTag pointing there. Without a URL the size fails - a click that goes nowhere is not a fix |
| `ad.size` missing and not inferable from the markup | - (fails for `standard` and `app`: Google Ads and CM360 reject it) |
| HTTP references (rejected by ad platforms) | ✅ Converts to HTTPS |
| Bundle exceeds size limit (150KB / 600KB / 5MB) | - |
| Non-standard IAB dimensions | - (warns; fails with `--strict-dimensions`) |
| Spoofed file extensions (magic-number check) | - |

With `--fix`, originals are backed up to `{folder}_original.zip` so nothing is lost.

---

## Works wherever you work

| Use case | How | Guide |
|----------|-----|-------|
| **Desktop app** | Drop a folder in a window - no terminal, no Node, same verdicts, plus a per-platform verdict board | [Desktop app](docs/DESKTOP.md) |
| **Terminal** | `npx @ad-preflight/cli package ./ad --fix` - human-friendly output with optional browser preview | [CLI guide](docs/CLI.md) |
| **CI/CD** | `npx @ad-preflight/cli package ./ad --json` - single JSON on stdout, exit codes 0/1/2/3, auto machine mode | [CI/CD guide](docs/CI-CD.md) |
| **AI agents (MCP)** | `npx -y @ad-preflight/cli mcp` - Cursor, Claude Desktop and other MCP clients validate, fix and package ads through the `validate_ad_creative` tool | [MCP server](docs/MCP.md) |

Same validation logic everywhere, and in every case on your own machine. Output adapts
automatically: human-friendly in a TTY, machine-readable JSON when piped or with `--json`.

**Per-platform verdicts — in the desktop app.** It judges one set of facts about your creative
against each platform's own rules - Google Ads, DV360, Campaign Manager 360, CM360 Studio and
Google Ad Manager - so one run tells you which platforms would take it and which would not, with
the rule and the reason named on every row. Each rule is written from that platform's own
published specification and re-checked against it on a dated schedule (last reviewed
2026-10-27). This board is a desktop-app feature; the CLI does not judge per platform.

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
| Per-platform verdict board (desktop app) | ✅ | ✅ |
| Unlimited runs - no account, no asset counter | ✅ | ✅ |
| Deep Audit in a real browser (`--deep`) | - | ✅ |
| Runtime JavaScript error detection (with file:line) | - | ✅ |
| CPU profiling & Google Heavy Ad risk (low-end device emulation) | - | ✅ |
| Network waterfall, HTTPS & load-budget analysis | - | ✅ |
| Visual checks: screenshots, blank render, slot overflow, border rule | - | ✅ |
| Animation limit (30s) & auto-redirect/popup detection | - | ✅ |
| Multi-size pack reports + shareable PDF report (`--report`) | - | ✅ |

Everything in the Free column is free forever, with no account and no run limit. **Pro is the
runtime Deep Audit - that one thing**, and it is also local, in a headless Chromium on your own
computer. Nothing else moves behind the licence.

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

## What leaves your machine, and what never does

Being exact about this is the point - it is what lets the tool through a security review.

**Your creative never leaves your machine.** The audit, `--fix`, ZIP packaging, `preview`, the
MCP server and the Deep Audit all run locally and send us nothing: not a creative, not a file
name, not a verdict, not a report. The CLI carries no telemetry.

That is a statement about what is *transmitted*, not a claim that the tool runs with the network
off. Two things do reach out while you work, and neither sends us anything: a creative that
references a remote font, pixel or asset still fetches it from that host during `preview` and the
Deep Audit - as it would in the publisher's page, which is why the Deep Audit reports those
requests back to you - and the desktop app's ad-tag check calls the ad server the tag names.

**Uses the network, and only these:**

| What | When | What it sends |
|---|---|---|
| `plugin-install` / `trial` | Once per machine, to activate | Your token, a hashed machine ID, OS, CPU architecture, Node version, and the machine's hostname as a label |
| The Pro engine download | Once per machine, after activation | Nothing about you. Downloads ~300 MB (it bundles a real Chromium), verified against a SHA-256 |
| `license --refresh` | When you ask, or when the check-in window has passed | Your token and the hashed machine ID |
| `recover-license <email>` | When you ask | The email address you type |
| `plugin-uninstall` | When you ask, to free the seat | Your token and the hashed machine ID |

A **paid** licence is checked by the engine on your own machine rather than per run, and the
machine reconnects periodically to stay licensed. A **trial** is stricter: a trial Deep Audit
needs an internet connection every time it runs.

The desktop app adds two of its own - an update check, and anonymous usage counts you can switch
off in Settings (counts only: app version and whether an offer was seen, never your files, your
results, or anything that identifies you). Both are described in [Desktop app](docs/DESKTOP.md).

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

A trial audit runs on your machine like any other, but it needs an internet connection each time,
its report is watermarked, and it covers one creative size per run. The current limits and terms
are on [ad-preflight.com](https://ad-preflight.com). Running `--deep` without the plugin also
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
- [MCP setup](docs/MCP.md) - Config, `validate_ad_creative` tool, Cursor examples

---

## License

See [LICENSE.md](LICENSE.md).
