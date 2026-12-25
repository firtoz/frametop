# firtoz's Frametop customizations

This is the change log for the personal integration branch, `firtoz/frametop:main`.
It lists the extra behavior maintained here, not Frametop's complete upstream feature set.
Follow each PR link for its current review/merge status; a submitted PR is not necessarily in upstream yet.

| Customization | Upstream contribution |
| --- | --- |
| Keyboard focus follows controller selection of native windows | Merged upstream ([Frametop/frametop #87](https://github.com/Frametop/frametop/pull/87)) |
| Configurable drag-zone padding, preview, styling and hover haptics | Merged upstream ([Frametop/frametop #92](https://github.com/Frametop/frametop/pull/92)) |
| Crisp, configurable resize-corner feedback and hover haptics | Merged upstream ([Frametop/frametop #94](https://github.com/Frametop/frametop/pull/94)); this fork keeps SteamOS-like as its default |
| Per-app native dashboard launch exceptions (Konsole) | Local development; no upstream PR yet |
| App-preserving Steam PIN access protection | Initial feature in upstream; cold-boot correction in [Frametop/frametop #95](https://github.com/Frametop/frametop/pull/95) |

## Upstream rebase, 2026-12-25

Personal `main` was rebased onto upstream `0052ea54` (2026-12-25). Upstream had already incorporated PRs #87, #92, #94 and the initial Steam PIN revisions, so those merged local commits were dropped during the rebase. This fork keeps:

- Native dashboard launch exceptions (`DASHBOARD_NATIVE_APPS`).
- Its preferred default of **SteamOS-like** resize corners (`RESIZE_CORNER_STYLE=native`); upstream now defaults to **Soft glow**. True legacy glow and controller-only hover haptics remain available and unchanged from upstream.
- The Steam PIN cold-boot correction; its clean branch is rebased separately on the same upstream base and contains only that correction.
- The fork README notice, fork-only agent workflow and this change log.

## Personal headset scope

This fork's headset runs the core Frametop desktop and Full Keyboard only. These optional upstream parts are intentionally **not installed, enabled or rebuilt** for the personal setup: voice dictation, hand tracking, NPU hand tracking, Hand Recorder, gaze mode / own eye tracker / Eye Recorder, Frametop Together, camera recording, FrameSpace demo apps, and Bluetooth fixes. Keep the keyboard; leave Bluetooth fixes out unless the wearer explicitly asks for the BLE reconnect workaround.

A source install that preserves this scope uses:

```sh
./install.sh --no-voice --no-hands --no-npu --no-gaze --no-eye-tracker \
  --no-eye-recorder --no-hand-recorder --no-together --no-bluetooth \
  --no-camera --no-framespace-demo
```

Do not use `--yes` by itself for this fork (it selects several of those extras). The live config keeps `HANDS_MODE=off`, `POINTER_GAZE=0` and `HANDS_PCVR=0`, with no services for the excluded parts. `pack/Containerfile` builds every component including the optional ones, so avoid full image builds for personal source updates and build only the changed core components unless a full build is explicitly approved. This scope is personal to this fork; clean upstream contribution branches keep upstream's full install and build recipe.

The older validation notes below are kept as history for contributions that are now upstream or superseded by the cold-boot finding.

## Controller-selected native windows get keyboard focus

After typing in a Frametop window, selecting a native SteamOS window with a controller laser now hands physical-keyboard input back to that window. Previously, a separate 3D-mouse click was needed. The ProtoArc keyboard/touchpad should use **Keyboard + 3D pointer** (`combo`) mode to avoid duplicate typing.

The fix reuses the dashboard focus-stack reader, without intercepting controller buttons. It was manually tested by switching typing between a Frametop text field and native Konsole with the controller alone. See [PR #87](https://github.com/Frametop/frametop/pull/87) for implementation and validation details. Merged upstream.

## Configurable drag zones

The move bar also has optional, default-on hover haptics (`GRAB_BAR_HAPTICS`): one pulse per actual physical-controller hover entry/source change, never the other controller or virtual pointer. This follow-up belongs to the drag-zone contribution in [PR #92](https://github.com/Frametop/frametop/pull/92), independently of the resize-corner contribution. Both are merged upstream.

The haptic follow-up is published at `aa92235`; its ARM64 image builds, 38 relevant checkout tests and changed-file Ruff pass, and available C/C++ checks pass with dependency-related hand/gaze skips. It has not yet been activated or wearer-tested on hardware.

Later wearer validation: installed the move-bar haptic follow-up with an approved Frametop desktop restart; the wearer confirmed it works well. SteamVR remained running.

**Frametop Display Settings → Visibility & pins → Window controls** provides:

- Independent horizontal and vertical padding in **centimetres per side**, from 0 to 50 cm; default 2 cm. For example, 2 cm horizontal padding makes the target 4 cm wider than the visible pill.
- No multiplier mode. The visible pill continues to auto-size, but the added physical padding stays fixed.
- **Show drag zone**, with a translucent fill and thin outline.
- **Keep drag zones visible**, while their panels are visible; it does not force other buttons to stay visible or bypass hiding/pausing.
- Independent fill/outline colors and opacity, plus outline thickness.
- Live changes, persisted in the configuration file. Targets remain clear of content and neighboring buttons.

See [Floating windows](floating-windows.md) for configuration keys and details.

Validation: manually exercised on the headset; the clean contribution passed a full ARM64 image build, all `just test-c` checks and changed-file Ruff. Relevant Python tests passed (42 in the checkout; 40 in the image, where the two documentation checks skip without Git metadata). See [PR #92](https://github.com/Frametop/frametop/pull/92) for details and broader-suite limitations.

### Screenshots

Settings UI captured directly, without VR projection, using the current preferences:

![Drag-zone padding and preview controls](images/drag-zone-settings.png)

Actual VR drag-zone preview, cropped from the headset view:

![Orange drag zone and outlined hit target surrounding the visible bar](images/drag-zone-vr.png)

Only these two wearer-reviewed crops are published. The uncropped capture stays in ignored local artifacts; screenshot review is required before publishing new captures, which may include private windows or room imagery.

## Crisp resize corners

Published independently as [PR #94](https://github.com/Frametop/frametop/pull/94) and merged upstream, based directly on clean upstream `main`, without drag-zone, keyboard-focus or native-dashboard-routing changes. Upstream later changed its default corner mark to **Soft glow** for narrow/far panel safety; this fork keeps its preferred **SteamOS-like** default while retaining the same legacy glow mode and hover haptics. Clean contribution `32dff5c` passes a full ARM64 image build (`frametop:resize-controls-pr`, image `15d44fa9fe5e`), 33 relevant checkout Python tests, changed-file Ruff and available C/C++ checks (dependency-related hand/gaze skips as above).

Personal integration `91cf7f1` also passes a full ARM64 image build (`frametop:firtoz-main`, image `b0a95d08177b`), 44 relevant checkout Python tests, changed-file Ruff and available C/C++ checks with the same dependency skips. Subsequent commits only update this log and contribution links. Publishing does not install the new move-bar haptics or restart headset services.

The wearer tested the final defaults, shaped target, controller-mask correction and resize haptics and approved the result. The two exact native-size crops below are approved for publication; full captures remain private. See [Resize corners](resize-corners.md) for the current settings guide. The older installation notes below record development history, not outstanding wearer-review requests.

Idle:

![Idle resize corner](images/resize-idle.png)

Actual controller hover:

![Hovered resize corner](images/resize-hover.png)

Original/defaults/haptics follow-up: **Soft glow (original behavior)** now restores the unchanged original glow renderer, automatic proximity fade and square hover target, near-hand tab and pointer-edge behavior; it ignores new appearance, shape, exclusion and persistent-corner settings without erasing them. New defaults match the wearer's saved setup: SteamOS-like, bottom-right always visible, 27% opacity, 4.7 cm arms, 5.1 mm thickness, 3.1 cm gap, 2.4 cm hover padding, preview off. Optional hover haptics default on and gate a short pulse to the physical controller identified by the actual hover event, never the other controller or virtual pointer. Both source builds, all 43 relevant Python tests and changed-file Ruff pass; the full C/C++ recipe passes available checks, with dependency-related ncnn/gaze skips as above. Installed from source at `cc5ff72` with wearer-approved desktop and pointer-service restarts; both running binaries match the builds. SteamVR was not restarted. Wearer validation remains pending, including whether the hardware pulse feels right.

Controller-collision follow-up: the mask had been sent in bottom-up UV coordinates instead of top-left image coordinates, vertically mirroring controller collision relative to the preview. Convert circles and rectangles correctly at the OpenVR boundary, and keep the invisible texture, mouse scale and mask at the same 256×256 size. Screen/pointer builds and geometry/protocol regression tests pass, including converted-mask equivalence across all four corners. Installed from source at `f355065` with the wearer-approved desktop restart; the running binary matches the build. SteamVR and the pointer helper were not restarted. Wearer validation remains pending.

Shape-target correction: replaces the offset square with padding around the actual corner path, including both arms and the rounded bend, using a stable envelope around all hover-animation states. **Hover padding around outline** defaults to 1 cm; **Screen exclusion margin** defaults to 0.5 cm. The outline moves farther outward automatically when needed to protect that margin. Controller masks, 3D-pointer filtering and the preview share the same bounded primitive union. Near-hand grab reach is unchanged. Both components build; geometry/protocol tests, all 41 relevant Python tests and changed-file Ruff pass. The full C/C++ recipe passes its available checks (ncnn-linked hand tests and one gaze test skip because their build dependencies are absent in this test container). Installed from source at `2823d1f` with wearer-approved desktop and pointer-service restarts; both services are active and both running binaries match the builds. SteamVR was not restarted. Wearer review remains pending; no new captures have been published.

Latest follow-up: 3 mm default outline thickness (saved choices preserved), reversible 180 ms eased hover animation, a diagnostic hover-target preview checkbox, and independent always-show checkboxes for all four corners. Multiple persistent corners are visual-only; the existing interactive target still follows the approached corner. Visibility never bypasses hidden/minimized/paused panels. Tests cover all 16 persistent-corner combinations, settings persistence/live IPC, animation endpoints/reversal and diagnostic rendering. The screens build, rendering checks, all 40 relevant settings/documentation tests and changed-file Ruff pass. Installed from source at `f162018` with the wearer's approval to restart only the Frametop desktop; the running binary matches the build. Visual wearer review remains pending.

An additional **Native-like** style offers gray-to-almost-white hover feedback, slightly longer/thicker arms and a 3 mm outward shift without changing the target. **Corner roundness** is configurable for both outline styles. These are approximations of the wearer's native-window reference, not reused native controls. Rendering tests cover both styles, square/intermediate/round bends, hover growth/shift and canvas bounds.

Follow-up: the sharp outline defaults to a 2 cm clear gap. Gap, actual laser hover-target size and approach-preview radius are independently configurable. Actual hover/drag uses a distinct configurable color, full configured opacity and a 60% thicker sharp outline, rather than only the approach fade. Native controls and near-hand reach remain unchanged. Rendering checks include gap clearance at 0/2/10 cm and distinct hover styling; the screens build and all 39 relevant settings/documentation tests pass. Installed from source at `c3906b6`, with the wearer's approval to restart only the Frametop desktop; the running binary matches the build. Visual wearer review remains pending.

Replaces Frametop's diffuse corner halo with a sharp, antialiased rounded outline. The indicator still follows any of the four corners; the resize interaction is unchanged. **Display Settings → Visibility & pins → Resize corners** offers sharp/original-glow styles, color, opacity, and sharp-outline arm length and thickness. See [Floating windows](floating-windows.md) for keys and defaults. The screens component builds; rendering checks cover all four orientations, extreme dimensions, antialiasing and a clear panel interior. All 39 relevant settings/documentation tests and changed-file Ruff pass. Local screenshot evidence stays private pending review; headset validation is pending.

## Native Konsole from the dashboard

`DASHBOARD_NATIVE_APPS='konsole'` leaves Konsole picked from SteamVR's **+** menu on SteamVR's original/native launch path even while other dashboard apps route into Frametop. It changes where new windows open, not their distribution: Konsole in Frametop already runs on the SteamOS host, not Fedora. The setting is checked per launch, matches exact executable basenames and preserves other apps' routing. Tests cover executable paths, simple environment wrappers, argument false positives, multiple exceptions and preserving the original command line. Existing windows are not moved. See [Floating windows](floating-windows.md) for configuration details.

## Steam PIN access protection

Experimental, opt-in `STEAM_PIN_LOCK=1` keeps Frametop's desktop, floating windows and input inaccessible when Steam's six-digit PIN is active or the observer's evidence is unknown/stale. Apps and unsaved work remain running. The independent lease expires after 750 ms and detects suspend. The observer is strictly passive: Steam alone locks, unlocks and presents its PIN UI. Protected mode requires the screens backend and disables remote serving and notification forwarding for the whole session. Audio and background jobs continue. This protects the locked-headset interface, not against malicious same-user software. See [Steam PIN protection](steam-pin-lock.md) for limitations and validation requirements.

**Cold-boot regression and correction.** The relaxed policy that trusted a fresh loaded-settings/inactive snapshot was disproven on a real cold boot. The wearer briefly saw Frametop before Steam's PIN screen; the guard journal recorded `unlocked (steam-unlocked)` at boot +48.8 s and `locked (steam-locked)` at +49.7 s, about a 0.9 s authorization window. A fixed startup delay would not make those flags an authentication-completed signal. The current correction requires each new Steam UI session with PIN configured to show and dismiss a mandatory lock before inactive flags permit access. Private `/run/user/UID/frametop-pin-proof` retains boot-ID, UI-generation and suspend-clock-bound historical evidence so a warm guard restart can recover without another cycle, but never overrides a locked, stale, failed or inconsistent fresh query. First installation into an already-unlocked session has no history: use one normal Steam lock/unlock cycle. No-PIN initialized sessions remain accessible and create no proof. There is no fixed startup delay and Frametop never requests a prompt.

The correction passes 53 PIN tests and targeted host tests plus Ruff, but it has not yet been loaded into the live guard or retested on a cold boot. Until that fresh hardware test, do not rely on it to conceal the desktop right after a boot.

The clean contribution started at `4b4fa17` on `feat/steam-pin-lock` and is published in [PR #95](https://github.com/Frametop/frametop/pull/95). Upstream has since incorporated the initial PIN revisions; the local clean branch is now rebased onto upstream `0052ea54` at `ff00f666` and contains only the cold-boot correction plus its tests and documentation updates. Personal `main` carries the same correction alongside the fork customizations. Neither rebased branch has been pushed yet. Final passive ARM64 image builds passed on the earlier revisions for clean commit `2096e06` (image `86ae775d6fd1`) and customized integration `ee168c7` (image `8ff09d5a5f43`); two real Steam PIN cycles initially validated detection and the gate eventually grew to 53 offline tests. Available native checks and the personal integration's resize/drag/PIN checks passed, with baseline/input-fixture limitations documented in the guide.

Installed integrated commit `355089b` from the source checkout using its own build scripts, with `STEAM_PIN_LOCK=1` and the guard unit installed through the shared installer helper. The wearer approved the one-time desktop/input/keyboard restart; SteamVR remained running. The live compositor and keyboard hashes matched the new builds. The guard reported locked, then unlocked after the wearer authenticated; readbacks reported the desktop screen and controls visible. The initially missing screen was behind the wearer at its saved position; bringing screen 1 in front resolved that without a restart.

The wearer then opened KWrite with unsaved text and completed another real Steam PIN lock/unlock cycle. They confirmed Frametop disappeared while locked, returned after unlock, and retained the unsaved text. KWrite, nested KWin and the compositor kept the same processes. This passes the basic visual/app-preservation check; input-blocking, auxiliary panels, timing, observer/UI failure, boot and suspend/resume still need hardware validation. No screenshots were taken. The separate upstream PR will explicitly list those gaps rather than claim complete validation.

The subsequent floating-window cycle exposed repeated PIN prompts in the initial active-recovery implementation. While locked, readbacks confirmed no Frametop overlays visible and all baseline processes alive; Full Keyboard was not visible before that test, so its concealment remains unvalidated. A monitored repeat showed a clean cycle but did not establish the earlier failure's exact cause. At the wearer's request, clean-branch fix `c3f50e4` (integrated as `c36f954`) removes all lock requests and adds fixed diagnostic reason codes. It passes 35 PIN tests and 78 targeted host-side tests, plus changed-file Ruff. With explicit approval, only the guard was restarted to load this revision. It correctly reported unknown/awaiting-observed-lock and hid every Frametop panel without creating a Steam PIN prompt. The wearer then used Steam's enabled PIN-on-wake flow by sleeping/waking with the headset power button and confirmed it worked. Logs showed unknown/observation-gap-or-suspend → locked → unlocked-after-observed-lock, and the original KWrite, KWin, compositor and keyboard processes remained alive. This validates passive recovery through that normal sleep/wake cycle; cold boot, prolonged suspend and other failure/input cases remain pending. No desktop/app restart was needed.

A later passive cycle verified Full Keyboard and floating KWrite were visible beforehand, then all Frametop panels were hidden while denied. The wearer confirmed the desktop and floating window returned after unlock; Full Keyboard stayed dismissed, which the wearer accepted. Reopening and typing afterward has not yet been explicitly verified. Sequential gate/overlay queries are not an atomic latency measurement.

Follow-up validation: the wearer confirmed Full Keyboard typing recovery in another app, then confirmed normal summon/interaction attempts during the Steam PIN lock did not reveal Frametop or cause unexpected edits after unlock. A guard-stop test showed the lease denied access, every Frametop panel hidden and compositor/KWin/keyboard processes unchanged.

The verification history above records earlier revisions. The 2026-11-11 cold-boot regression invalidated the relaxed fresh-state policy described in the final paragraph; those tests validate lock/unlock concealment, passivity and app preservation, not startup safety of the replacement boot/UI-bound history implementation.

At the wearer's request, clean fix `8200793` (integrated as `029cbad`) replaced the observed-lock latch with fresh current-state classification. The old extra lock cycle was a conservative assumption from Steam initialization code, not a reproduced case of loaded-settings/inactive state during unauthenticated boot. The revision passes 37 PIN tests and 80 targeted host tests plus Ruff. A guard-only restart immediately restored unlocked status and visible desktop/floating-window readbacks without a PIN prompt, preserving the original processes; the wearer confirmed it looked correct. Full ARM64 builds passed for clean `0aa2769` (image `a2874f56e04b`) and customized `da5f5d0` (image `33f1701aaabc`), with only documentation changed afterward. This follow-up was published to `firtoz/main` and PR #95, and was later found unsafe on cold boot as described above.

### Remote-desktop architecture divergence

The personal setup will use a separate project to manage VNC hosting, clients, authentication and connections rather than build that experiment into Frametop. This is an architectural direction, not a newly implemented VNC stack in this fork. The Steam PIN contribution remains independent and contains no experiment-specific integration or configuration.

The earlier publication hold was lifted: the isolated PIN work is published as regular [PR #95](https://github.com/Frametop/frametop/pull/95), with its remaining validation gaps documented, and the same feature is integrated into `firtoz/main`. Protected mode still refuses Frametop's built-in remote capture/serving for the whole session. An external server capturing this desktop must independently block capture and input while locked; moving it to another project does not make the VR gate protect its stream. Keep any future project-specific integration and this divergence note out of the upstream PIN branch.

## Branch workflow

Steam PIN work is validated in a separate clean contribution worktree, so the upstream branch contains none of the fork's unrelated resize controls, drag-bar changes, native-dashboard routing or fork-only documentation.

- **`origin`** points to `firtoz/frametop`; it is the default push destination.
- **`main`** integrates the personal customizations and this log. Never submit it wholesale to upstream.
- **`upstream`** points to `Frametop/frametop`; its push URL is deliberately disabled.
- **`upstream-main`** tracks upstream's clean `main` and has a matching branch on the fork. Update it by fast-forwarding, not by adding personal commits.
- **PR branches** start from the clean tracking branch and contain only the relevant feature/fix. The personal README notice, this log and fork-specific agent instructions stay out of upstream PRs.

Periodically fetch upstream and update the tracking branch, then integrate those changes into personal `main`. Rebasing an already published `main` rewrites history and needs explicit approval and a guarded `--force-with-lease` push; merging is the non-rewriting alternative. After a PR merges, check whether its local commits can be dropped during the next rebase.

The generic installer/updater in the upstream README targets upstream. Do not use it as an update mechanism for this customized branch without checking what it will replace.

## Maintaining this log

For every new customization, add or update its entry, behavior summary, configuration location, upstream PR link and validation notes. Link approved screenshots where useful. Keep entries when their PR merges, marking them as integrated rather than silently losing the history. Keep fork-only documentation separate from contribution branches.
