# 08. 기술 스택

| 제품 | 버전 | 최종 수정 | 관련 가설 |
|---|---|---|---|
| FlagLog | 0.1 | 2026-12-12 | 전체 |

선택 원칙: ① 2주 내 첫 사용자 도달 ② 분석 이벤트 심기 쉬움 ③ Feature Flag 가능 ④ 팀이 이미 아는 것(Python) ⑤ 무료로 시작

## 1. 아키텍처 개요

```mermaid
flowchart LR
  subgraph MS0~MS1 Concierge
    U1[동아리원] -->|기록| GF[Google Forms]
    GF --> GS[(Google Sheets\n랭킹·집계)]
    GS -->|월요일 캡처 공유| KT[COLONY 단톡방]
  end
  subgraph MS2~MS3 Single-feature
    U2[동아리원] --> ST[Streamlit 웹]
    ST --> SB[(Supabase Postgres)]
    ST -. 이벤트·Feature Flag .-> PH[PostHog Cloud]
    GA[GitHub Actions metrics.yml] -->|일 1회 집계| SB
  end
```

## 2. 계층별 스택

| 계층 | 선택 | 선택 근거 (MVP 관점) | 검토한 대안 | 월 비용 (예상) | 리스크 / 전환 조건 |
|---|---|---|---|---|---|
| 프론트엔드 | MS0~MS1 Google Forms → MS2 Streamlit | ① 폼은 설정 30분, ④ Streamlit은 Python만으로 화면 구성 가능 | Next.js(React를 아직 몰라 학습 1~2주 추가), Discord 봇(동아리가 카톡 중심이라 채널 불일치) | $0 | Streamlit은 세밀한 UI·모바일 최적화가 약함 → 참여자 50명 초과 또는 모바일 불편 피드백 3건 이상이면 Next.js PWA 검토 |
| 백엔드 / API | MS0~MS1 없음(시트 수식) → MS2 Streamlit 앱 내부 로직 + Supabase | ① 별도 서버 없이 시작, ⑤ 무료 | FastAPI 자체 호스팅(서버 관리 부담, 주 8h로 불가), Firebase(NoSQL이라 주간 집계 쿼리 불리) | $0 | 외부 연동(알림 봇 등)이 필요해지면 Supabase Edge Functions 또는 FastAPI 분리 |
| 데이터 | MS0~MS1 Google Sheets → MS2 Supabase Postgres (Free) | 사용자-문제-풀이 관계형 데이터, SQL로 주차별 리텐션 계산 | SQLite 파일(Streamlit Cloud 재시작 시 유실 위험), Google Sheets 유지(행 수천 개부터 느림) | $0 (Free: 활성 프로젝트 2개, DB 500MB — 출처 아래) | Free 프로젝트는 1주 활동이 없으면 일시정지 → 방학 중 공백이 길면 metrics.yml이 매일 쿼리해 활동 유지, 그래도 문제면 Pro($25/월) 검토 |
| 인증 | MS0~MS1 별명 입력(인증 없음) → MS2 Supabase Auth 이메일 매직링크 | ① 가입 장벽 제거가 M3에 유리, 동아리 내부라 사칭 위험 낮음 | Google OAuth(설정 시간 더 큼), 자체 인증(보안 위험, 지금 할 일 아님) | $0 (Free: MAU 50,000) | 별명 사칭·중복이 2건 이상 발생하면 MS1 중이라도 매직링크 도입 |
| 호스팅 / 배포 | Streamlit Community Cloud (MS2~) | GitHub 저장소 연결만으로 배포, ⑤ 무료 | Vercel(Python 앱 배포 불리), Render 무료(콜드 스타트), 학교 서버(신청 절차) | $0 | 트래픽이 12시간 없으면 앱이 잠듦(첫 접속 시 깨우기 필요) → 깨우는 지연이 이탈 원인으로 보이면 Render/Fly.io 유료 검토 |
| 분석 · 실험 | MS0~MS1 Google Sheets 수동 집계 → MS2 PostHog Cloud (Free) | ③ Feature Flag·코호트 지원, Python SDK 있음 | GA4(Feature Flag 없음), Amplitude(Flag는 유료 플랜) | $0 (Free: 이벤트 월 100만 건, Flag 요청 월 100만 건) | 무료 한도 초과 시 이벤트가 버려짐 → 참여자 규모상 가능성 낮음. 초과 경고가 오면 이벤트 샘플링 |
| CI/CD | GitHub Actions (validate-prd.yml + metrics.yml) | 강의 Section 08과 동일 원리, 저장소에 이미 있음 | 수동 실행(빼먹기 쉬움) | $0 (공개 저장소) | 비공개 저장소로 바꾸면 무료 실행 시간 한도 확인 필요 |

비용·한도 출처 (2026-12-12 확인, Claude 웹 검색 + 본인 확인 필요):
- Supabase: https://supabase.com/pricing — Free $0, 1주 미사용 시 일시정지, 활성 프로젝트 2개, MAU 5만, DB 500MB
- PostHog: https://posthog.com/pricing — 분석 이벤트 월 100만 건, Feature Flag 요청 월 100만 건 무료
- Streamlit Community Cloud: https://docs.streamlit.io/deploy/streamlit-community-cloud/manage-your-app — 무료, 12시간 트래픽 없으면 슬립

### ADR-1: MS0~MS1은 코드 없이 Google Forms + Sheets (Concierge)
- 상황: 가장 위험한 가설 H2(실제 참여 여부)를 모르는 상태에서 웹을 만들면 1~2주가 들고, 참여하지 않으면 전부 버려진다
- 결정: MS0~MS1은 Google Forms(기록) + Sheets(랭킹)로 사람이 운영하고, 웹은 H2가 통과한 뒤 MS2에서 만든다
- 결과: 구축 1일, 개발 비용 0. 대신 주 1시간 수작업과 이벤트 자동 수집 불가를 감수
- 되돌릴 조건: 베타 참여자가 30명을 넘어 수동 집계가 주 2시간을 초과하면 MS1 중이라도 자동화 시작

## 3. 분석 · 실험 · Feature Flag

- 이벤트 수집: MS0~MS1은 시트 행 = 이벤트(`survey_submitted`, `beta_joined`, `solve_logged`), MS2부터 PostHog Python SDK로 `04-requirements.md` §3 이벤트 표 그대로 전송
- Feature Flag: PostHog — MS2 E3에서 "같은 문제를 푼 사람 알림"을 참여자 50%에만 노출해 M4 차이 비교 / 대상: 베타 참여자
- 일일 지표 수집: GitHub Actions `.github/workflows/metrics.yml` — Supabase에서 M3·M4 계산, 임계값 미달 시 Issue 자동 생성 (MS2부터)
- 코호트: 베타 참여 주차 기준 W1/W3 리텐션

## 4. 지금 하지 않을 것

| 하지 않을 것 | 다시 검토할 조건 |
|---|---|
| 네이티브 모바일 앱 (Flutter 등) | MS3 통과 후 모바일 푸시 알림이 리텐션에 필요하다는 근거(M4 회색 지대 + 정성 피드백)가 있을 때 |
| 워게임 사이트 자동 연동·크롤링 | 대상 사이트 약관·API 확인 후, 수동 기록 부담이 이탈 사유 1위로 나올 때 |
| 자체 인증 / 비밀번호 저장 | 하지 않음 (Supabase Auth로 충분). 학교 SSO 연동 요구가 생기면 재검토 |
| write-up 공유 게시판 | 진행 중 대회 유출 방지 정책을 동아리 규칙으로 먼저 정한 뒤, MS3 이후 |
| 마이크로서비스·별도 API 서버 | 참여자 500명 초과 또는 외부 서비스 연동 2개 이상 필요 시 |
