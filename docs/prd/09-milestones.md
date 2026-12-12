# 09. 마일스톤

| 제품 | 버전 | 최종 수정 | 관련 가설 |
|---|---|---|---|
| FlagLog | 0.3 | 2026-12-12 | H1~H5 |

마일스톤은 기능 묶음이 아니라 **검증 단위**다. 종료 조건은 `05-metrics.md` 목표치를 인용한다.

## 1. 마일스톤 개요

| ID | 이름 | 기간 | 검증 가설 | 핵심 산출물 | 종료 조건 | No-Go 시 |
|---|---|---|---|---|---|---|
| MS0 | 문제·참여 의향 검증 | W1~W2 (12/12~12/25) | H2, H1 | E1 설문 결과, 베타 참여자 명단 | M2 ≥ 50%, M1 ≥ 60% | P1 (M2 미달) / P2 (M1 미달) |
| MS1 | 실제 참여·첫 시작 검증 (Concierge) | W3~W4 (12/26~01/08) | H2, H5 | 2주 운영 기록 시트, 주간 랭킹·추천 문제 2회 | M3 ≥ 60%, M7 ≥ 50% | P1 |
| MS2 | 리텐션 검증 (Single-feature 웹) | W5~W6 (01/09~01/22) | H3 | Streamlit 웹, PostHog 이벤트 | M4 ≥ 40% | P3 |
| MS3 | 추천 유입 검증 | W7~W8 (01/23~02/05) | H4 | 공유 카드, 초대 링크 | M5 ≥ 0.3 | P4 |

## 2. 마일스톤 상세

### MS0 — 문제·참여 의향 검증 (W1~W2)
- 검증 가설: H2 (주), H1 (보조)
- MVP 유형: Concierge 준비 단계 — 익명 설문
- 산출물: E1 설문 응답(5명 이상), 베타 참여 신청자 명단, `experiments/cycle-1/` 결과 정리
- 종료 조건: M2 ≥ 50%, M1 ≥ 60% (응답 5명 이상)
- 결과 (Cycle 1, 2026-12-12): **Go** — M2 50%, M1 90% (N=10). H2 "의향 확인", H1 검증됨, H5 신규
- Go: H2 "의향 확인" 표시 → MS1에서 베타 참여자 대상 Concierge 기록표 운영으로 행동 검증 시작
- No-Go: M2 < 30% → `10-risks-and-pivot.md` P1. M1 < 40% → P2. 회색 지대 → 설문 6번 장벽 1개 수정 후 재설문 1회
- 담당: PM (07 §1)

### MS1 — 실제 참여·첫 시작 검증 (W3~W4)
- 검증 가설: H2, H5
- MVP 유형: Concierge (Google Forms 기록 + Sheets 주간 랭킹 + 주간 추천 입문 문제, 회장이 수동 집계)
- 산출물: 2주치 기록 시트, 주간 랭킹 공지 2회, 정성 피드백 메모
- 종료 조건: M3 ≥ 60% (베타 참여자 기준), M7 ≥ 50% (0문제 참여자 기준)
- Go: MS2에서 기록·랭킹 자동화 웹 구축
- No-Go: M3 < 30% 또는 M7 < 25% → P1. 회색 지대 → 리마인드 방식 변경·추천 문제 난이도 하향 후 1주 연장
- 담당: PM + 문제 큐레이터 (07 §1)

### MS2 — 리텐션 검증 (W5~W6)
- 검증 가설: H3
- MVP 유형: Single-feature (Streamlit 기록·랭킹 웹)
- 산출물: Streamlit 웹, Supabase 스키마, PostHog 이벤트 5종, Feature Flag 1개
- 종료 조건: M4 ≥ 40% (1주차 기록자 기준)
- Go: MS3에서 공유 기능 추가, B 세그먼트 접촉
- No-Go: M4 < 20% → P3. 회색 지대 → "같은 문제 푼 사람" 알림 추가 후 1사이클 재실험
- 담당: 풀스택(본인) + 데이터 분석(본인) (07 §1)

### MS3 — 추천 유입 검증 (W7~W8)
- 검증 가설: H4
- MVP 유형: Single-feature + 공유 카드
- 산출물: 주간 공유 카드 이미지, 초대 링크, 타 대학 동아리 1곳 접촉 기록
- 종료 조건: M5 ≥ 0.3 (2주 창)
- Go: B 세그먼트(타 대학 동아리) 확장 PRD v0.2 작성
- No-Go: M5 < 0.1 → P4. 회색 지대 → 공유 채널 변경 후 1사이클 재실험
- 담당: PM + 디자인(도구 대체) (07 §1)

## 3. GitHub 매핑

| PRD 요소 | GitHub |
|---|---|
| MS0~MS3 | Milestones `MS0-문제참여검증`(due 12/25), `MS1-실제참여검증`(01/08), `MS2-리텐션검증`(01/22), `MS3-추천유입검증`(02/05) |
| H# | Issue · 라벨 `hypothesis` · 제목 `H2: 동아리원은 주간 기록·랭킹에 실제로 참여한다` |
| E# | Issue · 라벨 `experiment` · 템플릿 `.github/ISSUE_TEMPLATE/experiment.md` · Projects: Backlog → Running → Analysis → Shipped/Killed |
| MVP In 기능 | Issue · 라벨 `mvp` · 본문 `Validates: H#` |
| M# 지표 | MS2부터 `metrics.yml` 수집 · 임계값 미달 시 자동 Issue |

## 4. 일정

```mermaid
gantt
  title FlagLog 마일스톤
  dateFormat YYYY-MM-DD
  section MS0
  문제·참여 의향 검증 :m0, 2026-12-12, 14d
  section MS1
  실제 참여·첫 시작 검증 :m1, after m0, 14d
  section MS2
  리텐션 검증 (웹) :m2, after m1, 14d
  section MS3
  추천 유입 검증 :m3, after m2, 14d
```
