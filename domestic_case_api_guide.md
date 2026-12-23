# 특허법인 와이엔피 API 가이드 — 국내 사건 조회

국내 특허·실용·디자인·상표 사건을 하나의 목록으로 조회합니다. 외국 출원인이 한국에 출원한 사건(incoming)도 여기에 포함됩니다.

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
GET /api/v1/seumip/cases/domestic
```

모든 조건은 쿼리 파라미터이며 전부 선택입니다. 조건을 여러 개 주면 AND 로 묶입니다.

| 파라미터 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `applicationNumber` | string | — | 출원번호 부분 일치 검색 (최대 50자). 하이픈은 무시합니다 (`10-2026-0031234`, `1020260031234`, `2026003` 모두 같은 사건을 찾음). `%` `_` 도 글자 그대로 찾음 |
| `filingDateFrom` | date `YYYY-MM-DD` | — | 출원일 시작 (해당 일 포함) |
| `filingDateTo` | date `YYYY-MM-DD` | — | 출원일 종료 (해당 일 포함). `filingDateFrom` 보다 앞서면 400 |
| `ourRef` | string | — | 사무소 관리번호(ourRef) 부분 일치 검색 (최대 50자). `%` `_` 도 글자 그대로 찾음 |
| `yourRef` | string | — | 의뢰인 관리번호(yourRef) 부분 일치 검색 (최대 50자). `%` `_` 도 글자 그대로 찾음 |
| `registrationNumber` | string | — | 등록번호 부분 일치 검색 (최대 50자). 출원번호와 같이 하이픈은 무시합니다. `%` `_` 도 글자 그대로 찾음 |
| `registrationDateFrom` | date `YYYY-MM-DD` | — | 등록일 시작 (해당 일 포함) |
| `registrationDateTo` | date `YYYY-MM-DD` | — | 등록일 종료 (해당 일 포함). `registrationDateFrom` 보다 앞서면 400 |
| `receivedDateFrom` | date `YYYY-MM-DD` | — | 사건 접수일 시작 (해당 일 포함) |
| `receivedDateTo` | date `YYYY-MM-DD` | — | 사건 접수일 종료 (해당 일 포함). `receivedDateFrom` 보다 앞서면 400 |
| `rightCategory` | string | — | 권리 그룹. 값: `patent`(특허), `utility`(실용), `design`(디자인), `trademark`(상표·서비스표·업무표장 등 이름에 '표' 가 들어가는 권리 전체). 하나만, 소문자 그대로. |
| `page` | integer | `1` | 페이지 번호 (1 ~ 10000) |
| `size` | integer | `50` | 페이지당 건수 (1 ~ 50) |

- 앞뒤 공백은 무시하고, 값을 비워 보내면(`applicationNumber=`) 해당 조건 없이 조회합니다.
- 출원일 조건을 주면 출원일이 없는(미출원) 사건은 결과에서 빠집니다.

### 정렬

최근 등록한 사건순.

---

## 요청 예시

| 목적 | 요청 |
|---|---|
| 전체 첫 페이지 | `GET /api/v1/seumip/cases/domestic` |
| 상표 사건만 | `GET /api/v1/seumip/cases/domestic?rightCategory=trademark` |
| 출원번호로 찾기 | `GET /api/v1/seumip/cases/domestic?applicationNumber=10-2026-0031234` |
| 등록번호로 찾기 | `GET /api/v1/seumip/cases/domestic?registrationNumber=10-2712345` |
| 2026년 상반기 접수 사건 | `GET /api/v1/seumip/cases/domestic?receivedDateFrom=2026-01-01&receivedDateTo=2026-06-30` |
| 관리번호로 찾기 | `GET /api/v1/seumip/cases/domestic?ourRef=P2026-0123` |
| 2026년 1분기 출원분 | `GET /api/v1/seumip/cases/domestic?filingDateFrom=2026-01-01&filingDateTo=2026-03-31` |
| 2026년 이후 출원분, 20건씩 2페이지 | `GET /api/v1/seumip/cases/domestic?filingDateFrom=2026-01-01&page=2&size=20` |

### curl

```bash
ACCESS_KEY='<발급받은 Access Key>'
SECRET_KEY='<발급받은 Secret Key>'
URI='/api/v1/seumip/cases/domestic?filingDateFrom=2026-01-01&filingDateTo=2026-03-31'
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
          "caseId": 30125,
          "category": "내국",
          "rightType": "특허",
          "rightCategory": "특허",
          "applicationKind": "신규출원",
          "applicationKindEn": "",
          "applicationType": "등록출원",
          "applicationTypeEn": "",
          "grade": "A",
          "status": { "text": "심사청구 마감", "dueDate": "2027-03-15" },
          "references": { "ourRef": "P2026-0123KR", "yourRef": "YR-7781", "applicantRef": "AP-2026-045" },
          "filing": { "filingDueDate": "2026-03-10", "filingDate": "2026-03-04", "applicationNumber": "10-2026-0031234", "...": "..." },
          "staff": { "department": "특허1팀", "acceptedBy": "", "personInCharge1": "이담당", "...": "..." },
          "counts": { "independentClaims": 2, "dependentClaims": 13, "...": "..." },
          "outgoingFiling": {
            "outgoingFilingSixMonthDueDate": "2026-09-04",
            "outgoingFilingOneYearDueDate": "2027-03-04",
            "outgoingFiled": false,
            "filingTiming": "",
            "outgoingFilingDate": null,
            "guide": { "guideSentDate": "2026-06-15", "reminder1SentDate": "2026-09-30", "reminder2SentDate": null, "inProgress": false }
          },
          "publication": { "earlyPublicationRequestedDate": null, "publicationDate": "2027-09-05", "publicationNumber": "10-2027-0123456" },
          "applicationAnnouncement": null,
          "annuity": { "managed": true, "nextAnnuityYear": 4, "...": "..." },
          "renewal": null,
          "abandonment": { "instructedDate": null, "abandonedDate": null, "reason": "" },
          "title": "데이터 처리 장치 및 방법",
          "titleEn": "APPARATUS AND METHOD FOR PROCESSING DATA",
          "...": "..."
        },
        "parties": {
          "nationCode": "",
          "clients": [ { "name": "(주)가나다전자", "nameEn": "" } ],
          "applicants": [ { "name": "(주)가나다전자", "nameEn": "", "patentCustomerNumber": "120123456789", "shareRatio": null } ],
          "inventors": [ { "name": "김발명", "nameEn": "KIM, Balmyeong", "nationCode": "KR", "residenceCode": "", "...": "..." } ],
          "rightHolders": []
        },
        "proceedings": [ { "proceedingId": 88123, "hdrCode": "", "received": { "document": "의견제출통지서", "...": "..." }, "...": "..." } ],
        "annuityPayments": [],
        "noveltyExceptions": [],
        "researchProjects": [],
        "priorities": [ { "nationCode": "US", "priorityDate": "2025-03-10", "priorityNumber": "63/123,456", "...": "..." } ],
        "abstract": { "summary": "본 발명은 …", "claims": "【청구항 1】 …", "representativeDrawing": { "label": "도 1" } },
        "designClassifications": [],
        "markClassifications": [],
        "renewals": [],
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
| 금액 | `null` | 원화 정수 |
| Y/N 선택값 (boolean) | `null` (미선택) | `true` / `false` |
| 해당 권리에 없는 값·객체 | `null` | 아래 적용표 |
| 해당 권리에 없는 배열 | `[]` | 아래 적용표 |

- 키는 값이 없어도 **항상 내려갑니다** (생략되지 않음).
- 상위 객체가 해당 권리에 없으면 객체 전체가 `null` 이고 하위 필드는 나오지 않습니다 (예: 상표 사건의 `case.annuity`).

### 제공하지 않는 항목

아래 필드는 응답에 키는 내려가지만, 특허법인 와이엔피 시스템에서 관리하지 않는 항목이라 **항상 빈 값**입니다.

| 필드 | 항상 내려가는 값 |
|---|---|
| `case.applicationKindEn` | `""` |
| `case.applicationTypeEn` | `""` |
| `case.staff.acceptedBy` | `""` |
| `case.registrationDecision.partialRefusalDate` | `null` |
| `case.registrationDecision.eCertificateRequested` | `false` |
| `parties.nationCode` | `""` |
| `parties.clients[].nameEn` | `""` |
| `parties.applicants[].nameEn` | `""` |
| `parties.inventors[].residenceCode` | `""` |
| `parties.rightHolders[].nameEn` | `""` |
| `annuityPayments[].dueDate` | `null` |
| `designClassifications[].domesticClass` | `""` |
| `designClassifications[].domesticSubclass` | `""` |

### 특허법인 와이엔피 전용 항목

아래 필드는 특허법인 와이엔피 시스템에만 있는 항목이라 표준 응답에 추가로 내려갑니다.

| 필드 | 적용 | 설명 |
|---|---|---|
| `case.outgoingFiling.guide` | 전체 | 해외출원 안내 — 안내발송일·리마인드·진행여부 |

### 권리별 적용표

권리는 `case.rightCategory` 로 구분합니다. 상표에는 `서비스표`·`상표서비스표`·`업무표장`·`단체표장`·`지리단체표장`·`증명표장`·`지리증명표장` 이 포함됩니다 (세부 권리는 `case.rightType`).

O 는 값 제공, `null` / `[]` 는 해당 권리에 없음을 뜻합니다.

| 항목 | 특허·실용 | 디자인 | 상표 |
|---|---|---|---|
| `case.grade` | O | `null` | `null` |
| `case.counts` | O | `null` | `null` |
| `case.domesticPriority` | O | `null` | `null` |
| `case.claimsSubmission` | O | `null` | `null` |
| `case.publication` | O | O | `null` |
| `case.applicationAnnouncement` | `null` | `null` | O |
| `case.annuity` | O | O | `null` |
| `case.renewal` | `null` | `null` | O |
| `case.titleProposed`, `case.titleOther` | O | O | `null` |
| `parties.inventors` | O | O (창작자) | `[]` |
| `annuityPayments` | O | O | `[]` |
| `noveltyExceptions` | O | O | `[]` |
| `researchProjects` | O | O | `[]` |
| `abstract.summary`, `abstract.claims` | O | O | `null` |
| `designClassifications` | `[]` | O | `[]` |
| `markClassifications` | `[]` | `[]` | O |
| `renewals` | `[]` | `[]` | O |

객체 안의 일부 필드만 권리에 따라 `null` 인 경우는 각 표의 **적용** 열을 보세요 (`전체` = 모든 권리, `특·실` = 특허·실용, `특·실·디` = 상표 제외, `디·상` = 디자인·상표, `디` / `상` = 디자인만 / 상표만).

### 최상위 (`data`)

| 필드 | 타입 | 설명 |
|---|---|---|
| `pagination.page` | integer | 현재 페이지 번호 (1부터) |
| `pagination.size` | integer | 페이지당 건수 |
| `pagination.totalCount` | integer | 조회 조건에 맞는 전체 사건 건수 |
| `pagination.totalPages` | integer | 전체 페이지 수 (`totalCount ÷ size` 올림). 결과가 없으면 `0` |
| `count` | integer | 이번 응답에 담긴 사건 건수 (`items` 길이) |
| `items[]` | array | 사건 목록 |

### items[]

| 필드 | 타입 | 설명 |
|---|---|---|
| `case` | object | 사건 기본 정보 |
| `parties` | object | 의뢰인·출원인·발명자·등록권리자 |
| `proceedings[]` | array | 진행사항 (통지서 접수 → 보고·지시 → 제출) |
| `annuityPayments[]` | array | 연차료 납부 내역. 상표는 `[]` |
| `noveltyExceptions[]` | array | 공지예외. 상표는 `[]` |
| `researchProjects[]` | array | 국가연구개발 과제. 상표는 `[]` |
| `priorities[]` | array | 우선권 |
| `abstract` | object | 요약서·청구범위·대표도 |
| `designClassifications[]` | array | 디자인 대상물품. 디자인 외에는 `[]` |
| `markClassifications[]` | array | 상표 지정상품. 상표 외에는 `[]` |
| `renewals[]` | array | 상표 갱신 이력. 상표 외에는 `[]` |
| `memos[]` | array | 사건 메모 (아래) |

### case — 사건 기본 정보

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `caseId` | integer | 전체 | 사건 식별값. 사건마다 고유하며 바뀌지 않습니다 |
| `category` | string | 전체 | 구분. 값: `내국`(국내 출원인), `외국`(해외 출원인, incoming) |
| `rightType` | string | 전체 | 세부 권리. 예: `특허`, `실용`, `디자인`, `상표`, `서비스표` |
| `rightCategory` | string | 전체 | 권리 그룹. 값: `특허`, `실용`, `디자인`, `상표` |
| `applicationKind` | string | 전체 | 출원종류. 값: `신규출원`, `가출원`, `중간수임`, `PCT국내` |
| `applicationKindEn` | string | 전체 | 출원종류 영문. **제공하지 않음 — 항상 `""`** |
| `applicationType` | string | 전체 | 출원구분. 예: `등록출원`, `분할출원`, `변경출원`, `우선권출원` (디자인은 `심사단독`, `무심사단독` 등, 상표는 `갱신출원` 등) |
| `applicationTypeEn` | string | 전체 | 출원구분 영문. **제공하지 않음 — 항상 `""`** |
| `grade` | string \| null | 특·실 | 사건 등급. 사무소 코드관리 값 |
| `status` | object | 전체 | 현재상태 — `text`(상태명, 예: `심사청구 마감`, `등록결정`, `포기/취하`), `dueDate`(현재상태 마감일) |
| `references` | object | 전체 | 관리번호 — `ourRef`(사무소), `yourRef`(의뢰인), `applicantRef`(출원인) |
| `intake` | object | 전체 | 접수·초안 (아래) |
| `filing` | object | 전체 | 출원 정보 (아래) |
| `staff` | object | 전체 | 담당자 (아래) |
| `counts` | object \| null | 특·실 | 청구항·명세서 수 (아래) |
| `relatedApplications` | object | 전체 | 관련 출원 (아래) |
| `outgoingFiling` | object | 전체 | 이 사건을 기초로 한 해외출원과 해외출원 안내 (아래) |
| `domesticPriority` | object \| null | 특·실 | 국내우선권 — `claimed`(주장 여부), `priorityClaimDueDate`(주장 마감일), `priorityClaimDate`(주장일) |
| `claimsSubmission` | object \| null | 특·실 | 청구범위 제출 유예 출원의 청구범위 제출 — `noticeDate`, `dueDate`, `submittedDate` |
| `examination` | object | 전체 | 심사청구·우선심사 (아래) |
| `publication` | object \| null | 특·실·디 | 출원공개 — `earlyPublicationRequestedDate`(조기공개 신청일), `publicationDate`, `publicationNumber` |
| `applicationAnnouncement` | object \| null | 상 | 출원공고 — `decisionDate`(공고 결정일), `announcementDate`, `announcementNumber` |
| `registrationDecision` | object | 전체 | 등록결정·등록료 (아래) |
| `registration` | object | 전체 | 등록 정보 (아래) |
| `annuity` | object \| null | 특·실·디 | 연차관리 (아래) |
| `renewal` | object \| null | 상 | 상표 갱신관리 (아래) |
| `abandonment` | object | 전체 | 포기/취하 — `instructedDate`(지시일), `abandonedDate`(포기/취하일), `reason`(내용) |
| `title` | string | 전체 | 명칭 (국문). 디자인은 대상물품 명칭, 상표는 표장 |
| `titleEn` | string | 전체 | 명칭 (영문) |
| `titleProposed` | string \| null | 특·실·디 | 제안 명칭 (발명·고안 신고 시 명칭) |
| `titleOther` | string \| null | 특·실·디 | 기타 언어 명칭 |
| `remarks` | string | 전체 | 비고 |

#### case.intake

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `inventionReportDate` | date \| null | 특·실 | 발명신고일 (실용은 고안신고일) |
| `receivedDate` | date | 전체 | 사건 접수일 |
| `draftDueDate` | date | 전체 | 명세서 초안 마감일 |
| `draftSentDate` | date | 전체 | 명세서 초안 발송일 |
| `filingOrderDate` | date | 전체 | 출원지시일 |

#### case.filing

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `filingDueDate` | date | 전체 | 출원마감일 |
| `filingDate` | date | 전체 | 출원일 |
| `applicationNumber` | string | 전체 | 출원번호 |
| `powerOfAttorneySubmitted` | boolean | 전체 | 위임장 제출 여부 |
| `markSearched` | boolean | 상 | 상표조사 여부 |
| `partialDesign` | boolean | 디 | 부분디자인 여부 |
| `wipoDasCode` | string \| null | 특·실·디 | WIPO 접근코드 (DAS) |
| `language` | string \| null | 특·실 | 출원언어. 값: `국어`, `외국어`, 미선택 `""` |
| `translationDueDate` | date \| null | 특·실 | 번역문 제출 마감일 (외국어 출원) |
| `translationSubmittedDate` | date \| null | 특·실 | 번역문 제출일 |

#### case.staff

| 필드 | 타입 | 설명 |
|---|---|---|
| `department` | string | 담당 부서 |
| `acceptedBy` | string | 수임자. **제공하지 않음 — 항상 `""`** |
| `personInCharge1` | string | 담당자 1 |
| `personInCharge2` | string | 담당자 2 |
| `attorney` | string | 담당 변리사 |
| `customerContact` | string | 의뢰인(고객) 측 담당자 |

#### case.counts (특허·실용만)

| 필드 | 타입 | 설명 |
|---|---|---|
| `independentClaims` | integer | 독립항 수. 미입력 `0` |
| `dependentClaims` | integer | 종속항 수. 미입력 `0` |
| `specificationPages` | integer | 명세서 면수. 미입력 `0` |
| `figureSheets` | integer | 도면 장수. 미입력 `0` |
| `drawings` | integer | 도면 수. 미입력 `0` |
| `finalClaims` | string | 최종 청구항 수 (자유 입력) |

#### case.relatedApplications

출원은 `{ filingDate, applicationNumber }`, 등록은 `{ registrationDate, registrationNumber }` 입니다.

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `firstFiling` | object \| null | 특·실 | 최초출원 |
| `original` | object | 전체 | 원출원 (분할·분리·변경출원의 기초 출원) |
| `refiling` | object | 전체 | 재출원 |
| `originalRegistration` | object \| null | 디·상 | 원등록 `{ registrationDate, registrationNumber }` |
| `pct` | object \| null | 특·실 | 국제출원 (PCT국내 사건) |

#### case.outgoingFiling

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `outgoingFilingSixMonthDueDate` | date | 전체 | 해외출원 6개월 마감일 |
| `outgoingFilingOneYearDueDate` | date \| null | 특·실 | 해외출원 1년 마감일 (파리조약 우선권 기한) |
| `outgoingFiled` | boolean | 전체 | 해외출원 진행 여부 |
| `filingTiming` | string | 전체 | 해외출원 시기. 값: `동시`, `추후`. `outgoingFiled` 가 `true` 가 아니면 `""` |
| `outgoingFilingDate` | date | 전체 | 해외출원일 |
| `guide` | object | 전체 | 해외출원 안내 (와이엔피 전용 항목) (아래) |

`guide` 하위 필드:

| 필드 | 타입 | 설명 |
|---|---|---|
| `guideSentDate` | date | 해외출원 안내발송일 |
| `reminder1SentDate` | date | 리마인드 1차 발송일 |
| `reminder2SentDate` | date | 리마인드 2차 발송일 |
| `inProgress` | boolean \| null | 진행 여부. 미선택 `null` |

#### case.examination

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `requestDueDate` | date \| null | 특·실 | 심사청구 마감일 |
| `requestedDate` | date \| null | 특·실 | 심사청구일 |
| `priorityExamRequestedDate` | date | 전체 | 우선심사 신청일 |
| `priorityExamDecisionDate` | date | 전체 | 우선심사 결정일 |

#### case.registrationDecision

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `decisionDate` | date | 전체 | 등록결정일 |
| `decisionReceivedDate` | date | 전체 | 등록결정서 접수일 |
| `feeDueDate` | date | 전체 | 등록료 정상 납부 마감일 |
| `feeLateDueDate` | date \| null | 특·실·디 | 등록료 과태 납부 마감일 |
| `reductionRate` | integer \| null | 특·실·디 | 등록료 감면율(%). 감면 없음 `0` |
| `feeExtensionDate` | date \| null | 상 | 등록료 납부 기간연장일 |
| `feePaymentYears` | integer \| null | 상 | 등록료 납부년수. 값: `5`, `10` |
| `partialRefusalDate` | date \| null | 상 | 부분 거절결정일. **제공하지 않음 — 항상 `null`** |
| `eCertificateRequested` | boolean | 전체 | 전자등록증 신청 여부. **제공하지 않음 — 항상 `false`** |

#### case.registration

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `registrationDate` | date | 전체 | 등록일 |
| `registrationNumber` | string | 전체 | 등록번호 |
| `announcementDate` | date | 전체 | 등록공고일 |
| `announcementNumber` | string | 전체 | 등록공고번호 |
| `classification` | string \| null | 특·실·디 | 분류. 특허·실용은 IPC, 디자인은 물품류 |
| `ptaDays` | integer \| null | 특·실·디 | 존속기간 연장일수 (PTA). 미입력 `0` |
| `termExpiryDate` | date \| null | 특·실·디 | 권리존속기간 만료일 |

#### case.annuity (특허·실용·디자인만)

| 필드 | 타입 | 설명 |
|---|---|---|
| `managed` | boolean | 연차료 관리 여부 |
| `nextAnnuityYear` | integer \| null | 다음 납부할 연차 |
| `reductionRate` | integer \| null | 연차료 감면율(%). 없음은 `null` |
| `regular` | object | 정상 납부 `{ dueDate, fee }` — `fee` 는 예상 납부액(원) |
| `late` | object | 과태 납부 (최대 6개월 추가납부) `{ dueDate, fee }` |
| `restoration` | object | 회복 납부 `{ dueDate, fee }` |
| `delegation` | object | 연차관리 위임 `{ date, company }` |

#### case.renewal (상표만)

| 필드 | 타입 | 설명 |
|---|---|---|
| `managed` | boolean | 갱신관리 여부 |
| `nextRound` | integer \| null | 차기 갱신 차수 |
| `dueDate` | date | 갱신 마감일 |
| `lateDueDate` | date | 갱신 과태 마감일 |
| `fee` | integer \| null | 갱신등록료(원) |
| `lateFee` | integer \| null | 갱신 과태료(원) |
| `delegation` | object | 갱신 위임 `{ date, company }` |

### parties — 당사자

배열은 화면 등록 순서입니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `nationCode` | string | 사건 국가코드. **제공하지 않음 — 항상 `""`** |
| `clients[]` | array | 의뢰인 — `name`, `nameEn`(**제공하지 않음 — 항상 `""`**) |
| `applicants[]` | array | 출원인 (아래) |
| `inventors[]` | array | 발명자 (실용은 고안자, 디자인은 창작자). 상표는 `[]` (아래) |
| `rightHolders[]` | array | 등록권리자 — `name`, `nameEn`(**제공하지 않음 — 항상 `""`**) |

#### parties.applicants[]

| 필드 | 타입 | 설명 |
|---|---|---|
| `name` | string | 명칭 (국문) |
| `nameEn` | string | 명칭 (영문). **제공하지 않음 — 항상 `""`** |
| `patentCustomerNumber` | string | 특허고객번호 |
| `shareRatio` | string \| null | 지분율 (예: `1/2`). 기재가 없으면 `null` |

#### parties.inventors[]

| 필드 | 타입 | 설명 |
|---|---|---|
| `name` | string | 성명 (국문) |
| `nameEn` | string | 성명 (영문) |
| `nationCode` | string | 국적 (국가코드) |
| `residenceCode` | string | 거주국 (국가코드). **제공하지 않음 — 항상 `""`** |
| `address` | string | 주소 (국문) |
| `addressEn` | string | 주소 (영문) |

### proceedings[] — 진행사항

특허청 통지서 접수부터 보고·지시·제출까지 한 건의 흐름입니다. 화면 목록 순서대로 반환합니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `proceedingId` | integer | 진행사항 식별값. 진행사항마다 고유하며 바뀌지 않습니다 |
| `hdrCode` | string | 특허청 발송코드 (HDR). 전자 접수된 서류에만 있음 |
| `received.noticeDate` | date | 통지일 |
| `received.receivedDate` | date | 서류 접수일 |
| `received.document` | string | 접수서류명 |
| `received.examiner` | string | 심사관 |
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
| `submission.dueDate` | date | 서류 제출 마감일 |
| `submission.submittedDate` | date | 서류 제출일 |
| `submission.document` | string | 제출서류명 |
| `submission.target` | string | 제출 대상. 값: `출원인`, `해외대리인`, `특허청`, `지식재산처`, 미선택 `""` |
| `submission.department` | string | 제출 부서 |
| `submission.submittedBy` | string | 제출 담당자 |
| `submission.submissionReportDueDate` | date | 제출보고 마감일 |
| `submission.submissionReportDate` | date | 제출보고일 |
| `submission.submissionReportedBy` | string | 제출보고 담당자 |
| `remarks` | string | 비고 |

### annuityPayments[] — 연차료 납부 내역 (특허·실용·디자인)

| 필드 | 타입 | 설명 |
|---|---|---|
| `annuityYear` | integer | 납부 차수 (연차) |
| `dueDate` | date | 연차료 마감일. **제공하지 않음 — 항상 `null`** |
| `paidDate` | date | 납부일. 미납이면 `null` |
| `fee` | integer \| null | 납부액(원) |
| `reductionRate` | integer | 감면율(%). 감면 없음 `0` |
| `remarks` | string | 비고 |

### noveltyExceptions[] — 공지예외 (특허·실용·디자인)

| 필드 | 타입 | 설명 |
|---|---|---|
| `disclosureDate` | date | 공개일 (발명이 공개된 날) |
| `submissionDueDate` | date | 증명서류 제출 마감일 |
| `submittedDate` | date | 증명서류 제출일 |
| `content` | string | 공지예외 주장 내용 |
| `remarks` | string | 비고 |

### researchProjects[] — 연구과제 (특허·실용·디자인)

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

### priorities[] — 우선권

| 필드 | 타입 | 설명 |
|---|---|---|
| `nationCode` | string | 우선권 국가코드 |
| `priorityDate` | date | 우선일 (기초 출원일) |
| `priorityNumber` | string | 우선권 번호 (기초 출원번호) |
| `wipoDasCode` | string | WIPO 접근코드 (DAS) |
| `receivedDate` | date | 우선권 서류 접수일 |
| `submissionDueDate` | date | 우선권 증명서류 제출 마감일 |
| `submittedDate` | date | 우선권 증명서류 제출일 |
| `remarks` | string | 비고 |

### abstract — 요약서·청구범위·대표도

| 필드 | 타입 | 적용 | 설명 |
|---|---|---|---|
| `summary` | string \| null | 특·실·디 | 요약서 본문. 디자인은 디자인 설명 |
| `claims` | string \| null | 특·실·디 | 청구범위 본문. 디자인은 창작내용 요점 |
| `representativeDrawing.label` | string | 전체 | 대표도 번호 (상표는 표장 이미지) |

### designClassifications[] — 디자인 대상물품 (디자인만)

로카르노 국제분류(LOC) 류·세분류 단위로 묶어 반환합니다. 국내분류(LUC)는 관리하지 않아 항상 `""` 입니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `domesticClass` | string | 국내분류(LUC) 류. **제공하지 않음 — 항상 `""`** |
| `domesticSubclass` | string | 국내분류(LUC) 세분류. **제공하지 않음 — 항상 `""`** |
| `locarnoClass` | string | 로카르노 국제분류(LOC) 류 |
| `locarnoSubclass` | string | 로카르노 국제분류(LOC) 세분류 번호 (예: `14-04` 의 `04`) |
| `productNames` | string | 물품명 (국문). 같은 분류의 물품명을 `/`로 연결 |
| `productNamesEn` | string | 물품명 (영문). `/`로 연결 |

### markClassifications[] — 상표 지정상품 (상표만)

니스분류 류(Class) 하나가 한 항목이며 류 순서로 반환합니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `classNumber` | string | 상품류 (니스분류) |
| `goodsCount` | integer \| null | 지정상품 수 |
| `goods` | string | 지정상품 (국문) |
| `goodsOriginal` | string | 지정상품 (원어. 영문 또는 기타 언어) |

### renewals[] — 상표 갱신 이력 (상표만)

| 필드 | 타입 | 설명 |
|---|---|---|
| `round` | integer | 갱신 차수 |
| `paymentType` | string | 납부 구분. 값: `1~5년납`, `6~10년납`, `1~10년납` |
| `filingDate` | date | 갱신 출원일/신청일 |
| `applicationNumber` | string | 갱신 출원번호 |
| `registrationDate` | date | 갱신 등록일/납부일 |
| `fee` | integer \| null | 납부금액(원) |
| `remarks` | string | 비고 |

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
