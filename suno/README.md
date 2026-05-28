# suno/ — Lo-fi 곡 카탈로그

Suno API로 생성할/생성한 Lo-fi 곡들의 **메타데이터**(제목·가사·스타일 프롬프트·상태)를 보관하는 폴더입니다.
실제 오디오 파일(mp3/wav)은 `output/audio/` (Junction → `C:\lofi-bot-data\output\audio\`)에 저장됩니다.

## 디렉토리 구조

```
suno/
├── README.md                # 본 문서
├── _template/
│   └── song_template.md     # 새 곡 추가 시 복사용 템플릿
├── lofi-chill/              # 기본 Lo-fi chill (가장 무난한 베이스 스타일)
├── lofi-jazz/               # Jazz hop, sax/piano 중심
├── lofi-piano/              # 피아노 중심, 감성·미니멀
├── lofi-ambient/            # 앰비언트, 패드 중심 — 수면/명상
└── lofi-rain/               # 빗소리 SFX 포함 Lo-fi
```

장르 폴더는 **Suno에 보낼 스타일 프롬프트와 직결**되도록 음악 스타일로 분류합니다.

## 파일 명명 규칙

```
{NNN}_{slug}.md
```

- `NNN`: 카테고리 내 순번 3자리 (예: `001`, `042`)
- `slug`: 영문 소문자/숫자/하이픈만 (예: `seoul-night-cafe`)
- 예: `lofi-chill/001_seoul-night-cafe.md`

## 곡 파일 포맷

`_template/song_template.md`를 복사해서 사용합니다. 구조:

- **Frontmatter (YAML)**: 제목, 카테고리, 스타일 프롬프트, 무드, 상태, Suno ID, 오디오 파일 경로, 날짜
- **본문 섹션**:
  1. `## Suno 프롬프트` — 실제 Suno에 전달할 프롬프트 (스타일/태그)
  2. `## 가사` — 곡 가사. 인스트루멘탈이면 `[Instrumental]`
  3. `## 노트` — 컨셉/씬/차별화 메모

## 상태(status) 라이프사이클

```
draft        # 기획 단계, 프롬프트/가사 작성 중
  ↓
generating   # Suno API 호출 중
  ↓
generated    # 오디오 파일 받아옴 (audio_file 채워짐)
  ↓
published    # YouTube 업로드 완료 (youtube_id 채워짐)
```

## 사용 예시 (Phase 1+ 워크플로우 예상)

1. 사용자가 `_template/song_template.md` 복사 → `lofi-chill/002_rainy-monday.md` 작성 (제목·프롬프트·가사 채움)
2. `scripts/01_generate_music.py`가 `status: draft`인 파일을 찾아 Suno API 호출
3. 응답 받은 mp3를 `output/audio/`에 저장하고, frontmatter의 `audio_file`/`suno_id`/`status` 업데이트
4. 이후 Phase 5에서 업로드 완료 시 `youtube_id` 채움
