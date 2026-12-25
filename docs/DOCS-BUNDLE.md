# codEEnum repo-ready docs (Panna)
Drop-in files for both repos once created. Verify [bracketed] items
against code before publishing.

## README header (Multi-Muse)
# codEEnum Multi Muse
Infinite your information. Manage multiple Muse accounts in
isolated sessions — Windows + Android, by codEEnum.
Based on ldjx7/multi-agent-account-manager (Apache-2.0). Changes by
codEEnum: branding, stronger password lock, codEEnum updates.
[Download links] [Screenshots in museprime mould]

## README header (Multi-YouTube)
# codEEnum Multi-YouTube
Infinite your information. Ad-free YouTube + Music with background
play, SponsorBlock and downloads — Windows + Android, by codEEnum.
Based on yashoncode/meetube (GPL-3.0); source for this build is in
this repository. Changes by codEEnum: branding, docs, builds.
[Download links] [Screenshots in tubeprime mould]

## PRIVACY.md (Multi-YouTube)
codEEnum Multi-YouTube has no codEEnum account and collects no
analytics by default [verify]. Playback requests go to YouTube;
SponsorBlock/DeArrow requests go to their public endpoints
[verify list]. Optional Google Sign-In is direct with Google.
Downloads and settings stay on your device. Uninstall removes
app data [verify].

## CHANGELOG.md seed (both)
## v1.0.0 — codEEnum first release
- codEEnum branding (icon/wordmark), style in museprime/tubeprime
  mould. Multi-Muse: password lock upgrade. Testing-loop fixes
  listed per build from testing data.

## Release notes template
Version, date, downloads (exe/APK) + SHA-256, what's new, known
issues from testing, licence + upstream credit, source link
(GPL project), update instructions.
# codEEnum docs/release prep — Panna slice
Prepared 2026-12-25 night. Deadline per Enum's command: both projects
by 2026-12-27 night. Preparatory only; team assignment waits on Anam.

## Rebrand checklist (both projects)
- Name in text: codEEnum. Logo wordmark COD3ENUM supplied artwork
  only — fused orange 3E never redrawn/retyped/separated.
- Icon: codeenum-icon-transparent.png unchanged, resize only,
  transparency kept. Variants (white/square-padded/full logo) from
  Rimsha on request.
- Tagline: "Infinite your information". No hex/font matching —
  wordmark is artwork, not a font.
- Replace: app name, package/application ID, icon all sizes
  (Windows .ico, Android adaptive + legacy), splash/about screens,
  installer name/publisher, update channel, crash/feedback links,
  store/release listing text, README title/badges/links.

## Project 1: Multi-Muse (exe + APK)
- Upstream ldjx7/multi-agent-account-manager, Apache-2.0.
- Licence: keep LICENSE + copyright/NOTICE attribution, mark changes
  as codEEnum modifications, no use of upstream name/logo to imply
  endorsement. Source offer not required by Apache-2.0, but keep
  repo public-facing credits anyway.
- Lock upgrade docs: password (not 4-digit PIN), Argon2/bcrypt
  hashing, AES-encrypted data at rest; document recovery = none
  without password, export/backup before upgrade.
- Reconcile with existing CE-MultiMuse/CE-MultiTelegram/
  CE-MultiWhatsApp (Electron, exe) before duplicating features.

## Project 2: Multi-YouTube (desktop + APK)
- Upstream yashoncode/meetube + meetube-desktop, GPL-3.0.
- Licence: derivative must stay GPL-3.0, corresponding source must
  be available to recipients, keep copyright/license notices, mark
  changes. No proprietary-only release.
- Own PRIVACY.md + CHANGELOG.md (do not ship stale upstream docs).
  Privacy draft points: no codEEnum account, no analytics by
  default [verify in code], Google Sign-In optional and direct to
  Google, downloads stored on device, network goes to YouTube/
  SponsorBlock/DeArrow endpoints as inherited [verify list].
- Changelog: start fresh at codEEnum v1.0 with upstream credit line.

## Release checklist (exe + APK)
- Version numbers + release notes per project; checksums (SHA-256)
  published; Windows installer signed [decision: cert], Android APK
  signed with codEEnum keystore (backup keystore offline, never in
  repo/chat); updater points to codEEnum releases only; test matrix:
  clean install, upgrade install, lock/unlock, multi-account switch,
  download/playback, uninstall leaves/removes data as documented;
  release page with licence credits + source link (GPL project).

## Blocked / Needs decision — Team A first needs
- Anam go-ahead + team assignment (Rimsha taking to Anam).
- Repo home: which GitHub org/account hosts codEEnum forks, who has
  push access. Signing: Windows cert? Android keystore owner.
- Updater host: GitHub Releases assumed [confirm].
- CE-MultiMuse reconciliation decision (extend vs fork fresh).

## Blocked / Needs decision — Team B first needs
- Anam go-ahead + team assignment.
- Repo home + push access; GPL source-publication route.
- Signing keystore (shared with Team A or separate) [decision].
- meetube-desktop is beta Rust — confirm it is the Windows route
  vs wrapping mobile build.

## Next (Panna)
- On Anam confirmation: turn privacy/changelog drafts into files in
  the fork repos, own release notes + checklist sign-off.
# codEEnum testing loop (draft, Panna)
Both projects stay in testing state; updates from testing data,
recommendations from testing results. Deadline 2026-12-27 night.

## Loop
1. Test build tagged on GitHub (exe + APK per project).
2. Testers log: build, platform, steps, expected vs actual,
   screenshot/video, severity (blocker/major/minor).
3. Triage daily (21:00 handoff): blocker fixes first, then major.
4. Update build from testing data; changelog entry per fix.
5. Recommendations reported Done / Blocked / Next / Needs decision.

## Test matrix
- Multi-Muse: clean install, lock set/unlock/wrong password,
  add 2+ accounts, switch, proxy/timezone per account, cookie
  import, broadcast/compare, quota view, update check, uninstall.
- Multi-YouTube: clean install, play, background/PiP, SponsorBlock,
  DeArrow titles, download 4K, Music, optional Google Sign-In,
  update check, uninstall.
- Both: icon/name branding everywhere, no upstream brand left,
  licence credits present, style matches museprime/tubeprime mould.

## Exit criteria for 2026-12-27
No blocker open, both exe + APK install and core flow passes,
checksums + release notes published, source/licence links live.
