<img src="assets/banner.svg" width="100%" alt="Juwon Seo. Founder & Maintainer of matchum, pyi-doctor and safetrim. OMEGA SYSTEMS, South Korea.">

<div align="center">

**Juwon Seo (서주원)** · Founder & Maintainer of **[matchum](https://github.com/sjw0328/matchum)** / **[pyi-doctor](https://github.com/sjw0328/pyi-doctor)** / **[safetrim](https://github.com/sjw0328/safetrim)**<br>
Founder of [Meridian Open Source Foundation](https://github.com/Meridian-Open-Source-Foundation)<br>
Python Software Foundation Contributing Member

**#6 contributor** to [pyinstaller-hooks-contrib](https://github.com/pyinstaller/pyinstaller-hooks-contrib) · **#4 contributor (tied)** to [edge-tts](https://github.com/rany2/edge-tts) · **#4 contributor (tied)** to [python-sounddevice](https://github.com/spatialaudio/python-sounddevice)

**One student. Zero teammates. 30,000+ downloads.**

[![Website](https://img.shields.io/badge/Website-juwonseo.pages.dev-111111?style=flat-square)](https://juwonseo.pages.dev/)
[![Profile](https://img.shields.io/badge/Profile-pinnn.me-111111?style=flat-square)](https://pinnn.me/@seodes105)
[![Email](https://img.shields.io/badge/Email-seodes105%40gmail.com-111111?style=flat-square)](mailto:seodes105@gmail.com)

</div>

<table>
<tr>
<td width="166" align="center"><h3>30K+</h3>PyPI downloads</td>
<td width="166" align="center"><h3>#6 of 122</h3>PyInstaller hooks</td>
<td width="166" align="center"><h3>#4 of 41</h3>edge-tts (tied)</td>
<td width="166" align="center"><h3>#4 of 29</h3>sounddevice (tied)</td>
<td width="166" align="center"><h3>13</h3>PRs merged</td>
<td width="166" align="center"><h3>3</h3>live services</td>
</tr>
</table>

## Libraries

<table>
<tr>
<td width="500" valign="top">

### [matchum (맞춤)](https://github.com/sjw0328/matchum)
**Korean spell checking for Python, fully offline.**

[![PyPI](https://img.shields.io/pypi/v/matchum?style=flat-square&color=111111)](https://pypi.org/project/matchum/)
[![Downloads](https://static.pepy.tech/personalized-badge/matchum?period=total&units=INTERNATIONAL_SYSTEM&left_color=GREY&right_color=BLACK&left_text=downloads)](https://pepy.tech/projects/matchum)
[![DeepWiki](https://img.shields.io/badge/DeepWiki-Ask-111111?style=flat-square)](https://deepwiki.com/sjw0328/matchum)

- About 1,200 rules, zero dependencies
- Your text stays on your machine
- One-line migration from `py-hanspell`
- CLI, pre-commit hook and GitHub Actions output
- Used by [shift-space](https://github.com/hwisu/shift-space)

`pip install matchum`

[OpenSSF Baseline](https://www.bestpractices.dev/en/projects/15483/baseline-1) · [DOI](https://doi.org/10.5281/zenodo.23531936) · [Changelog](https://github.com/sjw0328/matchum#변경-이력)

</td>
<td width="500" valign="top">

### [pyi-doctor](https://github.com/sjw0328/pyi-doctor)
**From Python script to release-ready Windows app in one call.**

[![PyPI](https://img.shields.io/pypi/v/pyi-doctor?style=flat-square&color=111111)](https://pypi.org/project/pyi-doctor/)
[![Downloads](https://static.pepy.tech/personalized-badge/pyi-doctor?period=total&units=INTERNATIONAL_SYSTEM&left_color=GREY&right_color=BLACK&left_text=downloads)](https://pepy.tech/projects/pyi-doctor)
[![DeepWiki](https://img.shields.io/badge/DeepWiki-Ask-111111?style=flat-square)](https://deepwiki.com/sjw0328/pyi-doctor)

- Portable exe and setup wizard together
- Finds "works on my PC only" problems
- Scores antivirus false-positive risk
- Windows exe from Linux and macOS (experimental)
- License list, SBOM and checksums included

`pip install pyi-doctor`

[Docs](https://sjw0328.github.io/pyi-doctor/) · [한국어](https://github.com/sjw0328/pyi-doctor/blob/main/README.ko.md) · [Changelog](https://github.com/sjw0328/pyi-doctor/blob/main/CHANGELOG.md)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### [safetrim](https://github.com/sjw0328/safetrim)
**Makes packaged Python apps smaller: removes unused files, runs the app, puts back what broke.**

[![PyPI](https://img.shields.io/pypi/v/safetrim?style=flat-square&color=111111)](https://pypi.org/project/safetrim/)
[![Downloads](https://static.pepy.tech/personalized-badge/safetrim?period=total&units=INTERNATIONAL_SYSTEM&left_color=GREY&right_color=BLACK&left_text=downloads)](https://pepy.tech/projects/safetrim)
[![DeepWiki](https://img.shields.io/badge/DeepWiki-Ask-111111?style=flat-square)](https://deepwiki.com/sjw0328/safetrim)

- PyInstaller folders, virtual environments and AWS Lambda packages
- Example venv (pandas, matplotlib, requests): 184 → 70 MB
- The original folder is not modified, and removed files can be restored
- Command line, Python API and a window (English and Korean), zero dependencies

`pip install safetrim`

[한국어](https://github.com/sjw0328/safetrim/blob/main/README.ko.md) · [Changelog](https://github.com/sjw0328/safetrim/blob/main/CHANGELOG.md)

</td>
</tr>
</table>

## PyInstaller contributions

[PyInstaller](https://github.com/pyinstaller/pyinstaller) turns Python apps into executables. My hooks in [pyinstaller-hooks-contrib](https://github.com/pyinstaller/pyinstaller-hooks-contrib) bundle the files each library needs, so apps using them keep working after packaging. **All 8 were reviewed and merged by a PyInstaller maintainer, in 8 days.**

<table>
<tr>
<th width="250" align="left">Library</th>
<th width="500" align="left">What the hook bundles</th>
<th width="250" align="left">Merged</th>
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

## edge-tts contributions

[edge-tts](https://github.com/rany2/edge-tts) is a Python library and command-line tool for Microsoft Edge's online text-to-speech. **All 3 fixes were merged by its maintainer in 2 days, tied for #4 among contributors.**

<table>
<tr>
<th width="250" align="left">Area</th>
<th width="500" align="left">What the fix does</th>
<th width="250" align="left">Merged</th>
</tr>
<tr><td><b>Text splitting</b></td><td>Splits long Chinese and Japanese text after punctuation instead of mid-sentence</td><td><a href="https://github.com/rany2/edge-tts/pull/563">#563</a></td></tr>
<tr><td><b>Command line</b></td><td>Lets the first Ctrl+C cancel on Python 3.11 and later</td><td><a href="https://github.com/rany2/edge-tts/pull/562">#562</a></td></tr>
<tr><td><b>edge-playback</b></td><td>Runs the edge-tts from the same environment and reports mpv failures</td><td><a href="https://github.com/rany2/edge-tts/pull/561">#561</a></td></tr>
</table>

## python-sounddevice contributions

[python-sounddevice](https://github.com/spatialaudio/python-sounddevice) plays and records sound from Python through PortAudio. **Both fixes were merged by its maintainer, tied for #4 among contributors.**

<table>
<tr>
<th width="250" align="left">Area</th>
<th width="500" align="left">What the fix does</th>
<th width="250" align="left">Merged</th>
</tr>
<tr><td><b>Device selection</b></td><td>Accepts NumPy integers as device IDs</td><td><a href="https://github.com/spatialaudio/python-sounddevice/pull/657">#657</a></td></tr>
<tr><td><b>Streams</b></td><td>Closes the stream if starting it fails</td><td><a href="https://github.com/spatialaudio/python-sounddevice/pull/656">#656</a></td></tr>
</table>

**In review:** [pykrx](https://github.com/sharebook-kr/pykrx/pulls?q=is%3Apr+author%3Asjw0328) · [MDN Web Docs](https://github.com/mdn/translated-content/pulls?q=is%3Apr+author%3Asjw0328)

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

## Live services

<table>
<tr>
<th width="250" align="left">Service</th>
<th width="500" align="left">What it does</th>
<th width="250" align="left">Stack</th>
</tr>
<tr><td><b><a href="https://ntlgs.kro.kr">NTLGS GLOBAL</a></b></td><td>The world on one map: news, exchange rates, earthquakes, disasters and ship positions by country</td><td>Cloudflare Workers, D1, D3.js</td></tr>
<tr><td><b><a href="https://토론하자.kro.kr">토론하자</a></b></td><td>Anonymous Korean debate platform with a live for/against ratio</td><td>Supabase, Tailwind CSS</td></tr>
<tr><td><b><a href="https://게임하자.kro.kr">게임하자</a></b></td><td>Gaming community with clubs and club battles, installable as an app</td><td>PWA, Supabase</td></tr>
</table>

**Also built:** [OMEGA X](https://github.com/sjw0328/source), a Windows optimization tool that measures first and acts second (GPL-3.0) · OMEGA 15, an all-in-one PC utility · [Good Source](https://www.youtube.com/channel/UCVIIujuomR_Mq7V4daqr3Fg/), a YouTube channel on open source and AI development

## Game development

<table>
<tr>
<th width="250" align="left">Game</th>
<th width="500" align="left">What it is</th>
<th width="250" align="left">Platform</th>
</tr>
<tr><td><b><a href="https://www.roblox.com/games/117215893587233">남해군 차량 시뮬레이터</a></b><br>Namhae Vehicle Simulator</td><td>A driving game by a student developer, set in Namhae, South Korea: a fishing harbor, coastal roads, farmland and a red suspension bridge. The map is being rebuilt.</td><td>Roblox, mobile supported</td></tr>
</table>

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

<sub>Downloads as of December 31, 2026; contributions as of January 1, 2027. Downloads are pepy.tech totals and include CI traffic. Contributor ranks are by commits to each repository, bots excluded and duplicate names merged. matchum is an early (0.x) version and detects registered rules only. pyi-doctor compiles the setup wizard on Windows only; test on Windows before you distribute. safetrim judges only what your checks run; test the trimmed result before you distribute it. Projects are provided as is (AS IS) under the license in each repository.</sub>
