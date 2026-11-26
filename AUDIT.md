# Configuration audit — 2026-11-26

## Scope and preservation

The active configuration directory resolves through the user's Ironbar config
symlink into a larger dotfiles repository. Its remote is a different project.
That working tree contains unrelated Hyprland, Quickshell and Polybar changes;
none were staged, reverted or included here. The three compatibility patches,
PKGBUILD and their original diagnostic notes were untracked locally and have
been preserved. No applicable `AGENTS.md` was found in the source ancestors or
the destination checkout.

Publication was prepared in a separate clone of this repository, based on
`main` at `7e66773d3dd3673a29e5a9b85f804421e3f5b725`.
`config.json` already matched the active configuration as parsed JSON; only
blank lines/trailing whitespace differed. Published `style.css` and `themes/main/colors.css` match the active stylesheets
apart from removing their trailing blank lines. The three patch
files and PKGBUILD also match their local originals. Runtime behaviour and
appearance were not changed during this audit.

## Confirmed publication problems and corrections

Locations in this table refer to the pre-audit destination commit unless a
new file is explicitly named. These are publication problems; no additional
failure in the active configuration was established.

| Location | Evidence / consequence | Reproduction | Correction |
| --- | --- | --- | --- |
| `style.css:1–398` | Published CSS was older than the active stylesheet, contained unsupported GTK `max-height` and `gap`, two unitless margins, broad `.focused *` styling and stale calendar selectors. Installing it loses the already working styling fixes. | Compare against active CSS; load the old CSS with GTK 4.24.1 `Gtk.CssProvider` and collect `parsing-error` diagnostics. | Publish the active stylesheet, trimming only its trailing blank line. |
| Missing `themes/main/colors.css`; `README.md`, Installation | The current stylesheet imports a separate palette. The old install instructions copied only config and the top-level stylesheet, so applying them to the current CSS leaves an unresolved import and named colours. | Copy only those two active files to an empty directory and load its CSS. | Include the palette and copy its directory in the installation steps. |
| `README.md`, Requirements / Tested on; missing `patches/` | The generic Ironbar 0.19.x claim omitted the compatibility fixes required by this pinned client for opaque Hyprland 0.57 workspace addresses. A clean installation could reject JSON or stop processing events. | With the old client, deserialize workspace JSON without `id`, or feed `createworkspacev2>>home,~` into its old numeric event parser. The included tests exercise these cases on the patched crate. | Preserve the pinned PKGBUILD and all three existing patches; document exact installed versions and the offline-cache prerequisite. |
| `ironbar.png`; README desktop preview | The old full-desktop screenshot exposed a local account/host label and machine details; it also showed older software. | Open the image. | Remove it from the current tree and replace the panel preview with a current panel-only capture. Prior Git history is retained. |

## Static and source checks

- JSON parses, and the installed Ironbar accepts the published config with
  `-vv -c config.json` (exit 0). The battery shell expression passes `sh -n`;
  PKGBUILD passes `bash -n`, and its embedded Python parses.
- GTK 4.24.1 `Gtk.CssProvider.load_from_path` loads both the active and staged
  stylesheets with zero `parsing-error` diagnostics, including the import.
- Runtime dependencies used here are present: installed Ironbar, GTK,
  gtk4-layer-shell, shell/core utilities, the font resolved by `fc-match`,
  Hyprland IPC and D-Bus. Configuration/CSS are readable regular files;
  there are no runtime script files needing executable permission. PKGBUILD
  is sourced by makepkg and does not need executable permission.
- Existing patches apply cleanly via the actual PKGBUILD `prepare()` to fresh
  copies of the pinned source and crate. Their SHA256 values match PKGBUILD.
  Three address compatibility unit tests pass with the pinned lockfile,
  `--locked --offline`, and the local crate override.
- `cargo check --locked --offline` passes for the patched Ironbar with default
  features. This is a compile check, not a new release package build. Warnings:
  source archives have no Git metadata for vergen; upstream declares an unused
  optional `lua-src` dependency. The PKGBUILD supplies vergen metadata itself.
- Source inspection: workspace buttons call the compositor client; patched
  named dispatch uses the actual address and escaped Lua strings. Keyboard
  click requests the next main-keyboard layout. Clock/battery buttons toggle
  their built-in popups. Tray uses its built-in D-Bus actions. No custom click
  commands or scroll commands are configured.
- Workspaces/layout use a shared Hyprland event listener; the focused app uses
  Wayland toplevel events; tray and battery use D-Bus subscriptions. The clock
  wakes each second because its popup format includes seconds. The only shell
  polling command is the bounded battery presence check every 5000 ms. It is
  sequential and has no detached children or network calls.
- The existing address table retains previously seen opaque addresses for the
  lifetime of the process. This is an intentional compatibility tradeoff;
  unbounded workspace churn is a possible long-run growth scenario, not an
  observed resource leak in this audit.
- Only selected config, theme, patch, documentation and panel-preview files are
  published. No backup stylesheet, logs, build outputs, absolute home paths,
  credentials or diagnostic process/window dumps are included. Commit author
  metadata uses the public GitHub noreply address. Existing repository history
  has not been rewritten.

## Checks against the running panel

These observations were made in the actual session, independently of static
validation. The panel was not restarted or instrumented.

- One `/usr/bin/ironbar` process uses the active config path. Installed package
  is `ironbar-git 0.19.1.r16.gecc4163-2`, binary reports `0.20.0-pre`;
  `pacman -Qkk` reports 20 files, zero altered files.
- Hyprland reports 0.57.2. Its workspace JSON includes named address `home`,
  display name `~`, without a numeric ID. The active startup entry uses the
  same config path as the running process.
- `ironbar ping` returns `ok`. Hyprland reports one 1920×41 Ironbar layer on
  the available output. The panel-only capture visibly contains workspace
  buttons, one white focus underline, centre icon, `us`, tray and clock.
  The battery is hidden on this machine with no BAT entries.
- Four samples spaced five seconds apart show 44 file descriptors, 31 threads
  and no persistent child processes. One process still exists and IPC responds
  afterward. This short observation cannot rule out intermittent or long-run
  leaks, hangs or reload-related issues.
- Today's existing log contains two `Unable to locate client` errors in the
  urgent-window handler and one tray `IconPixmap` property warning. No current
  listener termination or CSS parser failure appears there. The former can
  arise when an event's window disappears before the follow-up client query;
  the log alone does not establish that cause or a reproducible config bug.
  These messages were not suppressed or patched speculatively.

## Manual verification still required

The following checks were documented in the earlier local diagnostics, but
were **not repeated interactively in this audit**:

- Click `1 → 5 → ~ → 1`; confirm exactly one focused underline and that `~`
  reaches the existing `home` workspace without creating another named `~`.
- Create and delete a temporary named workspace, then switch again; confirm
  the event listener and keyboard layout indicator remain responsive.
- Click the layout indicator `us → ru → us`; verify typing uses that layout.
- Open/close the clock popup, navigate months/days with the actual input
  devices, check text contrast, seconds updates and closing outside the popup.
- Right-click each tray icon; verify menu refresh, selection and application
  actions. Exercise primary actions and confirm expected scroll behaviour.
- Check the centre icon on an empty workspace and immediately after an Ironbar
  restart. Check hover/focus styling with the pointer.
- Test a physical battery, charging changes and battery popup on suitable
  hardware; test multiple monitors, output hotplug and monitor focus changes.
- For leak/race assurance, exercise repeated popup cycles, layout/workspace
  churn and config reloads over a longer session while monitoring resources.

These are coverage limits, not confirmed failures. No cosmetic redesign or
speculative upstream refactor was made.
