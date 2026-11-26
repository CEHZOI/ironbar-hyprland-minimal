# Pinned Hyprland 0.57 compatibility build

These are the existing local fixes used by the installed panel. They target
Ironbar commit `ecc4163b2aea234c0bc87a16965887aa4c58806d` and the published
`hyprland 0.4.0-beta.3` crate, not an arbitrary upstream master.

- `hyprland-rs-057.patch`: accepts opaque workspace addresses when JSON lacks
  numeric `id`, shares process-local handles between JSON and v2 events, and
  tests named/numeric/empty workspaces and an event sequence. Empty special
  workspace has handle zero. Handles are never compositor workspace IDs.
- `ironbar-hyprland-057.patch`: matches workspaces by handle, refreshes focus
  on monitor changes, and dispatches named workspaces by their actual address.
  Lua strings use three-digit decimal escapes.
- `ironbar-focused-icon.patch`: hides the disabled title label immediately,
  preventing temporary displacement of the centre icon after startup.

Without the address fixes, the old client rejects named workspace JSON with
`missing field id`; an opaque v2 address can also terminate its event listener
with an integer parsing error. Changing CSS to `.active` does not fix this:
the correct workspace selector is `.workspaces .item.focused`.

The patches were originally exercised on Hyprland 0.57.0. The current audit
observed the installed patched package on 0.57.2; see [AUDIT.md](../AUDIT.md)
for exactly what was repeated, and which interactive checks remain manual.

## Arch package

`PKGBUILD` pins the source commit, crate checksum and patch checksums.
Build in a separate directory, never in the active configuration directory:

```sh
builddir=$(mktemp -d /tmp/ironbar-hypr057.XXXXXX)
cp patches/PKGBUILD patches/*.patch "$builddir/"
cd "$builddir"
makepkg
```

The build uses `cargo --locked --offline` and requires an already populated
Cargo cache for the pinned lockfile. On a fresh cache, after makepkg has
downloaded sources and run `prepare()` (e.g. `makepkg --nobuild`), fetch the
locked dependencies explicitly, then rerun `makepkg`:

```sh
cd "$builddir/src/ironbar"
cargo fetch --locked \
  --config "patch.crates-io.hyprland.path=\"$builddir/src/hyprland-0.4.0-beta.3\""
cd "$builddir"
makepkg
```

`prepare()` adjusts only the pinned crate's lockfile entry for a local path
patch. Other dependency versions stay locked. The `check()` step runs three
address compatibility tests. Installing the resulting package is a separate
system change; review the PKGBUILD and use your normal package installation
workflow. No binary package or machine-specific build cache is published here.

This is a narrow compatibility adaptation of the old numeric API. Reassess it
when switching to an upstream client that supports Hyprland's address API.
