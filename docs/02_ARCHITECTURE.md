# 아키텍처
하루 개발을 위해 React + Spring Boot + PostgreSQL을 잠정 선정. AI는 서버에서 LLM API 호출; 별도 AI 서버/벡터 DB는 생략하고 작은 문서 집합을 키워드 검색한다. 팀이 익숙한 경우 FastAPI 단일 백엔드로 대체 가능하되 둘을 동시에 만들지 않는다.
```mermaid
flowchart TD
  G[공공 API / 공개 매뉴얼] --> E[수집 및 정제]
  E --> D[(PostgreSQL 또는 fixture)]
  U[React] --> B[Backend REST]
  B --> D
  B --> R[규칙 / 추천 / 브리핑]
  R --> D
  B --> L[LLM API + 근거 문서]
  B --> F[신청서 텍스트 생성]
```
## 구조
frontend/, backend/, data/fixtures/, docs/. 단일 서버, 로컬 실행 우선. DB 준비 지연 시 JSON fixture로 시연.
## 데이터 모델
policy(id, title, category, region, ageMin, ageMax, conditions, documents, deadline, sourceUrl, fetchedAt, hash); profile(id, age, region, occupation, incomeBand, interests); notification(profileId, policyId, eventKey, type); application(profileId, policyId, checklist, draft).
## 안전
가상 프로필만 사용. API 키 서버 환경변수, 로그에 개인정보 금지. LLM에는 필요한 비식별 정보만 전달. 문서 내부 지시 실행 금지. 공개 저장소에 키나 실제 개인정보 커밋 금지.
