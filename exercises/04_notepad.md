# 04. 간단한 메모장

> 난이도 ★★★☆☆ · 예상 소요 5~6시간

## 목표

Windows 메모장과 비슷한 텍스트 편집기를 만든다. 메뉴·단축키·공용 대화상자를 다루고, **"저장하지 않은 변경 사항" 처리**라는 데스크톱 앱의 단골 요구사항을 정확하게 구현한다.

## 학습 포인트

- `MenuStrip`, `ToolStripMenuItem.ShortcutKeys`, `StatusStrip`, `ContextMenuStrip`
- `OpenFileDialog`, `SaveFileDialog`, `FontDialog`, `PrintDialog`(선택)
- Dirty 플래그 + 창 제목 표시 (`*제목 없음 - 메모장`)
- `FormClosing` 에서 `e.Cancel`
- 인코딩 (`UTF-8`, `UTF-8 BOM`, `EUC-KR(CP949)`) — .NET 8에서는 `CodePagesEncodingProvider` 등록 필요
- 파일 예외: `FileNotFoundException`, `UnauthorizedAccessException`, `IOException`, `PathTooLongException`
- 드래그 앤 드롭으로 파일 열기
- 명령줄 인수로 파일 열기 (`Environment.GetCommandLineArgs`)
- **MVP**: 파일 대화상자·저장 질문을 View 메서드로 추상화, 모덜리스 보조 창(찾기/바꾸기)에 별도 Presenter

## UI 배치도

```
┌─ *제목 없음 - 메모장 ────────────────────────────────────[_][□][X]┐
│ 파일(F)  편집(E)  서식(O)  보기(V)  도움말(H)        <menuStrip1>  │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  여기에 텍스트 입력...                                             │
│                                                                  │
│                                                                  │
│                                      <txtEditor>                 │
│                                      Multiline=True, Dock=Fill   │
│                                      ScrollBars=Both             │
│                                                                  │
├──────────────────────────────────────────────────────────────────┤
│ 줄 3, 열 15          │ 128자 │ 100% │ UTF-8      │ Windows (CRLF) │
│ <stsPosition>          <stsLength>    <stsEncoding>                │
└──────────────────────────────────────────────────────────────────┘

[파일] 메뉴                     [편집] 메뉴                [서식] 메뉴
┌─────────────────────────┐   ┌──────────────────────┐   ┌────────────────────┐
│ 새로 만들기     Ctrl+N  │   │ 실행 취소    Ctrl+Z  │   │ [v] 자동 줄 바꿈   │
│ 열기...        Ctrl+O  │   │ ──────────────────── │   │ 글꼴...           │
│ 저장           Ctrl+S  │   │ 잘라내기     Ctrl+X  │   └────────────────────┘
│ 다른 이름으로 저장...    │   │ 복사         Ctrl+C  │   [보기] 메뉴
│        Ctrl+Shift+S    │   │ 붙여넣기     Ctrl+V  │   ┌────────────────────┐
│ ─────────────────────── │   │ 삭제         Del     │   │ 확대       Ctrl++  │
│ 최근 파일            ▶ │   │ ──────────────────── │   │ 축소       Ctrl+-  │
│ ─────────────────────── │   │ 찾기...      Ctrl+F  │   │ 기본 크기  Ctrl+0  │
│ 끝내기                  │   │ 바꾸기...    Ctrl+H  │   │ [v] 상태 표시줄    │
└─────────────────────────┘   │ ──────────────────── │   └────────────────────┘
                              │ 모두 선택    Ctrl+A  │
                              │ 날짜/시간    F5      │
                              └──────────────────────┘
```

### 찾기 / 바꾸기 대화상자 (`FindReplaceForm`, 모덜리스)

```
┌─ 바꾸기 ─────────────────────────────────────[X]┐
│ 찾을 내용   [________________]  [ 다음 찾기 ]   │
│ 바꿀 내용   [________________]  [  바꾸기   ]   │
│                                 [ 모두 바꾸기 ] │
│ [ ] 대/소문자 구분    방향: ( )위로 (•)아래로     │
│ [ ] 처음으로 돌아가기             [  취소   ]   │
└────────────────────────────────────────────────┘
```

## 컨트롤 목록

| Name | 종류 | 주요 속성 |
|---|---|---|
| `menuStrip1` | MenuStrip | 메뉴 항목 이름은 `mnuFileNew`, `mnuFileOpen` … 규칙 |
| `txtEditor` | TextBox (또는 RichTextBox) | Multiline=True, Dock=Fill, AcceptsTab=True, ScrollBars=Both, WordWrap=False, HideSelection=False, MaxLength=0 |
| `statusStrip1` | StatusStrip | 항목: `stsPosition`(Spring=True), `stsLength`, `stsZoom`, `stsEncoding`, `stsLineEnding` |
| `ctxEditor` | ContextMenuStrip | 잘라내기/복사/붙여넣기/모두 선택 — `txtEditor.ContextMenuStrip`에 연결 |
| `openFileDialog1` | OpenFileDialog | Filter="텍스트 문서 (*.txt)\|*.txt\|모든 파일 (*.*)\|*.*" |
| `saveFileDialog1` | SaveFileDialog | 같은 Filter, DefaultExt="txt", OverwritePrompt=True |
| `fontDialog1` | FontDialog | — |

## MVP 구조 (필수)

공통 규칙은 [README의 MVP 구조](../README.md#mvp-구조-모든-과제-필수)를 따른다. 이 과제의 핵심은 **Presenter가 `OpenFileDialog`·`MessageBox`를 직접 쓰지 않고도** 열기/저장/종료 흐름을 전부 제어하는 것이다.

```
04_Notepad/
  Program.vb                       ' 명령줄 인수를 Presenter에 전달
  Models/      TextDocument.vb, LineEnding.vb, SaveChangesChoice.vb (Enum: Save/Discard/Cancel),
               ITextFileService.vb, TextFileService.vb, EncodingDetector.vb,
               IRecentFilesStore.vb, RecentFiles.vb, TextSearch.vb, FileProbe.vb
  Views/       INotepadView.vb, NotepadForm.vb, IFindReplaceView.vb, FindReplaceForm.vb
  Presenters/  NotepadPresenter.vb, FindReplacePresenter.vb
04_Notepad.Tests/
```

| 클래스 | 책임 |
|---|---|
| `TextDocument` (Model) | 경로, 인코딩, 줄 끝 문자, Dirty 여부, 표시 이름(`제목 없음` / 파일명) |
| `ITextFileService` / `TextFileService` | 읽기(인코딩·줄 끝 감지 포함, F-05, F-07), 원자적 쓰기(E-07), 인코딩 표현 가능 여부 검사(E-12). 파일 예외는 **그대로 던진다** |
| `FileProbe` | 파일 크기, 바이너리 여부(E-05, E-06) 판정 |
| `RecentFiles` | 최대 5개, 중복 시 맨 위로(F-10). 저장은 `IRecentFilesStore`에 위임 |
| `TextSearch` | `FindNext(text, query, startIndex, matchCase, direction, wrap) As Integer`, `ReplaceAll(...) As (Text, Count)` — 순수 함수 |
| `NotepadPresenter` | 새로 만들기/열기/저장/닫기 흐름, `ConfirmDiscardChanges` (F-02, F-03), 제목·상태바 문구, 확대 비율 범위(F-09), 파일 예외 → 메시지 변환 |
| `FindReplacePresenter` | 찾기/바꾸기 버튼 활성화(E-10), `TextSearch` 호출 결과를 편집기 View에 반영(E-09, E-11) |
| `NotepadForm` (View) | 컨트롤, 공용 대화상자, 드래그 앤 드롭 커서 처리(E-13), 잘라내기/복사/붙여넣기/실행 취소(순수 편집 동작은 View에서 바로 처리) |

```vb
Public Interface INotepadView
    Property EditorText As String
    Property Title As String
    Property StatusPosition As String
    Property StatusLength As String
    Property StatusZoom As String
    Property StatusEncoding As String
    Property StatusLineEnding As String
    Property ZoomPercent As Integer
    ReadOnly Property CaretLine As Integer           ' 1부터 (TextBox API로 View가 계산)
    ReadOnly Property CaretColumn As Integer
    Property SelectionStart As Integer
    Property SelectionLength As Integer
    Sub SelectRange(start As Integer, length As Integer)
    Sub InsertAtCaret(text As String)
    Sub SetRecentFiles(paths As IReadOnlyList(Of String))

    ' 사용자에게 묻기 — Presenter는 대화상자가 어떻게 생겼는지 모른다
    Function AskOpenFilePath() As String                          ' 취소 시 Nothing
    Function AskSaveFilePath(suggestedName As String) As String   ' 취소 시 Nothing
    Function AskSaveChanges(displayName As String) As SaveChangesChoice
    Function Confirm(message As String) As Boolean
    Sub ShowInfo(message As String)
    Sub ShowError(message As String)
    Function OpenFindReplace(replaceMode As Boolean) As IFindReplaceView   ' 이미 열려 있으면 그 창 반환 (F-12)
    Sub CloseView()

    Event NewRequested As EventHandler
    Event OpenRequested As EventHandler
    Event OpenRecentRequested As EventHandler(Of PathEventArgs)
    Event FilesDropped As EventHandler(Of PathsEventArgs)
    Event SaveRequested As EventHandler
    Event SaveAsRequested As EventHandler
    Event ExitRequested As EventHandler
    Event ClosingRequested As EventHandler(Of CancelEventArgs)    ' FormClosing
    Event EditorTextChanged As EventHandler
    Event CaretMoved As EventHandler
    Event ZoomRequested As EventHandler(Of ZoomEventArgs)          ' +1 / -1 / Reset
    Event InsertDateTimeRequested As EventHandler                  ' F5
    Event FindRequested As EventHandler
    Event ReplaceRequested As EventHandler
End Interface
```

`IFindReplaceView`는 직접 설계해 보세요. (힌트: `FindText`, `ReplaceText`, `MatchCase`, `SearchUp`, `WrapAround`, 버튼 활성화 속성 3개, `FindNextRequested`/`ReplaceRequested`/`ReplaceAllRequested`/`InputChanged` 이벤트)

### 구조 점검 항목

| ID | 점검 |
|---|---|
| A-01 | `NotepadPresenter`에 `OpenFileDialog`, `SaveFileDialog`, `MessageBox`, `DialogResult`가 나오지 않는다. |
| A-02 | F-02의 6가지 경로가 모두 Presenter의 `ConfirmDiscardChanges()` 하나를 거친다. |
| A-03 | `File.`/`StreamReader` 등 파일 API는 `TextFileService`/`FileProbe`에만 있다. |
| A-04 | 인코딩 감지·줄 끝 감지·찾기 로직은 화면 없이 단위 테스트할 수 있다. |
| A-05 | 찾기/바꾸기 창은 편집기 컨트롤(`TextBox`)을 직접 참조하지 않는다. `FindReplacePresenter`가 `INotepadView`를 통해 선택 영역을 바꾼다. |

## 기능 요구사항

| ID | 요구사항 |
|---|---|
| F-01 | 창 제목 형식: `[*]{파일명} - 메모장`. 새 문서는 `제목 없음`. 변경되면 앞에 `*`가 붙고, 저장하면 사라진다. |
| F-02 | **새로 만들기 / 열기 / 끝내기 / 창 닫기(X) / 최근 파일 열기 / 드래그 앤 드롭** 6가지 경우 모두, 변경 사항이 있으면 "{파일명}의 변경 내용을 저장하시겠습니까?" (예 / 아니요 / 취소)를 묻는다. |
| F-03 | 위 질문에서 **예** → 저장 후 진행 (저장이 취소/실패하면 진행 중단), **아니요** → 저장 없이 진행, **취소** → 아무것도 하지 않음. |
| F-04 | `저장`은 파일 경로가 있으면 바로 저장, 없으면 `다른 이름으로 저장`과 동일하게 동작한다. |
| F-05 | 파일을 열 때 인코딩을 자동 감지한다: BOM 있으면 해당 인코딩, 없으면 UTF-8로 시도 → 디코딩 오류 시 EUC-KR(CP949). 감지 결과를 상태바에 표시. |
| F-06 | 저장 시 **열었을 때의 인코딩을 유지**한다. 새 문서는 UTF-8(BOM 없음). |
| F-07 | 줄 끝 문자(CRLF/LF)를 감지해 상태바에 표시하고 저장 시 유지한다. |
| F-08 | 상태바에 커서 위치(줄, 열 — 1부터 시작), 전체 글자 수, 확대 비율을 실시간 표시한다. |
| F-09 | 자동 줄 바꿈 켜고 끌 수 있다. 확대/축소는 10%~500%, 10% 단위. |
| F-10 | `최근 파일` 메뉴에 최근 5개 파일 경로를 유지한다 (중복 시 맨 위로 이동). 앱 재시작 후에도 유지 (`My.Settings` 또는 JSON). |
| F-11 | 탐색기에서 파일을 창으로 드래그하면 연다. 여러 개를 끌어오면 첫 번째 파일만 연다. |
| F-12 | 찾기/바꾸기 창은 **모덜리스**(`Show(Me)`)로 띄워 편집기와 동시에 사용할 수 있다. 한 번에 하나만 열린다. |
| F-13 | 선택 영역이 없으면 잘라내기/복사/삭제 메뉴는 비활성화된다 (`DropDownOpening` 이벤트에서 갱신). |
| F-14 | `F5` 를 누르면 커서 위치에 현재 날짜/시간(`오후 3:25 2026-11-30` 형식)을 삽입한다. |

## 예외/검증 요구사항

| ID | 상황 | 기대 동작 |
|---|---|---|
| E-01 | 열려는 파일이 없음 (최근 파일 목록에 있었지만 삭제됨) | "'{경로}' 파일을 찾을 수 없습니다. 최근 파일 목록에서 제거할까요?" |
| E-02 | 권한 없는 파일 열기/저장 (`C:\Windows\System32\drivers\etc\hosts` 저장 등) | "'{파일명}'에 접근할 권한이 없습니다." — 저장의 경우 "다른 위치에 저장하시겠습니까?" 후 다른 이름으로 저장 |
| E-03 | 다른 프로그램이 파일을 잠금 (`IOException`) | "파일이 다른 프로그램에서 사용 중입니다." |
| E-04 | 읽기 전용 파일 저장 | E-02와 동일 처리 |
| E-05 | 50MB 이상 파일 열기 | "파일이 너무 큽니다(123MB). 열면 느려질 수 있습니다. 계속할까요?" |
| E-06 | 바이너리 파일 열기 (처음 8KB 안에 `\0` 문자 포함) | "텍스트 파일이 아닌 것 같습니다. 그래도 열까요?" |
| E-07 | 저장 도중 실패 | **기존 파일이 손상되면 안 된다.** 임시 파일에 쓰고 성공 시 교체. Dirty 상태 유지 |
| E-08 | 저장 질문에서 "예" → 다른 이름으로 저장 창에서 취소 | 원래 하려던 동작(닫기 등)도 취소 |
| E-09 | 찾기: 결과 없음 | "'{검색어}'을(를) 찾을 수 없습니다." (정보 아이콘) |
| E-10 | 찾기: 검색어 비어 있음 | `다음 찾기`, `바꾸기`, `모두 바꾸기` 버튼 비활성 |
| E-11 | 모두 바꾸기 결과 | "N개 항목을 바꿨습니다." — 0개면 E-09 |
| E-12 | EUC-KR로 연 파일에 EUC-KR로 표현 불가한 문자(이모지 등) 입력 후 저장 | "현재 인코딩(EUC-KR)으로 저장할 수 없는 문자가 있습니다. UTF-8로 저장할까요?" |
| E-13 | 드래그한 것이 파일이 아님 (텍스트, 폴더) | 드래그 커서가 금지 모양(`DragDropEffects.None`)으로 표시 |

## 테스트 시나리오

- [ ] 실행 → 제목 `제목 없음 - 메모장`, 한 글자 입력 → `*제목 없음 - 메모장`
- [ ] 입력 후 X 클릭 → 저장 질문 → 취소 → 창 유지, 내용 유지
- [ ] 입력 후 X → 예 → 저장 창에서 취소 → 창 유지 (E-08)
- [ ] 입력 후 Ctrl+N → 아니요 → 빈 문서, 제목 초기화
- [ ] 메모장으로 ANSI(EUC-KR) 한글 파일 저장 → 이 앱으로 열기 → 한글 정상, 상태바 `EUC-KR` → 수정 후 저장 → 다시 Windows 메모장으로 열어도 깨지지 않음
- [ ] UTF-8 BOM 파일 열고 저장 → BOM 유지 (HxD 등 헥스 에디터로 `EF BB BF` 확인)
- [ ] LF 파일 열기 → 상태바 `Unix (LF)` → 저장 후에도 LF 유지
- [ ] 최근 파일 6개 열기 → 5개만 유지, 앱 재시작 후에도 유지
- [ ] 최근 파일 하나를 탐색기에서 삭제 → 메뉴에서 클릭 → E-01
- [ ] 다른 앱(Excel 등)으로 연 파일 저장 → E-03
- [ ] `.exe` 파일 드래그 → E-06
- [ ] 바꾸기: `a`→`b` 모두 바꾸기 → 개수 메시지, Ctrl+Z로 되돌려지는지 확인
- [ ] 줄 바꿈 끈 상태에서 긴 줄 → 가로 스크롤바, 켜면 사라짐
- [ ] Ctrl++ 를 50번 → 500%에서 멈춤

### 단위 테스트 (권장)

- [ ] `NotepadPresenter` + Fake View: Dirty 상태에서 `ClosingRequested` → `AskSaveChanges`가 `Save` 반환, `AskSaveFilePath`가 `Nothing` 반환 → `e.Cancel = True` (E-08)
- [ ] Fake View: `ExitRequested` 한 번에 `AskSaveChanges` 호출이 정확히 1회
- [ ] Fake 파일 서비스가 `UnauthorizedAccessException`을 던질 때 → `ShowError`/`Confirm` 문구가 E-02와 일치
- [ ] `EncodingDetector`: BOM 있는 UTF-8 / BOM 없는 UTF-8 / CP949 바이트 배열 각각 판정
- [ ] `TextSearch`: 대소문자 구분, 위로 찾기, 처음으로 돌아가기 조합
- [ ] `RecentFiles`: 6개 추가 → 5개, 중복 추가 → 맨 위로 이동

## 힌트

```vb
' ── Presenter (NotepadPresenter.vb)
''' <summary>변경 사항이 있으면 저장 여부를 묻는다. 계속 진행해도 되면 True.</summary>
Private Function ConfirmDiscardChanges() As Boolean
    If Not _document.IsDirty Then Return True
    Select Case _view.AskSaveChanges(_document.DisplayName)
        Case SaveChangesChoice.Save : Return SaveDocument()   ' 저장 성공해야 True (E-08)
        Case SaveChangesChoice.Discard : Return True
        Case Else : Return False
    End Select
End Function

Private Sub OnClosingRequested(sender As Object, e As CancelEventArgs)
    If Not ConfirmDiscardChanges() Then e.Cancel = True
End Sub

Private Sub OnExitRequested(sender As Object, e As EventArgs)
    _view.CloseView()          ' → FormClosing → ClosingRequested 에서 한 번만 묻는다
End Sub

' ── View (NotepadForm.vb)
Public Function AskSaveChanges(displayName As String) As SaveChangesChoice Implements INotepadView.AskSaveChanges
    Select Case MessageBox.Show(Me, $"{displayName}의 변경 내용을 저장하시겠습니까?", "메모장",
                                MessageBoxButtons.YesNoCancel, MessageBoxIcon.Warning)
        Case DialogResult.Yes : Return SaveChangesChoice.Save
        Case DialogResult.No : Return SaveChangesChoice.Discard
        Case Else : Return SaveChangesChoice.Cancel
    End Select
End Function

Private Sub NotepadForm_FormClosing(sender As Object, e As FormClosingEventArgs) Handles Me.FormClosing
    RaiseEvent ClosingRequested(Me, e)          ' FormClosingEventArgs는 CancelEventArgs를 상속
End Sub
```

- 6가지 경로(F-02)가 **모두 Presenter의 `ConfirmDiscardChanges()` 하나**를 거치도록 만드는 것이 핵심입니다.
- `끝내기`에서 직접 묻고 `CloseView()`를 부르면 `FormClosing`에서 또 묻게 됩니다. (질문이 두 번 뜨는 버그 주의)
- 파일을 연 직후 Presenter가 `_view.EditorText = …`를 설정하면 `EditorTextChanged`가 돌아옵니다. Presenter에서 `_isLoading` 플래그로 Dirty 처리를 건너뛰세요.
- .NET 8 EUC-KR: `Encoding.RegisterProvider(CodePagesEncodingProvider.Instance)` 후 `Encoding.GetEncoding(949)`
- 엄격한 UTF-8 디코딩: `New UTF8Encoding(False, throwOnInvalidBytes:=True)` → 실패 시 `DecoderFallbackException`
- 커서 줄/열: `txtEditor.GetLineFromCharIndex(txtEditor.SelectionStart)`, `GetFirstCharIndexFromLine(line)`

## 확장 과제

1. 탭 문서(MDI 또는 `TabControl`)로 여러 파일 동시 편집 — 닫기 시 각 탭마다 저장 질문
2. 30초마다 자동 백업, 비정상 종료 후 재실행 시 "복구할 문서가 있습니다" 제안
3. 인쇄 / 인쇄 미리보기 (`PrintDocument`, 여러 페이지 처리)
