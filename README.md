# CoolingVerse Backend

> 1기 신도시 5개 도시의 **아파트 주차장 개방 효과를 100m 격자 단위로 사전 검증**하는 B2G 정책 시뮬레이터의 백엔드.
> 참여율을 조절하면 유휴 주차면·탄소 저감·위험지수 변화가 즉시 재계산됩니다.
> 한국오라클 일경험 프로젝트B · 2026.06–08 · 5개 도시 구축·배포 완료 (프로그램 종료로 2026.08 말 운영 종료 — 화면은 아래 캡처·데모 영상 참조)

![dashboard](docs/images/dashboard.jpg)
<sub>성남 분당 · 19시 · 참여율 45% 실행 — 유휴 공급 21,285면 · 탄소 5,385.9kg/일 · 위험지수 57.1 → 56.7</sub>

## 한눈에 보기

| 항목 | 내용 |
|---|---|
| 문제 | 1기 신도시 분당구의 연간 주정차 단속이 등록 차량 대수와 1:1. 공영주차장 신설은 1면당 1억 원+ 인 반면 아파트 주차장은 낮 시간 약 30%가 유휴 |
| 해법 | 공공데이터(단속·아파트·대기질·통근 통계)를 100m 격자로 통합 → 시간대별 위험지수(0~100) → 참여율 What-If 시뮬레이션 |
| 규모 | 5개 도시(분당·부천·산본·일산·평촌) · 활성 격자 5,212개 × 24시간 · 정제 단속 원본 45만+ 건 |
| 스택 | Spring Boot 4.1 · Java 17 · Spring Data JPA · Oracle Autonomous Database · OCI Compute · Nginx · GitHub Actions · Flyway |
| 팀 | 데이터 분석 1 · 프론트엔드 1 · **백엔드/운영 1 (선경원, 이 저장소 관리자)** |
| 상태 | 2026.08.19 성과공유회 발표 완료, 8월 말 OCI 자원 해제로 서비스 종료. 데이터·적재 스크립트·배포 파이프라인은 보존되어 재적재 시 복구 가능 |

## 아키텍처

![architecture](docs/images/architecture.jpg)

```
Python 파이프라인 ──▶ Oracle ADB ──▶ Spring Boot 엔진 ──▶ Vue 3 대시보드
(지오코딩·격자·위험지수)  (활성 버전 관리)   (캐시·What-If·API)     (네이버 지도·M-커브)
                         └────────── OCI Compute · Nginx · HTTPS · GitHub Actions CI/CD ──────────┘
```

**설계 포인트**
- **데이터 버전 관리를 DB 구조로** — 모든 데이터 테이블에 `region_code` + `pipeline_run_id`, 서비스는 `active_dataset_versions`에 등록된 실행분만 조회. 재적재·재보정이 버전 전환으로 끝나고, 지역 추가에 코드 변경이 없다.
- **계산은 미리, 요청은 가볍게** — 격자 위험지수는 파이프라인에서 산출·적재하고 서버 기동 시 `GridRiskCache`(지역→연월→시간대)로 메모리 적재. 요청은 캐시 조회 + 참여율 감소폭 계산만.
- **조용한 폴백 금지** — 미등록 지역·미적재 월은 기본값 대신 400. (분당 값으로 폴백하던 버그를 #30·#31에서 제거)
- **배포 전에 스키마부터** — GitHub Actions에서 테스트 → Flyway 마이그레이션 validate → 빌드 → 배포. 스키마·코드 불일치를 CI에서 차단.

## 핵심 로직

```java
// SimulationService.core() — 요약
int    added   = idleUnopened * participationRate / 100;          // 추가 공급 = 미개방 유휴면 × 참여율
int    total   = idleOpened + added;                               // 기개방 유휴면 + 추가 공급
double co2Kg   = added * 0.306 * (hours / 10.0);                   // 배회 1.5km + 공회전 4분 환산 계수
double delta   = interpolate(participationRate, REGION_ANCHOR_DELTA.get(region)); // 지역별 앵커 선형 보간
double riskAfter = riskBaseline - delta;
```

| 지역 | 100% 개방 시 위험지수 감소폭 |
|---|---|
| 일산 1.80 · 평촌 1.56 · 분당 0.91 · 산본 0.52 · 부천 0.38 | 공급 부족 지표 고정 스케일 재계산으로 도출 (`docs/analysis/derive_region_anchors.py`) |

## 담당 기여 (선경원)

- **시뮬레이션 엔진·API**: What-If 계산, 지역별 앵커, 격자 위험 캐시, 시나리오 CRUD, Bearer 토큰 인증 — JUnit 36건
- **ADB 적재·스키마 운영**: 5개 도시 데이터 검증·적재, 지역별 ID 대역 설계(PK 충돌 차단), 중복·형식 오류 정제
- **산본 지역 파이프라인 직접 수행**: 원천 데이터 수집 → 5단계 지오코딩·경계 검증 → cKDTree 격자 매핑 → 위험지수 산출 → 분석팀 결과 대조
- **인프라·CI/CD**: OCI Compute·Nginx·HTTPS·systemd, GitHub Actions(테스트→Flyway→배포)
- **운영 검증**: 5개 도시 × 참여율별 API 전수 대조, Playwright 브라우저 E2E

주요 PR: [#17](../../pull/17) 지도 히트맵 API · [#20](../../pull/20) grid-risk 계약 확장 · [#23](../../pull/23) 시나리오 지역 저장 · [#26](../../pull/26) 캐시 지역 분리 · [#29](../../pull/29) 산본·일산 활성화 · [#31](../../pull/31) 지역별 앵커 도입

## 문제 해결 기록

<details>
<summary><b>지역을 바꿔도 분당 값이 나오던 계수 오염</b> (#30 → #31, #34)</summary>

운영 검증 중 부천·일산으로 전환해도 감소폭이 분당 기준으로 출력. 원인은 앵커 미등록 시 분당 값으로 조용히 폴백하는 로직. 분석팀과 도시별 앵커를 재도출해 적용하고 미등록 지역은 400을 반환하도록 변경. 재보정으로 깨진 테스트 23건의 원인(빈 DB seed)까지 잡고, 활성 지역 앵커 누락을 잡는 회귀 테스트 추가.
</details>

<details>
<summary><b>스키마 개편 중 적재 실패·PK 충돌</b></summary>

지역·버전 관리 스키마(V2) 머지 직후 기존 적재가 NOT NULL 제약으로 실패. 변환 스크립트를 V2 기준으로 재작성하고, 단속 데이터는 분당 max id(201,661)와 겹치지 않도록 +200k 단위 대역으로 재설계, 중복 213건 dedup. 적재 전 검증 스크립트를 만들어 이후 지역에 재사용.
</details>

<details>
<summary><b>비정형 단속 위치 텍스트 지오코딩</b></summary>

"1132" 같은 번지 숫자만 있는 위치 10,794건에 동명을 접두하고, 이웃 도시로 튄 83건을 주소 검색으로 재보정, 저품질 11건은 실패 처리. 41,672건 중 32,973건 확정 매핑. "틀린 좌표를 넣느니 버린다"를 데이터 정책으로.
</details>

## 한계 · 다음 단계

- 인증이 서버 단위 단일 토큰(프로토타입) → 사용자별 JWT/세션
- 데이터 재적재 후 캐시 갱신에 재시작 필요 → 활성 버전 변경 감지 reload
- 전 격자 동일 감쇠 → 격자별 유휴면 가중 감쇠, 요일·행사형 수요 반영
- 실제 정책 시행 데이터로 모델 보정

---

# 개발·실행 안내

## 빠른 시작

```bash
./gradlew bootRun        # Windows는 gradlew.bat bootRun
```

- 기본 포트: **8080**
- **모든 API는 `/api` 접두사를 가진다** (예: `POST http://localhost:8080/api/login`).
  팀 합의(2026-08-02)에 따라 배포 시 nginx가 `/api`를 떼지 않고 그대로 전달하므로,
  백엔드가 접두사를 직접 처리한다.
- CORS: `http://localhost:5173` (Vite 개발서버) 허용됨
- 관리자 계정: 환경변수 `ADMIN_ID`, `ADMIN_PASSWORD_HASH`(BCrypt)로 주입.
  로컬 테스트용 기본값이 있어 환경변수 없이도 바로 실행됩니다.

## 인증 방식 (정적 토큰)

세션/쿠키/JWT를 쓰지 않습니다. 흐름은 3단계입니다.

1. `POST /login` 으로 ID/비밀번호 전송 → 성공 시 `token` 수신
2. 이후 모든 요청 헤더에 `Authorization: Bearer <token>` 첨부
3. 토큰이 없거나 틀리면 **401** 응답

토큰은 서버가 시작될 때마다 새로 생성됩니다(서버 재시작 = 전체 재로그인).

### 프론트 연동 설정

프론트 저장소의 `.env` 파일에 (접두사 `/api` 포함):

```
VITE_API_BASE_URL=http://localhost:8080/api
```

배포 환경에서는 `.env.production`의 `VITE_API_BASE_URL=/api`가 적용되고,
nginx가 `/api` 경로를 접두사째로 백엔드에 전달한다.

`src/api/*.ts`의 목(mock) 함수를 주석에 적힌 대로 `http()` 호출로 교체하면 됩니다.
로그인 응답의 `token`은 이미 `stores/auth.ts`가 `setAuthToken()`으로 처리하게 되어 있습니다.

---

## API 목록

### 1. 로그인

```
POST /login          (인증 불필요 — 유일하게 열린 창구)
```

요청:
```json
{ "username": "관리자ID", "password": "비밀번호" }
```

응답 — 성공 / 실패 (실패도 HTTP 200으로 옵니다. 본문의 `success`로 판단):
```json
{ "success": true, "token": "88RUE8vaYkJizWu8..." }
{ "success": false, "message": "계정 또는 비밀번호를 확인해 주세요." }
```

### 2. 시뮬레이션

```
GET  /simulate/initial    대시보드 첫 화면용 기본 결과 (표준 개방안 30%, 08~19시)
POST /simulate            슬라이더 조절 시 재계산
```

POST 요청 (프론트 `SimulationSettings` 타입 그대로):
```json
{
  "openToPublic": true,
  "residentsOnly": true,
  "participationRate": 30,
  "openFrom": "08:00",
  "openTo": "19:00",
  "commercialRadiusM": 500
}
```

응답: 프론트 `SimulationResult` 타입 그대로 — `kpis`(KPI 카드 5장),
`metricChanges`(before/after 3쌍), `participation`(도넛), `hourlySupply`(시간대별),
`riskTrend`(개방률 단계별 현재/예측).

계산 수식은 데이터분석 확정본(2026-07-26)을 그대로 구현했으며,
참여율 10/30/50/70/100% 입력 시 분석 가이드 시나리오 표의 수치
(추가 공급·CO2·위험지수)가 소수점 둘째 자리까지 일치함을 검증했습니다.

### 3. 지도 히트맵

```
GET /simulate/grid-risk?hour=14&region=pangyo&participation=30
```

| 파라미터 | 기본값 | 설명 |
|---|---|---|
| `hour` | 14 | 조회 시간대 (0~23) |
| `region` | `pangyo` | 현재 pangyo(분당)만 데이터 보유 — 그 외 지역은 404 |
| `participation` | 0 | 시나리오 참여율(%) — 주면 `hourlyRisk.projected` 커브에 감소폭 반영 |

응답: 프론트 `geo.ts`의 `GridRiskResponse` 타입 그대로 —
`grids`(위험지수 보유 격자 1,306개의 좌표+점수), `globalRisk`(해당 시간대 평균),
`breakdown`(주차/환경/교통 3요소 점수+등급), `hourlyRisk`(24시간 current·projected 커브).

- 기동 시 risk_index 31,344행을 메모리 캐시에 적재해 시간 스크러버 드래그에도 DB 왕복 없음 (응답 약 70KB)
- breakdown의 "주차"는 수요압력(0.25)·공급부족(0.35)을 가중치 비율로 합산한 값 (4요소→3요소 매핑)

### 4. 시나리오 관리

```
GET    /scenarios                 목록 (검색·정렬·페이지네이션)
POST   /scenarios                 저장
GET    /scenarios/{id}            상세 (열기)
PATCH  /scenarios/{id}            이름·메모 부분 수정
DELETE /scenarios/{id}            삭제 (성공 204 / 없으면 404)
```

목록 쿼리 파라미터 (프론트 `ScenarioFilter` 대응, 전부 생략 가능):

| 파라미터 | 기본값 | 설명 |
|---|---|---|
| `keyword` | (빈값) | 시나리오 이름 부분 검색 |
| `region` | `all` | 지역 필터 — 코드(`pangyo`/`ingye`) 표준, 표시명도 허용 |
| `sort` | `updatedDesc` | `updatedDesc`(최신순) / `updatedAsc` |
| `page` | 1 | 1부터 시작 |
| `pageSize` | 10 | 페이지당 개수 |

목록 응답 (프론트 `Paginated<Scenario>` 그대로):
```json
{
  "items": [
    {
      "id": "2", "name": "2단계: 표준 개방안 (30%)", "region": "성남시 분당구",
      "conditions": "30%, 08~19시", "supplyDelta": 11734,
      "riskBefore": 37.81, "riskAfter": 36.85, "updatedAt": "2026.07.28"
    }
  ],
  "total": 5, "page": 1, "pageSize": 10
}
```

저장 요청 — 이름 + 메모(선택) + 현재 슬라이더 설정을 보내면,
서버가 결과(공급·위험지수·CO2)를 계산해 스냅샷으로 함께 저장합니다:
```json
{
  "name": "내 시나리오",
  "memo": "메모 (선택)",
  "settings": { "openToPublic": true, "residentsOnly": true, "participationRate": 45,
                "openFrom": "09:00", "openTo": "18:00", "commercialRadiusM": 500 }
}
```

수정 요청 — 이름·메모만 대상이며, **보내지 않은 필드는 기존 값을 유지**합니다.
설정값과 결과 스냅샷은 불변이라 재계산이 일어나지 않습니다:
```json
{ "name": "새 이름", "memo": "새 메모" }
```
`name`과 `memo`를 모두 생략하거나 `name`을 빈 문자열로 보내면 400,
없는 id면 404를 반환합니다.

---

## 현재 제한사항 (1차 버전)

- **시나리오 저장소는 서버 메모리입니다.** 서버를 재시작하면 저장한 시나리오가
  사라지고, 대표 개방률 5단계 시드만 다시 생성됩니다. Oracle ADB 연결 후
  DB 저장으로 교체 예정입니다 (API 주소·모양은 그대로 유지).
- 시뮬레이션의 집계 상수(미개방 유휴면 39,114면 등)는 전처리 CSV 실측값을
  코드에 담은 것으로, DB 연동 후 쿼리로 교체됩니다.
- KPI 중 불법주정차/교통혼잡 감소율은 위험지수 감소율 기반 근사치입니다
  (전용 산식은 팀 협의 후 정밀화).

## DB 스키마 (`db/` 폴더)

| 파일 | 용도 |
|---|---|
| `db/schema.sql` | Oracle ADB용 DDL 전문 (8테이블, 2026-07-28 확정본) |
| `db/seed.sql` | 초기 데이터 — 분당구 INSERT + 대표 개방률 5단계 시나리오/결과 |
| `db/erd.dbml` | ERD 원본 (dbdiagram.io 에 붙여넣으면 다이어그램 렌더링) |

실행 순서: ADB Database Actions → SQL에서 `schema.sql` 전체 실행 → `seed.sql` 실행 → CSV 5종 적재.
데이터분석 인수인계 시드 SQL 원본은 구버전 컬럼(open_target 등)을 사용하므로,
반드시 이 폴더의 `seed.sql`(프론트 정렬 스키마 기준 변환본)을 사용할 것. 결과 수치는 동일함.

## 테스트

```bash
./gradlew test
```

시뮬레이션 수식이 분석 가이드의 시나리오 표(5단계 × 공급/CO2/위험지수)를 그대로
재현하는지 자동 검증합니다. 코드를 수정한 뒤에는 반드시 이 명령으로 확인하세요.

## DB 연동 준비 상태 (JPA)

- 기본 실행 = **H2 메모리 DB** (로컬 개발용, 재시작하면 비워짐). 엔티티 매핑 검증용.
- Oracle ADB 연결 시 = `--spring.profiles.active=oracle` 로 전환.
  `application-oracle.properties`에 Wallet 경로·계정을 환경변수로 채우면 됨.
- `src/main/java/com/example/demo/db/`에 ERD 8테이블과 1:1인 엔티티 +
  리포지토리(시뮬레이션 상수를 실측 쿼리로 교체할 집계 쿼리 포함)가 준비되어 있음.
- 아직 API는 메모리 저장소(ScenarioStore)를 사용 중 — ADB 데이터 적재 후 교체 예정.

## 프로젝트 구조

```
src/main/java/com/example/demo/
├── ParkingAuthApplication.java   # 시작점
├── AdminAuthConfig.java          # 환경변수 → 관리자 1명 등록 (BCrypt)
├── SecurityConfig.java           # 접근 규칙: /login만 공개, 나머지 토큰 필수, CORS
├── TokenStore.java               # 기동 시 무작위 토큰 생성·보관
├── TokenAuthFilter.java          # Bearer 헤더 검사 문지기
├── AuthController.java           # POST /login
├── SimulationDtos.java           # 시뮬레이션 요청/응답 모양 (프론트 타입과 1:1)
├── SimulationService.java        # What-If 계산 수식 (규칙 기반)
├── SimulationController.java     # GET /simulate/initial, POST /simulate
├── ScenarioDtos.java             # 시나리오 요청/응답 모양
├── ScenarioStore.java            # 임시 메모리 저장소 (→ ADB 후 JPA 교체)
└── ScenarioController.java       # /scenarios CRUD
```
