# STATUS

**Claude 마지막 확인**: 2026-05-28 16:41:36

## 현재 상태

- **프로젝트**: Lo-fi YouTube 자동화 (lofi-bot)
- **목표**: AI로 Lo-fi 음악/영상 생성 → YouTube 자동 업로드 → 광고 수익 (패시브 인컴)
- **단계**: Phase 0 완료 → **Phase 1 (Suno API 단독 테스트) 진행 대기**
- **실행 환경**: Windows 11 / Python 3.11.9 + venv `.venv` (네이티브)
- **코드 위치**: 본 디렉토리 (`c:\Users\pc\OneDrive\.claude\project\ai-music\`) 바로 아래
- **외부 데이터**: `C:\lofi-bot-data\` (Junction Link로 `output/`, `logs/`, `data/` 연결)

### 설치된 도구
- Python 3.11.9 (`py -3.11` 또는 `.venv\Scripts\python.exe`)
- FFmpeg 8.1.1 (PATH 등록됨 — 새 PowerShell 세션 필요)
- Python 패키지: requests 2.32.3, python-dotenv 1.0.1, anthropic 0.39.0, google-api-python-client 2.149.0, google-auth-oauthlib 1.2.1

## 최근 변경

### ✅ Phase 0: Windows 환경 준비 (2026-05-27, a6d328d)
Python 3.11 venv + FFmpeg + 디렉토리 구조 + Junction Link 구축 완료. Phase 1 진행 가능 상태.

### ✅ suno/ 곡 카탈로그 구조 (2026-05-28, 커밋 예정)
음악 스타일 기준 5개 카테고리(lofi-chill/jazz/piano/ambient/rain) + 곡 메타데이터 .md 템플릿 + 카테고리별 Suno 프롬프트 가이드 README 작성.

## 메모

- 새 PowerShell에서 FFmpeg가 안 잡히면 PATH 재로드: `$env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")`
- venv 활성화 (PowerShell): `.\.venv\Scripts\Activate.ps1` — 실행정책 막히면 `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`
- `.env`에 실제 Suno API 키 입력 필요 (Phase 1 시작 전)
- 빈 폴더 `_pm/tasks/phase0_env_setup`는 OneDrive 잠금으로 삭제 보류 — 추후 처리
