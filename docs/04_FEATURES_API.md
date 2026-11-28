# 핵심 기능 및 API
## 규칙 및 추천
검증된 연령·지역·직업·소득 조건을 비교. 불충족 하나면 NO_MATCH, 모두 확인되어 충족하면 MATCH, 누락/불명확이면 UNKNOWN. MATCH도 사전 판별로 표시. NO_MATCH 제외, MATCH 우선 후 관심사 일치·마감·신규 여부로 정렬.
## 브리핑
신규/변경/마감 7·3·1일 전, 관심 분야 위주. eventKey=(user,policy,type,version/deadline) 중복 제거. 매일 08:00 KST 실행 또는 시연 버튼. 수신 동의/해제 제공. 실제 푸시 대신 인앱 목록.
## WikiLLM
대표 정책 관련 공개 문서만 검색하여 출처 URL·페이지·시행일과 함께 답변. 근거 부족 시 확인 필요. 모델은 자격 최종 판단 금지.
## 신청 준비
공식 구비서류 목록, 체크박스, 프로필 기반 신청서 텍스트 및 사유 초안. 미입력은 [확인 필요]. 사실 창작 금지. 사용자 검토/복사 후 공식 링크 이동. 링크 이동은 제출 완료 아님.
## 자체 REST API 초안
| Method | Path | 결과 |
|---|---|---|
| POST | /api/profile | 가상 프로필 저장 |
| GET | /api/benefits | 후보 목록 |
| POST | /api/recommend | 상태/이유/추천 목록 |
| POST | /api/briefing | 알림 목록 |
| POST | /api/chat | 답변/출처 |
| GET | /api/benefits/{id} | 상세/서류 |
| POST | /api/draft | 복사용 초안/누락 필드 |
JSON 오류 {code,message}. 실제 다중 사용자 배포 전 인증/소유권 검사 필요. MVP는 로컬 가상 사용자 시연.
