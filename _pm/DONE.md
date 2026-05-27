# DONE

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
