# TODO

## 진行 중

(현재 진행 중인 작업 없음 — Phase 1 시작 대기)

## 다음 작업 후보

- **Phase 1**: Suno API 단독 테스트 (`scripts/01_generate_music.py`)
  - 검증: 원하는 Lo-fi 품질이 나오는가? 트랙 길이 전략(1트랙 무한루프 vs 크로스페이드)
  - 사전 작업: `.env`에 `SUNO_API_KEY` 입력
- **Phase 2**: AI 영상 클립 생성 단독 테스트 (`scripts/02_generate_video.py`)
  - Runway Gen-3 / Kling / Luma 중 선택 (가성비 비교)
- **Phase 3**: FFmpeg 합성 단독 테스트 (`scripts/03_compose_video.ps1` 또는 `.py`)
  - 클립 루프 + 오디오 결합 + (선택) 비 오버레이
- **Phase 4**: 메타데이터 생성 단독 테스트 (`scripts/04_generate_metadata.py`)
  - Claude API로 제목/설명/태그 15개/챕터 JSON 생성
- **Phase 5**: YouTube 업로드 단독 테스트 (`scripts/05_upload_youtube.py`)
  - OAuth 2.0 데스크탑 앱, `unlisted` 업로드, `synthetic content` 플래그
- **Phase 6**: 파이프라인 통합 (`pipeline.py` + SQLite `data/jobs.db`)
- **Phase 7**: 자동화 & 스케줄링 (Windows Task Scheduler, 매일 새벽 3시)
- **Phase 8**: 모니터링 & 알림 (Discord 웹훅, RotatingFileHandler, 디스크 자동 정리)

## 잡일

- `_pm/tasks/phase0_env_setup/` 빈 폴더 삭제 (OneDrive 잠금 해제 후)

## 새 작업 추가

(여기에 새 작업이 들어오면 "진행 중"으로 옮기고 시작 여부 확인)

## 횡단 결정사항

- **차별화 전략**: 한국 특화 무드 / 백엔드 개발자 BGM / 계절·날씨 기반 / 24/7 라이브 — Phase 1 이후 결정
- **DB**: SQLite(초기) → 필요 시 PostgreSQL
- **알림**: Discord 웹훅
- **비용 목표**: 월 30영상 기준 ~$165 (Kling 사용 시 절반 이하)
- **OneDrive**: `output/`/`logs/`/`data/`는 Junction Link로 `C:\lofi-bot-data\`에 연결 — 처리 완료
