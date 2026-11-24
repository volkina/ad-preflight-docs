# Changelog

What changed in each release of `@ad-preflight/cli`. The CLI guide is [docs/CLI.md](docs/CLI.md).

## 3.0.0

The CLI now checks what the desktop app checks: HTML5 banners against five banner platforms,
and video and stills against nine video and image platforms, by the same rules. A major
version because `--fix` behaves differently, and pipelines that install `latest` will pick it
up on their next run.

### Changed - read before upgrading

- **`--fix` no longer invents a clickTag.** 2.x gave a creative with no click handler a
  clickTag pointing at `about:blank`, and the size passed. 3.0.0 adds one only with
  `--click-url <url>`; without it, a missing click handler is reported and the size fails.
  The MCP tool takes the same URL as `clickUrl`.
- **An `ad.size` that cannot be worked out from the markup fails** for the `standard` and
  `app` types (Google Ads and CM360 reject it), and warns for `amp`.
- **A pipeline that runs the CLI without a version gets 3.0.0 on its next run**, the
  `--fix` change above included. The examples in the 2.x CI/CD guide run
  `npx -y @ad-preflight/cli` with no version, and the CI templates default to `latest`
  (the GitHub Action's `version`, the GitLab template's `AD_PREFLIGHT_VERSION`). Pin
  `@ad-preflight/cli@2.0.2` to stay on 2.x.
- **The CI templates' `check` path needs 3.0.0.** The GitHub Action refuses `command: check`
  with a `version` older than 3.0.0; the GitLab `.ad-preflight-check` job and the
  `ad-preflight-check` pre-commit hook run the 3.x line.
- **Copies of `AGENTS.md` and the Cursor rules that `init-rules` wrote into your repos are
  stale.** They say there is no `check` command and that `--fix` adds a clickTag on its own.
  `npx @ad-preflight/cli init-rules --force` rewrites them.

### New

- **`check`**: a banner, a campaign, a `.zip`, a video or image file, or a delivery folder
  holding banners with video or stills beside them, judged against the platforms you name.
  `--platforms` for banners (`google-ads`, `dv360`, `cm360`, `cm360-studio`, `gam`, or
  `all`), `--video-platforms` for video and stills (`meta`, `tiktok`, `youtube`, `linkedin`,
  `pinterest`, `snapchat`, `dv360`, `cm360`, `gam`, or `all`). What you name must pass; with
  nothing named, the standard checks decide. It writes nothing in the project. `--json` gives
  one object with the standard audit and each platform's answer, side by side.
- **Video and stills**: read from the file's own header, with nothing spawned. `--measure`
  runs the ffprobe and ffmpeg installed on the machine for loudness, silence, a bitrate the
  file does not declare, and the audio level of a video inside a banner. A rule that needs
  them and was not measured fails the run unless you pass `--allow-unmeasured`.
- **`platforms`**: every platform id, the pages its rules come from, and the custom specs that
  apply here.
- **`doctor`**: what this machine has for `check` and `package` - ffprobe and ffmpeg (with the
  line that installs them), the Deep Audit engine, the licence, the specs. Read on the
  machine; no server is called.
- **`tag`**: an ad tag checked as text - markup, HTTPS, macros and leftover placeholders, the
  declared size, click tracking, synchronous loading. It fetches nothing and runs nothing.
- **`package --platforms`**: a size that does not clear the platforms named keeps no ZIP.
- **Custom specs** (`--spec`, `.adpreflight/specs`, and the `spec init|list|validate`
  command): a publisher's or client's own rules as a YAML or JSON file, enforced beside the
  platforms, on banners and on video. Custom specs are part of Pro and Team, as in the
  desktop app: a run that would apply one needs a Pro or Team licence on the machine, and
  exits `2` without one.
- **A `.zip` as input** to `package`, `check` and the MCP tool, as it was sent to you.
- **The page margin is checked.** A creative that does not reset `html, body { margin: 0 }`
  sits 8px off in its slot and is clipped: a warning, and `--fix` adds the reset.
- **`package --report-html`**: a free, self-contained HTML compliance report next to the ZIP.
- **`package --sarif` and `--junit`** reports, and **`package --watch`**.
- **CI templates**: a GitHub Action, a GitLab CI template and pre-commit hooks (see
  [docs/CI-CD.md](docs/CI-CD.md)).

### MCP server

- `validate_ad_creative` takes a `.zip`, `clickUrl` and `specs`. It is still `package`'s
  standard audit, and its description now says so: it is not a per-platform verdict, which is
  `check` in the CLI.
- Its hints now say what it does: it writes ZIPs, and with `fix` rewrites the creative and
  replaces its own backup on a second run (`readOnlyHint: false`, `destructiveHint: true`,
  `idempotentHint: false`, `openWorldHint: false`). 2.x said it was not destructive and was
  idempotent.
- Custom specs need a Pro or Team licence here too. Without one, a call that would apply a
  spec is a tool error with the CLI's own sentence, and nothing is packaged or fixed.

### Fixed

- A campaign inside a wrapper folder (`Wrapper/campaign/300x250/...`) was read as one
  creative and failed; each size is now found and packaged on its own.
- Two sizes whose `index.html` sit in subfolders of the same name (`300x250/build/`,
  `728x90/build/`) wrote the same archive, so one overwrote the other; each size now gets
  its own, named after the size.
- An inline SVG's `xmlns="http://www.w3.org/2000/svg"` failed the creative as an insecure
  `http://` link. It is a namespace, not a load, and is no longer counted.
- Sizes and files are read in one order on every system, so Linux and macOS give the answers
  Windows gives.

Platforms and video are free, with no licence and no run counter. The Deep Audit (`--deep`)
is the paid add-on, as before.
