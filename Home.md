# DnDn Backend Wiki

DnDn 백엔드의 구조, 인증/인가, 데이터 처리, 비동기 이벤트, 검색, 캐시, 배치, 배포 전략을 정리하는 기술 문서입니다.

---

## 기술 문서

| 페이지 | 내용 |
| --- | --- |
| [[01. 빌드 및 배포 계획]] | CI/CD와 무중단 배포 |
| [[02. 인증과 인가]] | JWT와 권한 제어 |
| [[03. 문서관리 MSA와 Kafka]] | 문서관리 서비스 분리와 이벤트 연동 |
| [[04. Elasticsearch 도입]] | 문서 검색과 fallback |
| [[05. Redis 활용]] | 캐시와 분산락 |
| [[06. Batch와 스케줄러]] | 배치 작업과 정기 실행 |
| [[07. 운영 이슈와 트러블슈팅]] | 문제 상황과 해결 과정 |

## 참고 자료

| 페이지 | 내용 |
| --- | --- |
| [[01. API 영상]] | API 테스트 영상 |
| [[02. ERD 문서]] | 데이터베이스 ERD |

---

## 백엔드 모듈

| 모듈 | 역할 |
| --- | --- |
| `dndn-core` | 인증, 사용자, 프로젝트, 근로자, 출퇴근, 게이트, 인력 배치, 공정표, 작업 지시, 공사 일보, ESG, 날씨 등 핵심 API |
| `dndn-gateway` | Spring Cloud Gateway 기반 MSA 라우팅, JWT 검증, 사용자 정보 헤더 전달 |
| `dndn-discovery` | Eureka Server 기반 서비스 디스커버리 |
| `dndn-document-management` | 문서 검색, 문서 인덱싱, Elasticsearch 연동, Kafka 이벤트 소비 |

---

## 핵심 기술 키워드

| 영역 | 기술 |
| --- | --- |
| 인증/인가 | JWT, Spring Security, RBAC |
| 데이터 저장 | MariaDB, JPA |
| 검색 | Elasticsearch |
| 비동기 처리 | Kafka |
| 캐시/락 | Redis, Redisson |
| 배치/스케줄링 | Kubernetes Job/CronJob, Spring Scheduler |
| 빌드/배포 | Jenkins, Kaniko, Docker Hub, Kubernetes, Blue-Green |
| 운영 | Actuator, Prometheus, Grafana |