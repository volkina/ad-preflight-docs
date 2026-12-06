# Custom ad specs

Every publisher sends you a spec sheet. A PDF, or a line in an email: *"max 100 KB, no
GIF, 300x250 and 728x90 only, the clickTag has to be a plain URL in index.html."* Every
client has house rules on top of that. Today the only thing enforcing any of it is
somebody remembering.

A spec is that sheet, as a file of your own. Keep it next to the creatives - in the repo
that holds them, if they are in one - write it once, and the CLI, CI and your editor's
agent all enforce it, next to the built-in platform profiles. No portal, and the creative is
never uploaded: it is read on your own machine.

```bash
npx @ad-preflight/cli spec init                       # a commented starter file
npx @ad-preflight/cli spec validate .adpreflight/specs/house.yaml
npx @ad-preflight/cli check ./my-ad                   # picks up .adpreflight/specs/
npx @ad-preflight/cli check ./my-ad --platforms google-ads --spec ./northline.yaml
npx @ad-preflight/cli package ./my-ad                 # a ZIP only if every spec is met
```

**Custom specs are part of Pro and Team**, in the CLI exactly as in the desktop app (a trial
counts while it runs). A `check` or `package` run that would apply a spec - named with `--spec`
or found in `.adpreflight/specs` - needs a licence activated on that machine, and exits `2`
without one, before the spec is read. `--no-repo-specs` runs without the repo's specs. The
platform checks themselves are free.

**See also:** [CLI guide](CLI.md) · [CI/CD guide](CI-CD.md) · [MCP setup](MCP.md)

---

## A spec is data, never code

Spec files arrive by email from people you do not control, so the format gives them no
way to run anything:

- no expressions, no code, no shell, no includes, no file reads;
- path patterns are **globs** (`*`, `**`, `?`), never regular expressions - a pattern
  cannot be made to hang the CLI, and a regex written by mistake is refused with an
  explanation;
- the YAML reader accepts a small subset on purpose. Anchors, aliases, merge keys
  (`<<`), tags (`!!`), block scalars (`|`, `>`) and second documents are all refused by
  name, and size, nesting depth and value count are capped.

Everything a rule can look at is a fact `ad-preflight` already gathers from the files
(`src/core/facts.ts`). A spec picks limits for those facts. That is the whole format.

---

## Where specs live

| Where | When it applies |
|---|---|
| `.adpreflight/specs/*.yaml` (or `.yml`, `.json`) | Automatically, for every creative in the repo |
| `~/.ad-preflight/specs/*.yaml` | Automatically in the desktop app - the specs you build there |
| `--spec <file>` | That run only. Repeatable, and added to the ones above |
| `specs: ["..."]` on the MCP tool | That call only - see [MCP setup](MCP.md) |

Both folders hold the same kind of file. One travels with the creatives and is reviewed
in a pull request; the other is yours, on this machine, and applies wherever you point
the app next - which is the normal case when the banners live in a Drive folder rather
than a repository. A spec written in the app can be copied into a repo, mailed to the
agency, or read by the CLI in CI without converting anything.

Discovery walks up from the creative folder, then from the working directory, and takes
the **first** `.adpreflight/specs` it finds. A folder of specs beside one campaign means
those specs, not those plus the ones at the top of the repo - so a client with its own
rules cannot quietly inherit someone else's.

`--no-repo-specs` ignores the discovered ones; a `--spec` file still applies.
`spec list` prints exactly what would be enforced where you are standing.

---

## Field reference

Every field is optional except `schemaVersion` and `name`. **A rule you leave out is not
checked.** The fact column is what the rule is judged against.

### Identity

| Field | Type | Fact | What it does |
|---|---|---|---|
| `schemaVersion` | number | - | Required, `1` today. See [Forward compatibility](#forward-compatibility) |
| `name` | text | - | Required. Shown on every finding, so make it the publisher's name |
| `description` | text | - | For whoever reads the file next |
| `extends` | profile id | - | Start from a built-in profile: `google-ads`, `dv360`, `cm360`, `cm360-studio`, `gam`. See [Precedence](#precedence) |
| `source` | text | - | Where the sheet came from: a URL, or "email from Priya, 3 Nov" |
| `verifiedOn` | `YYYY-MM-DD` | - | When someone last checked this against the sheet |

### `weight`

| Field | Type | Fact | What it does |
|---|---|---|---|
| `maxZipBytes` | size | `archiveBytes` | The ZIP as built - what a platform actually weighs. With no ZIP built, the files on disk stand in, and the finding says so |
| `maxUncompressedBytes` | size | `totalBytes` | The files on disk, added up |
| `maxFileBytes` | size | `files[].bytes` | The largest single file. Usually how an untouched hero image is caught |

Sizes take a unit - `100KB`, `1.5MB`, `500B` - or a plain number of bytes (`102400`).

### `files`

| Field | Type | Fact | What it does |
|---|---|---|---|
| `maxCount` | number | `fileCount` | How many files the bundle may hold |
| `allowedExtensions` | list | `files[].ext` | Nothing outside this list may be in the bundle. Written with or without the dot, any case |
| `forbiddenExtensions` | list | `files[].ext` | These may not be in the bundle (`[gif]`, `[webp, mp4]`) |
| `required` | list of paths or globs | `files[].path` | Each entry must match at least one file (`index.html`, `backup*.jpg`) |
| `forbiddenPaths` | list of globs | `files[].path` | Nothing may match (`**/*.psd`, `__MACOSX/**`, `**/.DS_Store`) |
| `allowUnreferenced` | true/false | `unreferencedFiles` | `false`: every file in the bundle must be one the ad loads |

### `dimensions`

| Field | Type | Fact | What it does |
|---|---|---|---|
| `requireAdSize` | true/false | `adSize`, `adSizeDeclared` | `true`: `<meta name="ad.size">` must be there and readable |
| `allowed` | list of sizes | `adSize` | The declared size must be one of these (`[300x250, 728x90]`) |
| `forbidden` | list of sizes | `adSize` | The declared size must not be one of these |
| `mustMatchFolderName` | true/false | `nameSize` vs `adSize` | `true`: a `300x250` folder must declare `300x250` |

### `network`

| Field | Type | Fact | What it does |
|---|---|---|---|
| `httpsOnly` | true/false | `httpRefs` | `true`: no `http://` anywhere in the html, css or js. `--fix` rewrites those. An XML namespace such as `xmlns="http://www.w3.org/2000/svg"` names a namespace and loads nothing, so it does not count and is never rewritten |
| `allowedExternalHosts` | list of hosts | `externalRefs` | Which hosts the ad may load from. `[]` means everything must be in the bundle; `["*"]` allows anything; entries may be a bare host or `*.example.com` |

### `click`

| Field | Type | Fact | What it does |
|---|---|---|---|
| `require` | list | see below | **All** of these must be present |
| `requireAny` | list | see below | **At least one** must be present - for a sheet that says "clickTag or Enabler" |
| `maxExits` | number | `windowOpenCalls` + `enabler.exitCalls` | How many click-outs the creative may have |
| `allowHardcodedUrls` | true/false | `hardcodedUrls` | `false`: the landing page may not be written into the code, where no ad server can re-point it |
| `allowedClickDomains` | list of hosts | `clickTag.value`, `hardcodedUrls`, `anchorLinks` | Clicks may only go to these hosts (`*.` wildcards allowed) |

Click mechanisms for `require` and `requireAny`:

| Value | Fact | Means |
|---|---|---|
| `clickTag` | `clickTag.declared` | A `clickTag` variable is assigned somewhere |
| `clickTagInHead` | `clickTag.declaredInHead` | Assigned in a script inside `index.html`'s `<head>` |
| `clickTagLiteralInEntry` | `clickTag.literalInEntry` | Written in `index.html` as a quoted `http(s)` URL - the form an ad server can find and replace without running the code |
| `clickTagUsedByHandler` | `clickTag.usedByHandler` | Passed to `window.open`, so a click really goes where the clickTag says |
| `enabler` | `enabler.used` | Built with the DoubleClick Studio Enabler |
| `enablerExit` | `enabler.exitCalls` | Calls `Enabler.exit()` |
| `exitApi` | `exitApis`, `exitapiScript` | Uses the Exit API |
| `anyExit` | `exitApis`, `windowOpenCalls`, `enabler.exitCalls` | Has some exit at all |

### `video`

The sheet's second page: what is asked of a video file delivered on its own - an `.mp4`
beside the banners, or a folder of exports. Everything above is about an HTML5 bundle;
nothing in this group is asked of a video playing *inside* a banner, which each platform
judges by its own in-banner rules.

**Where it is enforced:** in the desktop app, on every video you drop, as one more column
beside the built-in video platforms; and in the CLI by `check`, on every video or image file
it judges, as a gate of its own beside `--video-platforms`. `package`, which builds banners,
does not apply it. A spec with only this group is not applied to banners, and one with no
`video` group is not applied to video: `check` says so in its notes.

| Field | Type | What it does |
|---|---|---|
| `containers` | list | The file must be one of these: `mp4`, `mov`, `webm`, `matroska`, `avi`, `wmv`, `mpeg`. Judged by the file's own header, not its extension |
| `videoCodecs` | list | The video stream's codec: `h264`, `hevc`, `vp8`, `vp9`, `av1`, `mpeg4`, `prores` |
| `audioCodecs` | list | The audio stream's codec: `aac`, `mp3`, `pcm`, `opus`, `vorbis`, `flac`, `alac`, `ac3`, `eac3`. A file with no audio track is a matter for `requireAudio`, not this |
| `aspectRatios` | list of `W:H` | The picture's shape, to within a pixel or two of rounding: `[16:9, 9:16, 1:1]` |
| `minWidth`, `minHeight` | number (px) | The smallest picture accepted. Reported as one row |
| `minDurationSec`, `maxDurationSec` | number (s) | How short and how long it may run. Reported as one row |
| `maxFileBytes` | size (`200MB`, `2GB`) | The heaviest file accepted |
| `maxFps` | number | The highest frame rate accepted |
| `minBitrateKbps`, `maxBitrateKbps` | number (kbps) | The floor and the ceiling for the encode |
| `requireAudio` | true/false | `true`: every video must carry sound. No audio track fails. A track of silence fails too when ffmpeg is there to measure it; without ffmpeg that row says "not measured" |
| `loudnessLufs` | number, at or under 0 | The integrated loudness the mix must hit, in LUFS |
| `loudnessToleranceLu` | number | How far either side of that target is accepted. Defaults to 1 |

Write the names the way your sheet does. `H.265`, `AVC`, `ProRes 422 HQ`, `MKV`, `.MOV` and
`PCM` are read as `hevc`, `h264`, `prores`, `matroska`, `mov` and any PCM flavour, and the
file the app saves carries the reader's name. `AAC-LC` and `HE-AAC` are read as `aac`, with
a note that the AAC profile is not checked. A name in neither list is matched exactly as
written, and `spec validate` says so.

Some of these cannot always be read from a file's header: the bitrate floor and ceiling
when the file does not state one, whether an audio track is silent, and loudness always.
They are measured when ffmpeg is installed on the PC. Without it the row says **not
measured** - never "pass" - and the app's report says how to install it.

```yaml
video:
  containers: [mp4, mov]
  aspectRatios: [16:9]
  minDurationSec: 6
  maxDurationSec: 30
  maxFileBytes: 200MB
  requireAudio: true
  loudnessLufs: -23
```

A spec may hold both pages. It is then one spec with one name on both strips: its banner
rules judge the banners and its video rules judge the videos. One with only a `video`
group is left off the banner strip, where it would have nothing to say.
[examples/specs/video-delivery.yaml](../examples/specs/video-delivery.yaml) is a whole
sheet written this way.

### `severity`

What breaking a rule does: `fail` blocks the creative, `warn` reports it and lets it
through. The default is `fail`.

```yaml
severity:
  default: fail
  files.allowUnreferenced: warn     # a spec rule, by its dotted field name
  google-ads-utf8: warn             # an inherited rule, by its id (needs `extends`)
```

Keys are the dotted field names from the tables above (`weight.maxZipBytes`,
`click.require`, `video.maxFps`, ...) or the id of a rule inherited through `extends`. A severity for an
inherited rule in a spec with no `extends` does nothing, and says so when you validate it.

---

## Precedence

With `extends`, a spec and the profile it starts from are combined in this order:

1. **The built-in profile runs first**, exactly as it does on its own.
2. **A spec rule replaces the inherited rule for the same limit.** A publisher capping
   the ZIP at 100 KB does not also want "600 KB: pass" from Google Ads in the report.
   Replacements:

   | Spec rule | Takes over |
   |---|---|
   | `weight.maxZipBytes` | the profile's ZIP / bundle weight rule |
   | `files.maxCount` | its file-count rule |
   | `files.allowedExtensions`, `files.forbiddenExtensions` | its file-types rule |
   | `files.allowUnreferenced` | its unreferenced-files rule |
   | `dimensions.requireAdSize` | its `ad.size` rule |
   | `network.httpsOnly` | its https / SSL rule |
   | `network.allowedExternalHosts` | its external-resources allowlist |

   Writing the switch at its *other* setting is a decision too: `network.httpsOnly:
   false` says "http is fine here", so the inherited https rule goes away and nothing
   replaces it.
3. **Everything else in the spec is added on top.** Click requirements, required files,
   forbidden paths, size allowlists and the rest never silence a platform rule - a
   publisher's rules are stricter than a platform's, not instead of them.
4. **`severity` has the last word**, over both the spec's own rules and the inherited ones.

Two specs that apply to the same creative do not interact: each is judged on its own and
reported under its own name. The creative must satisfy all of them.

Custom specs never touch the platform profiles you tick in the desktop app, and never
replace the standard audit (`ad.size`, click handler, HTTPS, file types, weight). In
`package` that audit always runs first, and a creative that fails it is never judged against
a spec, because nothing was built to judge. In `check` a spec is judged on every size and file
and decides beside the platforms you name: a spec that fails fails the run, whatever the
platforms say.

---

## Forward compatibility

A spec is a file in a repo; the CLI that reads it will be upgraded on a different day.

- **Unknown fields warn and are skipped**, never fail. A spec written for a newer
  `schemaVersion` still enforces everything this build understands, and the warning
  names the field and the line.
- A spec whose `schemaVersion` is newer than this build also gets one line saying so,
  with what to do about it (upgrade).
- At the current version, an unknown field is almost always a typo, so the warning says
  that instead.

```
specs/northline.yaml:14 - "weight.maxFrameRate" is not a field this version knows
  (the file says schemaVersion 7); skipped - upgrade ad-preflight to enforce it
```

---

## Commands

```bash
# Write a commented starter, optionally from a platform profile
npx @ad-preflight/cli spec init
npx @ad-preflight/cli spec init --from google-ads --out .adpreflight/specs/northline.yaml

# What would be enforced here, rule by rule
npx @ad-preflight/cli spec list ./campaigns/autumn

# Check a spec file on its own (exit 2 if it cannot be used)
npx @ad-preflight/cli spec validate .adpreflight/specs/*.yaml
npx @ad-preflight/cli spec validate northline.yaml --json
```

### Exit codes

| Code | Means |
|---|---|
| `0` | The creative meets every spec that applies |
| `1` | It does not - the failing rules are in `issues` |
| `2` | A **spec file** could not be used, this machine has no Pro or Team licence for it, or an argument was wrong. Nothing was judged |

The difference between 1 and 2 is the point: a broken spec file read as a failing
creative sends somebody looking for a bug in their banner. `2` always means "fix the
spec", and the message names the file, the line and what was expected:

```
specs/northline.yaml:11 - weight.maxZipBytes: expected a size such as 100KB,
  1.5MB or a number of bytes, got "100 kilobytes"
```

### A creative that fails a spec keeps no ZIP

A size that does not meet a spec has its archive removed, and the run says so. The one
thing worse than a rejected creative is an uploadable ZIP sitting next to a red build.
In a campaign, only the failing sizes are dropped; the rest package as usual and are
listed in `packagesSkipped`, exactly as a size dropped by the standard audit is.

### In `--json`

Each spec's verdict on each size travels with the result, under `specs`:

```json
{
  "success": false,
  "status": "fail",
  "issues": ["Northline Media - display 2026 - Click mechanism: missing a clickTag written as a plain URL in index.html"],
  "specs": [
    {
      "id": "spec:northline-media-display-2026",
      "name": "Northline Media - display 2026",
      "file": "examples/specs/publisher-tight.yaml",
      "extends": "google-ads",
      "size": "300x250",
      "folder": "/abs/path/to/300x250",
      "status": "fail",
      "checks": [
        { "rule": "spec:northline-media-display-2026:click.require", "label": "Click mechanism", "status": "fail", "detail": "missing a clickTag written as a plain URL in index.html" }
      ]
    }
  ]
}
```

`checks` is the same shape the platform profiles report, so anything that renders one
renders the other. Rule ids are stable: `spec:<slug>:<field>` for a spec's own rules,
and the profile's own id for an inherited one.

---

## Worked example: an emailed spec sheet

The email:

> Hi - our HTML5 display spec, attached. Short version: 100 KB max per creative, no
> animated GIF, we take 300x250, 728x90 and 320x50, and the clickTag must be declared in
> index.html as a plain URL so our ad server can swap it. Otherwise we follow Google's
> display requirements. - Priya, Northline Media

Line by line, that is:

| The email says | The field |
|---|---|
| "we follow Google's display requirements" | `extends: google-ads` |
| "100 KB max per creative" | `weight.maxZipBytes: 100KB` |
| "no animated GIF" | `files.forbiddenExtensions: [gif]` |
| "we take 300x250, 728x90 and 320x50" | `dimensions.requireAdSize: true` and `dimensions.allowed` |
| "clickTag ... declared in index.html as a plain URL" | `click.require: [clickTagLiteralInEntry]` |
| "swap it" (one click-out) | `click.maxExits: 1` |
| the email itself | `source`, `verifiedOn` |

Which is [`examples/specs/publisher-tight.yaml`](../examples/specs/publisher-tight.yaml):

```yaml
schemaVersion: 1
name: "Northline Media - display 2026"
source: "https://northline.example/advertise/html5-spec.pdf"
verifiedOn: 2026-11-03

extends: google-ads

weight:
  maxZipBytes: 100KB

files:
  forbiddenExtensions: [gif]

dimensions:
  requireAdSize: true
  allowed: [300x250, 728x90, 320x50]

click:
  require: [clickTagLiteralInEntry]
  maxExits: 1
```

Save it as `.adpreflight/specs/northline.yaml`, commit it, and:

```bash
npx @ad-preflight/cli package ./300x250
```

```
✗ Northline Media - display 2026 - does not meet this spec:
    External resources: loads from hosts Google Ads doesn't allow: https://example.com/image.png
    Click mechanism: missing a clickTag written as a plain URL in index.html
    spec: .adpreflight/specs/northline.yaml
Removed 300x250-standard.zip - it does not meet the spec, so it must not be uploaded.
```

The first finding is Google's own rule, inherited through `extends` - the standard audit
has nothing to say about where a creative loads its images from, and Google Ads rejects
that one. The second is Northline's. In a campaign folder each failing size is reported
under its own name, and only those sizes lose their ZIP.

Next quarter Priya sends 120 KB instead. One line changes, in a pull request, with the
date next to it - and nobody has to remember.

The second example, [`examples/specs/house-qa.yaml`](../examples/specs/house-qa.yaml), is
the other shape these files take: an agency's own baseline, platform-agnostic, with the
rules that embarrass you in front of a client (working files in the ZIP, a 4 MB hero
image, a landing page hard-coded in the JS) and `severity: warn` on the one nobody should
be stopped by at 6pm.

---

## In CI

Specs in `.adpreflight/specs/` need no flag: the same command enforces them.

```yaml
- run: npx -y @ad-preflight/cli spec validate .adpreflight/specs/*.yaml
- run: npx -y @ad-preflight/cli check ./ad --platforms google-ads --json
```

The first line fails the build (exit 2) when a spec file itself is wrong - a typo in a
limit is worth catching in the pull request that introduces it, not in the run that
quietly stops enforcing it. The second fails (exit 1) when a creative does not meet the
spec, or Google Ads would refuse it; `package` instead of `check` enforces the spec the same
way and keeps the ZIPs of the sizes that meet it. The runner needs a Pro or Team licence
activated on it, as for `--deep`; without one, the run exits 2. See the
[CI/CD guide](CI-CD.md) for the rest of the pipeline.

---

## In the desktop app

Custom specs are part of **Pro and Team** in the app (a trial counts while it runs). A
free install checks against the built-in platform profiles as it always has.

You do not write YAML there unless you want to. **Your specs** on the start screen has
**New spec…**, which asks for the things a spec sheet actually states - a name, what to
start from, the weight limit, the sizes, the file types you will not take, how the click
has to be built - and writes the file for you. Its **Video files** section holds the
sheet's second page: containers and codecs, aspect ratios, the shortest and longest
running time, the heaviest file, the frame rate, the bitrate floor and ceiling, and a
loudness target.

**Start with** offers a few starting sheets - a publisher's display sheet, a studio QA
baseline, a video delivery sheet, a video sheet with a loudness target. Each fills the
form with the shape of that kind of sheet. They are shapes, not any publisher's actual
rules: the numbers are placeholders to replace with the ones you were sent.

From then on a spec behaves exactly like a platform:

- it is a chip under **Check against** when it has banner rules, and under **Video &
  images** when it has video rules - ticked and unticked per machine;
- it gets its own stamp in the verdict box, so a creative that misses the publisher's
  limit reads GROUNDED next to Google Ads and DV360, and a video that misses it reads
  GROUNDED next to Meta and TikTok;
- each finding is labelled with the spec's name, beside the platform findings.

What it writes is an ordinary spec file in `~/.ad-preflight/specs/`, the same format
this page documents. Open it, commit it, send it to whoever wrote the sheet. Nothing
about it is app-private, and nothing is uploaded: the creative and the spec are both
read on your own machine.

### One spec on several machines

A spec is a file, so sharing one is sending it. **Open the folder** shows where the files
are; whoever receives one uses **Import a spec file…**, which reads it with the same
loader as the CLI and adds it to their own. A mistake in the file is reported with the
line it is on. A spec already saved under the same name is not replaced until you say
so. There is no account and no sync: when the sheet changes, send the file again.

Need a rule the format does not have yet - a caption file, a safe area, something a
client asks for by name? The editor has **Ask us for it**, which opens a mail to
support with the spec you are writing already filled in.

---

## For agents

The MCP tool takes the same files, so an agent in an editor judges a creative against
the repo's own rules rather than a generic idea of what a banner should be:

```jsonc
{
  "name": "validate_ad_creative",
  "arguments": {
    "folderPath": "/abs/path/to/ad",
    "type": "standard",
    "specs": ["/abs/path/to/northline.yaml"]   // optional; .adpreflight/specs always applies
  }
}
```

A creative that fails a spec comes back as a normal result with `success: false` and the
findings in `issues`. A spec file that cannot be read comes back as a tool error, with
nothing said about the creative - the same distinction as exit 1 versus exit 2.

---

## Running the tests

```bash
npm run test:specs
```
