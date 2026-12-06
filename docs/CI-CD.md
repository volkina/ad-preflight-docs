# CI/CD guide

Catch broken ad creatives in your pipeline - before they reach any ad platform. ad-preflight validates HTML5 banners against IAB standards, judges banners, video and stills against the platforms you name (Google Ads, DV360, CM360, CM360 Studio and Google Ad Manager for banners; Meta, TikTok, YouTube, LinkedIn, Pinterest, Snapchat, DV360, CM360 and Google Ad Manager for video and stills), outputs machine-readable JSON, and uses standard exit codes. It runs on the runner; the creative is never uploaded, and `check` sends nothing at all.

**See also:** [CLI guide](CLI.md) for full command reference · [Deep Audit (Pro)](DEEP.md) for `--deep` in pipelines · [MCP setup](MCP.md) for Cursor and AI agents

---

## Install in CI

**As a dev dependency (recommended - locked version):**

```bash
npm install --save-dev @ad-preflight/cli
```

**Or run with npx (no install needed):**

```bash
npx -y @ad-preflight/cli package ./ad --json
```

---

## `package` or `check`: two verdicts

Pick the command by the question the job answers. They read the same files and can disagree, on purpose:

| | `package` | `check` |
|---|---|---|
| What decides | The standard checks (`ad.size`, click handler, HTTPS, file types, weight) | The platforms you name with `--platforms` and `--video-platforms`, and your specs; with nothing named, the standard checks |
| What it writes | An upload-ready ZIP per size that passes | Nothing in the checkout |
| A campaign where one size fails | Exit `0`, `status: "partial"`: the other sizes ship | Exit `1`: the run fails |
| Video and stills | Not judged | Judged |

A banner can pass the standard checks and be refused by Google Ads (an image from a host it does not allow), or fail them and clear a platform whose own rules do not ask for what is missing. For a gate on a pull request, `check` with the platforms the creative is going to is usually the answer you want; for the job that builds what gets uploaded, `package`, with `--platforms` to keep only the sizes those platforms would take.

---

## Machine mode

In machine mode, ad-preflight writes **exactly one JSON object** to stdout - no banners, no progress bars, no tips. Use the exit code for pass/fail.

For `package`, machine mode activates automatically when:

- You pass `--json` or `--json=pretty`
- stdout is not a TTY (pipes, CI runners, headless environments)

`check`, `tag`, `platforms` and `doctor` print JSON only with `--json`: on a runner they print the human verdict, which is what a person reads in the job log, and the exit code carries the result either way.

---

## Exit codes

| Code | Meaning | Action |
|------|---------|--------|
| **0** | `package`: validation passed, ZIP created. `check`: everything you named passes (with nothing named, the standard checks pass) | Continue pipeline |
| **1** | `package`: validation failed, Deep Audit failed, or runtime error. `check`: something you named fails on a size or file, nothing you named checks one, a rule could not be measured, or a file is not what it claims to be | Fail the build |
| **2** | Invalid arguments or setup problem (an unknown platform id, `--deep` without the plugin installed, `--measure` without ffmpeg, a custom spec with no Pro or Team licence on the machine, unsupported Node major) | Fix the command / finish setup |
| **3** | Licensing: system not supported, trial already used, or license no longer active | Needs a human - see the message |

Code **3** comes from the setup commands (`plugin-install`, `trial`). `package` and `check`
only ever exit 0, 1 or 2 - a licence that refuses the Deep Audit fails the run as exit **1**.
Exit **2** is never a failing creative: a job can always tell "your banner fails" from "your
command is wrong".

> **Multi-size campaigns:** with `package`, a size that fails validation is skipped, but the
> run still exits **0** if the other sizes packaged. Check `packagesSkipped` in the JSON (and
> fail the build yourself if it isn't empty) so a dropped size can't slip through unnoticed.
> `check` fails the run (exit **1**) when one size fails.

---

## Non-interactive shells

No command hangs waiting for input when there is no terminal:

- `package`, `preview` - never prompt.
- `plugin-install <token>` - refuses to **replace** an existing license in a non-interactive shell; pass `--force` when that is intended.
- `recover-license <email>` - the email must be passed as an argument (exits 2 otherwise).
- `trial <token>` - the token is required; request it at https://ad-preflight.com first.

---

## JSON output

**Success** (exit 0):

```json
{
  "success": true,
  "outputPath": "compliance_my-ad.zip",
  "size": 12345,
  "type": "standard",
  "warnings": [],
  "fixLogs": [],
  "staticChecks": [ { "id": "clicktag", "label": "Click handler", "status": "pass" } ],
  "staticChecksBySize": { "...": [] },
  "packages": [
    { "name": "my-ad", "outputPath": "compliance_my-ad.zip", "size": 12345 }
  ]
}
```

Notes for parsers:

- **Collect artifacts from `packages`, not from `outputPath`.** For a multi-size campaign
  there is one entry per size; top-level `outputPath`/`size` describe only the first ZIP.
  Sizes that failed validation appear in `packagesSkipped` instead.
- `originalZipPath` is present only when `--fix` ran (path of the pre-fix backup ZIP).
- `deep` is present only when `--deep` ran (the Deep Audit report object).
- `staticChecks` / `staticChecksBySize` feed the human report checklist - safe to ignore in CI.

**Failure** (exit 1):

```json
{
  "success": false,
  "issues": ["Missing var clickTag", "HTTP resource detected"],
  "warnings": [],
  "error": "Validation failed: 2 issues found"
}
```

Check `result.success === true` and exit code `0` to confirm a pass.

With `--platforms`, `package` adds `platforms`: each named platform's answer per packaged size (`id`, `size`, `status`, `checks`). A size it grounds is in `packagesSkipped`, with the platform's findings in `packagesSkippedIssues`.

**`check --json`** prints one object for a banner, a campaign, video and stills alike:

```json
{
  "command": "check",
  "status": "fail",
  "exitCode": 1,
  "decidedBy": ["targets"],
  "verdict": "FAIL: Google Ads fails on 1 of 3 sizes.",
  "input": { "path": "/ci/banners", "kind": "campaign", "zip": false },
  "named": { "platforms": ["google-ads"], "specs": [] },
  "sizes": [ { "name": "728x90", "status": "fail", "basis": "platforms", "audit": "pass", "reasons": [] } ],
  "audit": { "success": true, "status": "pass", "issues": [], "warnings": [] },
  "targets": [ { "id": "google-ads", "decides": true, "status": "fail", "sizes": [ { "size": "728x90", "status": "fail", "findings": [ { "rule": "google-ads-external-allowlist", "detail": "...", "fix": "...", "sources": ["https://support.google.com/..."] } ] } ] } ],
  "notes": [],
  "wrote": { "project": [], "temporary": { "made": true, "removed": true } }
}
```

(shortened). `status` is only ever `pass` or `fail`, and `decidedBy` says what the exit code rests on: `targets` (what you named), `audit` (the standard checks, for banners with nothing named) or `readable` (whether each video or still can be read as what it claims to be). `audit` is the standard checks as `package --json` reports them, for information when platforms were named. A video or still adds `files[]`; its platforms carry `registry: "media"`, which tells DV360's video rules from its banner rules.

---

## Pipeline examples

### Simple - fail on non-zero exit

```bash
npx -y @ad-preflight/cli package ./ad --json
# Exit code 0 = pass. That's it.
```

### Shell script - capture output

```bash
#!/bin/sh
set -e
npx -y @ad-preflight/cli package ./ad --json > result.json
echo "Ad validation passed"
```

### GitHub Actions

```yaml
- name: Validate ad creative
  run: npx -y @ad-preflight/cli package ./ad --json > result.json

- name: Check result
  run: |
    if [ "$(jq -r .success result.json)" != "true" ]; then
      echo "::error::Ad validation failed"
      jq . result.json
      exit 1
    fi
```

### GitLab CI

```yaml
validate-ad:
  script:
    - npx -y @ad-preflight/cli package ./ad --json > result.json
  artifacts:
    paths:
      - result.json
    when: always
```

### With auto-fix in CI

```bash
npx -y @ad-preflight/cli package ./ad --fix --json > result.json
# Produces compliance_ad.zip (fixed) and ad_original.zip (backup)
# Upload compliance_ad.zip as your build artifact
```

### Check against the platforms the creatives are going to

```bash
# Banners: every size must clear Google Ads and DV360
npx -y @ad-preflight/cli check ./banners --platforms google-ads,dv360

# A delivery folder of banners, video and stills: each kind by its own flag
npx -y @ad-preflight/cli check ./delivery --platforms gam --video-platforms meta,tiktok

# The answer as JSON, for a later step
npx -y @ad-preflight/cli check ./banners --platforms all --json > check.json
```

`check` writes nothing into the checkout: no ZIP, no report file. Its log is the human verdict, one line per size and platform, with the fix and the platform's page under every rule that failed.

**Video with sound.** Meta, DV360, Google Ad Manager, TikTok, Snapchat and CM360 have a rule about the sound (loudness, audio bitrate or the audio track) that only ffmpeg can measure. Named on a video with an audio track, that rule is not measured unless the run has `--measure`, and the job fails on it. Either install ffmpeg on the runner and measure:

```yaml
- run: sudo apt-get update && sudo apt-get install -y ffmpeg
- run: npx -y @ad-preflight/cli check ./video --video-platforms dv360,meta --measure
```

or accept what was not measured with `--allow-unmeasured`. `--measure` on a runner without ffprobe and ffmpeg exits 2; `npx @ad-preflight/cli doctor` prints what the runner has. Without `--measure` nothing is spawned, so the answer is the same on every runner.

**Custom specs in CI** are Pro and Team: a run that applies one needs a licence activated on the runner (see [Custom specs](SPECS.md#in-ci)). The platform checks need none.

### Ad tags

```bash
npx -y @ad-preflight/cli tag ./tags/leaderboard.html
```

The tag's text is checked (markup, HTTPS, macros, size, click tracking, synchronous loading); nothing is fetched. Exit 1 when the tag would not run as it is.

---

## Options reference

All [CLI options](CLI.md) work in machine mode. Common CI flags:

| Flag | Use in CI |
|------|-----------|
| `--json` | Machine-readable output (default: compact) |
| `--json=pretty` | Pretty-printed JSON (easier to read in logs) |
| `--platforms <ids>` | `check`: the banner platforms that must pass. `package`: each size keeps its ZIP only if it clears them |
| `--video-platforms <ids>` | `check`: the video and image platforms that must pass |
| `--measure`, `--allow-unmeasured` | `check`: measure the sound with the runner's ffmpeg, or accept a rule nobody measured |
| `--fail-on-warn` | `check`: a warning from a platform or spec you named fails the run |
| `--fix` | `package`: auto-fix issues and produce upload-ready ZIP |
| `--type amp` | Validate as AMP ad (600KB limit) |
| `--strict-dimensions` | Fail on non-IAB dimensions instead of warning |
| `--deep` | `package`: headless browser validation (Pro license required) |

---

## SARIF and JUnit reports

Two more outputs of `package`, next to `--json`, so the findings show up in the tools your team already reads (`check` does not write them):

```bash
npx -y @ad-preflight/cli package ./banners --sarif ad-preflight.sarif --junit ad-preflight-junit.xml
```

Both are written for a pass and for a failure alike, and do not change the exit code, the JSON on stdout or anything else about the run. A report that cannot be written is a line on stderr. They work with `--fix`, `--type` and multi-size campaigns. A run that the command line stops before it starts (a bad `--click-url`, say, exit code 2) may leave no report.

**`--sarif <file>`: GitHub code scanning.** SARIF 2.1.0, one `rule` per check (ids below, each with a `helpUri` to its entry on this page), one `result` per finding, at the real file and, where it can be found, the line. Severities map as: a failed check is `error`, a warning is `warning`, a repair made by `--fix` is `note`. Paths are relative to the working directory, so run from the repository root. The file has no timestamps and no machine paths, and findings keep a stable fingerprint, so two runs over the same creative are byte-identical and code scanning matches alerts between runs. Upload it with `github/codeql-action/upload-sarif`: the [GitHub Action guide](GITHUB-ACTION.md) has a workflow that does, with the CLI in a plain step (the Action itself is not available yet).

**`--junit <file>`: GitLab and GitHub test reports.** JUnit XML: one `testsuite` per creative (per size folder in a campaign), one `testcase` per check. A failed check is a `<failure>` carrying the finding with its file and line; a check that could not be evaluated (the package size of a size that failed validation) is `<skipped>`; warnings and repairs stay passing tests with the text in `<system-out>`; a run that failed outside any creative is an `<error>`. `time` is always `0`, to keep the file reproducible. In GitLab, publish it with `artifacts: reports: junit:` (a ready GitLab template is not available yet); on GitHub give it to a test-report action such as `mikepenz/action-junit-report`.

```yaml
# GitLab CI
ad-preflight:
  image: node:22
  script: npx -y @ad-preflight/cli package ./banners --junit ad-preflight-junit.xml --json
  artifacts:
    when: always
    reports:
      junit: ad-preflight-junit.xml
```

While you author a banner, `--watch` runs the static audit again each time a file in the folder changes and prints one line per run (`✗ 1 error, 1 warning · first: clicktag banner/index.html:3`). It cannot be combined with `--fix` or `--deep`; with `--json` it prints one JSON object per run.

The lines are best-effort: the engine reports files, so a finding is placed by text search, on the offending line for something present (an `http://` URL) and on `<head>` or `<body>` where a missing piece belongs.

### Rule reference

These are the check ids used by `--sarif`, `--junit` and the `staticChecks` of the JSON. The first six come from the static audit; the rest are the [Deep Audit](DEEP.md) checks, which appear when `--deep` ran.

#### `file-types`
File types & signatures valid. Every file has an allowed extension and its content matches it. Reported as an error. Remove executables and rename or re-export images whose bytes do not match their extension.

#### `ad-size`
Ad size declared & IAB standard. The entry page declares its size in <meta name="ad.size"> and it is an IAB standard dimension. Reported as an error. Add <meta name="ad.size" content="width=300,height=250"> to index.html, or run with --fix.

#### `clicktag`
ClickTag / exit handler. The creative has a click handler the platform can route clicks through (clickTag, Enabler, Exit API). Reported as an error. Add a clickTag, or run with --fix --click-url <landing page> to inject one.

#### `https`
Secure (HTTPS) resources. No resource is loaded over http://; ad platforms reject insecure references. Reported as an error. Change http:// to https://, or run with --fix.

#### `page-margin`
Page margin reset. html and body have margin 0; otherwise the ad is shifted 8px and clipped in its slot. Reported as a warning. Add html,body{margin:0}, or run with --fix.

#### `file-size`
Total size within platform limit. The packaged creative is under the size limit of its profile (150 KB standard, 600 KB AMP, 5 MB app). Reported as a warning. Compress images, minify scripts and drop unused assets.

#### `js-errors`
JavaScript errors. The creative runs without uncaught errors in a real browser. Reported as an error. Fix the script error at the reported file and line.

#### `long-tasks`
Long tasks. The main thread is never blocked for long stretches. Reported as a warning. Split or defer the heavy work.

#### `cpu`
CPU usage. CPU use stays under the pace of Google's Heavy Ad Intervention. Reported as a warning. Reduce animation work and timers.

#### `network`
Network. Requests stay light, secure and successful. Reported as a warning. Remove failed or insecure requests and load less up front.

#### `visual`
Visual. The creative renders (not blank) and stays inside its slot. Reported as an error. Check the render and the slot dimensions.

#### `animation`
Animation. Animation ends within the platform limit (30 seconds). Reported as a warning. Shorten or stop looping animation.

#### `playback`
Reserved. No released Deep Audit engine reports it, so no `--sarif` or `--junit` file carries it.

#### `behavior`
Behaviour & containment. The creative behaves inside a sandboxed slot: no redirects, no escapes. Reported as a warning. Remove auto-redirects and top-frame access.
