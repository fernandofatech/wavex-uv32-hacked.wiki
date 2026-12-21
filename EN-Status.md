# Test status

What each version has been through. "On a radio" means a UV-32 flashed over the cable with `tools/wx.py`.

| Version | Base | How it was tested |
| --- | --- | --- |
| hx3 (hx-9.2.1) | WaveX 9.0 | **yes, on a radio** |
| hx2 (hx-9.1.1) | WaveX 9.0 | **yes, on a radio** |
| hx1 (hx-9.0.1) | WaveX 9.0 | **yes, on a radio** |

## Site tools

| Tool | State |
| --- | --- |
| Browser installer (backup, install, voice, Studio) | **tested on a radio** |
| Channel editor: read, edit, export | tested on a computer (Node tests against `wx.py`) |
| Channel editor: write to the radio | **tested on a radio** (the same path as `wx.py channels`) |
| Satellites: work out and write to the radio | **tested on a radio** (the page's image, written with the same routine, read back identical) |

## CI

Every push to the `hacked` branch builds the firmware and publishes the site. The badges below come straight from GitHub Actions.

[![Build](https://github.com/fernandofatech/wavex-uv32-hacked/actions/workflows/build.yml/badge.svg?branch=hacked)](https://github.com/fernandofatech/wavex-uv32-hacked/actions/workflows/build.yml) [![Pages](https://github.com/fernandofatech/wavex-uv32-hacked/actions/workflows/pages.yml/badge.svg?branch=hacked)](https://github.com/fernandofatech/wavex-uv32-hacked/actions/workflows/pages.yml)

Found a problem? Open an [issue](https://github.com/fernandofatech/wavex-uv32-hacked/issues) with the version shown in Settings.
