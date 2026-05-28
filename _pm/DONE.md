# DONE

### 2026-05-28 — suno/ 곡 카탈로그 구조 설계
Phase 1 진행 전 사전 작업으로, Suno 곡 메타데이터(제목·가사·프롬프트·상태) 보관 폴더 구조 구축
- **배경**: Phase 1에서 곡을 생성하려면 입력 프롬프트와 결과 메타데이터를 체계적으로 관리할 카탈로그가 필요. 사용자 요청으로 `suno/장르/...` 구조 제안
- **변경**:
  - 분류 기준: 음악 스타일 (Suno 프롬프트와 직결)
  - 5개 카테고리: `lofi-chill`, `lofi-jazz`, `lofi-piano`, `lofi-ambient`, `lofi-rain`
  - 곡 파일 포맷: YAML frontmatter(제목/카테고리/스타일/상태/Suno ID/오디오 경로/날짜) + 본문(프롬프트/가사/노트)
  - 상태 라이프사이클: draft → generating → generated → published
  - 각 카테고리에 추천 Suno 프롬프트 예시 README 작성
- **파일**: `suno/README.md`, `suno/_template/song_template.md`, `suno/lofi-*/README.md` × 5

### 2026-05-27 — Phase 0: Windows 환경 준비
Lo-fi 자동화 파이프라인의 Windows 네이티브 Python 실행 환경 구축
- **배경**: 원본 가이드는 Linux/Docker였으나 Windows 네이티브로 전환. Python 3.11 + venv 기반으로 Phase 1~8을 진행할 수 있도록 베이스를 마련
- **변경**:
  - Python 3.11.9 winget 설치, FFmpeg 8.1.1 winget 설치
  - 가상환경 `.venv` 생성, requirements.txt 의존성 설치 (requests, dotenv, anthropic, google-api-python-client, google-auth-oauthlib)
  - `C:\lofi-bot-data\` 외부 데이터 디렉토리 + Junction Link 생성 (output, logs, data → OneDrive 동기화 회피)
  - `scripts/`, `config/` 디렉토리 생성
  - `.gitignore`, `.env.example`, `.env`(빈 템플릿), `requirements.txt` 작성
  - 검증: Python 3.11.9, SQLite 3.45.1, anthropic 0.39.0, FFmpeg 8.1.1 모두 정상
- **파일**: `requirements.txt`, `.gitignore`, `.env.example`, `.env`, `_pm/*`, Junction(`output`/`logs`/`data`)
- **상세**: [_pm/done/20260527_phase0_env_setup/](done/20260527_phase0_env_setup/)
