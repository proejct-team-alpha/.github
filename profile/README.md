<div align="center">

# 🏥 HMS

### 병원 예약 & 내부 업무 시스템

> **세션 기반 5-ROLE 권한 분리 + 하이브리드 AI**로 중소 병원의 예약·접수·진료·관리를 한 시스템에 통합한다.

**PBL 팀 프로젝트** · 4인 팀 · 2026.02.26 ~ 2026.03.26 (4주) · 완료

| 테스트 통과 | REST API | 화면 |
|:---:|:---:|:---:|
| **249건 100%** | **89개** | **40+** |

![Status](https://img.shields.io/badge/status-완료-success?style=flat-square)
![Java](https://img.shields.io/badge/Java-21-007396?style=flat-square&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.x-6DB33F?style=flat-square&logo=spring-boot)
![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?style=flat-square&logo=mysql)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis)
![Tests](https://img.shields.io/badge/tests-249%20passed-brightgreen?style=flat-square)

</div>

---

## 🎯 차별점

- 🔐 **복잡한 권한 체계가 평면 코드로 흩어지는 문제** → 세션 기반 5-ROLE 분리(ADMIN / STAFF / DOCTOR / NURSE / ITEM_MANAGER), URL 패턴별 Spring Security 매트릭스
- 🤖 **민감 의료 데이터의 외부 LLM 전송 vs 공개 규칙 Q&A의 응답 품질** → 하이브리드 AI(자체 호스팅 Qwen 2.5 + Claude API). 데이터 민감도에 따라 라우팅 → 비용·프라이버시 동시 해결
- 📊 **PBL 프로젝트가 "돌아만 가는 코드"로 끝나는 문제** → 테스트 249건 100% 통과 (Controller MockMvc 130 / Service 100 / Repository 8 / 기타 11)
- 📚 **신규 합류자가 도메인 파악에 며칠 걸리는 문제** → PRD · ERD · API · 아키텍처 · 테스트 전략 등 16개 카테고리 문서 체계 구축

---

## 🏗️ 시스템 아키텍처

> **한 줄 읽는 법**: 비회원 환자와 5개 역할의 내부 직원이 Spring Boot SSR Web Layer를 통해 들어와, Spring Security가 ROLE을 분기해 Controller로 라우팅한다. AI 호출은 민감도에 따라 외부 Claude API와 자체 Python LLM 서버로 갈라진다.

```mermaid
graph TB
    Patient[👤 비회원 환자]
    Staff[👥 내부 직원<br/>5 ROLE]

    subgraph "Web Layer (Spring Boot + Mustache SSR)"
        Web[Spring Boot 4 Web]
        Security[Spring Security<br/>Session-based, 5 ROLE]
        Controllers[Controllers<br/>역할별 패키지 분리]
    end

    subgraph "Service Layer"
        Reservation[Reservation Service]
        Treatment[Treatment Service]
        Inventory[Inventory Service]
        LlmService[LLM Service]
    end

    subgraph "Data Layer"
        JPA[Spring Data JPA]
        DB[(MySQL 8 / H2)]
        Redis[(Redis<br/>Cache · Session)]
    end

    subgraph "AI Integration (Hybrid)"
        Claude[Claude API<br/>공개 규칙 Q&A]
        PyLLM[Python LLM Server<br/>FastAPI + Qwen 2.5<br/>+ ChromaDB RAG]
    end

    Patient --> Web
    Staff --> Web

    Web --> Security
    Security --> Controllers
    Controllers --> Reservation
    Controllers --> Treatment
    Controllers --> Inventory
    Controllers --> LlmService

    Reservation --> JPA
    Treatment --> JPA
    Inventory --> JPA
    JPA --> DB
    JPA --> Redis

    LlmService -->|병원 규칙 Q&A| Claude
    LlmService -->|증상 분석 · 의료 상담| PyLLM

    style Security fill:#6DB33F,color:#fff
    style Web fill:#6DB33F,color:#fff
    style Claude fill:#D97757,color:#fff
    style PyLLM fill:#3776AB,color:#fff
    style DB fill:#4479A1,color:#fff
    style Redis fill:#DC382D,color:#fff
```

### 하이브리드 AI 설계 의도

| 기능 | LLM 선택 | 이유 |
|---|---|---|
| 병원 규칙 Q&A | Claude API | 공개 정보 · 고품질 응답 우선 |
| 증상 분석 / 의료 상담 | Qwen 2.5 (자체 호스팅) | 민감 의료 데이터 · 외부 전송 회피 |

---

## 🧭 설계 결정 노트

각 결정의 상세는 `documents` 레포의 ADR 문서에서 확인할 수 있습니다.

### ADR-0001 · Why Session-based 5-ROLE over OAuth/JWT?

- **맥락**: 사내 전용 시스템 · 4주 일정 · 5개 역할의 권한 매트릭스가 복잡 · 외부 IDP 연동 불필요
- **결정**: Spring Security 세션 기반 인증 + 5개 ROLE 권한, URL 패턴별 인가 매트릭스
- **트레이드오프**: ✅ 4주 일정 내 안정적 구현 · 복잡한 매트릭스를 Spring Security 표준으로 표현 / ❌ 외부 시스템 연동 시 별도 어댑터 필요 · 수평 확장 시 세션 저장소 분리 필요(Redis로 완화)

→ [상세 결정 노트](https://github.com/proejct-team-alpha/documents/blob/master/decisions/0001-why-session-based-5-role.md)

### ADR-0002 · Why Hybrid AI (Claude + 자체 Qwen)?

- **맥락**: AI가 두 가지 일을 함 — 공개 정보인 병원 규칙 Q&A · 민감 의료 데이터 분석. 둘 다 외부 LLM에 보내면 프라이버시 위반, 둘 다 자체 호스팅하면 품질·운영비 부담
- **결정**: LLM Service가 라우터 역할. 병원 규칙 Q&A → Claude API. 증상 분석·의료 상담 → 자체 호스팅 Qwen 2.5 + ChromaDB RAG
- **트레이드오프**: ✅ 비용·품질·프라이버시 3개를 동시에 풀어냄 / ❌ LLM 인프라 두 개 운영 · LLM Service에 분기 로직 집중

→ [상세 결정 노트](https://github.com/proejct-team-alpha/documents/blob/master/decisions/0002-why-hybrid-ai.md)

### ADR-0003 · Why Mustache SSR over SPA?

- **맥락**: 내부 직원용 시스템 · SEO 불필요 · 4인 팀 중 백엔드 비중 큼 · 화면 40+개 빠르게 찍어내야 함
- **결정**: Spring Boot + Mustache SSR. Tailwind CSS 4 + Lucide Icons로 정적 디자인 시스템 구축
- **트레이드오프**: ✅ 백엔드-템플릿 결합 일관성 · 별도 프론트 빌드 파이프라인 불요 · 디버깅 단순 / ❌ 클라이언트 인터랙션 풍부함 제한 · 부분 비동기 영역(예약 폼)은 Vanilla JS로 보완

→ [상세 결정 노트](https://github.com/proejct-team-alpha/documents/blob/master/decisions/0003-why-mustache-ssr.md)

---

## 🔄 핵심 시나리오

### 비회원 AI 증상 추천 예약 흐름

> 환자가 자연어로 증상을 입력하면 자체 LLM이 진료과·의사를 추천해 예약까지 한 번에 이어진다. 외부 Claude API가 아닌 자체 호스팅 LLM을 쓰는 이유는 의료 정보의 민감성 때문이다.

```mermaid
sequenceDiagram
    autonumber
    actor 환자
    participant Web as Spring Boot Web
    participant Llm as LlmService
    participant Py as Python LLM<br/>(Qwen + ChromaDB)
    participant Res as Reservation Service

    환자->>Web: POST /reservation/ai (증상 텍스트)
    Web->>Llm: analyzeSymptom(text)
    Llm->>Py: POST /analyze (text)
    Py->>Py: 증상 임베딩 + RAG 검색
    Py-->>Llm: { 진료과, 의사 후보 3 }
    Llm-->>Web: 추천 결과
    Web-->>환자: 추천 진료과·의사 화면
    환자->>Web: 예약 선택 + 제출
    Web->>Res: createReservation(patient, doctor, slot)
    Res-->>Web: 예약번호
    Web-->>환자: 예약 완료 + 예약번호
```

---

## 📊 결과·성과

```
✅ 4주 일정 내 완성 (납기 100% 준수)
✅ 테스트 케이스 249건 100% 통과
   ├─ Controller (MockMvc):  130건
   ├─ Service (Unit):        100건
   ├─ Repository (DataJpa):    8건
   └─ Domain · DTO · 기타:    11건
✅ 도메인 12개 / REST API 89개 / 화면 40개+ / Mustache 템플릿 74개
✅ 16개 카테고리 문서 체계 구축
```

### 코드 구성 (`hms` 레포 기준)

| Java | Mustache | Python | JavaScript | CSS |
|:---:|:---:|:---:|:---:|:---:|
| **52.0%** | 36.2% | 7.5% | 3.4% | 0.6% |

### 🛠️ 기술 스택

| 영역 | 기술 |
|---|---|
| **Backend** | Spring Boot 4 · Java 21 · Spring Security · Spring Data JPA |
| **View** | Mustache (SSR) · Tailwind CSS 4 · Lucide Icons · Chart.js · Flatpickr |
| **Database** | MySQL 8 (운영) · H2 (개발) · Redis (캐시·세션) |
| **AI (Java)** | Claude API (Anthropic) |
| **AI (Python)** | FastAPI · Qwen 2.5 (vLLM, Ollama) · ChromaDB RAG |
| **Test** | JUnit 5 · Mockito 5 · Spring MockMvc · REST Docs |
| **Build** | Gradle · npm |

---

## 👥 팀 & 책임 분담

| 역할 | 담당자 | 책임 영역 |
|---|---|---|
| **책임개발자 (Team Lead)** | **김민구** | 아키텍처 설계(ADR-0001/0002/0003) · Spring Security · JPA Entity · LLM 연동 · Python LLM 서버 · 배포 |
| 개발자 A | — | 비회원 예약 흐름 (`/reservation/**`) |
| 개발자 B | — | 내부 직원 화면 (`/staff/**` · `/doctor/**` · `/nurse/**`) + LLM UI |
| 개발자 C | — | 관리자 화면 (`/admin/**` · `/item/**`) |

---

## 📁 레포지토리 가이드

| 레포 | 내용 |
|---|---|
| [`hms`](../../hms) | **메인 애플리케이션** · Spring Boot 4 + Mustache SSR + Python LLM 서버 |
| [`hms-railway`](../../hms-railway) | Railway 배포 분기 — 외부 PaaS에 데모 배포할 때 사용 |
| [`documents`](../../documents) | **프로젝트 문서 16개 카테고리** · PRD · ERD · API · 아키텍처 · 테스트 전략 · 배포 가이드 · **ADR(decisions/)** |

---

<div align="center">

**HMS** · Spring Boot 4 기반 병원 통합 운영 시스템 · 2026

[📂 전체 레포지토리](https://github.com/orgs/proejct-team-alpha/repositories) · [📖 프로젝트 문서](https://github.com/proejct-team-alpha/documents) · [📝 책임개발자 기술 블로그](https://mg-tech-archive.inblog.io/)

</div>
