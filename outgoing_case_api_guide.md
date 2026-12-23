# 특허법인 와이엔피 API 가이드 — 해외출원 사건 조회

국내 사건을 기초로 해외에 출원한 사건(개국·PCT·EP·마드리드·국제디자인)을 하나의 목록으로 조회합니다. 응답 1건은 **해외출원 1건**(국가 또는 국제출원 1건)이며, 그 출원이 속한 해외기본(출원 계획) 정보가 `base` 로 함께 붙습니다.

## 목차

- [공통 사항](#공통-사항)
- [요청](#요청)
- [요청 예시](#요청-예시)
- [응답](#응답)
- [오류 응답](#오류-응답)

---

## 공통 사항

### Base URL

```
https://api.easypnp.kr:18900
```

### 인증

HMAC 서명 인증. Access Key / Secret Key 는 별도 전달합니다.

| 헤더 | 설명 |
|---|---|
| `x-easypat-access-key` | 발급받은 Access Key |
| `x-easypat-timestamp` | 요청 시각 (epoch millis) |
| `x-easypat-signature-v2` | `Base64(HMAC-SHA256(secretKey, stringToSign))` |

```
stringToSign = "{HTTP_METHOD} {URI_WITH_QUERYSTRING}\n{timestamp}\n{accessKey}"
```

- URI 는 쿼리스트링을 포함해 **실제로 보내는 문자열 그대로** 서명합니다 (파라미터 순서 정렬·재인코딩 금지).
- `timestamp` 는 서버 시각 기준 ±5분 이내여야 합니다.
- 인증 실패는 사유와 무관하게 `401`, 발급받은 키로 호출할 수 없는 경로는 `403` 입니다.

---

## 요청

```
GET /api/v1/seumip/cases/outgoing
```

모든 조건은 쿼리 파라미터이며 전부 선택입니다. 조건을 여러 개 주면 AND 로 묶입니다. 파라미터는 국내 사건 조회와 같습니다.

| 파라미터 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `applicationNumber` | string | — | 출원번호 부분 일치 검색 (최대 50자). 하이픈은 무시합니다. `%` `_` 도 글자 그대로 찾음. PCT·마드리드는 국제출원번호로 찾습니다 |
| `filingDateFrom` | date `YYYY-MM-DD` | — | 출원일 시작 (해당 일 포함) |
| `filingDateTo` | date `YYYY-MM-DD` | — | 출원일 종료 (해당 일 포함). `filingDateFrom` 보다 앞서면 400 |
| `ourRef` | string | — | 사무소 관리번호(ourRef) 부분 일치 검색 (최대 50자). `%` `_` 도 글자 그대로 찾음 |
| `yourRef` | string | — | 의뢰인 관리번호(yourRef) 부분 일치 검색 (최대 50자). `%` `_` 도 글자 그대로 찾음 |
| `registrationNumber` | string | — | 등록번호 부분 일치 검색 (최대 50자). 출원번호와 같이 하이픈은 무시합니다. `%` `_` 도 글자 그대로 찾음 |
| `registrationDateFrom` | date `YYYY-MM-DD` | — | 등록일 시작 (해당 일 포함) |
| `registrationDateTo` | date `YYYY-MM-DD` | — | 등록일 종료 (해당 일 포함). `registrationDateFrom` 보다 앞서면 400 |
| `receivedDateFrom` | date `YYYY-MM-DD` | — | 사건 접수일 시작 (해당 일 포함). `case.intake.receivedDate` 기준 |
| `receivedDateTo` | date `YYYY-MM-DD` | — | 사건 접수일 종료 (해당 일 포함). `receivedDateFrom` 보다 앞서면 400 |
| `rightCategory` | string | — | 권리 그룹. 값: `patent`(특허), `utility`(실용), `design`(디자인), `trademark`(상표·서비스표·업무표장 등 이름에 '표' 가 들어가는 권리 전체). 하나만, 소문자 그대로. 응답 `case.rightType` 기준이며, 개국뿐 아니라 PCT·EP·마드리드·국제디자인에도 함께 적용됩니다 |
| `page` | integer | `1` | 페이지 번호 (1 ~ 10000) |
| `size` | integer | `50` | 페이지당 건수 (1 ~ 50) |

- 출원번호·출원일은 해외출원 쪽 값 기준입니다 (기초가 된 국내 사건의 값이 아님).
- 국제디자인(HG)은 출원번호가 없어 `applicationNumber` 조건으로는 찾을 수 없습니다.
- 앞뒤 공백은 무시하고, 값을 비워 보내면(`applicationNumber=`) 해당 조건 없이 조회합니다.

### 정렬

최근 등록한 해외출원순.

---

## 요청 예시

| 목적 | 요청 |
|---|---|
| 전체 첫 페이지 | `GET /api/v1/seumip/cases/outgoing` |
| 상표 사건만 | `GET /api/v1/seumip/cases/outgoing?rightCategory=trademark` |
| 출원번호로 찾기 | `GET /api/v1/seumip/cases/outgoing?applicationNumber=19/123,456` |
| 등록번호로 찾기 | `GET /api/v1/seumip/cases/outgoing?registrationNumber=10-2712345` |
| 2026년 상반기 접수 사건 | `GET /api/v1/seumip/cases/outgoing?receivedDateFrom=2026-01-01&receivedDateTo=2026-06-30` |
| 관리번호로 찾기 | `GET /api/v1/seumip/cases/outgoing?ourRef=P2026-0123` |
| PCT 국제출원번호로 찾기 | `GET /api/v1/seumip/cases/outgoing?applicationNumber=PCT/KR2026/001234` |
| 2026년 1분기 출원분 | `GET /api/v1/seumip/cases/outgoing?filingDateFrom=2026-01-01&filingDateTo=2026-03-31` |
| 2026년 이후 출원분, 20건씩 2페이지 | `GET /api/v1/seumip/cases/outgoing?filingDateFrom=2026-01-01&page=2&size=20` |

### curl

```bash
ACCESS_KEY='<발급받은 Access Key>'
SECRET_KEY='<발급받은 Secret Key>'
URI='/api/v1/seumip/cases/outgoing?filingDateFrom=2026-01-01&filingDateTo=2026-03-31'
TS=$(($(date +%s%N)/1000000))
SIG=$(printf 'GET %s\n%s\n%s' "$URI" "$TS" "$ACCESS_KEY" \
      | openssl dgst -sha256 -hmac "$SECRET_KEY" -binary | base64)

curl -s "https://api.easypnp.kr:18900${URI}" \
  -H "x-easypat-access-key: ${ACCESS_KEY}" \
  -H "x-easypat-timestamp: ${TS}" \
  -H "x-easypat-signature-v2: ${SIG}"
```

---

## 응답

`200 OK`. 공통 포맷 `{ code, data }` 의 `data` 에 목록이 들어갑니다.

### 응답 예시

```json
{
  "code": "OK",
  "data": {
    "pagination": { "page": 1, "size": 50, "totalCount": 1, "totalPages": 1 },
    "count": 1,
    "items": [
      {
        "case": {
          "caseId": 41877,
          "category": "개국",
          "rightType": "특허",
          "filingRoute": "개국",
          "applicationType": "일반출원",
          "nationCode": "US",
          "nationName": "미국",
          "grade": "A",
          "status": { "text": "심사중", "dueDate": "2028-06-02" },
          "references": { "ourRef": "P2026-0123US", "yourRef": "YR-7781", "applicantRef": "AP-2026-045" },
          "intake": { "receivedDate": "2026-12-01", "filingOrderDate": "2027-02-10", "caseReceivedDate": "2026-11-28" },
          "staff": { "personInCharge1": "정담당", "personInCharge2": "", "attorney": "최변리", "customerContact": "홍길동 과장" },
          "filing": { "filingDueDate": "2027-03-04", "filingAckDate": null, "filingDate": "2027-02-25", "applicationNumber": "19/123,456", "noveltyExceptionPeriod": "" },
          "publication": { "receivedDate": null, "publicationDate": "2028-08-24", "publicationNumber": "US 2028/0123456 A1", "publicationOption": null, "publicationDeferralMonths": null },
          "annuity": { "managed": true, "completed": false, "nextAnnuityYear": null, "regular": { "dueDate": null, "fee": null }, "late": { "dueDate": null, "fee": null }, "...": "..." },
          "renewal": null,
          "abandonment": { "instructedDate": null, "abandonedDate": null, "reason": "" },
          "pctNationalPhase": null,
          "designation": null,
          "title": "데이터 처리 장치 및 방법",
          "titleEn": "APPARATUS AND METHOD FOR PROCESSING DATA",
          "...": "..."
        },
        "base": {
          "outgoingBaseId": 8812,
          "ourRef": "P2026-0123",
          "rightType": "특허",
          "client": "(주)가나다전자",
          "targetCountries": { "national": ["US", "CN"], "pct": [], "ep": ["EP"], "madrid": [], "hague": [] },
          "status": { "text": "출원준비중", "dueDate": null },
          "...": "..."
        },
        "parties": {
          "clients": [ { "name": "(주)가나다전자" } ],
          "applicants": [ { "name": "(주)가나다전자" } ],
          "foreignAgent": "Smith & Partners LLP",
          "inventors": [ { "name": "김발명", "nameEn": "KIM, Balmyeong", "...": "..." } ],
          "rightHolders": []
        },
        "proceedings": [ { "proceedingId": 88123, "nationCode": "", "foreignAgent": "Smith & Partners LLP", "received": { "document": "Non-Final Office Action", "...": "..." }, "...": "..." } ],
        "priorities": [ { "nationCode": "KR", "priorityDate": "2026-03-04", "priorityNumber": "10-2026-0031234", "claimed": true, "wipoDasCode": "20B9", "...": "..." } ],
        "noveltyExceptions": [],
        "annuityPayments": [],
        "maintenanceFees": [],
        "renewals": [],
        "idsRecords": [],
        "requiredDocuments": [ { "document": "Declaration", "dueDate": "2027-06-25", "...": "..." } ],
        "basicApplications": [],
        "researchProjects": [],
        "abstract": { "summary": "본 발명은 …", "claims": "1. An apparatus …", "representativeDrawing": { "label": "도 1" } },
        "designClassifications": [],
        "markClassifications": [],
        "memos": [ { "memoId": 90412, "memoDate": "2026-11-02", "title": "통지서 확인", "content": "의견서 기한 고객 안내 완료", "writtenBy": "김담당", "mustRead": "N" } ]
      }
    ]
  }
}
```

- 결과가 없으면 `totalCount: 0`, `totalPages: 0`, `items: []` 입니다.
- 마지막 페이지를 넘긴 요청은 `items: []` 이고 `totalCount` 는 그대로입니다.

### 값 표기 규칙

| 구분 | 값이 없을 때 | 형식 |
|---|---|---|
| 문자열 | `""` | — |
| 날짜 | `null` | `YYYY-MM-DD` |
| 건수·차수 | `0` (표에 `null` 로 적힌 필드는 `null`) | 정수 |
| 금액 | `null` | 소수 2자리까지 (해외 비용은 외화일 수 있음) |
| Y/N 선택값 (boolean) | `null` (미선택) | `true` / `false` |
| 국가 목록 | `[]` | 국가코드 문자열 배열 (예: `["US","CN"]`) |
| 해당 사건 종류에 없는 값·객체 | `null` | 아래 적용표 |
| 해당 사건 종류에 없는 배열 | `[]` | 아래 적용표 |

- 키는 값이 없어도 **항상 내려갑니다** (생략되지 않음).
- 상위 객체가 해당 사건 종류에 없으면 객체 전체가 `null` 이고 하위 필드는 나오지 않습니다 (예: 마드리드 사건의 `case.annuity`).
- 국내 사건 조회 API 와 같은 의미의 필드는 같은 이름·같은 모양을 씁니다 (예: `abandonment.instructedDate`, `parties.rightHolders`, `annuity.late`).

### 제공하지 않는 항목

아래 필드는 응답에 키는 내려가지만, 특허법인 와이엔피 시스템에서 관리하지 않는 항목이라 **항상 빈 값**입니다. 해당 사건 종류에 없어 상위 객체가 `null` 인 경우는 아래 적용표를 따릅니다.

| 필드 | 항상 내려가는 값 |
|---|---|
| `case.filing.filingAckDate` | `null` |
| `case.examination.requestAckDate` | `null` |
| `case.registrationDecision.feePaymentAckDate` | `null` |
| `case.annuity.completed` | `false` |
| `case.annuity.maintenanceFeeDueDate` | `null` |
| `case.epProcedure.unitaryPatent.dueDate`, `case.epProcedure.unitaryPatent.requestedDate` | `null` |
| `case.epProcedure.upc.optOutDate`, `case.epProcedure.upc.optInDate` | `null` |
| `base.staff.acceptedBy` | `""` |
| `basicApplications` | `[]` (마드리드 사건 포함) |
| `markClassifications[].refusedGoods`, `markClassifications[].refusedGoodsOriginal` | `""` |

### 특허법인 와이엔피 전용 항목

아래 필드는 특허법인 와이엔피 시스템에만 있는 항목이라 표준 응답에 추가로 내려갑니다.

| 필드 | 적용 | 설명 |
|---|---|---|
| `case.intake.caseReceivedDate` | 전체 | 사건접수일. `receivedDate`(접수일)와 별개 항목 |
| `case.pctNationalPhase.entryGuide` | PCT | 국내단계 진입 안내 — 안내발송일·리마인드·진행여부 |
| `case.designation.abandonedCountries` | MD | 포기국가 코드 |

### 사건 종류

사건 종류는 `case.category` 로, 개국 사건은 `case.rightType` 까지 보고 구분합니다.

| 표기 | `category` | `rightType` |
|---|---|---|
| 개국(특) | `개국` | `특허`, `실용` |
| 개국(디) | `개국` | `디자인` |
| 개국(상) | `개국` | `상표`, `서비스표`, `상표서비스표` 등 |
| PCT | `PCT` | 해외기본의 권리 |
| EP | `EP` | `특허` 등 |
| MD | `마드리드` | `상표`, `서비스표`, `상표서비스표` |
| HG | `국제디자인` | `디자인` |

### 사건 종류별 적용표

O 는 값 제공, `null` / `[]` 는 해당 사건 종류에 없음을 뜻합니다.

| 항목 | 개국(특) | 개국(디) | 개국(상) | PCT | EP | MD | HG |
|---|---|---|---|---|---|---|---|
| `case.filingRoute`, `case.applicationType` | O | O | O | `null` | O | `null` | `null` |
| `case.nationCode`, `case.nationName` | O | O | O | `null` | `null` | `null` | `null` |
| `case.grade` | O | `null` | `null` | O | O | `null` | `null` |
| `case.counts` | O | `null` | `null` | O | O | `null` | `null` |
| `case.relatedApplications` | O | O | O | `null` | O | O | `null` |
| `case.examination` | O | `null` | `null` | O | O | `null` | `null` |
| `case.search` | `null` | `null` | `null` | O | O | `null` | `null` |
| `case.publication` | O | O | `null` | O | O | `null` | O |
| `case.applicationAnnouncement` | O | `null` | O | `null` | O | O | `null` |
| `case.registrationDecision` | O | O | O | `null` | O | `null` | `null` |
| `case.registration` | O | O | O | `null` | O | O | O |
| `case.annuity` | O | O | `null` | `null` | O | `null` | O |
| `case.renewal` | `null` | `null` | O | `null` | `null` | O | `null` |
| `case.pctNationalPhase` | `null` | `null` | `null` | O | `null` | `null` | `null` |
| `case.designation` | `null` | `null` | `null` | `null` | O | O | O |
| `case.epProcedure` | `null` | `null` | `null` | `null` | O | `null` | `null` |
| `case.internationalRegistration` | `null` | `null` | `null` | `null` | `null` | O | O |
| `parties.foreignAgent` | O | O | O | `null` | O | `null` | `null` |
| `parties.inventors` | O | O (창작자) | `[]` | O | O | `[]` | O (창작자) |
| `parties.rightHolders` | O | O | O | `[]` | `[]` | `[]` | O |
| `annuityPayments` | O | O | `[]` | `[]` | O | `[]` | O |
| `maintenanceFees` | O | `[]` | `[]` | `[]` | O | `[]` | `[]` |
| `renewals` | `[]` | `[]` | O | `[]` | `[]` | O | `[]` |
| `idsRecords` | O | O | O | `[]` | `[]` | `[]` | `[]` |
| `requiredDocuments` | O | O | O | O | O | `[]` | `[]` |
| `basicApplications` | `[]` | `[]` | `[]` | `[]` | `[]` | `[]` (제공하지 않음) | `[]` |
| `researchProjects` | `[]` | `[]` | `[]` | O | `[]` | `[]` | `[]` |
| `abstract.summary`, `abstract.claims` | O | O | `null` | O | O | `null` | `null` |
| `designClassifications` | `[]` | O | `[]` | `[]` | `[]` | `[]` | O |
| `markClassifications` | `[]` | `[]` | O | `[]` | O | O | `[]` |

`base`, `proceedings`, `priorities`, `noveltyExceptions` 는 모든 사건 종류에 제공합니다. 객체 안의 일부 필드만 사건 종류에 따라 `null` 인 경우는 각 표의 **적용** 열을 보세요 (`전체` = 7종 모두, `개국` = 개국 특·디·상, `개국(특·디)` 처럼 괄호 안은 권리).

### 최상위 (`data`)

| 필드 | 타입 | 설명 |
|---|---|---|
| `pagination.page` | integer | 현재 페이지 번호 (1부터) |
| `pagination.size` | integer | 페이지당 건수 |
| `pagination.totalCount` | integer | 조회 조건에 맞는 전체 해외출원 건수 |
| `pagination.totalPages` | integer | 전체 페이지 수 (`totalCount ÷ size` 올림). 결과가 없으면 `0` |
| `count` | integer | 이번 응답에 담긴 해외출원 건수 (`items` 길이) |
| `items[]` | array | 해외출원 목록 |

### items[]

| 필드 | 타입 | 설명 |
|---|---|---|
| `case` | object | 해외출원 기본 정보 |
| `base` | object | 해외기본 (이 출원이 속한 출원 계획). 같은 해외기본의 출원이 여러 건이면 각 항목에 같은 내용이 반복됨 |
| `parties` | object | 의뢰인·출원인·발명자·등록권리자 |
| `proceedings[]` | array | 진행사항 (해외대리인·해외 특허청 통지 → 보고·지시 → 제출) |
| `priorities[]` | array | 우선권 |
| `noveltyExceptions[]` | array | 공지예외 |
| `annuityPayments[]` | array | 연차료 납부 내역 |
| `maintenanceFees[]` | array | 유지비 납부 내역 |
| `renewals[]` | array | 갱신 이력 |
| `idsRecords[]` | array | IDS 관리 (미국 정보개시진술서 대상 문헌) |
| `requiredDocuments[]` | array | 구비서류 (위임장·양도증 등) |
| `basicApplications[]` | array | 마드리드 기초출원·기초등록. **제공하지 않음 — 항상 `[]`** |
| `researchProjects[]` | array | 국가연구개발 과제 |
| `abstract` | object | 요약서·청구범위·대표도 |
| `designClassifications[]` | array | 디자인 로카르노 분류 |
| `markClassifications[]` | array | 상표 지정상품 |
| `memos[]` | array | 사건 메모 (아래) |

### case — 해외출원 기본 정보

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `caseId` | integer | 전체 | 사건 식별값. 사건마다 고유하며 바뀌지 않습니다 |
| `category` | string | 전체 | 사건 종류. 값: `개국`, `PCT`, `EP`, `마드리드`, `국제디자인` |
| `rightType` | string | 전체 | 권리. 값: `특허`, `실용`, `디자인`, `상표`, `서비스표`, `상표서비스표` |
| `filingRoute` | string \| null | 개국, EP | 출원루트. 예: `개국`, `PCT`, `PCT(EP)`, `EP`, `국제디자인`, `마드리드` |
| `applicationType` | string \| null | 개국, EP | 출원구분. 예: `일반출원`, `계속출원`, `분할출원`, `변경출원`, `가출원` (EP는 `등록출원`, `단일특허` 등) |
| `nationCode` | string \| null | 개국 | 출원 국가코드 |
| `nationName` | string \| null | 개국 | 출원 국가명 |
| `grade` | string \| null | 개국(특), PCT, EP | 사건 등급 |
| `status` | object | 전체 | 현재상태 — `text`(상태명, 예: `심사중`, `국내단계(Case A) 마감`, `마드리드등록`), `dueDate`(현재상태 마감일) |
| `references` | object | 전체 | 관리번호 — `ourRef`(사무소), `yourRef`(의뢰인. 개국·EP만, 그 외 `null`), `applicantRef`(출원인) |
| `intake` | object | 전체 | 접수 — `receivedDate`(사건 접수일), `filingOrderDate`(출원지시일. 개국·PCT·EP만), `caseReceivedDate`(사건접수일. 와이엔피 전용 항목으로 `receivedDate` 와 별개. 값이 없으면 `null`) |
| `staff` | object | 전체 | 담당자 (아래) |
| `filing` | object | 전체 | 출원 정보 (아래) |
| `counts` | object \| null | 개국(특), PCT, EP | 청구항·명세서 수 (아래) |
| `relatedApplications` | object \| null | 개국, EP, MD | 관련 출원·등록 (아래) |
| `examination` | object \| null | 개국(특), PCT, EP | 심사청구 (PCT는 국제예비심사) (아래) |
| `search` | object \| null | PCT, EP | 국제조사 (EP는 유럽조사) — `receivedDate`(보고서 접수일), `reportDate`(결과 보고일), `result`(조사 결과) |
| `publication` | object \| null | 개국(특·디), PCT, EP, HG | 출원공개 (아래) |
| `applicationAnnouncement` | object \| null | 개국(특·상), EP, MD | 출원공고 (아래) |
| `registrationDecision` | object \| null | 개국, EP | 등록결정·등록료 (아래) |
| `registration` | object \| null | 개국, EP, MD, HG | 등록 정보 (아래) |
| `annuity` | object \| null | 개국(특·디), EP, HG | 연차관리 (아래) |
| `renewal` | object \| null | 개국(상), MD | 갱신관리 (아래) |
| `abandonment` | object | 전체 | 포기/취하 — `instructedDate`(포기 지시일), `abandonedDate`(포기/취하일), `reason`(내용) |
| `pctNationalPhase` | object \| null | PCT | 국내단계 진입 (아래) |
| `designation` | object \| null | EP, MD, HG | 지정국가 (아래) |
| `epProcedure` | object \| null | EP | EP 전용 절차 (아래) |
| `internationalRegistration` | object \| null | MD, HG | 국제등록 절차 (아래) |
| `title` | string | 전체 | 명칭 (국문). 디자인은 물품의 명칭, 상표는 표장 |
| `titleEn` | string | 전체 | 명칭 (영문) |
| `remarks` | string | 전체 | 비고 |

#### case.staff

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `personInCharge1` | string | 전체 | 담당자 1. 여러 명이면 `/`로 구분 |
| `personInCharge2` | string | 전체 | 담당자 2 |
| `attorney` | string | 전체 | 담당 변리사 |
| `customerContact` | string | 전체 | 의뢰인(고객) 측 담당자 |

#### case.filing

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `filingDueDate` | date | 전체 | 출원마감일 |
| `filingAckDate` | date \| null | 개국 | 해외대리인 출원 Ack 수신일. **제공하지 않음 — 항상 `null`** |
| `filingDate` | date | 전체 | 출원일. HG는 국제출원일 |
| `applicationNumber` | string \| null | 개국, PCT, EP, MD | 출원번호. PCT·MD는 국제출원번호. HG는 `null` (국제등록번호는 `registration.registrationNumber`) |
| `noveltyExceptionPeriod` | string | 전체 | 공지예외 적용 기간. 값: `6개월`, `1년`, 미적용 `""` |

#### case.counts

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `independentClaims` | integer | 개국(특), PCT, EP | 독립항 수. 미입력 `0` |
| `dependentClaims` | integer | 개국(특), PCT, EP | 종속항 수. 미입력 `0` |
| `specificationPages` | integer | 개국(특), PCT, EP | 명세서 면수. 미입력 `0` |
| `drawings` | integer | 개국(특), PCT, EP | 도면 수. 미입력 `0` |
| `koreanSpecificationPages` | integer \| null | 개국(특) | 국문 명세서 페이지 수 (번역 기준). 미입력 `0` |
| `finalClaims` | string \| null | 개국(특) | 최종 항수 (예: `2/13`, 자유 입력) |

#### case.relatedApplications

출원은 `{ filingDate, applicationNumber }`, 등록은 `{ registrationDate, registrationNumber }` 입니다.

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `provisional` | object \| null | 개국(특) | 가출원 |
| `firstFiling` | object \| null | 개국(특·디) | 최초출원 |
| `original` | object \| null | 개국, EP | 원출원 (계속·분할·변경출원의 기초 출원) |
| `refiling` | object \| null | 개국 | 재출원 |
| `pct` | object \| null | 개국(특), EP | 국제출원 (PCT 경유 국내단계 사건) |
| `parentRegistrationDate` | date \| null | 개국(특·디) | 모등록일 (원출원의 등록일) |
| `originalRegistration` | object \| null | 개국(디·상), MD | 원등록. MD는 기초가 된 원등록 |
| `domesticRegistration` | object \| null | MD | 국내 기초등록 |

#### case.examination

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `requestOrderDate` | date \| null | 개국(특), EP | 심사청구 지시일 |
| `requestAckDate` | date \| null | 개국(특) | 심사청구 Ack 수신일. **제공하지 않음 — 항상 `null`** |
| `requestDueDate` | date | 개국(특), PCT, EP | 심사청구 마감일. PCT는 국제예비심사 청구 마감일 |
| `requestedDate` | date | 개국(특), PCT, EP | 심사청구일. PCT는 국제예비심사 청구일 |
| `reportDate` | date \| null | PCT | 국제예비심사 보고일 |
| `claimsAmendedDate` | date \| null | EP | 청구보정일 (유럽조사보고 후 청구범위 보정) |

#### case.publication

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `receivedDate` | date \| null | PCT | 국제공개 접수일 |
| `publicationDate` | date | 개국(특·디), PCT, EP, HG | 출원공개일. PCT는 국제공개일 |
| `publicationNumber` | string | 개국(특·디), PCT, EP, HG | 출원공개번호. PCT는 국제공개번호 |
| `publicationOption` | string \| null | HG | 공개 선택. 값: `즉시공개`, `6개월후`, `공개연기`, 미선택 `""` |
| `publicationDeferralMonths` | integer \| null | HG | 공개 연기 월수. 미입력 `0` |

#### case.applicationAnnouncement

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `decisionDate` | date \| null | 개국(상) | 출원공고 결정일 |
| `announcementDate` | date | 개국(특·상), EP, MD | 출원공고일. EP는 공고일 |
| `announcementNumber` | string \| null | 개국(특·상), MD | 출원공고번호. EP는 `null` |

#### case.registrationDecision

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `decisionDate` | date | 개국, EP | 등록결정일 |
| `feeDueDate` | date | 개국, EP | 등록료 정상 납부 마감일 |
| `feeLateDueDate` | date | 개국, EP | 등록료 과태 납부 마감일 |
| `feePaymentOrderDate` | date | 개국, EP | 등록료 납부 지시일 |
| `feePaymentAckDate` | date \| null | 개국 | 등록료 납부 Ack 수신일. **제공하지 않음 — 항상 `null`** |
| `feePaidDate` | date | 개국, EP | 등록료 납부일 |

#### case.registration

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `registrationDate` | date | 개국, EP, MD, HG | 등록일. MD·HG는 국제등록일 |
| `registrationNumber` | string | 개국, EP, MD, HG | 등록번호. MD·HG는 국제등록번호 |
| `announcementDate` | date \| null | 개국 | 등록공고일 |
| `announcementNumber` | string \| null | 개국 | 등록공고번호 |
| `classification` | string \| null | 개국(특·디) | 분류. 특·실은 IPC, 디자인은 물품분류 |
| `ptaDays` | integer \| null | 개국(특·디) | 존속기간 연장일수 (PTA). 미입력 `0` |
| `termExpiryDate` | date \| null | 개국(특·디), EP, HG | 권리존속기간 만료일 |
| `autoProtectionDate` | date \| null | MD | 자동보호 결정일 |
| `protectionStartDate` | date \| null | HG | 보호 시작일 |

#### case.annuity

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `managed` | boolean \| null | 개국(특·디), EP | 연차관리 여부 |
| `completed` | boolean \| null | 개국(특·디) | 연차료 납부 만료 여부. **제공하지 않음 — 항상 `false`** |
| `nextAnnuityYear` | integer \| null | 개국(특·디), EP, HG | 차기 납부 차수 |
| `regular` | object | 개국(특·디), EP, HG | 정상 납부 `{ dueDate, fee }`. 통화 정보 없음 (해외대리인 청구 통화 기준) |
| `late` | object | 개국(특·디), EP, HG | 과태 납부 `{ dueDate, fee }`. 과태 금액은 저장하지 않아 `fee` 는 항상 `null` |
| `delegation` | object | 개국(특·디), EP, HG | 연차관리 위임 `{ date, company }` |
| `maintenanceFeeDueDate` | date \| null | 개국(특), EP | 유지비 마감일 (납부 내역은 `maintenanceFees`). **제공하지 않음 — 항상 `null`** |

#### case.renewal

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `managed` | boolean \| null | 개국(상) | 갱신관리 여부 |
| `nextRound` | integer \| null | 개국(상), MD | 차기 갱신 차수 |
| `registrationDueDate` | date \| null | 개국(상) | 갱신등록 마감일 |
| `dueDate` | date | 개국(상), MD | 갱신 정상 마감일 |
| `lateDueDate` | date | 개국(상), MD | 갱신 과태 마감일 |
| `delegation` | object | 개국(상), MD | 갱신관리 위임 `{ date, company }` |

#### case.pctNationalPhase (PCT만)

| 필드 | 타입 | 설명 |
|---|---|---|
| `koreaDesignated` | boolean | KR 지정 여부 |
| `month20` | object | 20/21개월 마감 국내단계 (화면 Case A) |
| `month30` | object | 30/31개월 마감 국내단계 (화면 Case B) |
| `internationalFee` | object | 국제출원 수수료 납부서 — `dueDate`(납부 마감일), `submittedDate`(납부서 제출일) |
| `entryGuide` | object | 국내단계 진입 안내 (와이엔피 전용 항목) (아래) |

`month20` / `month30` 하위 필드:

| 필드 | 타입 | 설명 |
|---|---|---|
| `designatedCountries` | array | 진입 대상 지정국가 코드. 지정국가 칸에 국가 대신 마감일이 입력된 사건은 `[]` |
| `dueDate` | date | 국내진입 마감일. 마감일 칸이 비어 있고 지정국가 칸에 날짜가 입력된 사건은 그 날짜 |
| `completed` | string | 완료 여부. 값: `Y`, `N`, 미선택 `""` |
| `completedDate` | date | 진입 완료일 |
| `filedCountries` | array | 실제 출원(진입)한 국가코드 |

`entryGuide` 하위 필드:

| 필드 | 타입 | 설명 |
|---|---|---|
| `guideSentDate` | date | 안내발송일 |
| `reminder1SentDate` | date | 리마인드 1차 발송일 |
| `reminder2SentDate` | date | 리마인드 2차 발송일 |
| `inProgress` | boolean \| null | 진행 여부. 미선택 `null` |

#### case.designation (EP·MD·HG)

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `designatedCountries` | array | EP, MD, HG | 지정국가 코드 |
| `subsequentDesignatedCountries` | array | MD | 사후지정 국가 코드. MD 외에는 `[]` |
| `registeredCountries` | array | EP, MD, HG | 등록(보호 확정) 국가 코드. EP는 등록 후 발효국 |
| `abandonedCountries` | array | MD | 포기국가 코드 (와이엔피 전용 항목). 지정국가 중 포기한 국가. MD 외에는 `[]` |

#### case.epProcedure (EP만)

| 필드 | 타입 | 설명 |
|---|---|---|
| `divisional` | object | 분할출원 — `dueDate`(마감일), `filingDate`(출원일), `applicationNumber`(출원번호) |
| `unitaryPatent` | object | 단일특허 — `dueDate`(마감일), `requestedDate`(신청일). **제공하지 않음 — 두 값 모두 항상 `null`** |
| `upc` | object | 통합특허법원(UPC) 관할 — `optOutDate`, `optInDate`. **제공하지 않음 — 두 값 모두 항상 `null`** |

#### case.internationalRegistration (MD·HG)

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `officeReferenceNumber` | string | MD, HG | 특허청 참조번호 |
| `wipoReferenceNumber` | string \| null | HG | WIPO 참조번호 |
| `officeSubmittedDate` | date \| null | HG | 특허청 제출일 |
| `sentToWipoDate` | date \| null | HG | 헤이그(WIPO) 발송일 |
| `amendment` | object \| null | HG | 보정 — `noticeDate`(통지일), `dueDate`(마감일), `submittedDate`(제출일) |

### base — 해외기본 (출원 계획)

해외출원이 속한 해외기본 정보입니다. 모든 사건 종류에 같은 구조로 들어갑니다. 해외기본이 삭제됐거나 연결되지 않은 해외출원은 `outgoingBaseId` 가 `null` 이고 나머지 필드는 빈 값입니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `outgoingBaseId` | integer \| null | 해외기본 식별값 |
| `ourRef` | string | 해외기본 관리번호 |
| `rightType` | string | 권리 |
| `applicationKind` | string | 출원종류. 값: `신규출원`, `중간수임`, `가출원` |
| `fieldClass` | string | 사건 분야 |
| `grade` | string | 사건 등급 |
| `receivedDate` | date | 해외기본 접수일 |
| `staff` | object | 담당자 — `department`, `acceptedBy`(수임자. **제공하지 않음 — 항상 `""`**), `personInCharge1`, `personInCharge2`, `attorney`, `customerContact` |
| `client` | string | 의뢰인 (여러 명이면 `/`로 구분) |
| `applicant` | string | 출원인 (여러 명이면 `/`로 구분) |
| `inventor` | string | 발명자 (여러 명이면 `/`로 구분) |
| `title` | string | 명칭 (국문) |
| `titleEn` | string | 명칭 (영문) |
| `counts` | object | 청구항·명세서 수 — `independentClaims`, `dependentClaims`, `specificationPages`, `drawings` (미입력 `0`) |
| `pct` | object | 국제출원 `{ filingDate, applicationNumber }` |
| `targetCountries` | object | 루트별 진행 예정 국가코드 배열 — `national`(개국), `pct`, `ep`, `madrid`, `hague` |
| `filingCompletedDate` | date | 해외출원 전체 완료일 |
| `status` | object | 현재상태 `{ text, dueDate }`. 값: `출원준비중`, `출원완료`, `포기/취하` |
| `abandonment` | object | 포기 `{ abandonedDate, reason }` |
| `remarks` | string | 비고 |

### parties — 당사자

해외출원 쪽에 등록된 당사자입니다 (해외기본에서 복사된 뒤 각자 수정된 값). 배열은 화면 표시 순서입니다.

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `clients[]` | array | 전체 | 의뢰인 — `name` (영문 명칭은 저장하지 않음) |
| `applicants[]` | array | 전체 | 출원인 — `name` (영문 명칭은 저장하지 않음) |
| `foreignAgent` | string \| null | 개국, EP | 해외대리인. 그 외 사건 종류는 `null` |
| `inventors[]` | array | 개국(특·디), PCT, EP, HG | 발명자 (디자인은 창작자) (아래) |
| `rightHolders[]` | array | 개국, HG | 등록권리자 — `name`, `nameEn`. 입력 칸이 하나라 최대 1건이며 `nameEn` 은 `""` |

#### parties.inventors[]

| 필드 | 타입 | 설명 |
|---|---|---|
| `name` | string | 성명 (국문) |
| `nameEn` | string | 성명 (영문) |
| `nationCode` | string | 국적 (국가코드) |
| `address` | string | 주소 (국문) |
| `addressEn` | string | 주소 (영문) |

### proceedings[] — 진행사항

해외대리인·해외 특허청 통지서 접수부터 보고·지시·제출까지의 흐름입니다. 화면 목록 순서대로 반환합니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `proceedingId` | integer | 진행사항 식별값. 진행사항마다 고유하며 바뀌지 않습니다 |
| `nationCode` | string | 진행 국가 (PCT·EP 등 여러 국가가 얽힌 사건에서 입력) |
| `foreignAgent` | string | 이 건을 처리한 해외대리인 |
| `received.noticeDate` | date | 통지일 |
| `received.receivedDate` | date | 서류 접수일 |
| `received.document` | string | 접수서류명 |
| `received.content` | string | 접수내용 |
| `reporting.receiptReportDueDate` | date | 접수보고 마감일 |
| `reporting.receiptReportDate` | date | 접수보고일 |
| `reporting.receiptReportedBy` | string | 접수보고 담당자 |
| `reporting.reviewDueDate` | date | 검토의견 마감일 |
| `reporting.reviewReportDate` | date | 검토보고일 |
| `reporting.reviewReportedBy` | string | 검토보고 담당자 |
| `reporting.instructionDate` | date | 의뢰인 지시일 |
| `reporting.instruction` | string | 지시내용 |
| `submission.extensionCount` | integer | 기간연장 횟수. 미입력 `0` |
| `submission.dueDate` | date | 서류 마감일 |
| `submission.sentDate` | date | 서류 발송일 (해외대리인에게 송부) |
| `submission.ackReceivedDate` | date | 해외대리인 Ack 접수일 |
| `submission.submittedDate` | date | 서류 제출일 |
| `submission.document` | string | 제출서류명 |
| `submission.target` | string | 제출 대상. 값: `출원인`, `해외대리인`, `특허청`, `지식재산처`, 미선택 `""` |
| `submission.department` | string | 제출 부서 |
| `submission.submittedBy` | string | 제출 담당자 |
| `submission.submissionReportDueDate` | date | 제출보고 마감일 |
| `submission.submissionReportDate` | date | 제출보고일 |
| `submission.submissionReportedBy` | string | 제출보고 담당자 |
| `remarks` | string | 비고 |

### priorities[] — 우선권

| 필드 | 타입 | 설명 |
|---|---|---|
| `nationCode` | string | 우선국 (국가코드) |
| `priorityDate` | date | 우선일 (기초 출원일) |
| `priorityNumber` | string | 우선권 번호 (기초 출원번호). 아직 출원 전이면 `미출원` |
| `claimed` | boolean | 우선권 주장 여부 |
| `domesticOurRef` | string | 기초가 된 국내 사건 관리번호 |
| `wipoDasCode` | string | WIPO 접근코드 (DAS). 없으면 `""` |
| `remarks` | string | 비고 |

### noveltyExceptions[] — 공지예외

| 필드 | 타입 | 설명 |
|---|---|---|
| `disclosureDate` | date | 공개일 (신규성 의제일) |
| `content` | string | 공개 내용 |
| `remarks` | string | 비고 |

### annuityPayments[] — 연차료 납부 내역 (개국(특·디)·EP·HG)

| 필드 | 타입 | 설명 |
|---|---|---|
| `annuityYear` | integer | 납부 차수 |
| `dueDate` | date | 연차료 마감일 |
| `lateDueDate` | date | 연차 과태 마감일 |
| `paymentOrderDate` | date | 납부 지시일 |
| `paidDate` | date | 납부일. 미납이면 `null` |
| `currency` | string | 화폐 단위 (예: `USD`) |
| `fee` | number \| null | 납부액 (`currency` 기준) |
| `remarks` | string | 메모 |

### maintenanceFees[] — 유지비 납부 내역 (개국(특)·EP)

| 필드 | 타입 | 설명 |
|---|---|---|
| `round` | integer | 납부 차수 |
| `dueDate` | date | 납부 마감일 |
| `lateDueDate` | date | 과태 마감일 |
| `paymentOrderDate` | date | 납부 지시일 |
| `paidDate` | date | 납부일 |
| `remarks` | string | 비고 |

### renewals[] — 갱신 이력 (개국(상)·MD)

| 필드 | 타입 | 설명 |
|---|---|---|
| `round` | integer | 갱신 차수 |
| `dueDate` | date | 갱신 마감일 |
| `lateDueDate` | date | 갱신 과태 마감일 |
| `filingDate` | date | 갱신 출원일 |
| `applicationNumber` | string | 갱신 출원번호 |
| `decisionDate` | date | 갱신등록 결정일 |
| `feeDueDate` | date | 갱신등록료 마감일 |
| `registrationDate` | date | 갱신 등록일 |
| `remarks` | string | 비고 |

### idsRecords[] — IDS 관리 (개국)

미국 IDS(정보개시진술서) 제출 대상이 되는 선행문헌·대응출원 발생 내역입니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `nationCode` | string | 발생 국가 |
| `occurredDate` | date | 발생일 |
| `referenceNumber` | string | 발생 번호 (문헌·출원번호) |
| `publicationDate` | date | 공개일 |
| `familyNumber` | string | 영문 패밀리 번호 |
| `receivedDate` | date | 접수일 |
| `sentDate` | date | IDS 발송일 (해외대리인 송부) |
| `dueDate` | date | IDS 제출 마감일 |
| `submittedDate` | date | IDS 제출일 |
| `submittedBy` | string | 제출 담당자 |
| `closed` | boolean | 처리 완료 여부 |
| `remarks` | string | 비고 |

### requiredDocuments[] — 구비서류 (개국·PCT·EP)

| 필드 | 타입 | 설명 |
|---|---|---|
| `document` | string | 구비서류명 (예: `Declaration`) |
| `dueDate` | date | 제출 마감일 |
| `signatureRequestedDate` | date | 서명 요청일 |
| `receivedDate` | date | 서명본 접수일 |
| `sentDate` | date | 해외대리인 발송일 |
| `submittedDate` | date | 제출일 |

### basicApplications[] — 기초출원 (MD만)

마드리드 국제출원의 기초가 된 국내 출원·등록 목록입니다. 특허법인 와이엔피 시스템에는 기초출원 정보가 없어 **마드리드 사건도 항상 `[]`** 입니다. 아래는 배열 항목의 구조입니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `nationCode` | string | 국가코드 |
| `filingDate` | date | 출원일 |
| `applicationNumber` | string | 출원번호 |
| `registrationDate` | date | 등록일 |
| `registrationNumber` | string | 등록번호 |
| `remarks` | string | 비고 |

### researchProjects[] — 연구과제 (PCT만)

국내 사건 조회의 `researchProjects[]` 와 같은 구조입니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `projectUniqueNumber` | string | 과제고유번호 |
| `projectNumber` | string | 과제번호 |
| `ministry` | string | 국가부처명 |
| `managingAgency` | string | 과제관리(전문)기관명 |
| `programName` | string | 연구사업명 |
| `projectTitle` | string | 연구과제명 |
| `contributionRate` | string | 기여율 (`분자/분모`) |
| `leadInstitution` | string | 과제수행기관명 |
| `participatingInstitutions` | string | 참여기관 |
| `period` | object | 연구기간 `{ startDate, endDate }` |
| `totalBudget` | integer \| null | 연구비 총액(원) |
| `remarks` | string | 메모 |

### abstract — 요약서·청구범위·대표도

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `summary` | string \| null | 개국(특·디), PCT, EP | 요약서 본문. 디자인은 디자인 설명 |
| `claims` | string \| null | 개국(특·디), PCT, EP | 청구범위 본문. 디자인은 창작내용 요점 |
| `representativeDrawing.label` | string | 전체 | 대표도 번호 (상표는 표장 이미지) |

### designClassifications[] — 디자인 분류 (개국(디)·HG)

로카르노 류·세분류 단위로 묶어 반환합니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `locarnoClass` | string | 로카르노 국제분류(LOC) 류 (예: `14`) |
| `locarnoSubclass` | string | 로카르노 국제분류(LOC) 세분류 번호 (예: `14-04` 의 `04`) |
| `productNames` | string | 물품명 (국문). 같은 분류의 물품명을 `/`로 연결 |
| `productNamesEn` | string | 물품명 (영문). `/`로 연결 |

### markClassifications[] — 상표 지정상품 (개국(상)·EP·MD)

니스분류 류(Class) 하나가 한 항목이며 류 순서로 반환합니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `classNumber` | string | 상품류 (니스분류) |
| `goodsCount` | integer \| null | 지정상품 수 |
| `goods` | string | 지정상품 (국문) |
| `goodsOriginal` | string | 지정상품 (원어. 영문 또는 기타 언어) |
| `refusedGoods` | string | 부분거절 지정상품 (국문). **제공하지 않음 — 항상 `""`** |
| `refusedGoodsOriginal` | string | 부분거절 지정상품 (원어). **제공하지 않음 — 항상 `""`** |

### memos[] — 메모

사건에 남긴 메모입니다. 사무소 화면에서 쓴 메모와 메모 등록 API(`POST /api/v1/seumip/cases/memos`)로 등록한 메모가 함께 나오며, 등록 순서대로 반환합니다. 메모가 없으면 `[]` 입니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `memoId` | integer | 메모 식별값. 메모마다 고유하며 바뀌지 않습니다 |
| `memoDate` | date | 메모 일자 |
| `title` | string | 제목 |
| `content` | string | 내용 |
| `writtenBy` | string | 작성자 (사무소 직원 이름). 메모 등록 API 로 등록한 메모는 `API` |
| `mustRead` | string | 필독 여부. `Y` / `N` |

---

## 오류 응답

| 상황 | HTTP | 응답 예시 |
|---|---|---|
| 출원일 범위 역전 | 400 | `{ "code": "INVALID_REQUEST", "message": "filingDateRangeValid: filingDateFrom 은 filingDateTo 보다 늦을 수 없습니다." }` |
| 등록일 범위 역전 | 400 | `{ "code": "INVALID_REQUEST", "message": "registrationDateRangeValid: registrationDateFrom 은 registrationDateTo 보다 늦을 수 없습니다." }` |
| 접수일 범위 역전 | 400 | `{ "code": "INVALID_REQUEST", "message": "receivedDateRangeValid: receivedDateFrom 은 receivedDateTo 보다 늦을 수 없습니다." }` |
| `applicationNumber` · `registrationNumber` · `ourRef` · `yourRef` 50자 초과 | 400 | `{ "code": "INVALID_REQUEST", "message": "applicationNumber: ..." }` |
| `rightCategory` 값 오류 | 400 | `{ "code": "INVALID_REQUEST", "message": "rightCategory: patent, utility, design, trademark 중 하나여야 합니다." }` |
| `size` 범위 초과 (예: 100) | 400 | `{ "code": "INVALID_REQUEST", "message": "size: 1 ~ 50 사이여야 합니다." }` |
| 날짜·숫자 형식 오류 (예: `filingDateFrom=2026/01/01`, `page=abc`) | 400 | `{ "code": "INVALID_REQUEST", ... }` |
| 인증 실패 | 401 | |
| 발급받은 키로 호출할 수 없는 경로 | 403 | |
