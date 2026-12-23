# 카드 데이터 스키마 초안 (2026-12-24)

## 목적
실제 카드 데이터가 확보되기 전까지, 입력 형식을 미리 정해두기 위한 초안이다. **아래 필드는 구조만 정의한 것이며, 어떤 카드의 실제 값도 포함하지 않는다.**

## 상태
- 초안 (미확정). 실제 데이터 입력 전 사용자 검토 필요.
- 이 문서에는 카드 이름이나 수치를 하나도 채우지 않았다. (PROJECT_RULES.md 2장)

## 제안 필드 (생물 카드)
```
card_id: 고유 식별자 (미정 — 버전별 분리 방식 확정 필요)
name_raw: 원문 표기 그대로의 카드명
version: "2013-naver-gplay" | "2013-tstore" | "unconfirmed" 중 하나 (2012판 존재 확정 전까지 사용 금지)
element: 불 | 물 | 숲 | 빛 | 암 | 미확인
card_type: 생물 | 마법 | 함정 | 장비
rarity: 미정 (등급 체계 자체가 미확인)
attack: 미확인 (출처 없이 숫자 채우지 않음)
defense_hp: 미확인
mana_cost: 미확인
skill_text_raw: 원문 스킬 텍스트 그대로 (확인 전까지 비워둠)
source: 자료 출처 (URL 또는 보관 위치)
evidence_grade: A | B | C
confirmed_date: 확인한 날짜
notes: 버전 간 차이, 충돌하는 주장 등
```

## 제안 필드 (마법/함정/장비 카드)
생물 카드와 공통 필드(card_id, name_raw, version, element, card_type, source, evidence_grade, confirmed_date, notes)를 쓰고, 효과 텍스트(effect_text_raw)와 발동 조건(trigger_condition, 함정만 해당)을 추가로 둔다. 구체적 효과 분류 체계는 실제 카드 자료가 모였을 때 다시 설계한다.

## 다음 단계
1. 실제 카드 자료(스크린샷, 캡처 등) 확보
2. 위 스키마가 실제 자료 형식과 맞는지 검토·수정
3. 검증된 카드부터 순서대로 game-data/에 버전별 파일로 입력

## 미해결 사항
- 등급(rarity) 체계 자체가 미확인
- 2012년판 존재 여부에 따라 version 필드 값 체계가 달라질 수 있음
