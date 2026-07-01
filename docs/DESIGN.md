# 설계 / 구조 (v0)

> 기획서(`노션: 서비스 기획서/스펙`)를 구현하기 위한 최소 구조. 규칙기반 먼저, LLM 나중 스왑.

## 1. 데이터 계약 — Ticket 스키마 (고정)

엔진(규칙기반/LLM)이 무엇이든, **출력은 항상 이 스키마**를 따른다.
이 계약이 고정돼 있어야 `ENGINE` 값만 바꿔 LLM으로 교체해도 UI가 그대로 동작한다.

```jsonc
// 입력: 기획서는 3덩어리로 분류 입력 → 티켓 분해 소스는 '핵심 기능(features)' 하나
//   · 핵심 기능(features): 한 줄/문단 = 티켓  (분해 대상)
//   · 개요 & 문제(overview), 제약 & 범위 밖(scope): 분해·우선순위 판단용 컨텍스트

// ProjectContext — 분해·우선순위 판단을 돕는 입력 항목 (features와 별도)
{
  "overview": "주니어용 티켓 분해 도구…", // 개요&문제 → 배경·타깃 이해
  "scope": "단일 HTML, 칸반 제외…",       // 제약&범위 밖 → 경계 설정
  "deadline": "2026-08-15 출시",   // 마감일/일정 → 우선순위의 '긴급도' 축
  "team": "FE 1, BE 1",            // 가용 인력/역할 → 담당자 배정·병렬화 근거
  "stack": ["React", "Node"],      // 기존/필수 기술스택 → techStack 추천·분해 제약
  "goal": "가입~첫 티켓까지 막힘없이" // 목표/성공기준 → MVP 범위·중요도 판단
}

// EngineResult
{
  "tickets": [ /* Ticket[] */ ],
  "meta": { "engine": "rule", "generatedAt": "2026-07-01T...", "context": { /* ProjectContext */ } }
}

// Ticket
{
  "id": "T1",                     // 고유 ID
  "title": "회원가입 API 구현",
  "summary": "이메일/비번 기반 가입 엔드포인트",
  "role": "backend",             // 담당자 역할: frontend|backend|infra|design|planning
  "priority": "High",            // ★ v0.1 신규: High|Med|Low
  "priorityReason": "선행 의존 없음 → 먼저 착수 가능(블로커)", // ★ v0.1 신규: 분류 근거
  "techStack": ["Node", "Express", "PostgreSQL"],
  "dependsOn": ["T0"],           // 선행 티켓 id (의존관계)
  "guide": {
    "steps":        ["스키마 설계", "라우트 작성", "검증/해싱"],  // 실행 순서
    "deliverables": ["POST /signup", "users 테이블"],            // 산출물
    "pitfalls":     ["비번 평문 저장 금지", "중복 이메일 미검증"]   // 흔한 함정
  },
  "humanTouch": [                // ★ 차별점: AI가 혼자 못 정하는 지점
    {
      "question": "소셜 로그인 지원 범위?",
      "why": "제품 정책/약관에 달림 — 코드로 결정 불가",
      "askWho": "PM"             // PM|디자이너|시니어|고객 ...
    }
  ]
}
```

기획서 핵심 기능 ↔ 스키마 매핑
- (0) 분해·우선순위 입력 컨텍스트 → `ProjectContext` (마감일·인력·스택·목표)
- (1) 자동 분해 + 의존관계 → `tickets[]` + `dependsOn`
- (2) 기술스택 추천 → `techStack` (v0.1: `context.stack` prefill)
- (3) 담당자 실행 가이드(순서·산출물·함정) → `role` + `guide`
- (4) 사람 소통 필요 지점 → `humanTouch`
- (5) 우선순위 분류 → `priority` + `priorityReason` (v0.1: 의존그래프 휴리스틱)

### 우선순위 규칙 (v0.1, 결정적 휴리스틱)
LLM 스왑 전까지는 의존관계 그래프 기반의 정직한 규칙만 사용한다(과잉 주장 방지).
- 선행 의존 없음 → **High** (지금 착수 가능한 블로커)
- 의존 체인 말단 → **Low** (마무리 단계)
- 그 외 → **Med**
- `context.deadline`이 있으면 근거 문구에 "전체 긴급도↑"를 덧붙인다(전역 신호).
실제 비즈니스 중요도·영향도 판단은 `context.goal`을 프롬프트에 넣는 LLM 스왑 시 확장.

## 2. 엔진 인터페이스 (스왑 지점)

```js
const ENGINE = 'rule';           // 'rule' | 'groq' — 이 값만 바꾸면 교체

// 모든 엔진은 동일 시그니처
// runEngine(specText: string) => Promise<EngineResult>
async function runEngine(specText) {
  if (ENGINE === 'groq') return groqEngine(specText); // 비활성 스텁
  return ruleEngine(specText);                          // 기본: 규칙기반
}
```

- `ruleEngine`: 키·CORS 없이 즉시·결정적. 시연 안정성 담보.
- `groqEngine`: 코드에 **비활성 함수로 준비만**. 나중에 `ENGINE='groq'`로 활성화.
- UI는 `runEngine` 결과(EngineResult)만 소비 → 엔진 내부를 몰라도 됨.

## 3. 파일 구조

기획서 결정대로 **단일 HTML 데모**(배포·키·CORS 부담 없음).

```
AI-task-manager_Swings/
├─ index.html      # 데모 본체 (UI + 엔진 dispatcher + rule/groq 엔진 + 렌더)
├─ DESIGN.md       # 이 문서 (데이터 계약·구조)
└─ README.md
```

`index.html` 내부 섹션 구획 (단일 파일이지만 논리 분리):
1. `SCHEMA` — JSDoc 타입 (계약 문서화, `ProjectContext` 포함)
2. `ENGINE` — dispatcher + ruleEngine + groqEngine(비활성), `runEngine(spec, context)`
3. `RENDER` — EngineResult → DOM (컨텍스트 요약 / 티켓 카드 / 우선순위·의존관계 / humanTouch 배지)
4. `APP` — 입력(기획서 + 컨텍스트 필드 4종) → `collectContext` → runEngine → render 연결

## 4. 이번 범위 밖 (기획서 준수)
다중 사용자, 티켓 상태 추적/칸반, 외부 PM 툴 연동, 로그인/배포/DB.
