# FolaAssets-BETA
<img width="640" alt="Fola Banner" src="https://github.com/Fola-Org/FolaMC/blob/main/assets/fola_pink_nobg.png?raw=true" />
The Beta channel's assets place for FolaMC Launcher

## The Beta channel's release page

**This repository's release page is the Beta channel.** A FolaMC Beta
build reads <https://github.com/Fola-Org/FolaAssets-BETA/releases> to
find its updates — the repo is the channel. The stable line lives in
[FolaAssets](https://github.com/Fola-Org/FolaAssets) and is never mixed
with this one.

| Channel | Release page | Who reads it |
| --- | --- | --- |
| **Beta** | `Fola-Org/FolaAssets-BETA` — this repository | every Beta build (the build's own channel is the floor), and a Release build after flipping the "Get Beta Release" switch on |
| **Release** | `Fola-Org/FolaAssets` | every Release build by default |

- **Full releases only.** A Beta is published here as an **ordinary
  release** — never as a pre-release. The launcher skips drafts and
  pre-releases on both repos, so a pre-release would never be offered as
  an update.
- **Tags are the ids**: `b4` = beta id 4. The letter names the channel;
  the NUMBER is the id the launcher compares against its build `VERID` —
  a higher number than the running Beta build means an update exists. The
  Beta line counts on this repo only, so a Beta id never collides with a
  Release id (`r<N>` on FolaAssets).
- **The first release here is `b4`.** The Beta line `b1`, `b2`, `b3` was
  published on FolaAssets as pre-releases before the Beta channel moved
  to this repository. The launcher no longer serves those, but their ids
  stay taken: the next Beta id continues after `b3`.
- **Artifacts are the release's assets**, one per platform target, named
  `folamc-<platform>.<ext>`:

  | Asset | Platform |
  | --- | --- |
  | `folamc-windows-universal.zip` | Windows x86 (universal build) |
  | `folamc-windows-arm.zip` | Windows on Arm |
  | `folamc-linux-universal.zip` | Linux x86 (universal build) |
  | `folamc-linux-arm.zip` | Linux ARM64 |
  | `folamc-mac.dmg` | macOS Apple Silicon |
  | `folamc-android-armv7.apk` | Android 32-bit (armeabi-v7a) |
  | `folamc-android-arm.apk` | Android 64-bit (arm64-v8a) |
  | `patches.md` | The version's **Patch Notes** (Markdown) — what the launcher's
  *Patch Notes* button downloads and shows; written in the FolaMC repo |

  Each asset is the clean release payload only — no `bin/` staging folder
  ships inside it.

Until the first release is published here, a launcher on the Beta channel
reports "The Beta channel (FolaAssets-BETA) publishes no versions yet."
That is the expected state of an empty channel, not an error.

To publish a Beta: create the release here with the next `b<N>` tag,
attach this platform's assets, leave it a **full release** (do not tick
"Set as a pre-release"), and publish. The FolaMC Build workflow's log
prints the last published pair of each channel before a build, so the
next free id is always visible there.

## How a Beta is named

The Build workflow's dispatch form composes the version string the
binaries carry out of four fields:

| Field | Example | What it is |
| --- | --- | --- |
| Version String | `0.1.2` | the bare dotted version — nothing else goes here |
| VersionID | `6` | the track number; the `b<N>` tag's `N` |
| Channel | `Beta` | this release page |
| Channel label | `3` | a number or a word that follows the channel; may be empty |

The result is `0.1.2 Beta <Channel label>`:

| Label | Version string | The launcher shows |
| --- | --- | --- |
| `3` | `0.1.2 Beta 3` | `v0.1.2 Beta 3 (6)` |
| *(empty)* | `0.1.2 Beta` | `v0.1.2 Beta (6)` |

**Name the GitHub release with exactly that string** (`0.1.2 Beta 3`) —
the launcher shows a release's *name* as its version, so the name is what
users read under "Latest version". The track is shown in parentheses after
it, `(6)`, and comes from the tag.

## Moving a Beta to the stable line

A Beta is promoted by publishing the same payload as a new **full
release** on [FolaAssets](https://github.com/Fola-Org/FolaAssets) with the
next `r<N>` tag. Nothing has to be deleted here: Release installs read
FolaAssets and Beta installs read this repository, so the two lines stay
independent.

## Drafts from the FolaMC Build workflow

FolaMC's **Build** workflow hands its finished payloads over as a
**draft release** when dispatched with the `release_draft` checkbox
ticked (plus the legs to build). A dispatch with the **Beta** channel
selected drafts on this repository; a **Release** dispatch drafts on
FolaAssets.

The draft is deliberately **untagged** and is an **ordinary release, not
a pre-release**: no Git tag exists yet, and drafts are invisible to every
install (the launcher updater only reads published releases). Publishing
it is a human's job:

1. open **Releases** on this repository and find the draft (named
   "FolaMC Beta draft — v<version> id <N> (run #<N>)", the version being
   the composed string — e.g. `v0.1.2 Beta 3`), already carrying the
   run's assets,
2. **set the tag** to `b<N>` (the `N` the run printed as its VersionID),
3. **name the release** with the composed version string exactly as the
   run printed it (`0.1.2 Beta 3`) — the launcher shows a release's name
   as its version,
4. **leave "Set as a pre-release" unticked** — a pre-release is never
   offered as an update,
5. write the notes and click **Publish release** — GitHub creates the Git
   tag and makes everything public in that one click.

The draft also carries **`patches.md`** when the FolaMC repo had that file
at the dispatched commit: it is the version's *Patch Notes*, the text the
launcher's update popup shows when you press **Patch Notes** on the
version's card (the release body you write in step 5 is its *Notice*).
Edit `patches.md` in FolaMC **before** dispatching, or replace the asset
on the draft before publishing; a release without it simply shows "not
published" on that button.

The workflow never picks a tag and never publishes anything; it only
uploads the payloads for review, and it fails before building when the
entered VersionID is not newer than the newest Beta (here, or the retired
`b3` on FolaAssets). Cross-repo access works through the `RELEASE_TOKEN`
secret on FolaMC — a fine-grained PAT (Resource owner `Fola-Org`,
Repository access: **FolaAssets and FolaAssets-BETA**, Permissions:
Contents read and write).

## What lives in the repository

The payloads are the releases' assets — this repository's own tree holds
no binaries and no index files. The launcher, its updater and the
installer wizard all read the release page through the same parser
(`launcher-core`'s `update` module), so nothing else has to be kept in
sync by hand.
