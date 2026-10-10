# Releasing

For maintainers. A "release" is a version bump plus a GitHub Release that carries the installers. It exists so the app's **Settings → App Updates** has something to compare the installed version against. The repository's `docs/releasing.md` is the source this page condenses.

## Cut a release

1. Make sure `main` is up to date and your working tree is clean.
2. Bump and tag locally:
   ```bash
   scripts/release.sh X.Y.Z
   ```
   This edits `version` in `pyproject.toml`, commits, and tags `vX.Y.Z`. It does **not** push. Pushing a tag is a real, world-visible publish action, so it's a deliberate separate step.
3. Review the commit and tag, then publish:
   ```bash
   git push origin main
   git push origin vX.Y.Z
   ```

Pushing the tag triggers `.github/workflows/release.yml`, which builds the Linux `.deb`/`.rpm` (`package-linux.yml`), the Windows installer (`package-windows.yml`) and the macOS `.dmg` (`package-macos.yml`), then publishes a GitHub Release with auto-generated notes (commits since the previous tag) and the packages attached.

## Pre-releases

`scripts/release.sh X.Y.Z-beta.N` (or `-alpha`, `-rc`, `-pre`, `-preview`, each with an optional number) works the same way. `release.yml` sees the `-` in the tag and marks the Release as a **pre-release**: real packages are built and uploaded, but GitHub's "latest release" API, which the in-app updater reads, ignores it. So a pre-release is only offered to people who tick **Include pre-release (beta) updates**. The `-` separator specifically is required so that check stays reliable.

### When to cut a beta

Only when explicitly asked, not by reflex on every PR. When you do, cut it **from the PR's own branch, before merging**:

```bash
git checkout <pr-branch>
scripts/release.sh X.Y.Z-beta.N+1
git push origin <pr-branch>
git push origin vX.Y.Z-beta.N+1
```

Install the result and confirm it works, especially for anything touching packaging or app launch, then merge. If it fails, fix and cut another beta from the same branch; `main` never carries an unverified version. Afterwards **delete the beta** so it doesn't linger:

```bash
gh release delete vX.Y.Z-beta.N+1 --yes
git push origin --delete vX.Y.Z-beta.N+1
```

This process exists because a real installer build once shipped an unlaunchable Windows app and a broken pre-release wheel name, and neither was catchable by the test suite; only an actual build-and-install found them.

## Windows packages

`packaging/windows/build.ps1` bundles Python's official **embeddable** distribution (a plain, unmodified interpreter, not a frozen binary) with the app and its dependencies `pip install`ed in, then wraps it with [Inno Setup](https://jrsoftware.org/isinfo.php) (`it-toolbox.iss`) into `it-toolbox-X.Y.Z-setup.exe`. The shortcut and post-install launch run `{app}\pythonw.exe -m it_toolbox`; the installer wipes the install folder before copying (so old versions' metadata never lingers) and relaunches the app after an update. `package-windows.yml` can also be run manually with no release side effect:

```bash
gh workflow run package-windows.yml --ref <branch-name>
```

Then download the `windows-installer` artifact from that run to test a packaging change before it touches a real release.

## macOS packages

`packaging/macos/build.sh` builds an Apple Silicon (arm64) `IT Toolbox.app` inside a drag-to-Applications `.dmg`, on the same idea as the Windows installer. It bundles a pinned, checksummed [python-build-standalone](https://github.com/astral-sh/python-build-standalone) CPython with the app and its dependencies `pip install`ed in, under `Contents/Resources/python/`. A plain venv won't do here because it only symlinks a system Python. The launcher (`packaging/macos/launcher.sh`) borrows the login shell's `PATH` so Homebrew tools are visible to a Finder launch. Bump the Python version deliberately (`PY_VERSION`, `PBS_RELEASE`, `PBS_SHA256` at the top of the script), in step with `build.ps1`.

- **Only the Qt the app uses is kept.** PySide6-Addons, unused bindings, QML/Quick and the Qt dev tools are removed. So is any Qt framework nothing links to (checked with `otool -L`). Binaries are thinned to arm64. This keeps the `.dmg` around 95 MB rather than ~590 MB. If the app starts importing a new Qt module, add it to `KEEP_BINDINGS` in `build.sh`.
- **Ad-hoc signed** (`codesign --sign -`), because Apple Silicon won't run unsigned code. It has no Developer ID or notarization, so users must approve the first launch (see [Installation](Installation#macos-dmg)). Updates installed in-app aren't affected.
- **FreeRDP isn't bundled**; users `brew install freerdp`.

`package-macos.yml` runs the script on a `macos-14` runner, then `packaging/macos/smoke_test.sh`. The smoke test verifies the signature, imports every native-extension dependency through the bundled interpreter, checks the SVG plugin survived, and launches the app headless, requiring it to still be running after 10 seconds. It also runs on PRs touching `packaging/macos/`, and manually:

```bash
gh workflow run package-macos.yml --ref <branch-name>
```

Then download the `macos-dmg` artifact from that run.

## Linux packages

`packaging/linux/build.sh` vendors a full venv at its final path (`/usr/share/it-toolbox/venv`) and wraps it with [`fpm`](https://github.com/jordansissel/fpm), adding a `/usr/bin/it-toolbox` wrapper, a `.desktop` entry and the icon. The venv's interpreter is a symlink to the **system** `python3`, so each package is tied to one exact Python minor version, which means the `.deb` must be built on Debian/Ubuntu (`build.sh deb`) and the `.rpm` on Fedora (`build.sh rpm`). `package-linux.yml` runs both as separate jobs (Ubuntu runner; a pinned `fedora:NN` container, which must be bumped deliberately when Fedora moves Python). It needs `python3`, `fpm`, `rpm` and `sudo`, and writes to real `/usr/share`, so run it only on a disposable machine.

## Version strings

A pre-release tag like `0.3.0-beta.1` becomes `0.3.0b1` in the wheel filename (PEP 440), and RPM's `Version` field rejects `-`. Both build scripts already handle this by globbing for the real wheel filename and substituting `~` for `-` in package versions. If a future pre-release build fails in CI, check those two spots first.

## Windows update testing checklist

Run this on a real Windows machine for each beta: install, launch from the Start Menu, check the icon and the version in Settings → App Updates, then exercise the in-app update loop itself (tick pre-release updates → Check → Download & Install → UAC → new version relaunches). The history of what this has caught is in [Troubleshooting](Troubleshooting#windows).

## WSL rootfs releases (Windows Linux tools)

On Windows, QEMU/libvirt and SPICE run in an app-managed WSL distro whose root filesystem is published **separately** from app releases, on its own `wsl-rootfs-<N>` tags (`wsl-rootfs-1` is the current one). Cut a new one only when `src/it_toolbox/core/linux_tools.py` gains a package or the Debian base needs refreshing:

1. Bump `ROOTFS_VERSION` in `src/it_toolbox/core/wsl_distro.py` to N in the same PR as the registry change. `package-wsl.yml` builds and smoke-tests the image on that PR.
2. After merging, tag and push: `git tag wsl-rootfs-N && git push origin wsl-rootfs-N`. The workflow publishes `it-toolbox-wsl-rootfs-N.tar.gz` and its `.sha256` as a pre-release that's never marked latest, so the app's update checker ignores it.
3. Publish the rootfs **before** the app release that expects it: an app with `ROOTFS_VERSION = N` downloads `wsl-rootfs-N` as soon as a user clicks *Set Up / Update Linux Tools*.

To build it locally: `packaging/wsl/build.sh N` (podman or docker); the output lands in `dist/wsl/`.

## Release notes for betas

GitHub's auto-generated notes only list merged PRs, and betas are usually built from branches that haven't merged yet. After a beta build, rewrite its release notes by hand so they describe what's actually in it.
