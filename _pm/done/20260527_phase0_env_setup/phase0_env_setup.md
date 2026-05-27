# Phase 0: Windows 환경 준비

## 목적

본 디렉토리(`c:\Users\pc\OneDrive\.claude\project\ai-music\`)에 Lo-fi YouTube 자동화 파이프라인의 **Python 실행 환경**을 구축합니다. 이후 Phase 1~8의 모든 스크립트가 이 환경 위에서 동작합니다.

## 배경

- 원본 계획은 OpenStack VM + Docker 기반이었으나 **Windows 네이티브 + Python venv**로 전환
- 호스트: Windows 11 Pro / PowerShell 5.1
- 24/7 운영 시 PC 켜둔 채 sleep 방지 필요 (Phase 7에서 처리)
- GPU 없음 → FFmpeg 소프트웨어 인코딩 (720p, `-preset veryfast`)
- 코드와 산출물 모두 본 디렉토리 아래에 둠 → OneDrive 동기화 충돌 회피 설정 필요

## 설계

### 디렉토리 구조 (본 디렉토리 기준)

```
c:\Users\pc\OneDrive\.claude\project\ai-music\
├── CLAUDE.md
├── README.md
├── .env                    # API 키 (Git 추적 제외)
├── .env.example            # 템플릿 (Git 추적)
├── .gitignore
├── .venv/                  # Python 가상환경 (Git/OneDrive 제외)
├── requirements.txt
├── scripts/                # Phase별 단독 스크립트 (Phase 1+에서 채움)
├── pipeline.py             # Phase 6에서 작성
├── output/                 # audio/ video/ final/ (OneDrive 동기화 제외)
├── logs/                   # 로그 (OneDrive 동기화 제외)
├── config/                 # OAuth 토큰 (client_secret.json, token.json — Git 제외)
├── data/                   # SQLite DB (OneDrive 동기화 제외)
└── _pm/                    # 프로젝트 관리 문서 (이미 존재)
```

### Python 환경

- **Python 버전**: 3.11+ (이미 설치되어 있으면 그대로, 없으면 winget으로)
- **가상환경**: `python -m venv .venv` → `.venv\Scripts\Activate.ps1`
- **초기 requirements.txt** (최소):
  ```
  requests==2.32.3
  python-dotenv==1.0.1
  anthropic==0.39.0
  google-api-python-client==2.149.0
  google-auth-oauthlib==1.2.1
  ```

### 외부 도구

- **FFmpeg**: `winget install Gyan.FFmpeg` (PATH 자동 추가) 또는 `scoop install ffmpeg`
- **SQLite**: Python 표준 라이브러리 `sqlite3` 모듈 사용 (별도 설치 불필요)
- **Git**: 이미 설치됨 (현재 작업 디렉토리가 git repo)

### OneDrive 동기화 제외 설정

- `output/`, `logs/`, `data/`, `.venv/` 폴더를 OneDrive 동기화에서 제외
- 방법 1: 폴더 우클릭 → "이 장치에 항상 보관 안 함" (파일은 동기화되지만 로컬 캐시 비움 — 부적합)
- 방법 2: OneDrive 설정 → 백업 → 폴더 선택에서 제외 (권장)
- 방법 3: Junction Link로 OneDrive 밖 경로 연결 (`mklink /J output C:\lofi-bot-data\output`)
- → **방법 3 권장** (대용량 영상 파일이 OneDrive 클라우드로 안 올라감)

### .env 템플릿

```
# Suno (Phase 1 필수)
SUNO_API_KEY=

# Anthropic (Phase 4)
ANTHROPIC_API_KEY=

# YouTube (Phase 5) — client_secret.json은 config/에
YOUTUBE_CHANNEL_ID=

# Discord 알림 (Phase 8)
DISCORD_WEBHOOK_URL=
```

### .gitignore

```
.venv/
.env
output/
logs/
data/*.db
config/token.json
config/client_secret.json
__pycache__/
*.pyc
```

## 수정 대상 파일

본 디렉토리에 새로 생성/수정할 파일:

- `requirements.txt` — Python 의존성 (초기 최소)
- `.env` — 실제 API 키 (Suno만 우선)
- `.env.example` — 템플릿 (Git 추적)
- `.gitignore` — 민감 파일/대용량 폴더 제외
- `README.md` — 프로젝트 개요, 실행 방법 (선택, 추후)
- 디렉토리 생성: `scripts/`, `output/{audio,video,final}/`, `logs/`, `config/`, `data/`

## 작업 절차

1. **Python 버전 확인**
   - `python --version` (3.11+ 필요)
   - 없거나 낮으면: `winget install Python.Python.3.11`
2. **FFmpeg 설치 확인**
   - `ffmpeg -version`
   - 없으면: `winget install Gyan.FFmpeg` 후 새 PowerShell 세션
3. **디렉토리 생성**
   - PowerShell: `New-Item -ItemType Directory -Force scripts, output\audio, output\video, output\final, logs, config, data`
4. **OneDrive 동기화 제외 처리** (선택 — 대용량 누적 전에)
   - `output/`, `logs/`, `data/`를 OneDrive 밖으로 Junction Link
   - 또는 OneDrive 설정에서 폴더 제외
5. **가상환경 생성 & 활성화**
   - `python -m venv .venv`
   - `.\.venv\Scripts\Activate.ps1` (PowerShell 실행 정책 막히면 `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`)
6. **`requirements.txt` 작성 후 설치**
   - `pip install -r requirements.txt`
7. **`.env.example` 작성** → 복사해서 `.env` 만들고 Suno 키 입력
8. **`.gitignore` 작성**
9. **동작 확인**:
   - `python -c "import requests, dotenv, anthropic; print('ok')"`
   - `ffmpeg -version`
   - `python -c "import sqlite3; print(sqlite3.sqlite_version)"`

## 안전성 체크리스트

- [ ] `.env`가 `.gitignore`에 포함되어 있는가 (API 키 노출 방지)
- [ ] `config/token.json`, `config/client_secret.json`, `data/*.db`도 `.gitignore`에 포함
- [ ] `.venv/`도 `.gitignore`에 포함 (불필요한 추적 방지)
- [ ] `output/`이 OneDrive 동기화 대상에서 빠져있는가 (대용량 클라우드 업로드 방지)
- [ ] FFmpeg가 PATH에서 동작하는가
- [ ] PowerShell 실행 정책이 venv 활성화 스크립트를 막지 않는가
- [ ] Python 가상환경이 시스템 Python을 오염시키지 않는가 (venv 안에서만 pip 설치)

## 미결정 사항

- **OneDrive 동기화 제외 방법**: Junction Link vs OneDrive 설정에서 제외 — 사용자 환경에 따라 선택
- **Python 설치 방식**: winget vs python.org installer — 이미 설치된 버전 확인 후 결정
- **PowerShell vs CMD vs Git Bash**: 스크립트 실행 환경 — 일단 PowerShell 기본, 필요시 변경
- **README.md 작성 시점**: Phase 0에서 작성할지, Phase 6 통합 이후 작성할지

## 완료 조건 (Done When)

- 본 디렉토리에 `scripts/`, `output/`, `logs/`, `config/`, `data/` 디렉토리 생성 완료
- `.venv/` 가상환경 생성 및 활성화 검증
- `requirements.txt` 의존성 설치 완료
- `python -c "import requests, dotenv, anthropic"` 정상 동작
- `ffmpeg -version` 정상 출력
- `.env` 작성 (Suno 키 포함), `.env.example`/`.gitignore` 작성
- (선택) `output/` 등 OneDrive 동기화 제외 처리

## 다음 단계

Phase 0 완료 후 → Phase 1 (Suno API 단독 테스트) task 문서를 `_pm/tasks/phase1_suno_api/` 에 작성하고 진행
