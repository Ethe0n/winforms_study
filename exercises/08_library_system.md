# 08. 도서 대여 관리 (종합 과제)

> 난이도 ★★★★★ · 예상 소요 15~20시간

## 목표

작은 도서관(동네 북카페, 사내 도서함 등)의 책 대여/반납을 관리하는 프로그램을 만든다. 01~07번 과제에서 익힌 내용을 모두 사용하며, 여기에 **로그인, 상태 전이 규칙, 날짜 기반 계산(연체료), 전역 예외 처리, 로깅**을 더한다. "동작하는 프로그램"을 넘어 **"유지보수 가능한 구조"**를 목표로 한다.

## 학습 포인트

- 로그인 폼 → 메인 폼 전환 (애플리케이션 시작 흐름 제어)
- 권한에 따른 UI 변화 (관리자 / 사서)
- `TabControl` 기반 메인 화면, `UserControl`로 탭 내용 분리
- 상태 머신: 도서 상태(`대여가능 → 대여중 → 연체 → 반납` / `분실` / `폐기`)와 허용 전이
- 날짜 계산: 반납 예정일, 연체 일수, 주말/공휴일 처리
- 전역 예외 처리 (`Application.ThreadException`, `AppDomain.CurrentDomain.UnhandledException`)
- 파일 로그 (`log\yyyy-MM-dd.log`)
- 테스트 가능한 설계: `IClock` 인터페이스로 "오늘 날짜" 주입
- **MVP 종합**: 탭(UserControl)마다 View + Presenter, 조립 루트(`Program.vb`)에서 연결, 로그인 세션·권한을 Presenter와 Service 양쪽에서 처리

## 화면 구성

```
LoginForm ──(성공)──▶ MainForm
                       ├─ 탭: 대여/반납  (LoanControl)
                       ├─ 탭: 도서 관리  (BookControl)      ← 관리자 전용 편집
                       ├─ 탭: 회원 관리  (MemberControl)
                       └─ 탭: 통계      (StatsControl)
                       메뉴: 파일(백업/복원/로그아웃/종료), 설정(관리자 전용), 도움말
```

### LoginForm

```
┌─ 도서 대여 관리 - 로그인 ──────────[X]┐
│                                     │
│     📚  도서 대여 관리 시스템         │
│                                     │
│  아이디    [______________] <txtId>  │
│  비밀번호  [**************] <txtPw>  │
│  [ ] 아이디 저장  <chkRememberId>     │
│                                     │
│  ⚠ 비밀번호가 틀렸습니다 (2/5)       │  ← <lblMessage>, 빨강
│                                     │
│          [ 로그인 ]  [ 종료 ]         │
└─────────────────────────────────────┘
```

### MainForm — 대여/반납 탭 (`LoanControl`)

```
┌─ 도서 대여 관리 ─ 사서: 김사서 ─────────────────────────────────────────[_][□][X]┐
│ 파일(F)  설정(S)  도움말(H)                                                     │
├────────────────────────────────────────────────────────────────────────────────┤
│ [ 대여/반납 ][ 도서 관리 ][ 회원 관리 ][ 통계 ]                    <tabMain>    │
│ ┌─ 회원 ──────────────────────────────┐ ┌─ 도서 ───────────────────────────────┐│
│ │ 회원번호/이름 [M-0012______] [검색]  │ │ ISBN/바코드 [9788966262281] [검색]   ││
│ │                                    │ │                                      ││
│ │ 이름: 이영희   등급: 일반           │ │ 제목: 클린 코드                      ││
│ │ 연락처: 010-1234-5678              │ │ 저자: 로버트 C. 마틴                  ││
│ │ 대여 중: 2 / 3권                   │ │ 상태: ● 대여가능                      ││
│ │ 연체료 미납: 1,500원  ⚠            │ │ 위치: B-03                           ││
│ │ 상태: 정상 / 🚫 대여정지(~12/05)    │ │                                      ││
│ └────────────────────────────────────┘ └──────────────────────────────────────┘│
│                      [  대여  ]  [  반납  ]  [  연장  ]  [ 연체료 수납 ]          │
│                      <btnLoan>  <btnReturn> <btnRenew>  <btnPayFine>            │
│ ┌─ 이 회원의 대여 목록 ──────────────────────────────────────────────────────┐  │
│ │ 제목            │ 대여일     │ 반납예정일  │ 연장 │ 상태         │ 연체료  │  │
│ │─────────────────┼────────────┼────────────┼──────┼──────────────┼─────────│  │
│ │ 리팩터링 2판     │ 2026-11-10 │ 2026-11-24 │ 0/1  │ 연체 6일 (빨강)│  600원 │  │
│ │ 실용주의 프로그래머│ 2026-11-25 │ 2026-12-09 │ 0/1  │ 대여중       │     0원 │  │
│ └──────────────────────────────────────────────────────────── <dgvLoans> ─┘  │
├────────────────────────────────────────────────────────────────────────────────┤
│ 오늘 2026-11-30 (월) · 오늘 대여 12 · 반납 9 · 전체 연체 4건          <statusStrip>│
└────────────────────────────────────────────────────────────────────────────────┘
```

### 도서 관리 탭 (`BookControl`) — 요약

```
│ 검색 [__________] 분류 [전체▼] 상태 [전체▼]          [추가] [수정] [폐기] [분실처리]│
│ ┌──────────────┬────────────────┬──────────┬──────┬──────────┬────────┐        │
│ │ ISBN          │ 제목            │ 저자      │ 분류  │ 상태      │ 위치   │        │
│ └──────────────┴────────────────┴──────────┴──────┴──────────┴────────┘        │
```

### 통계 탭 (`StatsControl`) — 요약

```
│ 기간 [2026-11-01▼]~[2026-11-30▼]  [조회]                                       │
│ ┌─ 요약 ──────────────────┐  ┌─ 인기 도서 TOP 10 ──────────────────────────┐   │
│ │ 대여 건수     312        │  │ 1. 클린 코드 (24회)                         │   │
│ │ 반납 건수     298        │  │ 2. 리팩터링 2판 (19회)                       │   │
│ │ 연체 발생      27        │  │ ...                                        │   │
│ │ 연체료 수납 41,300원     │  └────────────────────────────────────────────┘   │
│ └─────────────────────────┘                                                   │
```

## MVP 구조 (필수)

공통 규칙은 [README의 MVP 구조](../README.md#mvp-구조-모든-과제-필수)를 따른다. 솔루션 3분할(A-07)과 단위 테스트(A-08) 필수.

```
Library.sln
├─ Library.Core/                   (net8.0)
│   Models/          Book, Member, Loan, Staff, Holiday, FinePayment,
│                    enum BookStatus, MemberGrade, MemberState, StaffRole, LoanPolicy
│   Services/        AuthService, LoanService, BookService, MemberService, FineCalculator,
│                    StatsService, BackupService, LibraryExceptions.vb (LibraryException 계열)
│   Data/            IRepository(Of T), JsonRepository(Of T), IUnitOfWork (E-22 일괄 저장/롤백)
│   Infrastructure/  IClock, SystemClock, ILogger, FileLogger, UserSession
│   Views/           ILoginView, IMainView, ILoanView, IBookView, IMemberView, IStatsView, ISettingsView,
│                    IBookEditView, IMemberEditView, IMemberPickerView, IFinePaymentView
│   Presenters/      LoginPresenter, MainPresenter, LoanPresenter, BookPresenter, MemberPresenter,
│                    StatsPresenter, SettingsPresenter, BookEditPresenter, MemberEditPresenter,
│                    MemberPickerPresenter, FinePaymentPresenter
│   Navigation/      IScreenFactory (편집·선택·수납 다이얼로그, 06번과 같은 방식)
├─ Library.WinForms/               (net8.0-windows)
│   Program.vb                     ' 조립 루트 + 로그인/메인 루프 + 전역 예외 처리기 등록
│   GlobalExceptionHandler.vb      ' ILogger 사용, 오류 ID 생성, MessageBox
│   WinFormsScreenFactory.vb
│   Forms/           LoginForm, MainForm, 각 다이얼로그 Form
│   Controls/        LoanControl, BookControl, MemberControl, StatsControl  (각각 I…View 구현)
└─ Library.Tests/
    Fakes/           Fake…View, FakeClock, FakeScreenFactory, InMemoryRepository(Of T), FakeLogger
    FineCalculatorTests, LoanServiceTests, LoanPresenterTests, LoginPresenterTests, ...
```

### 화면과 Presenter 연결

```
Program.vb (조립 루트)
 ├─ LoginForm  ◀──▶ LoginPresenter(ILoginView, AuthService, ILogger)
 │                    └─ 성공 시 Result As UserSession
 └─ MainForm   ◀──▶ MainPresenter(IMainView, UserSession, BackupService, IClock)   ← 메뉴, 권한, 로그아웃, 날짜 변경 감지
      ├─ MainForm.LoanView   (LoanControl)   ◀──▶ LoanPresenter(ILoanView, LoanService, MemberService, IScreenFactory, UserSession, IClock)
      ├─ MainForm.BookView   (BookControl)   ◀──▶ BookPresenter(...)
      ├─ MainForm.MemberView (MemberControl) ◀──▶ MemberPresenter(...)
      └─ MainForm.StatsView  (StatsControl)  ◀──▶ StatsPresenter(...)
```

- `IMainView`는 탭 내용을 `ReadOnly Property LoanView As ILoanView` 처럼 **인터페이스로 노출**한다. `Program.vb`는 이것을 꺼내 각 Presenter에 넘긴다.
- 탭 Presenter끼리는 서로 직접 참조하지 않는다. 대여/반납이 일어나면 `LoanService.LoanChanged` 같은 **서비스 이벤트**로 통계·회원 화면이 갱신된다 (06번 `StockChanged`와 같은 방식).

### 권한 처리 (이중 확인)

| 위치 | 역할 |
|---|---|
| Presenter | `UserSession.Role`을 보고 `view.CanEditBooks = False`처럼 **무엇을 보여줄지** 결정 (F-04). View는 역할(Role)을 모른다 |
| Service | 관리자 전용 메서드 첫 줄에서 권한 확인, 위반 시 `PermissionDeniedException`. **UI에서 버튼을 숨겼더라도** 서비스가 최종 방어선이다 |

### 시간 처리

- `Date.Today`/`Date.Now`는 `SystemClock` 안에서만 쓴다.
- 자정 감지(F-14): Presenter에서는 WinForms `Timer`를 쓸 수 없으므로, **View가 1분마다 `Tick` 이벤트를 올리고** `MainPresenter`가 `IClock.Today`가 바뀌었는지 확인해 연체 갱신을 요청한다.

### 구조 점검 항목

| ID | 점검 |
|---|---|
| A-01 | `Library.Core`가 `net8.0`으로 빌드된다. |
| A-02 | View(Form/UserControl) 어디에도 `StaffRole`, `BookStatus`에 대한 `If`/`Select Case`가 없다. (상태 → 표시 문구·색상 매핑은 Row DTO에 담긴 `DisplayState`로) |
| A-03 | 대여 가능 조건 판정(E-05~E-13)은 `LoanService.CheckLoanable` 한 곳에만 있고, `LoanPresenter`는 결과 목록을 메시지로 묶어 표시만 한다. |
| A-04 | 관리자 전용 서비스 메서드를 사서 세션으로 직접 호출하는 테스트가 `PermissionDeniedException`으로 실패한다. |
| A-05 | `GlobalExceptionHandler`는 WinForms 프로젝트에 있고, 로그 기록은 Core의 `ILogger`로 한다. |
| A-06 | 로그인 → 로그아웃 → 다시 로그인을 반복해도 이전 MainForm의 Presenter들이 서비스 이벤트에 남아 있지 않다 (구독 해제 확인). |

## 업무 규칙 (설정 화면에서 관리자가 변경 가능)

| 항목 | 일반 회원 | 우수 회원 |
|---|---|---|
| 최대 대여 권수 | 3권 | 5권 |
| 대여 기간 | 14일 | 21일 |
| 연장 가능 횟수 | 1회 (7일) | 2회 (7일씩) |
| 연체료 | 1일 100원 | 1일 100원 |
| 연체료 상한 | 권당 5,000원 | 권당 5,000원 |

- **반납 예정일이 휴관일(일요일 + 공휴일 목록)이면 다음 개관일로 미룬다.**
- 연체 일수 = 실제 반납일 − 반납 예정일 (휴관일도 연체 일수에 포함).
- 연체 반납 시 **연체 일수만큼 대여 정지**(반납일 다음 날부터). 이미 정지 중이면 정지 종료일에 이어서 연장.
- 미납 연체료가 **3,000원 이상**이면 대여 불가.

## 도서 상태 전이

```
              대여                반납(기한 내)
 [대여가능] ─────────▶ [대여중] ─────────────▶ [대여가능]
     ▲                   │ 반납예정일 경과
     │ 반납(연체료 부과)  ▼
     └────────────── [연체]
 [대여중]/[연체] ──분실처리──▶ [분실]  (회원에게 도서가격 청구)
 [대여가능]/[분실] ──폐기──▶ [폐기]  (최종 상태, 되돌릴 수 없음)
```

그 외의 전이는 모두 **허용하지 않는다** (예: 폐기 → 대여가능, 대여중 → 폐기). 허용되지 않은 전이 시도는 `InvalidStateTransitionException`.

## 기능 요구사항

### 로그인/권한

| ID | 요구사항 |
|---|---|
| F-01 | 최초 실행 시 직원 계정이 없으면 "관리자 계정 생성" 화면을 먼저 띄운다. |
| F-02 | 비밀번호는 평문 저장 금지. 솔트 + PBKDF2(`Rfc2898DeriveBytes`) 해시로 저장. |
| F-03 | 로그인 성공 시 LoginForm을 닫고 MainForm을 연다. MainForm을 닫으면 앱 종료, `로그아웃`하면 LoginForm으로 돌아간다. |
| F-04 | 사서 권한: 대여/반납/연장/연체료 수납, 회원 등록·수정. 관리자 권한: 그 외 전부(도서 추가/수정/폐기, 설정, 백업/복원, 직원 관리). 권한 없는 메뉴/버튼은 **숨김**(Visible=False). |
| F-05 | 창 제목에 `사서: 김사서` 또는 `관리자: 박관리` 표시. |
| F-06 | 30분간 입력이 없으면 자동 로그아웃 (확장 가능, 선택 사항). |

### 대여/반납

| ID | 요구사항 |
|---|---|
| F-07 | 회원번호/이름 검색: 결과가 1명이면 바로 선택, 여러 명이면 선택 다이얼로그. |
| F-08 | 바코드 스캐너는 "ISBN 입력 + Enter" 키 입력과 같다. ISBN칸에서 Enter 시 즉시 검색. |
| F-09 | 대여: 회원과 도서가 선택되어 있고 대여 가능 조건(아래 E 표)을 모두 만족하면 대여 처리. 반납예정일을 메시지로 안내. |
| F-10 | 반납: **도서만 스캔해도** 반납 가능 (회원 선택 불필요). 연체 시 연체료와 정지 기간을 안내. |
| F-11 | 연장: 연체 중이 아니고 연장 횟수가 남아 있고 **다른 회원의 예약이 없으면**(확장 과제 시) 반납예정일 + 7일. |
| F-12 | 연체료 수납: 미납 총액 표시 → 수납액 입력(부분 수납 가능) → 수납 이력 기록. |
| F-13 | 회원 대여 목록에서 연체 행은 빨간색, 반납예정일 D-2 이내는 주황색. |
| F-14 | 앱 시작 시와 날짜가 바뀌는 시점(자정)에 "대여중 → 연체" 상태 갱신을 수행한다. |

### 기타

| ID | 요구사항 |
|---|---|
| F-15 | 도서/회원 CRUD — 05번 과제 수준의 검증 포함 (ISBN-13 체크섬 검증 포함). |
| F-16 | 통계 탭: 기간별 대여/반납/연체 건수, 연체료 수납액, 인기 도서 TOP 10. |
| F-17 | 백업: 모든 데이터 파일을 `backup_yyyyMMdd_HHmmss.zip`으로 압축 (`ZipFile.CreateFromDirectory`). 복원: zip 선택 → 확인 → 현재 데이터를 자동 백업한 뒤 복원 → 재로그인. |
| F-18 | 모든 대여/반납/수납/상태 변경/로그인 실패는 로그 파일에 기록: `2026-11-30 14:02:11 [INFO] [김사서] LOAN M-0012 9788966262281 due=2026-12-14` |

## 예외/검증 요구사항

### 로그인

| ID | 상황 | 기대 동작 |
|---|---|---|
| E-01 | 아이디 또는 비밀번호 빈칸 | 로그인 버튼 비활성 |
| E-02 | 존재하지 않는 아이디 / 비밀번호 틀림 | **둘 다 같은 메시지**: "아이디 또는 비밀번호가 올바르지 않습니다." (계정 존재 여부 노출 금지) |
| E-03 | 5회 연속 실패 | 해당 계정 10분 잠금. "로그인 시도가 너무 많습니다. 10분 후 다시 시도하세요." (남은 시간 표시) |
| E-04 | 비활성화된 직원 계정 | "사용이 중지된 계정입니다. 관리자에게 문의하세요." |

### 대여

| ID | 상황 | 메시지 |
|---|---|---|
| E-05 | 회원 또는 도서 미선택 | 대여 버튼 비활성 |
| E-06 | 도서 상태가 대여가능이 아님 | "이 도서는 현재 대여할 수 없습니다. (상태: 대여중, 반납예정 12/09)" |
| E-07 | 최대 대여 권수 초과 | "대여 가능 권수를 초과했습니다. (3/3권)" |
| E-08 | 회원이 연체 도서를 보유 중 | "연체 중인 도서가 있어 대여할 수 없습니다: 리팩터링 2판 (6일 연체)" |
| E-09 | 대여 정지 기간 | "대여 정지 기간입니다. (~2026-12-05)" |
| E-10 | 미납 연체료 3,000원 이상 | "미납 연체료(3,500원)를 먼저 수납해 주세요." |
| E-11 | 탈퇴/휴면 회원 | "탈퇴한 회원입니다." / "휴면 회원입니다. 회원 정보를 갱신해 주세요." |
| E-12 | 같은 회원이 같은 ISBN을 이미 대여 중 (복본) | "이미 같은 도서를 대여 중입니다. 그래도 대여할까요?" |
| E-13 | 여러 사유가 동시에 해당 | **모든 사유를 한 번에** 목록으로 보여준다 (하나 고치고 또 막히는 경험 방지) |

### 반납/연장/수납

| ID | 상황 | 기대 동작 |
|---|---|---|
| E-14 | 대여 중이 아닌 도서 반납 | "대여 기록이 없는 도서입니다." |
| E-15 | 연체 반납 | "6일 연체되었습니다. 연체료 600원이 부과되며, 2026-12-06까지 대여가 정지됩니다." (정보 메시지, 반납은 처리됨) |
| E-16 | 연장 불가 (연체 중 / 횟수 소진) | "연체 중인 도서는 연장할 수 없습니다." / "연장 가능 횟수(1회)를 모두 사용했습니다." |
| E-17 | 수납액 > 미납액 | "수납액이 미납액(1,500원)보다 많습니다." |
| E-18 | 수납액 0 이하 | 확인 버튼 비활성 |
| E-19 | 연체료 계산 결과가 상한 초과 | 상한(5,000원)으로 자동 제한 |

### 상태 전이 / 데이터

| ID | 상황 | 기대 동작 |
|---|---|---|
| E-20 | 허용되지 않는 상태 전이 (대여중 도서 폐기) | `InvalidStateTransitionException` → "대여 중인 도서는 폐기할 수 없습니다." |
| E-21 | 대여 기록이 있는 회원 탈퇴 처리 | 대여 중/미납 연체료가 있으면 불가, 아니면 탈퇴 상태로만 변경 (기록 유지) |
| E-22 | 반납 처리 도중 저장 실패 | 도서 상태·대여 기록·연체료·회원 정지가 **모두 이전 상태로 롤백** |
| E-23 | 데이터 파일 손상 | 시작 시 감지 → "데이터 파일이 손상되었습니다. 가장 최근 백업(2026-11-29)에서 복원할까요?" |
| E-24 | 복원할 zip이 이 프로그램의 백업이 아님 (필수 파일 누락) | "올바른 백업 파일이 아닙니다." — 현재 데이터는 손대지 않음 |
| E-25 | PC 시계가 비정상 (마지막 기록보다 오늘이 과거) | 시작 시 "시스템 날짜(2025-01-01)가 마지막 사용일(2026-11-30)보다 이전입니다. 날짜 설정을 확인하세요." — 관리자만 계속 진행 가능 |

### 전역

| ID | 상황 | 기대 동작 |
|---|---|---|
| E-26 | 어디선가 처리되지 않은 예외 발생 | 전역 핸들러가 잡아 "예기치 않은 오류가 발생했습니다. 오류 내용은 로그에 기록되었습니다. (오류 ID: 7F3A)" 표시 + 로그에 같은 ID로 스택 트레이스 기록. 앱은 가능하면 계속 실행 |
| E-27 | 로그 파일 쓰기 실패 | 로그 실패 때문에 업무 처리가 실패하면 안 됨 (로거 내부에서 조용히 무시, 단 디버그 출력) |

## 테스트 시나리오

`IClock`을 사용하면 날짜를 바꿔가며 테스트할 수 있습니다. 설정 메뉴에 **(디버그 빌드 전용) "오늘 날짜 변경"** 기능을 넣어 두면 편리합니다.

- [ ] 첫 실행 → 관리자 계정 생성 → 로그인 → 모든 탭/메뉴 보임
- [ ] 사서 계정 생성 → 로그아웃 → 사서로 로그인 → 설정 메뉴, 도서 추가 버튼 안 보임
- [ ] 틀린 비밀번호 5회 → 잠금 / 없는 아이디 → 같은 메시지
- [ ] 2026-11-30(월) 일반회원 대여 → 반납예정 2026-12-14(월)
- [ ] 반납예정일이 일요일이 되는 날짜에 대여 → 월요일로 밀림 / 공휴일 목록에 그 월요일을 추가 → 화요일로 밀림
- [ ] 4권째 대여 → E-07
- [ ] 날짜를 반납예정일 + 6일로 변경 → 상태 연체로 갱신(F-14) → 같은 회원 다른 책 대여 → E-08
- [ ] 연체 반납 → 600원 부과 + 6일 정지 (E-15) → 다른 책 대여 → E-09
- [ ] 정지 + 미납 3,000원 이상 + 권수 초과를 동시에 만족하게 만들고 대여 → E-13 (사유 3개 동시 표시)
- [ ] 60일 연체 반납 → 6,000원이 아니라 5,000원 (E-19)
- [ ] 1,500원 중 1,000원 부분 수납 → 미납 500원
- [ ] 대여중 도서 폐기 시도 → E-20
- [ ] 데이터 파일 하나를 읽기 전용으로 바꾸고 반납 → E-22, 상태 모두 원래대로
- [ ] 백업 → 데이터 일부 수정 → 복원 → 수정 전 상태 / 아무 zip으로 복원 → E-24
- [ ] 코드에 일부러 `Throw New Exception("test")` 버튼 추가 → E-26, 로그 파일에 오류 ID 확인

### 단위 테스트 (필수)

- [ ] `FineCalculator`: 기한 내 / 1일 / 50일 / 60일(상한) / 휴관일 낀 경우 — 최소 5개
- [ ] `LoanService.CheckLoanable`: E-06~E-12 조건 각각 1개 이상 + 여러 사유 동시(E-13)
- [ ] `LoanService`: 반납 예정일이 일요일·공휴일이면 다음 개관일 (FakeClock 사용)
- [ ] `LoanService`: `IUnitOfWork` 저장이 실패하면 도서 상태·대여 기록·연체료·정지 모두 원상태 (E-22)
- [ ] `Book.ChangeStatus`: 허용되지 않는 전이 전부 `InvalidStateTransitionException` (E-20)
- [ ] `LoginPresenter` + Fake View: 없는 아이디와 틀린 비밀번호의 표시 메시지가 동일 (E-02), 5회 실패 후 잠금 (E-03 — FakeClock으로 10분 경과 후 해제까지)
- [ ] `MainPresenter` + Fake View: 사서 세션 → `CanEditBooks = False`, `SettingsVisible = False` (F-04)
- [ ] `LoanPresenter` + Fake View: 대여 불가 사유 3개 → `ShowWarning` 1회 호출에 3개 사유가 모두 포함 (E-13)
- [ ] `BookService.Discard`를 사서 세션으로 호출 → `PermissionDeniedException` (A-04)

## 힌트

```vb
' Library.WinForms/Program.vb — 조립 루트. 프로젝트 속성에서 "애플리케이션 프레임워크 사용" 해제
Module Program
    <STAThread>
    Sub Main()
        Application.SetHighDpiMode(HighDpiMode.SystemAware)
        Application.EnableVisualStyles()
        Application.SetCompatibleTextRenderingDefault(False)

        Dim clock As IClock = New SystemClock()
        Dim logger As ILogger = New FileLogger("log", clock)
        Dim handler As New GlobalExceptionHandler(logger)
        Application.SetUnhandledExceptionMode(UnhandledExceptionMode.CatchException)
        AddHandler Application.ThreadException, AddressOf handler.OnThreadException
        AddHandler AppDomain.CurrentDomain.UnhandledException, AddressOf handler.OnUnhandled

        Dim services = LibraryServices.Create("data", clock, logger)   ' 서비스·저장소 생성

        Do
            ' 1) 로그인
            Dim session As UserSession
            Using loginForm As New LoginForm()
                Dim loginPresenter As New LoginPresenter(loginForm, services.Auth, logger)
                If loginForm.ShowDialog() <> DialogResult.OK Then Exit Do
                session = loginPresenter.Result
            End Using

            ' 2) 메인 — View 생성 → 화면 전환 팩터리 → Presenter 연결
            Using mainForm As New MainForm()
                Dim screens As New WinFormsScreenFactory(mainForm, services, session)
                Dim mainPresenter As New MainPresenter(mainForm, session, services.Backup, clock)
                Dim presenters As New List(Of IDisposable) From {
                    New LoanPresenter(mainForm.LoanView, services.Loans, services.Members, screens, session, clock),
                    New BookPresenter(mainForm.BookView, services.Books, screens, session),
                    New MemberPresenter(mainForm.MemberView, services.Members, screens, session),
                    New StatsPresenter(mainForm.StatsView, services.Stats, services.Loans, clock)
                }
                Application.Run(mainForm)
                presenters.ForEach(Sub(p) p.Dispose())   ' 서비스 이벤트 구독 해제 (A-06)
                If Not mainPresenter.IsLogout Then Exit Do   ' 로그아웃이면 루프 → 다시 로그인
            End Using
        Loop
    End Sub
End Module
```

```vb
' Library.Core/Services/LoanService.vb — 대여 가능 여부: 모든 사유를 모아서 반환 (E-13)
Public Function CheckLoanable(member As Member, book As Book) As IReadOnlyList(Of String)
    Dim reasons As New List(Of String)
    If book.Status <> BookStatus.Available Then reasons.Add(...)
    If ActiveLoans(member).Count >= _policy.MaxLoans(member.Grade) Then reasons.Add(...)
    ' ...
    Return reasons
End Function
```

- `IClock` 하나만 있으면 "오늘"에 의존하는 모든 로직을 테스트할 수 있습니다. 코드 어디에서도 `Date.Today`를 직접 쓰지 마세요.
- 상태 전이는 `Dictionary(Of BookStatus, BookStatus())` 로 허용 목록을 만들고, `Book.ChangeStatus(newStatus)`에서 검사하면 규칙이 한 곳에 모입니다.
- 롤백(E-22)은 06번 과제에서 쓴 방식을 일반화하세요. 여러 저장소를 함께 저장해야 하므로 "모든 변경을 메모리 복사본에 적용 → 전부 임시 파일로 저장 → 전부 성공하면 교체"가 안전합니다.
- `Application.ThreadException`은 UI 스레드 예외만, `AppDomain.UnhandledException`은 그 외 스레드 예외를 잡습니다(후자는 앱 종료를 막을 수 없음). `Async Sub` 이벤트 핸들러 예외가 어디로 가는지도 실험해 보세요.

## 확장 과제

1. 예약 기능: 대여 중인 책을 예약 → 반납 시 "예약자 있음" 알림, 예약자는 3일간 우선 대여
2. 저장소를 SQLite로 교체하고 대여 처리를 DB 트랜잭션으로 (E-22를 DB가 보장)
3. 반납 예정 D-1 회원 목록을 CSV로 내보내 문자 발송용으로 활용
4. 다크 모드 / 글꼴 크기 설정 (모든 폼에 일괄 적용)
