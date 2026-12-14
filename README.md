<h2>김예준 · Backend Developer</h2>

Linux HA 클러스터를 1년 2개월간 구축·운영한 경험을 바탕으로 Java/Spring 백엔드를 개발합니다. 일부가 실패해도 멈추지 않는 데이터 수집·연동 파이프라인을 설계하고, 결과는 로그와 측정값으로 확인합니다.

<p>
  <a href="mailto:kimyj0830@naver.com"><img src="https://img.shields.io/badge/kimyj0830@naver.com-03C75A?style=flat-square&logo=naver&logoColor=white" alt="Email" /></a>
  <a href="https://team-ai.duckdns.org"><img src="https://img.shields.io/badge/Live-team--ai-2563EB?style=flat-square&logo=googlechrome&logoColor=white" alt="team-ai Live" /></a>
  <a href="CASE_TEAM_AI_TO_OSS.md"><img src="https://img.shields.io/badge/Case%20Study-OSS%20기여%20사례-111827?style=flat-square" alt="OSS Case Study" /></a>
</p>

- 서버 페일오버는 정상이었지만 애플리케이션이 DB에 재연결하지 못해 서비스가 멈춘 장애를 계기로 서버 개발로 전향했습니다.
- 기능을 만들 때 "일부가 실패하면 어떻게 되는가"를 먼저 묻고, 재시도·이력 격리·오프사이트 백업으로 복구 경로를 남깁니다.

<br>

### Projects

| 프로젝트 | 기간 · 역할 | 핵심 구현 및 근거 |
|---|---|---|
| [**team-ai**](https://github.com/kim-yejunn/team-ai) ([서비스](https://team-ai.duckdns.org))<br>팀 AI 코딩 에이전트·IDE 협업 서버 | 2026.11 ~ 운영 중 · 개인<br>기획·백엔드·프론트·IntelliJ 확장·OCI 운영 | • Claude Code·Codex·Antigravity 훅·IntelliJ 확장·Git 훅 기록을 모아 **커밋 전 파일 겹침 감지** 및 다음 세션 문맥 주입<br>• **비차단 3초 훅 타임아웃 + Outbox 재전송**, 이중 비밀 마스킹·AES-256 오프사이트 백업, Spring Modulith + ArchUnit 경계 검증<br>• OCI Docker Compose + Caddy 자동 HTTPS·Grafana/Loki/Prometheus 관측 운영 ([로컬 k6 기준선: 6 VU·30초 864건 오류 0건](https://github.com/kim-yejunn/team-ai/blob/main/docs/perf/baseline-2026-11-24.md))<br>• **관련 외부 기여**: [TokenTracker PR #1258](https://github.com/xiufengsun/TokenTracker/pull/1258) (머지, `v1.5.46` 포함) · [entire PR #3357](https://github.com/entireio/cli/pull/3357) (리뷰 대기) · [상세 사례](CASE_TEAM_AI_TO_OSS.md) |
| [**MoNew**](https://github.com/SB14-GoS/sb14-monew-team01)<br>관심사 맞춤 뉴스 통합 서비스 | 2026.10 ~ 2026.11 · 5인<br>**팀장**, 활동 내역·이벤트 파이프라인·S3 백업/복구·배포 ([PR 38/107](https://github.com/SB14-GoS/sb14-monew-team01/pulls?q=is%3Apr+is%3Amerged+author%3Akim-yejunn)) | • MongoDB 조회 모델로 활동 내역 조회 평균 **3.90 → 1.66ms** ([PR #136](https://github.com/SB14-GoS/sb14-monew-team01/pull/136): 로컬 Testcontainers, 워밍업 20회 후 100회)<br>• Transactional Outbox로 장애 주입 실험 이벤트 유실 **200/400 → 0/400** ([PR #199](https://github.com/SB14-GoS/sb14-monew-team01/pull/199))<br>• multikey·복합 인덱스로 사용자 10만 명 댓글 삭제 평균 **388.9 → 11.1ms** ([PR #199](https://github.com/SB14-GoS/sb14-monew-team01/pull/199)), 50만 행 기사 첫 페이지 중앙값 **35.248 → 0.036ms** ([PR #182](https://github.com/SB14-GoS/sb14-monew-team01/pull/182)) |
| [**Findex**](https://github.com/SB14-Avengers/sb14-findex-team01)<br>공공 Open API 주가지수 연동 (아카이브) | 2026.09 · 6인<br>연동 도메인 전체·이력 조회·배포 ([PR 13/67](https://github.com/SB14-Avengers/sb14-findex-team01/pulls?q=is%3Apr+is%3Amerged+author%3Akim-yejunn)) | • 금융위원회 Open API 지수 167개 **27,625행 연동, 실패 0건** ([연동 섹션](https://github.com/SB14-Avengers/sb14-findex-team01#지수-데이터-연동))<br>• 50건 청크 + 실패 건 단건 폴백 트랜잭션으로 커밋 **28,393 → 553회** ([청크 트랜잭션](https://github.com/SB14-Avengers/sb14-findex-team01#청크-트랜잭션)) |
| [**OneRoof**](https://github.com/kim-yejunn/oneroof) ([배포](https://oneroof-17dq.axhub.app))<br>관련 거래처·판매장려금 지급 통제 | 2026.11 · 개인<br>AX 인재전쟁(삼일PwC) 과제 W07 · 모의 은행/통지 연동<br>[**2,916명 중 상위 5%**](assets/ax-top5-2026-11-23.png) | • 대표자·주소·계좌 중 2개 이상 일치를 **Union-Find**로 전이 판정해 한도 쪼개기 탐지<br>• Spring Modulith 10개 모듈 Outbox·권한·연체 상계 통제, [Testcontainers PostgreSQL 기반 통합 테스트 46개](https://github.com/kim-yejunn/oneroof/blob/main/README.md?plain=1#L48) ([제출 문서](https://github.com/kim-yejunn/oneroof/tree/main/docs/submission)) |

- **학습·배포 과제**: [**Discodeit**](https://github.com/kim-yejunn/14-sprint-mission/tree/%EA%B9%80%EC%98%88%EC%A4%80) (2026.07 ~ 2026.10 · 개인) — Discord형 채팅 백엔드, 저장소 인터페이스 기반 로컬/S3 전환, GitHub Actions CI + JaCoCo/Codecov ([코드 경로](https://github.com/kim-yejunn/14-sprint-mission/tree/%EA%B9%80%EC%98%88%EC%A4%80/sprint-mission-1))

<br>

### Tech Stack

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?style=flat-square&logo=spring&logoColor=white)
![QueryDSL](https://img.shields.io/badge/QueryDSL-0769AD?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

<br>

### Experience · Education

- **시스템엔지니어(주임)** · (주)에스엠인포메이션 기술본부 · 2025.01 ~ 2026.03<br>
  금융·공공기관 서버 접근제어 구축, Linux HA 클러스터 구축·운영과 장애 대응
- **코드잇 스프린트** Spring 백엔드 과정 · 2026.07 ~ 2027.01.28
- **컴퓨터공학 학사** · 학점은행제
- **소프트웨어공학과 전문학사** · 서일대학교
- 정보처리산업기사 · SQL 개발자(SQLD)
