# GitHub Action

**The Action is not available yet.** The repository it runs from, `volkina/ad-preflight-action`, has not been published, so `uses: volkina/ad-preflight-action@v1` does not work. The same checks run today with a plain workflow step that calls the CLI, as below.

**See also:** [CI/CD guide](CI-CD.md) for the CLI flags behind it (`--sarif`, `--junit`, exit codes) · [CLI guide](CLI.md)

---

## What works today: the CLI in a workflow step

```yaml
# .github/workflows/ads.yml
name: Ads
on:
  pull_request:
    paths: ['banners/**']

jobs:
  preflight:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write        # to upload the SARIF
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 22

      # Every size must clear the platforms named. Exit code 1 fails the job.
      - run: npx -y @ad-preflight/cli@3 check banners --platforms google-ads,dv360

      # The upload-ready ZIPs, with a SARIF and a JUnit report. Exit code 1 fails the job.
      - run: npx -y @ad-preflight/cli@3 package banners --json --sarif ad-preflight.sarif --junit ad-preflight-junit.xml > result.json

      # package exits 0 when a campaign dropped a size (status "partial"): fail on that too.
      - run: test "$(jq -r .status result.json)" = pass

      # Findings as code-scanning alerts. Fork PRs get a read-only token, so skip the upload there.
      - uses: github/codeql-action/upload-sarif@v4
        if: always() && github.event.pull_request.head.repo.full_name == github.repository
        with:
          sarif_file: ad-preflight.sarif
          category: ad-preflight
```

The creative is checked on the runner; nothing is uploaded except the SARIF file, to your own repository's code scanning. `check` exits `1` when a platform you named fails a size or a file, and `package` exits `1` when the creative fails the standard checks; `2` is a command that cannot run (an unknown platform id, for example). `@3` keeps the job on the 3.x line. For the JSON, the exit codes and the report formats, see the [CI/CD guide](CI-CD.md).

---

## The Action (not available yet)

The rest of this page is the Action's reference. None of it works until `volkina/ad-preflight-action` is published.

The Action is a thin wrapper over the CLI's machine mode: it runs `npx @ad-preflight/cli package <path> --json --sarif ...` (or, with `command: check`, `npx @ad-preflight/cli check <path> --json ...`) and turns the result into the job's outcome. It checks nothing itself, so a verdict here is the verdict you get in a terminal with the same command.

---

## Use it

```yaml
# .github/workflows/ads.yml
name: Ads
on:
  pull_request:
    paths: ['banners/**']

jobs:
  preflight:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: volkina/ad-preflight-action@v1
        with:
          path: banners/300x250
```

A failing creative fails the job and puts an `::error` annotation on the line that needs attention (`banners/300x250/index.html:3`). Warnings are annotated too, and the job page gets a summary table.

## A multi-size campaign

Point `path` at the folder that holds one sub-folder per size. Each size is validated and packaged on its own; a size that fails is reported against its own file and left out of the packages.

```
banners/
  300x250/index.html
  728x90/index.html
  160x600/index.html
```

```yaml
jobs:
  preflight:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write        # to upload the SARIF
    steps:
      - uses: actions/checkout@v7

      - id: preflight
        uses: volkina/ad-preflight-action@v1
        with:
          path: banners
          junit: ad-preflight-junit.xml

      # Findings as code-scanning alerts (Security > Code scanning) and PR annotations.
      # Fork PRs get a read-only token, so skip the upload there; the annotations still appear.
      - uses: github/codeql-action/upload-sarif@v4
        if: always() && github.event.pull_request.head.repo.full_name == github.repository
        with:
          sarif_file: ${{ steps.preflight.outputs.sarif-file }}
          category: ad-preflight

      # The upload-ready ZIPs, one per size that passed.
      - uses: actions/upload-artifact@v7
        if: steps.preflight.outputs.passed == 'true'
        with:
          name: ad-packages
          path: banners/**/*-standard.zip

      # A per-size test report (any JUnit reader works).
      - uses: mikepenz/action-junit-report@v6
        if: always()
        with:
          report_paths: ad-preflight-junit.xml
```

By default the job also fails when a campaign dropped a size, although the CLI itself exits 0 in that case as long as one size packaged. `status` is then `partial`.

Code scanning in a private repository needs GitHub Code Security; in a public repository it is free. Without it, the annotations, the summary and the failing job still work.

## Check against the platforms (`command: check`)

`package` decides on the standard checks; `check` decides on the platforms you name, for banners and for video and stills, and writes nothing into the checkout. The two can disagree about the same banner (see the [CLI guide](CLI.md#two-commands-two-verdicts)), so pick the one whose question the job answers.

```yaml
      - uses: volkina/ad-preflight-action@v1
        with:
          command: check
          path: delivery                     # banners, video and stills, side by side
          platforms: google-ads,dv360        # the banner platforms that must pass
          video-platforms: meta,youtube      # the video and image platforms that must pass
```

Every rule of a platform you named that failed or warned becomes an annotation on the size's `index.html` or on the video or image file, with the fix; the job summary lists them under the verdict. With nothing named, the standard checks decide for banners and annotate what failed. `check` fails the job when one size or file fails: there is no `partial`. It writes no SARIF or JUnit file and builds no ZIP, so `sarif-file`, `junit-file` and `packages` stay empty.

A video with sound named on Meta, DV360, GAM, TikTok, Snapchat or CM360 has a rule about the sound that only ffmpeg can measure: set `measure: true` and install ffmpeg on the runner first (`sudo apt-get install -y ffmpeg`), or set `allow-unmeasured: true`. Otherwise that rule fails the job as not measured.

`command: check`, and `platforms` with `package`, need `@ad-preflight/cli` 3.0.0 or newer. A `version` pinned below that is refused before anything runs, and a CLI that turns out to be older than 3.0.0 is reported as a setup error, never as a failed creative.

## Inputs

| Input | Default | |
|---|---|---|
| `command` | `package` | `package`: validate and build the upload-ready ZIPs, with SARIF and JUnit. `check`: judge banners, video and stills against the platforms named, writing nothing (CLI 3.0.0 or newer). |
| `path` | `.` | Folder of the creative, or of a campaign. A `.zip` works too. With `command: check`, also a video or image file, or a folder of them. Relative to the repository root. |
| `platforms` | | Banner platforms that must pass: `google-ads`, `dv360`, `cm360`, `cm360-studio`, `gam`, or `all`. With `package`, a size that does not clear them gets no ZIP (CLI 3.0.0 or newer). |
| `video-platforms` | | `command: check` only. `meta`, `tiktok`, `youtube`, `linkedin`, `pinterest`, `snapchat`, `dv360`, `cm360`, `gam`, or `all`. |
| `measure` | `false` | `command: check` only. Measure the sound with the runner's ffprobe and ffmpeg (install them first). |
| `allow-unmeasured` | `false` | `command: check` only. A rule that could not be measured no longer fails the job. |
| `type` | `standard` | `standard` (150 KB limit), `amp` (600 KB) or `app` (5 MB). |
| `fix` | `false` | Auto-fix `https`, `ad.size` and the page margin. Rewrites the files on the runner, and leaves `<folder>_original.zip` beside them. |
| `click-url` | | With `fix`: where clicks go, for a creative with no click handler. Without it a missing clickTag stays a failure. |
| `strict-dimensions` | `false` | Fail, instead of warn, on a non-IAB `ad.size`. |
| `sarif` | `ad-preflight.sarif` | `command: package`. Where to write the SARIF report. Empty: keep no file (annotations still appear). |
| `junit` | | `command: package`. Where to write a JUnit XML report. Empty: none. |
| `fail-on` | `error` | See below. |
| `version` | `latest` | Version of `@ad-preflight/cli` to run. Pin it for reproducible builds. `command: check` and `platforms` need 3.0.0 or newer. |

## Outputs

| Output | |
|---|---|
| `passed` | `true` when every size passed (and, with `fail-on: warning`, nothing warned). |
| `status` | `pass`, `partial` (a size was dropped; `package` only), `fail`, or `error` (the run itself failed). |
| `findings`, `errors`, `warnings` | Counts. A repair made by `fix` is a notice, not a finding. |
| `sarif-file`, `junit-file` | Paths of the reports, when written. |
| `packages` | JSON array of the ZIPs that were built. |

## What fails the job

| `fail-on` | The job fails when |
|---|---|
| `error` (default) | a creative fails validation, or a campaign dropped a size; with `command: check`, the run fails |
| `warning` | as above, or anything warned (page margin, a non-IAB size, a package over the limit); with `command: check`, a warning from a platform or spec you named (`--fail-on-warn`) |
| `never` | never because of a finding: it reports and carries on |

Whatever `fail-on` says, the job fails when the run itself could not happen: a folder that does not exist, an argument the CLI refuses (exit code 2), a CLI that cannot start. `never` means "do not block on findings", not "ignore a typo in the path".

How the CLI's exit codes map: **0** and `status: pass` is a pass; **0** with `status: partial` is a failure under `error` and `warning`; **1** is a failed creative (or a failed run); **2** is a setup error, such as an unknown platform id.

## Auto-fix in CI

```yaml
- uses: volkina/ad-preflight-action@v1
  with:
    path: banners
    fix: true
    click-url: https://brand.example/landing
```

`fix` rewrites the checkout on the runner (and writes `<folder>_original.zip`) - it does not commit anything. Its repairs show as notices, "Auto-fixed: ...", because the source in version control still needs the change. Use it to produce the upload-ready ZIP from a source that is not quite right; fix the source to make the warnings go away.

## Other CI systems

- **GitLab CI:** the ready GitLab template and the pre-commit hooks are published from the same repository as the Action, so they are not available yet either. Today, run the CLI in a job: see [GitLab CI](CI-CD.md#gitlab-ci) in the CI/CD guide, and publish `--junit` output with `artifacts: reports: junit:`.
- **Anything else:** `npx @ad-preflight/cli package ./ad --sarif ad.sarif --junit ad.xml`, or `npx @ad-preflight/cli check ./ad --platforms all`, see the [CI/CD guide](CI-CD.md).
- **Before the commit:** a git hook can run `npx -y @ad-preflight/cli@3 check <folder> --platforms <ids>`; a failing size exits `1` and stops the commit.

---

## For maintainers: publishing the Action

The Action's files are in `ci/github-action/` of the private repository. GitHub Marketplace needs a **public** repository with `action.yml` at its root and only the files the action needs, so it gets a repository of its own. (`volkina/ad-preflight-docs` is public, but its root belongs to the docs, and a Marketplace listing shows the repository's README.)

The CLI must be released first: the Action calls `--sarif`, `--junit`, `check` and `--platforms`, which 2.x does not have, and `version` defaults to `latest`.

1. **Publish the CLI** 3.0.0 or newer, the first with `check` and `package --platforms` (`npm publish` from the private repo; the version bump is a decision for the release).
2. **Publish the docs** `docs/CI-CD.md` and `docs/GITHUB-ACTION.md` on ad-preflight.com. The SARIF rules link to `https://ad-preflight.com/docs/ci-cd#<rule-id>` and the Action README links to `/docs/github-action`; those pages must exist before the listing does.
3. **Create the repository** `volkina/ad-preflight-action` on GitHub: public, no template, no README (the first commit brings it).
4. **Copy the files** into its root:

   | From (private repo) | To (action repo) |
   |---|---|
   | `ci/github-action/action.yml`, `run.mjs` | `action.yml`, `run.mjs` |
   | `ci/github-action/README.md` | `README.md` (this is the Marketplace page) |
   | `ci/pre-commit/.pre-commit-hooks.yaml` | `.pre-commit-hooks.yaml` |
   | `ci/pre-commit/README.md` | `docs/pre-commit.md` (link it from `README.md`) |
   | `ci/gitlab/ad-preflight.gitlab-ci.yml` | `gitlab/ad-preflight.gitlab-ci.yml` |

   Add a `LICENSE` file: the wrapper only shells out to the CLI, so a permissive licence is natural, but that is your call; the CLI keeps its own.
5. **Check the listing name.** The `name` in `action.yml` ("Ad Preflight: HTML5 ad validation") must be unique on Marketplace, must not equal a user or organisation name, and must not be a Marketplace category. Rename it in `action.yml` if GitHub rejects it in step 8.
6. **Commit and tag:**

   ```bash
   git add -A && git commit -m "ad-preflight action v1.0.0"
   git tag -a v1.0.0 -m "v1.0.0"
   git tag -f v1 v1.0.0              # the moving major tag users reference: @v1
   git push origin main v1.0.0
   git push -f origin v1             # move v1 on every compatible release
   ```
7. **Smoke-test it from another repository:** a workflow with `uses: volkina/ad-preflight-action@v1` on a small creative, once with a passing one and once with a failing one. Check the annotation lands on the right line and the SARIF shows under Security > Code scanning.
8. **Publish to Marketplace:** open `action.yml` on GitHub, click **Draft a release** in the banner, tick **Publish this Action to the GitHub Marketplace** (accept the GitHub Marketplace Developer Agreement first if the box is disabled; for an organisation, an owner has to), pick a primary category (for example *Code quality* or *Continuous integration*), choose the tag `v1.0.0`, give the release a title, and publish (two-factor authentication is required).
9. **Afterwards:** in each later release move `v1` to the new tag; keep `action.yml` and the CLI's `--sarif`/`--junit` contract compatible within `v1`.

Before each release, check that the actions referenced in `action.yml` and in the examples are still on current majors (`actions/setup-node`, `actions/checkout`, `actions/upload-artifact`, `github/codeql-action/upload-sarif`).
