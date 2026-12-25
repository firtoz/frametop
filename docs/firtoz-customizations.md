# firtoz's Frametop customizations

This is the change log for the personal integration branch, `firtoz/frametop:main`.
It lists only the extra behavior or differences maintained here, not Frametop's upstream feature set.
When a contribution is merged upstream and this fork no longer carries a difference, its entry is removed.

| Customization | Upstream contribution |
| --- | --- |
| Per-app native dashboard launch exceptions (`DASHBOARD_NATIVE_APPS`) | Local development; no upstream PR yet |
| SteamOS-like resize-corner default (`RESIZE_CORNER_STYLE=native`) | Resize corners are upstream; this fork only keeps a different default |
| Steam PIN cold-boot / UI-session proof correction | Upstream has the initial feature; correction in [Frametop/frametop #95](https://github.com/Frametop/frametop/pull/95) |
| Core-only personal headset scope | Personal preference, not upstream |

## Upstream rebase, 2026-12-25

Personal `main` was rebased onto upstream `0052ea54` (2026-12-25). Upstream already contained the earlier keyboard-focus, drag-zone and resize-corner work and the initial Steam PIN revisions, so those merged local commits were dropped during the rebase. This fork keeps only:

- Native dashboard launch exceptions (`DASHBOARD_NATIVE_APPS`).
- Its preferred default of **SteamOS-like** resize corners (`RESIZE_CORNER_STYLE=native`); upstream defaults to **Soft glow**. True legacy glow and controller-only hover haptics remain available and unchanged from upstream.
- The Steam PIN cold-boot correction; its clean branch is rebased separately on the same upstream base and contains only that correction.
- The personal headset scope below, the fork README notice, the fork-only agent workflow and this change log.

## Personal headset scope

This fork's headset runs the core Frametop desktop and Full Keyboard only. These optional upstream parts are intentionally **not installed, enabled or rebuilt** for the personal setup: voice dictation, hand tracking, NPU hand tracking, Hand Recorder, gaze mode / own eye tracker / Eye Recorder, Frametop Together, camera recording, FrameSpace demo apps, and Bluetooth fixes. Keep the keyboard; leave Bluetooth fixes out unless the wearer explicitly asks for the BLE reconnect workaround.

A source install that preserves this scope uses:

```sh
./install.sh --no-voice --no-hands --no-npu --no-gaze --no-eye-tracker \
  --no-eye-recorder --no-hand-recorder --no-together --no-bluetooth \
  --no-camera --no-framespace-demo
```

Do not use `--yes` by itself for this fork (it selects several of those extras). The live config keeps `HANDS_MODE=off` and `POINTER_GAZE=0` (and leaves `HANDS_PCVR` off), with no services for the excluded parts. `pack/Containerfile` builds every component including the optional ones, so avoid full image builds for personal source updates and build only the changed core components unless a full build is explicitly approved. This scope is personal to this fork; clean upstream contribution branches keep upstream's full install and build recipe.

## SteamOS-like resize-corner default

Resize-corner behavior comes from upstream. This fork changes only the default appearance to **SteamOS-like** (`RESIZE_CORNER_STYLE=native`) instead of upstream's **Soft glow**, keeping the wearer's preferred look. Legacy glow and all upstream resize settings remain available. See [Resize corners](resize-corners.md) for the settings guide.

## Native Konsole from the dashboard

`DASHBOARD_NATIVE_APPS='konsole'` leaves Konsole picked from SteamVR's **+** menu on SteamVR's original/native launch path even while other dashboard apps route into Frametop. It changes where new windows open, not their distribution: Konsole in Frametop already runs on the SteamOS host, not Fedora. The setting is checked per launch, matches exact executable basenames and preserves other apps' routing. Tests cover executable paths, simple environment wrappers, argument false positives, multiple exceptions and preserving the original command line. Existing windows are not moved. See [Floating windows](floating-windows.md) for configuration details.

## Steam PIN access protection

Experimental, opt-in `STEAM_PIN_LOCK=1` keeps Frametop's desktop, floating windows and input inaccessible when Steam's six-digit PIN is active or the observer's evidence is unknown/stale. Apps and unsaved work remain running. The independent lease expires after 750 ms and detects suspend. The observer is strictly passive: Steam alone locks, unlocks and presents its PIN UI. Protected mode requires the screens backend and disables remote serving and notification forwarding for the whole session. Audio and background jobs continue. This protects the locked-headset interface, not against malicious same-user software. See [Steam PIN protection](steam-pin-lock.md) for limitations and validation requirements.

**Cold-boot regression and correction.** The relaxed policy that trusted a fresh loaded-settings/inactive snapshot was disproven on a real cold boot. The wearer briefly saw Frametop before Steam's PIN screen; the guard journal recorded `unlocked (steam-unlocked)` at boot +48.8 s and `locked (steam-locked)` at +49.7 s, about a 0.9 s authorization window. A fixed startup delay would not make those flags an authentication-completed signal. The current correction requires each new Steam UI session with PIN configured to show and dismiss a mandatory lock before inactive flags permit access. Private `/run/user/UID/frametop-pin-proof` retains boot-ID, UI-generation and suspend-clock-bound historical evidence so a warm guard restart can recover without another cycle, but never overrides a locked, stale, failed or inconsistent fresh query. First installation into an already-unlocked session has no history: use one normal Steam lock/unlock cycle. No-PIN initialized sessions remain accessible and create no proof. There is no fixed startup delay and Frametop never requests a prompt.

The rebased correction's 57 PIN tests pass, along with the targeted host/PIN/docs/install checks, shell syntax checks and changed-file Ruff in the existing test image. The full ARM64 image rebuild was canceled at the wearer's request to avoid rebuilding excluded optional components, so no new full image was produced for this rebase; earlier full-image builds are historical. The clean contribution branch is `feat/steam-pin-lock` at `ff00f666` over upstream `0052ea54`; the personal branch is `rebase/main-personal` (runtime code unchanged since `9bfa6526`; later commits are documentation only). Both rebased branches were pushed to `origin` on 2026-12-25 with `--force-with-lease`: `feat/steam-pin-lock` updated PR #95 and personal `main` was pushed to `firtoz/frametop`. Neither was pushed to upstream.

The live source checkout was moved from the old personal `main` (`131085d3`) to the rebased personal branch and updated core-only on 2026-12-25 with the lean flags above. The source install rebuilt and installed the core components (screens, stream, reset timer, Full Keyboard glass, pointer driver/helper, power, dashboard patch and input relay), installed the updated units/launchers and migrated the configuration. SteamVR was restarted to load the updated `ft_pointer` driver, the desktop session was restarted, and the core user services (including the restarted PIN guard) are active. Full Keyboard 0.22.0 is installed; none of the excluded optional parts were installed. No full ARM64 image was built.

On 2026-12-25 the headset was rebooted (boot 19:25:01) for the dedicated cold-boot test. The wearer confirmed Frametop did not flash before Steam's PIN screen. The guard journal recorded `unknown (awaiting-mandatory-lock)` at 19:25:22, `locked (steam-locked)` at 19:25:23 and `unlocked (verified-steam-session)` at 19:25:34 after the normal PIN unlock; `/run/user/1000/frametop-pin-proof` was created for that boot ID.

After that, a warm guard-only restart was tested at 19:32 on the same boot. The guard PID changed `2009` -> `10215` and immediately reported `unlocked (verified-steam-session)` with the same boot ID and Steam UI generation, no lock cycle or PIN prompt, and a fresh lease owned by the new PID. Every other core/desktop process kept its PID; the wearer confirmed panels stayed visible and open apps were intact. Later that evening the system suspended by itself at 20:03:49 and resumed from a power-key press at 20:26:00. The guard logged `unknown (awaiting-mandatory-lock)` and `locked (steam-locked)` on resume, then `unlocked (verified-steam-session)` at 20:26:08 after the normal PIN unlock; the proof was refreshed with post-suspend epochs and the wearer reported the sleep/wake behavior looked good. This validates cold-boot startup once, warm guard recovery with matching proof, and one ordinary idle sleep/PIN-on-wake cycle; repeat boots, mismatch rejection, prolonged suspend, Steam UI restart and the remaining failure matrix are still untested.

Earlier wearer validation on the initial passive revisions established normal lock/unlock concealment, preservation of KWrite's unsaved text and processes, Full Keyboard dismissal and later typing recovery, no stray edits from locked interaction attempts, and overlays hidden with processes alive when the guard stopped. The 2026-11-11 cold-boot regression invalidated the relaxed fresh-state policy; those tests validate lock/unlock concealment, passivity and app preservation, not startup safety of the boot/UI-bound correction.

### Remote-desktop architecture divergence

The personal setup will use a separate project to manage VNC hosting, clients, authentication and connections rather than build that experiment into Frametop. This is an architectural direction, not a newly implemented VNC stack in this fork. The Steam PIN contribution remains independent and contains no experiment-specific integration or configuration.

Protected mode still refuses Frametop's built-in remote capture/serving for the whole session. An external server capturing this desktop must independently block capture and input while locked; moving it to another project does not make the VR gate protect its stream. Keep any future project-specific integration and this divergence note out of the upstream PIN branch.

## Branch workflow

Steam PIN work is validated in a separate clean contribution worktree, so the upstream branch contains none of the fork's unrelated resize default, native-dashboard routing, personal scope or fork-only documentation.

- **`origin`** points to `firtoz/frametop`; it is the default push destination.
- **`main`** integrates the personal customizations and this log. Never submit it wholesale to upstream.
- **`upstream`** points to `Frametop/frametop`; its push URL is deliberately disabled.
- **`upstream-main`** tracks upstream's clean `main` and has a matching branch on the fork. Update it by fast-forwarding, not by adding personal commits.
- **PR branches** start from the clean tracking branch and contain only the relevant feature/fix. The personal README notice, this log and fork-specific agent instructions stay out of upstream PRs.

Periodically fetch upstream and update the tracking branch, then integrate those changes into personal `main`. Rebasing an already published `main` rewrites history and needs explicit approval and a guarded `--force-with-lease` push; merging is the non-rewriting alternative. After a PR merges, check whether its local commits can be dropped during the next rebase.

The generic installer/updater in the upstream README targets upstream. Do not use it as an update mechanism for this customized branch without checking what it will replace.

## Maintaining this log

For every new customization, add or update its entry, behavior summary, configuration location, upstream PR link and validation notes. Link approved screenshots where useful. When a contribution is merged upstream and this fork no longer carries a difference, remove its entry from this log instead of keeping upstream history here; keep only the fork-specific difference when one remains (for example the resize default). Keep fork-only documentation separate from contribution branches.
