# This fork: resizable columns

This branch (`resizable-columns` on `defaultsettings/folio`) carries one change on
top of Omarchy's Folio: **in the column view, the line between columns can be
dragged to make every column wider or narrower**. Double-clicking the line resets
the width, and the width is remembered in `~/.config/folio/folio.conf`
(`columnWidth`, 0 = default).

An `omarchy update` (or a fresh Omarchy install) brings back the official
`folio` package and the feature disappears. Follow the steps below to put it
back. They are written so that a person or a coding agent can follow them.

## 0. Check whether upstream already has it

Upstream has open proposals for the same feature: omacom/folio PR #114 (shared
width, like this one), #314 and #329 (separate width per column), and issue
#378. If one of them has been merged and the installed Folio already lets you
drag column lines, **stop: there's nothing to do**.

```bash
pacman -Q folio
gh pr view 114 --repo omacom/folio --json state,mergedAt
gh pr view 314 --repo omacom/folio --json state,mergedAt
gh pr view 329 --repo omacom/folio --json state,mergedAt
```

## 1. Get the fork and update it to the newest Folio

```bash
cd ~/Work
[ -d folio ] || git clone https://github.com/defaultsettings/folio.git folio
cd folio
git remote get-url origin | grep -q omacom || git remote rename origin fork
git remote get-url origin >/dev/null 2>&1 || git remote add origin https://github.com/omacom/folio.git
git remote get-url fork  >/dev/null 2>&1 || git remote add fork https://github.com/defaultsettings/folio.git
git fetch origin --tags && git fetch fork
git switch resizable-columns 2>/dev/null || git switch -c resizable-columns fork/resizable-columns
git rebase origin/main
```

To match exactly what Omarchy ships, rebase onto the newest release tag
(`git tag --sort=-v:refname | head -1`, e.g. `v0.8.7`) instead of `origin/main`.

### If the rebase conflicts

The feature is one commit, **"Resize the columns by dragging the line between
them"**, touching four files. Here's what each part does, so that a conflict
can be fixed by hand:

- `src/Main.qml`: `property int columnWidth: 0` on the window, a
  `property alias columnWidth: win.columnWidth` in its `Settings { }` (next to
  `zoom`), and `rightPane.columnWidth = activePane.columnWidth` in
  `openSplit()`.
- `src/FolderPane.qml`: `property int columnWidth: host ? (host.columnWidth ?? 0) : 0`
  plus `onColumnWidthChanged` writing it back to the host (next to `zoom`). In the
  view `Loader`'s `onLoaded`, for the columns view:
  `item.baseWidth = Qt.binding(() => pane.columnWidth)` and
  `item.resized.connect(width => pane.columnWidth = width)`.
- `src/FolderColumns.qml`:
  - `baseWidth`, `signal resized(int width)`, and the limits 260 default,
    160 min, 900 max (before text scaling). `columnWidth`'s `preferred` uses
    `baseWidth` in place of the hard-coded 260.
  - `startResize / resizeTo / endResize / resetWidth` and a `resizing` flag.
    `onColumnStepChanged` skips `revealEnd` while `resizing` is set.
    `resizeTo` divides the pointer's movement by the number of columns
    between the viewport's leading edge and the line, so that the line stays
    under the pointer, then calls `setFrom(resizeAnchor * columnStep)`.
  - `Separator` is now a component with a `column` index and a 7 px
    `MouseArea` grip (`Qt.SplitHCursor`, `preventStealing`). The grip runs
    from -2 to +5 px, mirrored for RTL, so it stays clear of the scroll bar
    and still works after the last column. Each ancestor `Row` gets
    `required property int index` and `z: ancestors.count - index + 1`, so
    its grip sits above the next column. The separators are
    `Separator { column: ancestor.index }` and `Separator { column: trail.count }`.
- `tests/test_ui.cpp`: `columnsResizeByDraggingTheirEdge` drags the line
  after the current column, checks that the line moved with the pointer and
  that the width was saved, then double-clicks to reset.

If upstream has rewritten the column view so much that the commit no longer
fits, re-implement it from the description above.

## 2. Test

```bash
bin/test          # builds, then runs every test with QT_QPA_PLATFORM=offscreen
```

All suites must pass. To run only the feature's test:
`QT_QPA_PLATFORM=offscreen build/test_ui columnsResizeByDraggingTheirEdge`.
Try it by hand with `build/folio ~/Projects`: drag a column line, then
double-click it.

## 3. Build and install it as the system's Folio

Save this as `/tmp/folio-pkg/PKGBUILD`. It is Omarchy's own PKGBUILD
(`omacom/omarchy-pkgs`, `pkgbuilds/folio`), changed to build from the
checkout. If the dependencies in the official PKGBUILD have changed since
this was written, copy the new ones in.

```bash
# Folio built from a local checkout (FOLIO_SRC) rather than a release tarball.
pkgname=folio
pkgver=0
pkgrel=1
pkgdesc="Files: Omarchy's file manager (fork build: resizable columns)"
arch=('x86_64' 'aarch64')
url='https://github.com/defaultsettings/folio'
license=('MIT')
options=('!debug')
depends=(glib2 hicolor-icon-theme libarchive qt6-base qt6-declarative
         qt6-imageformats qt6-multimedia qt6-svg qt6-wayland xdg-utils zlib)
optdepends=(
  'qt6-webengine: PDF previews (Qt PDF)'
  'ffmpegthumbnailer: video thumbnails'
  'papers: PDF thumbnails'
  'poppler: PDF thumbnails without Papers'
  'glycin: HEIC, JPEG XL and other image thumbnails'
  'gvfs: browsing tailnet machines over SFTP'
  'tailscale: listing tailnet machines and Taildrop'
  'jq: the Tailscale plugin, which reads tailscale status with it'
  'dropbox-cli: Dropbox sync status and share links'
  'localsend: sharing with nearby devices'
  'xdg-terminal-exec: Open Terminal Here'
)
makedepends=(cmake gcc make git)
: "${FOLIO_SRC:=$HOME/Work/folio}"

pkgver() {
  cd "$FOLIO_SRC"
  git describe --long --tags --abbrev=7 | sed 's/^v//; s/\([^-]*-g\)/r\1/; s/-/./g'
}
build()   { cd "$FOLIO_SRC" && ./bin/build; }
package() { cd "$FOLIO_SRC" && DESTDIR="$pkgdir" cmake --install build; }
```

```bash
cd /tmp/folio-pkg && FOLIO_SRC=~/Work/folio makepkg -si
```

The version comes out like `0.8.7.r5.g131d393`. Pacman counts that as newer
than the release it's based on (0.8.7) and older than the next official one
(0.8.8). So the next `omarchy update` that ships a new Folio replaces this
build again. That's when to come back to this file. To keep the fork build
through updates, add `IgnorePkg = folio` to `/etc/pacman.conf`, but then
Folio gets no official updates until that line is removed.

## 4. Save the rebased branch

```bash
git push --force-with-lease fork resizable-columns
```
