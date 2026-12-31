# Duetomation (Duet2api) — 프로젝트 개요

[English](README.en.md) | [日本語](README.ja.md) | **한국어** | [简体中文](README.zh-CN.md)

이 문서는 프로젝트 개요이며 전체 번역이 아닙니다. 자세한 명령과 현재 동작은 연결된 주요 문서(`README.md`, `API.md`, `OPERATIONS.md`)를 확인하세요.

Duetomation(Duet2api·듓동화·듓쫀쿠·듓2api)은 Windows, macOS, Linux에서 Claude Duet을 로컬 OpenAI 호환 HTTP API, CLI, stdio MCP 서버로 연결하는 Python 표준 라이브러리 기반 게이트웨이입니다.

## 제공하는 기능

- **Duet2api 로컬 HTTP 게이트웨이 (`duet2api.py`)** 루프백 `http://127.0.0.1:8087/v1`에서 `/v1/models`, `/v1/chat/completions`, `/v1/responses`를 제공하며 모델 ID `duet2api`와 `duetomation`, 계정별 격리 브라우저 풀을 지원합니다.
- **커넥터·CLI·stdio MCP (`client.py`)** 여러 작업자에게 작업을 배정하고 로컬 stdio MCP와 연동합니다. 읽기·검색·수정·명령 실행을 위한 [작업 폴더 도구](../../WORKSPACE.md)를 제공합니다.

## 시작하기

Windows, macOS, Linux에 Python 3.10 이상을 설치하세요. 서버용 외부 Python 패키지는 필요하지 않습니다. 브라우저 모드는 Aside를 쓰는 경우에도 Node.js 22 이상이 필요합니다. 전용 프로필을 쓰려면 Chrome 또는 Chromium을 설치하세요. Windows에서는 Microsoft Edge도 사용할 수 있습니다.

**Windows**에서는 저장소 루트 또는 릴리스 압축을 푼 폴더에서 PowerShell을 여세요. 첫 줄은 이 창에서 외부 프로그램과 파이프로 주고받는 텍스트를 UTF-8로 설정합니다.

```powershell
$OutputEncoding = [Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)
python --version
node --version
python duet2api.py
```

**macOS와 Linux**에서는 같은 폴더에서 `python3 duet2api.py`를 실행하세요. 아래 예시에서도 Windows에서는 `python`, macOS와 Linux에서는 `python3`를 사용하세요.

메뉴를 따르거나 `python duet2api.py` 또는 `python3 duet2api.py` 뒤에 하위 명령을 하나씩 붙여 실행하세요. 예시 URL을 본인의 채널 주소로 바꿔 `setup --url "https://claude.ai/duet/chan_YOUR_PRIVATE_CHANNEL"`을 실행한 다음 `login`으로 공식 페이지에 로그인하세요. 터미널에서 Ctrl+C를 눌러 로그인 절차를 마치세요. 공유 플랜을 쓰려면 소유자가 로컬 터미널에서 `allow-claude-plan`을 직접 실행하고 승인해야 합니다. 마지막으로 `serve`로 서버를 시작하세요.

소유자 인증 키는 `~/.duetomation/owner.key`에 저장됩니다. 상태 폴더는 소스 밖에 프로그램이 직접 만들도록 하세요. Windows에서는 `$HOME\.duetomation`의 ACL을 설정해 현재 사용자, SYSTEM, Administrators만 접근하도록 합니다. macOS와 Linux의 권한은 폴더 `0700`, 키 파일 `0600`입니다.

**CLI 설치(선택 사항)** 서버를 실행한 채 같은 폴더에서 새 PowerShell 창을 열고 위와 같이 UTF-8을 설정하세요. 다음 명령은 `duet.cmd`를 설치하고 반환된 경로로 실행합니다.

```powershell
$launcher = (python -B duet2cli.py install-cli --json | ConvertFrom-Json).path
& $launcher status --json
```

macOS와 Linux에서는 `python3 -B duet2cli.py install-cli --json`을 실행하면 기본 경로인 `~/.local/bin/duet`에 설치됩니다.

## 지원 범위와 제약

- 세 운영체제 모두 커넥터에서 작업별로 파일 접근을 허용할 수 있습니다. 격리된 명령 실행(`--allow-write --allow-exec`)은 샌드박스가 작동하는 macOS에서만 지원합니다.
- **본인만 참여하는 비공개 Duet 채널**이 필요합니다. 공유 채널이거나 웹 화면에 미전송 초안이 있으면 전송하지 않습니다. 공유 Claude 플랜 사용은 기본적으로 차단됩니다.
- 브라우저 모드는 Claude Duet에만 요청을 보냅니다. 전용 프로필은 개인 브라우저 쿠키를 가져오지 않습니다. Windows, macOS, Linux 모두 기존 Aside 프로필을 사용할 수 있습니다. 프로필 창을 열어 두고 `aside host profiles`에서 확인한 ID를 `setup --aside-profile ID`에 지정하세요. 기존 Chrome 프로필 연결(`--chrome-profile`)은 Apple Events를 사용하는 macOS 전용 기능입니다.
- 완성된 텍스트 답변을 JSON 또는 SSE로 반환합니다. 실시간 토큰 스트리밍과 사용량 집계는 지원하지 않습니다. 도구 호출, 이미지 입력, `previous_response_id`를 통한 대화 연결은 전송 전에 거절합니다.

## 자주 묻는 질문

### 일반 OpenAI SDK 클라이언트에서 바로 쓸 수 있나요?

네. `base_url="http://127.0.0.1:8087/v1"`, `~/.duetomation/owner.key`의 키, 모델 `duet2api` 또는 `duetomation`으로 연결할 수 있습니다. `openai` 패키지는 클라이언트 측 선택 의존성으로만 사용합니다.

### 실행 전에 `allow-claude-plan` 승인이 왜 필요한가요?

공유 Claude 플랜을 사용하려면 소유자가 로컬 터미널에서 직접 승인해야 합니다. Windows에서는 `python -B duet2api.py allow-claude-plan`, macOS와 Linux에서는 `python3 -B duet2api.py allow-claude-plan`을 실행하세요. API 요청이나 커넥터 도구는 이 정책을 바꿀 수 없습니다.

## 관련 문서

- [README](../../README.md)
- [API contract and client examples](../../API.md)
- [Operations (install, restart, recovery)](../../OPERATIONS.md)
- [Workspace tools and permission levels](../../WORKSPACE.md)
- [Third-party notices](../../THIRD_PARTY_NOTICES.md)
- [License](../../LICENSE)
- [Musemation · Muse2api (뮺동화)](https://github.com/remorser58/Musemation) — Meta Muse 연결 프로젝트
- [Dotomation (닷동화)](https://github.com/remorser58/dotomation) — Dots 에이전트 협업 도구
- [Gemination (제미네이션)](https://github.com/remorser58/gemination) — Gemini Web 및 로컬 MCP 커넥터
