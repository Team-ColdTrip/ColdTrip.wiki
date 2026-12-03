# ❄️ ColdTrip (콜드트립) Wiki

> **냉장 의약품 휴대 여행자를 위한 여행 동선 및 귀국일 콜드체인 안전 플래너**  
> SSAFY 1학기 관통프로젝트 (EnjoyTrip 주제 확장 웹 서비스) · 2인 팀

---

## 📚 위키 목차

- **[01. 프로젝트 개요 및 기획 배경](프로젝트-개요)**  
  기본 정보, 문제 정의(11시 vs 16시 딜레마), 서비스/포트폴리오 목적, 4단계 사용자 흐름, 핵심 기능 요약, 스코프 기준
- **[02. 개발 협업 컨벤션](개발-협업-컨벤션)**  
  Git 브랜치 전략(`main`/`develop`/`feat/*`), 커밋/PR 컨벤션, Backend 코드 컨벤션 및 패키지 구조
- **[03. 역할 분담 및 개발 로드맵](역할-분담-및-일정)**  
  5대 모듈, 심수민·장지형 상세 구현 목록(DB·API·Vue·JUnit 5), `ExternalDataPort` 초기 계약, 마일스톤(`M1`~`M4`) 로드맵, 스코프 가드
- **[04. 기술 스택 선정 근거 및 개발 환경 가이드](기술-스택-및-아키텍처)**  
  코어 스택 선정 이유, 확정 스택(MyBatis · JWT · `SimpleVectorStore` · `Leaflet` 우선 적용), Docker 로컬·우분투 서버 배포 전략
- **[05. 사용자 페르소나 및 핵심 시나리오](사용자-페르소나)**  
  후쿠오카(다회분/규정 초과) · 부산(소량/여름철) 타깃 사용자 페르소나 3종 및 시나리오별 해결 흐름

---

## 🚀 한눈에 보는 프로젝트 요약

| 항목 | 내용 |
| --- | --- |
| **프로젝트명** | ColdTrip (콜드트립) |
| **지원 도시** | 후쿠오카(일본 · 핸드캐리 프리셋) / 부산(국내 · 한국관광공사 TourAPI 연동) |
| **기술 스택** | Java 21 LTS, Spring Boot 4.2.0, Gradle, MyBatis 4.1.0, Spring AI 2.1.0 (`SimpleVectorStore` · OpenAI 호환), JWT, MySQL 8.4 LTS, Redis 7.4, Docker, Node 24 LTS, Vue 3.5 (JS), Pinia, Tailwind CSS, JUnit 5 |
| **심수민 ([@SWWWin](https://github.com/SWWWin))** | 여행 기본 도메인(`users`, `places`, `pickup_hubs`, `trip_plans`, `plan_stops`) · JWT 인증 · 외부 API 연동 + Redis 차등 TTL 캐싱(`24h`/`3h`/`1h`) + 장애 Fallback · `/login`, `/explore` |
| **장지형 ([@medAndro](https://github.com/medAndro))** | 콜드체인·동선 4중 제약 판정 엔진 · `simulation_snapshots` 불변 스냅샷/`Stale` 감지/`version` 낙관적 락 · Spring AI 브리핑/RAG/Redis 중복호출 락 · `/simulator`, `/my-trips` |

---

## 🔗 바로가기

- [저장소 메인 (README)](https://github.com/Team-ColdTrip/ColdTrip)
- [이슈 목록 (Issues)](https://github.com/Team-ColdTrip/ColdTrip/issues)
- [Pull Requests](https://github.com/Team-ColdTrip/ColdTrip/pulls)
- [마일스톤 (Milestones)](https://github.com/Team-ColdTrip/ColdTrip/milestones)
