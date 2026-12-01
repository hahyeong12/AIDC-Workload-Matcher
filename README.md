# AIDC Workload Matcher

**데이터베이스 텀프로젝트 · MySQL 8 / Python / Flask**

AI 데이터센터(AIDC)에서 고객의 GPU 작업 요청을 받는다고 가정했습니다. 같은 GPU 모델이 다섯 개 있어도 서버마다 3개와 2개로 나뉘어 있다면, ‘같은 서버에서 네 개’라는 조건은 충족할 수 없습니다. 이때 단순히 거절하기보다 **분산 배치나 수량 축소를 제안하고, 고객이 동의한 조건으로만 배정**하는 서비스를 만들었습니다.

이 프로젝트에서 중심에 둔 것은 화면의 크기나 실제 GPU 학습이 아니라 **처음 요청, 고객의 선택, 실제 배정과 반환을 데이터베이스에 모순 없이 남기는 방법**입니다.

## 동작 흐름

```mermaid
flowchart TD
  A[고객의 GPU 요청] --> B[모델·서버·장비 상태 조회]
  B --> C{원본 조건 충족?}
  C -->|예| G[배정 직전 잠금·재검사]
  C -->|아니요| D[분산·수량 축소 대안 제시]
  D --> E{고객 수락?}
  E -->|예| G
  E -->|아니요| F[거절 이력 보존]
  G -->|충분| H[배정 COMMIT]
  G -->|부족| I[전체 ROLLBACK]
  H --> J[완료·실패·GPU 반환 이력]
```

- **원본 보존:** 처음 제출한 문장과 GPU 요구조건은 UPDATE·DELETE 금지 트리거로 보호합니다.
- **고객 동의:** 대안 생성·수락 단계에서는 GPU를 예약하지 않습니다. 수락은 실행 보장이 아닙니다.
- **트랜잭션:** 실제 배정 때 서버와 개별 GPU를 다시 확인하고, 부족하면 부분 할당 없이 취소합니다.
- **이력:** 같은 GPU를 반환 후 재사용하더라도 이전 배정과 적용 조건을 조회할 수 있습니다.

## 데이터베이스 구조

현재 구현된 스키마는 **11개 테이블**, 원본 보호 트리거 **4개**입니다. 정확한 컬럼 타입, PK/FK와 제약은 [ERD 및 스키마 설명](database/erd.md)에 있습니다.

| 분류 | 테이블 | 따로 관리하는 이유 |
| --- | --- | --- |
| 장비 | `gpu_models`, `servers`, `gpus` | 모델별 수량이 아니라 서버에 설치된 개별 GPU와 장비 상태를 판단하기 위해 |
| 요청·협의 | `customers`, `job_requests`, `job_requirements`, `job_proposals`, `proposal_responses` | 원본 요청을 바꾸지 않고 제안과 고객의 답변을 보존하기 위해 |
| 배정·반환 | `allocations`, `allocation_gpus`, `allocation_bases` | 실제 사용한 GPU와 배정 근거, 반환 시각을 남기기 위해 |

핵심 선택은 `allocation_gpus`에 현재 사용 중이라는 단순 플래그를 덮어쓰지 않고 `released_at`과 과거 행을 남기는 것입니다. 생성 컬럼과 `UNIQUE` 제약을 함께 사용해 미반환 GPU의 중복 점유를 막습니다. 일부 동의·배정 의미 검사는 DB 제약이 아니라 Python Service가 책임집니다.

## 실제 MySQL 시연 결과

2026-12-01 노트북의 **시연 전용 DB**에서 제품 Service를 호출해 신규 Job 두 건의 등록부터 반환까지 한 번 실행했습니다. **COMMIT 8회, 예상된 거부와 ROLLBACK 2회**였고 성공 단계마다 별도 연결에서 결과를 다시 확인했습니다.

| 순서 | 확인 내용 | 가용 H100 |
| --- | --- | --- |
| A 등록과 대안 수락 | 동일 서버 4개는 불가. 분산 4개 수락 후에도 GPU 점유 없음 | 5개 |
| B 배정 | 다른 Job이 같은 서버의 GPU 2개를 먼저 사용 | 3개 |
| A 배정 재시도 | 수락했더라도 자원이 부족해 전체 ROLLBACK, 부분 배정 없음 | 3개 |
| B 실패·반환 | B의 배정은 `FAILED`, GPU는 반환 | 5개 |
| A 배정·완료 | 수락한 분산 조건으로 4개 배정 후 `COMPLETED`·반환 | 5개 |

최종적으로 활성 배정·미반환 GPU는 0행, 신규 이력은 **7개 테이블의 17행**으로 남았습니다. 개발·자동 테스트 DB의 데이터와 정의는 바뀌지 않았습니다. 상세 ID·근거·검증 한계는 [M0-B 실제 검증 기록](docs/m0b-validation.md)에 정리했습니다.

## 테스트와 성능 평가

- F1 수정 후 전체 pytest 618개 중 **첫 실행 617개 통과**. 한 건은 테스트 증거 파일의 상대경로 문제로 실패했으며, 그 테스트만 기본 경로로 재실행해 통과했습니다. MySQL 테스트는 226개 중 첫 실행 225개 통과, 신규 회귀 9개는 모두 통과했습니다.
- 재고·점유 조회의 인덱스 기본·강제·제외 방식을 **총 6,000회** 측정했습니다. GPU 10개 환경에서는 인덱스로 읽는 행 수가 줄어도 조회 시간의 개선은 관찰되지 않았습니다. [SQL 성능 평가](docs/query-performance-20261201.md)
- 이는 작은 예시 데이터에 대한 서비스·SQL 검증입니다. 실제 GPU 연산, 대규모 처리량, 브라우저의 영구 쓰기 경로를 검증한 결과는 아닙니다.

## 실행 환경과 주의사항

Windows 11 · Python 3.14.6 · MySQL 8.0.46 · Flask 3.1.3 · pytest 9.2.0에서 검증했습니다.

기기별 독립 Python 가상환경과 설정 파일을 준비합니다. **`.env`를 Git에 올리지 않습니다.** 개발 DB는 v0.2-2(8개 테이블), 테스트 DB는 v0.3-2(11개 테이블)이며, 마이그레이션은 각 DB의 현재 상태를 확인한 뒤 별도 승인 절차로 적용해야 합니다.

```powershell
# 저장소 루트, 노트북 예시. 데스크톱은 마지막 이름을 -desktop으로 변경
$projectPython = "$env:LOCALAPPDATA\venvs\AIDC-Workload-Matcher-laptop\Scripts\python.exe"
& $projectPython -B -m pip check
& $projectPython -B -m pytest -q -m "not mysql" -p no:cacheprovider

# 읽기 전용 웹 조회. 쓰기는 기본 비활성화
$env:WEB_ENABLE_WRITES = '0'
& $projectPython -B -m app.web
```

MySQL 통합 테스트와 마이그레이션, 실제 등록·배정 명령은 DB에 쓰거나 COMMIT할 수 있습니다. **전용 테스트 DB와 실행 대상·권한을 먼저 확인하세요.** 백업 파일의 해시는 확인했지만 노트북 시연 백업의 *실제 복원*은 아직 검증하지 못했습니다.

## 문서 안내

| 문서 | 내용 |
| --- | --- |
| [요구사항](docs/requirements.md) | 기능별 허용·거부 규칙 |
| [아키텍처](docs/architecture.md) | Flask·Service·Repository·MySQL 경계와 잠금 순서 |
| [설계 결정](docs/decisions.md) | 동의 무예약 정책, 원본 보존과 변경 제한 |
| [ERD](database/erd.md) | 테이블별 컬럼 타입과 관계·제약 |
| [M0-B 검증 기록](docs/m0b-validation.md) | 실제 8 COMMIT / 2 ROLLBACK과 이력 |
| [조회 성능 평가](docs/query-performance-20261201.md) | SQL·EXPLAIN·반복 측정과 한계 |
| [기기별 시작 루틴](docs/ENVIRONMENT_HANDOFF.md) | 노트북·데스크톱 Git/Python/MySQL 상태 비교 |
| [마스터 플랜](docs/PROJECT_MASTER_PLAN.md) | 구현 완료 범위와 미승인 확장안 |

GPU 한 종류의 수량·배치 조건만 다루며 CPU/RAM, 실제 AI 학습, 고객 인증, 과금과 예약은 현재 기능이 아닙니다. 보고서와 프로젝트는 **DB 구조를 선택한 이유와 그 구조가 실제로 지킨 조건**을 중심으로 설명합니다.
