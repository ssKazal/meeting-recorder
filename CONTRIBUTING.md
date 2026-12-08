# Contributing

Thanks for taking the time to contribute! This is a small, dependency-light project — it should
take about five minutes to get running.

## Quick start

```bash
git clone https://github.com/ssKazal/meeting-recorder.git
cd meeting-recorder

sudo apt install python3-gi gir1.2-gtk-3.0 gir1.2-notify-0.7 \
                 gir1.2-appindicator3-0.1 ffmpeg pulseaudio-utils \
                 x11-utils x11-xserver-utils

python3 -m meeting_recorder run -v      # run the detector from source
python3 tests/run_tests.py              # run the tests
```

There is **nothing to `pip install`**. The app runs on the system `python3` with the distro's
PyGObject, and the tests use a tiny zero-dependency runner — no pytest, no virtualenv.

> **You need an X11 session** to exercise recording (`echo $XDG_SESSION_TYPE` must print `x11`).
> The unit tests themselves run fine headless.

If you have the package installed, stop it first so two daemons don't fight over the same
notification and tray: `meeting-recorder stop`.

## Tests

```bash
python3 tests/run_tests.py     # all tests, ~1 second
```

Every test must pass before a PR is merged; CI runs the same command.

The test surface is deliberately the **pure functions** — command construction, stream parsing,
allowlist matching, debounce logic, geometry. Anything touching ffmpeg, GTK or D-Bus lives at the
edges and is exercised by hand. If you add logic, add it as a pure function so it can be tested.

## Architecture — read this before changing the recorder

[`CLAUDE.md`](CLAUDE.md) documents the design and, importantly, **why** it is the way it is. The
short version:

- **Detection** = a known app holding a microphone capture stream (`pactl`), with a debounce.
  Monitor-only streams (music players) are ignored on purpose.
- **Recording is two-stage.** Live capture writes video + *unprocessed* mic/system tracks; a
  finalize pass then denoises, loudness-normalizes each source, mixes, and stream-copies the video.

Two hard-won rules, both with a real bug behind them:

1. **Never put audio filters in the live capture path.** `loudnorm` buffers ~3s, which silently
   truncated the last ~3 seconds of every recording and made a clean pause boundary impossible.
2. **Pause must end a segment, not freeze the process.** `SIGSTOP` looks like it works but the input
   queues keep buffering, so the paused span gets encoded on resume.

Keep `-tune zerolatency` and `-thread_queue_size` on the capture command — without them a busy
encoder starves `x11grab` and the first few seconds are a frozen black screen.

## Pull requests

1. Branch from `main`.
2. Keep the change focused; match the surrounding style (type hints, short docstrings, comments that
   explain *why* rather than *what*).
3. Run `python3 tests/run_tests.py`.
4. If you changed recording or detection behaviour, **verify it for real** — record a short clip and
   check the duration and audio, don't rely on tests alone.
5. Update `README.md` / `CHANGELOG.md` (under an `Unreleased` heading) if behaviour changed.

## Reporting bugs

Please use the issue templates — they ask for `XDG_SESSION_TYPE`, your distro and the service log,
which is almost always what's needed. The single most common report is **"black screen / nothing
records" on a Wayland session**, which this release does not support yet.

Useful diagnostics to include:

```bash
meeting-recorder status              # service state + detected capture streams
journalctl --user -u meeting-recorder -n 50 --no-pager
echo $XDG_SESSION_TYPE               # must be x11
```

## Good first issues

- **Wayland support** (the big one) — screen capture via the PipeWire portal instead of `x11grab`.
- Follow a window when it moves during window-capture mode.
- Show finalize progress in the notification.
- More apps in the default allowlist.

## Releasing (maintainers)

Releases are built and published by CI when a version tag is pushed. **Never create a release by hand
in the GitHub UI** — see [What not to do](#what-not-to-do).

The order matters: the version bump has to be **on `main` before the tag is pushed**, because CI
refuses a tag whose commit still carries the old version.

### 1. Prepare the release commit (on `develop`)

Bump the version everywhere it appears — CI checks that they agree:

| File | Change |
|------|--------|
| `meeting_recorder/__init__.py` | `__version__ = "X.Y.Z"` |
| `pyproject.toml` | `version = "X.Y.Z"` |
| `README.md` | the version badge, and the `meeting-recorder_X.Y.Z_all.deb` install line |
| `packaging/meeting-recorder.1` | the `.TH` line: version and month |
| `CHANGELOG.md` | rename `## [Unreleased]` to `## [X.Y.Z] — YYYY-MM-DD`, and add the `[X.Y.Z]:` link at the bottom |
| `debian/changelog` | a new entry at the top |

`git grep -n "<old version>"` should then only find it in `CHANGELOG.md` and `debian/changelog`.

```bash
python3 tests/run_tests.py
./packaging/build-deb.sh          # must produce dist/meeting-recorder_X.Y.Z_all.deb
git commit -am "Release X.Y.Z"
git push origin develop
```

### 2. Merge it into `main`

Open a pull request `develop` → `main` and **merge it** — opening it is not enough. Then:

```bash
git switch main && git pull
grep __version__ meeting_recorder/__init__.py   # must print "X.Y.Z"
```

If it still prints the old version, the merge has not happened: stop here.

### 3. Tag `main` and push the tag

```bash
git tag -a vX.Y.Z -m "vX.Y.Z"
git push origin vX.Y.Z
```

That runs [`.github/workflows/release.yml`](.github/workflows/release.yml), which:

1. checks the tag matches `__version__`,
2. runs the tests, builds the `.deb` and test-installs it,
3. assembles the release notes from this version's `CHANGELOG.md` section plus
   [`.github/release-footer.md`](.github/release-footer.md) (the *Install* section),
4. publishes the GitHub Release — titled with the bare tag, `vX.Y.Z` — with the `.deb` attached,
5. calls [`apt-repo.yml`](.github/workflows/apt-repo.yml) to publish the package to the APT repository.

Follow it in the **Actions** tab.

### What not to do

- **Don't create or publish the release in the GitHub UI.** A hand-made release has no `.deb`, no
  *Install* section, and only whatever notes were pasted in. Publishing it also starts `apt-repo.yml`
  on its own, which builds whatever the tag points at.
- **Don't tag before the release commit is merged into `main`.** The tag lands on the old version
  and CI fails at *Check the tag matches the source version*.

### Fixing a tag that went out wrong

If CI failed at *Check the tag matches the source version* (or *Check the built version matches the
tag*), the tag is on the wrong commit. Delete it on GitHub and locally:

```bash
git push origin :refs/tags/vX.Y.Z
git tag -d vX.Y.Z
```

If a release was created for that tag, delete it on the **Releases** page too — deleting only the
tag leaves the release behind as a draft. Then redo steps 2 and 3.

## License

By contributing you agree that your contributions are licensed under the [MIT License](LICENSE).
