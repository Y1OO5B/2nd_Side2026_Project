<div align="center">

# <img src="assets/logo-mark.png" alt="Co끼리 로고" height="44" align="absmiddle"> Co끼리 — 일하기 전에도, 일하는 중에도 미리 대비하는 노동정보 서비스

**공공데이터로 만든 사업장의 임금체불과 산업재해 확인 신호, 노동 상담 chatbot, 근로계약서 진단을 하나로 제공하는 웹 서비스**

![Next.js](https://img.shields.io/badge/Next.js-16.3-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Google Cloud](https://img.shields.io/badge/GCP-Compute%20Engine-4285F4?logo=googlecloud&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI-2088FF?logo=githubactions&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-systemd-4EAA25?logo=gnubash&logoColor=white)

</div>

<div align="center">

<a href="https://youtu.be/nF3lwztQjC8"><img src="assets/demo-thumbnail.jpg" alt="Co끼리 시연 영상" width="720"></a>

<sub>▲ 사진을 누르면 YouTube 시연 영상으로 이동합니다.</sub>

</div>
<!-- TODO: 화면 캡처(사업장 두 신호 카드, 감독관 화면, 배포 원장 조회) -->

## 요약

- **기능**
    - 구직자와 근로자가 사업장을 검색하면 임금체불 신호와 산업재해 신호를 별도 카드로 표시합니다.
    - 사업장을 「위험」이나 「안전」으로 판정하지 않고, 확인할 신호와 공식 근거, 다음 행동을 제시합니다.
    - 노동 상담 chatbot 「돈워리」는 Retrieval-Augmented Generation(RAG) 방식으로 노동법령 원문을 검색해 근거가 충분할 때만 답변합니다.
    - 근로계약서를 올리면 필수 항목과 불리한 조항을 확인됨, 누락 가능, 추가 확인 3가지로 분류합니다.
- **담당 업무**
    - 10인 팀 프로젝트 [SeD-ShallweData/2nd_Side2026_Project](https://github.com/SeD-ShallweData/2nd_Side2026_Project)에서 팀장으로 Project Manager(PM)를 맡아 기획, 통합, 인프라와 배포를 담당했습니다.
        - 산업재해 예측 모델링과 Machine Learning(ML) 산출물의 database(DB) 적재를 담당했습니다.
        - Google Cloud Platform(GCP) server 배포, pull 방식 자동 배포, 배포 원장, 헬스 감시를 구현했습니다.
    - 프로젝트 기간은 2026.05 – 2026.10입니다.
    - 제22회 인천대학교 창의적 종합설계 경진대회에서 장려상(총장 명의)을 받았습니다.
        - 대회 출품작 페이지: [ideaboom 작품조회](https://www.ideaboom.net/project/project/view?seq=2045&comp_seq=112)
    - 같은 주제로 2026 인공지능 루키(AI Rookie) 본선에 진출했습니다.
- **주요 판단**
    - 산업재해 모델은 Poisson XGBoost 대신 세 시험연도 모두에서 우세한 과거 발생률 기준선을 채택했습니다.
    - 검증되지 않은 사업장별 확률값은 공개하지 않고 상위 1%, 1 ~ 5%, 5 ~ 10%, 일반 구간으로만 표시했습니다.
    - 임금체불과 산업재해를 합산하지 않는 분리 배치를 제안했고, 팀이 이를 확정했습니다.
    - 자동 배포는 Continuous Integration(CI)이 server에 접속하는 push 방식 대신 server가 직접 변경을 가져오는 pull 방식으로 구현했습니다.
- **주요 수치**
    - 산업재해 사업장×주 산출 259,331,227행
    - 사업장 549,558곳 중 515,608곳(93.8%) 엄격 연결
    - 산업재해 모델 Poisson deviance 1.2920 (비교 모형 Poisson XGBoost 1.3329)
    - 최종 운영 배포본(main `e0d3582`) 자동 테스트 1,802건 통과
    - Pull Request(PR) 병합 후 10분 안에 server 자동 반영, 첫 실운영 배포 85초

## 동작 구조

```mermaid
flowchart TB
subgraph BATCH["공공데이터, 예측, 적재"]
direction LR
SRC[("공공데이터<br/>국민연금,<br/>체납 명단,<br/>최초요양 승인")] --> S["산업재해 예측<br/>셀×주 기준선"] --> A["사업장 배분<br/>4개 항목<br/>엄격 연결"] --> I["적재 검사<br/>드리프트 검사"]
SRC --> W["임금체불 예측<br/>월별 배치"] --> I
end
subgraph SVC["웹 서비스, 상담"]
direction LR
DB[("PostgreSQL 16<br/>기능별<br/>DB 계정")] -.-> WEB["Next.js server<br/>두 신호 카드"]
WEB --> RAG["법령 RAG<br/>근거 게이트"] --> LLM["국내 LLM API<br/>Solar Pro 3"]
WEB --> CT["계약서 진단<br/>OCR + 규칙"]
end
subgraph OPS["배포, 운영"]
direction LR
PR["PR 병합<br/>CI 검증"] --> AD["pull 방식<br/>자동 배포<br/>10분 주기"] --> G{"관문 경로<br/>변경?"}
G -->|"아니오"| D["배포<br/>실패 시<br/>자동 롤백"]
G -->|"예"| H["사람 승인"] --> D
D -.-> LOG[("배포 원장<br/>JSONL")]
D --> HW["헬스 감시<br/>Discord 알림"]
end
BATCH --> SVC
OPS --> SVC
classDef default fill:transparent,stroke:#5f6872,stroke-width:1px
classDef mine fill:transparent,stroke:#3a6ba3,stroke-width:3px,font-weight:bold
class S,A,I,PR,AD,G,H,D,LOG,HW mine
style BATCH fill:transparent,stroke:#5f6872,stroke-dasharray:4 4
style SVC fill:transparent,stroke:#5f6872,stroke-dasharray:4 4
style OPS fill:transparent,stroke:#5f6872,stroke-dasharray:4 4
```

- 굵은 파란색 테두리 node: 제가 구현한 단계 (산업재해 예측, 사업장 배분, 적재 검사와 드리프트 검사, 배포와 운영 전체)
- 회색 테두리 node: 다른 팀원의 파트 (임금체불 예측, 웹 화면과 API, 법령 RAG, 계약서 진단)
- 점선: PostgreSQL 조회와 배포 원장 기록

| 구분 | 사용 기술 |
| --- | --- |
| 웹 | Next.js 16.3, React 19.1, TypeScript, Node.js 22 |
| 데이터 저장 | PostgreSQL 16 (36개 table, migration 24개, 기능별 앱 DB 계정 6종) |
| 산업재해 모델 | Python, 과거 발생률 기준선, Poisson XGBoost(비교 모형) |
| 상담과 계약서 진단 | BGE-M3, Chroma, Upstage Solar Pro 3, Upstage Document Parse |
| 배포와 운영 | GCP 서울 리전 Virtual Machine(VM) 1대, Docker, systemd, Bash, GitHub Actions, Tailscale Funnel |

### 저장소 구성

| 경로 | 내용 | 제 작업 |
| --- | --- | --- |
| [`infra/`](infra/) | 배포 script, systemd unit, 헬스 감시, GCP 자동화 | 주 담당 |
| [`db/`](db/) | PostgreSQL schema, migration, 적재 검사, 드리프트 검사 | 적재 검사, 드리프트 검사, GCP 재구축 |
| [`docs/mlops/`](docs/mlops/) | ML 결과 적재 규격과 배치 운영 | 배치 현황 정의서 |
| [`docs/data-contract/`](docs/data-contract/) | DB 값의 의미 (판정, 등급, 공개 범위) | - |
| [`product/`](product/) | Next.js 화면과 API, 법령 RAG, 계약서 분석 | 통합, 보안 수정, 운영 콘솔 |
| [`.github/workflows/`](.github/workflows/) | CI | DB와 인프라 검사, 비밀값 검사 |

- ML 학습 코드, 모델 파일, 원천 데이터, 사업장 DB는 저장소에 포함하지 않습니다.

## 설계 판단과 구현

### 1. 산업재해 모델: 과거 발생률 기준선 채택

- **문제**
    - 공개된 최초요양 승인 기록에는 사업장 식별자가 없습니다.
    - 사업장별 정답 라벨이 없어 사업장별 사고 확률을 학습하거나 검증할 수 없습니다.
- **선택한 방법**
    - 17개 시도와 10개 대업종을 조합한 170개 셀의 주간 최초요양 승인 건수를 예측했습니다.
    - 기준선은 근로자 노출량 × 축소한 셀 발생률 × ISO 주차 계절 배수로 기대건수를 계산합니다.
    - 비교 모형으로 `count:poisson` 목적함수의 Poisson XGBoost를 구축했습니다.
    - 2020 ~ 2022년을 시험연도로 두고, 2년 간격을 둔 rolling-origin 유사 시간 외 평가(pseudo-out-of-time)를 수행했습니다.
    - 평가 전에 「세 시험연도 모두에서 우세하고 평균도 우세한 모형을 채택한다」는 규칙을 정했습니다.
- **검증 결과**
    - 기준선의 Poisson deviance가 세 시험연도 모두 낮아 규칙에 따라 기준선을 채택했습니다.
    - Poisson XGBoost는 학습 데이터에서는 더 좋았지만(deviance 0.8460 vs 1.0413) 시간 외 평가에서 순위가 바뀌었습니다.
    - 세부 지표는 [평가 결과](#평가-결과)에 정리했습니다.
    - 산출물의 의미와 공개 규칙은 ML과 데이터 계약 담당 팀원이 정리한 [`safety-risk.md`](docs/data-contract/safety-risk.md)에 있습니다.

### 2. 사업장 배분과 공개 범위

- **문제**
    - 셀 단위 예측값을 사업장 화면에 표시하려면 사업장 단위로 배분해야 합니다.
    - 배분값은 검증된 사고 확률이 아니므로 확률로 표시하면 사업장에 낙인이 생길 수 있습니다.
- **선택한 방법**
    - 셀 기대건수를 근로자 수와 규모별 상대위험으로 사업장에 배분하고, 셀 안의 합계가 보존되게 했습니다.
    - 연구용 확률값은 공개하지 않고, 사업장 549,558곳 안의 백분위로 상위 1%, 1 ~ 5%, 5 ~ 10%, 일반 구간만 공개했습니다.
    - 사업장 연결은 사업장명, 마스킹 사업자번호, 시도, 업종 4개 항목이 모두 일치하고 1:1로 대응하는 경우에만 자동 승인했습니다.
    - 연결되지 않은 사업장은 유사 매칭으로 채우지 않았습니다.
    - 임금체불과 산업재해는 예측 대상과 시간 범위가 달라 하나의 점수로 합산하지 않고 별도 카드로 두자고 제안했고, 팀이 이를 확정했습니다.
- **검증 결과**
    - 549,558곳 중 515,608곳(93.8%)을 연결했습니다.
    - 미연결 33,950곳은 시도와 업종 불일치 32,891곳, 원천 키 중복 386곳, 기존 사업장 없음 673곳입니다.

### 3. ML 산출물 적재 검사와 migration 드리프트 검사 — [#36], [#44], [#53], [#150]

- **문제**
    - 운영 DB의 migration 적용 상태가 저장소와 어긋나면 화면이 잘못된 값을 읽거나 조회가 실패합니다.
    - 배포 전 드리프트 검사는 후조건이 등록되지 않은 migration을 오류나 경고 없이 검사 대상에서 제외하고 있었습니다.
- **선택한 방법**
    - 산업재해 schema와 첫 적재 pipeline은 ML과 데이터 계약 담당 팀원이 구현했습니다.
    - 저는 Comma-Separated Values(CSV) 적재를 `HEADER MATCH`로 전환하고 기준 시점(`--as-of`) 검사를 분리했습니다([#36]).
    - 누락된 migration 0009 ~ 0011의 후조건 키 28개를 등록해 합계 43개로 늘렸습니다([#44]).
    - 운영 DB에 이미 적용된 migration 파일이 수정된 것을 발견해 원래 내용으로 되돌렸습니다([#53]).
    - 이미 적용된 migration 파일의 내용이 바뀌면 실패하는 검사(`check-migration-immutability.sh`)를 CI에 추가했습니다([#53]).
- **검증 결과**
    - 운영 DB에는 migration 0000 ~ 0023 24개가 모두 적용되어 있고, 드리프트 검사 결과는 `aligned`(24/24, 후조건 136개 통과)입니다([#150]).

### 4. pull 방식 자동 배포와 운영 — [`deploy-from-git.sh`](infra/scripts/deploy-from-git.sh), [`autodeploy.sh`](infra/scripts/autodeploy.sh), [`deploy-log.sh`](infra/scripts/deploy-log.sh), [`health-watch.sh`](infra/scripts/health-watch.sh), [#32], [#50], [#54], [#56], [#65]

- **문제**
    - 저장소가 공개 저장소라서 CI에 server 접속 자격 증명을 둘 수 없습니다.
    - 공개 저장소에 self-hosted runner를 연결하면 누구나 fork PR로 시연 server이자 DB server에서 임의 코드를 실행할 수 있습니다.
- **선택한 방법**
    - VM이 10분마다 `origin/main`을 확인하고 새 commit이 있으면 직접 배포하는 pull 방식을 구현했습니다([#65]).
    - migration, systemd unit, 배포 script, 잠금 파일 같은 관문 경로가 바뀌면 배포를 멈추고, 사람이 경로마다 `--ack-guarded`로 승인해야 진행되게 했습니다([#54]).
    - checkout 이후 단계가 실패하면 이전 commit과 이전 빌드로 자동 rollback합니다([#56]).
    - 배포기는 migration을 실행하지 않고 드리프트를 읽기 전용으로 보고만 합니다.
    - 배포마다 15개 필드의 JSON Lines(JSONL) 배포 원장을 남기고, 시도 전에 start를 먼저 기록합니다([#65]).
    - 매분 live와 ready 상태를 확인하는 헬스 감시와 Discord 알림을 추가했습니다([#50]).
    - 발표 직전의 변동을 막기 위해 자동 배포는 2026-09-29 24:00(한국 시간)에 스스로 해제되게 했습니다.
- **검증 결과**
    - 첫 실운영 배포는 85초가 소요되었습니다.
    - 운영 중 RAG 봉인 파일의 권한 오류로 새 버전이 기동하지 않았을 때 이전 버전으로 자동 복구되었습니다.
    - 자동 배포 해제 후에는 사람이 배포 wrapper로 배포했습니다.

## 문제 해결

**1. ready 대기 시간 초과에서 자동 rollback이 실행되지 않음** — [#56]

- **증상**
    - 빌드 실패만 rollback되고, 무인 배포에서 가장 흔한 실패인 ready 대기 시간 초과는 rollback되지 않았습니다.
- **원인**
    - bash의 `ERR` trap은 `exit` builtin과 `X || die` 형태의 좌변 실패를 잡지 못합니다.
    - `die()`가 `exit`을 호출하고, ready 대기 시간 초과와 권한 검증 실패 판정이 모두 `X || die` 형태였습니다.
- **해결**
    - rollback을 `EXIT` trap으로 옮겼습니다.
    - systemd가 보내는 `SIGTERM`에서는 `EXIT` trap이 실행되지 않아, 신호 handler가 `128 + 신호 번호`로 종료 코드를 만들게 했습니다.
- **판단**
    - 운영 환경과 같은 bash 5.3 container에서 실패 경로 13개를 재현해 rollback 동작을 확인했습니다.
    - 지켜야 할 규칙을 하나씩 깨뜨린 변형 코드 22개가 모두 테스트에서 실패로 검출되는 것을 확인한 뒤 병합했습니다.

**2. 자동 배포만 권한 오류로 실패함** — [#74], [#77]

- **증상**
    - 사람이 Secure Shell(SSH)로 실행한 배포는 통과했지만, 같은 배포기를 실행한 자동 배포는 세 번 모두 같은 줄에서 실패했습니다.
- **원인**
    - 자동 배포 unit의 `RestrictSUIDSGID=yes`가 setgid directory 생성을 막았습니다([#74]).
    - `NoNewPrivileges=yes`가 mount namespace 옵션과 함께 적용되면 서비스 계정 권한 검증에 쓰는 `runuser`가 막혔습니다([#77]).
- **해결**
    - 자동 배포 unit 하나만 두 제한을 완화하고, 나머지 unit은 그대로 두었습니다.
    - 배포기의 권한 사용과 unit의 제한을 한 테스트로 묶어 한쪽만 바뀌면 CI에서 실패하게 했습니다.
- **판단**
    - 지시어를 하나씩 제거하며 측정하면 재현되지 않아, 처음에는 이 지시어를 원인에서 잘못 제외했습니다.
    - 시연 VM에서 지시어 조합을 바꿔 가며 다시 측정해 원인을 확정했습니다.

**3. 시연 server에서 로그인과 글쓰기 요청이 모두 403으로 거부됨** — [#75]

- **증상**
    - 시연 server에서 로그인, 로그아웃, 회원가입, 커뮤니티 글쓰기, 현장 제보 접수가 모두 403으로 거부되었습니다.
- **원인**
    - 시연 server는 Tailscale Funnel 뒤에서 내부 주소로 동작하는데, Next.js가 `request.url`을 내부 binding 주소(`http://localhost:3111`)로 만들어 browser가 보낸 Origin과 항상 불일치했습니다.
    - 로컬은 scheme과 host가 같아 개발 중에는 재현되지 않았습니다.
- **해결**
    - browser가 직접 붙이고 page script가 변경할 수 없는 `Sec-Fetch-Site` header로 출처를 판정하게 했습니다.
    - 이 header를 보내지 않는 client를 위해 proxy가 전달한 `x-forwarded-proto`와 `x-forwarded-host`를 먼저 보는 Origin 비교를 남겼습니다.
    - 회귀 테스트 7건을 추가했고, 수정 전 코드에서는 그중 3건이 실패하는 것을 확인했습니다.

## 평가 결과

- 산업재해 모델의 시험 구간은 2020-01-06 ~ 2022-12-19, 155주 × 170셀 = 26,350 셀-주입니다.
- Poisson deviance가 1차 지표입니다.
- 발생 여부 Precision-Recall Area Under the Curve(PR-AUC)는 높을수록 좋고, 나머지 지표는 낮을수록 좋습니다.

| 모형 | Poisson deviance | Mean Absolute Error(MAE) | Root Mean Squared Error(RMSE) | 발생 여부 PR-AUC |
| --- | ---: | ---: | ---: | ---: |
| **과거 발생률 기준선 (채택)** | **1.2920** | **2.3871** | **7.0919** | 0.9621 |
| Poisson XGBoost (비교) | 1.3329 | 2.6261 | 7.2946 | 0.9638 |

- 시험연도별 deviance(2020 / 2021 / 2022)는 기준선 1.3688 / 1.1701 / 1.3371, Poisson XGBoost 1.3957 / 1.2248 / 1.3782입니다.
- 셀-주를 예측값 순으로 정렬했을 때 상위 2%에 실제 최초요양 승인 record의 33.3%가 포함되었습니다.
    - 근로자 수 순으로만 정렬해도 29.5%가 포함되므로, 모델이 노출량 대비 추가한 몫은 +3.8%p입니다.
    - 이 값은 셀 단위 포착률이며 개별 사업장의 사고 예측 정확도가 아닙니다.

<details>
<summary><b>사업장 구간 분포와 최종 자동 테스트</b></summary>

- 최신 산출의 대상 주는 2026-04-20 ~ 26이고, 모집단 자료월은 2026-02입니다.

| 구간 | 사업장 수 | 구직자 화면 표시 |
| --- | ---: | --- |
| 상위 1% | 5,161 | review |
| 상위 1 ~ 5% | 20,739 | review |
| 상위 5 ~ 10% | 25,690 | watch |
| 일반 | 464,018 | normal |
| **계** | **515,608** | |

- 최종 운영 배포본(main `e0d3582`)에서 CI와 같은 명령으로 실행한 결과입니다.

| 영역 | 자동 테스트 |
| --- | ---: |
| 웹 | 1,417 통과 |
| 인프라 | 216 통과 |
| GCP 자동화 | 62 통과 |
| DB | 45 통과 |
| RAG | 36 통과 |
| 계약서 분석 | 26 통과 |
| **계** | **1,802 통과** |

</details>

## 한계와 향후 과제

- 산업재해 최신 산출의 대상 주(2026-04-20 ~ 26)가 지났고, 주간 갱신 체계가 없습니다.
    - 자동 배포의 범위는 코드 반영까지이고 데이터 pipeline은 포함하지 않았습니다.
- 사업장 배분값은 검증된 사고 확률이 아닙니다.
    - 사업장 식별자가 포함된 라벨을 확보해 사업장 단위로 전향 검증해야 합니다.
- 모델이 노출량 대비 추가한 몫은 +3.8%p로, 산업재해 건수의 대부분은 근로자 수로 설명됩니다.
- 최근 주의 승인 지연을 보정하는 nowcasting은 구현하지 않았습니다.
- 사업장 키(`firm_id`)는 이름 기반 잠정 키라서 사업장명이 바뀌면 이력이 끊어집니다.
- 배포 관문은 process 기동과 헬스 응답까지만 확인하고, 로그인을 포함한 종단 간 시나리오는 확인하지 않습니다.
- `SIGKILL`로 강제 종료된 배포는 자동으로 복구하지 못합니다.

<!-- TODO: 회고 (나중에 채움) -->

## 담당 작업 목록

<details>
<summary><b>제가 작성한 주요 commit과 PR</b></summary>

- PR은 원본 팀 저장소에 병합된 PR입니다.
- 날짜는 병합된 commit 기준입니다.

| 영역 | 작업 | 날짜 | PR |
| --- | --- | --- | --- |
| 인프라 | GCP 비용 상한과 VM 일정, DB 정본 재구축(Path B) 검증 고정 | 08-26 | commit [`da566af`](https://github.com/SeD-ShallweData/2nd_Side2026_Project/commit/da566af) 외 8건 |
| 배포 | 배포 script, 공개 진입점(Tailscale Funnel) 문서 | 09-07 | [#32], [#33] |
| 운영 | 헬스 감시와 Discord 알림, VM 운영 모드, 환경 변수 검증 | 09-11 | [#50], [#51], [#52] |
| 배포 | 관문 경로 승인, 배포 script 보강(rollback, 잠금, 관문, 기계 판독 출력) | 09-11 ~ 09-13 | [#54], [#56] |
| 배포 | 배포 원장과 pull 방식 자동 배포, 배포 결함 수정 | 09-13 ~ 09-16 | [#65], [#66], [#74], [#77], [#81] |
| 적재 | CSV 적재 `HEADER MATCH`, 최신 배치 규칙 | 09-07 | [#35], [#36] |
| DB | 드리프트 검사 후조건 등록, 적용된 migration 수정 차단 | 09-07 ~ 09-13 | [#34], [#44], [#53], [#57] |
| MLOps | 모델 운영 패널, 배치 현황 정의서, 드리프트 표시, 운영 재검사 기록 | 09-19 ~ 09-30 | [#108], [#147], [#150] |
| 운영 콘솔 | 서비스 배치 전환과 프롬프트 버전 편집 | 09-29 | [#136], [#137], [#138] |
| 보안 | 출처 검사, Cross-Site Request Forgery(CSRF) 방지와 호출 한도, Next.js 보안 패치, 비밀값 유출 방지 | 09-15 ~ 10-01 | [#75], [#128], [#129], [#133], [#160], [#161], [#162] |
| 상담 연결 | 보던 사업장, 관심 사업장, 계약서 진단 요약을 상담에 연결, 법령 2종 추가, 기관 연락처 교정 | 09-30 | [#143], [#149], [#152] |
| 다국어 | 화면 언어 5종, 상담 번역, 새 지역명 번역 | 09-30 | [#145], [#148], [#151] |
| 화면 | 로고와 마스코트, 감독관 권한, 지도 검색, 문구와 배치 정리, 모바일 화면 | 09-11 ~ 10-01 | [#41], [#92], [#106], [#114], [#122], [#155], [#158], [#163], [#166] |
| 문서 | 결정 기록, 상담 기본 Large Language Model(LLM) 결정, `LICENSE`, schema 구조도, 루트 `README.md` | 09-07 ~ 10-01 | [#37], [#38], [#105], [#132], [#154] |

</details>

## 실행 방법

- **준비물**: Node.js 22
- DB와 API 키 없이 화면만 확인하려면 `.env.local`의 데이터 모드를 `mock`으로 바꿉니다.

```bash
git clone https://github.com/Y1OO5B/2nd_Side2026_Project.git
cd 2nd_Side2026_Project/product
npm install
cp .env.example .env.local   # APP_DATA_MODE, COMPANY_DATA_MODE, CONTRACT_DATA_MODE를 mock으로, MOCK_AUTH_*_PASSWORD 3개 입력
npm run dev                  # 기본 주소 http://localhost:3000
npm run check                # 웹 테스트, typecheck, lint, 빌드
```

- 상담 RAG와 계약서 분석 서비스 실행, 영역별 테스트 명령, 시연 server 운영 방식은 원본 저장소 README를 참고합니다.
    - [개발 환경과 테스트](https://github.com/SeD-ShallweData/2nd_Side2026_Project#개발-환경과-테스트), [시연 서버와 운영](https://github.com/SeD-ShallweData/2nd_Side2026_Project#시연-서버와-운영), [먼저 읽을 문서](https://github.com/SeD-ShallweData/2nd_Side2026_Project#먼저-읽을-문서), [알려진 한계](https://github.com/SeD-ShallweData/2nd_Side2026_Project#알려진-한계)
- 시연 server는 대회 기간에 한정해 운영했습니다.

## 팀 구성

- SeD(Shall we Data?): 인천대학교 데이터사이언스 연합동아리, 산업경영공학과 7명과 컴퓨터공학부 3명

| 역할 | 담당 |
| --- | --- |
| **팀장 (본인)** | 기획(PM), 통합, 인프라와 배포, 산업재해 예측 모델링, ML 산출물 적재 |
| LLM·RAG | 상담 API, 법령 검색 |
| 프롬프트·계약서 | 프롬프트, 가드레일, 계약서 진단 |
| ML·데이터 계약 | 예측 모델, DB 의미 검토 |
| 프론트엔드 | 프론트엔드 총괄, 커뮤니티와 인증 화면 |
| 백엔드 | 인증과 권한, 커뮤니티 API |
| 사용자 DB | migration, DB 계정 |
| 정보 설계 | dashboard 설계, 검수 |
| QA | 페르소나, 시연 대본과 영상 |

- 이 저장소는 학습과 심사 목적의 열람만 허용합니다.
- 복제, 수정, 배포, 상업적 이용은 허용하지 않으며 전문은 [`LICENSE`](LICENSE)에 있습니다.
- 지도 경계 자료 등 제3자 자료는 각 자료의 원래 조건을 따릅니다.

<!-- 원본 팀 저장소 PR 링크 -->
[#32]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/32
[#33]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/33
[#34]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/34
[#35]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/35
[#36]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/36
[#37]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/37
[#38]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/38
[#41]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/41
[#44]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/44
[#50]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/50
[#51]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/51
[#52]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/52
[#53]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/53
[#54]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/54
[#56]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/56
[#57]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/57
[#65]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/65
[#66]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/66
[#74]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/74
[#75]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/75
[#77]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/77
[#81]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/81
[#92]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/92
[#105]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/105
[#106]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/106
[#108]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/108
[#114]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/114
[#122]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/122
[#128]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/128
[#129]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/129
[#132]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/132
[#133]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/133
[#136]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/136
[#137]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/137
[#138]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/138
[#143]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/143
[#145]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/145
[#147]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/147
[#148]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/148
[#149]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/149
[#150]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/150
[#151]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/151
[#152]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/152
[#154]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/154
[#155]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/155
[#158]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/158
[#160]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/160
[#161]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/161
[#162]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/162
[#163]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/163
[#166]: https://github.com/SeD-ShallweData/2nd_Side2026_Project/pull/166
