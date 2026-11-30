# 03. 할 일 목록 (To-Do)

> 난이도 ★★☆☆☆ · 예상 소요 4~5시간

## 목표

할 일을 추가/수정/삭제/완료 처리하고, 프로그램을 껐다 켜도 유지되도록 JSON 파일로 저장하는 To-Do 앱을 만든다. **데이터(클래스)와 화면(ListView)을 분리**해서 관리하는 감각을 익힌다.

## 학습 포인트

- `ListView` (View=Details, 컬럼, `CheckBoxes`, `FullRowSelect`, `Tag` 속성)
- 데이터 클래스(`TodoItem`)와 `List(Of TodoItem)` — 화면은 데이터를 "그리는" 역할만
- 선택 상태에 따라 버튼 활성/비활성 (`UpdateButtons()` 패턴)
- `System.Text.Json` 직렬화/역직렬화
- 파일 I/O 예외: `IOException`, `UnauthorizedAccessException`, `JsonException`
- `Form.Load` / `Form.FormClosing`
- 행 색상 변경 (마감 지남 → 빨간색, 완료 → 회색 취소선)
- **MVP**: 화면 표시용 행 모델(`TodoRow`), 저장소 인터페이스(`ITodoRepository`) 주입, 편집 모드 상태를 Presenter가 관리

## UI 배치도

```
┌─ 할 일 목록 ──────────────────────────────────────────────[_][□][X]┐
│ 할 일   [______________________________________]  <txtTitle>        │
│ 마감일  [2026-12-01 ▼] <dtpDue>   우선순위 [보통 ▼] <cboPriority>    │
│                                     [  추가  ] [  수정  ] [ 취소 ]   │
│                                     <btnAdd>   <btnUpdate><btnCancelEdit>│
│─────────────────────────────────────────────────────────────────── │
│ 보기: (•)전체 ( )진행중 ( )완료    검색 [__________] <txtSearch>      │
│       <rdoAll><rdoActive><rdoDone>                                  │
│ ┌──────────────────────────────────────────────────────────────┐   │
│ │ [v]│ 할 일                    │ 마감일     │ 우선순위 │ 상태    │   │
│ │────┼──────────────────────────┼────────────┼──────────┼────────│   │
│ │ [ ]│ 보고서 작성               │ 2026-11-28 │ 높음     │ 기한초과│ ← 빨강
│ │ [ ]│ 장보기                   │ 2026-12-02 │ 보통     │ 진행중  │   │
│ │ [v]│ ~~운동하기~~              │ 2026-11-30 │ 낮음     │ 완료    │ ← 회색
│ │                                                   <lvwTodos> │   │
│ └──────────────────────────────────────────────────────────────┘   │
│ [ 선택 삭제 ] [ 완료 항목 정리 ]                                      │
│ <btnDelete>   <btnClearDone>                                        │
├────────────────────────────────────────────────────────────────────┤
│ 전체 3 · 진행중 2 · 완료 1 · 기한초과 1   <stsSummary> (StatusStrip)  │
└────────────────────────────────────────────────────────────────────┘
```

## 컨트롤 목록

| Name | 종류 | 주요 속성 |
|---|---|---|
| `txtTitle` | TextBox | MaxLength=100, Anchor=Top,Left,Right |
| `dtpDue` | DateTimePicker | Format=Short, **ShowCheckBox=True** (체크 해제 = 마감일 없음) |
| `cboPriority` | ComboBox | DropDownList, Items: 높음/보통/낮음, 기본값 보통 |
| `btnAdd` | Button | 폼의 AcceptButton |
| `btnUpdate` | Button | 편집 모드에서만 보임 (Visible) |
| `btnCancelEdit` | Button | 편집 모드에서만 보임 |
| `rdoAll`/`rdoActive`/`rdoDone` | RadioButton | 필터 |
| `txtSearch` | TextBox | 입력 즉시 필터링 |
| `lvwTodos` | ListView | View=Details, CheckBoxes=True, FullRowSelect=True, GridLines=True, MultiSelect=True, HideSelection=False, Anchor=전체 |
| `btnDelete` | Button | 선택 없으면 비활성 |
| `btnClearDone` | Button | 완료 항목 없으면 비활성 |
| `stsSummary` | ToolStripStatusLabel | StatusStrip 안 |

## 데이터 모델

```vb
Public Class TodoItem
    Public Property Id As Guid = Guid.NewGuid()
    Public Property Title As String
    Public Property DueDate As Date?          ' 마감일 없음 = Nothing
    Public Property Priority As Integer       ' 0=높음, 1=보통, 2=낮음
    Public Property IsDone As Boolean
    Public Property CreatedAt As Date = Date.Now
    Public Property CompletedAt As Date?
End Class
```

## MVP 구조 (필수)

공통 규칙은 [README의 MVP 구조](../README.md#mvp-구조-모든-과제-필수)를 따른다.

```
03_TodoList/
  Program.vb
  Models/      TodoItem.vb, TodoList.vb, TodoFilter.vb, TodoRow.vb, RowState.vb (Enum),
               ITodoRepository.vb, JsonTodoRepository.vb, IClock.vb, SystemClock.vb
  Views/       ITodoView.vb, TodoForm.vb
  Presenters/  TodoPresenter.vb
03_TodoList.Tests/   FakeTodoView.vb, InMemoryTodoRepository.vb, FakeClock.vb, TodoPresenterTests.vb
```

| 클래스 | 책임 |
|---|---|
| `TodoList` (Model) | 항목 CRUD, 완료 처리, 중복 제목 확인, 정렬(F-02)·필터(F-08)·요약 개수(F-10) 계산 |
| `ITodoRepository` / `JsonTodoRepository` | `Load() As TodoLoadResult`(항목 목록 + 사용자에게 알릴 경고 문구, 없으면 `Nothing`), `Save(items)`. 파일 경로, 폴더 생성(E-08), 손상 파일 백업(E-07), 개별 항목 보정(E-12)은 **저장소 구현 안에** 있다 |
| `IClock` | `Today As Date`. 기한초과/오늘마감 판단과 E-03에 사용 — 테스트에서 날짜 고정 |
| `TodoRow` | 화면 한 줄에 필요한 값만: `Id`, `Title`, `DueText`, `PriorityText`, `StatusText`, `IsDone`, `State As RowState`(Normal/DueToday/Overdue/Done), `IsEditing` |
| `TodoPresenter` | 이벤트 처리, 검증(E-01~E-05), 편집 모드 상태(F-04, F-05), 자동 저장과 저장 실패 상태 관리(E-09, E-10), 버튼 활성화 결정 |
| `TodoForm` (View) | `TodoRow` 목록을 ListView로 그림, `RowState`에 맞춰 색·취소선 적용, 컨트롤 이벤트 전달 |

```vb
Public Interface ITodoView
    ' 입력 영역
    Property TitleText As String
    Property DueDate As Date?            ' DateTimePicker 체크 해제 = Nothing
    Property Priority As Integer
    Property IsEditMode As Boolean       ' True면 추가 버튼 숨김, 수정/취소 버튼 표시
    ' 목록
    Sub ShowRows(rows As IReadOnlyList(Of TodoRow))
    ReadOnly Property SelectedIds As IReadOnlyList(Of Guid)
    ReadOnly Property Filter As TodoFilter          ' 라디오 버튼 상태
    ReadOnly Property SearchText As String
    Sub ShowSummary(text As String)
    Property DeleteEnabled As Boolean
    Property ClearDoneEnabled As Boolean
    ' 대화
    Sub FocusTitle()
    Sub ShowWarning(message As String)
    Sub ShowError(message As String)
    Function Confirm(message As String) As Boolean

    Event AddRequested As EventHandler
    Event UpdateRequested As EventHandler
    Event CancelEditRequested As EventHandler
    Event EditRequested As EventHandler(Of IdEventArgs)        ' 더블클릭
    Event DoneToggled As EventHandler(Of DoneToggledEventArgs)  ' 체크박스 (Id, IsDone)
    Event DeleteRequested As EventHandler                      ' 버튼 / Delete 키
    Event ClearDoneRequested As EventHandler
    Event FilterChanged As EventHandler                        ' 라디오 / 검색어
    Event SelectionChanged As EventHandler
    Event ClosingRequested As EventHandler(Of CancelEventArgs) ' FormClosing → E-10
End Interface
```

### 구조 점검 항목

| ID | 점검 |
|---|---|
| A-01 | `TodoForm.vb`에 정렬·필터·날짜 비교 코드가 없다. 받은 `TodoRow` 순서 그대로 그린다. |
| A-02 | 색상 결정은 `RowState` → 색상 매핑 한 곳(View)뿐이다. Presenter/Model에 `Color`가 없다. |
| A-03 | `ListViewItem.Tag`에는 `TodoItem`이 아니라 `Id`(Guid)만 넣는다. View가 Model 객체를 직접 수정할 수 없게 하기 위함. |
| A-04 | 파일 경로 문자열은 `JsonTodoRepository`에만 있다. 테스트는 `InMemoryTodoRepository`로 파일 없이 돈다. |

## 기능 요구사항

| ID | 요구사항 |
|---|---|
| F-01 | 할 일·마감일·우선순위를 입력하고 `추가`(또는 Enter)하면 목록에 추가되고 입력칸이 초기화된다. |
| F-02 | 목록은 **미완료 → 완료** 순, 그 안에서 **마감일 빠른 순**(마감일 없음은 맨 뒤), 같으면 **우선순위 높은 순**으로 정렬된다. |
| F-03 | 체크박스를 체크하면 완료 처리(`CompletedAt` 기록), 해제하면 진행중으로 돌아간다. |
| F-04 | 항목을 더블클릭하면 **편집 모드**: 위쪽 입력칸에 값이 채워지고, `추가` 대신 `수정`/`취소` 버튼이 보인다. 편집 중인 행은 굵게 표시한다. |
| F-05 | 편집 모드에서 `수정`하면 내용이 반영되고, `취소`(또는 Esc)하면 원래 상태로 돌아간다. |
| F-06 | `선택 삭제`는 여러 개 선택 삭제 가능. "N개 항목을 삭제할까요?" 확인 후 삭제. **Delete 키**로도 동작. |
| F-07 | `완료 항목 정리`는 완료된 항목만 일괄 삭제 (확인 메시지 포함). |
| F-08 | 필터(전체/진행중/완료)와 검색어(제목 부분 일치, 대소문자 무시)는 **동시에** 적용된다. |
| F-09 | 마감일이 오늘보다 이전이고 미완료면 행 글자색 빨강 + 상태 "기한초과". 오늘 마감이면 주황 + "오늘마감". 완료는 회색 + 취소선. |
| F-10 | 하단 상태바에 전체/진행중/완료/기한초과 개수를 항상 최신으로 표시한다. |
| F-11 | 프로그램 시작 시 `%AppData%\TodoApp\todos.json`에서 불러오고, 변경이 있을 때마다 자동 저장한다. |
| F-12 | ListView 컬럼 헤더 클릭 시 해당 컬럼으로 정렬 (같은 컬럼 다시 클릭 시 역순). — *선택 사항* |

## 예외/검증 요구사항

| ID | 상황 | 기대 동작 |
|---|---|---|
| E-01 | 할 일 제목이 비었거나 공백만 있음 | "할 일을 입력하세요." 메시지, 포커스 이동. 추가하지 않음 |
| E-02 | 같은 제목의 **미완료** 항목이 이미 있음 (대소문자/앞뒤 공백 무시) | "이미 같은 할 일이 있습니다. 그래도 추가할까요?" (예/아니요) |
| E-03 | 신규 추가 시 마감일이 오늘 이전 | "마감일이 이미 지났습니다. 그래도 추가할까요?" (예/아니요) |
| E-04 | 편집 모드 중에 다른 항목을 더블클릭 | "수정 중인 내용이 있습니다. 취소하고 다른 항목을 편집할까요?" |
| E-05 | 편집 중인 항목을 삭제하려고 함 | 편집 모드를 먼저 종료한 뒤 삭제 |
| E-06 | 시작 시 저장 파일이 없음 | 오류 없이 빈 목록으로 시작 (최초 실행) |
| E-07 | 저장 파일이 깨짐 (JSON 형식 오류) | "저장된 데이터를 읽을 수 없습니다. 손상된 파일은 todos.json.bak 으로 백업하고 새로 시작합니다." → 백업 후 빈 목록 |
| E-08 | 저장 폴더가 없음 | 자동 생성 (`Directory.CreateDirectory`) |
| E-09 | 저장 실패 (파일이 읽기 전용, 권한 없음, 다른 프로그램이 사용 중) | "저장에 실패했습니다: {원인}" 메시지. **메모리상 데이터는 유지**하고 프로그램은 계속 동작 |
| E-10 | 저장 실패 상태에서 종료하려 함 | "저장되지 않은 변경 사항이 있습니다. 그래도 종료할까요?" |
| E-11 | 선택된 항목 없이 Delete 키 | 아무 일도 일어나지 않음 (오류 메시지도 없음) |
| E-12 | JSON 안의 개별 항목 값이 이상함 (Title이 null, Priority=99) | 해당 항목은 보정(Title="(제목 없음)", Priority=1)하거나 건너뛰고 나머지는 정상 로드 |

## 테스트 시나리오

- [ ] 최초 실행 → 빈 목록, 오류 없음, `%AppData%\TodoApp` 폴더 생성 확인 (첫 저장 후)
- [ ] 마감일 다른 3개 추가 → 정렬 순서 확인, 마감일 체크 해제한 항목은 맨 아래
- [ ] 공백만 입력 후 추가 → E-01
- [ ] 같은 제목 추가 → E-02, 아니요 선택 시 추가 안 됨
- [ ] 어제 날짜로 추가 → E-03, 예 선택 시 빨간색 "기한초과"로 표시
- [ ] 체크 → 회색 취소선 + 목록 아래로 이동 + 상태바 개수 변화
- [ ] 더블클릭 → 편집 모드 → 수정 → 반영 / Esc → 원복
- [ ] 편집 중 다른 항목 더블클릭 → E-04
- [ ] 3개 선택 후 Delete 키 → "3개 항목을 삭제할까요?"
- [ ] "진행중" 필터 + 검색어 입력 → 두 조건 모두 만족하는 항목만 표시
- [ ] 프로그램 종료 후 재실행 → 데이터 그대로 (완료 여부, 마감일 없음 포함)
- [ ] `todos.json`을 메모장으로 열어 `{` 하나 지우고 실행 → E-07, `.bak` 파일 생성 확인
- [ ] `todos.json` 속성을 읽기 전용으로 바꾸고 항목 추가 → E-09, 프로그램 계속 동작
- [ ] 그 상태로 종료 → E-10

### Presenter 단위 테스트 (권장)

- [ ] `FakeClock.Today = 2026-11-30`, 마감 11-29 미완료 항목 → `ShowRows`로 받은 행의 `State = Overdue`
- [ ] 같은 제목 추가 시 `Confirm`이 `False`를 반환하도록 설정 → 항목 수 변화 없음 (E-02)
- [ ] 편집 중 다른 항목 `EditRequested` → `Confirm` 호출됨 (E-04)
- [ ] 저장소의 `Save`가 `IOException`을 던지도록 설정 → `ShowError` 1회, 항목은 메모리에 남음, `ClosingRequested`에서 `Confirm` 호출 (E-09, E-10)

## 힌트

```vb
' ── Presenter: 화면 갱신 지시는 한 곳에서만 (데이터 → TodoRow → View)
Private Sub RefreshView()
    Dim rows = _todoList.Query(_view.Filter, _view.SearchText) _
                        .Select(Function(t) TodoRow.From(t, _clock.Today, isEditing:=(t.Id = _editingId))) _
                        .ToList()
    _view.ShowRows(rows)
    _view.ShowSummary(_todoList.GetSummary(_clock.Today).ToString())
    UpdateButtons()      ' _view.DeleteEnabled = ..., _view.ClearDoneEnabled = ...
End Sub

' ── View: 받은 행을 그대로 그리기만 한다
Public Sub ShowRows(rows As IReadOnlyList(Of TodoRow)) Implements ITodoView.ShowRows
    _isRendering = True
    lvwTodos.BeginUpdate()
    Try
        lvwTodos.Items.Clear()
        For Each r In rows
            Dim item As New ListViewItem(r.Title) With {.Tag = r.Id, .Checked = r.IsDone}
            item.SubItems.AddRange({r.DueText, r.PriorityText, r.StatusText})
            ApplyStyle(item, r.State, r.IsEditing)   ' RowState → 색/취소선/굵게
            lvwTodos.Items.Add(item)
        Next
    Finally
        lvwTodos.EndUpdate()
        _isRendering = False
    End Try
End Sub
```

- **함정**: `ShowRows()` 안에서 `.Checked = True`를 설정하면 `ItemChecked` 이벤트가 발생합니다. 그리는 중에는 `_isRendering` 플래그로 `DoneToggled` 이벤트를 발생시키지 마세요. (이건 순수 UI 문제이므로 View에서 해결)
- 저장 시 원자적 쓰기: 임시 파일에 먼저 쓰고 `File.Replace`(또는 `File.Move(…, overwrite:=True)`)로 교체하면 저장 중 강제 종료돼도 파일이 깨지지 않습니다.
- 경로: `Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData), "TodoApp", "todos.json")`

## 확장 과제

1. 실행 취소(Ctrl+Z) — 마지막 삭제를 되돌리기
2. 드래그 앤 드롭으로 순서 바꾸기 (정렬 기준에 "사용자 지정 순서" 추가)
3. 마감 1시간 전 `NotifyIcon` 풍선 알림 (`Timer` 사용)
