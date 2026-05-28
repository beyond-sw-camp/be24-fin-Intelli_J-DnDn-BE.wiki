# DnDn Backend Wiki

DnDn 백엔드의 구조, 인증/인가, 데이터 처리, 비동기 이벤트, 검색, 캐시, 배치, 배포 전략을 정리하는 기술 문서입니다

---

## 문서 구성

| 페이지 | 내용 |
| --- | --- |
| [[01. 프로젝트 개요]] | DnDn BE가 담당하는 역할, 주요 도메인, 모듈 구성 |
| [[02. 백엔드 아키텍처]] | Core, Gateway, Discovery, Document Management 구조 |
| [[03. 인증과 인가]] | JWT, Spring Security, RBAC, 현장/공종 기반 권한 검증 |
| [[04. 주요 도메인]] | 근로자, 출퇴근, 게이트, 인력 배치, 공정표, 작업 지시, 공사 일보 |
| [[05. Elasticsearch 도입 이유]] | 문서 통합 검색, 검색 인덱스, RDB fallback 구조 |
| [[06. Kafka 이벤트 구조]] | Core와 Document Management 간 비동기 이벤트 흐름 |
| [[07. Redis 활용]] | ESG 대시보드 캐시, Redisson 분산락, 스케줄러 중복 실행 방지 |
| [[08. Batch와 스케줄러]] | Kubernetes Job/CronJob, 인력 동기화, 날씨/ESG 스케줄러 |
| [[09. 배포 전략]] | Jenkins, Kaniko, Kubernetes, Blue-Green 무중단 배포 |
| [[10. 운영 이슈와 트러블슈팅]] | 배포, 인증, Kafka, ES, Redis 관련 주요 이슈와 해결 방식 |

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
| 배포 | Jenkins, Kaniko, Docker Hub, Kubernetes, Blue-Green |
| 운영 | Actuator, Prometheus, Grafana |

---