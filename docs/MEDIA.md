# Video and image preflight

The media engine judges a **media file** - an MP4, MOV, WebM, GIF, PNG, JPEG or WebP -
against the platforms that publish file specs. It is the same shape as the HTML5 display
path: gather the facts once, then let each platform judge them by its own published rules.

**Where it runs.** In the desktop app, through the module boundary in `src/lib.ts`, and in
the CLI, as `ad-preflight check` (free, like every platform check):

```bash
npx @ad-preflight/cli check ./spot.mp4 --video-platforms meta,youtube
npx @ad-preflight/cli check ./exports --video-platforms all --json
npx @ad-preflight/cli check ./delivery --platforms gam --video-platforms tiktok   # banners and video together
```

Both run the same engine and the same nine profiles, and say the same thing about every rule;
the [CLI guide](CLI.md#check-command) has the flags. The MCP server has no tool for it.

**The creative is never uploaded.** `ffprobe` and `ffmpeg` are the user's own local
installs, run on the file where it sits; no media file is sent anywhere, and there is no
cloud mode to opt into. `check` sends nothing at all. (That is a statement about the
creative, not a claim that the product needs no network - licence activation and the trial
do, and the desktop app's tag check loads the tag live.)

## Not supported, on purpose

**VAST, VPAID and CTV tags are out of scope.** This checks the file you are about to
upload, not the tag an ad server wraps it in. If you need VAST validation, use your ad
server's own tester. Everything below is about bytes on disk.

## Calling it

`src/lib.ts` is the module boundary - side-effect free, never importing the CLI - and the
desktop app imports it by path from inside this repo (`desktop/main.mjs` does exactly that
for `startUiServer`). It is deliberately not a public npm entry point: `files` excludes
`dist/src/lib.js`, so nothing that installs the CLI can reach this.

```ts
import { checkMediaPath } from '../src/lib.js';

const outcome = await checkMediaPath('/path/to/asset-or-folder', {
    platforms: ['meta', 'tiktok'],   // omit for all nine
    safeZones: false,                // true writes a local overlay sheet (needs ffmpeg)
    loudness: true,                  // EBU R128 via ffmpeg, when there is one
});

outcome.json;      // the whole run as plain JSON, ready to cross to a page
outcome.failed;    // true when a file breaks a platform's published rule
outcome.summary;   // the same run as text, for a log or a copy button
```

It returns a result or throws `MediaInputError` for a bad path, an unknown platform id or
a folder with no media in it. It never prints and never exits - the surface owns both,
which is the contract `src/lib.ts` keeps.

The parts are exported too, for a caller that does not want the folder walk:
`collectMediaFacts`, `judgeMedia`, `MEDIA_PLATFORMS`, `mediaVerdictFor`, `safeZoneReport`,
`findMediaTools`, `mediaRunJson`.

## Which files are picked up

A folder is walked for **delivered** assets, and the boundary is an `index.html`: a folder
holding one is a creative bundle, so the images and video inside it are that banner's own
artwork. They are judged with the banner - its weight, its file types, and the bundled
video rules each platform publishes - and never as social assets, because a background
plate is not an Instagram still. Media sitting *beside* a bundle, or anywhere in a folder
with no `index.html`, is a delivered asset and is judged as one.

Position decides it, not what the markup references: a stray `unused-logo.png` inside a
bundle is still the banner's business, and the weight rules already cover it. What the ad
actually loads only changes the wording of a detail.

A bundled video in an **AMP or app creative** passes the validator without a verdict. That
is deliberate: no profile has a published rule for it, and the standard here is that a rule
needs a source. It is recorded as a fact like any other and judged by nobody.

### The video a banner plays

Skipping a bundled video here left it measured by nothing at all, although the platforms do
publish rules about it. DV360's [Guidelines for in-banner
video](https://support.google.com/displayvideo/answer/6006843) (read 2026-11-11) state what
the video itself must be, and every figure is a fact readable from the file's own header -
no ffprobe, no spawn:

| | |
|---|---|
| Play time | 4 minutes or less |
| Dimensions | within 4096 × 4096 |
| Frame rate | 14 fps minimum, 30 recommended |
| Total load with the video | 2.2 MB, of which 40 KB initial (stated for impressions served through Ad Manager) |

So the display path reads each bundled video (`bundledMedia.measured` in `CreativeFacts`)
and the DV360 profile judges those four. Where a fact could not be read, there is no row -
a pass would be a claim.

Two rules from the same page are deliberately absent. The audio ceiling (-12 dB) needs a
meter, and the display path has no "could not be measured" status, so it emits nothing
rather than a pass; the media engine measures loudness where it is asked to. And
`playsinline`, the replay button and the click-to-play interaction are rules about the
markup and the runtime, which is the Deep audit's half.

Ad Manager publishes nothing comparable: its HTML5 video page is about IMA SDK players on
the publisher's side, not about an asset inside a display creative. No source, no rule.

## What is checked, per platform

| Platform | Artefacts | Checked |
|---|---|---|
| **Meta** (Facebook Feed, Instagram Feed, Instagram Reels) | video, still | container, H.264/AAC, audio bitrate, ratio and placement fit, minimum width (500 px past 30 s on Reels), duration, 4 GB, edit lists, still weight and colour |
| **TikTok** (In-Feed) | video | container, ratio, minimum resolution per ratio, 500 MB, duration, bitrate, audio presence |
| **YouTube** (in-feed, Shorts) | video | container, recommended MP4/H.264 High/AAC-LC 48 kHz, fast start, edit lists, ratio, ad-format length, Shorts duration and 1080p ceiling |
| **LinkedIn** | video | MP4 only, H.264/VP8, ProRes refusal, audio format, 75 KB–500 MB, 3 s–30 min, ratio range with 5% tolerance, per-ratio pixel bounds, frame rate |
| **Pinterest** | video, still | container, H.264/H.265, 2 GB, 4 s–15 min, ratio range, recommended ratio, still weight (20/32 MB), **colour profile** |
| **Snapchat** | video, still | container, 9:16, published resolution, 3–180 s (see the gaps below) |
| **DV360** | video file | file types, required ratios, 50-character ASCII file name, 1 GB source, plus the published recommendations as warnings |
| **CM360** | video file | same spec list, 1 GB limit, loudness against −24 LKFS, duration rounding |
| **Google Ad Manager** | video file | container, 1.9 GB, 20 min, the 0.3 s floor, loudness, video-only containers |

Every rule carries the URL it came from and the date that page was read, on the profile's
`sources[]`. The JSON carries every rule id, its status and its detail.

## The verdict for one file

**In the CLI, `check` decides by its own rule: what you name must pass.** Every platform named
with `--video-platforms` must clear every file it has rules for; one that fails a file fails the
run, and a file that none of the named platforms has rules for (TikTok on a still) fails it too.
With nothing named, a file passes when it can be read as what it claims to be, and the nine
platforms are shown for information. A file that cannot be (a text file renamed `.mp4`, a file
cut short, a JPEG named `.mp4`) fails whatever is named. A CI job has no one reading a board,
so the exit code has to be the whole answer: see the [CLI guide](CLI.md#what-decides-what-you-name-must-pass).

The desktop app shows every platform side by side and leaves the call to the person reading
it. Its rule is the one the display engine applies, in `src/platforms/index.ts`. Of the
platforms that judged the file at all:

| | |
|---|---|
| breaks all of them | **fail** - nothing asked for will take it, so re-export it |
| breaks some of them | **warn** - named on both sides: ready for these, breaks those |
| only warnings | **warn** |
| none of them judged it | **warn** - nothing cleared it |
| clears all of them | **pass** |

It used to fail a file on one platform's failure, arguing that a video breaking a published
file spec has to be re-exported. That holds only when the platform is one the creative is
going to, and every surface ticks all nine by default - so a correct 1280×720 YouTube
bumper came back `FAIL … do not upload` because Snapchat publishes 9:16. Nobody re-exports
a YouTube master to suit Snapchat. The same file now reads `ready for youtube, linkedin -
breaks snapchat`, and `failing` still names every platform it breaks.

In the app, a check that could not run never fails a file. Which of the three reasons it
is - the machine, the file, or a spec we never found - is on the check as `blocker`, and each
gets its own line, because only the first has a fix anyone can act on. In `check`, a rule of a
platform you named that could not be measured fails the run unless you pass
`--allow-unmeasured`: what nobody measured has not been cleared.

## A file that is not all there

A stopped upload, an interrupted export, a copy that died half way: the file on disk is
shorter than its own container says it is. Every platform above fails such a file -
`<platform>.<kind>.complete-file`, naming the missing bytes where the container declares a
total - and that rule carries no source, like the extension check beside it and like the
spoofed-file check on the display path. It is a statement about the bytes, not about
anybody's policy, and the only useful instruction for such a file is to fetch it again.

Two things follow from it, and they are most of the reason it exists:

- **Nothing is reported as absent from a file whose header was cut off.** An audio track
  missing from a half-read `moov` is not a silent export, so `audio.present` is `null` and
  the audio rules come back as checks that could not run. ffprobe is no help here: it reads
  a cut-off `moov` without a word and lists the half-written audio trak as a data stream, so
  the gate is the box table whichever reader ran.
- **The whole-file bitrate is withheld.** It is bytes-on-disk over the declared duration, so
  it comes out low in proportion to what is missing - 18% low on the test fixture, which is
  enough to fail TikTok's published 516 kbps floor on bytes that were never missing from the
  export. The stream's own bitrate is kept: that one is written in the container and does
  not move when the tail is cut.

A GIF is judged the same way, by the trailer byte every whole one ends with. It declares no
total length anywhere, so the finding says the file ends mid-stream instead of inventing a
number of bytes.

Completeness has **three** answers, not two, and the third is the one worth stating:

| `truncated` | `completenessChecked` | Means |
|---|---|---|
| `false` | `true` | read as whole - the only state that licenses a figure derived from the file's size |
| `true` | `true` | short of its own declaration, by `missingBytes` where one is stated |
| `null` | `true` | examined and unsettled: a box table this reader could not finish, or a GIF past its read cap |
| `null` | `false` | never examined - WebM, a still. No finding, and nothing withheld |

The unsettled row says so in the file's warnings and withholds the size-over-duration
bitrate, because that figure would rest on the part of the table the reader could not read.
It is not a finding against the creative - there is no `complete-file` row for it - and it
is not the machine's fault either, so it carries no install line.

## What needs ffmpeg

The engine has two readers. In the desktop app, `ffprobe` is used when the machine has one;
without it, a header/atom reader built into the engine reads the file directly. The CLI's
`check` reads every file from its header and spawns nothing unless you pass `--measure`,
which asks for the machine's ffprobe and ffmpeg (exit `2` without both), so that a CI runner
with ffmpeg and one without give the same answer.

That matters for sound. Meta, DV360, Google Ad Manager, TikTok, Snapchat and CM360 have a
rule about a video's audio that only ffmpeg can measure. Named in `check` on a video with an
audio track, that rule is "not measured" without `--measure`, and the run fails on it: run with
`--measure`, or with `--allow-unmeasured` to accept it. `ad-preflight doctor` says whether this
machine has ffprobe and ffmpeg, and how to install them.

| Fact | Without ffmpeg | With ffmpeg |
|---|---|---|
| Container, dimensions, aspect ratio | yes (magic bytes) | yes |
| Duration, frame count, frame rate | MP4/MOV, GIF; WebM duration only | yes |
| Video codec, H.264 profile and level | yes (from `avcC`) | yes |
| Audio track, codec, channels, sample rate | MP4/MOV, WebM | yes |
| MP4 fast start and edit lists | yes (box order) | yes - read the same way |
| Whether the file is all there | yes (box table, GIF trailer) | yes - read the same way |
| ICC profile, CMYK, alpha, bit depth | yes (PNG/JPEG/WebP/GIF markers) | yes - read the same way |
| Video and audio **bitrate** | whole-file only | per stream |
| **Pixel format, colour space** | no | yes |
| **Integrated loudness and true peak** (EBU R128) | no | yes |
| Safe-zone **overlay sheet** | no | yes |

Anything in that "no" column comes back as a check that **could not run** - never as a
pass. The run lists them per file (`notMeasured`) and carries the install line for every
OS in `tools.installHints`, so a surface can show it without inventing a command:

```
winget install Gyan.FFmpeg     # Windows
scoop install ffmpeg           # Windows, scoop
brew install ffmpeg            # macOS
sudo apt install ffmpeg        # Debian/Ubuntu
```

A check that could not run says **which of two things stopped it**. `blocker: 'machine'` is
a missing ffmpeg, and the install lines above are the answer to it. `blocker: 'file'` means
the bytes that check needed are not in the file - a truncated upload, a header that stops
before the track list - and it is never answered with an install line: nothing a person
installs brings missing bytes back, and on a machine that already has ffmpeg "needs
ffprobe" is untrue as well as useless. The app and the text summary list the two apart.

The engine finds an install in this order: `AD_PREFLIGHT_FFPROBE` / `AD_PREFLIGHT_FFMPEG`
if set, then `PATH`, then the places those installers use. Nothing is downloaded and no
binary ships with the package. `AD_PREFLIGHT_NO_FFPROBE=1` forces the header-only path,
which is how the test suite runs on a machine without ffmpeg.

## Safe zones are a visual check

Vertical placements cover part of the frame with their own interface - captions, the action
rail, the CTA. The run reports, per placement, **what fraction of the frame can sit under
platform UI**, and `safeZones: true` writes a self-contained HTML contact sheet beside the
file with that overlay drawn over real frames.

What it does not do is tell you whether your text is obscured. Finding text in a frame and
judging whether it survives behind a caption is not something this engine claims to do, so
there is no pass or fail on it anywhere - the JSON says `"verdict": "visual-check-only"`,
and the sheet says so in a banner. Look at the frames and decide.

The geometry is marked by where it comes from:

| Placement | Reserved | Basis |
|---|---|---|
| Instagram / Facebook Reels | top 14%, bottom 35%, sides 6% | **published** by Meta |
| Instagram / Facebook Stories | same figures | our estimate - Meta's Stories article would not render |
| TikTok In-Feed | top 8%, bottom 27%, left 4%, right 17% | our estimate - TikTok ships templates, not numbers |
| YouTube Shorts | top 6%, bottom 25%, left 4%, right 12% | our estimate - Google shows a picture, not percentages |
| Snapchat | top 8%, bottom 17%, sides 5% | our estimate - Snapchat's spec articles do not render |

## Where the specs are thin

Rather than invent a limit, a rule we could not verify on the platform's own page ships as
a check that could not run, with `blocker: 'spec'` saying whose gap it is. It is reported,
it keeps that platform out of `ready`, and it never warns about the creative: these five
ship on every video there is, and as warnings they marked every correct file and put a
clean verdict out of reach. As of the dates recorded in the profiles:

- **Snapchat**: only the advertising-guides spec sheet renders (file types, 9:16, 720×1280,
  3–180 s). The Business Help articles that carry the maximum file size, the codec, the
  loudness target and the safe-zone pixels are JavaScript-only and return no text, so those
  four rules are gaps of ours, not limits.
- **Meta**: the Ads Guide pages for Stories and Facebook Reels return 404, and the
  Stories/Reels safe-zone help article returns a title only. Those placements are not
  judged, and the run says so on every Meta video.
- **TikTok**: the auction and reservation in-feed pages disagree - 516 kbps and up to 10
  minutes versus 2,500 kbps and 5–60 seconds, with sound required. The hard check uses the
  auction floor that every in-feed buy must clear; the stricter reservation figures are
  warnings that name the page.
- **DV360**: one page allows a 1 GB source, another says uploads are up to 10 MB. The 1 GB
  figure is applied and the conflict is reported.
- **LinkedIn**: the help page says "less than 30 FPS" while the specs page recommends 30 fps.
  A 30 fps master warns rather than fails. Both pages also write the audio limit as
  "less than 64KHz", which is reported as written.
- **Loudness**: only the Google stack publishes a target (−24 LKFS ± 2, which CM360 and Ad
  Manager normalise to). For Meta, TikTok, YouTube, LinkedIn, Pinterest and Snapchat the
  measurement is reported and no verdict is attached to it.

## Tests

```bash
npm run test:media       # none of these tests needs ffmpeg
npm run fixtures:media   # regenerate the fixtures (this one does need ffmpeg)
```

The fixtures are committed (46 KB for all twelve), so the suite passes on a machine and in a
CI job with no ffmpeg installed.
