<div align="center">

# Juwon Seo · 서주원

### Founder & Maintainer of [matchum](https://github.com/sjw0328/matchum) / [pyi-doctor](https://github.com/sjw0328/pyi-doctor)

Founder of [Meridian Open Source Foundation](https://github.com/Meridian-Open-Source-Foundation) & OMEGA SYSTEMS<br>
Python Software Foundation Contributing Member

**One student developer from South Korea. Two libraries on PyPI, eight hooks merged into PyInstaller's official hook collection.**<br>
*Simple is best.*

[![Website](https://img.shields.io/badge/Website-juwonseo.pages.dev-111111?style=flat-square)](https://juwonseo.pages.dev/)
[![Profile](https://img.shields.io/badge/Profile-pinnn.me-111111?style=flat-square)](https://pinnn.me/@seodes105)
[![Email](https://img.shields.io/badge/Email-seodes105%40gmail.com-111111?style=flat-square)](mailto:seodes105@gmail.com)

</div>

<table>
<tr>
<td width="250" align="center"><h3>21k+</h3>PyPI downloads<br><sub>matchum + pyi-doctor</sub></td>
<td width="250" align="center"><h3>8</h3>PRs merged<br><sub>PyInstaller hooks</sub></td>
<td width="250" align="center"><h3>Top 10</h3>contributor<br><sub>PyInstaller hooks</sub></td>
<td width="250" align="center"><h3>3</h3>live services<br><sub>built and run solo</sub></td>
</tr>
</table>

## Flagship projects

<table>
<tr>
<td width="500" valign="top">

### [matchum (맞춤)](https://github.com/sjw0328/matchum)
**Korean spell checking for Python, fully offline.**

[![PyPI](https://img.shields.io/pypi/v/matchum?style=flat-square&color=111111)](https://pypi.org/project/matchum/)
[![Downloads](https://static.pepy.tech/personalized-badge/matchum?period=total&units=INTERNATIONAL_SYSTEM&left_color=GREY&right_color=BLACK&left_text=downloads)](https://pepy.tech/projects/matchum)

- About 1,200 rules, zero dependencies
- Your text stays on your machine
- One-line migration from `py-hanspell`
- CLI, pre-commit hook and GitHub Actions output
- Used by [shift-space](https://github.com/hwisu/shift-space)

`pip install matchum`

[![OpenSSF Baseline](https://www.bestpractices.dev/projects/15483/baseline)](https://www.bestpractices.dev/en/projects/15483/baseline-1)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23531936.svg)](https://doi.org/10.5281/zenodo.23531936)

</td>
<td width="500" valign="top">

### [pyi-doctor](https://github.com/sjw0328/pyi-doctor)
**From Python script to release-ready Windows app in one call.**

[![PyPI](https://img.shields.io/pypi/v/pyi-doctor?style=flat-square&color=111111)](https://pypi.org/project/pyi-doctor/)
[![Downloads](https://static.pepy.tech/personalized-badge/pyi-doctor?period=total&units=INTERNATIONAL_SYSTEM&left_color=GREY&right_color=BLACK&left_text=downloads)](https://pepy.tech/projects/pyi-doctor)

- Portable exe and setup wizard together
- Finds "works on my PC only" problems
- Scores antivirus false-positive risk
- Windows exe from Linux and macOS (experimental)
- License list, SBOM and checksums included

`pip install pyi-doctor`

[Docs](https://sjw0328.github.io/pyi-doctor/) · [한국어](https://github.com/sjw0328/pyi-doctor/blob/main/README.ko.md) · [Changelog](https://github.com/sjw0328/pyi-doctor/blob/main/CHANGELOG.md)

</td>
</tr>
</table>

## Merged into PyInstaller's official hooks

[PyInstaller](https://github.com/pyinstaller/pyinstaller) turns Python apps into executables. My hooks in [pyinstaller-hooks-contrib](https://github.com/pyinstaller/pyinstaller-hooks-contrib) bundle the files each library needs, so apps using them keep working after packaging. Every one was reviewed and merged by a PyInstaller maintainer.

<table>
<tr>
<th width="300" align="left">Library</th>
<th width="500" align="left">What the hook bundles</th>
<th width="200" align="left">Merged</th>
</tr>
<tr><td><b>holidays</b></td><td>Translations, country and market modules</td><td><a href="https://github.com/pyinstaller/pyinstaller-hooks-contrib/pull/1082">#1082</a></td></tr>
<tr><td><b>libsvm-official</b></td><td>Shared library loaded through ctypes</td><td><a href="https://github.com/pyinstaller/pyinstaller-hooks-contrib/pull/1081">#1081</a></td></tr>
<tr><td><b>pyvis</b></td><td>HTML templates, JavaScript and CSS</td><td><a href="https://github.com/pyinstaller/pyinstaller-hooks-contrib/pull/1080">#1080</a></td></tr>
<tr><td><b>xnat</b></td><td>Source file read at import time</td><td><a href="https://github.com/pyinstaller/pyinstaller-hooks-contrib/pull/1079">#1079</a></td></tr>
<tr><td><b>pyfiglet</b></td><td>Font files</td><td><a href="https://github.com/pyinstaller/pyinstaller-hooks-contrib/pull/1077">#1077</a></td></tr>
<tr><td><b>litellm</b></td><td>Submodules imported from native code, package data</td><td><a href="https://github.com/pyinstaller/pyinstaller-hooks-contrib/pull/1073">#1073</a></td></tr>
<tr><td><b>magika</b></td><td>ONNX model and config files</td><td><a href="https://github.com/pyinstaller/pyinstaller-hooks-contrib/pull/1072">#1072</a></td></tr>
<tr><td><b>marimo</b></td><td>Web frontend, metadata, runtime imports</td><td><a href="https://github.com/pyinstaller/pyinstaller-hooks-contrib/pull/1070">#1070</a></td></tr>
</table>

**In review:** [edge-tts](https://github.com/rany2/edge-tts/pulls?q=is%3Apr+author%3Asjw0328) · [python-sounddevice](https://github.com/spatialaudio/python-sounddevice/pulls?q=is%3Apr+author%3Asjw0328) · [MDN Web Docs](https://github.com/mdn/translated-content/pulls?q=is%3Apr+author%3Asjw0328)

<details>
<summary><b>Antivirus false positives: help given to 4 projects</b></summary>
<br>

| Project | Suggestion | Result |
|:--|:--|:--|
| [hubeiqiao/foreverlink](https://github.com/hubeiqiao/foreverlink/issues/8) | Source-built bootloader, no UPX, version info | [Applied in v0.4.31](https://github.com/hubeiqiao/foreverlink/releases/tag/v0.4.31) |
| [6uhrmittag/Overwatch-YapTracker](https://github.com/6uhrmittag/Overwatch-YapTracker/issues/738) | Likely causes, fixes, pyi-doctor check | In progress |
| [PellelNitram/xournalpp_htr](https://github.com/PellelNitram/xournalpp_htr/issues/215) | Bootloader, version info, icon, code signing | Suggested |
| [Werseter/umadump](https://github.com/Werseter/umadump/issues/12) | Source-built bootloader | Suggested |

</details>

## Live and running

<table>
<tr>
<th width="250" align="left">Service</th>
<th width="450" align="left">What it does</th>
<th width="300" align="left">Stack</th>
</tr>
<tr><td><b><a href="https://ntlgs.kro.kr">NTLGS GLOBAL</a></b></td><td>The world on one map: news, exchange rates, earthquakes, disasters and ship positions by country</td><td>Cloudflare Workers, D1, D3.js</td></tr>
<tr><td><b><a href="https://토론하자.kro.kr">토론하자</a></b></td><td>Anonymous Korean debate platform with a live for/against ratio</td><td>Supabase, Tailwind CSS</td></tr>
<tr><td><b><a href="https://게임하자.kro.kr">게임하자</a></b></td><td>Gaming community with clubs and club battles, installable as an app</td><td>PWA, Supabase</td></tr>
</table>

**Also built:** [OMEGA X](https://github.com/sjw0328/source), a Windows optimization tool that measures first and acts second (GPL-3.0) · OMEGA 15, an all-in-one PC utility · [Good Source](https://www.youtube.com/channel/UCVIIujuomR_Mq7V4daqr3Fg/), a YouTube channel on open source and AI development

## Stack

![Python](https://img.shields.io/badge/Python-111111?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-111111?style=flat-square&logo=javascript&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-111111?style=flat-square&logo=cloudflareworkers&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-111111?style=flat-square&logo=supabase&logoColor=white)
![React](https://img.shields.io/badge/React-111111?style=flat-square&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-111111?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-111111?style=flat-square&logo=tailwindcss&logoColor=white)
![D3.js](https://img.shields.io/badge/D3.js-111111?style=flat-square&logo=d3dotjs&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-111111?style=flat-square&logo=githubactions&logoColor=white)

---

<sub>Figures as of December 23, 2026. Downloads are pepy.tech totals and include CI traffic. Contributor rank is by commits, bots excluded. matchum is an early (0.x) version and detects registered rules only. pyi-doctor compiles the setup wizard on Windows only; test on Windows before you distribute. Projects are provided as is (AS IS) under the license in each repository.</sub>
