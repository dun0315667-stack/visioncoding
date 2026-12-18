# STS 실습 가이드 — 코드 추적 & 커버리지

> 폰으로 이 파일 보면서 STS에서 바로 따라하기
> 각 세션 30~40분 분량. 완료하면 체크(x) 표시

---

## 세션 1: STS 검색 도구 익히기 (기초)

### 1-1. 파일 검색 (Ctrl+Shift+R)
- [ ] `Ctrl+Shift+R` 누르기
- [ ] `fcccb1300` 입력 → 나오는 파일 목록 확인
- [ ] `fctcb1100` 입력 → tC, tS 파일 구분 확인
- [ ] `fcmam0106` 입력 → sC 파일 열기
- [ ] 와일드카드: `*0106*` 입력 → 관련 파일 전부 나오는지 확인

### 1-2. 텍스트 전체 검색 (Ctrl+H)
- [ ] `Ctrl+H` → File Search 탭 선택
- [ ] "jonCls" 검색 → Containing text에 입력
- [ ] File name patterns: `*.java` (자바만)
- [ ] Search 클릭 → 결과에서 **put/set하는 곳** 메모
- [ ] "ln_rq_job_c" 검색 → 같은 방식으로 **세팅하는 곳** 메모
- [ ] "FCT000002" 검색 → 에러코드가 정의된 위치 확인

### 1-3. 현재 파일 내 검색 (Ctrl+F)
- [ ] fcccb1300tS.java 열기
- [ ] `Ctrl+F` → "updtLoanData" 검색 → 메서드 위치로 이동
- [ ] `Ctrl+F` → "reqLoanExec" 검색 → 메서드 위치로 이동
- [ ] `Ctrl+F` → "brpgUrl" 검색 → 어디서 세팅하는지 확인

### 1-4. 메서드 목록 보기 (Ctrl+O)
- [ ] fcccb1300tS.java 열린 상태에서 `Ctrl+O`
- [ ] 나오는 메서드 목록 읽기: 각 이름으로 기능 추측해보기
  - updtLoanData = ?
  - setCoocon106Api = ?
  - reqLoanExec = ?
  - reqLoanCancel = ?
- [ ] fctcb1100tS.java 열고 `Ctrl+O` → 메서드 목록 확인

**세션 1 완료 기준**: 4가지 검색(Ctrl+Shift+R, Ctrl+H, Ctrl+F, Ctrl+O)을 망설임 없이 사용 가능

---

## 세션 2: Call Hierarchy — 호출 체인 따라가기

### 2-1. 기본 사용법
- [ ] fctcb1100tS.java 열기
- [ ] `reqLoanLimitTc` 메서드명 위에 커서 놓기
- [ ] `Ctrl+Alt+H` 누르기 → Call Hierarchy 뷰 열림
- [ ] 결과에서 "이 메서드를 호출하는 곳" 확인
- [ ] 호출자 클릭 → 해당 코드로 이동
- [ ] `Alt+←` → 원래 위치로 돌아오기

### 2-2. MCI 가심사요청 체인 추적
아래 체인을 Call Hierarchy로 직접 따라가며 확인:

```
시작: fctcb1101tS.callBusinessMciEai
  ↑ 누가 호출? → Ctrl+Alt+H
     → fctcb1100tS.reqLoanLimitTc (jonCls="5" 분기 안)
        ↑ 누가 호출?
           → fcccb1100tS.execute()
              ↑ 누가 호출?
                 → fcccb1100tC (CM 컨트롤러)
```

- [ ] fctcb1101tS 열기 → callBusinessMciEai에 `Ctrl+Alt+H`
- [ ] 호출자(fctcb1100tS) 확인 → 클릭해서 이동
- [ ] fctcb1100tS에서 reqLoanLimitTc에 `Ctrl+Alt+H`
- [ ] 호출자(fcccb1100tS) 확인 → 클릭해서 이동
- [ ] fcccb1100tS에서 execute()에 `Ctrl+Alt+H`
- [ ] 최종 호출자(fcccb1100tC) 확인
- [ ] **종이에 체인을 그려보기** (파일명 + 메서드명 + 화살표)

### 2-3. 대출신청접수 체인 추적
```
시작: fctcb1300tS (TI 서비스)
  ↑ 누가 호출?
     → fcccb1300tS (CM 서비스)
        ↑ 누가 호출?
           → fcccb1300tC (CM 컨트롤러)
```

- [ ] fctcb1300tS 열기 → 메인 메서드에 `Ctrl+Alt+H`
- [ ] 체인 끝까지 따라가기
- [ ] 종이에 그려보기

### 2-4. References — 변수 사용처 찾기
- [ ] fctcb1100tS.java 열기
- [ ] `jonCls` 변수 위에 커서 → `Ctrl+Shift+G`
- [ ] 이 변수가 사용되는 모든 곳 결과 확인
- [ ] 결과에서 **값을 세팅하는 곳**(= 왼쪽)과 **읽는 곳**(= 오른쪽) 구분

**세션 2 완료 기준**: Call Hierarchy로 3단계 이상 호출 체인을 혼자 따라갈 수 있음

---

## 세션 3: 컨트롤러 ↔ JSP 연결 찾기

### 3-1. 컨트롤러에서 JSP 찾기
- [ ] fcccb1300tC.java 열기
- [ ] 클래스 상단의 `@RequestMapping` 또는 서비스ID 매핑 확인
- [ ] 확인한 URL/서비스ID 메모 (예: fcccb1300)
- [ ] `Ctrl+H` → 파일 유형 `*.jsp,*.js` → 메모한 값 검색
- [ ] 검색 결과에서 JSP 파일 확인 → 열어보기

### 3-2. JSP에서 컨트롤러 찾기 (역방향)
- [ ] 찾은 JSP 파일 열기
- [ ] `Ctrl+F` → "fg.sf.exec" 검색
- [ ] fg.sf.exec 뒤의 서비스ID 확인 (예: "fcccb1300.reqLoanExec")
- [ ] 서비스ID에서 컨트롤러명 추출 → 해당 컨트롤러 열기
- [ ] 컨트롤러에서 → 서비스 호출 확인 (어떤 sS 메서드를 부르는지)

### 3-3. resultMap 응답 구조 이해
- [ ] 컨트롤러에서 `return resultMap` 하는 메서드 찾기
- [ ] resultMap에 어떤 키/값을 put하는지 확인
- [ ] JSP에서 그 키를 어떻게 받아 쓰는지 확인 (콜백 함수 안)

```
[컨트롤러]                    [JSP]
resultMap.put("brpgUrl", url)  →  function(result) { result.brpgUrl }
resultMap.put("result", "00000")  →  if(result.result == "00000")
```

- [ ] 실제 코드에서 이 패턴 3개 이상 찾아보기

### 3-4. 커버리지 연결
- [ ] 위에서 찾은 JSP가 어떤 화면인지 파악 (타이틀, 화면 구조)
- [ ] 그 화면을 dev에서 열면 어떤 컨트롤러 메서드가 실행되는지 정리
- [ ] **"이 화면 → 이 메서드"** 매핑표 종이에 작성

**세션 3 완료 기준**: JSP ↔ 컨트롤러 연결을 양방향으로 찾을 수 있음

---

## 세션 4: 데이터 흐름 추적 — 값이 어디서 오는가

### 4-1. 파라미터 origin 추적 연습
대상: `fctcb1100tS.java`의 `jonCls`

- [ ] `String jonCls = TIUtil.safeTrim(mapIn, "jonCls")` 찾기
- [ ] 질문: mapIn은 어디서 왔나? → 메서드 파라미터 확인
- [ ] 질문: 이 메서드를 호출하는 곳에서 mapIn에 뭘 넣었나? → Call Hierarchy
- [ ] 호출자로 이동 → mapIn 생성/세팅 코드 찾기
- [ ] **값의 경로를 메모**: [???] → mapIn.put("jonCls", ???) → TIUtil.safeTrim → jonCls

### 4-2. 값의 5가지 출처 구분 연습
fctcb1100tS.java에서 아래 변수들의 출처를 각각 찾아봐:

| 변수 | 출처 찾기 |
|------|----------|
| jonCls | [ ] 세션? 요청? DB? 설정? 외부? |
| aflcnC | [ ] 세션? 요청? DB? 설정? 외부? |
| cusno | [ ] 세션? 요청? DB? 설정? 외부? |

- [ ] 각 변수에 `Ctrl+Shift+G` → 세팅하는 곳 찾기
- [ ] 출처 구분 기준:
  - `session.getAttribute` / `dataMap.getin` → 세션
  - `request.getParameter` / Ajax 파라미터 → 화면 입력
  - DAO 호출 결과 → DB 조회
  - `getEffcCore` / `@Value` → 설정 파일
  - MCI/API 응답 → 외부 시스템

### 4-3. SQL까지 따라가기
- [ ] fctcb1100tS에서 DAO 호출하는 코드 찾기 (예: xxxD.selectXxx)
- [ ] DAO 파일 열기 → 메서드 확인
- [ ] 해당 SQL ID로 `*_sql.xml` 검색 (`Ctrl+H` → `*.xml`)
- [ ] SQL 쿼리 확인 → 어떤 테이블에서 어떤 컬럼을 가져오는지
- [ ] **전체 경로 메모**:
  ```
  [JSP 화면] → [컨트롤러] → [서비스] → [DAO] → [SQL] → [테이블.컬럼]
  ```

### 4-4. jonCls / lnRqJobC 미제 사건 도전
이건 시간 여유 있을 때 도전:

- [ ] `Ctrl+H` → "ln_rq_job_c" → 전체 프로젝트 → 결과 전부 메모
- [ ] 그 중 **= (대입)** 있는 줄만 골라내기 → 최초 세팅 위치
- [ ] `Ctrl+H` → "jonCls" → put 또는 = 있는 줄만 골라내기
- [ ] CM에서 TI로 호출하는 지점(fcccb1100tS → fctcb1100tS) 찾기
- [ ] 그 호출 코드에서 mapIn에 "jonCls" 키로 put하는 곳이 있는지 확인
- [ ] **찾으면 대성공. 못 찾으면 "여기까지 확인했다" 메모**

**세션 4 완료 기준**: 변수의 출처를 5가지 중 하나로 분류할 수 있음

---

## 세션 5: 커버리지 실전 — 빨간 줄 초록으로

### 5-1. 포탈 + STS + dev 3화면 세팅
- [ ] 왼쪽: 커버리지 포탈 (16.24.117.168:28080)
- [ ] 오른쪽: STS
- [ ] 브라우저 탭: dev PT 28800

### 5-2. 파일 선택 → 빨간 메서드 파악
- [ ] 배포리스트에서 네가 수정한 파일 1개 선택
- [ ] 포탈에서 파일 검색 → 커버리지 % 확인
- [ ] 빨간(0%) 메서드 목록 메모
- [ ] 각 메서드 이름으로 기능 추측

### 5-3. 시나리오 역추적
빨간 메서드 1개 골라서:

- [ ] STS에서 해당 메서드 열기
- [ ] `Ctrl+Alt+H` → 호출자 확인
- [ ] 호출자 → 컨트롤러까지 따라가기
- [ ] 컨트롤러 서비스ID → JSP 검색 (`Ctrl+H` → `*.jsp,*.js`)
- [ ] 해당 JSP가 어떤 화면인지 파악

### 5-4. 시나리오 실행 → 결과 확인
- [ ] dev에서 해당 화면 접속
- [ ] 빨간 메서드가 타는 동작 실행 (버튼 클릭, 화면 진입 등)
- [ ] 포탈에서 재확인 → 빨간 줄 초록 전환 확인
- [ ] 성공하면 다음 빨간 메서드로 반복

### 5-5. 못 태우는 건 분류
태울 수 없는 메서드는 사유 정리:

| 분류 | 대응 |
|------|------|
| 역거래/외부 의존 | PL에게 보고 |
| 테스트 데이터 없음 | 사유 메모 |
| 환경 제약 (MT 전용) | 폰으로 시도 |
| 인증 문제 | 다른 아이디 시도 |

**세션 5 완료 기준**: "빨간 메서드 → 시나리오 찾기 → 실행 → 초록" 사이클을 혼자 완주

---

## 세션 6: 환경/설정 파일 이해

### 6-1. build.gradle 읽기
- [ ] `Ctrl+Shift+R` → `build.gradle` 열기
- [ ] `dependencies` 블록 찾기 → 어떤 라이브러리 쓰는지 확인
- [ ] `implementation`, `compileOnly`, `testImplementation` 차이 이해
  - implementation = 실행 시 필요
  - compileOnly = 컴파일만 필요 (Lombok 등)
  - testImplementation = 테스트에서만 필요

### 6-2. application.yml 구조 파악
- [ ] `application.yml` 열기
- [ ] `spring.profiles` 확인 → 어떤 프로파일들이 있는지
- [ ] DB 연결 정보 구조 확인 (datasource)
- [ ] `application-dev.yml` vs `application-local.yml` 비교

### 6-3. common_ti_config.yml 확인
- [ ] `common_ti_config.yml` 열기
- [ ] 네가 추가한 `aflcnC: "fco0001": PD301` 매핑 찾기
- [ ] 코드에서 이 값을 읽는 곳 찾기: `Ctrl+H` → "getEffcCore"
- [ ] **설정값 → 코드 사용처** 연결 이해

### 6-4. WebSecurityConfig 읽기
- [ ] `WebSecurityConfig.java` 열기
- [ ] `permitAll()` 있는 URL 패턴 확인 → 인증 없이 접근 가능한 경로
- [ ] `authenticated()` 패턴 확인 → 로그인 필요한 경로
- [ ] 필터 체인 구조 파악 (어떤 순서로 체크하는지)

**세션 6 완료 기준**: 설정 파일이 코드에서 어떻게 사용되는지 연결할 수 있음

---

## 세션 7: JSP→JS 변수 전달 & 환경별 URL 분기 (팀장 다운로드 코드)

> 실제 커밋된 코드: fcmam0100r.jsp (메인 화면) mvDownLoad 함수
> 패턴: 서버 설정값 → JSP EL → JS 변수 → OS/앱타입 분기 → 외부 URL 호출

### 7-1. 전체 구조 파악

이 코드의 흐름:
```
[yml 설정파일]                     [JSP (서버사이드)]              [JS (클라이언트)]
MAIN_ANDROID_A=https://...  →  SpringContext.getProperty  →  ${MAIN_ANDROID_A}  →  mvDownLoad('A')
MAIN_IOS_S=https://...      →  <c:set var=.../>           →  ${MAIN_IOS_S}      →  mvDownLoad('S')
```

- [ ] fcmam0100r.jsp 열기 (`Ctrl+Shift+R`)
- [ ] `Ctrl+F` → "mvDownLoad" 검색 → 함수 위치 확인
- [ ] `Ctrl+F` → "MAIN_ANDROID" 검색 → JSP 상단의 `<c:set>` 태그 위치 확인
- [ ] 질문: `<c:set var="devOs" value="${RESULT_MAP.get('devOs')}"/>` — devOs는 어디서 오는가?

### 7-2. JSP 변수 선언부 분석

```jsp
<%-- 서버 설정에서 URL 가져오기 --%>
<c:set var="devOs" value="${RESULT_MAP.get('devOs')}"/>
<c:set var="MAIN_ANDROID_A" value="${SpringContext.getProperty('MAIN_ANDROID_A')}"/>
<c:set var="MAIN_ANDROID_S" value="${SpringContext.getProperty('MAIN_ANDROID_S')}"/>
<c:set var="MAIN_IOS_A" value="${SpringContext.getProperty('MAIN_IOS_A')}"/>
<c:set var="MAIN_IOS_S" value="${SpringContext.getProperty('MAIN_IOS_S')}"/>
```

- [ ] 각 변수의 출처 구분:
  - `devOs` → RESULT_MAP = 컨트롤러가 put한 값 (고객 디바이스 OS)
  - `MAIN_ANDROID_A` → SpringContext.getProperty = **yml 설정파일** 값
- [ ] `Ctrl+H` → "MAIN_ANDROID_A" → `*.yml,*.properties` → 어떤 설정파일에 정의됐는지 찾기
- [ ] 환경별(local/dev/run) 값이 다른지 확인 → **같은 키, 다른 값** 패턴 이해

### 7-3. HTML 버튼 ↔ JS 함수 연결

```html
<button class="btn-app-download ico-smart"
        aria-label="NH스마트뱅킹 다운로드"
        onclick="mvDownLoad('S')">다운로드</button>

<button class="btn-app-download ico-allone"
        aria-label="NHallone 다운로드"
        onclick="mvDownLoad('A')">다운로드</button>
```

- [ ] 'S' = 스마트뱅킹, 'A' = 올원뱅크 — appGbn 파라미터로 구분
- [ ] aria-label이 각 버튼마다 다른 이유 → 접근성 (스크린리더 구분용)
- [ ] onclick에서 JS 함수 직접 호출 — fg.sf.exec 패턴 아님 (외부 URL 단순 이동)

### 7-4. JS 함수 — OS + 앱타입 이중 분기

```javascript
function mvDownLoad(appGbn){
    var devOs = '${devOs}';  // ← JSP EL이 서버에서 치환됨
    if(devOs == "Android"){
        if(appGbn == "A"){ openWebPage('${MAIN_ANDROID_A}',function(ret){}); }
        else if(appGbn == "S"){ openWebPage('${MAIN_ANDROID_S}',function(ret){}); }
    } else if(devOs == "iOS"){
        if(appGbn == "A"){ openWebPage('${MAIN_IOS_A}',function(ret){}); }
        else if(appGbn == "S"){ openWebPage('${MAIN_IOS_S}',function(ret){}); }
    }
}
```

- [ ] `var devOs = '${devOs}'` — 이 줄이 **서버에서** 실행되면 `var devOs = 'Android'`로 치환됨
- [ ] 브라우저 소스보기(F12)에서 확인하면 이미 값이 들어가 있음
- [ ] `openWebPage` — 농협 프레임워크 함수, 외부 URL을 여는 공통 함수
- [ ] 질문: PC(PT)에서 이 함수 실행하면? → devOs가 Android/iOS 아니면 아무 동작 안 함

### 7-5. 핵심 패턴 정리 & 응용 연습

**패턴**: yml → SpringContext.getProperty → JSP `<c:set>` → JS `'${변수}'` → 분기 로직

- [ ] 이 패턴을 쓰는 다른 코드 찾기: `Ctrl+H` → "SpringContext.getProperty" → `*.jsp`
- [ ] getNhbUrl("03","11")과 비교: 같은 목적(환경별 URL), 다른 방식(JS 내 호출 vs JSP EL)
- [ ] ti_config.yml의 URL 매핑과 비교: `J011.URL.03.11` = getNhbUrl이 읽는 키

**쓰임 비교표**:
| 방식 | 코드 | 언제 쓰나 |
|------|------|----------|
| SpringContext.getProperty | `${SpringContext.getProperty('KEY')}` | 단순 값 1개 (URL, 플래그) |
| getNhbUrl | `getNhbUrl("03","11")` | TI config yml 계층 구조에서 꺼낼 때 |
| getEffcCore | `TIUtil.getEffcCore("aflcnC", value)` | TI 서비스 안에서 yml 매핑 읽을 때 |

- [ ] 위 3가지 방식 각각 실제 코드에서 1개씩 찾아보기

**세션 7 완료 기준**: JSP EL로 서버 값이 JS에 전달되는 구조를 설명할 수 있고, 환경별 URL 분기 패턴을 이해함

---

## 세션 8: MCI 전문 필드 세팅 경로 추적 & 접근성 ARIA 속성

### 8-1. MCI 전문의 두 가지 세팅 경로

MCI 전문은 **바디(setMciBody)**와 **공통헤더(setApiBody)** 두 곳에서 필드가 세팅됨.
같은 데이터(예: 주민번호)도 필드명이 다르게 들어감:

| 구분 | 메서드 | 파일 | 주민번호 필드명 |
|------|--------|------|---------------|
| 바디 | setMciBody | fctcb1101tS.java | pwize_tr_rlno (encrytedRlno) |
| 공통헤더 | setApiBody | fctcb1101tS.java | cusPwizeRlno (map101의 "RRNo") |

- [ ] fctcb1101tS.java에서 `setMciBody` 메서드 찾기 → 어떤 필드를 세팅하는지 목록화
- [ ] 같은 파일에서 `setApiBody` 메서드 찾기 → 어떤 필드를 세팅하는지 목록화
- [ ] 두 메서드가 겹치는 데이터(주민번호, 고객명 등)를 확인

**핵심**: 하나만 수정하면 다른 쪽이 덮어쓸 수 있음. 디버깅 시 콘솔에 찍히는 필드명이 어느 경로인지 먼저 확인

### 8-2. SQL에서 NULL 분기 처리 (NVL, CASE WHEN)

스크래핑 성공/실패를 Java if/else가 아닌 **SQL에서 처리**하는 패턴:

```sql
-- LEFT OUTER JOIN: 홈텍스 데이터 없으면 H 컬럼 전부 NULL
FROM 비교신청관리 R
LEFT OUTER JOIN 홈텍스사업자 H ON R.키 = H.키

-- NVL: NULL이면 기본값
NVL(H.COMM_BZMN_YN, 'N')  -- 스크래핑 실패 시 'N'

-- CASE WHEN: 조건별 치환
CASE WHEN H.NTS_BZCC IS NOT NULL 
     THEN H.NTS_BZCC              -- 스크래핑 성공: 원본값
     ELSE CASE R.BZMN_BZCC        -- 스크래핑 실패: 직접입력값 치환
          WHEN '1' THEN '369908'
          WHEN '2' THEN '523999'
          END
END
```

- [ ] fctcb01_sql.xml에서 ps111 쿼리 찾기 → LEFT OUTER JOIN 구조 확인
- [ ] NVL과 CASE WHEN이 각각 어떤 상황에 적합한지 구분

**핵심**: Java 분기 vs SQL 분기 — 쿼리 하나로 해결 가능하면 SQL이 깔끔. Java if/else 구조를 안 건드려도 됨

### 8-3. 웹 접근성 ARIA 속성 정리

| 속성 | 역할 | 사용법 |
|------|------|--------|
| aria-label | 요소에 직접 텍스트 삽입 | `aria-label="개인정보 동의 펼치기"` |
| aria-describedby | 다른 요소의 id 참조 | `aria-describedby="agChk3"` → id="agChk3"인 요소 텍스트를 읽음 |
| aria-expanded | 접힘/펼침 상태 | `aria-expanded="false"` → 스크린리더가 "접힘" 읽음 |
| role="button" | 비버튼 요소를 버튼으로 | `<div role="button">` → 스크린리더가 "버튼"으로 인식 |

- [ ] DevTools → Accessibility 탭에서 요소 선택 → ARIA 속성 확인해보기
- [ ] `<span class="blind">숨긴 텍스트</span>` → 화면에 안 보이지만 스크린리더가 읽음

**함수 간 변수 스코프 주의**:
```javascript
// agInputDom 함수 안
function agInputDom(ag) {
    var sqno = ag.STLT_EXPS_SQNO;  // 이 함수 안에서만 유효
    // id="agChk" + sqno
}

// renderDivFormAccordionDom 함수 안
function renderDivFormAccordionDom(ag) {
    // sqno 쓰면 → undefined 에러 → 렌더링 전체 멈춤!
    // ag.STLT_EXPS_SQNO 써야 함
}
```

- [ ] JSP에서 동적 HTML 생성하는 함수 찾아서, 다른 함수의 변수를 참조하고 있지 않은지 확인

**세션 8 완료 기준**: MCI 전문의 바디/헤더 이중 세팅 구조를 이해하고, SQL NULL 분기와 ARIA 속성 사용법을 설명할 수 있음

---

## 세션 9: JavaScript DOM 셀렉터 검증 & 팝업 포커스 제어

### 9-1. DOM 셀렉터를 확실하게 잡는 방법

코드에 셀렉터를 넣기 전에 **반드시 콘솔에서 검증**해야 한다. 추측으로 넣으면 null이거나 엉뚱한 요소에 걸린다.

**단계별 검증 프로세스:**

```
Step 1: F12 → Elements 탭에서 대상 요소 선택
        하단 breadcrumb에서 부모→자식 구조 확인
        예: html > body > div#FCCOP0120Pmodal.slide > div.modal-window

Step 2: 콘솔에서 querySelector로 실제 리턴 확인
        document.querySelector('#FCCOP0120Pmodal .modal-window')
        → null이면 셀렉터 틀린 것. 다시 확인

Step 3: querySelectorAll로 고유성 검증
        document.querySelectorAll('.modal-window').length
        → 1이면 안전, 2이상이면 더 좁혀야 함

Step 4: 부모 클래스 조합으로 좁히기
        document.querySelector('.slide .modal-window')
        → 특정 팝업만 잡히면 확정
```

- [ ] 아무 페이지에서 F12 열고 요소 하나 선택 → breadcrumb 읽기
- [ ] 콘솔에서 `document.querySelector('.클래스명')` 직접 쳐보기 — 요소 나오면 마우스 올려서 하이라이트 확인
- [ ] `document.querySelectorAll('.클래스명').length` 로 페이지에 몇 개 있는지 확인

**핵심**: breadcrumb에서 보인 id나 클래스가 실제 querySelector에서 null 나올 수 있다. 팝업처럼 동적으로 생성되는 요소는 **열린 상태에서** 콘솔 검증해야 한다.

### 9-2. tabindex와 focus() — 포커스 제어 기초

```javascript
// tabindex 종류
tabindex="0"   // Tab 키 순서에 포함 (자연 순서)
tabindex="-1"  // Tab으로는 안 가지만, JS .focus()로는 갈 수 있음
tabindex="1+"  // 강제 순서 지정 (비추천 — 접근성 혼란)
```

div, span 같은 비포커스 요소는 기본적으로 focus()가 안 먹는다.
`tabindex="-1"`을 추가하면 JS에서 `.focus()` 호출 가능해짐.

```html
<!-- 변경 전: focus 불가 -->
<div class="modal-window">

<!-- 변경 후: JS focus 가능 -->
<div class="modal-window" tabindex="-1">
```

- [ ] 콘솔에서 `document.querySelector('.modal-window').focus()` 쳐보기 — tabindex 없으면 포커스 안 잡힘
- [ ] tabindex="-1" 추가 후 다시 `.focus()` → Accessibility 탭에서 포커스 확인

### 9-3. setTimeout — 왜 필요한가

```javascript
fcPop.modalOpen('FCCOP0120P', {}, function() {
    // 이 콜백은 팝업 열기 시작 후 실행됨
    // 하지만 DOM이 완전히 렌더링되기 전일 수 있음
    
    window.setTimeout(function(){
        var el = document.querySelector('.slide .modal-window');
        if(el) {
            el.focus();  // DOM 준비된 후 포커스
        }
    }, 100);  // 100ms 대기
}, this);
```

**왜 setTimeout을 쓰는가:**
- `modalOpen` 콜백이 실행되는 시점에 팝업 DOM이 아직 화면에 없을 수 있음
- 특히 CSS 애니메이션(slide)이 있으면 요소는 있지만 위치/크기가 0일 수 있음
- 100ms 정도 기다리면 애니메이션 시작 후 포커스 가능

**주의**: setTimeout의 숫자(100)는 보장이 아니라 "대략 이 정도 후"라는 의미. 팝업이 느리면 200으로 올려볼 것.

- [ ] setTimeout 없이 바로 `.focus()` 해보기 → 포커스 안 잡히면 타이밍 문제
- [ ] 100ms → 200ms → 300ms 늘려가면서 어디서 잡히는지 확인

### 9-4. 콜백 함수 — 세 번째 파라미터

```javascript
// fcPop.modalOpen의 파라미터 구조:
fcPop.modalOpen(
    'FCCOP0120P',     // 1번째: 팝업 ID (JSP 파일명)
    {},                // 2번째: 전달할 데이터
    function() { },    // 3번째: 콜백 — 팝업 열린 후 실행할 코드
    this               // 4번째: 컨텍스트
);

// () => {} 도 같은 의미 (화살표 함수)
// 빈 콜백 = 아무것도 안 하겠다는 뜻
// 여기에 코드를 넣으면 팝업 열린 후 자동 실행
```

**콜백이란**: "이 작업 끝나면 이 함수 실행해줘"라는 예약.
공통 함수(`fcPop.modalOpen`)를 수정하지 않고도, 콜백 안에서 추가 동작(포커스 이동 등)을 넣을 수 있다.

- [ ] 기존 코드에서 `() => {}`를 `function(){ console.log('팝업 열림'); }`으로 바꿔서 콘솔 출력 확인
- [ ] `function()` 안에 여러 줄 코드 넣어보기 (console.log + alert 등)

### 9-5. 실전 적용 — 공유하기 팝업 포커스 이동

**최종 코드 (fcmap0100r.jsp):**
```javascript
$("#share").on("click", function(){
    common_showInitLodingBar()
    fcPop.modalOpen('FCCOP0120P', {}, function() {
        window.setTimeout(function(){
            var el = document.querySelector('.slide .modal-window');
            if(el) {
                el.focus();
            }
        }, 100);
    }, this);
});
```

**FCCOP0120P.jsp:**
```html
<div class="modal-window" tabindex="-1">
```

**적용 후 검증 방법:**
1. 팝업 열기
2. F12 → Elements에서 `.modal-window` 선택
3. Accessibility 탭 확인 → Focused: true 여부
4. Tab 키 눌러보기 → 팝업 안에서 순서대로 이동하는지

**세션 9 완료 기준**: querySelector 콘솔 검증을 습관화하고, tabindex/focus/setTimeout/콜백 각각의 역할을 설명할 수 있음

---

## 진행 체크리스트

| 세션 | 주제 | 상태 | 완료일 |
|------|------|------|--------|
| 1 | STS 검색 도구 | [ ] | |
| 2 | Call Hierarchy | [ ] | |
| 3 | 컨트롤러↔JSP | [ ] | |
| 4 | 데이터 흐름 추적 | [ ] | |
| 5 | 커버리지 실전 | [ ] | |
| 6 | 환경/설정 파일 | [ ] | |
| 7 | JSP→JS 변수 전달 & URL 분기 | [ ] | |
| 8 | MCI 필드 세팅 경로 & ARIA 속성 | [ ] | |
| 9 | DOM 셀렉터 검증 & 팝업 포커스 제어 | [ ] | |
| 10 | JavaScript 기초 — 함수 선언, 화살표 함수, 문법 에러 | [ ] | |
| 11 | Git 실수 복구 — reset, revert, force push | [ ] | |

---

## 세션 10: JavaScript 기초 — 함수 3가지 형태 & 실수 패턴

### 10-1. 함수 선언 3가지 방식

JavaScript에서 함수를 만드는 방법이 3가지 있다. 섞어 쓰면 문법 에러 난다.

```javascript
// 1. 함수 선언문 (function declaration)
function sayHello() {
    console.log('안녕');
}

// 2. 함수 표현식 (function expression) — 변수에 담기
var sayHello = function() {
    console.log('안녕');
};

// 3. 화살표 함수 (arrow function) — ES6
var sayHello = () => {
    console.log('안녕');
};
```

**절대 섞지 마:**
```javascript
// 이거 문법 에러!
function() => {  }   // function이랑 => 같이 쓰면 안 됨
```

- [ ] F12 콘솔에서 세 가지 방식으로 함수 만들어보기
- [ ] `function() => {}` 쳐보기 → `SyntaxError` 확인

### 10-2. 화살표 함수 vs 일반 함수 — 언제 뭘 쓰나

```javascript
// 이 두 개는 거의 같다:
fcPop.modalOpen('FCCOP0120P', {}, () => {}, this);
fcPop.modalOpen('FCCOP0120P', {}, function() {}, this);

// 차이점: this 바인딩
// 화살표 함수: 바깥 this를 그대로 씀
// 일반 함수: 자기만의 this를 가짐
```

**실무 규칙**: 농협 코드에서는 대부분 `function()` 쓰고 있음. 기존 코드 스타일 따라가는 게 안전. 콜백에 코드를 넣어야 할 때는 `function() {}` 쓰기.

```javascript
// 빈 콜백 (아무것도 안 함)
() => {}              // OK
function() {}         // OK

// 코드 넣을 때
function() {          // 이걸 쓰기
    // 여기에 코드
}
```

- [ ] 기존 프로젝트 코드에서 `() =>` 검색해보기 — 어디서 쓰는지 확인
- [ ] 같은 파일에서 `function(` 검색 — 어느 쪽이 더 많은지 비교

### 10-3. 콜백 안에 코드 넣기 — 중괄호/괄호/세미콜론 짝 맞추기

콜백에 코드를 넣을 때 가장 흔한 실수는 **닫는 괄호 짝이 안 맞는 것**:

```javascript
// 원본 — 빈 콜백
fcPop.modalOpen('FCCOP0120P', {}, () => {}, this);
//                                 ↑    ↑
//                              여기가 콜백 시작/끝

// 수정 — 코드 넣기
fcPop.modalOpen('FCCOP0120P', {}, function() {
    // 여기에 코드
    window.setTimeout(function(){
        var el = document.querySelector('.slide .modal-window');
        if(el) {
            el.focus();
        }
    }, 100);                          // setTimeout 닫기: )
}, this);                             // modalOpen 닫기: )
//↑ 이 콤마 빠뜨리면 에러
```

**짝 맞추기 방법:**
```
fcPop.modalOpen(          ← 열기 1
    'FCCOP0120P',
    {},
    function() {          ← 열기 2 (콜백 함수)
        setTimeout(       ← 열기 3
            function(){   ← 열기 4
                ...
            }             ← 닫기 4
        , 100);           ← 닫기 3 + 세미콜론
    }                     ← 닫기 2
, this);                  ← 닫기 1 + 세미콜론
```

- [ ] 위 코드를 보고 열기/닫기 번호를 손으로 매겨보기
- [ ] STS에서 괄호 위에 커서 놓으면 짝이 하이라이트됨 — 확인해보기

### 10-4. JS 문법 에러의 파급력

```
JS 파일 하나에 문법 에러 1개
→ 파일 전체 로드 실패 (파싱 에러)
→ 이 파일의 모든 함수 undefined
→ 다른 곳에서 이 함수 호출 시 ReferenceError
→ 페이지 전체 멈춤
```

**오늘 겪은 사례:**
```
fcmap0100r.jsp에서 function() => {} 문법 에러
→ 파일 전체 파싱 실패
→ productDetail 함수도 undefined
→ 콘솔: "Uncaught ReferenceError: productDetail is not defined"
→ 페이지 멈춤 (로딩바도 안 닫힘)
```

**디버깅 순서:**
1. 콘솔에 빨간 에러 확인
2. `SyntaxError` 보이면 → 문법 에러 (괄호/중괄호/세미콜론/function 키워드)
3. `ReferenceError: xxx is not defined` 보이면 → xxx가 있는 파일에서 문법 에러 찾기
4. 에러 메시지의 파일명:줄번호 클릭 → 해당 위치 확인

- [ ] 일부러 JS에 `function() => {}` 넣어보고 콘솔 에러 확인 (로컬에서)
- [ ] 에러 메시지의 파일명:줄번호 클릭해서 이동해보기

### 10-5. var, let, const — 변수 선언

```javascript
// var: 함수 스코프 (오래된 방식, 농협 코드 대부분 이거)
var el = document.querySelector('.modal-window');

// let: 블록 스코프 (ES6, 재할당 가능)
let count = 0;
count = 1;  // OK

// const: 블록 스코프 (ES6, 재할당 불가)
const name = '곤';
name = '다른이름';  // 에러!
```

**실무 규칙**: 농협 기존 코드가 `var` 쓰면 `var`로 맞추기. 새 코드에서는 `let`/`const`가 더 안전하지만, 같은 파일 스타일 따라가는 게 우선.

- [ ] 콘솔에서 `var a = 1; var a = 2;` → 에러 안 남 (var 재선언 허용)
- [ ] 콘솔에서 `let b = 1; let b = 2;` → 에러 남 (let 재선언 불가)
- [ ] 콘솔에서 `const c = 1; c = 2;` → 에러 확인

**세션 10 완료 기준**: function/화살표 함수 차이를 설명할 수 있고, 콜백에 코드를 넣을 때 괄호 짝을 스스로 맞출 수 있으며, 문법 에러가 파일 전체를 죽이는 구조를 이해함

---

## 세션 11: Git 실수 복구 — reset, revert, force push

### 11-1. 상황: 잘못된 브랜치 병합

```
feature/channel 브랜치에서 작업 중
→ 실수로 다른 브랜치를 병합 (SourceTree에서 클릭 실수)
→ 53개 커밋이 내 브랜치에 추가됨
→ 아직 push 안 한 상태
```

### 11-2. 해결: git reset --hard (푸시 전 전용)

```bash
# 잘못된 시도: HEAD~1 → 병합 커밋 1개만 되돌림, 53개 커밋은 그대로
git reset --hard HEAD~1

# 올바른 해결: 리모트 원래 위치로 완전 복원
git reset --hard origin/feature/channel
```

**핵심 차이:**
| 명령어 | 의미 | 결과 |
|--------|------|------|
| `HEAD~1` | 현재에서 커밋 1개 뒤로 | 병합 커밋만 취소, 가져온 53개는 남음 |
| `origin/브랜치명` | 리모트 상태 그대로 | 완전히 원래 상태로 복원 |

**reset --hard가 안전한 조건**: 아직 push 안 했을 때만. push 후에는 다른 사람 작업에 영향.

### 11-3. 푸시 후 실수 복구: git revert

```bash
# 병합 커밋을 되돌리는 새 커밋 생성
git revert -m 1 <병합커밋해시>

# -m 1 = "첫 번째 부모(내 브랜치)를 기준으로 되돌려라"
# 새 커밋이 생성됨 → 이력에 "되돌렸다"는 기록 남음
# 그 후 정상적으로 push
git push
```

**reset vs revert 비교:**
| | git reset --hard | git revert |
|---|---|---|
| 동작 | 커밋 자체를 삭제 | 되돌리는 새 커밋 생성 |
| 이력 | 삭제됨 (없었던 일) | 남음 (실수+복구 둘 다 기록) |
| push 전 | O 안전 | O 안전 |
| push 후 | X 위험 (force push 필요) | O 안전 |
| 다른 사람 영향 | force push 시 충돌 위험 | 없음 |

### 11-4. force push — 왜 위험한가

```bash
git push --force  # 절대 함부로 쓰지 마
```

- 리모트 이력을 내 로컬로 덮어씀
- 다른 사람이 이미 pull 했으면 → 그 사람 로컬과 리모트가 불일치 → 충돌
- 특히 `main`, `master`, `develop` 같은 공유 브랜치에서 절대 금지
- 혼자 쓰는 feature 브랜치에서만 신중하게 사용

### 11-5. 실전 판단 플로우

```
실수로 병합/커밋함
  ├─ push 안 했다 → git reset --hard origin/브랜치명 (깔끔 복원)
  └─ push 했다
       ├─ 아무도 안 받았다 → git revert -m 1 해시 → push (안전)
       ├─ 누가 받았다 → git revert -m 1 해시 → push (안전, 이력 남음)
       └─ force push? → 최후의 수단, 팀 전원 동의 필요
```

- [ ] SourceTree에서 `origin/feature/channel` 태그 위치 확인하는 법 익히기
- [ ] `git log --oneline -5`로 현재 위치와 origin 위치 비교하기
- [ ] `git status`에서 "ahead by N commits" 메시지 의미 이해하기

**세션 11 완료 기준**: 푸시 전/후에 따라 reset과 revert를 올바르게 선택할 수 있고, force push의 위험성을 설명할 수 있음

---

## 메모 공간

### 세션 1 메모
```
(검색 결과, 발견한 것 여기에 적기)


```

### 세션 2 메모
```
(호출 체인 그림 여기에 적기)


```

### 세션 3 메모
```
(JSP↔컨트롤러 매핑표 여기에 적기)


```

### 세션 4 메모
```
(변수 출처 추적 결과 여기에 적기)
jonCls 세팅 위치:
lnRqJobC 세팅 위치:
변환 지점:

```

### 세션 5 메모
```
(커버리지 결과 여기에 적기)
파일명 | 메서드 | 전 | 후 | 사유
-------|--------|----|----|-----


```

### 세션 6 메모
```
(설정 파일에서 발견한 것 여기에 적기)


```

### 세션 7 메모
```
(mvDownLoad 관련 발견한 것 여기에 적기)
SpringContext.getProperty 키 위치:
devOs 출처:
openWebPage vs fg.sf.exec 차이:

```

---

## 세션 8: 접근성 — 팝업 포커스 이동 패턴

### 수정 대상 2가지
1. 팝업 JSP의 `.modal-window` div에 `tabindex="-1"` 추가
2. focus 코드 추가 (위치는 케이스에 따라 다름)

### focus 코드 넣는 위치 판단

| 케이스 | focus 넣는 곳 | 이유 |
|---|---|---|
| 팝업 열리면 콘텐츠 바로 있음 | 호출 JSP의 `modalOpen` 콜백 | 콜백 시점에 DOM 준비됨 |
| 팝업 안에서 ajax로 콘텐츠 로드 | 팝업 JSP의 ajax success 콜백 | 콘텐츠 로드 후에야 focus 의미 있음 |

- "호출 JSP" = 팝업을 여는 버튼/함수가 있는 파일 (예: fcmap0100r.jsp → 공유하기 팝업 호출)
- "팝업 JSP" = 열리는 팝업 파일 자체 (예: fccop0120p.jsp)

### 코드 패턴

**패턴 A — 호출 쪽 (modalOpen 콜백):**
```javascript
fcPop.modalOpen('팝업ID', {}, function() {
    window.setTimeout(function(){
        var el = document.querySelector('#팝업ID .modal-window');
        if(el) { el.focus(); }
    }, 100);
}, this);
```

**패턴 B — 팝업 내부 (ajax success):**
```javascript
success: function(html) {
    $('#타겟ID').html(html);
    common_closeInitLodingBar();
    setTimeout(function() {
        $('#타겟ID').focus();
    }, 300);
}
```

### 셀렉터 규칙
- `.slide .modal-window` 쓰면 안 됨 → 퍼블이 HTML 구조 바꾸면 null 리턴
- `#팝업ID .modal-window` 사용 → ID 기반이라 구조 변경에 안전
- `.modal-window`만 쓰면 페이지에 여러 개 있을 수 있음 → 반드시 부모 ID로 특정

### 콘솔 확인 방법 (팝업 연 후 F12)
```javascript
// 1. 포커스 위치 확인
document.activeElement
// → .modal-window 나오면 성공, <body>나 버튼이면 실패

// 2. tabindex 있는지
document.querySelector('#팝업ID .modal-window').getAttribute('tabindex')
// → "-1" 나오면 OK, null이면 미적용

// 3. 셀렉터가 맞는지
document.querySelector('#팝업ID .modal-window')
// → 요소 나오면 OK, null이면 ID 오타 또는 클래스 없음

// 4. .modal-window 몇 개인지 (셀렉터 고유성 검증)
document.querySelectorAll('.modal-window').length
// → 2개 이상이면 반드시 #팝업ID 붙여서 특정
```

### 적용 완료 목록
| 팝업 | 팝업 JSP | 호출 JSP | 패턴 | 날짜 |
|---|---|---|---|---|
| 공유하기 (PT) | FCCOP0120P.jsp | fcmap0100r.jsp | A | 11/11 |
| 약관동의 (PT) | FCAGP0101P.jsp | 약관 화면 | A | 11/12 |
| 통신사선택 (PT) | FCCOP1500P.jsp | — | A (initPage) | 11/12 |
| 공유하기 (MT) | fccop0120p.jsp | fcmap0100r.jsp | A | 11/17 |
| 약관상세 (MT) | fcagm0103p.jsp | (자체 ajax) | B | 11/17 |

### 세션 8 메모
```
(접근성 PDF 보면서 추가 대상 팝업 여기에 적기)
팝업명 | 팝업 JSP | 호출 JSP | 패턴A/B | 완료여부
-------|----------|----------|---------|--------


```

---

## 세션 12: JSP 폼 검증 — errorConfig, checkRequiredFields, lfPreSubmit

### 12-1. 문제 상황

fccrm0400r.jsp (본인인증 화면)에서 PL이 발견한 버그:
- 인증번호 6자리 입력 후 약관동의를 풀거나 이름/주민번호/휴대폰번호를 변경해도 "다음" 버튼으로 넘어감
- 원인: `lfPreSubmit()`이 `attcNum` 비었는지만 체크하고 다른 필수값 재검증 안 함

### 12-2. checkRequiredFields 함수 구조

```javascript
function checkRequiredFields(isAuthRequest) {
    var isValid = true;
    var $firstError = null;

    // step1 안의 data-required="true"이면서 disabled 아닌 요소 순회
    $('#step1').find('[data-required="true"]:not(:disabled)').each(function() {
        var $el = $(this);
        if($el.is(':checkbox')) {
            if(!$el.is(':checked')) { isValid = false; }
        } else {
            if(!$el.val()) { isValid = false; }
        }
        if(!isValid && !$firstError) { $firstError = $el; }
    });

    if(!isValid && $firstError) {
        var id = '#' + $firstError.attr('id');
        var config = errorConfig[id];
        fcPop.modalAlertOpen('안내', config.message, '확인');
        // action이 있으면 trigger
        $firstError.trigger(config.action);  // ← action 없으면 trigger(undefined) → TypeError
    }
    return isValid;
}
```

**핵심 포인트:**
- `[data-required="true"]:not(:disabled)` — HTML 속성 기반으로 필수값 대상 결정
- 첫 번째 에러만 팝업 표시 (`$firstError`)
- `errorConfig` 객체에서 에러 메시지와 액션 매핑

### 12-3. errorConfig — action 속성의 역할

```javascript
var errorConfig = {
    '#agCheckAll': {
        message: '약관을 동의해 주세요.',
        action: 'focus'      // ← 이게 중요
    },
    '#userName': {
        message: '이름을 입력해 주세요.',
        action: 'focus'
    },
    '#frrNo': {
        message: '주민번호를 입력해 주세요.',
        action: 'click'      // 키패드 열기
    }
    // ...
};
```

**action 속성이 없으면 생기는 문제:**
```
checkRequiredFields → $firstError.trigger(config.action)
                    → $firstError.trigger(undefined)
                    → TypeError: "Cannot convert undefined or null to object at hasOwnProperty"
                    → 오버레이(배경 딤) 깨짐
```

**action 종류별 동작:**
| action | 동작 | 적합한 대상 |
|--------|------|------------|
| `'focus'` | 포커스만 이동, 값 변경 없음 | 체크박스, 일반 input |
| `'click'` | 클릭 이벤트 발생 → 키패드 열림 | 커스텀 키패드 필드 |

**체크박스에 'click' 쓰면 안 되는 이유:** 팝업 확인 → trigger('click') → 체크박스 자동 체크됨 → 사용자가 동의하지 않았는데 체크됨

### 12-4. lfPreSubmit — 검증 순서

```javascript
function lfPreSubmit() {
    if(currentStep === "STEP1") {
        // 1. 인증번호 비었으면 리턴 (다음 버튼 무반응)
        if($("#attcNum").val() === '') {
            return;
        }
        // 2. 필수값 체크 (약관, 이름, 주민번호, 휴대폰 등)
        if(!checkRequiredFields(true)) {
            return;
        }
        // 3. 모두 통과 → 제출
        setTimeout(() => {
            if(!goneNext) lfSubmit();
        }, 500);
    } else {
        createMemberAndLogin();
    }
}
```

**setTimeout 주의:**
- `setTimeout`이 한번 걸리면 `return`으로 취소 불가
- 모든 체크 로직은 반드시 `setTimeout` **위에** 위치해야 함
- 아래에 넣으면: 팝업은 뜨지만 500ms 후 lfSubmit 실행됨

### 12-5. 인증 후 필드 변경 방지 — 두 가지 접근법

**방법 A: 값 비교 (window.verifiedData) — 실패한 접근**
```javascript
// 인증 성공 시 저장
window.verifiedData = { userName: ..., frrNo: ..., ... };
// lfPreSubmit에서 현재값과 비교
if(현재값 !== verifiedData) { 팝업; return; }
```
- 문제: 커스텀 키패드가 값 세팅 시 미묘한 포맷 차이 발생
- 같은 데이터 입력해도 비교 실패 (공백, 포맷)
- 페이지 새로고침 후 정상 플로우에서도 오탐

**방법 B: attcNum 초기화 — 채택한 접근**
```javascript
// 페이지 로드 시 이벤트 바인딩
$(function() {
    // 일반 input 필드
    $("#userName, #phoneBack").on("input", function() {
        $("#attcNum").val('');
    });
    // 셀렉트
    $("#carrier").on("change", function() {
        $("#attcNum").val('');
    });
    // 키패드 필드 (input 이벤트 먹는지 테스트 필요)
    $("#frrNo, #rrrNoFirstValue").on("input change", function() {
        $("#attcNum").val('');
    });
});
```
- 필드 변경 → attcNum 비워짐 → lfPreSubmit 첫줄에서 차단
- 새 팝업/플래그/값비교 불필요
- 키패드 필드는 input 이벤트 작동 여부 확인 필요

### 12-6. fcPop.modalAlertOpen 호출 방식

```javascript
// 3파라미터: 단순 알림 (콜백 없음)
fcPop.modalAlertOpen('안내', '메시지', '확인');

// 4파라미터: 확인 누른 후 콜백 실행
fcPop.modalAlertOpen('안내', '메시지', '확인', function() {
    // 확인 버튼 후 실행할 코드
});
```

### 12-7. 본인인증 필수값 체크 (별도 함수)

checkRequiredFields와 별도로, 인증 요청/검증 함수에 인라인 필수값 체크가 존재:
```javascript
// 인증 전용 5필드 체크 (checkRequiredFields 미사용)
if(!$("#userName").val().trim() ||
   !($("#frrNo").val() && $("#rrrNoFirstValue").val()) ||
   !$("#carrierTxt").text() ||
   !$("#phoneBack").val()) {
    // 비어있는 첫 필드에 focus/click
    return;
}
```
- checkRequiredFields를 안 쓰는 이유: 이 시점에서 attcNum이 아직 비어있어서 불필요한 에러가 걸림
- **같은 함수라도 호출 시점(타이밍)에 따라 적절한 검증 방식이 다르다**

**세션 12 완료 기준**: errorConfig의 action 속성 역할, checkRequiredFields 동작 원리, lfPreSubmit 검증 순서, setTimeout 위치의 중요성을 설명할 수 있음

---

## 세션 13: 거래제한예약(40) 테스트 절차

> 목표: dev 배포 후 거래제한예약 40번이 정상 동작하는지 검증

### 사전 확인 — DB 데이터 존재 여부

**1단계: 관리자팀이 40번 데이터를 등록했는지 확인**
```sql
-- 거래제한예약 마스터 테이블
SELECT TR_LIM_SONO, TR_LIM_DSC, TR_LIM_ST_DTM, TR_LIM_ED_DTM, TR_LIM_RSNCTT, DEL_YN
FROM TB_EF_FC_CM_TRLIM
WHERE TR_LIM_DSC = '40'
  AND DEL_YN = 'N';
```
- 결과가 없으면 → 관리자팀에 40번 등록 요청 필요
- 결과가 있으면 → TR_LIM_ST_DTM ~ TR_LIM_ED_DTM에 현재 시간이 포함되는지 확인

**2단계: 대상(OBJ) 테이블에서 TR_LIM_OBJ_ID 확인**
```sql
-- 거래제한예약 대상 테이블
SELECT DTL.TR_LIM_SONO, DTL.TR_LIM_OBJ_ID, DTL.DEL_YN
FROM TB_EF_FC_CM_TRLIM MST, TB_EF_FC_CM_TRLIM_OBJ DTL
WHERE MST.TR_LIM_SONO = DTL.TR_LIM_SONO
  AND MST.TR_LIM_DSC = '40'
  AND MST.DEL_YN = 'N'
  AND DTL.DEL_YN = 'N';
```
- TR_LIM_OBJ_ID가 "00"이면 → 전체 차단 (goMoAppHome 분기 정상)
- "00"이 아니면 → JSP goHome()의 wrsTrDsc 조건에 영향. 관리자팀에 값 재확인 필요

**3단계: 실제 쿼리 시뮬레이션 (selectTranLimit과 동일 조건)**
```sql
SELECT TR_LIM_RSNCTT
FROM TB_EF_FC_CM_TRLIM MST, TB_EF_FC_CM_TRLIM_OBJ DTL
WHERE MST.TR_LIM_SONO = DTL.TR_LIM_SONO
  AND MST.DEL_YN = 'N' AND DTL.DEL_YN = 'N'
  AND SYSDATE BETWEEN TR_LIM_ST_DTM AND TR_LIM_ED_DTM
  AND TR_LIM_DSC = '40'
  AND TR_LIM_OBJ_ID = '00';
```
- 결과가 나오면 → Java에서 deny="Y" → fcmam0000r.jsp 차단 페이지 렌더
- 결과가 없으면 → deny가 없거나 N → 정상 접속

### dev 배포 후 MT 테스트

**테스트 시나리오 1: 차단 동작 확인**
1. 관리자팀에 40번 활성 데이터 등록 요청 (현재 시간 포함하는 기간)
2. dev MT(28700) 접속 또는 SmartDev 8700 접속
3. 비교대출 메인(FCMAM0100R) 진입
4. **기대 결과**: fcmam0000r.jsp 차단 페이지가 뜸
5. 차단 페이지에서 확인 버튼 → goMoAppHome() 호출되어 앱 홈으로 이동 (wrsTrDsc=="00"일 때)

**테스트 시나리오 2: 차단 해제 후 정상 접속**
1. 관리자팀에 40번 데이터 비활성 요청 (DEL_YN='Y' 또는 기간 종료)
2. 같은 경로로 비교대출 메인 진입
3. **기대 결과**: 정상적으로 비교대출 메인 화면 표시

**테스트 시나리오 3: 플랫폼 전체 차단(10) 동작 확인**
1. 10번 차단이 걸려있으면 → 2차 체크에서 걸림 (기존과 동일)
2. 40번만 없고 10번이 있으면 → 여전히 차단됨
3. **확인 포인트**: 40번 전환이 기존 10번 체크를 깨뜨리지 않았는지

### 확인해야 할 질문 (관리자팀)
- TR_LIM_OBJ_ID 값이 "00"인지? → JSP goHome() 분기에 직접 영향
- wrsTrDsc가 "00"이 아니면 → else 분기(navigate FCMAM0100R)로 빠져서 무한루프 가능성
- 테스트용 40번 데이터 등록/해제 타이밍 협의

### 수정 파일 체크리스트 (배포 시 확인)
- [x] fcwsm0700sC.java — trLimDsc "40"
- [x] fccom2001sC.java — trLimDsc "40" (2곳)
- [x] fcmam0000r.jsp — goHome() trLimDsc=='40' 추가
- [x] fcmam0100sC.java — getTranLimit(40) + setPageId("deny") + 기존 블록 주석 처리
- [x] FCMAM0100R.service — deny 뷰타입 추가 + /FCCOB0000I/getTranLimit BT 서비스 추가

### 디버깅 — 값 흐름 단계별 확인 (보수적 검증)

> **주의**: 아래 로그 코드는 테스트 전용. **커밋 절대 금지** (CLAUDE.md 보안 규칙 #5)
> 테스트 완료 후 반드시 전부 삭제 확인할 것

#### 체크포인트 1: fcmam0100sC.java — 파라미터 세팅 확인

getTranLimit 호출 직전/직후에 임시 로그 추가:
```java
// ===== 테스트 전용 로그 (커밋 금지) =====
log.info("[TEST-40] trLimDsc=" + dataMap.getIn().getValue("trLimDsc"));
log.info("[TEST-40] wrsTrDsc=" + dataMap.getIn().getValue("wrsTrDsc"));

dataMap = fccom0000sS.getTranLimit(dataMap);

log.info("[TEST-40] deny=" + dataMap.getOut().getValue("deny"));
log.info("[TEST-40] trLimDsc(out)=" + dataMap.getOut().getValue("trLimDsc"));
log.info("[TEST-40] wrsTrDsc(out)=" + dataMap.getOut().getValue("wrsTrDsc"));
log.info("[TEST-40] trLimRsnctt=" + dataMap.getOut().getValue("trLimRsnctt"));
// ===== 테스트 전용 로그 끝 =====
```

**확인할 것:**
| 체크 항목 | 기대값 | 실패 시 원인 |
|-----------|--------|-------------|
| trLimDsc(in) | "40" | 하드코딩 확인 |
| wrsTrDsc(in) | SessionManagerFC에서 가져온 값 | 세션에 WRS_TR_DSC가 없으면 null/빈값 |
| deny | "Y" (차단 시) / null 또는 "N" (정상 시) | DB 데이터 미등록 또는 기간 불일치 |
| trLimRsnctt | 차단 사유 문자열 | SQL 결과 확인 |

**wrsTrDsc가 null/빈값일 때**: getTranLimit 내부에서 TR_LIM_OBJ_ID 조건 매칭 실패 → deny 안 걸림. 이 경우 관리자팀에 OBJ_ID 값 재확인 필요

#### 체크포인트 2: fccob0000sS.java — getTranLimit 내부 흐름

getTranLimit 메서드 안에서 1차/2차 체크 각각 확인:
```java
// ===== 테스트 전용 로그 (커밋 금지) =====
// 1차 체크 직후
log.info("[TEST-40] 1차 결과 deny=" + dataMap.getOut().getValue("deny"));
log.info("[TEST-40] 1차 trLimDsc=" + dataMap.getIn().getValue("trLimDsc"));

// 2차 체크 (하드코딩 10, 00) 직전
log.info("[TEST-40] 2차 체크 시작: trLimDsc=10, wrsTrDsc=00");
// 2차 체크 직후
log.info("[TEST-40] 2차 결과 deny=" + dataMap.getOut().getValue("deny"));
// ===== 테스트 전용 로그 끝 =====
```

**확인할 것:**
| 단계 | deny | 의미 |
|------|------|------|
| 1차 "Y" | 40번으로 차단됨 | 정상 — 관리자 접근차단 동작 |
| 1차 null, 2차 "Y" | 10번(플랫폼 전체)으로 차단됨 | 기존 로직 정상 |
| 둘 다 null | 차단 없음 | 정상 접속 허용 |

#### 체크포인트 3: SQL 직접 실행 — 쿼리 결과 대조

dev Oracle에서 아래 쿼리를 직접 돌려서 Java 로그와 대조:
```sql
-- 1차 체크 시뮬레이션 (40번)
SELECT 'Y' AS deny, TR_LIM_RSNCTT
FROM TB_EF_FC_CM_TRLIM MST, TB_EF_FC_CM_TRLIM_OBJ DTL
WHERE MST.TR_LIM_SONO = DTL.TR_LIM_SONO
  AND MST.DEL_YN = 'N' AND DTL.DEL_YN = 'N'
  AND SYSDATE BETWEEN TR_LIM_ST_DTM AND TR_LIM_ED_DTM
  AND TR_LIM_DSC = '40'
  AND TR_LIM_OBJ_ID = '00';   -- ← 관리자팀에 확인한 실제값으로 교체

-- 2차 체크 시뮬레이션 (10번, 플랫폼 전체)
SELECT 'Y' AS deny, TR_LIM_RSNCTT
FROM TB_EF_FC_CM_TRLIM MST, TB_EF_FC_CM_TRLIM_OBJ DTL
WHERE MST.TR_LIM_SONO = DTL.TR_LIM_SONO
  AND MST.DEL_YN = 'N' AND DTL.DEL_YN = 'N'
  AND SYSDATE BETWEEN TR_LIM_ST_DTM AND TR_LIM_ED_DTM
  AND TR_LIM_DSC = '10'
  AND TR_LIM_OBJ_ID = '00';
```

**대조 방법:**
- SQL 결과 있음 + Java deny="Y" → 정상
- SQL 결과 있음 + Java deny=null → Java 코드 문제 (파라미터 전달 오류)
- SQL 결과 없음 + Java deny="Y" → 2차 체크(10)에서 걸린 것
- SQL 결과 없음 + Java deny=null → 차단 데이터 없음 (관리자팀 등록 확인)

#### 체크포인트 4: setPageId 동작 확인

```java
// ===== 테스트 전용 로그 (커밋 금지) =====
log.info("[TEST-40] pageId 최종=" + dataMap.getPageId());
// ===== 테스트 전용 로그 끝 =====
```

| pageId | 의미 | 렌더링되는 JSP |
|--------|------|---------------|
| "deny" | 차단 | fcmam0000r.jsp (거래제한 점검 페이지) |
| "default" | 정상 | 비교대출 메인 |

#### 체크포인트 5: fcmam0000r.jsp — 차단 페이지 변수값

JSP에 임시 디버그 출력 추가 (화면 상단에 표시):
```jsp
<%-- ===== 테스트 전용 (커밋 금지) ===== --%>
<div style="background:red;color:white;padding:10px;font-size:12px;">
  [DEBUG] trLimDsc=${trLimDsc} | wrsTrDsc=${wrsTrDsc} | trLimRsnctt=${trLimRsnctt}
</div>
<%-- ===== 테스트 전용 끝 ===== --%>
```

**확인할 것:**
- trLimDsc가 "40"으로 표시되는지
- wrsTrDsc가 "00"으로 표시되는지 → goHome()에서 goMoAppHome() 분기 타는 조건
- wrsTrDsc가 빈값이면 → else 분기 → navigate("FCMAM0100R") → **무한루프 위험**

#### 체크포인트 6: goHome() 분기 동작 확인

차단 페이지에서 확인 버튼 클릭 시:
```
trLimDsc=='40' && wrsTrDsc=="00" → goMoAppHome() (앱 홈으로 이동) ✅
trLimDsc=='40' && wrsTrDsc!="00" → navigate("FCMAM0100R") → 다시 40 체크 → 무한루프 ❌
trLimDsc=='10' && wrsTrDsc=="00" → goMoAppHome() ✅ (기존 동작 유지)
```

**무한루프 감지**: 차단 페이지가 뜨고 확인 누른 뒤 다시 차단 페이지가 뜨면 무한루프. 즉시 중단하고 wrsTrDsc 값 확인할 것

### 디버깅 로그 삭제 체크리스트 (테스트 완료 후)

테스트 끝나면 아래 전부 삭제 후 커밋:
- [ ] fcmam0100sC.java — `[TEST-40]` 로그 전부 삭제
- [ ] fccob0000sS.java — `[TEST-40]` 로그 전부 삭제 (CM 파일이므로 더 주의)
- [ ] fcmam0000r.jsp — 빨간 DEBUG div 삭제
- [ ] 삭제 후 `[TEST-40]` 텍스트 검색해서 잔존 여부 최종 확인
- [ ] 커밋 전 git diff로 테스트 코드가 안 남았는지 리뷰

**세션 13 완료 기준**: DB 데이터 확인 쿼리 실행, 차단/해제 시나리오 테스트 통과, TR_LIM_OBJ_ID 값 확인, 디버깅 로그 전량 삭제 확인

---

## 세션 14: 디버깅 & 테스트 기본기

> 목표: STS 브레이크포인트, 로그, SQL 대조, JSP 출력을 실전에서 쓸 수 있게 되기

### 1. 브레이크포인트 디버깅 (STS) — 가장 강력한 방법

#### 세팅 순서
1. STS에서 소스 라인 왼쪽 여백(회색 부분) **더블클릭** → 파란 점 생김 (브레이크포인트)
2. 서버를 **Debug 모드**로 실행 (**Run이 아님!**)
   - Servers 탭 → 서버 우클릭 → **Debug** (벌레 모양 아이콘)
   - 또는 상단 벌레 아이콘 클릭
3. 브라우저에서 해당 화면 진입 → 브레이크포인트에서 코드가 멈춤
4. STS가 **Debug Perspective로 전환할거냐** 물어보면 → Yes

#### 로컬에서 화면 진입하는 방법

**방법 A: PT(PC 브라우저 가능)로 진입**
- 로컬 PT 서버 URL: `http://localhost:{PT포트}/servlet/FCMAM0100R.view`
- PT는 PC 브라우저에서 동작하니까 가장 편함
- 비교대출 메인 진입 → fcmam0100sC.goPage() 호출됨 → 브레이크포인트에서 멈춤

**방법 B: MT(모바일웹)로 진입**
- MT는 PC 브라우저에서 안 될 수 있음 (앱 전용 기능)
- 로컬 MT가 띄워진다면: `http://localhost:{MT포트}/servlet/FCMAM0100R.view`
- 안 되면 PT로 테스트

**방법 C: 비교대출 메인까지 화면 이동이 복잡할 때**
- 메인 → 대출 → 비교대출 순서로 화면 타고 들어가야 하는 경우
- 브레이크포인트를 걸어놓고 화면을 타고 가면 해당 컨트롤러에 도달할 때 멈춤
- URL 직접 치는 게 안 되면 화면 플로우대로 진입

#### 멈췄을 때 확인하는 것

| 단축키 | 동작 | 언제 쓰냐 |
|--------|------|----------|
| **F6** | 한 줄 실행 (Step Over) | 다음 줄로 넘기기 |
| **F5** | 메서드 안으로 (Step Into) | getTranLimit 내부 보고 싶을 때 |
| **F7** | 메서드 밖으로 (Step Return) | 안에 들어갔다가 나오기 |
| **F8** | 계속 실행 (Resume) | 다음 브레이크포인트까지 |

**Variables 탭** (가장 중요):
- 현재 스코프의 모든 변수값이 트리 형태로 보임
- `dataMap` 펼치면 → `in` → 각 key-value 확인 가능
- `out` 펼치면 → `deny`, `trLimDsc` 등 결과값 확인

**Expressions 탭** (직접 식 입력):
- 탭 열기: Window → Show View → Expressions
- 입력: `dataMap.getIn().getValue("trLimDsc")` → 바로 결과 보임
- 입력: `dataMap.getOut().getValue("deny")` → deny 값 확인

#### 실전 — 거래제한예약 디버깅에 적용

```
fcmam0100sC.java에 브레이크포인트 3개 걸기:

① dataMap.getIn().setValue("trLimDsc", "40");
   → 멈추면 Variables에서 dataMap.in 확인
   → F6으로 넘기기

② dataMap = fccom0000sS.getTranLimit(dataMap);
   → F5 누르면 getTranLimit 내부로 들어감
   → 1차 체크 결과, 2차 체크 결과 각각 확인 가능
   → F7로 나오기

③ if("Y".equals(dataMap.getOut().getValue("deny"))){
   → Variables에서 deny 값 확인
   → "Y"면 setPageId("deny") 쪽으로 감
   → null/N이면 setPageId("default") 유지
```

### 2. 로그 — dev 서버 등 Debug 모드 불가할 때

```java
// ✅ 좋은 로그: 위치 + 변수명 + 값
log.info("[TEST-40] goPage deny=" + dataMap.getOut().getValue("deny"));

// ❌ 나쁜 로그: 뭐가 뭔지 모름
log.info(dataMap.getOut().getValue("deny"));
```

**로그 규칙:**
- 접두어 통일 `[TEST-40]` → 나중에 Ctrl+H (STS 전체 검색)로 한번에 찾아서 삭제
- 변수명 같이 출력 → null이면 `deny=null`로 보여서 빈값과 구분 가능
- **커밋 절대 금지** — 테스트 끝나면 반드시 삭제

**로그 보는 곳:**
- 로컬: STS Console 탭
- dev: WAS 로그 파일 (서버 접속해서 tail -f)

### 3. Oracle SQL — Java 결과 대조

Java가 쿼리를 날리는 건 결국 SQL. 같은 조건으로 Oracle에서 직접 돌려보면 **Java 문제인지 데이터 문제인지** 바로 구분됨.

| SQL 결과 | Java deny | 원인 |
|---------|-----------|------|
| 있음 | "Y" | **정상** |
| 있음 | null | Java 파라미터 전달 문제 |
| 없음 | null | 데이터 미등록 또는 기간 만료 |
| 없음 | "Y" | 2차 체크(10번)에서 걸린 것 |

### 4. JSP 화면 출력 — 프론트 값 확인

```jsp
<%-- 테스트 전용 (커밋 금지) --%>
<div style="background:yellow;padding:10px;">
  trLimDsc=${trLimDsc} | wrsTrDsc=${wrsTrDsc} | deny=${deny}
</div>
```
화면 상단에 노란 박스로 서버가 넘긴 값이 바로 보임.

### 5. 디버깅 사고 순서 — 문제 발생 시

```
① 입력값 확인 — 파라미터가 제대로 들어갔나?
   → "40"이 들어가야 하는데 null이면 여기서 끝
   → 도구: 브레이크포인트 Variables 또는 로그

② DB 확인 — 데이터가 있나? 조건에 맞나?
   → Oracle에서 같은 쿼리 돌려보기
   → SYSDATE가 기간 안에 있는지 확인

③ 처리 로직 — 분기를 제대로 타나?
   → 브레이크포인트로 if문 진입 여부 확인
   → 또는 if 안에 로그 넣기

④ 출력값 확인 — 결과가 뭐로 나왔나?
   → deny="Y"인데 화면이 안 바뀌면 setPageId 문제
   → JSP에서 ${변수} 출력으로 확인
```

**이 순서대로만 따라가면 어디서 끊겼는지 10분 안에 찾을 수 있다**

**세션 14 완료 기준**: 브레이크포인트로 Variables 확인, Expressions 사용, F5/F6/F7 단축키 구분, 로그 접두어 규칙, SQL 대조표 활용
