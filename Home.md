# DnDn Backend Wiki

DnDn 백엔드의 구조, 인증/인가, 데이터 처리, 비동기 이벤트, 검색, 캐시, 배치, 배포 전략을 정리하는 기술 문서입니다.

---

| WBS | 개발 일정, 담당 업무, 진행 계획 정리 | [WBS 바로 가기](https://docs.google.com/spreadsheets/d/1zKD-VeyADUBgm0aWjMegf7iwteayjSAPxC_qzSimDQM/edit?usp=sharing) |
| 요구사항 명세서 | 기능 요구사항 및 비기능 요구사항 정리 | [요구사항 명세서 바로 가기](https://docs.google.com/spreadsheets/d/1fuJQMvBLo1qCz4FHHyBuD-mh7SdobIo3/edit?usp=sharing&ouid=106232743371302790593&rtpof=true&sd=true) |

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
| [[API 영상]] | API 테스트 영상 |
| [[ERD 문서]] | 데이터베이스 ERD |
| [WBS 바로 가기](https://docs.google.com/spreadsheets/d/1zKD-VeyADUBgm0aWjMegf7iwteayjSAPxC_qzSimDQM/edit?usp=sharing) | WBS 문서 |
| [요구사항 명세서 바로 가기](https://docs.google.com/spreadsheets/d/1fuJQMvBLo1qCz4FHHyBuD-mh7SdobIo3/edit?usp=sharing&ouid=106232743371302790593&rtpof=true&sd=true) | 요구사항 명세서 |


---