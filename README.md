<div align="center">

# zkors | 신은총

**Backend & Infrastructure Developer**

필요한 것은 직접 만들고, 만든 서비스는 끝까지 책임집니다.

부산소프트웨어마이스터고등학교 5기  
2028.01 졸업 예정

</div>

---

## About Me

- 백엔드 개발과 인프라 운영을 중심으로 활동하고 있습니다.
- 실제 사용자가 있는 서비스의 개발, 배포, 운영 및 장애 대응을 경험했습니다.
- 정해진 기술이나 설계 방식을 따르기보다 왜 필요한지, 현재 서비스에 적합한지를 고민합니다.
- 보안, 데이터 정합성, 유지보수성을 고려한 시스템 설계에 관심이 있습니다.
- 팀의 기술 의사결정과 협업 환경을 개선하고, 배운 것을 다음 개발자에게 전달하는 것을 중요하게 생각합니다.

---

## Tech Stack

### Primary

| Field | Technologies |
|---|---|
| Backend | **Java, Spring Boot, JPA** |
| Infrastructure | **Kubernetes, AWS** |
| Database | **MySQL, PostgreSQL** |

### Experience

| Field | Technologies |
|---|---|
| Backend | Kotlin, Python, FastAPI, SQLAlchemy |
| Data & Messaging | Redis, Redis Streams, Kafka, Flyway, pgvector |
| Infrastructure | Docker, Helm, Argo CD, Vault, Terraform, GCP |
| CI/CD | GitHub Actions, Cloud Build |
| Frontend & App | React, Next.js, TypeScript, Zustand, Flutter |
| AI | AWS Bedrock, LLM, RAG, Memory Architecture |

### Engineering Interests

- Domain-Driven Design
- Hexagonal Architecture
- Distributed Systems
- Data Consistency
- Security & Reliability
- Infrastructure & GitOps
- Performance Optimization

---

## Projects

### [DevCoop — Occount](https://github.com/DevCoopBSM)

**Backend · Infrastructure · App**  
2025.10 ~ Present

교내 무인매점 주문·결제 시스템

- 약 180명이 사용하는 교내 무인매점 주문·결제 시스템 개발 및 운영
- 주문 접근 제어 및 SSE 연결 관련 보안 결함 2건 수정
- 통신 장애 시 결제 상태 복구 및 중복 결제 방지
- Kubernetes 환경의 Vault·DNS 장애 원인 분석 및 재발 방지
- 후배 개발자 인수인계를 위한 DevCoop Learn 단독 개발

`Kotlin` `Spring Boot` `Kafka` `MySQL` `Kubernetes` `Argo CD` `Vault` `Flutter`

### [MetaMe](https://github.com/Team-Yeoul)

**CTO · Backend · Infrastructure**  
2026.03 ~ 2026.12

일상 기록 기반 AI 자기이해 서비스

- 5인 팀 기술 총괄 및 서비스 아키텍처 설계
- 논문 분석 및 5계층 AI Memory Architecture 설계
- AI 호출과 DB 트랜잭션 분리를 통한 DB 연결 점유 방지
- 개발용 데이터 기준 인사이트 추출 정밀도 67% → 78% 개선
- 백엔드 테스트 376건 → 1,323건 확대, 실패 0건
- AWS OIDC 기반 무키 CI/CD 파이프라인 구축

`Java` `Spring Boot` `PostgreSQL` `pgvector` `Redis` `AWS Bedrock` `EC2` `GitHub Actions`

### [Energy Tycoon](https://github.com/EH-ET)

**Full-Stack · Infrastructure**  
2025.05 ~ 2025.12

에너지 산업 경영 시뮬레이션 게임

- MPA에서 SPA로 전환하여 화면 이동 시 연산 단절 문제 해결
- 배치 요청과 서버 검증 구조를 통한 월 예상 API 요청량 약 97% 절감
- 사용자당 월 예상 요청량 300만 건 → 8만 건
- 초대형 숫자 처리를 위한 BigValue 자료형 및 연산 알고리즘 설계

`React` `Zustand` `FastAPI` `PostgreSQL` `Cloud Run` `Cloud Build`

[Demo Video](https://youtu.be/aE7ckESz0tw)

### [POPO](https://github.com/port-slove)

**Backend · Infrastructure**  
2026.09 ~ 2026.11

실시간 선박 데이터 기반 부산항 운영 최적화 AI 서비스

- AIS/V-PASS 기반 실시간 선박 데이터 처리
- 선박 데이터 신뢰도 검증 및 입항 예정 시간 산출
- 모두의 AI 실험실 전국 390팀 중 본선 12팀 선정
- 본선 진출팀 중 유일한 고등학생 팀

`Python` `FastAPI` `Redis Streams`

### [OnBom](https://github.com/0nBom)

**PM · Backend · Frontend Lead**  
2026.10 ~ Present

부산광역시교육청 학생맞춤통합지원 시스템 개발 TF

- 교직원 요구사항 분석 및 프로젝트 관리
- 계정 권한, 정보 열람 범위, 관찰 기록 및 사례회의 도메인 설계
- 백엔드 개발 및 외부 페이지 프론트엔드 개발 리드

`Python` `FastAPI` `PostgreSQL` `SQLAlchemy`

### [Eum](https://github.com/E-um-BSSM)

**Backend Lead · DevOps**  
2025.08 ~ 2026.08

교내 선후배 멘토링 및 지식 공유 서비스

- 백엔드 개발 및 기술 의사결정
- 7개 서비스로 구성된 MSA의 운영 비용 재평가
- 모놀리식 아키텍처 전환 및 Cloud Run 타임아웃 문제 해결

`Java` `Spring Boot` `Redis` `Cloud Run`

### Other Projects

| Project | Description |
|---|---|
| [STRANGER](https://stranger-bssm.vercel.app) | 문화다양성과 차별 문제를 다루는 교육용 게임 |
| [STEP](https://github.com/Team-STEP) | 교사의 산업체 연계 업무를 지원하는 AI 서비스 |
| [GBY Interpreter](https://gby-interpreter.netlify.app) | 한국어 기반 프로그래밍 언어 및 웹 인터프리터 |
| [i-Balance](https://github.com/team-i-balance) | 생성형 AI 입력 데이터의 민감정보 탐지 및 보호 |
| DevCoop Learn | 실제 운영 시스템 기반 개발자 교육 및 인수인계 플랫폼 |

---

## Achievements

| Year | Achievement |
|---|---|
| 2026 | 모두의 AI 실험실 본선 진출 — 전국 390팀 중 12팀, 유일한 고교팀 |
| 2026 | 유네스코학교 교육의 미래 프로젝트 — 올해의 프로젝트상, 결선 10/124팀 |
| 2026 | 교내 알고리즘 경진대회 최우수상 — 2위 |
| 2026 | 마이스터 역량 평가 2학년 1위 |
| 2025 | 교내 클론코딩 경진대회 1위 |

---

## Certifications

- 정보처리산업기사
- SQLD
- 프로그래밍기능사
- 정보기기운용기능사
- 리눅스마스터 2급
- 컴퓨터활용능력 2급

---

## Stats

[![boj](https://mazassumnida.wtf/api/generate_badge?boj=zkors)](https://solved.ac/profile/zkors)

- **TOPCIT:** 564점 (수준 3)

---

## Contact

- Email: [dmschd0573@gmail.com](mailto:dmschd0573@gmail.com)
- Blog: [velog.io/@zkors](https://velog.io/@zkors)
- Instagram: [eunchong1761](https://www.instagram.com/eunchong1761)

---

<div align="center">

**Whatever I undergo, I feel grateful.**

</div>
