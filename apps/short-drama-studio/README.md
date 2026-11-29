# 🎬 숏드라마 스튜디오 (웹)

세로 9:16 숏드라마를 **대본 → 바이블 → 에셋 → 키프레임 → 영상** 5단계로 만드는 단일 HTML 스튜디오입니다.
파일 하나(`short-drama-studio.html`)로 열리며, 데모 프로젝트 「직장인 타임슬립 복수극」 4컷이 들어 있어
바로 5단계를 모두 눌러볼 수 있습니다.

## 열기

```
work/short-drama-studio/short-drama-studio.html
```

브라우저에서 열면 끝입니다. 빌드·서버·설치가 필요 없습니다.

## 5단계

| 단계 | 하는 일 | 핵심 |
|---|---|---|
| **1. 대본** | 주제·장르·톤·컷 수 → 기승전결 대본 | `DeepSeek로 대본 생성` 또는 `오프라인 템플릿`. 대사·내레이션·길이 직접 수정 |
| **2. 대본 구분** | 인물/장소 바이블 + 컷별 카메라 모션 + 자막 타임라인 | 영문 고정 프롬프트(외모·의상·장소)를 모든 컷에 복사 |
| **3. 에셋** | 캐릭터/배경 마스터 시트 업로드·미리보기 | 시트 프롬프트 복사 → 외부 이미지 생성기(`images` CLI)로 제작 |
| **4. 키프레임** | 컷별 9:16 키프레임 | 컷 프롬프트 + `images` CLI 명령을 컷마다 복사 |
| **5. 영상** | 모델 선택 · 예상 크레딧 · 9:16 미리보기 · 내보내기 | Muse 1크레딧/컷 vs Veo 3.1 100크레딧/컷 실시간 계산 |

## 크레딧 단가와 1편 비용

| 모델 | 해상도 | 단가 | 4컷 1편 | 5컷 1편 | 8컷 1편 |
|---|---|---|---|---|---|
| **Muse AI Video** (`/video-gen/meta`) | 720p · portrait 9:16 | **1크레딧/컷** | 4크레딧 | 5크레딧 | 8크레딧 |
| **Veo 3.1** (`/video-gen/veo`) | 1080p · 9:16 | **100크레딧/컷** | 400크레딧 | 500크레딧 | 800크레딧 |

- 현재 계정 잔여 크레딧은 3,779(2026-11-25 읽기 전용 조회). Muse 4컷은 잔여의 0.1%, Veo 4컷은 약 10.6%를 씁니다.
- **초안은 Muse, 최종만 Veo**가 기본 전략입니다. 키프레임이 좋으면 Muse만으로도 충분한 경우가 많습니다.
- 크레딧의 원화 환산은 VidoGrid 결제 플랜에 따라 다르므로 결제 페이지에서 확인하세요.

## API 키 (안전 규칙)

- 웹 UI는 키를 **HTML에 적지 않습니다.** `API 설정`에서 입력하면 이 브라우저의 `localStorage`에만 저장됩니다.
- DeepSeek 키가 없거나 브라우저 CORS로 막히면 **오프라인 템플릿**으로 대본을 만들고, 정식 생성은 CLI가 맡습니다.
- VidoGrid 렌더는 버튼을 누를 때 **크레딧 차감을 한 번 더 확인**합니다. 브라우저에서 CORS로 막히면 같은 일을 하는 CLI 명령을 복사해 실행하세요.

## CLI 파이프라인과 연결

```bash
# 대본~키프레임 JSON (네트워크 없이)
python3 pipelines/short-drama-studio/produce_drama.py --topic "직장인 타임슬립 복수극" --cuts 4 --dry-run

# 실제 DeepSeek 대본 + images CLI 시트/키프레임 + 스틸로 완성본 조립
python3 pipelines/short-drama-studio/produce_drama.py --topic "..." --cuts 4 --images auto --assemble --allow-stills

# 유료 렌더(승인 필요): Muse 4컷 = 4크레딧
python3 pipelines/short-drama-studio/produce_drama.py --topic "..." --cuts 4 --model muse --render --yes-credits
```

- 웹에서 `JSON 열기`로 `pipelines/short-drama-studio/projects/<id>/project.json`을 불러오면 같은 프로젝트를 이어서 편집합니다.
- 웹에서 `내보내기`한 JSON은 다시 CLI 프로젝트로 쓸 수 있습니다(이미지는 경로 참조).

## 데모

- 데모 대본·바이블·키프레임 4장은 CLI로 실제 생성한 결과입니다(이미지 6장은 `images` CLI 사용).
- 완성본 MP4(스틸 기반, 1080×1920 · 24fps · 24.17초):
  `downloads/직장인타임슬립복수극_숏드라마_데모.mp4`
  (원본: `pipelines/short-drama-studio/projects/직장인-타임슬립-복수극-27e9bc/final_drama.mp4`)
- 참고: 이미지 모델이 화면 속 문서·간판에 임의의 글자를 그리는 경우가 있습니다. 프롬프트에 `no text`를 넣어도
  완전히 사라지지 않으므로, 중요한 컷은 키프레임을 직접 교체하세요.
- 미리보기 캔버스는 클립이 없을 때 키프레임을 천천히 밀어 넣는(Ken Burns) 방식으로 재생하며,
  `WebM/MP4 내보내기`는 화면을 실시간 녹화합니다(무음). 자막·제목·배지가 그대로 구워집니다.

## 검증

```bash
python3 pipelines/short-drama-studio/tools/validate_ui.py            # 기본(약 8초)
python3 pipelines/short-drama-studio/tools/validate_ui.py --export-test   # MP4 내보내기까지 실제 녹화 검증
```

> 이 작업 환경의 headless Chromium은 시스템 라이브러리가 비어 있어, 검증 스크립트가 `.apt/root`에 풀어 둔
> 라이브러리를 `LD_LIBRARY_PATH`로 자동 연결합니다(없으면 무시).

- CSS 구조 + JS 문법(Chromium `new Function` 컴파일), 5단계 탭, 크레딧 계산(Muse 4 / Veo 400),
  데모 이미지 로드, 플레이어 캔버스 렌더, PC/모바일 가로 스크롤 0, 콘솔 에러 0을 확인하고
  스크린샷(`preview*.png`)을 남깁니다.
