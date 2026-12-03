---
tags: [AEON-HOUSE, 기술백과사전, 개발관리, WBS]
status: active
version: v3.0
updated: 2026-12-03
---

> [!note] 정본 위치
> AEON 기술 용어·개발 관리의 기준 문서. 허브: [[AEON-HOUSE-기술백과사전]]. 아래 본문은 받은 원문 그대로다.

# AEON HOUSE v3.0 — 누적 확장판

2026-12-03. 기존 v2.0 전문을 아래 부록에 보존한다. 본문은 이후 대화의 확장안이며 실제 구현 또는 공식 문서 전수 검증을 의미하지 않는다.

## 1. 15권 정본 분류

- 제01권 컴퓨터 과학 및 하드웨어
- 제02권 수학·통계·알고리즘·자료구조
- 제03권 프로그래밍 언어 및 개발 도구
- 제04권 네트워크 및 인터넷
- 제05권 소프트웨어 아키텍처 및 설계
- 제06권 프론트엔드·모바일·3D
- 제07권 백엔드 및 분산 시스템
- 제08권 데이터베이스 및 데이터 엔지니어링
- 제09권 지식 엔지니어링 및 검색
- 제10권 인공지능 및 에이전트
- 제11권 보안·개인정보·거버넌스
- 제12권 인프라·클라우드·DevOps
- 제13권 품질·장애·성능·유지보수
- 제14권 기업 시스템·자동화·사업화
- 제15권 개발 경영·기술 의사결정·생애주기

기존 15개 관리 영역은 WBS 책임 분류로 유지한다. 15권은 학습 분류이며 동일하지 않다. 앞서 제안한 10권 체계는 15권으로 세분화한다(기초 1~2, 공구 3, 기반시설 4·12, 거실·작업실 6~7, 창고·서재 8~9, 집사 10, 경비 11, 감리 13, 기업 운영 14, 경영 15; 설계 5 독립).

## 2. 추가 기술 용어 사전
기존 정의가 있는 항목은 교차 참조 후보로 남긴다. 아래 ID는 이번 확장 항목 식별자이며 기존 용어의 정본 ID 통합은 별도 작업이다. 모든 항목은 기본 정의 단계이며 심화 설명 완료를 의미하지 않는다.

### 컴퓨터 과학 및 프로그래밍 기초
| ID | 용어 | 집 비유 | 기술 정의 |
|---|---|---|---|
| EXT-001 | Bit | 스위치 하나 | 이진 정보 단위 |
| EXT-002 | Byte | 스위치 8개 묶음 | 8비트 정보 단위 |
| EXT-003 | CPU | 범용 작업 기술자 | 명령어 연산 장치 |
| EXT-004 | GPU | 병렬 작업자 집단 | 병렬 연산 장치 |
| EXT-005 | RAM | 작업대 | 휘발성 작업 메모리 |
| EXT-006 | SSD | 장기 보관함 | 비휘발성 저장장치 |
| EXT-007 | Variable | 이름표 보관함 | 값을 참조하는 이름 |
| EXT-008 | Function | 작업 기계 | 호출 가능한 코드 단위 |
| EXT-009 | Class | 가구 설계도 | 객체의 구조와 동작 정의 |
| EXT-010 | Object | 제작된 가구 | 데이터와 동작을 가진 객체 |
| EXT-011 | Algorithm | 작업 절차 | 문제 해결 단계 |
| EXT-012 | Data Structure | 물품 정리 방식 | 데이터 조직 구조 |
| EXT-013 | Process | 가동 중인 작업실 | 실행 중인 프로그램 인스턴스 |
| EXT-014 | Thread | 작업실 내 작업자 | 프로세스 내 실행 흐름 |
| EXT-015 | Async | 세탁 중 다른 작업 | 완료 대기 중 다른 처리 가능 |
| EXT-016 | Garbage Collection | 폐품 자동 정리 | 도달 불가능한 메모리 자동 회수 |
| EXT-017 | ARM | 설비 명령 규격 A | 명령어 집합 아키텍처 계열 |
| EXT-018 | x86 | 설비 명령 규격 B | 명령어 집합 아키텍처 계열 |
| EXT-019 | NPU | AI 전용 작업자 | 신경망 연산 가속 장치 |
| EXT-020 | Firmware | 설비 내장 제어 지침 | 하드웨어 내장 소프트웨어 |
| EXT-021 | Kernel | 기반시설 총괄 제어기 | 운영체제 핵심 |
| EXT-022 | Linux | 기반시설 운영 체계 | 운영체제 커널 및 관련 생태계 |

### 네트워크 및 인터넷
| ID | 용어 | 집 비유 | 기술 정의 |
|---|---|---|---|
| EXT-023 | Internet | 도시 도로망 | 전 세계 연결 네트워크 |
| EXT-024 | IP Address | 통신 주소 | 네트워크 인터페이스 주소 |
| EXT-025 | Domain | 집 이름 | 인터넷 이름 체계 |
| EXT-026 | DNS | 주소록 | 이름 해석 체계 |
| EXT-027 | Port | 논리적 출입문 번호 | 통신 접점 번호 |
| EXT-028 | TCP | 수령 확인 배송 | 신뢰성 있는 순서 보장 전송 |
| EXT-029 | UDP | 확인 없는 배송 | 비연결형 데이터그램 전송 |
| EXT-030 | HTTP | 요청 응답 규칙 | 웹 통신 프로토콜 |
| EXT-031 | TLS | 보호 배송함 | 통신 암호화 및 인증 프로토콜 |
| EXT-032 | WebSocket | 연결된 인터폰 | 양방향 지속 통신 |
| EXT-033 | SSE | 관리실 방송 | 서버에서 클라이언트로 이벤트 전송 |
| EXT-034 | Proxy | 대리 요청 관리인 | 통신 중개 서버 |
| EXT-035 | Reverse Proxy | 현관 안내소 | 서버 측 요청 중개 |
| EXT-036 | Firewall | 출입 통제벽 | 네트워크 트래픽 통제 |
| EXT-037 | CDN | 지역 물품 보관소 | 콘텐츠 분산 전달망 |
| EXT-038 | CORS | 다른 집 자원 이용 허가 | 브라우저 교차 출처 접근 제어 |
| EXT-039 | JSON | 물품 명세서 | 구조화 데이터 교환 형식 |
| EXT-040 | Serialization | 배송 포장 | 데이터를 전송 가능한 형태로 변환 |

### 개발 환경
| ID | 용어 | 집 비유 | 기술 정의 |
|---|---|---|---|
| EXT-041 | IDE | 종합 작업실 | 통합 개발 환경 |
| EXT-042 | VS Code | 확장형 작업대 | 코드 편집기 |
| EXT-043 | CLI | 문자 제어판 | 명령줄 인터페이스 |
| EXT-044 | Terminal | 명령 입력 공간 | 명령줄 환경 접근 인터페이스 |
| EXT-045 | Shell | 명령 해석 관리자 | 명령 해석 프로그램 |
| EXT-046 | Bash | 작업 명령 체계 | 셸 및 스크립트 언어 |
| EXT-047 | Package | 포장 부품 | 배포 가능한 소프트웨어 단위 |
| EXT-048 | Package Manager | 자재 관리소 | 패키지 및 의존성 관리 도구 |
| EXT-049 | npm | JS 자재 관리소 | JavaScript 패키지 관리 도구 |
| EXT-050 | pip | Python 자재 관리소 | Python 패키지 설치 도구 |
| EXT-051 | Virtual Environment | 독립 공구함 | 격리된 Python 패키지 환경 |
| EXT-052 | Compiler | 설계도 변환기 | 코드 변환 프로그램 |
| EXT-053 | Interpreter | 작업 지시 해석기 | 프로그램 해석 실행 도구 |
| EXT-054 | Build | 납품용 조립 | 소프트웨어 산출물 생성 |
| EXT-055 | Bundler | 납품 세트 조립기 | 코드와 리소스 묶음 생성 |
| EXT-056 | Linter | 설계 규칙 검사관 | 코드 규칙 및 오류 검사 |
| EXT-057 | Formatter | 도면 양식 정리기 | 코드 형식 자동 정리 |
| EXT-058 | Lockfile | 자재 버전 명세 | 의존성 버전 고정 기록 |

### 분산 시스템
| ID | 용어 | 집 비유 | 기술 정의 |
|---|---|---|---|
| EXT-059 | Horizontal Scaling | 별채 추가 | 인스턴스 수 증가 |
| EXT-060 | Vertical Scaling | 작업실 강화 | 서버 자원 증가 |
| EXT-061 | Replication | 창고 복제 | 데이터 복제 |
| EXT-062 | Sharding | 창고 분할 | 데이터 수평 분할 |
| EXT-063 | Failover | 예비 설비 전환 | 장애 시 대체 시스템 전환 |
| EXT-064 | Circuit Breaker | 자동 차단기 | 연쇄 장애 방지 패턴 |
| EXT-065 | Rate Limiting | 방문객 제한 | 요청 빈도 제한 |
| EXT-066 | Consistency | 장부 일치 | 데이터 일관성 |
| EXT-067 | Eventual Consistency | 나중에 장부 일치 | 갱신 중단 시 복제본 수렴 |
| EXT-068 | Dead Letter Queue | 실패 물품 보관소 | 실패 메시지 대기열 |
| EXT-069 | Distributed Lock | 공용 금고 잠금 | 분산 환경 동시 접근 제어 |
| EXT-070 | Saga Pattern | 공사 보상 절차 | 분산 업무 보상 트랜잭션 패턴 |

### AI 모델 기초
| ID | 용어 | 집 비유 | 기술 정의 |
|---|---|---|---|
| EXT-071 | Machine Learning | 사례 기반 교육 | 데이터 기반 학습 |
| EXT-072 | Deep Learning | 다층 판단 교육 | 다층 신경망 학습 |
| EXT-073 | Neural Network | 판단 장치 연결망 | 인공신경망 |
| EXT-074 | Transformer | 자료 관계 파악 두뇌 | Attention 기반 모델 구조 |
| EXT-075 | Attention | 관련 자료 집중 | 입력 요소 관계 가중 계산 |
| EXT-076 | Parameter | 학습된 판단 설정값 | 모델 학습 가능 수치 |
| EXT-077 | Training | 집사 교육 | 모델 학습 |
| EXT-078 | Fine-tuning | 추가 업무 교육 | 기존 모델 추가 학습 |
| EXT-079 | Pre-training | 기본 소양 교육 | 사전학습 |
| EXT-080 | RLHF | 사람 평가 기반 교육 | 인간 피드백 기반 강화학습 |
| EXT-081 | Temperature | 답변 다양성 조절 | 생성 확률 분포 조절값 |
| EXT-082 | Quantization | 두뇌 저장 부담 축소 | 수치 정밀도 축소 |
| EXT-083 | Multimodal | 글 사진 음성 이해 | 복수 데이터 유형 처리 |
| EXT-084 | Structured Output | 정해진 보고서 양식 | 구조화된 모델 출력 |
| EXT-085 | Prompt Caching | 반복 자료 처리 재활용 | 반복 입력 처리 결과 재사용 |

### 기업 시스템
| ID | 용어 | 집 비유 | 기술 정의 |
|---|---|---|---|
| EXT-086 | ERP | 통합 집 관리 | 전사적 자원관리 |
| EXT-087 | HRIS | 거주자 인적 장부 | 인사정보시스템 |
| EXT-088 | HCM | 거주자 성장 관리 | 인적자본관리 |
| EXT-089 | HRM | 거주자 생활 관리 | 인적자원관리 |
| EXT-090 | MES | 작업실 생산 관리 | 제조실행시스템 |
| EXT-091 | CRM | 방문객 거래 관리 | 고객관계관리 |
| EXT-092 | SCM | 물품 공급망 관리 | 공급망관리 |
| EXT-093 | BPM | 집안일 절차 관리 | 업무 프로세스 관리 |
| EXT-094 | BPMN | 절차 표준 설계도 | 업무 프로세스 모델링 표준 |
| EXT-095 | DMN | 조건별 결정표 | 의사결정 모델링 표준 |
| EXT-096 | Process Mining | 집안일 기록 분석 | 이벤트 로그 기반 프로세스 분석 |
| EXT-097 | Task Mining | 개별 작업 행동 분석 | 사용자 작업 패턴 분석 |
| EXT-098 | Digital Twin | 실제 집 연동 모형 | 현실 대상의 디지털 모델 |
| EXT-099 | RPA | 반복 집안일 로봇 | 규칙 기반 업무 자동화 |
| EXT-100 | Hyperautomation | 통합 집안일 자동화 | 여러 자동화 기술 결합 |

### 생애주기 및 방법론
| ID | 용어 | 집 비유 | 기술 정의 |
|---|---|---|---|
| EXT-101 | SDLC | 건축부터 철거까지 | 소프트웨어 생애주기 |
| EXT-102 | EOL | 설비 지원 종료 | 제품 수명 종료 |
| EXT-103 | Deprecation | 구형 설비 사용 자제 안내 | 기능 사용 중단 예정 표시 |
| EXT-104 | Agile | 짧은 공사와 피드백 | 적응형 개발 가치 및 원칙 |
| EXT-105 | Scrum | 반복 공사 운영 틀 | 경험주의 기반 업무 프레임워크 |
| EXT-106 | Kanban | 공사 현황판 | 흐름 시각화 및 진행량 관리 |
| EXT-107 | Waterfall | 순차 공사 | 단계별 순차 개발 모델 |
| EXT-108 | MVC | 설계 기록 화면 제어 분리 | 모델 뷰 컨트롤러 패턴 |
| EXT-109 | Factory | 부품 제작소 | 객체 생성 캡슐화 패턴 |
| EXT-110 | Observer | 설비 변경 알림 구독 | 상태 변화 통지 패턴 |
| EXT-111 | Singleton | 단일 관리실 | 단일 인스턴스 접근 패턴 |
| EXT-112 | OOP | 가구 단위 작업 | 객체지향 프로그래밍 |
| EXT-113 | FP | 작업 함수 조합 | 함수형 프로그래밍 |
| EXT-114 | Procedural | 순서대로 작업 | 절차형 프로그래밍 |
| EXT-115 | Declarative | 원하는 결과 명시 | 선언형 프로그래밍 |
| EXT-116 | Vector | 좌표 화살표 | 수치 배열 또는 벡터 공간 원소 |
| EXT-117 | Matrix | 격자형 수치 설계표 | 행렬 |
| EXT-118 | Probability | 고장 가능성 수치 | 확률 |
| EXT-119 | Derivative | 변화 속도 측정 | 미분 |
| EXT-120 | Optimization | 최적 설비 배치 | 목적함수 최적화 |
| EXT-121 | SOLID | 유지보수 가능한 공법 원칙 | 객체지향 설계 원칙 집합 |

### 데이터 심화 및 분석
| ID | 용어 | 집 비유 | 기술 정의 |
|---|---|---|---|
| EXT-122 | ACID | 장부 거래 안전 규칙 | 원자성 일관성 격리성 지속성 |
| EXT-123 | MVCC | 장부 여러 버전 | 다중 버전 동시성 제어 |
| EXT-124 | Normalization | 중복 장부 정리 | 관계형 데이터 정규화 |
| EXT-125 | Lock | 장부 잠금 | 동시 접근 통제 |
| EXT-126 | OLAP | 운영 기록 종합 분석 | 온라인 분석 처리 |
| EXT-127 | OLTP | 일상 장부 거래 | 온라인 트랜잭션 처리 |
| EXT-128 | BI | 관리비 분석 보고서 | 비즈니스 인텔리전스 |
| EXT-129 | Data Warehouse | 통합 분석 창고 | 분석용 통합 데이터 저장소 |
| EXT-130 | Data Lake | 원본 물품 대형 창고 | 다양한 원시 데이터 저장소 |
| EXT-131 | Lakehouse | 원본과 분석 통합 창고 | 레이크와 웨어하우스 특성 결합 |
| EXT-132 | CDC | 장부 변경 감지 | 변경 데이터 캡처 |
| EXT-133 | Data Catalog | 창고 자료 목록 | 데이터 자산 메타데이터 목록 |
| EXT-134 | Data Stewardship | 창고 기록 책임 | 데이터 관리 책임 활동 |

### 보안 복구 및 권리
| ID | 용어 | 집 비유 | 기술 정의 |
|---|---|---|---|
| EXT-135 | XSS | 게시판 악성 지시 삽입 | 웹 페이지 스크립트 주입 취약점 |
| EXT-136 | CSRF | 거주자 명의 위조 요청 | 교차 사이트 요청 위조 |
| EXT-137 | SQL Injection | 장부 명령 변조 | SQL 명령 주입 취약점 |
| EXT-138 | CVE | 공개 결함 번호 | 공개 취약점 식별 체계 |
| EXT-139 | RTO | 복구 목표 시간 | 서비스 복구 시간 목표 |
| EXT-140 | RPO | 허용 장부 손실 시간 | 복구 시점 목표 |
| EXT-141 | DR | 재난 복구 계획 | 재해 복구 체계 |
| EXT-142 | Incident Response | 사고 대응팀 | 보안 및 운영 사고 대응 |
| EXT-143 | SBOM | 자재 구성 명세 | 소프트웨어 구성 요소 명세 |
| EXT-144 | SCA | 외부 자재 검사 | 소프트웨어 구성 분석 |
| EXT-145 | Dependency Scanning | 자재 결함 검사 | 의존성 취약점 탐지 |
| EXT-146 | MIT | 자재 사용 허가서 A | 허용적 소프트웨어 라이선스 |
| EXT-147 | GPL | 공유 조건부 사용 허가서 | 카피레프트 라이선스 계열 |
| EXT-148 | Apache License | 특허 조항 포함 사용 허가서 | 허용적 소프트웨어 라이선스 |
| EXT-149 | Copyleft | 재배포 시 공유 조건 | 파생물에 라이선스 조건을 유지하는 방식 |
| EXT-150 | PII | 거주자 식별 기록 | 개인 식별 가능 정보 |
| EXT-151 | DLP | 민감 물품 반출 통제 | 데이터 유출 방지 |
| EXT-152 | Pseudonymization | 이름 대신 관리번호 | 가명처리 |
| EXT-153 | Hashing | 물품 지문 생성 | 입력의 고정 길이 요약 생성 |
| EXT-154 | RSA | 공개키 금고 방식 | 공개키 암호 알고리즘 계열 |
| EXT-155 | AES | 공용 비밀키 금고 | 대칭키 블록 암호 |
| EXT-156 | Digital Signature | 검증 가능한 서명 | 무결성 및 서명자 검증 기술 |
| EXT-157 | Alignment | 집사 목표 정렬 | AI 행동과 의도된 가치의 정렬 |
| EXT-158 | Bias | 편향된 판단 | 체계적 편향 |
| EXT-159 | Explainability | 판단 근거 설명 | 모델 결과 설명 가능성 |
| EXT-160 | Vendor Lock-in | 임대사 변경 곤란 | 공급업체 종속 |
| EXT-161 | Portability | 이사 가능성 | 다른 환경으로 이전 가능성 |
| EXT-162 | Sunset | 설비 운영 종료 | 서비스 단계적 종료 |

### 브라우저 자료구조 및 동시성
| ID | 용어 | 집 비유 | 기술 정의 |
|---|---|---|---|
| EXT-163 | Chromium | 화면 설비 기반 | 오픈소스 브라우저 프로젝트 |
| EXT-164 | V8 | 화면 동작 엔진 | JavaScript 및 WebAssembly 엔진 |
| EXT-165 | Event Loop | 작업 순환 관리자 | 이벤트와 작업 실행 조정 |
| EXT-166 | Web API | 거실 내장 설비 창구 | 브라우저 등이 제공하는 인터페이스 |
| EXT-167 | Stack | 위에서 꺼내는 상자 | 후입선출 자료구조 |
| EXT-168 | Heap | 우선순위 물품 선반 | 우선순위 기반 트리 자료구조; 메모리 힙과 구분 |
| EXT-169 | Tree | 가지형 선반 | 계층 자료구조 |
| EXT-170 | Graph | 방 연결 지도 | 정점과 간선 자료구조 |
| EXT-171 | Hash | 물품 지문 | 해시 함수의 결과 또는 관련 개념 |
| EXT-172 | Big-O | 규모 증가에 따른 작업량 | 점근적 복잡도 상한 표기 |
| EXT-173 | BFS | 가까운 방부터 탐색 | 너비 우선 탐색 |
| EXT-174 | DFS | 한 복도를 끝까지 탐색 | 깊이 우선 탐색 |
| EXT-175 | Recursion | 같은 작업을 작은 단위로 반복 호출 | 자기 호출 기반 문제 해결 |
| EXT-176 | Mutex | 한 명만 쓰는 열쇠 | 상호 배제 잠금 |
| EXT-177 | Semaphore | 정해진 수의 출입증 | 동시 접근 수 제어 |
| EXT-178 | Coroutine | 중단 후 재개하는 작업자 | 실행 중단 및 재개 가능한 루틴 |
| EXT-179 | asyncio | 비동기 작업 관리실 | Python 비동기 I/O 라이브러리 |
| EXT-180 | Task | 예약된 비동기 작업 | 코루틴 실행을 관리하는 객체 |
| EXT-181 | Future | 미래 작업 결과표 | 아직 완료되지 않은 결과 표현 |
| EXT-182 | Await | 작업 결과 대기 | 비동기 완료를 기다리는 구문 |

### 클라우드 검색 및 인터페이스
| ID | 용어 | 집 비유 | 기술 정의 |
|---|---|---|---|
| EXT-183 | Kubernetes | 조립식 주택 단지 관리 | 컨테이너 오케스트레이션 |
| EXT-184 | Serverless | 설비 운영 위탁 | 서버 관리 추상화 실행 모델 |
| EXT-185 | IaC | 코드로 작성한 시설 도면 | 코드 기반 인프라 관리 |
| EXT-186 | Inverted Index | 단어별 책 위치표 | 검색어에서 문서로 매핑하는 색인 |
| EXT-187 | BM25 | 책 관련성 점수표 | 어휘 기반 검색 순위 함수 |
| EXT-188 | Hybrid Search | 여러 색인 결합 검색 | 복수 검색 방식 결합 |
| EXT-189 | API Contract | 창구 이용 계약서 | API 입력 출력 오류 규약 |
| EXT-190 | gRPC | 규격화된 원격 작업 요청 | 원격 프로시저 호출 프레임워크 |
| EXT-191 | GraphQL | 필요 물품만 지정하는 요청서 | API 질의 언어 및 실행 명세 |
| EXT-192 | Protobuf | 압축 규격 물품 명세 | 구조화 데이터 직렬화 형식 |
| EXT-193 | OpenAPI | 창구 규격서 | HTTP API 기술 명세 |
| EXT-194 | Streaming | 연속 물품 전달 | 데이터 연속 처리 |
| EXT-195 | Pub/Sub | 관리실 구독 방송 | 발행 구독 메시징 |
| EXT-196 | Backpressure | 배송 속도 조절 | 소비 능력에 맞춘 생산 흐름 제어 |
| EXT-197 | Edge Computing | 각 방의 현장 처리 | 데이터 발생지 근처 연산 |
| EXT-198 | MQTT | 스마트 설비 메시지 규칙 | 경량 발행 구독 프로토콜 |
| EXT-199 | Sensor | 온도 감지기 | 물리량 감지 장치 |

### 사용자 경험 모바일 3D 및 학습 인프라
| ID | 용어 | 집 비유 | 기술 정의 |
|---|---|---|---|
| EXT-200 | Funnel | 입주 단계별 통과율 | 단계별 전환 분석 |
| EXT-201 | Retention | 재방문 거주자 비율 | 사용자 유지 지표 |
| EXT-202 | A/B Test | 두 인테리어 비교 실험 | 대안 간 무작위 비교 실험 |
| EXT-203 | Persona | 대표 거주자 모형 | 사용자 유형 모델 |
| EXT-204 | Journey Map | 거주자 생활 여정 지도 | 사용자 경험 흐름 시각화 |
| EXT-205 | Usability Test | 입주 생활 시험 | 사용성 검증 |
| EXT-206 | i18n | 다국어 대응 설계 | 국제화 |
| EXT-207 | l10n | 지역별 인테리어 조정 | 현지화 |
| EXT-208 | Unicode | 문자 공통 번호표 | 문자 인코딩 표준 체계 |
| EXT-209 | Locale | 지역 생활 설정 | 언어 지역 형식 설정 |
| EXT-210 | Native App | 전용 이동식 공간 | 플랫폼 전용 앱 |
| EXT-211 | PWA | 설치 가능한 웹 거실 | 웹 기술 기반 앱 경험 |
| EXT-212 | Flutter | 공통 이동식 공간 제작틀 | 크로스 플랫폼 UI SDK |
| EXT-213 | React Native | 공통 모바일 인테리어 틀 | React 기반 네이티브 앱 프레임워크 |
| EXT-214 | WebGL | 가상 모형 표시 설비 | 웹 그래픽 API |
| EXT-215 | WebGPU | 고성능 가상 모형 설비 | 웹 GPU 그래픽 및 연산 API |
| EXT-216 | Three.js | 3D 모형 제작 공구 | JavaScript 3D 라이브러리 |
| EXT-217 | Shader | 표면 표현 작업 지시 | GPU에서 실행되는 그래픽 프로그램 |
| EXT-218 | CUDA | GPU 작업 지시 체계 | NVIDIA 병렬 컴퓨팅 플랫폼 |
| EXT-219 | MLOps | 집사 교육 운영 관리 | ML 생애주기 운영 |
| EXT-220 | Dataset | 교육 자료 묶음 | 학습 평가 데이터 집합 |
| EXT-221 | Model Registry | 집사 두뇌 버전 장부 | 모델 버전 및 메타데이터 관리 |
| EXT-222 | Profiling | 설비별 자원 측정 | 실행 성능 분석 |
| EXT-223 | Benchmark | 표준 설비 성능 시험 | 비교 가능한 성능 측정 |
| EXT-224 | Memory Optimization | 작업대 공간 절약 | 메모리 사용 최적화 |

### 장애 백과사전
| ID | 용어 | 집 비유 | 기술 정의 |
|---|---|---|---|
| EXT-225 | Memory Leak | 수도 누수 | 불필요한 메모리 미회수 |
| EXT-226 | Deadlock | 서로 문 열기를 기다림 | 작업 간 자원 대기 교착 |
| EXT-227 | Race Condition | 동시 장부 수정 | 실행 순서에 따라 결과 변화 |
| EXT-228 | Cascading Failure | 연쇄 설비 고장 | 장애 전파 |
| EXT-229 | Overload | 방문객 과밀 | 처리 용량 초과 |
| EXT-230 | Data Corruption | 장부 손상 | 데이터 손상 |
| EXT-231 | Model Drift | 집사 판단 성능 변화 | 시간에 따른 모델 성능 또는 동작 변화 |
| EXT-232 | Vulnerability | 숨겨진 자재 결함 | 보안 취약점 |
| EXT-233 | Configuration Drift | 설계도와 실제 설정 불일치 | 의도와 실제 설정 차이 |

## 3. 관점 및 분류 체계

### 3.1 여섯 가지 설계도
| 설계도 | 질문 | 기술 |
|---|---|---|
| 공간 | 기능은 어디에 있는가 | Frontend, Backend, Database |
| 배관 | 정보는 어떻게 이동하는가 | API, Network, Protocol |
| 인력 | 누가 수행하는가 | Agent, Service, Process |
| 보안 | 누가 무엇을 할 수 있는가 | RBAC, RLS, Authentication |
| 업무 흐름 | 어떤 순서로 작동하는가 | Workflow, Event, Transaction |
| 실제 배치 | 어디에서 실행되는가 | Vercel, Railway, Supabase |

API의 대표 비유는 작업 접수 창구이고 배관은 통신 경로다. 논리적 층과 물리적 배포를 구분한다. 동일 기술이 여러 관점에 나타날 수 있다.

### 3.2 기술 유형
| 유형 | 비유 | 예시 |
|---|---|---|
| Language | 작업 언어 | Python, JavaScript |
| Runtime | 설비 작동 환경 | Node.js |
| Framework | 건축 골조 | FastAPI, Django |
| Library | 공구 | React, Pandas |
| Protocol | 통신 규칙 | HTTP, MCP, TCP |
| Standard | 공인 규격 | BPMN, DMN, SQL 표준 |
| Specification | 상세 규격서 | OpenAPI |
| Pattern | 검증된 공법 | MVC, Saga |
| Platform | 운영 기반 | Supabase, Vercel |
| Tool | 작업 장비 | Git, Playwright |
| Service | 위탁 업무 | 호스팅 |
| Methodology | 공사 방식 | Agile, Scrum(프레임워크) |
| Principle | 운영 원칙 | SOLID, Zero Trust |
| Metric | 측정값 | Latency, Throughput |

### 3.3 해결하는 근본 문제 12개
| 문제 | 기술 |
|---|---|
| 표현 | HTML, JSON, XML |
| 계산 | CPU, GPU, Algorithm |
| 기억 | RAM, Database, Cache |
| 검색 | SQL, Index, Embedding |
| 전달 | API, HTTP, MCP |
| 판단 | LLM, Rule Engine, DMN |
| 실행 | Runtime, Agent, Workflow |
| 연결 | Connector, Adapter, Event Bus |
| 보호 | Encryption, RBAC, Firewall |
| 검증 | Testing, Evaluation, Audit |
| 확장 | Scaling, Container, Microservices |
| 복구 | Backup, Rollback, Failover |

## 4. 집의 전체 생애주기
| 단계 | 기술 | 산출물 및 통과 기준 |
|---|---|---|
| 토지 조사 | Feasibility Study | 타당성·비용·위험 검토 |
| 요구사항 | Requirements Engineering | 요구사항과 인수 조건 승인 |
| 설계 | System Design, Architecture | 설계도 및 ADR 승인 |
| 자재 선정 | Tech Stack, Dependency Management | 대안·라이선스·버전 검토 |
| 시공 | Software Construction | 코드 및 단위 테스트 |
| 감리 | Testing, Verification, Validation | 요구사항 충족 및 검수 |
| 입주 | Deployment, Onboarding | 배포·사용자 안내·복구 준비 |
| 운영 | DevOps, SRE, FinOps | 운영 지표와 비용 관리 |
| 보수·증축 | Maintenance, Refactoring, Scaling | 회귀 검사 및 용량 검증 |
| 재난 대응 | Disaster Recovery, Incident Management | 복구 훈련과 사고 보고 |
| 이사 | Migration, Portability | 데이터 대조 및 전환 검증 |
| 철거 | Decommissioning, Data Disposal | 보존 의무 확인·접근 회수·삭제 검증 |

## 5. 설명 깊이 및 기술 항목 표준
Level 1 용어 인지 → Level 2 비유·개념 이해 → Level 3 입력·처리·출력 원리 → Level 4 관계·대안 이해 → Level 5 설계·검증. 이는 기존 구현 성숙도 M0~M5와 별개다.

모든 정본 항목에 고유 ID, 별칭, 소속 권, WBS 연결, 기술 유형, 해결 문제, 설계도 관점, 설명 레벨, 구현 상태, 마지막 검증일을 기록한다. 다음 16개 질문을 심화 항목의 필수 목차로 한다.
1. 무엇인가?
2. 집의 어느 부분인가?
3. 왜 등장했는가?
4. 이전에는 어떻게 해결했는가?
5. 내부 작동 원리는?
6. 입력과 출력은?
7. 의존 기술은?
8. 유사 기술과 차이는?
9. AEON 적용 사례는?
10. 반드시 필요한가?
11. 비용과 위험은?
12. 대체 기술은?
13. 비유의 한계는?
14. 검증 방법은?
15. 하위 용어는?
16. 공식 출처는?

추가 필드: 최초 등장 배경, 이전·후속 기술, 활용 분야, 성숙도, 버전별 변경, 지원 종료, 이전 방법, 실습(예상/실제 결과·실패 원인·복구), 장애 증상·진단·예방. 미확인 정보는 미확인으로 표기한다.

## 6. 기술 계보 및 관계 지도
업무 자동화의 개념적 흐름: 수작업 → Software → API → RPA → Workflow → LLM → AI Agent → Agentic System. 실제 발명 순서나 대체 관계는 아니다. 데이터베이스·네트워크·웹·AI·보안별 계보는 공식 출처를 확인하여 확장한다.

JavaScript → TypeScript(언어 확장), JavaScript → Node.js(실행 환경), JavaScript → React(UI 개발), Node.js 환경에서 npm 사용, React 프로젝트에 Vite 빌드 지원. 이는 필수 의존성을 일률적으로 뜻하지 않는다.

| 관계 | 예시 |
|---|---|
| IS_A | PostgreSQL → 관계형 DBMS |
| PART_OF | Component → UI |
| DEPENDS_ON | 특정 Vite 개발 환경 → Node.js |
| USES | RAG → 검색 시스템 |
| ALTERNATIVE_TO | React ↔ Vue |
| EXTENDS | TypeScript → JavaScript |
| PROTECTS | RLS → 데이터 행 접근 |
| DEPLOYED_ON | AEON Frontend → Vercel (기존 설명 기준, 미실사) |
| VERIFIED_BY | API → 통합 테스트 |

관계는 출발 ID, 관계 유형, 도착 ID, 적용 조건, 근거, 검증일을 기록한다. 역관계와 순환 관계를 검토한다.

## 7. 실습 백과사전
| 기술 | 실습 | 예상 결과 및 검증 |
|---|---|---|
| HTML | 문구 변경 | 화면에 새 문구 표시 |
| CSS | 색상 크기 변경 | 스타일만 변경 |
| JavaScript | 버튼 동작 | 클릭 시 지정 동작 |
| API | 테스트 서버 요청 | 상태 코드와 응답 확인 |
| JSON | 요청 응답 읽기 | 필드 타입 및 구조 확인 |
| SQL | 가상 직원 조회 | 예상 행과 일치 |
| Git | 변경 전후 비교 | diff에 변경 표시 |
| RAG | 문서 기반 답변 | 출처와 답변 일치 |
| Embedding | 문장 유사도 비교 | 상대적 유사도 관찰 |
| RBAC | 관리자·직원 비교 | 허용/거부 결과 확인 |
| Unit Test | 정상·오류 입력 | 기대 결과와 일치 |
| Rollback | 시험 환경 이전 버전 복구 | 버전 및 데이터 호환 확인 |

실습은 가상 데이터와 격리 환경을 사용한다. 실제 결과는 수행 후 기록하며, 실패 원인·복구 방법·재검증을 남긴다. 운영 DB나 개인정보로 실습하지 않는다.

## 8. 기술 의사결정 백과사전
| 비교 | 선택 기준 |
|---|---|
| Monolith vs Microservices | 관리 편의성과 독립 배포·확장 비용 |
| SQL vs NoSQL | 데이터 구조·질의·일관성 요구 |
| RAG vs Fine-tuning | 최신 근거 제공과 모델 행동 학습 |
| Agent vs Workflow | 유연한 판단과 예측 가능한 실행 |
| Cloud vs On-premise | 운영 부담·통제·규제 |
| Open Source vs SaaS | 라이선스·운영 책임·종속(서로 배타적이지 않음) |
| Build vs Buy | 직접 개발 비용·차별성·유지보수 |
| REST vs GraphQL | 자원 중심 인터페이스와 선택적 질의 |
| Synchronous vs Asynchronous | 응답 시점·복잡성·복구 |
| Automation vs Manual | 반복량·오류 위험·인간 판단 가치 |

ADR에 문제, 후보, 현행 유지 대안, 비용, 보안, 성능, 유지보수, 이전 가능성, 검증 결과, 승인자를 기록한다. 학습 등록은 도입 승인이 아니다.

## 9. 장애 및 품질 관리
장애 사전은 위 EXT 항목 외에도 Vendor Lock-in을 포함한다. Memory Leak은 메모리 증가 추세와 프로파일링, Deadlock은 대기 그래프와 타임아웃, Race Condition은 동시성 재현 테스트, Cascading Failure는 의존성 추적과 차단기, Overload는 부하 지표, Data Corruption은 무결성 검사와 백업 복원, Model Drift는 기준 평가셋 비교, Vendor Lock-in은 내보내기·이전 시험, Vulnerability는 보안 검사 및 패치, Configuration Drift는 설정 비교로 진단한다. 실제 복구는 원인과 환경에 따라 결정한다.

백과사전 품질 기준: 누락(외부 지식체계 대조), 중복(ID·동의어), 비유 충돌(고정 대응표), 오류(공식 문서), 노후화(버전·EOL), 설명 부족(Level), 선행 지식(재귀 확장), 실제 적용(코드 경로), 변경(이력), 학습 효과(실습·문제), 출처 신뢰성(표준·공식 문서·논문), 비유 정확성(한계 명시).

## 10. 자기 확장 시스템 및 개발 에이전트 지시
1. 개발 작업에서 새 기술·용어 발견.
2. 정본 및 별칭 검색, 중복·충돌 확인.
3. 미등록 용어를 확장 후보로 등록하고 하위 용어 재귀 탐색(예: asyncio → Coroutine, Event Loop, Task, Future, Await).
4. 공식 출처 확인, 집 비유와 기술 정의 작성, 설명 레벨 지정.
5. 관련 기술 ID 및 WBS 연결, 실제 사용 근거와 도입 후보 구분.
6. 기술 정확성·비유 충돌·출처·검증 방법 리뷰.
7. 변경 제안 및 승인 후 버전 갱신. 기존 원문 보존, 삭제·대체는 별도 승인.

Claude Code/Codex는 개발과 별도로 이 절차를 수행하도록 지시한다. 자동 실행 시스템이 이미 구현된 것은 아니다. 미확인 항목은 완료로 표시하지 않는다.

## 11. 외부 지식체계 대조 계획
| 기준 | 대조 범위 | 상태 |
|---|---|---|
| SWEBOK | 소프트웨어 공학 지식 영역 | 미대조 |
| ACM/IEEE CS 교육과정 | 컴퓨터과학 기초 및 교육 범위 | 미대조 |
| SFIA | 기술 역량 및 책임 수준 | 미대조 |
| OWASP | 웹·API·AI 보안 위험 | 미대조 |
| NIST | 보안·개인정보·AI 위험 관리 | 미대조 |
| CNCF | 클라우드 네이티브 기술 분류 | 미대조 |

참고 시작점(이번 작성에서 접속·최신판 확인하지 않음): https://www.computer.org/education/bodies-of-knowledge/software-engineering ; https://www.acm.org/education/curricula-recommendations ; https://sfia-online.org/ ; https://owasp.org/ ; https://www.nist.gov/ ; https://www.cncf.io/ . 각 기준의 버전, 항목, 대응 ID, 누락, 제외 이유, 검증일을 기록할 대조표를 작성한다. SWEBOK v4의 영역 수 등은 공식 원문 확인 후 확정한다.

## 12. 웹 백과사전 확장 설계
3층 AI·서재(LLM, Agent, MCP, RAG, Ontology, Embedding), 2층 작업실(Python, FastAPI, API, Rule Engine, Workflow, Queue), 1층 거실(HTML, CSS, React, Vite, TypeScript, Component), 지하 창고(SQL, PostgreSQL, Supabase, Schema, Index, Migration). 전 층에 보안·감리·운영을 적용한다. 공간 선택 → 용어 검색 → Level 1~5 설명 → 관계 그래프 → 실습 → WBS 연결. 15권 목차 및 가나다/영문 색인도 제공한다. MD를 정본으로 유지하고 웹은 파생 표현으로 관리한다. 웹 구현은 별도 승인 과제다.

## 13. 누락 검증 및 향후 작업
- 6개 기초 확장 분야, 15개 전문 영역, 20개 추가 관점의 용어를 위 확장 사전에 통합했다. 중복은 정본 통합 대상으로 남긴다.
- 기존 234개 용어 및 99개 WBS라는 v2.0 집계는 원문 보존 대상이며 이번 확장 항목 수와 단순 합산하여 고유 용어 수라고 주장하지 않는다.
- 500개 이상은 초기 목표이지 완료 기준이 아니다. 모든 핵심 용어 Level 5, 공식 출처, 관계 ID, 실제 코드 경로, 검수 기준은 후속 작업이다.
- 실제 AEON 저장소 실사, 외부 기준 전수 대조, 실습 실행, 웹 구현은 미완료다.
- 변경 이력: v3.0은 이후 대화의 확장 제안을 누적 반영한 설계판이다. v2.0 원문과 충돌할 경우 원문을 삭제하지 않고 정정 제안으로 관리한다.

## 부록 A. v2.0 원문 전체 (v1.0 포함)

# AEON HOUSE 기술백과사전 및 통합 개발 관리 체계 v2.0

2026-12-03 · 확장 설계안 · 실제 저장소 미검증

## A. 공통 세계관과 헌법

집의 설계, 건축, 입주, 생활, 관리, 증축을 하나의 기준으로 삼는다. 건물주는 Product Owner, 건축가는 Architect, 시공팀은 개발자, 집사는 AI Agent, 경비실은 Governance, 감리는 QA, 시설관리자는 DevOps다. 지붕은 Architecture, 3층은 AI와 서재, 2층은 백엔드 작업실, 1층은 프론트엔드 거실, 지하는 데이터 창고다. API는 작업 접수 창구이며 층간 연결은 통신 설비다. 외부 임대사는 Vercel·Railway·Supabase, 외부 설계도 보관소는 GitHub다.

```text
                 지붕: Architecture
       ┌──────────────────────────┐
       │ 3층: AI 집사 / 지식 서재 │
       │ 2층: Backend 작업실      │ ← API 접수 창구
       │ 1층: Frontend 현관·거실   │
       ├──────────────────────────┤
       │ 지하: Database 창고      │
       └──────────────────────────┘
       전 층: Governance / QA / 운영
```

비유 분류: 공간(계층), 사람(역할), 설비(연결), 물건(도구), 규칙(정책), 행위(개발·운영). 대표 비유를 고정하고 기술적 정의를 병기한다. 층은 논리적 설명이지 물리적 서버 배치가 아니다. 실제 권한 검증과 감사는 전 계층에서 이루어진다. 비유는 기술적 보장과 동일하지 않다.

확장 원칙: 세계관 일관성, 원문 보존, 용어 재귀 확장, 관계 중심 설명, 비유 한계 명시, 학습과 도입 구분, 검증 가능성, 버전 관리. 새 용어가 등장하면 사전에 등록하고 기존 정의와 충돌하면 승인 전 변경하지 않는다.

## B. 기술백과사전 — 15개 관리 영역

각 항목은 기술명, 고정 비유, 실제 정의를 제공한다. 상세 항목은 아래 표준 양식으로 계속 확장한다. 기술 후보는 도입 확정이 아니다.


### 01. 제품 기획 — 건물주와 건축 목적

| 기술 용어 | 집에서의 비유 | 실제 의미 |
|---|---|---|
| Product Owner | 건물주 | 제품 방향과 우선순위 결정자 |
| Product Manager | 건축사업 관리자 | 제품 기획 및 개발 관리 |
| Requirement | 건축 요구사항 | 시스템 충족 조건 |
| PRD | 건축 요구사항 명세서 | 제품 요구사항 문서 |
| Backlog | 미완료 공사 목록 | 향후 개발 작업 목록 |
| Roadmap | 단계별 건축 계획 | 장기 개발 일정 |
| MVP | 최소 입주 가능 주택 | 핵심 기능만 갖춘 초기 제품 |
| PoC | 시험 시공 | 기술 구현 가능성 검증 |
| ROI | 건축 투자 대비 수익 | 투자 대비 효과 |
| User Story | 입주자의 생활 요구 | 사용자 관점 기능 요구사항 |
| Acceptance Criteria | 준공 승인 조건 | 기능 인수 기준 |


### 02. 아키텍처 — 건축 설계 및 구조

| 기술 용어 | 집에서의 비유 | 실제 의미 |
|---|---|---|
| Architecture | 건축 설계 체계 | 시스템 전체 구조와 연결 관계 |
| Module | 독립된 방 | 특정 기능 구성 단위 |
| Monolith | 단일 주택 | 통합 배포 애플리케이션 |
| Microservices | 독립 별채 | 독립 배포 가능한 서비스 |
| Modular Monolith | 내부 구획이 명확한 주택 | 모듈화된 단일 애플리케이션 |
| Coupling | 방 사이 구조적 의존성 | 구성 요소 간 결합도 |
| Cohesion | 방 내부 용도 일관성 | 모듈 내부 기능 응집도 |
| Dependency | 전기·수도 의존 | 다른 구성 요소에 대한 의존성 |
| Scalability | 증축 가능성 | 사용량 증가 대응 능력 |
| Availability | 집 이용 가능 상태 | 서비스 이용 가능성 |
| Fault Isolation | 방화구획 | 장애 확산 방지 |
| ADR | 건축 설계 변경 결정서 | 아키텍처 의사결정 기록 |
| Technical Debt | 미뤄둔 보수공사 | 임시 구현으로 발생한 미래 개선 비용 |
| Refactoring | 기능 유지 내부 개선 | 동작 유지 코드 구조 개선 |
| Event-driven Architecture | 센서 신호에 반응하는 집 | 사건 발생에 따라 구성 요소가 처리하는 구조 |


### 03. 프론트엔드 — 현관과 거실

| 기술 용어 | 집에서의 비유 | 실제 의미 |
|---|---|---|
| HTML | 벽과 바닥 | 웹 문서 구조 |
| CSS | 벽지와 인테리어 | 화면 디자인 |
| JavaScript | 자동문과 스위치 | 화면 동작 및 프로그램 로직 |
| TypeScript | 규격 명시 설비 도면 | 정적 타입 검사 지원 JavaScript 확장 언어 |
| React | 조립식 인테리어 체계 | UI 개발 라이브러리 |
| Vite | 인테리어 조립 장비 | 개발 서버 및 빌드 도구 |
| Component | 재사용 가구 | 독립 UI 구성 요소 |
| State | 조명 점등 상태 | 화면의 현재 데이터 |
| Props | 가구 설치 조건 | 컴포넌트 입력값 |
| Router | 방으로 안내하는 복도 | 화면 경로 전환 관리 |
| UI | 손잡이와 스위치 | 사용자 인터페이스 |
| UX | 집에서 생활하는 경험 | 사용자 경험 |
| Responsive Design | 공간에 맞춰 변하는 가구 | 화면 크기 대응 설계 |
| Accessibility | 경사로와 편의시설 | 다양한 사용자 접근성 |
| Rendering | 인테리어를 실제 표시 | 화면 생성 및 표시 |
| DOM | 집 내부 구성 목록과 계층 | 웹 문서 객체 구조 |
| Dashboard | 거실 게시판 | 주요 정보 시각화 화면 |
| AG-UI | 집사의 진행 상황 표시 장치 | 에이전트와 사용자 인터페이스 간 이벤트 연결 규격 |


### 04. 백엔드 — 주방과 작업실

| 기술 용어 | 집에서의 비유 | 실제 의미 |
|---|---|---|
| Python | 작업실 작업 언어 | 프로그래밍 언어 |
| FastAPI | 표준 작업 접수 설비 | Python API 프레임워크 |
| Business Logic | 집안일 처리 규칙 | 실제 업무 처리 로직 |
| API | 작업 요청 접수 창구 | 프로그램 간 기능 호출 인터페이스 |
| Endpoint | 개별 접수 창구 | 특정 API 접근 경로 |
| REST API | 표준 창구 이용 방식 | 자원 중심 API 설계 방식 |
| Request | 작업 요청서 | 클라이언트 요청 |
| Response | 작업 결과 통지서 | 서버 응답 |
| Middleware | 요청 검문소 | 요청 처리 중간 계층 |
| Validation | 요청서 검사 | 입력 데이터 검증 |
| Rule Engine | 전산화된 집안 규칙집 | 명시적 업무 규칙 실행 |
| Workflow Engine | 집안일 순서 관리 장치 | 업무 절차 및 상태 관리 |
| Queue | 작업 대기 목록 | 비동기 작업 대기열 |
| Scheduler | 예약 시간표 | 지정 시점 작업 실행 |
| Transaction | 한꺼번에 완료할 공사 | 원자적으로 처리되는 작업 단위 |
| Idempotency | 중복 요청에도 효과 동일 | 반복 요청의 효과를 동일하게 유지 |
| Retry | 실패 작업 재시도 | 실패 처리 재실행 |
| Exception | 예상 밖 작업 상황 | 프로그램 실행 중 예외 |
| Cache | 자주 쓰는 물건 가까이 보관 | 빠른 접근을 위한 임시 저장 |
| DMN | 규칙 결정표 | 업무 의사결정 모델링 표준 |
| Temporal | 중단 후 이어가는 공사 관리 장치 | 지속성 있는 워크플로 실행 플랫폼 |
| n8n | 외부 설비 연결 자동화 장치 | 워크플로 자동화 도구 |


### 05. 데이터 — 지하 창고

| 기술 용어 | 집에서의 비유 | 실제 의미 |
|---|---|---|
| Database | 자료 보관소 | 구조화된 데이터 저장 체계 |
| DBMS | 창고 관리 시스템 | 데이터베이스 관리 소프트웨어 |
| PostgreSQL | 특정 창고 관리 시스템 | 관계형 DBMS |
| Supabase | 창고와 관리 설비 임대사 | PostgreSQL 기반 백엔드 플랫폼 |
| SQL | 창고 요청 언어 | 데이터베이스 질의 언어 |
| Table | 용도별 선반 | 데이터 테이블 |
| Row | 개별 물품 기록 | 데이터 행 |
| Column | 물품 기록 항목 | 데이터 열 |
| Schema | 창고 구조와 규격 | 데이터 구조 정의 |
| Primary Key | 물품 고유번호 | 행 고유 식별자 |
| Foreign Key | 연결 물품 관리번호 | 테이블 간 참조 관계 |
| Index | 물품 위치 색인 | 검색 효율 자료구조 |
| JOIN | 관련 선반 기록 결합 | 테이블 간 데이터 결합 |
| CRUD | 등록·조회·수정·폐기 | 데이터 기본 처리 |
| Migration | 창고 구조 변경 공사 | 데이터 구조 변경 |
| Backup | 물품 기록 복제본 | 데이터 백업 |
| Restore | 복제본으로 복원 | 데이터 복구 |
| ETL | 수집·분류·보관 | 데이터 추출·변환·적재 |
| MDM | 관리번호와 명칭 통일 | 기준정보 관리 |
| Data Integrity | 장부와 물품 일치 | 데이터 무결성 |
| Data Lineage | 물품 입고 이동 경로 | 데이터 생성·변환 추적 |
| pgvector | 창고의 의미 좌표 색인 | PostgreSQL 벡터 확장 |
| dbt | 창고 자료 정리 공정 | SQL 기반 데이터 변환 및 테스트 도구 |


### 06. 지식 — 서재

| 기술 용어 | 집에서의 비유 | 실제 의미 |
|---|---|---|
| Knowledge Base | 전문 도서관 | 지식 저장 체계 |
| Ontology | 도서 개념 관계 체계 | 개념과 관계의 형식적 정의 |
| Taxonomy | 도서 상하위 분류 | 계층적 분류 체계 |
| Knowledge Graph | 책과 개념 연결 지도 | 관계 기반 지식 표현 |
| Entity | 등록된 개별 대상 | 식별 가능한 개체 |
| Relation | 대상 사이 관계 | 개체 간 연결 |
| RDF | 관계 기록 표준 문장 | 주어·술어·목적어 기반 데이터 모델 |
| OWL | 개념 관계 상세 규칙집 | 온톨로지 표현 언어 |
| Embedding | 책 의미 좌표화 | 의미의 수치 벡터 표현 |
| Vector | 의미 좌표 | 수치 배열 |
| Vector DB | 의미 좌표 색인소 | 벡터 검색용 저장 체계 |
| Chunking | 책을 단락으로 분할 | 문서 분할 처리 |
| Semantic Search | 내용으로 책 검색 | 의미 기반 검색 |
| RAG | 참고 도서를 찾아 답변 | 검색 증강 생성 |
| Reranking | 관련성순 책 재배열 | 검색 결과 재정렬 |
| Metadata | 저자·출판일·도서번호 | 데이터 설명 정보 |
| Provenance | 지식 출처 기록 | 정보 출처 및 생성 이력 |
| Neo4j | 관계 지도 전용 서고 | 그래프 데이터베이스 |


### 07. AI — 집사와 전문 관리인

| 기술 용어 | 집에서의 비유 | 실제 의미 |
|---|---|---|
| LLM | 집사의 언어 추론 능력 | 대규모 언어 모델 |
| Gemini | 집사의 특정 두뇌 | Google AI 모델 계열 |
| Agent | 업무 권한을 가진 집사 | 목표 기반 AI 실행 시스템 |
| Multi-Agent | 전문 집사 조직 | 복수 에이전트 협업 |
| Orchestrator | 총괄 집사 | AI 작업 계획 및 조정 |
| Prompt | 집사 지시문 | AI 입력 지시 |
| System Prompt | 집사 기본 행동 지침 | 모델 상위 행동 지시 |
| Context | 집사가 참고하는 자료 | 모델 판단 정보 |
| Context Window | 한번에 검토 가능한 자료량 | 컨텍스트 처리 한도 |
| Token | 지시문의 작은 언어 단위 | 모델 텍스트 처리 단위 |
| Tool Calling | 집사의 설비 호출 | AI 외부 함수 호출 |
| MCP | 집사와 설비 연결 규격 | AI와 도구·데이터 연결 프로토콜 |
| Memory | 집사 업무 기록장 | 지속 활용 정보 |
| Planning | 집안일 계획 | 목표 달성 단계 설계 |
| Inference | 집사 상황 해석 | 모델 결과 생성 |
| Hallucination | 집사가 사실을 지어냄 | 사실과 다른 AI 생성 결과 |
| Guardrail | 집사 행동 제한 장치 | AI 입력·출력·행동 통제 |
| Model Gateway | 두뇌 선택 관리소 | 여러 모델 통합 접근 계층 |
| Fallback | 대체 집사 | 장애 시 대체 처리 |
| Evaluation | 집사 업무 평가 | AI 품질 검증 |
| LLMOps | 집사 조직 운영 | LLM 서비스 운영 관리 |
| LangGraph | 집사 업무 흐름 지도 | 상태 기반 에이전트 실행 프레임워크 |
| PydanticAI | 집사 요청 규격 검사 체계 | 타입 기반 AI 에이전트 프레임워크 |
| LiteLLM | 여러 두뇌 연결 변환기 | 모델 API 통합 인터페이스 |


### 08. 거버넌스 — 경비실과 열쇠

| 기술 용어 | 집에서의 비유 | 실제 의미 |
|---|---|---|
| Authentication | 신분 확인 | 사용자 인증 |
| Authorization | 출입 가능 방 확인 | 접근 권한 검증 |
| RBAC | 직책별 열쇠 | 역할 기반 접근 통제 |
| ABAC | 시간·상황별 출입 허가 | 속성 기반 접근 통제 |
| RLS | 개별 물품 접근 제한 | 행 수준 데이터 보안 |
| Least Privilege | 필요한 열쇠만 지급 | 최소 권한 원칙 |
| Encryption | 잠긴 보관함 | 데이터 암호화 |
| Secret | 금고 비밀번호 | 민감 인증 정보 |
| API Key | 외부 설비 열쇠 | API 접근 인증 정보 |
| OAuth | 제한된 출입 허가 | 권한 위임 표준 |
| JWT | 서명 가능한 출입증 | 정보 전달 토큰 형식 |
| Audit Log | 출입 및 작업 기록부 | 행위 감사 기록 |
| Compliance | 건축법과 생활규칙 준수 | 법률·규정 준수 |
| Human-in-the-loop | 건물주 승인 후 작업 | 인간 개입 및 승인 체계 |
| Prompt Injection | 집사를 속여 금지 업무 지시 | 악성 지시를 통한 AI 조작 |
| Data Masking | 민감 문서 일부 가림 | 민감정보 제한 표시 |
| Kill Switch | 긴급 정지 스위치 | 위험 실행 긴급 중단 |
| Zero Trust | 집 안에서도 권한 확인 | 명시적 검증 기반 보안 원칙 |
| OPA | 출입 정책 판정 장치 | 정책 결정 엔진 |


### 09. 인프라 및 DevOps — 토지와 시설관리

| 기술 용어 | 집에서의 비유 | 실제 의미 |
|---|---|---|
| Infrastructure | 토지와 기반시설 | 시스템 실행 기반 |
| Cloud | 외부 임대 자원 | 원격 컴퓨팅 서비스 |
| Server | 실제 작업 시설 | 서비스 제공 컴퓨팅 자원 |
| Hosting | 운영 공간 임대 | 애플리케이션 실행 환경 제공 |
| Vercel | 화면 공간 임대사 | 웹 애플리케이션 배포 플랫폼 |
| Railway | 작업실 임대사 | 애플리케이션 실행 플랫폼 |
| Node.js | JavaScript 설비 작동 환경 | JavaScript 런타임 |
| Docker | 규격 이동식 작업실 | 컨테이너 구축 및 실행 기술 |
| Container | 격리 이동식 방 | 격리 애플리케이션 실행 환경 |
| VM | 가상 주택 | 가상 컴퓨터 |
| Git | 설계도 변경 이력 관리 | 분산 버전 관리 시스템 |
| GitHub | 공동 설계도 보관소 | 코드 호스팅 및 협업 플랫폼 |
| Branch | 별도 설계 수정본 | 독립 개발 이력 |
| Commit | 설계 변경 확정 기록 | 코드 변경 이력 단위 |
| Merge | 설계도 통합 | 개발 이력 병합 |
| Pull Request | 설계 변경 검토 요청 | 코드 변경 검토 절차 |
| CI | 변경 설계 자동 검수 | 지속적 통합 |
| CD | 검수 설계 자동 납품·시공 | 지속적 전달 또는 배포 |
| Deployment | 실제 집에 변경 적용 | 서비스 배포 |
| Rollback | 이전 구조 복구 | 이전 버전 복원 |
| Environment | 설계실·시험주택·실제 주택 | 개발·테스트·운영 환경 |
| Environment Variable | 환경별 설비 설정값 | 실행 환경 설정 정보 |
| Load Balancer | 작업실 요청 분배 | 트래픽 분산 |
| DNS | 주소록 | 도메인 이름 해석 체계 |
| HTTPS | 보호된 통신 배관 | 암호화된 HTTP 통신 |
| GitHub Actions | 자동 검수 시공 장치 | 저장소 기반 자동화 실행 서비스 |
| DevOps | 시공과 시설관리 협업 | 개발·운영 통합 방식 |
| SRE | 시설 신뢰성 관리자 | 서비스 신뢰성 엔지니어링 |


### 10. 품질 및 도메인 — 감리와 안전점검

| 기술 용어 | 집에서의 비유 | 실제 의미 |
|---|---|---|
| QA | 건축 품질 보증 | 품질 보증 활동 |
| QC | 시공 품질 검사 | 품질 검사 및 통제 |
| Unit Test | 콘센트 개별 검사 | 개별 코드 단위 검증 |
| Integration Test | 배선과 가전 연결 검사 | 구성 요소 연동 검증 |
| E2E Test | 입주 생활 전체 시험 | 전체 사용자 흐름 검증 |
| Regression Test | 증축 후 기존 방 검사 | 기존 기능 회귀 오류 검증 |
| Load Test | 다수 방문객 수용 시험 | 부하 성능 검증 |
| Stress Test | 극한 사용 시험 | 한계 상황 안정성 검증 |
| Bug | 시공 결함 | 소프트웨어 오류 |
| Debugging | 결함 추적 수리 | 오류 분석 및 수정 |
| Monitoring | 시설 상태 감시 | 시스템 상태 감시 |
| Logging | 시설 운영 기록 | 시스템 사건 기록 |
| Metrics | 전력량·수압 측정값 | 시스템 정량 지표 |
| Tracing | 문제 발생 경로 추적 | 요청 처리 경로 추적 |
| Observability | 집 내부 상태 종합 파악 | 내부 상태 관측 능력 |
| Latency | 스위치 작동 대기시간 | 처리 지연시간 |
| Throughput | 시간당 집안일 처리량 | 단위 시간당 처리량 |
| Bottleneck | 좁은 통로 | 성능 제한 병목 |
| Root Cause Analysis | 누수 근본 원인 조사 | 근본 원인 분석 |
| Process Mining | 생활 기록으로 동선 분석 | 이벤트 로그 기반 실제 업무 흐름 분석 |
| Digital Twin | 가상 시험 주택 | 실제 시스템을 데이터로 표현하는 모델 |
| Pytest | 자동 설비 검사 도구 | Python 테스트 프레임워크 |
| Playwright | 자동 입주자 시험 도구 | 브라우저 자동화 도구 |
| DeepEval | 집사 답변 평가 도구 | LLM 평가 프레임워크 |
| PM4Py | 동선 분석 도구 | Python 프로세스 마이닝 라이브러리 |
| OpenTelemetry | 공통 시설 센서 규격 | 관측 데이터 수집 표준 및 도구 |
| Grafana | 시설 관제판 | 지표 시각화 플랫폼 |
| Sentry | 결함 경보 장치 | 오류 및 성능 추적 플랫폼 |


### 11. 시스템 통합 — 외부 시설 연결

| 기술 용어 | 집에서의 비유 | 실제 의미 |
|---|---|---|
| Webhook | 외부 시설 자동 초인종 | 사건 발생 시 HTTP 알림 |
| Adapter | 규격 변환 플러그 | 인터페이스 변환 계층 |
| Connector | 전용 연결 배관 | 외부 시스템 연동 구성 요소 |
| API Gateway | 외부 요청 공동 현관 | API 라우팅 및 정책 적용 계층 |
| Message Broker | 우편 분류소 | 메시지 전달 중개 시스템 |
| Event | 집에서 발생한 사건 | 시스템이 인식하는 상태 변화 |
| SDK | 설비 전용 공구 세트 | 개발 지원 도구 모음 |


### 12. FinOps — 관리비

| 기술 용어 | 집에서의 비유 | 실제 의미 |
|---|---|---|
| Token Cost | 집사 언어 처리 요금 | 모델 토큰 사용 비용 |
| Budget Limit | 관리비 상한 | 비용 한도 정책 |
| Cost Allocation | 입주자별 관리비 배분 | 비용 귀속 및 배분 |
| Unit Economics | 가구별 수익과 원가 | 서비스 단위 경제성 |


### 13. SaaS — 여러 입주자

| 기술 용어 | 집에서의 비유 | 실제 의미 |
|---|---|---|
| Multi-tenancy | 독립 세대가 있는 임대주택 | 여러 고객 조직이 공유 서비스 이용 |
| SSO | 공통 출입증 | 단일 로그인 |
| SLA | 임대 서비스 보장 계약 | 서비스 수준 계약 |
| Onboarding | 입주 절차 | 신규 고객 초기 설정 |
| Subscription | 정기 임대료 | 구독형 서비스 계약 |


### 14. 문서 및 형상 — 건축물대장

| 기술 용어 | 집에서의 비유 | 실제 의미 |
|---|---|---|
| Docs-as-Code | 설계도도 코드처럼 관리 | 문서 버전 및 리뷰 관리 |
| Versioning | 설계도 판번호 | 변경 버전 관리 |
| Traceability | 공사 요구부터 검사까지 연결 | 요구사항·구현·검증 추적성 |
| Configuration | 설비 설정표 | 시스템 구성 설정 |
| Repository | 설계도 보관소 | 코드 및 이력 저장소 |
| Framework | 기본 건축 골조 | 개발 구조와 실행 흐름 제공 체계 |
| Library | 필요할 때 쓰는 공구 | 재사용 코드 모음 |
| Runtime | 설비 작동 환경 | 프로그램 실행 환경 |


### 15. AI 개발 에이전트 — 시공팀

| 기술 용어 | 집에서의 비유 | 실제 의미 |
|---|---|---|
| AGENTS.md | 공통 시공 지침서 | 개발 에이전트용 저장소 지침 |
| CLAUDE.md | Claude 시공팀 지침서 | Claude Code 프로젝트 지침 |
| Git Worktree | 별도 시공 작업장 | 한 저장소의 복수 작업 디렉터리 |
| Code Review | 독립 감리 | 코드 변경 검토 |


## C. 기술 간 관계 및 차이

| 비교 | 집에서의 관계 및 실제 차이 |
|---|---|
| API / MCP | 작업 창구와 집사-설비 공통 연결 규격. MCP는 API를 대체하지 않는다. |
| RAG / Ontology | 참고 책을 찾는 과정과 책의 개념 관계 규칙. |
| SQL / Vector DB | 정확한 장부 조건 검색과 의미 유사성 검색. |
| Agent / Workflow | 집사의 상황 판단과 정해진 집안일 절차·상태 관리. |
| Rule Engine / LLM | 명시적 규칙집과 유연한 언어 해석 능력. |
| n8n / Playwright | 설비 간 연결 자동화와 실제 화면 조작 자동화. |
| Docker / VM | 격리 작업실과 가상 컴퓨터. 컨테이너는 보통 호스트 커널을 공유한다. |
| Git / GitHub | 설계 이력 관리 기술과 협업 보관 플랫폼. |
| DevOps / SRE | 시공·운영 협업과 신뢰성 관리. |

연장근로 위험자 조회 흐름: 건물주 요청 → 거실 React → 총괄 집사 Orchestrator → 경비실 권한 확인 → 서재 RAG·Ontology → FastAPI 작업 창구 → PostgreSQL 창고 → Rule Engine 규칙 검증 → 전문 집사 대응안 → Dashboard 게시판. Audit Log는 전 과정에서 기록한다. 법령 적용 예외 및 데이터 부족은 인간 검토로 넘긴다.

## D. 작업 단위 및 기술 상세 설명 표준

작업 단위 12개 필드: ID, 명칭, 기술 정의, 집 비유, 도입 목적, 미도입 문제, AEON 적용 위치, 활용 사례, 선행 작업, 기술 및 대안, 완료 기준, 비개발자 검증 방법.

기술 항목 12개 필드: 분류, 집 위치, 기술 정의, 비개발자 설명, 도입 목적, 작동 원리, 관련 기술, 혼동 개념, AEON 사례, 미도입 가능 조건, 위험·한계, 검증 방법.

### 상세 예시: MCP

1. 분류: AI / Integration.
2. 집 위치: 집사와 설비의 공통 연결 규격.
3. 정의: Model Context Protocol, AI 앱과 외부 도구·리소스를 연결하는 프로토콜.
4. 비유: 집사가 설비마다 새로운 연결 규격을 배우지 않도록 공통 규격을 제공한다.
5. 목적: 도구 연결 표준화.
6. 원리: 클라이언트가 서버에 연결하여 도구·리소스를 확인하고 호출한다.
7. 관련: API, Tool Calling, MCP Client(연결 요청 측), MCP Server(기능 제공 측), Authentication.
8. 혼동: API 대체가 아니다. 서버 내부에서 API를 호출할 수 있다.
9. 사례: 외부 그룹웨어 문서 조회.
10. 미도입 조건: 직접 Tool Calling과 FastAPI로 충분할 때.
11. 위험: 권한, 신뢰성, 민감정보 유출, 악성 지시. 규격 자체가 보안을 보장하지 않는다.
12. 검증: 허용 도구 호출, 금지 요청 거부, 오류 및 호출 기록 확인.

### 상세 예시: BE-03 Rule Engine

백엔드 작업실의 전산 규칙집. 사전에 정의한 조건과 규칙을 실행한다. 연차 신청 시 근속기간·잔여 연차·규정 버전을 검증한다. 미도입 시 LLM의 비일관된 계산 위험이 있다. 선행: 데이터 정합성 및 업무 규칙 확정. Python 직접 구현, DMN 결정표, OPA 정책 판정은 목적에 따라 비교한다. OPA는 일반 급여 계산 엔진의 대체재가 아니다. 완료 기준: 동일 입력·규칙 버전에서 동일 결과. 검증: 정상·경계·예외 사례의 예상 결과와 실제 결과 비교.

## E. 추가 관리 영역 및 신규 WBS 제안

기존 89개 ID는 유지한다. 아래 신규 ID는 제안이며 중복 업무는 실사 후 주관·협업으로 재분류한다.

| ID | 작업 | 주요 기술 |
|---|---|---|
| INT-01 | 외부 ERP·MES·그룹웨어 연동 계약 | API Gateway, Adapter, Connector |
| INT-02 | 사건 전달 및 실패 복구 | Webhook, Message Broker, Retry |
| FIN-01 | 모델·서버 비용 계측 | Token Cost, Cost Allocation |
| FIN-02 | 비용 한도 및 고객별 원가 | Budget Limit, Unit Economics |
| SaaS-01 | 고객 조직 격리 및 인증 | Multi-tenancy, SSO, RLS |
| SaaS-02 | 입주·서비스 수준·구독 관리 | Onboarding, SLA, Subscription |
| DOC-01 | 문서와 코드 일치 검증 | Docs-as-Code, Traceability |
| DOC-02 | 설계 변경 및 구성 기록 | ADR, Versioning, Configuration |
| ADEV-01 | 에이전트 지침과 작업 격리 | AGENTS.md, CLAUDE.md, Git Worktree |
| ADEV-02 | 독립 검토 및 통합 승인 | Pull Request, Code Review |

## F. 기술 성숙도와 개발 완료 보고

M0 검토 전 → M1 개념·필요성 검토 → M2 PoC → M3 실제 적용 → M4 품질·안정성 검증 → M5 운영 표준화·지속 개선. 구현 상태와 성숙도는 별개다.

완료 보고 필수 항목: 작업 ID·명칭, 목적·문제, 변경 전후 구조, 기술 선정 이유, 수정·생성·삭제 파일, 다른 기능 영향, 보안·개인정보 영향, 실제 테스트 결과, 미해결 문제·기술 부채, 복구 방법, 비개발자 검증 절차, 후속 작업 의존성.

## G. 문서 체계와 확장 지시

Constitution(건물주 원칙), House(기술 세계관), Architecture(설계도), WBS(공사 분장표), Technical Dictionary(자재·공법 사전), Development Manual(시공), Governance(생활규칙), Quality Manual(감리), Operations(시설 유지보수), Roadmap(증축), ADR(설계 결정 이력). 장기적으로 분리하되 이번에는 통합 파일로 관리한다.

모든 신규 기술에 질문한다: 집의 어느 부분인가? 무엇을 하는가? 어떤 설비와 연결되는가? 없어도 작동하는가? 기존 설비보다 무엇이 좋아지는가? 기술의 비유와 실제 차이는 무엇인가?

개발 에이전트는 기존 구현 실사 후 각 WBS에 관련 사전 항목, 선행 조건, 검증 증거를 연결한다. 새 기술 도입이나 원문 변경은 승인 후 진행한다. 이 문서는 구현 완료 보고가 아니다.

## H. 기존 v1.0 원문 보존

아래는 기존 파일 전체를 변경 없이 수록한다. 기존 89개 작업과 도식, 지시문을 보존한다.


# AEON 개발 관리 체계 v1.0

> 목적: AI ERP에서 Agentic HR OS로 발전하기 위한 개발 영역, 작업 단위, 책임 및 검증 체계 정의.
> 상태: 설계 초안. 기존 저장소 실사 전이며 기술 후보는 확정 도입 대상이 아니다.

## 1. 전체 아키텍처

```mermaid
flowchart TD
 A[Frontend: React/Vite] --> B[AI Orchestrator]
 B --> C[전문 업무 Agent]
 C --> D[Governance / Rule Engine]
 A --> D
 D --> E[Backend: FastAPI / Workflow]
 E --> F[PostgreSQL / Supabase]
 E --> G[Knowledge Layer / RAG / Ontology]
 H[Event Scheduler] --> D
 I[DevOps / QA / Observability] -. 전 영역 관리 .-> E
```

기존 설명 기준: React/Vite 63개 화면, FastAPI 37개 업무 영역, Gemini 게이트웨이, PostgreSQL 65개 테이블로 설명된 구조, Vercel·Railway·Supabase 및 GitHub Actions. 실제 수량과 현재 DB 접근 상태는 실사에서 재확인한다. 거버넌스는 특정 계층에만 존재하는 것이 아니라 전 영역을 관통한다.

## 2. 개발 영역 및 작업 분해 구조(WBS)

### 01. 제품 기획 관리 (Product Management)
담당: Product Owner / Product Manager. 무엇을 왜 개발하는지 결정한다.

| ID | 작업 단위 |
|---|---|
| PM-01 | 제품 철학 및 헌법 관리 |
| PM-02 | 기능 요구사항 정의 |
| PM-03 | 사용자 업무 시나리오 설계 |
| PM-04 | 개발 우선순위 관리 |
| PM-05 | 기능별 ROI 및 업무 절감 효과 |
| PM-06 | 버전별 개발 로드맵 관리 |

산출물: 기획 보고서, 기능 명세서, 백로그, 로드맵.

### 02. 아키텍처 관리 (Architecture Engineering)
담당: Software Architect / Solution Architect. 전체 설계 및 기술 표준을 관리한다.

| ID | 작업 단위 |
|---|---|
| ARC-01 | 전체 시스템 아키텍처 관리 |
| ARC-02 | 서비스 간 의존성 관리 |
| ARC-03 | API 통신 표준 정의 |
| ARC-04 | 이벤트 기반 아키텍처 설계 |
| ARC-05 | 모듈 분리 및 확장성 관리 |
| ARC-06 | 기술 스택 도입·폐기 기준 |
| ARC-07 | 장애 발생 시 서비스 격리 설계 |

기술: REST API, Event-driven Architecture, Modular Architecture, ADR.

### 03. 프론트엔드 개발 (Frontend Engineering)
담당: Frontend Developer / UX Engineer.

| ID | 작업 단위 |
|---|---|
| FE-01 | 기존 화면 구조 관리 |
| FE-02 | 공통 UI 컴포넌트 관리 |
| FE-03 | AI 통합 명령 인터페이스 |
| FE-04 | AI 업무 수행 현황 시각화 |
| FE-05 | AI 판단 근거 및 출처 표시 |
| FE-06 | AI 실행 승인·거절 화면 |
| FE-07 | 경영 시뮬레이션 대시보드 |
| FE-08 | 업무 병목 및 개선점 시각화 |

기술: React, Vite, TypeScript, AG-UI(검토). 사람이 메뉴를 탐색하는 화면에서 AI가 준비한 업무를 사람이 검토하는 화면으로 발전한다.

### 04. 백엔드 개발 (Backend Engineering)
담당: Backend Developer.

| ID | 작업 단위 |
|---|---|
| BE-01 | 기존 FastAPI 업무 로직 관리 |
| BE-02 | API 표준화 및 버전 관리 |
| BE-03 | Rule Engine 구현 |
| BE-04 | Workflow Engine 구현 |
| BE-05 | 이벤트 발생 및 처리 시스템 |
| BE-06 | 외부 시스템 연동 |
| BE-07 | 작업 실패 시 재시도·복구 |
| BE-08 | 중복 실행 방지 및 트랜잭션 |
| BE-09 | 경영 시뮬레이션 연산 |

기술: FastAPI, Python, Temporal, n8n, DMN. **AI는 DB를 직접 수정하지 않고 권한과 규칙이 검증된 업무 API를 호출한다.**

### 05. 데이터 관리 (Data Engineering)
담당: Data Engineer / DBA.

| ID | 작업 단위 |
|---|---|
| DE-01 | 기존 PostgreSQL 테이블 관리 |
| DE-02 | 데이터 모델 및 스키마 설계 |
| DE-03 | 데이터 정합성 검증 |
| DE-04 | 마스터 데이터 관리(MDM) |
| DE-05 | 외부 데이터 수집·변환(ETL) |
| DE-06 | 데이터 변경 이력 관리 |
| DE-07 | 데이터 백업 및 복구 |
| DE-08 | 업무 이벤트 로그 저장 |
| DE-09 | 데이터 품질 자동 점검 |

기술: PostgreSQL, Supabase, SQL, pgvector, dbt(검토).

### 06. 지식 엔지니어링 (Knowledge Engineering)
담당: Knowledge Engineer / Ontology Engineer. 정보의 의미와 관계를 관리한다.

| ID | 작업 단위 |
|---|---|
| KE-01 | 기업 표준 용어 사전 구축 |
| KE-02 | 기업 온톨로지 설계 |
| KE-03 | 조직·직무·인력 관계 정의 |
| KE-04 | 노동법 및 사규 지식 구축 |
| KE-05 | 문서 임베딩 및 검색 |
| KE-06 | RAG 검색 시스템 구축 |
| KE-07 | 지식 간 충돌 및 최신성 관리 |
| KE-08 | AI 답변 근거 추적 |

기술: RDF, OWL, Neo4j, pgvector, Knowledge Graph.

```mermaid
graph LR
 직원 -->|소속| 부서
 직원 -->|수행| 직무
 직원 -->|체결| 근로계약
 직원 -->|보유| 역량
 직원 -->|기록| 근태
 직원 -->|수령| 급여
```

### 07. AI 및 에이전트 개발 (AI Engineering)
담당: AI Engineer / Agent Engineer / LLMOps Engineer.

| ID | 작업 단위 |
|---|---|
| AI-01 | Gemini 및 다중 LLM 게이트웨이 |
| AI-02 | AI Orchestrator 구축 |
| AI-03 | 업무별 전문 에이전트 개발 |
| AI-04 | AI Tool Calling 표준화 |
| AI-05 | MCP 서버 및 클라이언트 연동 |
| AI-06 | AI 업무 계획 수립 기능 |
| AI-07 | 에이전트 간 협업 |
| AI-08 | AI 컨텍스트 및 메모리 관리 |
| AI-09 | AI 답변 정확도 평가 |
| AI-10 | 토큰 비용·응답 속도 관리 |
| AI-11 | 모델 장애 시 대체 모델 전환 |

기술: Gemini, LangGraph, PydanticAI, MCP, LiteLLM(검토). 모델 교체에도 업무 능력이 유지되도록 설계한다.

### 08. 거버넌스 관리 (Governance Engineering)
담당: Security Engineer / AI Governance Engineer / Compliance Officer.

| ID | 작업 단위 |
|---|---|
| GOV-01 | 사용자별 역할 및 권한 관리 |
| GOV-02 | AI 에이전트별 실행 권한 |
| GOV-03 | 개인정보 접근 제한 |
| GOV-04 | 위험도별 승인 체계 |
| GOV-05 | AI 판단 및 실행 감사 로그 |
| GOV-06 | 법령·사규 위반 방지 |
| GOV-07 | 프롬프트 인젝션 방어 |
| GOV-08 | 개인정보 마스킹 |
| GOV-09 | AI 긴급 실행 중단 기능 |
| GOV-10 | 데이터 보존 및 파기 정책 |
| GOV-11 | 고객사별 데이터 격리 |

기술: RBAC, ABAC, RLS, Open Policy Agent, Audit Log, Human-in-the-loop.

| 권한 등급(자체 정책 초안) | 범위 |
|---|---|
| L0 | 조회 및 검색 |
| L1 | 보고서·개선안 제안 |
| L2 | 승인 후 인사발령 등록·계약서 발송 등 실행 |
| L3 | 사전 승인된 저위험 반복 업무의 제한적 자율 실행 |
| L4 | 해고·징계·급여 지급 등 고위험 업무: 인간 최종 결정 필수 |

L4는 더 높은 자율권이 아니라 별도 고위험 통제 분류이며 공식 산업 표준이 아니다.

### 09. 인프라 및 운영 관리 (DevOps / SRE)
담당: DevOps Engineer / Site Reliability Engineer.

| ID | 작업 단위 |
|---|---|
| OPS-01 | GitHub 저장소 및 브랜치 관리 |
| OPS-02 | CI/CD 자동 배포 |
| OPS-03 | 개발·테스트·운영 환경 분리 |
| OPS-04 | Vercel·Railway·Supabase 관리 |
| OPS-05 | 서비스 장애 감지 |
| OPS-06 | 서버 비용 및 자원 관리 |
| OPS-07 | 배포 실패 시 롤백 |
| OPS-08 | 비밀키 및 환경변수 관리 |
| OPS-09 | 재해 복구 계획 |
| OPS-10 | 시스템 통합 모니터링 |

기술: GitHub Actions, Docker, OpenTelemetry, Grafana, Sentry.

### 10. 품질 및 업무 도메인 관리 (Quality & Domain Engineering)
담당: QA Engineer / Business Analyst / Domain Expert.

| ID | 작업 단위 |
|---|---|
| QA-01 | 단위 테스트 |
| QA-02 | API 통합 테스트 |
| QA-03 | 사용자 시나리오 테스트 |
| QA-04 | AI 환각 및 오답 테스트 |
| QA-05 | 급여·연차·근로시간 계산 검증 |
| QA-06 | 법률 개정에 따른 회귀 테스트 |
| QA-07 | 데이터 변경 전후 비교 |
| QA-08 | Process Mining |
| QA-09 | 업무 자동화 효과 측정 |
| QA-10 | Digital Twin 시나리오 검증 |

기술: Pytest, Playwright, DeepEval, PM4Py. 제조 품질관리의 측정 신뢰성, 표준화, 재발 방지 원칙을 AI 판단 품질에도 적용한다.

## 3. 신규 기술별 책임 배정

| 기술 | 주관 | 협업 |
|---|---|---|
| Rule Engine | 백엔드 | 거버넌스·도메인 |
| AI Orchestrator | AI | 아키텍처·백엔드 |
| Ontology | 지식 | 데이터·도메인 |
| RAG | 지식 | AI·데이터 |
| MCP | AI | 백엔드·거버넌스 |
| Event-driven | 아키텍처 | 백엔드·인프라 |
| Workflow Engine | 백엔드 | AI·거버넌스 |
| Process Mining | 품질·도메인 | 데이터·AI |
| Digital Twin | 도메인·백엔드 | 데이터·AI·프론트엔드 |
| Human-in-the-loop | 거버넌스 | 프론트엔드·AI |
| Audit Log | 거버넌스 | 데이터·백엔드 |
| LLMOps | AI | 인프라·품질 |

## 4. 통합 개발 사례: 연장근로 위반 사전 예방

1. 제품 기획: 법정 근로시간 위반 사전 예방 목표 정의.
2. 도메인: 근로시간 산정 기준, 예외 및 적용 대상 정의.
3. 데이터: 출퇴근·근태·근무제 데이터 확보.
4. 지식: 노동법·판례·사내 근무규정 연결.
5. 백엔드: 근로시간 계산 및 위반 여부 검증.
6. AI: 위험 원인 분석 및 대안 제시.
7. 거버넌스: 관리자 권한 확인 및 근무 변경 승인.
8. 프론트엔드: 위험 직원과 예상 위반시간 표시.
9. 품질: 예외 근무제 및 계산 정확성 테스트.
10. 인프라: 정기 실행 및 장애 알림.

## 5. Claude Code와 Codex 역할 분배

- 사용자(CEO / Product Owner): 제품 철학, 업무 정의, 최종 의사결정.
- Chief Architect: 통합 설계, 작업 분배, 기술 표준 관리.
- Claude Code: 프론트엔드, 백엔드, AI 에이전트, 업무 기능 구현 주관.
- Codex: 아키텍처 검토, 데이터 구조, 보안·거버넌스, 테스트 및 독립 코드 리뷰 주관.
- GitHub: 공통 코드, 명세서, 이슈, 테스트 및 변경 이력 관리.

역할은 도구의 고정 능력 차이가 아닌 충돌 방지 및 교차 검증을 위한 제안이다. 작업별 교체 가능하며 동일 파일 동시 수정은 피하고 별도 브랜치에서 검증한다.

## 6. 개발 관리 문서 체계

```text
AEON/docs/
  00_constitution/    # 헌법 및 개발 원칙
  01_product/         # 제품 기획 및 요구사항
  02_architecture/    # 시스템 설계 및 기술 표준
  03_frontend/        # UI/UX 및 화면 명세
  04_backend/         # API 및 업무 로직
  05_data/            # DB 및 데이터 관리
  06_knowledge/       # 온톨로지 및 기업 지식
  07_ai_agents/       # AI 및 에이전트
  08_governance/      # 보안·권한·승인 정책
  09_devops/          # 인프라 및 배포
  10_quality_domain/  # 테스트 및 업무 기준
  11_backlog/         # 전체 작업 목록 및 현황
  12_changelog/       # 버전별 변경 이력
```

## 7. 개발 로드맵

- [ ] Phase 0. 기존 시스템 실사: 소스코드·DB·API·기능 전수조사.
- [ ] Phase 1. 기반 안정화: 데이터 정합성·보안·권한·테스트.
- [ ] Phase 2. 업무 지능화: Rule Engine·RAG·Ontology.
- [ ] Phase 3. 업무 자율화: AI Orchestrator·Workflow·Event-driven.
- [ ] Phase 4. 기업 최적화: Process Mining·업무 개선 자동 제안.
- [ ] Phase 5. 경영 의사결정: Digital Twin·경영 시뮬레이션.

## 8. 사용자 역할

| 역할 | 책임 |
|---|---|
| Product Owner | 무엇을 만들 것인가 |
| Domain Architect | 기업 업무를 어떻게 정의할 것인가 |
| AI Solution Architect | 기술과 AI를 어떻게 결합할 것인가 |
| Governance Designer | AI에게 어디까지 권한을 부여할 것인가 |

## 9. 개발 에이전트 착수 지시문

Claude Code 또는 Codex는 다음 순서로 수행한다.

1. 기존 저장소 및 관련 문서를 읽고 현재 아키텍처를 파악한다. 이 단계에서는 코드를 변경하지 않는다.
2. 위 89개 WBS 항목을 구현 완료 / 부분 구현 / 미구현 / 개선 필요 / 도입 불필요로 분류한다. 접근 불가 또는 근거 부족은 별도로 미확인 처리한다.
3. 각 항목에 근거 파일 경로, 함수 또는 테이블, 테스트 결과, 의존성, 위험도, 예상 작업량, 담당 영역을 기록한다.
4. 기존 구현과 신규 제안의 충돌·중복을 별도 보고한다. 기존 기능을 임의 삭제하거나 대체하지 않는다.
5. 기술 후보별 필요성, 기존 스택 활용 가능성, 도입 비용을 비교한다. 신규 기술 도입은 사용자 승인 후 진행한다.
6. Phase 0 실사 보고서와 우선순위 백로그를 제출하고 승인을 기다린다. 승인 후 작업별 브랜치, 테스트, 리뷰, 롤백 계획을 마련한다.

## 10. 변경 및 검증 기록

- v1.0: 직전 대화의 개발 관리 체계를 Markdown으로 문서화.
- 작업 수 정정: 직전 답변의 87개 표기는 집계 오류이며 실제 WBS는 89개(6+7+8+9+9+8+11+11+10+10)이다.
- 실제 코드, DB, API, 운영 환경은 이번 문서 작성에서 검증하지 않았다.
- Mermaid 도식과 기술 후보, 역할 배정은 설계 제안이며 구현 완료를 의미하지 않는다.
- 개발 에이전트 착수 지시문은 실사 및 중복 개발 방지를 위해 추가한 실행 지침이다.
