# Candidate testing and release flow

## Prepare locally

Pin `version`, `upstream_tag` and `upstream_sha256` in `release-spec.json`.
Both tags must match. Review upstream changes and all six Pi patches;
preserve HDMI 1080p120/60 selection, 1080p direct scanout and USB video/audio.
Keep optional vblank pacing disabled by default.

### v0.7.26 local candidate (2026-12-04)

The source manifest pins the December 4 upstream stable release v0.7.26.
Its redesigned viewer replaces the old version footer, so the Pi no
longer patches that footer. Settings already show the active decoder.
The Pi shares the redesigned overlay's cursor policy during direct scanout.
Upstream provides adaptive audio buffering, audio driver fallback and Smooth
pacing. The dock uses one automatic smoothing policy for the whole USB
session, including games that alternate between 30 and 60 fps. It estimates
arrival jitter using decoder-ready timestamps, keeps at most one spare
decoded image after selecting a frame and limits each scheduling wait to
one HDMI refresh. On a 60 Hz display receiving 60 fps, a spare decoded
frame ends the wait early. It clears the timing history after a stream
restart or prolonged gap. The optional Pi vblank scheduler stays off in the service.
When enabled explicitly, it takes precedence while active.
The six patches still provide V4L2 decoding, fullscreen startup, direct DRM
scanout, Pi frame-queue/scanout policy, HDMI mode selection, and economy mode.
Console-side changes from v0.7.24–v0.7.26 require a console update to take effect.

The v0.7.23 updater rejects the new archive because its closed file list
predates the CEC naming files and economy patch. Use the reviewed v0.7.26
release client for the first candidate installation, as shown below. The
new tools stay installed through receiver rollback, so the promoted stable
release can then be checked with the normal updater on the test Pi.

On the local Pi 4, the verified bundle built with H.264 and all six patches
applied at zero fuzz. The Linux suite passed (87 tests and one opt-in skip),
then the opt-in test passed 20 V4L2/audio release and resume cycles. The Pi
accepted real 720p60 USB video and HDMI audio. KMS reported 1920×1080 at
60 Hz on HDMI-A-2. DRM presentation events gave 480 intervals with p50
16.67 ms, p99 16.68 ms and a 16.69 ms maximum during steady playback.
The viewer retried USB after temporary bulk overflows during the service
switch and recovered on its own. SSH returned after reboot, and the viewer
autostarted with zero systemd restarts, V4L2 decoding and ALSA HDMI audio.

Mario Kart 8 Deluxe revealed bottom-of-frame corruption at 1080p. Raspberry
Pi FFmpeg truncated compressed packets larger than the default 524,288-byte
V4L2 input buffer. The updated V4L2 patch supplies coded dimensions for
1080p at decoder open so Raspberry Pi FFmpeg allocates 1,632,256 bytes per
input buffer. The stream still supplies its actual resolution. The fixed
candidate used hardware decoding and direct 1080p scanout on the Pi. A
14-second kernel trace captured 840 compressed inputs, four above the old
limit and a maximum of 571,862 bytes, with no overflow in the viewer log.
The user repeated the same menu transition and confirmed the strip was gone.
After the fix the Linux suite and 20 V4L2/audio release and resume cycles
passed again.

The automatic pacing candidate was locally installed on the same Pi. The H.264
ARM64 build, Linux suite and 20 opt-in V4L2/audio release and resume cycles
passed. Okami HD changed from 30 to 60 FPS and back with one running viewer
and 1080p60 HDMI. The user saw no issue entering the 60 FPS menu. For stable
30 FPS gameplay the first sample had a 35.23 ms p99 DRM submission interval;
the return sample had a 34.37 ms p99 and a 35.84 ms maximum DRM interval
across the capture. The first transition sample included an approximately
150 ms input gap.

The refined build with the spare-frame wakeup autostarted after a Pi reboot
and ran at HDMI 1080p60 with zero systemd restarts and zero V4L2 input
overflows. Two startup windows briefly showed 38–39 FPS with roughly
60 FPS decoded. During a later 25-second Mario Kart 8 Deluxe race, the
viewer showed 59.67 FPS in the last twelve one-second statistics windows.
DRM submissions had a p50 interval of 16.66 ms and a p99 of 25.87 ms.
The user confirmed that the race looked smooth. On the Full HD monitor,
EDID advertised up to 144 Hz and the dock selected 1080p60. A 15-second
physical USB disconnect and reconnect resumed the stream in the same viewer
process. The user confirmed that picture and sound returned. One early
one-second window showed 43.3 FPS with 60 FPS decoded and 19 skipped frames.
After a cold boot on the 4K TV, KMS reported the automatically selected
1920×1080 at 120 Hz. A 40-second Mario Kart race captured 2,397 DRM submission
intervals with a 16.59 ms median and a 25.61 ms p99. The last twelve viewer
windows averaged 59.54 shown FPS with zero skips, and the user confirmed
smooth motion. On the same build and HDMI mode, Okami HD changed from
30 to 60 FPS and back with a single receiver process. During the stable
60 FPS menu and the return to 30 FPS gameplay, the p99 DRM submission
intervals were 23.33 ms and 37.66 ms, respectively. The transition into
the menu included a 141.23 ms gap between decoder inputs and a 146.81 ms
DRM submission gap. The user reported smooth motion across both transitions.
The user saw freezes in It Takes Two. Its 85-second trace recorded 2,417
decoder inputs and the same number of DRM submissions. All 62 DRM gaps of
60 ms or more coincided with gaps of at least 45 ms at the decoder input.
The longest paired gaps were 396.73 ms at the decoder input and 388.70 ms
at DRM submission. The It Takes Two cadence issue is tracked on the
Switch Frame Tap side. The short receiver startup dip remains a separate
known issue.

With the cable left attached, putting the Switch to sleep removed its USB
interface at 15:21:19. The receiver kept V4L2 and ALSA available during the
readiness interval. At 15:31:19 it entered economy mode and closed both media
devices in the same process, leaving static HDMI at 1080p120. The fan
controller stayed active. On wake the Switch re-enumerated at 15:33:11,
and the existing receiver reopened V4L2 and ALSA at 15:33:13 with zero
service restarts. The user confirmed that picture and sound returned without
touching the cable. This was the physical sleep/wake path, with a new USB
device number. The connected-transport media wake path remains covered by
the isolated reader lifecycle test.

Local hardware acceptance passed on December 4, 2026. The It Takes Two
input cadence issue and the brief startup dip were accepted for this
release.

The latest local rollback archive,
`/root/pi-switch-dock/backups/20261204-110003-v0.7.26.tar.gz`, restores the
first automatic pacing build. The prior pacing build with the V4L2
input-buffer fix is backed up as
`/root/pi-switch-dock/backups/local-v0.7.26.E25cSt/20261204-105300-v0.7.26.tar.gz`.
To restore the managed v0.7.23 receiver before public candidate validation, use
`/root/pi-switch-dock/backups/local-v0.7.26.E25cSt/20261204-094418-v0.7.26.tar.gz`.
That directory also retains the previous beta prototype binary, viewer
preferences and service overrides.

### Economy mode (beta prototype validated 2026-11-25)

`idle-power.patch` follows `display-policy.patch`. Both initial installation
and receiver updates set `SFT_IDLE_TIMEOUT=600`. Accepted fresh video or game
audio resets a monotonic timer; status packets, truncated payloads, unsupported
PCM formats and video older than 800 ms do not. After the timeout, the viewer stops the
decoder thread, releases decoded/scanout buffers and textures, closes audio
and its SDL subsystem, and leaves a static HDMI image. USB remains available;
fresh media restores the decoder/audio and requests a keyframe. The normal
streaming path and HDMI mode policy remain enabled. GPIO fan control remains
temperature based.

The separately adapted v0.7.24-beta3 local Pi prototype validated the
600-second initial timeout and
shortened 15-second stream disconnect/reconnect cycles; the user confirmed
image, sound and smoothness on both initial and repeated wake. The Pi is left
with the 600-second timeout. CPU time was below the 10 ms accounting resolution
over a 15-second idle sample after replacing SDL's KMS event wait with an OS
sleep. This is not a wattage measurement or a week-long physical idle test.

Pure policy tests cover the exact boundary, activity resets, long idle, clock
and activity-counter wrap, transport changes and disabled mode. An isolated
Pi integration test exercises the real reader and 20 V4L2/audio release/resume
cycles, including stale/status/truncated input, muted audio, buffer reference
release and renderer replacement. To explicitly run it against a separately
patched source tree (it uses dummy video/audio, never USB):

```sh
RUN_PI_IDLE_INTEGRATION=1 PI_IDLE_TEST_SOURCE=/absolute/path/to/tools/raw-recv/raw-view.c \
  python3 -m unittest discover -s tests -p test_idle_power.py -v
```

The local device overrides `zzzzzzzz-idle-local.conf` and
`zzzzzz-sft-beta3.conf` selected the beta prototype. Preserve both before
switching to the managed stable receiver. Prototype rollback is available at
`/root/pi-switch-dock/backups/idle-20261125-082954/rollback-idle.sh`; the same
directory retains the original binary, units and preferences in `state.tar.gz`.

The beta prototype used upstream adaptive audio buffering and had Smooth
pacing enabled in its saved preferences. The headless Pi uses its own economy
mode while the upstream Windows viewer provides a tray-based Dock mode.

Run on Linux, then package:

```sh
python3 -m unittest discover -s tests -v
python3 package-release.py
```

The packager validates the closed file list, manifest and hashes. Outputs are
`dist/pi-switch-dock-tools.tar.gz` and `dist/SHA256SUMS`. Keep `dist/`, caches,
logs and test reports out of Git. Never publish upstream source, compiled
receivers or device rollback archives as release assets.

An optional local Pi build/deployment can precede public candidate testing.
Extract the bundle using `release_client.unpack`; run its `deploy.sh --check`
under the maintenance lock to build without replacing the receiver:

```sh
sudo flock -n /run/lock/pi-switch-dock-update.lock \
  env PI_SWITCH_DOCK_RELEASE_LOCKED=1 bash /path/to/verified-tools/deploy.sh --check
```

Use the same command without `--check` to activate. If the fan service is
installed, deployment updates its script/unit from the same verified bundle
and records the prior files and active/enabled state in a separate
`/root/pi-switch-dock/backups/fan-<timestamp>/` backup. A missing optional fan
service stays absent. After hardware checks, restore the exact receiver
rollback archive printed by deployment. This restores the receiver but leaves
the release fan curve installed; if rejecting the fan change too, separately
restore its script/unit and active/enabled state from the printed fan backup.

## Publish a candidate

Commit and push to `origin`. On Windows, install GitHub CLI and Python, then
authenticate once with `gh auth login`. From the project directory:

```powershell
.\release.ps1 -Candidate
```

This creates and pushes the annotated version tag, uploads the existing `dist/`
files and exposes a **prerelease**. Ordinary installation/update ignores it.
No arguments creates a draft prerelease instead. To expose that draft later:

```powershell
gh release edit v0.7.26 --repo vault-boy-13/pi-switch-dock --prerelease --draft=false
```

If a draft was prepared before a tools change, first confirm `isDraft` is true:

```powershell
gh release view v0.7.26 --repo vault-boy-13/pi-switch-dock --json isDraft,isPrerelease
```

Only while it is still a private draft, upload the newly packaged files before
exposing it. Never use `--clobber` on a public candidate or stable release:

```powershell
gh release upload v0.7.26 .\dist\pi-switch-dock-tools.tar.gz .\dist\SHA256SUMS --repo vault-boy-13/pi-switch-dock --clobber
```

The script refuses to overwrite existing tags/releases. Never replace public
candidate assets. If validation needs changes, prepare a new version. The
current format requires project and upstream versions to match, so repeated
candidate revisions for one upstream tag need a version-format extension first.

## Install candidate, test, roll back

On a Pi with the candidate-aware updater:

```sh
sudo pi-switch-dock-update --candidate v0.7.26 --check
sudo pi-switch-dock-update --candidate v0.7.26
```

`--candidate TAG` requires an explicit public project prerelease; drafts,
branches and stable releases are rejected. It affects only this invocation.
The same lock, download checksums, archive validation, ARM64 build, deployment
and rollback backup apply. `--reinstall` also works with an explicit candidate.

For an older updater without this flag or with an older archive file list,
copy the reviewed local
`release_client.py` to a temporary directory on the project Pi and invoke it
directly for the first candidate check/install:

```sh
sudo python3 /path/to/reviewed/release_client.py update --candidate v0.7.26 --check
sudo python3 /path/to/reviewed/release_client.py update --candidate v0.7.26
```

This uses the same lock and installs the release tools. Changes to `main` alone
do not migrate an installed updater.

Acceptance requires connected USB Switch video/audio, actual HDMI mode,
per-frame intervals, disconnect/reconnect, restart count, SSH after reboot and
upstream user-visible changes. Record hardware observations separately from
code tests; an active service or average FPS alone is not acceptance.

After acceptance, restore the **exact archive printed by candidate deployment**:

```sh
sudo pi-switch-dock-rollback /root/pi-switch-dock/backups/<exact-archive>.tar.gz
```

Confirm the previous release manifest, executable, preferences and active
service. Rollback restores receiver metadata; updater tools remain installed.
Leave the Pi on its previous stable version before promotion.

## Promote and verify the stable path

Keep the same local `dist/` files. After candidate acceptance and rollback:

```powershell
.\release.ps1 -Publish
```

This **promotes an existing public prerelease**. It downloads both assets and
compares them with local `dist/`, then removes the prerelease flag and marks it
Latest. It does not rebuild or replace assets and refuses to promote a draft.

On the Pi restored to the previous stable version:

```sh
sudo pi-switch-dock-update --check
sudo pi-switch-dock-update
```

Confirm the installed project version, pinned upstream tag, running executable,
service state, video and audio. Both candidate and stable paths are now checked.
Without rollback the same-tag update correctly does nothing.

Fresh-install splash/fan/CEC checks are required when those components change.
Initial setup owns splash installation; receiver maintenance must preserve its
assets and boot files. Check GPIO18 levels, temperature transitions, no-boost
startup, shutdown and sensor-error behavior when changing fan support. Check
the HDMI-CEC OSD name on a CEC-enabled TV; the TV may retain its own input
label regardless of the advertised name.
Only the current layout/package format is supported.

For the local HDMI/CEC prototype, install `lite-dock-hdmi.py` in
`/usr/local/sbin`, `lite-dock-hdmi.service` in `/etc/systemd/system`, and
`hdmi-ready.conf` in the viewer service drop-in directory. Enable the HDMI
service after reloading systemd. These files are staged for local device testing
and are outside the current release archive. The monitor uses this viewer's
Linux statistics log to detect picture or audio after a pause. When HDMI has no
usable mode, USB enumeration is the trigger because the viewer cannot run yet.
Validate cold boot with the TV in standby, delayed HDMI availability, media
start without a Pi reboot, and a TV with CEC disabled before packaging.

On the test Pi, the TV woke at service startup. After the TV was switched off
with its remote, `Image View On` alone left it in standby. Sending it followed by
`Active Source` woke the TV. Reconnecting the Switch reproduced automatic wake
with working video and audio. The no-mode systemd condition was checked on the
Pi with a temporary service, and a ten-hour wait was simulated in a test.
A physical cold boot and delayed display test are still pending. The Pi's
rollback script is under `/root/pi-switch-dock/backups/hdmi-wake-20261126-225741/`.

The local drop-in also chooses the HDMI audio device at viewer startup.
HDMI-A-1 uses `vc4hdmi0` and HDMI-A-2 uses `vc4hdmi1`. Moving the cable to
the other port restarts the viewer with the matching device. A connected
port with a valid EDID is eligible even when the kernel's mode list is still
empty. The test Pi opened the correct PCM device on each port. The user
confirmed video and game audio after moving the cable to HDMI-A-1.
