# 모델별 GPU 조회의 인덱스 평가

2026-12-01 노트북의 `aidc_workload_matcher_test`에서 제품 코드가 사용하는 **재고 조회(Q1)**와 **점유 GPU 조회(Q2)**를 비교했다. 개발 DB에는 읽기 전용 감사만 수행했고, 성능 측정 전후 두 DB의 데이터·스키마·인덱스·트리거 지문은 같았다.

## 측정 목적과 조건

GPU 수량을 모델별로 조회하는 SQL은 인덱스를 사용하지만, 작은 데이터에서도 실제로 더 빠른지 확인하고자 했다. 각 쿼리에서 기본 SQL, `FORCE INDEX (idx_gpus_model_status)`, `IGNORE INDEX (idx_gpus_model_status)` 세 방식을 비교했다. Q1은 모델별 재고, Q2는 미반환 또는 ACTIVE 할당에 연결된 GPU를 읽는다.

- 환경: Windows 11, Python 3.14.6, MySQL 8.0.46(InnoDB), GPU seed 10개(H100 6행·A100 4행).
- 각 조합의 **20회 워밍업 후 500회 측정**, 모델 2종 × 쿼리 2종 × 방식 3종 = 12조합, 총 6,000회. 측정 순서를 섞었다.
- 시간: Python Connector에서 `execute` 시작부터 `fetchall` 완료까지. DB 연결 설정·연결 시간 제외.
- `EXPLAIN ANALYZE`: 조합별 10회 실행한 루트 반복자 시간의 중앙값. 클라이언트 시간과 측정 범위가 다르다.
- 결과 동등성: 각 방식이 같은 모델에서 반환 행·중복·정렬 순서를 동일하게 내는지 확인했다.

## 사용한 SQL

Q1 — 모델별 개별 GPU와 서버 조회:

```sql
SELECT g.gpu_id, g.asset_tag, g.gpu_model_id, g.hardware_status,
       s.server_id, s.server_name, s.operational_status
FROM gpus g
JOIN servers s ON s.server_id = g.server_id
WHERE g.gpu_model_id = %s
ORDER BY s.server_id, g.gpu_id;
```

Q2 — 배정 이력에서 점유 GPU ID 조회:

```sql
SELECT ag.gpu_id
FROM allocation_gpus ag
JOIN allocations a ON a.allocation_id = ag.allocation_id
JOIN gpus g ON g.gpu_id = ag.gpu_id
WHERE g.gpu_model_id = %s
  AND (ag.released_at IS NULL OR a.status = 'ACTIVE')
ORDER BY ag.gpu_id;
```

`FORCE INDEX`와 `IGNORE INDEX`는 `gpus g`에만 적용했다. Q1·Q2의 반환값은 동일했다. Q1은 H100 6행·A100 4행, Q2는 모두 0행이었다.

## 반복 측정 결과

단위는 밀리초(ms). 클라이언트 중앙값, p95와 `EXPLAIN ANALYZE` 루트 시간 중앙값을 구분했다.

| 쿼리 | 모델 | 방식 | 클라이언트 중앙값 | p95 | ANALYZE 중앙값 |
| --- | --- | --- | ---: | ---: | ---: |
| Q1 | H100 | 기본 | 0.71560 | 1.02330 | 0.07355 |
| Q1 | H100 | FORCE | 0.72150 | 0.98810 | 0.07475 |
| Q1 | H100 | IGNORE | 0.69705 | 0.97230 | 0.06305 |
| Q1 | A100 | 기본 | 0.68240 | 0.98120 | 0.05675 |
| Q1 | A100 | FORCE | 0.67625 | 0.98190 | 0.06020 |
| Q1 | A100 | IGNORE | 0.66170 | 0.92000 | 0.05745 |
| Q2 | H100 | 기본 | 0.47760 | 0.70300 | 0.01165 |
| Q2 | H100 | FORCE | 0.48320 | 0.74480 | 0.01300 |
| Q2 | H100 | IGNORE | 0.46820 | 0.71050 | 0.01255 |
| Q2 | A100 | 기본 | 0.47880 | 0.76360 | 0.01090 |
| Q2 | A100 | FORCE | 0.48645 | 0.73980 | 0.01165 |
| Q2 | A100 | IGNORE | 0.46510 | 0.68500 | 0.01140 |

## 해석과 미측정 범위

Q1 기본·FORCE 계획에서는 `idx_gpus_model_status`를 `ref` 접근에 사용해 H100 6행·A100 4행을 읽고 서버는 PK로 조회했다. 인덱스를 제외하면 GPU 10행을 전체 스캔했다. 어느 방식이든 정렬이 필요했다.

인덱스로 **읽는 행 수는 줄었지만 시간은 개선되지 않았다.** 기본 방식의 클라이언트 중앙값은 H100 0.71560ms, A100 0.68240ms였고 인덱스 제외 방식은 0.69705ms, 0.66170ms였다. 전체 GPU가 10개에 불과해 인덱스를 통한 접근이 유리하다고 할 만큼 차이가 나지 않았다고 해석했다. Connector·JOIN·정렬의 비용을 각각 분리 측정하지 않았으므로 원인을 단정할 수 없다.

Q2는 `allocation_gpus`가 비어 있어 실행 계획에서 후속 조인이 `never executed`였다. 따라서 **점유 이력이 많은 경우의 SQL 비용은 이번 자료로 판단할 수 없다.** GPU 수천 개, 이력 누적, 동시 잠금 경합도 측정하지 않았다. 수치가 나쁘게 보인다는 이유로 기존 인덱스를 임의 제거하지 않았으며, 대규모 데이터와 다른 조건에서 별도 평가가 필요하다.

평가의 의미는 속도 향상 주장이 아니라, **실제로 사용한 쿼리의 실행 계획과 소규모 조회 시간을 확인했다는 점**에 있다. [실제 배정·반환 시연](m0b-validation.md)은 별개 검증이다.
