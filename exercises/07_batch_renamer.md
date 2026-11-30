# 07. 파일 일괄 이름 변경기

> 난이도 ★★★★☆ · 예상 소요 8~10시간

## 목표

폴더 안의 파일들을 규칙에 따라 한꺼번에 이름을 바꾸는 도구를 만든다. **오래 걸리는 작업을 UI가 멈추지 않게** 비동기로 처리하고, 진행률 표시·취소·부분 실패·되돌리기까지 구현한다. "실제 파일을 건드리는" 프로그램이므로 **미리보기와 안전장치**가 핵심이다.

## 학습 포인트

- `Async`/`Await`, `Task.Run` — UI 스레드와 작업 스레드 구분
- `IProgress(Of T)` / `Progress(Of T)` 로 진행률 안전하게 보고
- `CancellationTokenSource` 로 취소
- 크로스 스레드 예외(`InvalidOperationException: Cross-thread operation not valid`)가 왜 나는지 이해
- 작업 중 UI 잠금/해제 패턴
- `FolderBrowserDialog`, `Directory.EnumerateFiles`
- 이름 충돌(A→B, B→A 순환 포함) 처리
- 정규식 치환 (`Regex.Replace`, 그룹 `$1`)
- **MVP**: 비동기 Presenter(`Async Function … As Task`), WinForms `Timer` 없이 Presenter에서 디바운스, 파일 시스템 추상화(`IFileSystem`)로 실제 파일 없이 테스트

## UI 배치도

```
┌─ 파일 일괄 이름 변경기 ─────────────────────────────────────────────────[_][□][X]┐
│ 폴더  [C:\Photos\2026_여행____________________________] [찾아보기] <txtFolder><btnBrowse>│
│ 필터  [*.jpg;*.png_____] <txtFilter>   [ ] 하위 폴더 포함 <chkRecursive>  [불러오기] │
│                                                                    <btnLoad>    │
│ ┌─ 규칙 ──────────────────────────────────────────────────────────────────────┐ │
│ │ (•) 찾아 바꾸기   찾기 [IMG_____]  바꾸기 [여행_____]  [ ] 정규식 [ ] 대소문자  │ │
│ │ ( ) 일련번호      형식 [제주_{n}__]  시작 [1 ▲▼]  자릿수 [3 ▲▼]  정렬 [이름순▼]│ │
│ │ ( ) 대소문자      [소문자로      ▼]                                           │ │
│ │ ( ) 앞/뒤에 추가  앞 [________]  뒤 [________]  (확장자 앞)                    │ │
│ │ [v] 확장자는 변경하지 않음  <chkKeepExt>                                       │ │
│ └───────────────────────────────────────────────────────────────── <grpRule> ─┘ │
│ ┌────┬─────────────────────────┬─────────────────────────┬──────────────────┐ │
│ │ [v]│ 현재 이름                │ 새 이름                  │ 상태              │ │
│ │────┼─────────────────────────┼─────────────────────────┼──────────────────│ │
│ │ [v]│ IMG_0001.jpg            │ 제주_001.jpg            │ 변경 예정         │ │
│ │ [v]│ IMG_0002.jpg            │ 제주_002.jpg            │ 변경 예정         │ │
│ │ [ ]│ desktop.ini             │ desktop.ini             │ 변경 없음 (회색)   │ │
│ │ [v]│ IMG_0003.JPG            │ 제주_002.jpg            │ ⚠ 이름 중복 (빨강) │ │
│ │                                                          <dgvPreview>       │ │
│ └──────────────────────────────────────────────────────────────────────────────┘ │
│ ████████████████░░░░░░░░░░  142 / 230  IMG_0142.jpg   <pbProgress><lblProgress> │
│                                     [ 실행 ] [ 취소 ] [ 되돌리기 ] [ 로그 저장 ]  │
│                                     <btnRun><btnCancel><btnUndo><btnSaveLog>    │
├──────────────────────────────────────────────────────────────────────────────────┤
│ 230개 파일 · 변경 예정 228 · 충돌 1 · 변경 없음 1                    <stsSummary> │
└──────────────────────────────────────────────────────────────────────────────────┘
```

규칙 영역은 선택한 라디오 버튼에 해당하는 줄만 활성화된다(나머지 입력칸은 `Enabled=False`).

## 컨트롤 목록

| Name | 종류 | 주요 속성 |
|---|---|---|
| `txtFolder` | TextBox | 직접 입력 가능, 폴더 드래그 앤 드롭 지원 |
| `btnBrowse` | Button | `FolderBrowserDialog` |
| `txtFilter` | TextBox | 기본 `*.*`, 세미콜론으로 여러 패턴 |
| `chkRecursive` | CheckBox | |
| `rdoReplace`/`rdoSequence`/`rdoCase`/`rdoAffix` | RadioButton | 규칙 선택 |
| `txtFind`, `txtReplace`, `chkRegex`, `chkMatchCase` | | 찾아 바꾸기 |
| `txtSeqFormat`, `numSeqStart`, `numSeqDigits`, `cboSeqOrder` | | 일련번호. `{n}` 위치에 번호. 정렬: 이름순/이름 역순/수정일순/크기순 |
| `cboCase` | ComboBox | 소문자로 / 대문자로 / 단어 첫 글자 대문자 |
| `dgvPreview` | DataGridView | VirtualMode 권장(대량 파일), 체크박스 컬럼만 편집 가능 |
| `pbProgress` | ProgressBar | |
| `btnRun` | Button | 충돌이 1개라도 있으면 비활성 |
| `btnCancel` | Button | 작업 중에만 활성 |
| `btnUndo` | Button | 직전 실행이 있을 때만 활성 |

## MVP 구조 (필수)

공통 규칙은 [README의 MVP 구조](../README.md#mvp-구조-모든-과제-필수)를 따른다. 솔루션 3분할(A-07)과 단위 테스트(A-08) 필수.

```
BatchRenamer.sln
├─ BatchRenamer.Core/              (net8.0)
│   Models/      FileEntry.vb, RuleSettings.vb (규칙 종류 + 입력값 DTO), PreviewRow.vb, RenameStatus.vb (Enum),
│                RenamePlan.vb, RenameResult.vb, RenameProgress.vb, UndoRecord.vb
│   Rules/       IRenameRule.vb, ReplaceRule.vb, SequenceRule.vb, CaseRule.vb, AffixRule.vb, RuleFactory.vb
│   Services/    IFileSystem.vb, PhysicalFileSystem.vb      ' File/Directory API는 여기에만
│                FileScanner.vb      ' 목록 읽기 + 시스템 폴더 차단(E-02) + 접근 불가 폴더 수집(E-03)
│                PreviewBuilder.vb   ' 새 이름 계산 + 상태 판정(E-06~E-12) — 순수 계산
│                Renamer.vb          ' 2단계 이름 변경, 부분 실패, 취소 시 복원(E-13~E-17)
│                IUndoStore.vb, JsonUndoStore.vb, RenameLogWriter.vb
│   Views/       IRenamerView.vb
│   Presenters/  RenamerPresenter.vb
├─ BatchRenamer.WinForms/          (net8.0-windows)
│   Program.vb, RenamerForm.vb
└─ BatchRenamer.Tests/
    InMemoryFileSystem.vb, FakeRenamerView.vb, PreviewBuilderTests.vb, RenamerTests.vb, RenamerPresenterTests.vb
```

| 클래스 | 책임 |
|---|---|
| `IRenameRule` 구현들 | `Apply(entry, index) As String` — 파일 하나의 새 이름(확장자 처리 포함, F-06). 정규식 오류는 `RuleFactory`가 생성 시점에 검출 |
| `PreviewBuilder` | 파일 목록 + 규칙 + 체크 상태 → `PreviewRow` 목록. 중복 판정은 **대소문자 무시**(E-10) |
| `Renamer` | `Execute(plan, progress, token) As RenameResult`. `IFileSystem`만 사용하므로 메모리 파일 시스템으로 테스트 가능 |
| `RenamerPresenter` | 디바운스(F-02), 불러오기/실행/되돌리기 비동기 흐름, 작업 중 잠금 상태(F-08), 닫기 요청 처리(E-18), 결과 요약 문구 |
| `RenamerForm` (View) | 컨트롤 ↔ `RuleSettings`, 라디오 버튼에 따른 입력칸 활성화(순수 표시), `PreviewRow.Status` → 색상, 대화상자 |

```vb
Public Interface IRenamerView
    Property FolderPath As String
    ReadOnly Property FilterText As String
    ReadOnly Property Recursive As Boolean
    ReadOnly Property RuleSettings As RuleSettings
    Sub ShowPreview(rows As IReadOnlyList(Of PreviewRow))
    Sub ShowSummary(text As String)
    Sub SetRegexError(message As String)              ' Nothing이면 지움 (E-05)
    Property RunEnabled As Boolean
    Property UndoEnabled As Boolean
    Sub SetBusy(isBusy As Boolean)                    ' 입력 잠금 + 취소 버튼 활성 (F-08)
    Sub SetProgress(done As Integer, total As Integer, text As String)
    Sub SetProgressIndeterminate(enabled As Boolean)       ' 불러오기 중 마키 (F-01)
    Function AskFolder() As String
    Function AskSaveLogPath(defaultName As String) As String
    Function Confirm(message As String) As Boolean
    Sub ShowInfo(message As String)
    Sub ShowError(message As String)
    Sub CloseView()

    Event BrowseRequested As EventHandler
    Event FolderDropped As EventHandler(Of PathEventArgs)
    Event LoadRequested As EventHandler
    Event RuleChanged As EventHandler
    Event ItemToggled As EventHandler(Of ItemToggledEventArgs)   ' (Index, IsChecked)
    Event RunRequested As EventHandler
    Event CancelRequested As EventHandler
    Event UndoRequested As EventHandler
    Event SaveLogRequested As EventHandler
    Event ClosingRequested As EventHandler(Of CancelEventArgs)
End Interface
```

### 구조 점검 항목

| ID | 점검 |
|---|---|
| A-01 | `File.Move`, `Directory.EnumerateFiles` 등 실제 파일 API는 `PhysicalFileSystem`에만 있다. |
| A-02 | `Task.Run` 안에서 실행되는 코드(`FileScanner`, `Renamer`)는 View를 참조하지 않는다 → E-20이 구조적으로 보장된다. |
| A-03 | Presenter에 WinForms `Timer`가 없다. 디바운스는 `Task.Delay` + `CancellationToken`으로 구현한다. |
| A-04 | Presenter의 비동기 작업은 `Public Function RunAsync() As Task`처럼 **테스트에서 Await할 수 있는 메서드**로 두고, 이벤트 핸들러(`Async Sub`)는 그것을 호출만 한다. |
| A-05 | View는 작업 중인지(`_isBusy`)를 스스로 판단하지 않는다. `SetBusy` 호출에 따라서만 잠긴다. |

## 기능 요구사항

| ID | 요구사항 |
|---|---|
| F-01 | `불러오기`는 폴더의 파일 목록을 **백그라운드에서** 읽고, 진행 중에는 진행 표시줄이 "마키(Marquee)" 스타일로 움직이며 `취소`가 가능하다. |
| F-02 | 규칙 입력값이 바뀔 때마다 **미리보기(새 이름, 상태)가 즉시 갱신**된다. 연속 타이핑 시 매 글자마다 계산하지 않도록 300ms 디바운스(`Timer`). |
| F-03 | 상태 컬럼: `변경 예정` / `변경 없음`(새 이름 = 현재 이름) / `⚠ 이름 중복` / `⚠ 잘못된 이름` / `⚠ 이미 존재`(폴더에 체크 해제된 다른 파일과 겹침) |
| F-04 | 사용자는 체크박스로 특정 파일을 제외할 수 있다. 제외하면 충돌 검사도 다시 수행. |
| F-05 | 일련번호 규칙: 정렬 기준대로 번호를 매기고, 자릿수만큼 0으로 채운다 (`{n}` → `001`). 형식에 `{n}`이 없으면 맨 뒤에 붙인다. |
| F-06 | `확장자는 변경하지 않음`이 체크되면 규칙은 확장자를 제외한 부분에만 적용된다. |
| F-07 | `실행` 시 "228개 파일의 이름을 변경합니다. 계속할까요?" 확인 → 백그라운드에서 실행, 진행률(`142 / 230 현재파일명`) 표시. |
| F-08 | 작업 중에는 규칙/폴더/그리드/실행 버튼이 잠기고 `취소`만 활성. 작업 종료(성공/실패/취소) 후 **반드시** 원래대로 풀린다. |
| F-09 | 실행이 끝나면 결과 요약: "성공 225 · 실패 2 · 취소로 건너뜀 1". 실패 항목은 그리드에 빨간색 + 실패 사유 표시. |
| F-10 | `되돌리기`: 직전 실행에서 **성공한 항목만** 원래 이름으로 되돌린다 (역순으로). 되돌리기 정보는 `undo.json`으로도 저장해 앱 재시작 후에도 가능. |
| F-11 | `로그 저장`: 실행 결과를 `yyyyMMdd_HHmmss_rename.log`로 저장 (원래 이름 → 새 이름 → 결과). |
| F-12 | 폴더를 창 위로 드래그하면 해당 폴더를 선택하고 바로 불러온다. |

## 예외/검증 요구사항

### 입력 단계

| ID | 상황 | 기대 동작 |
|---|---|---|
| E-01 | 폴더 경로가 비었거나 존재하지 않음 | 불러오기 시 "폴더를 찾을 수 없습니다: {경로}" |
| E-02 | 시스템 폴더(`C:\Windows`, `C:\Program Files` 등) 선택 | "시스템 폴더의 파일 이름을 바꾸면 Windows가 손상될 수 있습니다." — 불러오기 자체를 차단 |
| E-03 | 하위 폴더 중 접근 권한이 없는 폴더가 있음 | 해당 폴더만 건너뛰고 계속, 완료 후 "접근할 수 없는 폴더 3개를 건너뛰었습니다." |
| E-04 | 파일이 10,000개 초과 | "파일이 12,345개입니다. 계속할까요?" |
| E-05 | 정규식 문법 오류 (`[abc`) | 예외 메시지 대신 찾기 칸 옆 `ErrorProvider`로 "정규식이 올바르지 않습니다." — 미리보기는 모두 "변경 없음", 실행 비활성 |
| E-06 | 새 이름에 사용할 수 없는 문자 (`\ / : * ? " < > \|`) | 해당 행 `⚠ 잘못된 이름` |
| E-07 | 새 이름이 예약어 (`CON`, `PRN`, `AUX`, `NUL`, `COM1`~`COM9`, `LPT1`~`LPT9`) | `⚠ 잘못된 이름` |
| E-08 | 새 이름이 빈 문자열이거나 `.`으로 끝남 / 공백으로 끝남 | `⚠ 잘못된 이름` |
| E-09 | 전체 경로가 260자 초과 | `⚠ 경로가 너무 김` |
| E-10 | 두 파일의 새 이름이 같음 — **Windows는 대소문자를 구분하지 않으므로** `a.jpg`와 `A.JPG`도 중복 | 둘 다 `⚠ 이름 중복` |
| E-11 | 숨김/시스템 파일 (`desktop.ini`, `Thumbs.db`) | 기본적으로 체크 해제 상태로 표시 |
| E-12 | 대소문자만 바꾸는 경우 (`photo.JPG` → `photo.jpg`) | 정상 처리 (Windows에서 `File.Move`로 대소문자만 바꾸는 경우 주의 — 임시 이름 경유) |

### 실행 단계

| ID | 상황 | 기대 동작 |
|---|---|---|
| E-13 | 순환 이름 변경 (`1.txt`→`2.txt`, `2.txt`→`1.txt`) | 실패 없이 처리 — **2단계 변경**: 모두 임시 이름(`{guid}.tmp`)으로 바꾼 뒤 최종 이름으로 |
| E-14 | 실행 중 파일이 다른 프로그램에서 사용 중 | 해당 파일만 실패 처리("다른 프로그램에서 사용 중"), 나머지는 계속 |
| E-15 | 불러온 이후 파일이 삭제됨 | 해당 파일만 실패 처리("파일이 없습니다") |
| E-16 | 불러온 이후 같은 이름의 파일이 새로 생김 | 덮어쓰지 않고 실패 처리("대상 이름이 이미 존재") — **절대 덮어쓰지 않는다** |
| E-17 | 실행 중 `취소` | 현재 처리 중인 파일까지만 완료하고 멈춤. 2단계 변경 중이었다면 **임시 이름 상태로 남은 파일이 없도록** 원래 이름으로 복원 |
| E-18 | 실행 중 창 닫기(X) | "작업이 진행 중입니다. 취소하고 닫을까요?" → 예: 취소 요청 후 작업이 정리될 때까지 기다렸다가 닫힘 |
| E-19 | 되돌리기 중 원래 이름이 이미 다른 파일에 의해 사용 중 | 해당 항목만 실패, 나머지 계속, 결과 요약 |
| E-20 | 작업 스레드에서 컨트롤 직접 접근 | **금지.** 반드시 `IProgress` 또는 `Await` 이후 UI 스레드에서 갱신 |

## 테스트 시나리오

> ⚠ **실제 사진 폴더로 테스트하지 마세요.** 아래 PowerShell로 테스트 폴더를 만들어 쓰세요.

```powershell
$d = "$env:TEMP\rename_test"; New-Item $d -ItemType Directory -Force | Out-Null; 1..300 | ForEach-Object { New-Item "$d\IMG_$('{0:D4}' -f $_).jpg" -Force | Out-Null }; New-Item "$d\1.txt","$d\2.txt" -Force | Out-Null; explorer $d
```

- [ ] 300개 불러오기 → UI가 멈추지 않음 (불러오는 중 창을 드래그해 볼 것)
- [ ] 찾기 `IMG_` 바꾸기 `여행_` → 미리보기 즉시 반영, 실행 → 탐색기에서 확인
- [ ] 되돌리기 → 원래 이름으로 복구
- [ ] 정규식 `IMG_(\d+)` → `photo-$1` 동작 / `[abc` 입력 → E-05
- [ ] 일련번호 `제주_{n}`, 시작 1, 자릿수 3 → `제주_001.jpg` …
- [ ] 바꾸기 값에 `?` 입력 → 전체 `⚠ 잘못된 이름`, 실행 비활성
- [ ] 바꾸기 값 `CON` (전체 이름이 `CON.jpg`) → E-07
- [ ] 필터 `?.txt`, 일련번호 형식 `{n}`·시작 1·자릿수 1·**이름 역순** → `2.txt`→`1.txt`, `1.txt`→`2.txt` 순환 변경이 실패 없이 처리됨 (E-13)
- [ ] 파일 하나를 메모장으로 열어 잠근 상태로 실행 → 그 파일만 실패
- [ ] 실행 중 취소 → 일부만 변경, `.tmp` 파일 남아 있지 않음
- [ ] 실행 중 X 클릭 → E-18
- [ ] `C:\Windows` 불러오기 → E-02
- [ ] 진행 표시줄이 작업 완료 후 0으로 리셋되고 모든 버튼이 원래 상태

### 단위 테스트 (필수)

- [ ] `PreviewBuilder`: `a.jpg`와 `A.JPG`가 같은 새 이름 → 둘 다 `Duplicate` (E-10), `CON.jpg` → `Invalid` (E-07), 이름 끝 공백·마침표 → `Invalid` (E-08)
- [ ] `RuleFactory`: 정규식 `[abc` → 생성 실패와 오류 메시지 (E-05)
- [ ] `Renamer` + `InMemoryFileSystem`: `1.txt`↔`2.txt` 순환 → 둘 다 성공 (E-13)
- [ ] `Renamer` + `InMemoryFileSystem`: 특정 파일의 `Move`가 `IOException`을 던지도록 설정 → 그 파일만 실패, 나머지 성공 (E-14)
- [ ] `Renamer`: 2단계 변경 중 취소 → 메모리 파일 시스템에 `.tmp` 이름이 하나도 없음 (E-17)
- [ ] `RenamerPresenter` + Fake View: `Await RunAsync()` 후 `SetBusy(True)`, `SetBusy(False)`가 순서대로 호출됨 — 실행 중 예외가 나도 마찬가지 (F-08)

## 힌트

```vb
' ── Core/Presenters/RenamerPresenter.vb  (WinForms 참조 없음)
Private _cts As CancellationTokenSource
Private _closeWhenDone As Boolean

Private Async Sub OnRunRequested(sender As Object, e As EventArgs)   ' 이벤트 핸들러만 Async Sub
    Await RunAsync()
End Sub

Public Async Function RunAsync() As Task                              ' 테스트는 이것을 직접 Await
    Dim plan = _preview.ToPlan()       ' UI 스레드에서 체크된 항목만 수집 (불변 리스트)
    If Not _view.Confirm($"{plan.Count}개 파일의 이름을 변경합니다. 계속할까요?") Then Return

    _cts = New CancellationTokenSource()
    ' Progress(Of T)는 "생성된 스레드"의 SynchronizationContext로 콜백한다.
    ' Presenter 메서드는 UI 스레드에서 호출되므로, 이 람다는 UI 스레드에서 실행된다.
    Dim progress As New Progress(Of RenameProgress)(
        Sub(p) _view.SetProgress(p.Done, p.Total, p.CurrentName))

    _view.SetBusy(True)
    Try
        Dim result = Await Task.Run(Function() _renamer.Execute(plan, progress, _cts.Token))
        ApplyResult(result)            ' 그리드 상태 갱신, 요약 메시지, 되돌리기 정보 저장
    Catch ex As OperationCanceledException
        ' 취소는 오류가 아님 — Renamer가 부분 결과를 RenameResult로 돌려주도록 설계해도 좋다
    Catch ex As Exception
        _view.ShowError($"이름 변경 중 오류가 발생했습니다: {ex.Message}")
    Finally
        _view.SetBusy(False)           ' 어떤 경우에도 UI 잠금 해제 (F-08)
        _view.SetProgress(0, 0, "")
        _cts.Dispose() : _cts = Nothing
        If _closeWhenDone Then _view.CloseView()   ' E-18
    End Try
End Function

Private Sub OnClosingRequested(sender As Object, e As CancelEventArgs)
    If _cts Is Nothing Then Return                 ' 작업 중이 아니면 그냥 닫힘
    e.Cancel = True
    If _view.Confirm("작업이 진행 중입니다. 취소하고 닫을까요?") Then
        _closeWhenDone = True
        _cts.Cancel()                              ' 작업이 정리되면 Finally에서 CloseView
    End If
End Sub

' ── 디바운스 (F-02): WinForms Timer 대신
Private _debounceCts As CancellationTokenSource
Private Async Sub OnRuleChanged(sender As Object, e As EventArgs)
    _debounceCts?.Cancel()
    _debounceCts = New CancellationTokenSource()
    Try
        Await Task.Delay(300, _debounceCts.Token)  ' 300ms 안에 또 바뀌면 취소됨
        RefreshPreview()                           ' Await 이후에도 UI 스레드
    Catch ex As TaskCanceledException
    End Try
End Sub
```

- `Async Sub`는 이벤트 핸들러에서만 사용하세요. 그 외에는 `Async Function ... As Task`.
- 진행률 보고가 너무 잦으면(파일 1만 개) UI가 느려집니다. `Renamer` 쪽에서 50ms 간격으로 묶어서 보고하는 방식을 고민해 보세요.
- 단위 테스트에는 UI 스레드(SynchronizationContext)가 없어서 `Progress(Of T)` 콜백이 스레드 풀에서 **나중에** 실행됩니다. 진행률 자체를 검증하려면 `Progress(Of T)` 대신 즉시 호출되는 간단한 `IProgress(Of T)` 구현을 주입할 수 있게 하세요.
- 유효하지 않은 문자: `Path.GetInvalidFileNameChars()`

## 확장 과제

1. 규칙 여러 개를 순서대로 쌓아 적용하는 "규칙 체인" (찾아 바꾸기 → 일련번호 → 소문자)
2. EXIF 촬영일로 사진 이름 바꾸기 (`2026-07-15_143022.jpg`)
3. 규칙 프리셋 저장/불러오기
