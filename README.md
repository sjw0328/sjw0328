<div align="center">

# Juwon Seo (sjw0328) · 서주원

**필요하다고 생각한 것을 직접 만들고 운영하는 학생 개발자**<br>
기획 · 개발 · 배포 · 운영을 혼자 합니다. 기준은 하나, *simple is best.*

**Juwon Seo (sjw0328)** — Python developer from South Korea (OMEGA SYSTEMS). Author of **[pyi-doctor](https://github.com/sjw0328/pyi-doctor)** (PyInstaller build + antivirus false-positive diagnosis) and **[matchum](https://github.com/sjw0328/matchum)** (offline Korean spell checker for Python). Python Software Foundation Contributing Member.

[![Website](https://img.shields.io/badge/Website-juwonseo.pages.dev-111111?style=flat-square)](https://juwonseo.pages.dev/)
[![Profile](https://img.shields.io/badge/Profile-pinnn.me-111111?style=flat-square)](https://pinnn.me/@seodes105)
[![Email](https://img.shields.io/badge/License%20inquiry-seodes105%40gmail.com-111111?style=flat-square)](mailto:seodes105@gmail.com)

</div>

---

## 오픈소스 라이브러리

<table>
<tr>
<td width="50%" valign="top">

### [matchum (맞춤)](https://github.com/sjw0328/matchum)
로컬에서 동작하는 규칙 기반 한국어 맞춤법 검사 파이썬 라이브러리. 외부 서비스 접속 없이 표준 라이브러리만 사용합니다.

[![PyPI](https://img.shields.io/pypi/v/matchum?style=flat-square)](https://pypi.org/project/matchum/)
[![PyPI Downloads](https://static.pepy.tech/personalized-badge/matchum?period=total&units=INTERNATIONAL_SYSTEM&left_color=BLACK&right_color=GREEN&left_text=downloads)](https://pepy.tech/projects/matchum)
[![OpenSSF Baseline](https://www.bestpractices.dev/projects/15483/baseline)](https://www.bestpractices.dev/en/projects/15483/baseline-1)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23531936.svg)](https://doi.org/10.5281/zenodo.23531936)

```bash
pip install matchum
```

**장점**
- **오프라인 동작** — 외부 맞춤법 서비스에 접속하지 않는 방식이라 서비스 변경·차단의 영향을 받지 않고, 검사할 글이 밖으로 나가지 않습니다.
- **의존성 0개** — 파이썬 표준 라이브러리만 사용합니다.
- **쉬운 이전** — 기존 `py-hanspell` 코드는 import 한 줄만 바꾸면 됩니다.
- **2단계 판정** — 틀린 표기(ERROR)만 자동 교정하고, 문맥에 따라 맞을 수 있는 표기(WARNING)는 선택해서 반영합니다.
- **사용자 설정** — 규칙 추가, 특정 규칙 끄기, 예외 표기, 분류별(맞춤법·띄어쓰기·문체) 검사.
- **명령줄 도구** 포함, Release 발행 시 테스트 후 PyPI 자동 배포(Trusted Publishing).
- **기여가 쉬움** — 규칙 한 줄 + 예문 두 개.

<sub>개발 초기(0.x) 버전입니다. 등록된 규칙만 검출하므로 결과는 참고용입니다.</sub>

</td>
<td width="50%" valign="top">

### [pyi-doctor](https://github.com/sjw0328/pyi-doctor)
PyInstaller 앱을 포터블 exe와 설치 마법사로 한 번에 빌드하고, 배포 후 자주 생기는 문제를 점검하는 파이썬 라이브러리.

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

**장점**
- **리눅스·macOS에서도 빌드** — 리눅스에서는 리눅스용 포터블 빌드를, `--target win`으로는 Wine 없이 Windows x64 exe까지 만듭니다(실험 기능). 설치 프로그램만 만드는 pynsist와 달리 포터블 폴더·단일 exe·설치 스크립트를 함께 만듭니다.
- **한 번 호출로 배포 준비** — 포터블 exe, 설치 마법사, 실행 테스트, 오탐 진단, 라이선스 목록까지 한 번에 처리합니다.
- **"내 PC에서만 됨" 점검** — 파이썬 환경을 뺀 상태에서 빌드를 실행해 보고, 누락 모듈·데이터·DLL을 해결 힌트와 함께 알려줍니다.
- **백신 오탐 위험 진단** — UPX, onefile, 버전 정보·서명 없음 등 위험 요인을 점수로 보여주고, 오탐 신고서에 쓸 문서를 만들어 줍니다.
- **설치 마법사** — 고정 AppId로 업그레이드 설치, 사용자 단위 설치, 한국어 포함 다국어, 바로가기·제거 프로그램.
- **라이선스·보안 문서 자동 생성** — 재배포 라이선스 목록, CycloneDX SBOM, SHA256SUMS.
- **끝까지 진행** — Inno Setup이 없는 등 한 단계가 안 되어도 나머지 단계는 계속 진행합니다.

<sub>설치 마법사 컴파일은 Windows에서만 됩니다. 크로스 빌드는 tkinter를 지원하지 않으며, 배포 전 Windows에서 실행 확인이 필요합니다.</sub>

[저장소](https://github.com/sjw0328/pyi-doctor) · [PyPI](https://pypi.org/project/pyi-doctor/) · [한국어 문서](https://github.com/sjw0328/pyi-doctor/blob/main/README.ko.md) · [변경 이력](https://github.com/sjw0328/pyi-doctor/blob/main/CHANGELOG.md)

</td>
</tr>
</table>

### [OMEGA X](https://github.com/sjw0328/source)
Windows PC 최적화 도구. 성능 카운터로 상태를 측정하고, 효과를 추정해 액션을 고릅니다.

[![OpenSSF Baseline](https://www.bestpractices.dev/projects/15412/baseline)](https://www.bestpractices.dev/en/projects/15412/baseline-1)
![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-111111?style=flat-square)

`Python` `CustomTkinter` `PyInstaller` `Inno Setup`

**장점**
- **측정 기반** — 성능 카운터로 현재 상태를 재고, 효과가 있을 만한 작업만 고릅니다.
- **2단계 모드** — 안전 부스트와 최대 부스트 중 선택합니다.
- **온도 감시** — CPU 온도를 보면서 스스로 강도를 낮춥니다.
- **되돌릴 수 있게** — 시스템을 바꾸는 작업은 확인 창과 백업을 먼저 거칩니다.
- **소스 공개** — GPL-3.0으로 코드를 직접 확인할 수 있습니다.

---

## 오픈소스 기여

**Pull Request**

| 프로젝트 | 내용 | 상태 |
|---|---|---|
| [pyinstaller/pyinstaller-hooks-contrib](https://github.com/pyinstaller/pyinstaller-hooks-contrib) | marimo용 hook 추가 — 웹 프런트엔드 데이터 파일·배포 메타데이터·동적으로 불러오는 `pymdownx` 모듈 수집, 테스트 2개 ([#1070](https://github.com/pyinstaller/pyinstaller-hooks-contrib/pull/1070)) | 리뷰 중 |
| [mdn/translated-content](https://github.com/mdn/translated-content) | MDN 한국어 문서 맞춤법 수정 ([#41156](https://github.com/mdn/translated-content/pull/41156), [#41157](https://github.com/mdn/translated-content/pull/41157)) | 리뷰 중 |

**PyInstaller 앱 백신 오탐 대응 조언**

| 프로젝트 | 내용 |
|---|---|
| [hubeiqiao/foreverlink](https://github.com/hubeiqiao/foreverlink/issues/8) | 부트로더 소스 빌드·UPX 미사용·버전 정보 추가를 제안 — 관리자가 제안을 따라 [v0.4.31](https://github.com/hubeiqiao/foreverlink/releases/tag/v0.4.31) 설치 파일을 CI에서 소스 빌드한 부트로더, UPX 없음, 버전 정보 포함으로 다시 빌드 ([관리자 답변](https://github.com/hubeiqiao/foreverlink/issues/8#issuecomment-7681062338)) |
| [6uhrmittag/Overwatch-YapTracker](https://github.com/6uhrmittag/Overwatch-YapTracker/issues/738) | 오탐 원인과 대응 방법, pyi-doctor 진단 방법을 안내, 빌드 개선 작업 진행 중 |
| [Werseter/umadump](https://github.com/Werseter/umadump/issues/12) | 부트로더 소스 빌드 등 대응 방법을 제안 |
| [PellelNitram/xournalpp_htr](https://github.com/PellelNitram/xournalpp_htr/issues/215) | 빌드 설정을 분석해 부트로더 소스 빌드·버전 정보·아이콘 추가, 오픈소스용 무료 코드 서명 인증서를 제안 |

---

## 운영 중인 서비스

| 서비스 | 내용 | 스택 |
|---|---|---|
| **[NTLGS GLOBAL](https://ntlgs.kro.kr)** | 세계 지도를 목차로 쓰는 지역 정보 플랫폼. 국가를 고르면 뉴스·환율·지진·재난·선박 위치가 한 화면에 모입니다. 크론이 USGS·GDACS·World Bank·GDELT를 주기 수집하고, 번역은 브라우저 내 wasm으로 실행합니다. | Cloudflare Workers · D1 · Cron · D3.js |
| **[토론하자](https://토론하자.kro.kr)** | 한국어 익명 토론 플랫폼. 찬성·반대로 붙으면 실시간 찬반 비율이 보입니다. | Supabase · Tailwind CSS · GitHub Pages |
| **[게임하자](https://게임하자.kro.kr)** | 게임 커뮤니티 플랫폼. 클럽을 만들고 전략을 공유하고 다른 클럽과 겨룹니다. 설치형 PWA, 오프라인 지원. | PWA · Service Worker · Supabase |

---

## 그 외

- **OMEGA 15** — 올인원 PC 유틸리티
- **[Good Source](https://www.youtube.com/channel/UCVIIujuomR_Mq7V4daqr3Fg/)** — 오픈소스·AI 개발 유튜브 채널

---

## 기술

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

<sub>문의는 [프로필 페이지](https://pinnn.me/@seodes105)의 문의 폼으로, 라이선스 문의는 seodes105@gmail.com 으로 받습니다. 각 프로젝트는 해당 저장소의 라이선스에 따라 있는 그대로(AS IS) 제공됩니다.</sub>
