---
name: color-check
description: Use when checking color contrast, harmony, or proportion in any made artifact (card news, reel captions, landing pages, logos, packaging) — computes WCAG 2.2 contrast ratios and accent-area share from real pixels, and fails the artifact when a pair does not pass. Brand design systems in your playbook repo override this skill wherever they conflict.
---

# Color Check (색채 검수)

정본 플레이북 `nova/nogo/PROFESSIONAL_BRANDING_PLAYBOOK.md` 4-3(컬러 수 제한)과 함께 쓴다. 이 스킬은 "예쁜 색"이 아니라
**수치로 판정하는 색채 스킬**이다 — 읽히는가(대비)·어울리는가(조화)·역할이 나뉘는가(비율) 중 하나라도 수치 없이 통과하면 그 팔레트는 취향이지 설계가 아니다.

## 판정 기준 (WCAG 2.2 — FACT)

| 항목 | 기준 |
|---|---|
| 본문 텍스트 (AA 1.4.3) | 배경 대비 **4.5:1 이상** |
| 큰 텍스트 (AA 1.4.3) | **3:1 이상** — 18pt(24px) 이상, 또는 14pt 볼드(≈18.66px 볼드) 이상 |
| 본문 텍스트 (AAA 1.4.6) | **7:1 이상** (큰 텍스트 4.5:1) — 목표치, 의무 아님 |
| UI 컴포넌트·의미 있는 그래픽 (AA 1.4.11) | 인접 색 대비 **3:1 이상** |
| 반올림 금지 | 4.499:1은 4.5:1 **불합격**이다. 소수 둘째 자리까지 기록한다 |
| 예외 | 장식용 텍스트·로고/브랜드명 텍스트·비활성 UI는 1.4.3 면제. 단, 면제라고 가독성을 포기한다는 뜻이 아니다 |

## 비율 판정 — 액센트 상한 10% (INFERENCE — 천장 규칙)

- 가시 면적 기준 주색 60% / 보조색 30% / **액센트 10%**. 60-30-10은 실증 법칙이 아니라 기억술이다 —
  운용 규격은 "정확한 60/30/10을 맞추라"가 아니라 **"액센트 상한 10%를 넘기지 말라"**는 천장 규칙이다.
- 채도 높은 브랜드색(예: your brand 오렌지 #FF7A00)은 흰 배경 위 본문 대비가 2.61:1이라 본문용으로 쓸 수 없다 —
  브랜드색은 본문색이 아니라 **액센트(10%)** 자리다. (실측: `check_contrast.py`로 확인)
- 색만으로 정보를 전달하지 않는다 (WCAG 1.4.1 — 색 외에 아이콘·텍스트·형태로도 구분되는가).

## 실행 — 스크립트 (Pillow는 이미 설치됨, 대비 계산은 의존성 0개)

```bash
# 색상 쌍 검수 (역할: body | large | ui | aaa)
python3 scripts/check_contrast.py --pairs FFFFFF:111111 FF7A00:FFFFFF --roles body,body
# 이미지 액센트 면적 검수 (상위 색상 포함)
python3 scripts/check_contrast.py --image board.png --accent FF7A00 --top 8
```

출력은 JSON이다. `ok: false`면 검수 실패 — 실패 쌍을 고치고 다시 검수한다. 스크립트 없이 감으로 대비를 판정하지 않는다.

## 체크리스트

- [ ] 모든 본문 텍스트 쌍의 대비율을 소수 둘째 자리까지 계산·기록했는가 (AA 4.5:1 / 큰 텍스트 3:1)?
- [ ] UI 컴포넌트·그래픽 핵심 부분의 3:1을 확인했는가?
- [ ] 조화 유형을 이름으로 말할 수 있는가 (단색/유사/보색/삼각 중 1개)?
- [ ] 액센트 면적이 가시 면적의 ~10%를 넘지 않는가?
- [ ] 색만으로 정보를 전달하지 않는가?

## 초보 오류

- "눈에 잘 보인다"는 감으로 대비를 판정 / 브랜드색을 본문색으로 그대로 사용 /
  이미지 위 텍스트에 대비 계산 없이 반투명 박스만 덧댐 / 4.49:1을 "거의 통과"로 처리.

## GTE 주의

"보색이 시선을 끈다"는 관찰(OBSERVATION)이지, "보색이 전환율을 높인다"는 검증된 FACT가 아니다.
전환율 주장은 실측(A/B) 없이는 UNKNOWN으로 남긴다.
