---
name: shorts-subtitle-templates
description: "운전자동화(@unjeon_auto) 역설계 쇼츠 템플릿 2종(STEP 카드 쇼츠·도식 쇼츠)으로 9:16 세로 쇼츠를 만들 때 사용한다. 정밀판(step_cards_precise·diagram_precise)이 기본이며, 하단 자막은 원본 30fps 전 프레임 실측 규격(카라오케 색 3종·어절 경계 즉시 전이·≤5어절 청크 / 노랑 박스 #FDCF1F·착지 팝 1.13→1.0·불투명 바 #050C18)을 그대로 따른다. 스펙 JSON을 작성해 render_shorts_templates.py로 렌더링하는 절차와 입력 형식이 목적일 때 적용한다."
include_in_prompt: false
---

# 쇼츠 자막 템플릿 (STEP 카드 · 도식) — 정밀판 정본



운전자동화(@unjeon_auto) 영상 2종(본글 STEP 카드 포맷·인용글 도식 포맷)을 역설계한 쇼츠 템플릿의 사용 규격이다. 템플릿·렌더러는 your playbook repo에 있고, 이 스킬은 **어떤 템플릿을 기본으로 쓰고 자막을 어떤 수치로 구현해야 하는지**를 고정한다.

## 기본 규칙 (사용자 확정 2026-12-02)

- **your brand(@yourbrand) 쇼츠의 STEP 카드는 「your brand 스타일 1번」이 기본이다** — `"template": "step_cards_brand"`. STEP 구조·자막 메커니즘은 정밀판과 같고 비주얼만 your brand 브랜드(v4 디자인 시스템: 크림 지면·액센트 #E5491C·Pretendard·모노 숫자·CTA 마지막 컷 캐릭터)로 입힌 판이다. your brand 쇼츠는 기존 템플릿(V2 에디토리얼 릴스)과 your brand 스타일 1번, 두 가지를 적용한다.
- **레퍼런스는 구조·메커니즘만 참고한다 — 비주얼 스타일 복제 금지** (2026-12-02 사용자 원칙: "브랜드 아이덴티티는 만들어가는거야"). 자막 현재 어절 색도 레퍼런스의 그린(#02C55A)이 아니라 your brand 액센트(#E5491C)를 쓴다.
- **정밀판이 정본이다.** your brand 외 범용 새 쇼츠는 스펙 JSON의 `"template"`에 반드시 `step_cards_precise` 또는 `diagram_precise`를 쓴다.
- v1 근사판(`step_cards`·`diagram`)은 **보존용으로만** 쓴다 — v1으로 새로 만들지 않는다. v1 스냅샷은 `templates/shared/shorts_templates_v1/`에 동결돼 있고 수정하지 않는다.
- 자막 수치를 임의로 바꾸지 않는다. 아래 규격은 원본 30fps 전 프레임 픽셀 실측값이며, 바꾸려면 원본 재측정 근거가 필요하다.

## 어떤 단위에 어떤 템플릿을 쓰나

| 템플릿 (정밀판) | 길이 | 쓰는 단위 |
|---|---|---|
| `step_cards_precise` | 약 25~30초 (훅 6초 → STEP 5~7개 × 약 2.5초 → CTA 약 6.5초) | 절차·방법 자체가 콘텐츠인 단위 — 꿀팁, 방법 요약, 체크리스트형 노하우 |
| `step_cards_brand` | 동일 (your brand 스타일 1번) | your brand(@yourbrand) 쇼츠의 STEP 카드 기본형 — 구조·자막 메커니즘은 정밀판과 같고 스킨만 your brand 브랜드 |
| `diagram_precise` | 45~60초 (상한 90초, 챕터 5개 기본·4~6 허용) | 왜 그런지 풀어 설명하는 단위 — 기능 1개의 원리·과정·비교 해설 (고정 무대 1개 + 카메라 무브, 하드 컷 0개) |

판단 기준: STEP이 곧 내용이면 STEP 카드, 무대(기능 화면) 위에서 벌어지는 이야기가 내용이면 도식.

## 하단 자막 규격 (실측 정본 — 요약)

전 수치의 근거·측정 방법은 `templates/shared/shorts_templates/SUBTITLE_EFFECT_SPEC.md`, 역설계 과정은 리뷰 문서 §11이다.

### 본글 (STEP 카드) — 어절 카라오케

- 위치: 자막 블록 중심 **y≈1570** (높이의 81.8%) 고정 — 줄 수가 바뀌어도 중심 고정(중앙 앵커). 배경·외곽선·그림자 없음.
- 폰트 ≈92px, 줄간격 102px (line-height ≈1.11).
- 상태 색 3종: 대기 **#C1B9AD** / 현재 **#02C55A** / 완료 **#1B1814**.
- 전이: 어절 경계에서 **1프레임(1/30초) 이내 즉시** — 단어 내부에서 차오르거나 섞이는 중간 상태 없음. 어절 표시 시간은 발화 길이에 비례, 음성 정렬 오차 ±0.25초 이내.
- 청크 규칙: 문장을 **≤4~5어절 청크**로 분할해 순차 표시. 1줄 기본, 폭이 크면 2줄 (줄바꿈은 어절 경계, 가운데 정렬). 청크 교체 시 첫 어절이 즉시 현재색.
- 장면 전환(약 0.3초 수평 팬) 때는 자막도 장면과 함께 슬라이드한다.
- **하단 자막에 핵심어 고정 강조는 없다** — 완료된 어절은 핵심어 포함 전부 완료색으로 굳는다. 고정 강조는 헤드라인·알약 배지 등 자막 외 요소 전용이다 (v1의 자막 `hl` 고정 강조는 정밀 측정으로 정정·제거됨).

### 인용글 (도식) — 노랑 박스 자막 바

- 바: 상단 **y1306** 고정, 높이 **102px 고정** (1줄 전용 — 긴 문장은 절 단위 청크로 분할), 너비 = 텍스트 폭 + 좌우 ≈38px.
- 바 색 **#050C18 불투명**, 모서리 반경 ≈20px.
- 폰트 ≈57px, 줄박스 74px. 상태 색: 완료 **#F8F9FC** / 대기 **#8C94A8** / 현재 어절은 노랑 박스 + 글자 #050C18.
- 박스: 색 **#FDCF1F**, 패딩 좌우 13~15px·상하 13~14px, 높이 74px, 모서리 반경 ≈12px.
- 이동: 어절 경계에서 **즉시 점프** (중간 위치 없음, 슬라이드 아님). 박스가 떠나는 즉시 지난 어절은 완료색으로 복귀.
- **착지 팝**: 새 어절에 닿을 때 약 **1.13배에서 시작해 약 5프레임(0.13~0.20초)에 걸쳐 1.0배로 수축** (중심 고정, 너비·높이 동시). 자막 교체 직후 약 2프레임(≈0.07초)은 박스 없음.
- 어절 1개 문장: 바가 그 어절 폭으로 줄고 박스가 바 대부분을 채운다 (바 전체를 칠하는 모드 없음).
- 퀴즈 구간에서는 자막 바 자체가 사라진다 (퀴즈 카드가 대체).

## 경로

| 대상 | 경로 |
|---|---|
| 템플릿 (정밀판) | `templates/shared/shorts_templates/step_cards_precise.html` · `diagram_precise.html` |
| 템플릿 (your brand 스타일 1번) | `templates/shared/shorts_templates/step_cards_brand.html` — `"template": "step_cards_brand"`, 파라미터는 정밀판 STEP 카드와 동일 |
| 템플릿 (v1 근사·보존) | `templates/shared/shorts_templates/step_cards.html` · `diagram.html` / 스냅샷 `templates/shared/shorts_templates_v1/` |
| 자막 규격 정본 | `templates/shared/shorts_templates/SUBTITLE_EFFECT_SPEC.md` |
| 사용법 문서 | `templates/shared/shorts_templates/SHORTS_TEMPLATES.md` (파라미터 전표 포함) |
| 렌더러 | `code/scripts/render_shorts_templates.py` |
| 역설계 리뷰 | `media-refs/reviews/UNJEON_TOKEN_DIET_REFERENCE_REVIEW.md` §10(v1 근사 규격) · §11(정밀 규격) |


## 실행

```bash
  --spec <스펙.json> --out <출력.mp4> [--keep-frames] [--no-audio] [--dry-run]
```

- 렌더러는 정밀판과 기본판을 같은 타임라인·검증 규칙으로 처리한다 (`*_precise`는 자막 규격만 다름). 스펙의 `"template"` 값으로 판을 고른다.
- 오디오 에셋(`code/assets/audio/` BGM·SFX WAV)이 비어 있으면 먼저 `scripts/make_reel_audio.py`를 실행해 합성한다 (무음 렌더 금지 — 기존 릴스 절차와 동일).
- `--keep-frames`로 검수 프레임 5장(first/quarter/mid/three_quarter/last)을 남기고, 발행 전 눈검수가 기본이다.
- 금지 키 가드: 스펙 어디에든 `underline`·`neon`·`glow`·`neon_border` 키가 있으면 렌더가 실패한다.
- 종료 코드: 0 성공 / 1 스펙 오류 / 2 렌더 실패.

## 입력 JSON 형식 (핵심만 — 전표는 SHORTS_TEMPLATES.md)

### step_cards_precise

```json
{
  "template": "step_cards_precise",
  "logo": "…", "logo_hl": "…",
  "hook": {
    "headline1": "…", "headline2": "…", "marks": [["부분문자열", "a"]],
    "bubbles": ["…"],
    "stamp": "…",
    "captions": [{"text": "질문 문장", "hl": []}, {"text": "단정 문장", "hl": []}, {"text": "오퍼 문장", "hl": []}]
  },
  "steps": [
    {"name": "소제목", "headline1": "…", "headline2": "…", "sec": 2.5,
     "caption": "어절 카라오케 자막 문장", "visual": "stack", "items": [{"icon": "…", "text": "…"}]}
  ],
  "cta": {"headline1": "…", "headline2": "…", "keyword": "댓글 키워드", "caption": "…"}
}
```

- 훅 자막은 **질문→단정→오퍼 정확히 3문장** 고정. `cta.keyword`가 없으면 렌더 실패 (CTA 장치 없는 쇼츠 금지).
- STEP `visual` 종류: `stack` · `list` · `doc` · `sessions` · `grid` · `roles` · `chips` (데이터 형식은 사용법 문서의 비주얼 표 참조).
- 정밀판 자막은 청크 분할(≤5어절·2줄)을 템플릿이 자동 처리한다 — `caption`은 문장 통째로 넣으면 된다. 자막 `hl`(핵심어 고정)은 정밀판에서 쓰지 않는다.

### diagram_precise

```json
{
  "template": "diagram_precise",
  "title": "질문형 타이틀", "title_hl": ["강조 부분"],
  "stage": {
    "nodes": [{"id": "n1", "icon": "…", "label": "…", "x": 20, "y": 30, "show": 0, "hot": false}],
    "edges": [{"from": "n1", "to": "n2", "show": 1}]
  },
  "chapters": [
    {"name": "챕터명", "sec": 10, "focus": {"x": 50, "y": 50, "scale": 1.4},
     "captions": [{"text": "자막 문장"}], "marks": [], "callouts": []}
  ],
  "quiz": {"q": "…", "options": ["…", "…"]},
  "next": "다음 이야기 예고 문구"
}
```

- 타이틀은 전 구간 고정. 전개 순서 규격: 질문 제시 → 후보·원인 열거 → 비교 → 반전(챕터 2~3 경계) → 결론 → 퀴즈.
- 콜아웃·마크는 그 챕터 `focus`가 비추는 범위 안에 둔다 (줌 배율이 크면 범위 밖 요소는 잘린다).
- 자막 `hl`은 도식 자막 바에서 쓰지 않는다 (콜아웃·타이틀 강조 전용).

## 샘플


## v1과의 차이 (자막만, 한 줄 요약)

v1은 폰트·색·바가 전부 근사치이고 도식 박스에 착지 팝이 없으며 자막 핵심어 고정이 잘못 들어가 있었다 — 정밀판은 실측 색·92px/57px 폰트·청크 분할·팝 1.13→1.0으로 교체한 판이다. 상세 대조표는 `SUBTITLE_EFFECT_SPEC.md` §C.

## 글로우 리액션 템플릿 (2026-12-27 신설 — 자체 템플릿)
- 규격: 훅 0~1.0s(상단 시안 글로우+빨간 원/화살표+하단 빨강 글로우) → 본편 자막 y=64% 중심·굵은 이탤릭·흰 글자 검정 외곽선·핵심어 1개 네온 글로우·등장 팝 1.15→1.0/0.12s·청크 1~3어절 0.7~1.8s 교체 → 감정 피크 컬러 플래시+펀치줌, 채도 1.25·대비 1.08·비네트, 현장음 -12 LUFS.
- 배경 겹침 금지 (2026-12-27 사용자 지적): 타이틀·자막 뒤에 반투명 검정 스크림 밴드+그림자를 깔아 배경과 분리한다. 소스에 박힌 텍스트 위에 겹쳐 쓰지 말고 깨끗한 소스를 쓴다.
- 동그라미 조건부 (2026-12-27 사용자 지적): 빨간 원+화살표는 강조할 사물·사람이 있을 때만 그 위치(hook.subject label+좌표)에 놓고, 없으면 생략한다. 장식용 원 금지.
- 적용처: 현장 리액션·감동 서사형 (your brand 현장편·your brand·오토클리핑). 정보형 STEP/도식과 병행 금지(자막 체계 충돌).
- 훅 글자 배치 2종 (v5, 2026-12-27 사용자 지적): 동그라미 없으면 글자 배치를 다시 한다 — 원만 빼면 상단 9%·하단 36% 사이가 빈 공간으로 남는다. subject 있으면 상단 9%+원+하단 36%(폰트 84), 없으면 2줄 훅 블록 y=12.5%/24.5% 폰트 96으로 붙여 쌓는다. 렌더러 hook_layout 자동 판정, 스크림 유지, 자막 y=64%. 수정본 샘플은 새 파일명으로 전달(캐시 구본 방지).
- 스토리 설계·색상 유연 (v6, 2026-12-27 사용자 지시): 후킹 스토리 템플릿은 스토리보드(비트·감정 곡선·자막 role) 설계 산출물 없이는 제작 금지 — 렌더러 storyboard_gate가 차단한다. 후킹 구조 hook(결론 선제시)→setup→build→peak→twist→recover(주제 문장 회수)→close. 텍스트 색상은 고정 네온이 아니라 spec.palette(neon/warm-family/price-alert/calm-info/mono 또는 커스텀)로 소재·배경·브랜드에 맞춰 고르고, 스크림 대비비 3.0 가독성 검사는 유지(미달 시 명도 자동 보정).
