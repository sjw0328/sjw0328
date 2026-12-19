<div align="center">

# Juwon Seo (sjw0328) · 서주원

**Student developer from South Korea who builds and runs the tools he needs**<br>
Planning, development, release and operation, all by one person. One rule: *simple is best.*

Python developer (OMEGA SYSTEMS). Author of **[pyi-doctor](https://github.com/sjw0328/pyi-doctor)** (PyInstaller build + antivirus false-positive diagnosis) and **[matchum](https://github.com/sjw0328/matchum)** (offline Korean spell checker for Python). Python Software Foundation Contributing Member.

[![Website](https://img.shields.io/badge/Website-juwonseo.pages.dev-111111?style=flat-square)](https://juwonseo.pages.dev/)
[![Profile](https://img.shields.io/badge/Profile-pinnn.me-111111?style=flat-square)](https://pinnn.me/@seodes105)
[![Email](https://img.shields.io/badge/License%20inquiry-seodes105%40gmail.com-111111?style=flat-square)](mailto:seodes105@gmail.com)

</div>

---

## Open-source libraries

<table>
<tr>
<td width="50%" valign="top">

### [matchum (맞춤)](https://github.com/sjw0328/matchum)
Rule-based Korean spell checker for Python that runs locally. Uses only the standard library and does not connect to any external service.

[![PyPI](https://img.shields.io/pypi/v/matchum?style=flat-square)](https://pypi.org/project/matchum/)
[![PyPI Downloads](https://static.pepy.tech/personalized-badge/matchum?period=total&units=INTERNATIONAL_SYSTEM&left_color=BLACK&right_color=GREEN&left_text=downloads)](https://pepy.tech/projects/matchum)
[![OpenSSF Baseline](https://www.bestpractices.dev/projects/15483/baseline)](https://www.bestpractices.dev/en/projects/15483/baseline-1)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23531936.svg)](https://doi.org/10.5281/zenodo.23531936)

```bash
pip install matchum
```

**Highlights**
- **Works offline** — no external spell-check service, so service changes or blocks don't affect it, and your text stays on your machine.
- **Zero dependencies** — Python standard library only.
- **Easy migration** — existing `py-hanspell` code needs a one-line import change.
- **Two-level results** — only clear errors (ERROR) are auto-corrected; context-dependent forms (WARNING) are applied when you choose.
- **Configurable** — add rules, turn rules off, ignore words, check by category (spelling, spacing, style).
- **Command-line tool** included; each release is tested and published to PyPI automatically (Trusted Publishing).
- **Easy to contribute** — one rule line plus two example sentences.

<sub>Early (0.x) version. It only detects registered rules, so treat results as reference.</sub>

</td>
<td width="50%" valign="top">

### [pyi-doctor](https://github.com/sjw0328/pyi-doctor)
Python library that builds a PyInstaller app into a portable exe and a setup wizard in one call, then checks for problems that often show up after release.

[![PyPI](https://img.shields.io/pypi/v/pyi-doctor?style=flat-square)](https://pypi.org/project/pyi-doctor/)
[![PyPI Downloads](https://static.pepy.tech/personalized-badge/pyi-doctor?period=total&units=INTERNATIONAL_SYSTEM&left_color=BLACK&right_color=GREEN&left_text=downloads)](https://pepy.tech/projects/pyi-doctor)
[![License: MIT](https://img.shields.io/badge/license-MIT-111111?style=flat-square)](https://github.com/sjw0328/pyi-doctor/blob/main/LICENSE)
![Python](https://img.shields.io/badge/python-3.9%2B-111111?style=flat-square)

```bash
pip install pyi-doctor
```

```python
from pyi_doctor import Project, build_all
build_all(Project(entry="main.py", name="MyApp"))
```

**Highlights**
- **Builds on Linux and macOS too** — portable Linux builds on Linux, and Windows x64 exe files without Wine via `--target win` (experimental). Unlike pynsist, which makes installers only, it produces a portable folder, a single exe and an installer script.
- **Release-ready in one call** — portable exe, setup wizard, start test, false-positive diagnosis and license list together.
- **"Works on my PC only" check** — runs the build with the Python environment removed and reports missing modules, data files and DLLs with hints.
- **Antivirus false-positive risk** — scores risk factors such as UPX, onefile, missing version info and no signature, and writes text for false-positive submission forms.
- **Setup wizard** — upgrade installs with a fixed AppId, per-user install, multiple languages including Korean, shortcuts and uninstaller.
- **License and security files** — redistribution license list, CycloneDX SBOM, SHA256SUMS.
- **Keeps going** — if one step fails (for example, Inno Setup is missing), the other steps still run.

<sub>Compiling the setup wizard works on Windows only. Cross builds don't support tkinter; test on Windows before you distribute.</sub>

[Repository](https://github.com/sjw0328/pyi-doctor) · [PyPI](https://pypi.org/project/pyi-doctor/) · [Korean docs](https://github.com/sjw0328/pyi-doctor/blob/main/README.ko.md) · [Changelog](https://github.com/sjw0328/pyi-doctor/blob/main/CHANGELOG.md)

</td>
</tr>
</table>

### [OMEGA X](https://github.com/sjw0328/source)
Windows PC optimization tool. Measures system state with performance counters and picks actions by their estimated effect.

[![OpenSSF Baseline](https://www.bestpractices.dev/projects/15412/baseline)](https://www.bestpractices.dev/en/projects/15412/baseline-1)
![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-111111?style=flat-square)

`Python` `CustomTkinter` `PyInstaller` `Inno Setup`

**Highlights**
- **Measurement-based** — reads the current state with performance counters and picks only actions likely to help.
- **Two modes** — Safe Boost or Max Boost.
- **Temperature watch** — lowers its intensity based on CPU temperature.
- **Reversible** — system changes go through a confirmation dialog and a backup first.
- **Source available** — GPL-3.0, so you can read the code.

---

## Open-source contributions

<div align="center">

[![PyInstaller](https://img.shields.io/badge/PyInstaller-7%20merged%20PRs-8250df?style=for-the-badge&logo=python&logoColor=white)](https://github.com/pyinstaller/pyinstaller-hooks-contrib/pulls?q=is%3Apr+author%3Asjw0328+is%3Amerged)
[![MDN Web Docs](https://img.shields.io/badge/MDN%20Web%20Docs-2%20PRs-111111?style=for-the-badge&logo=mdnwebdocs&logoColor=white)](https://github.com/mdn/translated-content/pulls?q=is%3Apr+author%3Asjw0328)
[![False-positive help](https://img.shields.io/badge/Antivirus%20help-4%20projects-111111?style=for-the-badge)](#help-with-antivirus-false-positives)

</div>

### PyInstaller hooks

Hooks tell [PyInstaller](https://github.com/pyinstaller/pyinstaller-hooks-contrib) which extra files a library needs. Without the right hook, an app that uses the library can fail after it is packaged into an exe. Each pull request adds a hook and a test, reviewed by the PyInstaller maintainers.

| Library | What was missing in packaged apps | Pull request |
|:--|:--|:--:|
| **`marimo`** | Web frontend files, package metadata, runtime imports | [![#1070](https://img.shields.io/badge/%231070-merged-8250df?style=flat-square&logo=github)](https://github.com/pyinstaller/pyinstaller-hooks-contrib/pull/1070) |
| **`magika`** | ONNX model and config files | [![#1072](https://img.shields.io/badge/%231072-merged-8250df?style=flat-square&logo=github)](https://github.com/pyinstaller/pyinstaller-hooks-contrib/pull/1072) |
| **`litellm`** | Submodules imported from native code, package data | [![#1073](https://img.shields.io/badge/%231073-merged-8250df?style=flat-square&logo=github)](https://github.com/pyinstaller/pyinstaller-hooks-contrib/pull/1073) |
| **`pyfiglet`** | Font files | [![#1077](https://img.shields.io/badge/%231077-merged-8250df?style=flat-square&logo=github)](https://github.com/pyinstaller/pyinstaller-hooks-contrib/pull/1077) |
| **`xnat`** | A source file read at import time | [![#1079](https://img.shields.io/badge/%231079-merged-8250df?style=flat-square&logo=github)](https://github.com/pyinstaller/pyinstaller-hooks-contrib/pull/1079) |
| **`pyvis`** | HTML templates and JavaScript/CSS files | [![#1080](https://img.shields.io/badge/%231080-merged-8250df?style=flat-square&logo=github)](https://github.com/pyinstaller/pyinstaller-hooks-contrib/pull/1080) |
| **`libsvm-official`** | Shared library loaded through `ctypes` | [![#1081](https://img.shields.io/badge/%231081-merged-8250df?style=flat-square&logo=github)](https://github.com/pyinstaller/pyinstaller-hooks-contrib/pull/1081) |

### MDN Web Docs

| Change | Pull request |
|:--|:--:|
| Korean spelling fixes in [mdn/translated-content](https://github.com/mdn/translated-content) | [![#41156](https://img.shields.io/badge/%2341156-in%20review-1f883d?style=flat-square&logo=github)](https://github.com/mdn/translated-content/pull/41156) [![#41157](https://img.shields.io/badge/%2341157-in%20review-1f883d?style=flat-square&logo=github)](https://github.com/mdn/translated-content/pull/41157) |

### Help with antivirus false positives

Apps built with PyInstaller are sometimes flagged by antivirus software. I left build suggestions in these projects' issues.

| Project | Suggestion | Result |
|:--|:--|:--:|
| [hubeiqiao/foreverlink](https://github.com/hubeiqiao/foreverlink/issues/8) | Source-built bootloader, no UPX, version info | [![applied](https://img.shields.io/badge/applied-v0.4.31-8250df?style=flat-square)](https://github.com/hubeiqiao/foreverlink/releases/tag/v0.4.31) |
| [6uhrmittag/Overwatch-YapTracker](https://github.com/6uhrmittag/Overwatch-YapTracker/issues/738) | Likely causes, fixes, pyi-doctor check | ![in progress](https://img.shields.io/badge/in%20progress-1f883d?style=flat-square) |
| [PellelNitram/xournalpp_htr](https://github.com/PellelNitram/xournalpp_htr/issues/215) | Build spec review: bootloader, version info, icon, code signing | ![suggested](https://img.shields.io/badge/suggested-555555?style=flat-square) |
| [Werseter/umadump](https://github.com/Werseter/umadump/issues/12) | Source-built bootloader | ![suggested](https://img.shields.io/badge/suggested-555555?style=flat-square) |

---

## Services I run

| Service | Description | Stack |
|---|---|---|
| **[NTLGS GLOBAL](https://ntlgs.kro.kr)** | Regional information platform that uses a world map as its index. Pick a country to see news, exchange rates, earthquakes, disasters and ship positions on one screen. Cron jobs collect data from USGS, GDACS, World Bank and GDELT; translation runs in the browser with wasm. | Cloudflare Workers · D1 · Cron · D3.js |
| **[토론하자 (Toronhaja)](https://토론하자.kro.kr)** | Anonymous Korean debate platform. Pick a side and see the live for/against ratio. | Supabase · Tailwind CSS · GitHub Pages |
| **[게임하자 (Gamehaja)](https://게임하자.kro.kr)** | Gaming community platform. Create clubs, share strategies and compete with other clubs. Installable PWA with offline support. | PWA · Service Worker · Supabase |

---

## Other

- **OMEGA 15** — all-in-one PC utility
- **[Good Source](https://www.youtube.com/channel/UCVIIujuomR_Mq7V4daqr3Fg/)** — YouTube channel on open source and AI development

---

## Tech

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![D3.js](https://img.shields.io/badge/D3.js-F9A03C?style=flat-square&logo=d3dotjs&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![PyPI](https://img.shields.io/badge/PyPI-3775A9?style=flat-square&logo=pypi&logoColor=white)

---

<sub>For general questions, use the contact form on my [profile page](https://pinnn.me/@seodes105); for license questions, email seodes105@gmail.com. Each project is provided as is (AS IS) under the license in its repository.</sub>
