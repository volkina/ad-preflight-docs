# CLI guide

Preflight for ad creatives from the terminal: validate, fix, package, report - and check HTML5
banners, video and stills against the platforms they are going to, catching what causes
rejections before any platform sees the files.

**It all happens on your machine.** No upload, no account, no NDA, no run counter: the creative
is read from the folder you point at, and the verdict, the fixes and the ZIP are written back
beside it. Nothing about the creative is transmitted anywhere, which is what makes this usable on
a client's unreleased campaign. `check`, `platforms`, `doctor` and `tag` send nothing at all;
`check --measure` runs the ffprobe and ffmpeg installed on your machine. (`plugin-install`,
`trial`, `license --refresh`, `recover-license` and `plugin-uninstall` do talk to the licensing
server - see [what they send](../README.md#what-leaves-your-machine-and-what-never-does).)

**Platforms:** HTML5 banners against Google Ads · DV360 · CM360 · CM360 Studio · Google Ad
Manager, and video and stills against Meta · TikTok · YouTube · LinkedIn · Pinterest ·
Snapchat · DV360 · CM360 · Google Ad Manager. The standard checks hold for Sizmek, Adform and
any IAB-standard HTML5 ad platform.

**See also:** [Video and stills](MEDIA.md) · [Custom specs](SPECS.md) · [Deep Audit (Pro)](DEEP.md) for runtime checks in a real browser · [CI/CD guide](CI-CD.md) for pipelines · [MCP setup](MCP.md) for Cursor and AI agents

---

## Two commands, two verdicts

Read this first if you are choosing between `package` and `check`: they read the same files and
can answer differently about them, on purpose.

| | `package` | `check` |
|---|---|---|
| What decides | The standard checks: `ad.size`, click handler, HTTPS, file types and weight, one reading for every platform | The platforms you name (`--platforms` for banners, `--video-platforms` for video and stills) and your specs. With nothing named, the standard checks |
| What it writes | The upload-ready ZIP of each size that passes; with `--fix`, the repaired files | Nothing in the project |
| A campaign where one size fails | Ships the others: exit `0`, `status: "partial"` | Fails the run: exit `1` |
| Video and stills | Not judged | Judged, by `--video-platforms` |
| JSON | The package result (`success`, `status`, `packages`, ...) | One answer with both: `audit` (the standard checks) and `targets` (each platform), and `decidedBy` saying which decided |

So the same creative can pass one and fail the other. A banner that loads an image from its own
CDN passes the standard checks, and fails `check --platforms google-ads`: Google Ads only allows
a few hosts. A banner with no clickTag fails the standard checks, which expect one, and can
still clear a platform whose own rules do not ask for it.

`package --platforms` brings the platforms to `package`: each size must pass the standard checks
to be built, and clear what you name to keep its ZIP.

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

All examples below use `npx @ad-preflight/cli` - it works with either install (and even
with none: npx fetches the package). With a global install, plain `ad-preflight` works too.

---

## Commands

| Command | What it does |
|---------|-------------|
| `npx @ad-preflight/cli check <path>` | Check a banner, a campaign, a video or image file, a folder of them or a `.zip` against the platforms you name. Writes nothing |
| `npx @ad-preflight/cli package <folder>` | Validate and package an HTML5 creative into an upload-ready ZIP |
| `npx @ad-preflight/cli tag <file\|->` | Check an ad tag as text: markup, HTTPS, macros, size, click tracking, synchronous loading. Fetches nothing |
| `npx @ad-preflight/cli platforms [path]` | List the platform ids `check` takes, the pages their rules come from, and the custom specs that apply here |
| `npx @ad-preflight/cli doctor [path]` | What this machine has for `check` and `package`: ffprobe and ffmpeg (with the install line), the Deep Audit engine, the licence, the specs. Read on this machine; no server is called |
| `npx @ad-preflight/cli spec init\|list\|validate` | Write and check custom specs - see [Custom specs](SPECS.md) |
| `npx @ad-preflight/cli preview <folder>` | Open the ad in a local publisher-style page (test layout, z-index, click-through) |
| `npx @ad-preflight/cli init-rules` | Add agent instructions (`AGENTS.md`, Cursor rules) so AI agents know to check ads with ad-preflight |
| `npx @ad-preflight/cli buy` | Show how to buy the Pro Deep Audit plugin |
| `npx @ad-preflight/cli trial <token>` | Start the free Deep Audit trial (get the token at https://ad-preflight.com) |
| `npx @ad-preflight/cli plugin-install <token>` | Install the Deep Audit plugin with your purchase token - see [Deep Audit](DEEP.md) |
| `npx @ad-preflight/cli plugin-uninstall` | Remove the plugin and release this machine's seat |
| `npx @ad-preflight/cli license` | Show the license installed on this machine (`--refresh` to renew) |
| `npx @ad-preflight/cli recover-license <email>` | Email your purchase token to the address you bought with |
| `npx @ad-preflight/cli mcp` | Start the MCP server (stdio) for Cursor and other MCP clients |

`check`, `platforms`, `doctor` and `tag` take `--json` (one object on stdout, `--json=pretty`
to indent it).

---

## Check command

```bash
npx @ad-preflight/cli check <path> [options]
```

It takes a creative folder, a campaign folder (one subfolder per size), a video or image file,
a folder of those, a folder holding banners with video or stills beside them, or a `.zip` of any
of them, and tells them apart on its own. A `.zip` is extracted into a temporary folder that is
removed before the answer is printed: `check` writes nothing in the project and nothing in your
home folder.

### Options

| Flag | Description |
|------|-------------|
| `--platforms <ids>` | Banner platforms that must pass: `google-ads`, `dv360`, `cm360`, `cm360-studio`, `gam`, or `all`. Comma-separated or repeated; case does not matter |
| `--video-platforms <ids>` | Video and image platforms that must pass: `meta`, `tiktok`, `youtube`, `linkedin`, `pinterest`, `snapchat`, `dv360`, `cm360`, `gam`, or `all` |
| `--spec <file>` | A custom spec that must pass (YAML or JSON). Repeatable. Pro and Team - see [Custom specs](SPECS.md) |
| `--no-repo-specs` | Ignore the specs in `.adpreflight/specs` (a `--spec` file still applies) |
| `--measure` | Run ffprobe and ffmpeg on this machine for what a file header cannot say: loudness, silence, a bitrate the file does not declare, and the in-banner video's audio level. Exit `2` on a machine without both |
| `--allow-unmeasured` | A rule that could not be measured no longer fails the run (a file that cannot be read still does) |
| `--type <type>` | Ad type for the standard checks of a banner: `standard` (default), `amp`, `app`. The platform profiles judge standard HTML5 display only, so `--platforms` with `amp` or `app` exits `2` |
| `--strict-dimensions` | The standard checks fail a non-IAB banner size instead of warning |
| `--fail-on-warn` | A warning from a platform or spec you named fails the run |
| `--json [format]` | One JSON object on stdout. Unlike `package`, a pipe alone does not switch it on |

`dv360`, `cm360` and `gam` are in both lists, with different rules: DV360's rules for an HTML5
banner are not its rules for a video file. That is why there are two flags. `--platforms meta`
exits `2` and says to use `--video-platforms`; an id that is not a platform at all exits `2`
with the closest one it might have meant.

### What decides: what you name must pass

| Situation | Exit |
|---|---|
| Platforms named, and every one that judges the size or file passes | `0` |
| A named platform only warns | `0` (`1` with `--fail-on-warn`) |
| A named platform fails, on any size or file | `1` |
| No named platform has anything to say about a size or file (all "not checked": TikTok on a still, CM360 Studio on a banner without Enabler) | `1` |
| A custom spec fails | `1`, whatever the platforms say |
| A rule that would fail could not be measured | `1` (`0` with `--allow-unmeasured`) |
| Nothing named, banners | what the standard checks say, as for `package`, except that one failing size fails the run |
| Nothing named, a video or still | `1` only if the file cannot be read as what it claims to be (a text file renamed `.mp4`, a file cut short, a JPEG named `.mp4`) |
| An unknown platform id, a spec that cannot be read or is not licensed, `--measure` without ffmpeg | `2` |

With nothing named, every platform is still shown, for information only, and the output says
they did not decide. Name one to let it decide and to see each of its rules with the fix and the
platform's own page.

**A campaign:** the run fails when one size fails. `package` on the same campaign exits `0` with
`status: "partial"` as long as one size packaged. There is no `partial` in `check`: a run passes
or fails.

**Banners with video or stills beside them** (a delivery folder): each kind is judged by its own
flag, `--platforms` for the banners and `--video-platforms` for the files, and a kind you named
nothing for falls on its own "nothing named" row. The run fails when either half fails. Video
and images *inside* a banner's folder are that banner's artwork: the banner platforms judge them,
including the in-banner video rules DV360 publishes.

**Video with sound.** Meta, DV360, GAM, TikTok, Snapchat and CM360 have a rule about the sound
(loudness, audio bitrate or the audio track) that only ffmpeg can measure. Named on a video with an audio track, that rule is "not measured"
without `--measure`, and the run fails on it. Run with `--measure` (needs ffprobe and ffmpeg;
`doctor` says whether this machine has them), or with `--allow-unmeasured` to accept it. Without
`--measure`, nothing is spawned and every file is read from its own header, so a CI runner with
ffmpeg and one without give the same answer.

### What it prints

The verdict in one line first (`PASS: Google Ads clears all 3 sizes.`, `FAIL: DV360 fails on 1
of 3 sizes.`), then one line per size (or file) and platform with the app's own words
(`CLEARED`, `HOLD`, `GROUNDED`, `NOT CHECKED`, `NOT MEASURED`), and under each platform you named,
every rule that failed or warned with the fix and the source page. The standard checks follow,
for information. Last: `Nothing was written in the project.`

With `--json`, the same answer as one object: `status` (`pass` or `fail`), `exitCode`,
`decidedBy` (`audit`, `readable`, `targets`), `verdict`, `input.kind` (`creative`, `campaign`,
`media`, `mixed`), `sizes[]`, `files[]` for video and stills, `audit` (the standard checks, as
`package --json` reports them), `targets[]` (each platform and spec, per size or file, with its
findings; `registry: "media"` marks a video platform), `notes` and `wrote`.

### Examples

| Goal | Command |
|------|---------|
| A banner against two platforms | `npx @ad-preflight/cli check ./my-ad --platforms google-ads,dv360` |
| A campaign against every banner platform | `npx @ad-preflight/cli check ./campaign --platforms all` |
| A video against Meta and YouTube | `npx @ad-preflight/cli check ./spot.mp4 --video-platforms meta,youtube` |
| A delivery folder of banners, video and stills | `npx @ad-preflight/cli check ./delivery --platforms gam --video-platforms tiktok,snapchat` |
| Loudness measured with the machine's ffmpeg | `npx @ad-preflight/cli check ./spot.mp4 --video-platforms dv360 --measure` |
| The standard checks only, nothing written | `npx @ad-preflight/cli check ./my-ad` |
| A ZIP, as it was sent to you | `npx @ad-preflight/cli check ./my-ad.zip --platforms cm360` |
| JSON for a script | `npx @ad-preflight/cli check ./my-ad --platforms all --json` |

---

## Package command

```bash
npx @ad-preflight/cli package <folder> [options]
```

It validates an HTML5 creative on the standard checks, reports issues, and produces a
platform-ready ZIP.

### Options

| Flag | Description |
|------|-------------|
| `--fix` | Auto-fix issues (HTTPS, `ad.size` meta, page margin). Backs up originals to `{folder}_original.zip` |
| `--click-url <url>` | With `--fix`: where clicks go, for a creative with no click handler. A clickTag is only added with this |
| `--platforms <ids>` | Banner platforms each size must clear to keep its ZIP: `google-ads`, `dv360`, `cm360`, `cm360-studio`, `gam`, or `all`. Judged after `--fix`, on the archive that was built. See below |
| `--type <type>` | Ad type: `standard` (default), `amp`, `app` |
| `--strict-dimensions` | Fail on non-IAB dimensions (default: warn only) |
| `--spec <file>` | Also enforce a custom spec (Pro and Team). Repeatable |
| `--no-repo-specs` | Ignore the specs in `.adpreflight/specs` |
| `--deep` | Run the ad in a headless browser: JS errors, CPU, network, visual, animation and behavior checks (Pro - see [Deep Audit](DEEP.md)) |
| `--report [file]` | With `--deep`: write a self-contained PDF report you can share with adops (default name: `ad-preflight-<folder>.pdf`) |
| `--report-html [file]` | Write a self-contained HTML compliance report next to the ZIP, one per size - see [Report](REPORT.md) |
| `--out <dir>` | Where the `.zip` files go. Defaults to the folder containing the creative - for a multi-size campaign, that means one archive per size, next to the campaign |
| `--sarif <file>`, `--junit <file>` | Reports for code scanning and test summaries - see [CI/CD guide](CI-CD.md#sarif-and-junit-reports) |
| `--watch` | Validate again each time a file changes (static audit only) |
| `--nopreview` | Skip opening the browser after packaging |
| `--json [format]` | Machine-readable JSON output. Use `--json=pretty` for formatted output. See [CI/CD guide](CI-CD.md) |
| `-h, --help` | Show help |

### How `--fix` works

1. Zips the folder as-is to `{folder}_original.zip` (your backup)
2. Applies fixes on disk (ad.size meta, HTTP to HTTPS, the page margin, and a clickTag when
   `--click-url` gave it somewhere to go)
3. Zips the fixed result as `compliance_{folder}.zip` (upload-ready)

You keep the backup. The compliance ZIP is what you upload.

### `--platforms`: a ZIP only for what the platform would take

```bash
npx @ad-preflight/cli package ./campaign --platforms google-ads,dv360
```

Each size is built as usual, then judged by the platforms named, after `--fix` and on the
archive that was just written. A size that one of them grounds, or that none of them has any
rule for, loses its ZIP and is reported in `packagesSkipped`, with the platform's findings in
`packagesSkippedIssues`; a platform that only warns adds a warning. The JSON carries each
platform's answer per size in `platforms[]`. The exit code is `package`'s own: a campaign with a
size left is `0` and `partial`, a creative with nothing left is `1`. Without the flag,
`package` answers exactly as it always has.

`check --platforms` judges the same sizes and fails the run instead of shipping the rest.

---

## Examples

| Goal | Command |
|------|---------|
| Validate only | `npx @ad-preflight/cli package ./my-ad` |
| Validate and auto-fix | `npx @ad-preflight/cli package ./my-ad --fix` |
| Auto-fix and add a clickTag | `npx @ad-preflight/cli package ./my-ad --fix --click-url https://brand.example/landing` |
| Package only what Google Ads would take | `npx @ad-preflight/cli package ./campaign --platforms google-ads` |
| A ZIP, as it was sent to you | `npx @ad-preflight/cli package ./my-ad.zip` |
| AMP ad | `npx @ad-preflight/cli package ./amp-ad --type amp --fix` |
| App campaign | `npx @ad-preflight/cli package ./app-ad --type app` |
| Strict IAB dimensions | `npx @ad-preflight/cli package ./my-ad --strict-dimensions` |
| Deep validation (Pro) | `npx @ad-preflight/cli package ./my-ad --deep` |
| Deep validation + PDF report | `npx @ad-preflight/cli package ./my-ad --deep --report` |
| JSON output for scripts | `npx @ad-preflight/cli package ./my-ad --json` |
| Skip browser preview | `npx @ad-preflight/cli package ./my-ad --fix --nopreview` |

With `package`, a `.zip` is extracted first, to `~/.ad-preflight/unzipped/`, and run as the
folder it holds. The archives still go next to the ZIP unless `--out` says otherwise. Mac and
Windows metadata (`__MACOSX`, `.DS_Store`, `Thumbs.db`) is left out of the extraction.

---

## Tag command

```bash
npx @ad-preflight/cli tag ./tag.html
npx @ad-preflight/cli tag - < tag.html        # or pipe it in
```

An ad tag is the `<script>`, `<ins>` or `<iframe>` an ad server hands out. `tag` checks its
text - the same check the desktop app runs first on a pasted tag:

| Check | Fails when | Warns when |
|---|---|---|
| Tag markup | curly quotes, an element opened and never closed (a tag cut off when copied) | |
| Secure (HTTPS) URLs | an `http://` URL | a URL with no protocol (`//host/...`) |
| Macros | a broken macro (`${CLICK_URL` with no brace) | a placeholder left in (`[timestamp]`, `INSERT_...`), or macros from two platforms |
| Ad size declared & IAB | two different sizes in one tag | no size, or a size that is not IAB standard |
| Click tracking | | an empty click-tracker slot |
| Asynchronous loading | | `document.write`, or a synchronous `/adj/` tag |

A whole HTML page or an HTML-escaped paste fails as not a runnable tag; a URL, a VAST video tag
or text that is not a tag at all is refused with a sentence saying what to give it instead.

**It fetches nothing and runs nothing.** No request is made, to the ad server or to any URL in
the tag. Loading the tag live is the Deep tag audit, in the desktop app.

Exit codes: `0` the tag can run as it is (warnings included), `1` it cannot, the text is not a
tag, or the file cannot be read, `2` the command is wrong. `--json` gives the checks with their
line numbers and fixes, the ad server it recognised, the declared size, and the macros in the
tag.

---

## Platforms and doctor

```bash
npx @ad-preflight/cli platforms          # the ids, their sources, the specs that apply here
npx @ad-preflight/cli doctor             # ffprobe, ffmpeg, the Deep engine, the licence, the specs
```

`platforms` lists every id `--platforms` and `--video-platforms` take, with the pages each
platform's rules come from and the day each was read. `doctor` says what this machine has:
whether `check --measure` can run here and the line that installs ffmpeg if not, whether the
Deep Audit engine is installed, the licence on disk (read, not verified with any server) and
the custom specs found. Both take a folder to look for `.adpreflight/specs` from, and `--json`.

---

## Local preview

Test your ad in a publisher-style page before uploading - check layout, z-index stacking, and click-through behavior:

```bash
npx @ad-preflight/cli preview ./my-ad
npx @ad-preflight/cli preview ./my-ad --port 8080   # custom port (default: 3750)
```

Opens a local browser page that mimics how the ad will appear on a publisher site.
Multi-size campaigns are detected automatically - every size gets an entry in the preview.

---

## Free, Pro and Team

`package`, `check` with every banner and video platform, `tag`, `platforms`, `doctor` and
`preview` are free, with no account and no run counter. Custom specs (`--spec`,
`.adpreflight/specs`) are part of Pro and Team, as in the desktop app: a run that applies one
needs a licence activated on that machine, and exits `2` without one. The Deep Audit is Pro.

The Deep Audit runs your ad in a real headless browser and reports what the standard audit can't
catch: runtime JavaScript errors, CPU on pace for Google's Heavy Ad Intervention, network
problems, blank renders, slot overflow, animation-limit violations, and auto-redirects.
Multi-size packs get one rolled-up report, and `--report` produces a shareable PDF scorecard.

```bash
npx @ad-preflight/cli package ./my-ad --deep    # Requires the Pro plugin
```

**Try it free:** get a trial token at https://ad-preflight.com, then:

```bash
npx @ad-preflight/cli trial <token>
```

**License management:**

```bash
npx @ad-preflight/cli buy                        # How to buy
npx @ad-preflight/cli plugin-install <token>     # Install the plugin on this machine
npx @ad-preflight/cli license                    # Check status (--refresh to renew)
npx @ad-preflight/cli recover-license <email>    # Lost your token? Get it emailed
npx @ad-preflight/cli plugin-uninstall           # Remove and free this machine's seat
```

Plans, pricing and machine limits: https://ad-preflight.com. Core features remain free forever.

**Full guide: [Deep Audit (Pro)](DEEP.md)** - what it checks, where to buy, installation, and troubleshooting.
