# Compliance report (free)

One HTML file you can attach to a handoff email. Your client opens it in a browser and
sees exactly what was checked, what was repaired, and which bytes shipped - no account,
no portal, no link that expires.

**It is free.** No licence, no plugin, no trial. If you can run `package`, you can write
the report.

**It is self-contained.** Everything it shows is inside the file: styles, logo, fonts.
Opening it loads nothing - no stylesheet, script, font or image from anywhere - so it
looks the same in any browser, and opening it sends nothing to anyone. It is written on
your machine from the run that just happened: `package` uploads neither the creative nor
the report.

**See also:** [CLI guide](CLI.md) · [Deep Audit (Pro)](DEEP.md) for the runtime checks

---

## Writing one

```bash
npx @ad-preflight/cli package ./my-ad --report-html
```

The report lands next to the ZIP, named after the creative folder
(`ad-preflight-my-ad.html`). Name it yourself if you prefer:

```bash
npx @ad-preflight/cli package ./my-ad --report-html handoff-acme-q1.html
```

It works alongside everything else - `--fix`, `--json`, `--out`, `--deep`:

```bash
npx @ad-preflight/cli package ./my-ad --fix --click-url https://brand.example/landing --report-html
```

With `--fix`, the report lists every repair it made, so the client can see what changed
in the files they sent you.

### A multi-size campaign

```bash
npx @ad-preflight/cli package ./my-campaign --report-html
```

```
my-campaign/
├── 300x250/
├── 728x90/
└── 160x600/
```

You get one report per size plus an index:

```
ad-preflight-my-campaign.html           <- the index: one row per size
ad-preflight-my-campaign-300x250.html
ad-preflight-my-campaign-728x90.html
ad-preflight-my-campaign-160x600.html
```

The index carries each size's verdict, declared dimensions, package name and SHA-256, and
links to that size's own report as a sibling file. Attach the whole set, or just the index
if all anyone needs is the summary. A size that failed validation is **still listed**, with
the reason it was dropped - a report that quietly omitted it would be the one document
nobody can trust.

---

## What is in it

| Section | What it tells the reader |
|---|---|
| **Verdict** | CLEARED, HOLD or GROUNDED, and the checks that made it that |
| **Checks** | Every check, including the ones that passed - it is proof of QA, not a bug list |
| **Declared `ad.size`** | The dimensions in the markup, and whether they are an IAB standard size |
| **Click mechanism** | clickTag, Enabler (Studio), Exit API (Sizmek/Adform) or a plain handler - named, not just confirmed |
| **Platform profile** | Google display (standard), AMPHTML or App campaign, with the size limit that applies |
| **Repairs** | Every change `--fix` made, and the name of the backup ZIP holding the originals |
| **Warnings** | Anything that will not block the upload but should be looked at |
| **File inventory** | Every file in the package with its exact byte count, the uncompressed total, and the compressed total against the platform limit |
| **Package SHA-256** | The hash of the ZIP, so the receiver can prove the archive they were sent is the one that was audited |
| **Provenance** | The tool version and a local timestamp |
| **Not covered** | The runtime checks a static audit cannot make, named one by one |

Everything comes from the audit that just ran plus the archive it wrote. Nothing is
re-run, nothing is estimated.

### Verifying the hash

The receiver can check the ZIP against the report without installing anything:

```bash
shasum -a 256 my-ad-standard.zip
```

```powershell
Get-FileHash my-ad-standard.zip -Algorithm SHA256
```

---

## Attaching it to a handoff

A delivery mail that answers the questions before they are asked:

> Attached: `my-ad-standard.zip` and `ad-preflight-my-ad.html`.
>
> The HTML file is the preflight report - open it in any browser. It lists every check,
> the files in the package with their sizes, and the SHA-256 of the ZIP so you can
> confirm you received the archive that was tested.

Because the report is a single file with no external references, it survives being
forwarded, dropped in a ticket, or zipped up with the creative. It also prints cleanly:
Ctrl+P gives a tidy PDF if your client wants one for their records. It is readable in
both light and dark browser themes.

---

## How it differs from the Pro PDF

Two different documents, for two different moments.

|  | Compliance report (`--report-html`) | Deep Audit report (`--report`) |
|---|---|---|
| Price | Free | Pro plugin or trial |
| Format | One standalone `.html` | PDF, rendered by the plugin's Chromium |
| Covers | The static audit: files, `ad.size`, click handler, HTTPS, margin, sizes, hashes | All of that **plus** the creative running in a real browser |
| Runtime checks | Named as not covered | JavaScript errors with `file.js:line`, CPU against Heavy Ad Intervention, long tasks, the network waterfall, blank renders and slot overflow, animation limits, auto-redirects |
| Screenshots | No | Yes, one per size |
| Where it runs | Entirely local | Entirely local |

The compliance report never claims what it cannot see. A green report says the files are
in order, and says in as many words that the ad has not been run - which is what the
[Deep Audit](DEEP.md) adds.

Both can be written in the same run: `--report-html` gives you the static file to attach
today, `--deep --report` the full PDF.
