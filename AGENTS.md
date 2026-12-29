# AGENTS.md: Elgato Video Capture V2 on Linux

## What this project is

Makes the Elgato Video Capture V2 (USB `0fd9:0037`, Conexant cx231xx) usable on Linux without frame
tearing and with low latency: a patched out-of-tree `cx231xx` kernel module (it programs the
decoder's horizontal time-lock loop, behind `elgato_htl=2`), a GStreamer viewer, a headless
recorder, OBS setup and diagnostics. The repo is public on GitHub.

Layout (see the README's "What is here"): `bin/` launchers, `libexec/` Python engines, `lib/`
shared shell helpers (`lib/elgato-distro.sh` holds every per-distribution package name and path),
`driver/cx231xx/` the patched driver, `driver/patches/` every deviation from the stock kernel
tree, `etc/` udev, modprobe, modules-load and WirePlumber configuration, `tools/htl-ab` an A/B
test that needs root, `OBS.md` the OBS guide.

## Install, run and remove

```sh
./install.sh             # build + install the driver, rules and launchers (-y: no prompts)
./install.sh --no-driver # rules and launchers only; --no-share skips v4l2loopback
elgato-viewer            # play;  elgato-viewer --verify  measures frame integrity
elgato-record -t 2h      # record without a display
./uninstall.sh           # everything; --keep-driver keeps the module
```

## Conventions

- **Run `install.sh` and `uninstall.sh` as an ordinary user, never with sudo.** Both refuse to run
  as root and escalate only the steps that need it.
- **Installing loads a kernel module.** It taints the kernel and writes decoder registers on the
  device; a bad setting can leave the chip silent until `elgato-viewer --reset`. Only install or
  load the module when the owner asks.
- **Driver provenance:** `driver/cx231xx/` is mainline `cx231xx` from stable 6.18.45, verbatim,
  plus the patches. Every change to the driver goes in as a separate patch in `driver/patches/`
  with its rationale, and the original SPDX tags and copyright notices stay intact. Patches 0005
  and 0006 are retired experiments and stay off by default.
- **Distributions:** never hard-code one distribution. Package names, root escalation and module
  paths are decided at run time in `lib/elgato-distro.sh`; the package manager is found by looking
  for it, not by reading an ID.
- **The headless path never imports GTK** (`elgato-record` must run over SSH with no display).
- **Claims are measured, not assumed.** Keep the README's measurements and caveats in step with
  the code (`--verify` has a known blind spot; `tools/htl-ab` power-cycles the card between
  settings).
- **Licence:** GPL-2.0-or-later; this project's own files carry
  `SPDX-License-Identifier: GPL-2.0-or-later`. "Elgato" is a Corsair trademark; the project is not
  affiliated with them.

## Shared rules (all of the owner's projects)

- **Do it now:** do what is asked for now. Do not move it to later, to the next release or to TODO.md unless the request says so; writing it in TODO.md is not doing it. If something really stops it, say so at once, in the first line of the reply, with the reason and one question. A guess about battery, time, cost or risk is not a reason: ask. A reported fault is a request to fix it. This lifts no other rule. Before saying "done", go through everything that was asked for and list first what is not done.
- **Git:** commit after each logical step and push straight after every commit.
- **No long dashes,** in any language: no em dash (U+2014), en dash (U+2013), figure dash (U+2012) or horizontal bar (U+2015). This covers code comments, commit messages, docs, game and UI text, letters and chat. Use a comma, colon, full stop or brackets instead, an ordinary hyphen (-) in compound words, and "to" / «til» or a hyphen in ranges (1990-1995). Only text that must match a real source exactly (real program output, a quoted title) keeps its dashes.
- **Words:** never use the Norwegian word «ærlig» in anything written in the owner's name.
- **Privacy:** never put the owner's name or e-mail address in a User-Agent or any request to an outside service; use a generic User-Agent. Secrets and test-account files are never printed, copied or committed.
- **Texts for the owner or sent in the owner's name:** everything in writing. No phone numbers or "call me" in letters, and never ask for a written reply (the recipients have no other way to reach the owner, so it is not mentioned at all). Only when a contact form demands a phone number, say that all contact is by e-mail only.
- **Writing for the owner:** short sentences, bullet lists, bold lead-ins.
- **Clean builds:** clean the build tree (old outputs and intermediate folders for that target) before every build that someone will run or test, and check that what you hand over is fresh, the expected version and the right variant. Never remove anything the build does not recreate (keystores, downloaded SDKs, third_party/).
- **Databases:** never write directly to a live database and never point a test suite at one. Live changes go only through owner-approved migrations and the project's scripts. One connection per script, no tight query loops.
