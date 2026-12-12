# FlagLog — 보안 동아리 주간 풀이 기록·랭킹

> 워게임을 혼자 공부하는 보안 동아리원이 흐지부지되지 않도록, 아는 사람들끼리 "이번 주 누가 무엇을 풀었는지"를 함께 보는 서비스.

AI Open Source Software · **과제 5. BML 기반 Lean PRD Skill 구축** · 황서현 (2543852, 동아대 컴퓨터공학과)

## 저장소 구성

| 경로 | 내용 |
|---|---|
| `.claude/skills/lean-prd/` | 직접 완성한 Agent Skill (SKILL.md, references/, assets/, scripts/) |
| `docs/prd/00~11-*.md` | Skill로 생성한 FlagLog 린스타트업 PRD 12종 |
| `docs/prd/VALIDATION.txt` | 검증 스크립트 실행 결과 |
| `docs/skill-session.md` | Skill 호출 프롬프트·되물음·답변 요약 |
| `experiments/cycle-1/` | BML 사이클 1 증빙 (설문 문항·결과) |
| `RETROSPECTIVE.md` | 회고 |

## 실행 방법

```bash
# Claude Code에서 Skill 호출
claude
> /lean-prd 보안 동아리원이 워게임 푼 기록을 공유하고 주간 랭킹을 보는 서비스

# 실험 결과 반영
> /lean-prd cycle

# PRD 형식 검증 (기본 11개 + 추가 4개 규칙)
python3 .claude/skills/lean-prd/scripts/validate_prd.py docs/prd | tee docs/prd/VALIDATION.txt
```

## Skill에서 바꾼 것 요약

- **SKILL.md**: TODO 전체 작성. 생성 순서(가설→지표→MVP→실험→팀/스택→마일스톤→Pivot→개요)와 그 이유, 입력 질문 5개와 기본 가정, cycle 모드 결정별 갱신 표. v2에서 동점 가설 처리, 의향/행동 지표 구분 규칙 추가
- **references/team-and-tech-stack-guide.md**: 학생 1인 프로젝트 팀 표 작성법, 동아리·커뮤니티용 무료 스택 카탈로그 추가 (상단 변경 이력)
- **scripts/validate_prd.py**: 추가 규칙 4개 — 05·06·09 임계값 일치, 04/05 이벤트 이름 일치, 07 역할 표 구체성, 08 비용 출처·확인일
