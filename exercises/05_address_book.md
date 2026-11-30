# 05. 주소록 관리

> 난이도 ★★★☆☆ · 예상 소요 6~8시간

## 목표

`DataGridView`로 연락처 목록을 보여주고, 오른쪽 상세 패널에서 편집하는 **마스터-디테일** 형태의 주소록을 만든다. CSV 가져오기/내보내기에서 발생하는 **부분 실패**(일부 행만 오류)를 처리하는 법을 익힌다.

## 학습 포인트

- `DataGridView` 속성 (읽기 전용, 행 선택, 자동 컬럼 끄기, 컬럼 서식)
- `BindingSource` + `BindingList(Of T)` 로 그리드와 상세 컨트롤 동시 바인딩
- `SplitContainer` 레이아웃
- 검색 필터링 (`BindingList`는 `Filter`를 지원하지 않으므로 직접 구현)
- CSV 파싱 (쉼표/따옴표/줄바꿈이 들어간 값)
- 행 단위 오류 수집 → 결과 리포트
- **MVP**: 마스터-디테일의 "선택·편집 중·저장됨" 상태를 Presenter가 관리, 데이터 바인딩은 View 내부의 표시 수단으로만 사용

## UI 배치도

```
┌─ 주소록 ─────────────────────────────────────────────────────────────[_][□][X]┐
│ 파일(F)  편집(E)                                                            │
├────────────────────────────────────────────────────────────────────────────┤
│ [+ 새 연락처] [삭제]  │ 그룹 [전체      ▼]  검색 [_______________] [X]        │
│ <tsbNew> <tsbDelete>    <tscGroup>          <tstSearch>          (ToolStrip)│
├──────────────────────────────────────────────┬─────────────────────────────┤
│ ┌──────┬──────────────┬──────────────┬────┐  │ ┌─ 상세 정보 ─────────────┐ │
│ │ ★   │ 이름          │ 휴대폰        │그룹│  │ │ 이름*  [홍길동_______]  │ │
│ │──────┼──────────────┼──────────────┼────│  │ │ 휴대폰*[010-1234-5678]  │ │
│ │ ★   │ 홍길동        │ 010-1234-5678│가족│  │ │ 이메일 [hong@test.com]  │ │
│ │      │ 김철수        │ 010-2222-3333│회사│  │ │ 그룹   [가족       ▼]   │ │
│ │      │ 이영희        │ 010-4444-5555│친구│  │ │ 생일   [ ] [2000-01-01▼]│ │
│ │                                     │    │  │ │ [v] 즐겨찾기             │ │
│ │                    <dgvContacts>    │    │  │ │ 메모                     │ │
│ │                                     │    │  │ │ [____________________]  │ │
│ └──────────────────────────────────────────┘  │ │ [____________________]  │ │
│                                              │ │                          │ │
│                         <splitContainer1>    │ │      [ 저장 ] [ 되돌리기 ]│ │
│                         Panel1 │ Panel2      │ └──────────────────────────┘ │
├──────────────────────────────────────────────┴─────────────────────────────┤
│ 3명 / 전체 120명                                                <stsCount>  │
└────────────────────────────────────────────────────────────────────────────┘
```

### 가져오기 결과 대화상자 (`ImportResultForm`)

```
┌─ 가져오기 결과 ─────────────────────────────────────────[X]┐
│ 총 105행 중 100건 추가, 2건 중복 건너뜀, 3건 오류           │
│ ┌──────┬──────────────────────────────────────────────┐   │
│ │ 행   │ 오류 내용                                     │   │
│ │──────┼──────────────────────────────────────────────│   │
│ │ 12   │ 이름이 비어 있습니다.                          │   │
│ │ 47   │ 휴대폰 형식이 올바르지 않습니다: 02-123        │   │
│ │ 88   │ 열 개수가 맞지 않습니다 (기대 6, 실제 4)        │   │
│ └──────┴──────────────────────────────────────────────┘   │
│                         [ 오류 목록 복사 ]  [ 닫기 ]       │
└────────────────────────────────────────────────────────────┘
```

## 컨트롤 목록

| Name | 종류 | 주요 속성 |
|---|---|---|
| `splitContainer1` | SplitContainer | Dock=Fill, FixedPanel=Panel2, Panel2MinSize=280 |
| `dgvContacts` | DataGridView | Dock=Fill, ReadOnly=True, SelectionMode=FullRowSelect, MultiSelect=True, AllowUserToAddRows=False, AllowUserToDeleteRows=False, AutoGenerateColumns=False, RowHeadersVisible=False |
| `colFavorite` | DataGridViewTextBoxColumn | Width=30, ★ 또는 빈칸 표시 (`CellFormatting`) |
| `colName`, `colPhone`, `colGroup` | DataGridViewTextBoxColumn | DataPropertyName 지정, colName AutoSizeMode=Fill |
| `txtName`, `txtPhone`, `txtEmail`, `txtMemo` | TextBox | txtMemo Multiline=True |
| `cboGroup` | ComboBox | DropDownList, Items: 가족/친구/회사/기타 |
| `dtpBirthday` | DateTimePicker | ShowCheckBox=True |
| `chkFavorite` | CheckBox | |
| `btnSave`, `btnRevert` | Button | 변경 없으면 비활성 |
| `toolStrip1` | ToolStrip | `tsbNew`, `tsbDelete`, `tscGroup`(ToolStripComboBox), `tstSearch`(ToolStripTextBox) |
| `bsContacts` | BindingSource | DataSource = Presenter가 넘겨준 `ContactRow` 목록 (View 내부에서만 사용) |

## MVP 구조 (필수)

공통 규칙은 [README의 MVP 구조](../README.md#mvp-구조-모든-과제-필수)를 따른다.

```
05_AddressBook/
  Program.vb
  Models/      Contact.vb, ContactGroup.vb (Enum), ContactBook.vb, ContactValidator.vb, PhoneNumber.vb,
               ContactQuery.vb, ContactRow.vb, ContactDetail.vb,
               IContactRepository.vb, JsonContactRepository.vb,
               ContactCsvImporter.vb, ContactCsvExporter.vb, ImportResult.vb, DuplicatePolicy.vb (Enum)
  Views/       IAddressBookView.vb, AddressBookForm.vb, ImportResultForm.vb
  Presenters/  AddressBookPresenter.vb
05_AddressBook.Tests/
```

| 클래스 | 책임 |
|---|---|
| `ContactBook` (Model) | 연락처 추가/수정/삭제, 휴대폰 중복 확인(V-03), 정렬(F-04) |
| `ContactValidator` | V-01~V-05. **화면 입력 검증과 CSV 행 검증이 같은 클래스를 쓴다** (E-04) |
| `PhoneNumber` | 숫자 추출, 형식 검사, `010-1234-5678` 정규화(F-07) |
| `ContactQuery` | 그룹 + 검색어 필터(F-05, F-06) |
| `ContactCsvImporter` / `Exporter` | CSV 파싱·쓰기, 행 단위 오류/경고 수집 → `ImportResult` (E-01~E-09). 파일 잠김 등 파일 예외는 던진다 |
| `ContactRow` / `ContactDetail` | 그리드 한 줄 표시값 / 상세 패널 입력값 (View와 주고받는 DTO) |
| `AddressBookPresenter` | 선택·편집 상태(보기/새로 만들기/수정 중), 행 이동 시 저장 질문(F-02, E-15), 검색, 가져오기/내보내기 흐름, 상태바 문구 |
| `AddressBookForm` (View) | 그리드·상세 패널 표시, 생일 행 배경색, 파일 대화상자, `ImportResultForm` 표시(표시 전용 창이므로 Presenter 없음) |

```vb
Public Interface IAddressBookView
    ' 목록
    Sub ShowContacts(rows As IReadOnlyList(Of ContactRow))
    Property SelectedIds As IReadOnlyList(Of Guid)        ' Set: Presenter가 선택 복원(F-02 취소 시)
    ReadOnly Property SearchText As String
    ReadOnly Property SelectedGroup As ContactGroup?      ' Nothing = 전체
    Sub ShowCount(text As String)
    ' 상세
    Sub ShowDetail(detail As ContactDetail)               ' Nothing이면 비우고 비활성 (E-13, E-14)
    Function ReadDetail() As ContactDetail
    Property DetailEnabled As Boolean
    Property SaveEnabled As Boolean                       ' 변경 있을 때만
    Sub SetFieldError(field As ContactField, message As String)
    Sub FocusField(field As ContactField)
    Property DeleteEnabled As Boolean
    ' 대화
    Function AskOpenCsvPath() As String
    Function AskSaveCsvPath() As String
    Function AskDuplicatePolicy() As DuplicatePolicy      ' 건너뛰기/덮어쓰기/취소 (E-05)
    Function AskExportScope() As ExportScope?             ' 현재 목록/전체/취소 (F-10)
    Function AskSaveChanges() As SaveChangesChoice
    Function Confirm(message As String) As Boolean
    Sub ShowInfo(message As String)
    Sub ShowError(message As String)
    Sub ShowImportResult(result As ImportResult)
    Sub SetBusy(isBusy As Boolean)                        ' 대기 커서 (E-12)

    Event SelectionChanged As EventHandler
    Event DetailEdited As EventHandler                    ' 상세 패널 아무 값이나 바뀜
    Event NewRequested As EventHandler
    Event SaveRequested As EventHandler
    Event RevertRequested As EventHandler
    Event DeleteRequested As EventHandler
    Event FilterChanged As EventHandler
    Event ImportRequested As EventHandler
    Event ExportRequested As EventHandler
End Interface
```

### 구조 점검 항목

| ID | 점검 |
|---|---|
| A-01 | `TextFieldParser`, `StreamWriter`는 Importer/Exporter에만 있다. Presenter는 경로만 넘긴다. |
| A-02 | 휴대폰 정규화·형식 검사 코드가 `PhoneNumber` 한 곳에만 있다 (화면 저장, 검색, CSV 가져오기가 공유). |
| A-03 | View의 `BindingSource`는 `ContactRow`에만 연결된다. 상세 패널 컨트롤은 `Contact` 모델에 직접 바인딩하지 않는다 (되돌리기와 저장 질문을 Presenter가 통제하기 위함). |
| A-04 | `ContactCsvImporter`는 문자열/스트림 입력으로도 테스트할 수 있다 (`Import(reader As TextReader, ...)`). |

## 기능 요구사항

| ID | 요구사항 |
|---|---|
| F-01 | 그리드 행을 선택하면 오른쪽 상세 패널에 해당 연락처가 표시된다. |
| F-02 | 상세 패널에서 수정 후 `저장`하면 그리드에 반영된다. `되돌리기`는 마지막 저장 상태로 복원. **수정 중에는 그리드의 행 이동 시 "변경 내용을 저장할까요?"** (예/아니요/취소) |
| F-03 | `새 연락처`를 누르면 빈 상세 패널이 나오고 이름 칸에 포커스. 저장해야 목록에 추가된다. |
| F-04 | 정렬: 즐겨찾기 먼저, 그 다음 이름 가나다순. 그리드 헤더 클릭 정렬은 선택 사항. |
| F-05 | 검색어는 이름/휴대폰/이메일 중 하나라도 부분 일치하면 표시. 휴대폰은 하이픈 무시(`01012`로 검색해도 `010-1234-…` 일치). |
| F-06 | 그룹 콤보와 검색어는 동시에 적용. 검색칸 옆 `X`로 검색어 초기화. **Ctrl+F** 로 검색칸 포커스. |
| F-07 | 휴대폰 번호는 입력 시 숫자만 받아 저장할 때 `010-1234-5678` 형식으로 자동 정규화한다. |
| F-08 | 여러 행 선택 후 삭제 가능. 확인 메시지에 이름 표시 ("홍길동 외 2명을 삭제할까요?"). |
| F-09 | `파일 > CSV 가져오기`: 컬럼 순서 `이름,휴대폰,이메일,그룹,생일,메모`, 첫 줄은 헤더. UTF-8/EUC-KR 모두 지원. |
| F-10 | `파일 > CSV 내보내기`: 현재 **필터된 목록만** 내보낼지 전체를 내보낼지 묻는다. Excel에서 한글이 깨지지 않게 **UTF-8 BOM**으로 저장. |
| F-11 | 데이터는 `contacts.json`에 자동 저장/로드 (03번 과제의 저장 로직 재사용). |
| F-12 | 상태바에 `표시 N명 / 전체 M명`. |
| F-13 | 오늘이 생일인 연락처는 행 배경을 연노랑으로 표시하고, 시작 시 "오늘 생일: 홍길동" 알림. |

## 예외/검증 요구사항

### 입력 검증

| ID | 대상 | 규칙 | 메시지 |
|---|---|---|---|
| V-01 | 이름 | 필수, 1~30자 | 이름을 입력하세요. |
| V-02 | 휴대폰 | 필수. 숫자만 추출했을 때 `01[016789]`로 시작하는 10~11자리 | 휴대폰 번호 형식이 올바르지 않습니다. |
| V-03 | 휴대폰 | 다른 연락처와 중복 불가 (정규화된 값 기준) | 이미 '{이름}'(으)로 등록된 번호입니다. |
| V-04 | 이메일 | 선택. 입력했다면 형식 검사 | 이메일 형식이 올바르지 않습니다. |
| V-05 | 생일 | 미래 날짜 불가 | 생일은 오늘 이후일 수 없습니다. |
| V-06 | 메모 | 최대 500자 | (MaxLength로 차단) |

### CSV 가져오기 예외

| ID | 상황 | 기대 동작 |
|---|---|---|
| E-01 | 파일이 비어 있음 / 헤더만 있음 | "가져올 데이터가 없습니다." |
| E-02 | 헤더가 예상과 다름 | "CSV 형식이 맞지 않습니다. 첫 줄은 '이름,휴대폰,이메일,그룹,생일,메모' 이어야 합니다." — 전체 중단 |
| E-03 | 특정 행의 열 개수가 다름 | 해당 행만 오류 목록에 추가하고 **나머지 행은 계속 처리** |
| E-04 | 특정 행이 V-01~V-05 위반 | 해당 행만 오류 처리, 메시지는 V-xx 문구 사용 |
| E-05 | 기존 연락처와 휴대폰 중복 | 가져오기 시작 전 "중복된 번호가 있으면? (건너뛰기 / 덮어쓰기 / 취소)" 선택에 따름 |
| E-06 | CSV 파일 **내부에서** 휴대폰 중복 | 먼저 나온 행 유지, 뒤의 행은 오류 "파일 내 N행과 번호 중복" |
| E-07 | 그룹 값이 목록에 없음 (`동호회`) | 오류가 아니라 `기타`로 대체 (경고 목록에 기록) |
| E-08 | 생일 형식이 `2000-01-01`, `2000/01/01`, `20000101` 중 하나가 아님 | 생일만 비우고 가져옴 (경고) |
| E-09 | 값에 쉼표·따옴표·줄바꿈 포함 (`"서울, 강남구"`, `"그는 ""안녕"" 이라 했다"`) | RFC 4180 규칙에 따라 정상 파싱 |
| E-10 | 파일이 Excel에서 열려 있어 잠김 | "파일이 다른 프로그램에서 사용 중입니다. Excel을 닫고 다시 시도하세요." |
| E-11 | 1건 이상 오류/경고 발생 | 처리 완료 후 `ImportResultForm` 표시. **가져온 건은 유지**(전체 롤백 아님) |
| E-12 | 1만 행 이상 | 가져오는 동안 커서를 대기(`Cursors.WaitCursor`)로, `BindingSource.RaiseListChangedEvents=False`로 성능 확보 |

### 기타

| ID | 상황 | 기대 동작 |
|---|---|---|
| E-13 | 목록이 비어 있음 | 상세 패널 비활성, 삭제 버튼 비활성 |
| E-14 | 검색 결과 0건 | 그리드 비우고 상세 패널 비활성, 상태바 `0명 / 전체 M명` |
| E-15 | 수정 중 검색어를 바꿔 편집 중인 행이 목록에서 사라짐 | 행 이동과 동일하게 저장 여부 질문 |
| E-16 | 내보내기 경로에 같은 이름 파일 | SaveFileDialog의 덮어쓰기 확인 사용 |

## 테스트 시나리오

- [ ] 새 연락처 → 휴대폰 `01012345678` 입력 → 저장 → 그리드에 `010-1234-5678` 표시
- [ ] 같은 번호로 또 추가 → V-03
- [ ] 수정 중 다른 행 클릭 → 질문 → 취소 → 원래 행 선택 유지
- [ ] 즐겨찾기 체크 → 목록 맨 위로 이동, ★ 표시
- [ ] 검색 `1234` → 하이픈 있는 번호도 검색됨
- [ ] 그룹 `회사` + 검색어 → 교집합
- [ ] 아래 CSV 가져오기 → 결과 대화상자에 오류 3건 / 경고 2건, 정상 행은 추가됨

```csv
이름,휴대폰,이메일,그룹,생일,메모
김가나,010-1111-2222,kim@test.com,친구,1990-05-05,
,010-1111-3333,,친구,,이름 없음
박다라,02-123-4567,,회사,,유선번호
이마바,01011112222,,가족,,파일 내 중복
최사아,010-5555-6666,,동호회,1985/12/25,"서울, 강남구"
정자차,010-7777-8888,jung@,기타,어제,"그는 ""안녕"" 이라 했다"
한카타,010-9999-0000
```

- [ ] 내보내기 → Excel로 열어 한글/쉼표/따옴표가 든 메모가 정상인지 확인
- [ ] 내보낸 CSV를 다시 가져오기 (덮어쓰기 선택) → 데이터 동일
- [ ] Excel로 CSV를 연 채로 가져오기 → E-10
- [ ] 1만 행 CSV 생성 후 가져오기 → 수 초 이내 완료, UI 멈춤 최소화

### 단위 테스트 (권장)

- [ ] `ContactCsvImporter`: 위 CSV를 `StringReader`로 넣었을 때 오류 행 번호와 메시지, 경고 2건(E-07, E-08)
- [ ] `PhoneNumber`: `01012345678`, `010-1234-5678`, `010 1234 5678` → 모두 같은 정규화 결과, `02-123-4567` → 실패
- [ ] `AddressBookPresenter` + Fake View: 상세 편집(`DetailEdited`) 후 `SelectionChanged` → `AskSaveChanges`가 `Cancel` 반환 → `SelectedIds`가 이전 Id로 복원됨
- [ ] Fake View: `AskDuplicatePolicy`가 `Cancel` 반환 → 연락처 수 변화 없음

## 힌트

- CSV 파서는 직접 짜도 좋지만(좋은 연습입니다!), `Microsoft.VisualBasic.FileIO.TextFieldParser`가 기본 제공됩니다. `HasFieldsEnclosedInQuotes = True`, `SetDelimiters(",")`.
- `TextFieldParser.LineNumber`로 오류 행 번호를 얻을 수 있습니다. (다음에 읽을 줄 번호이므로 주의)
- 가져오기 결과는 별도 클래스로 모으세요.

```vb
Public Class ImportResult
    Public Property TotalRows As Integer
    Public Property Added As Integer
    Public Property Skipped As Integer
    Public ReadOnly Property Errors As New List(Of (Row As Integer, Message As String))
    Public ReadOnly Property Warnings As New List(Of (Row As Integer, Message As String))
End Class
```

- 상세 패널은 바인딩 대신 `ShowDetail` / `ReadDetail`로 값을 주고받습니다. "되돌리기"는 Presenter가 마지막 저장된 `ContactDetail`을 다시 `ShowDetail` 하면 끝입니다.
- 필터링은 Presenter가 `ContactQuery`로 걸러낸 `ContactRow` 목록을 `ShowContacts`로 넘기고, View는 `bsContacts.DataSource`만 교체합니다.
- 행 이동 시 저장 질문(F-02): `DataGridView`의 선택 변경은 취소할 수 없으므로, Presenter가 "직전 선택 Id"를 기억해 두었다가 사용자가 `취소`를 고르면 `_view.SelectedIds = {이전 Id}`로 되돌립니다. 이때 다시 `SelectionChanged`가 오므로 재진입 방지 플래그가 필요합니다.

## 확장 과제

1. 데이터 저장소를 JSON에서 SQLite(`Microsoft.Data.Sqlite`)로 교체 — `SqliteContactRepository`만 추가하고 `Program.vb`의 조립 한 줄만 바뀌는지 확인
2. vCard(`.vcf`) 내보내기
3. 그리드에서 직접 편집(인라인 편집) 모드 추가 + `CellValidating`으로 검증
