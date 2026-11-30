# winforms_study

VB.NET WinForms 연습용 과제 모음입니다. 쉬운 것부터 순서대로 풀면서 컨트롤 → 이벤트 → 검증/예외 → 파일 I/O → 데이터 바인딩 → 다중 폼 → 비동기 순으로 실력을 쌓도록 구성했습니다.

## 어떻게 연습하면 좋을까?

1. **과제 문서를 먼저 끝까지 읽는다.** 특히 "예외/검증 요구사항"과 "테스트 시나리오"를 먼저 보면 설계가 달라집니다.
2. **View 인터페이스부터 정의한다.** 과제의 "MVP 구조" 절을 보고 `I{이름}View`에 화면이 보여줄 값(속성), 할 수 있는 일(메서드), 사용자가 일으키는 일(이벤트)을 적습니다. 아래 [MVP 구조](#mvp-구조-모든-과제-필수) 참고.
3. **디자이너로 UI를 배치하고 Form이 View 인터페이스를 구현하게 한다.** 문서의 배치도와 컨트롤 표(Name, 속성)를 그대로 맞추고, 창 크기를 바꿔 보며 `Anchor`/`Dock`이 제대로 동작하는지 확인합니다.
4. **Presenter에서 정상 흐름(Happy path)부터 구현한다.** 예외 처리는 그 다음입니다.
5. **예외 요구사항 표를 한 줄씩 구현하고, 테스트 시나리오로 직접 검증한다.** 가능하면 Presenter 단위 테스트(Fake View)로 먼저 검증한 뒤 실제 화면으로 확인합니다.
6. **구조를 점검한다.** 각 과제 "MVP 구조" 절의 점검 항목(A-xx)을 확인합니다. Form 코드에 `If`/계산/검증이 남아 있다면 Presenter로 옮깁니다.
7. **확장 과제**는 여유 있을 때 도전합니다.

> 과제마다 새 프로젝트를 만들어 `src/01_Calculator/` 같은 폴더에 저장하면 나중에 비교하기 좋습니다.

## 개발 환경

| 항목 | 권장 |
|---|---|
| IDE | Visual Studio 2022 이상 (워크로드: ".NET 데스크톱 개발") |
| 프로젝트 템플릿 | **Windows Forms 앱 (Visual Basic)** — .NET 8 이상 권장. .NET Framework 4.8도 무방 |
| 옵션 | 프로젝트 속성에서 `Option Strict On`, `Option Explicit On` 설정 (형 변환 실수를 컴파일 단계에서 잡아 줌) |
| 시작 방식 | 프로젝트 속성에서 **"애플리케이션 프레임워크 사용" 해제** → `Sub Main`에서 View와 Presenter를 직접 조립 (MVP 구조 참고) |
| 테스트 | MSTest 또는 xUnit 테스트 프로젝트 (Presenter 단위 테스트용) |

## 과제 목록

| # | 과제 | 난이도 | 핵심 학습 포인트 | MVP 포인트 |
|---|---|---|---|---|
| 01 | [사칙연산 계산기](exercises/01_calculator.md) | ★☆☆☆☆ | Button/TextBox, 이벤트 핸들러 공유, `Decimal.TryParse`, 0 나누기·오버플로 | View 인터페이스·Presenter·조립의 기본형 |
| 02 | [회원가입 폼](exercises/02_signup_form.md) | ★★☆☆☆ | 입력 검증, `ErrorProvider`, 정규식, `Validating` 이벤트, 탭 순서 | 검증 규칙을 Presenter/Validator로, 필드별 오류 표시를 View로 |
| 03 | [할 일 목록 (To-Do)](exercises/03_todo_list.md) | ★★☆☆☆ | `ListView`, CRUD, 선택 상태에 따른 버튼 활성화, JSON 저장/불러오기 | 목록 표시용 ViewModel, 저장소 인터페이스 주입 |
| 04 | [간단한 메모장](exercises/04_notepad.md) | ★★★☆☆ | `MenuStrip`, 공용 대화상자, 변경 감지(Dirty), `FormClosing`, 파일 예외 | 대화상자·확인 질문을 View 메서드로 추상화 |
| 05 | [주소록 관리](exercises/05_address_book.md) | ★★★☆☆ | `DataGridView` + `BindingSource`, 검색/정렬, CSV 가져오기/내보내기 | 마스터-디테일 상태를 Presenter가 관리, 결과 창 분리 |
| 06 | [재고 관리 (다중 폼)](exercises/06_inventory.md) | ★★★★☆ | 모달 다이얼로그, `DialogResult`, 폼 간 데이터 전달, 클래스 분리 | 여러 Presenter, `IViewFactory`, 솔루션 3분할 |
| 07 | [파일 일괄 이름 변경기](exercises/07_batch_renamer.md) | ★★★★☆ | `Async/Await`, `IProgress`, 취소(`CancellationToken`), 미리보기, 부분 실패 처리 | 비동기 Presenter, 작업 중 UI 잠금 상태 관리 |
| 08 | [도서 대여 관리 (종합)](exercises/08_library_system.md) | ★★★★★ | 계층 분리, 날짜 계산, 상태 머신, 전역 예외 처리, 로그 | UserControl별 Presenter, 화면 전환(Navigator), 권한 |

## MVP 구조 (모든 과제 필수)

모든 과제는 **MVP(Model-View-Presenter) 패턴, 그중 Passive View 방식**으로 만듭니다. 화면(Form)은 "보여주고 전달만" 하고, 판단과 처리는 전부 Presenter와 Model이 맡습니다. 이렇게 하면 화면 없이도 로직을 테스트할 수 있고, 화면을 바꿔도 로직은 그대로 남습니다.

```
 사용자 ──클릭/입력──▶ View (Form)                Presenter                    Model / Service
                      │ I{이름}View 구현           │ View 인터페이스만 앎        │ UI를 전혀 모름
                      │                            │                            │
                      ├──── 이벤트 발생 ──────────▶│                            │
                      │  (AddRequested 등)          ├──── 메서드 호출 ─────────▶│
                      │                            │◀─── 결과 / 예외 ───────────┤
                      │◀─── 속성·메서드 호출 ──────┤                            │
                      │  (ResultText = …,          │                            │
                      │   ShowError(…))            │                            │
```

### 역할 분담

| 계층 | 하는 일 | 하면 안 되는 일 |
|---|---|---|
| **Model / Service** | 데이터, 계산, 업무 규칙, 파일 저장. 규칙 위반 시 예외 발생 | WinForms 참조, `MessageBox` 호출 |
| **View** (`I{이름}View` + Form) | 컨트롤 값 읽기/쓰기, 컨트롤 이벤트를 View 이벤트로 전달, 색상·폰트 등 순수 표시 처리 | `If`로 업무 판단, 숫자 변환·검증, 파일 접근, Model 직접 수정 |
| **Presenter** | View 이벤트 처리, 입력 검증, Model 호출, 예외를 잡아 View에 메시지 표시 요청, 버튼 활성화 여부 결정 | `System.Windows.Forms` 참조 (`MessageBox`, `Control`, `Color`, `Form` 등) |

### 공통 구조 요구사항

| ID | 요구사항 |
|---|---|
| A-01 | 각 화면은 `I{이름}View` 인터페이스와 그것을 구현하는 Form(또는 UserControl)으로 구성한다. |
| A-02 | Form의 이벤트 핸들러는 **한 줄**(View 이벤트 발생)이 원칙이다. 예: `Private Sub btnAdd_Click(...) Handles btnAdd.Click : RaiseEvent AddRequested(Me, EventArgs.Empty) : End Sub` |
| A-03 | Presenter와 Model은 `System.Windows.Forms`를 `Imports`하지 않는다. 메시지 박스, 확인 질문, 파일 대화상자, 다른 창 열기는 모두 **View 인터페이스의 메서드**로 요청한다 (`ShowError`, `Confirm`, `AskOpenFilePath` 등). |
| A-04 | Presenter는 **생성자에서 View와 Model/Service를 받는다**(의존성 주입). Presenter 안에서 `New 서비스()`를 하지 않는다. |
| A-05 | View는 Presenter를 알지 못한다. 조립은 `Sub Main`(또는 상위 Presenter)에서 한다. |
| A-06 | 예외 처리 위치: Model/Service는 **예외를 던지고**, Presenter가 **잡아서** `view.ShowError(…)`로 표시를 요청한다. 전역 예외 처리기는 View 계층(`Program.vb`)에 둔다. |
| A-07 | 프로젝트 구성 — 01~05: 한 프로젝트 안에 폴더로 구분해도 된다. **06~08: 솔루션을 `{앱}.Core`(net8.0 클래스 라이브러리 — Models, Services, Presenters, View 인터페이스) / `{앱}.WinForms`(Forms) / `{앱}.Tests`로 나눈다.** Core가 `net8.0-windows`가 아니므로 Presenter가 WinForms를 참조하면 **컴파일 오류**가 나서 A-03이 자동으로 지켜진다. |
| A-08 | Presenter 단위 테스트: View 인터페이스를 구현한 **Fake View** 클래스로 테스트한다. 01~05는 권장(과제당 3개 이상), 06~08은 필수. |

### 폴더 구조 (01~05 기준)

```
01_Calculator/
  Program.vb                 ' Sub Main — 조립
  Models/      Calculator.vb
  Views/       ICalculatorView.vb, CalculatorForm.vb (+ .Designer.vb)
  Presenters/  CalculatorPresenter.vb
01_Calculator.Tests/
  FakeCalculatorView.vb, CalculatorPresenterTests.vb
```

### 기본 코드 골격

```vb
' Views/ICalculatorView.vb
Public Interface ICalculatorView
    ReadOnly Property Number1Text As String           ' View → Presenter: 입력값 (가공하지 않은 문자열)
    ReadOnly Property Number2Text As String
    Property ResultText As String                     ' Presenter → View: 표시값
    Sub ShowError(message As String)                  ' MessageBox는 View가 띄운다
    Function Confirm(message As String) As Boolean
    Event CalculateRequested As EventHandler(Of OperationEventArgs)   ' 사용자 행동
End Interface

' Presenters/CalculatorPresenter.vb  — Imports System.Windows.Forms 없음!
Public Class CalculatorPresenter
    Private ReadOnly _view As ICalculatorView
    Private ReadOnly _calc As Calculator
    Public Sub New(view As ICalculatorView, calc As Calculator)
        _view = view : _calc = calc
        AddHandler _view.CalculateRequested, AddressOf OnCalculateRequested
    End Sub
    Private Sub OnCalculateRequested(sender As Object, e As OperationEventArgs)
        ' 검증 → 계산 → _view.ResultText = ... / 실패 시 _view.ShowError(...)
    End Sub
End Class

' Program.vb
Module Program
    <STAThread>
    Sub Main()
        Application.SetHighDpiMode(HighDpiMode.SystemAware)
        Application.EnableVisualStyles()
        Application.SetCompatibleTextRenderingDefault(False)
        Dim view As New CalculatorForm()
        Dim presenter As New CalculatorPresenter(view, New Calculator())   ' 이벤트 구독으로 살아 있음
        Application.Run(view)
    End Sub
End Module
```

```vb
' 01_Calculator.Tests/FakeCalculatorView.vb — 화면 없이 Presenter를 테스트
Public Class FakeCalculatorView
    Implements ICalculatorView
    Public Property Number1Text As String Implements ICalculatorView.Number1Text   ' 테스트에서 값 설정
    Public Property Number2Text As String Implements ICalculatorView.Number2Text
    Public Property ResultText As String Implements ICalculatorView.ResultText
    Public ReadOnly Property Errors As New List(Of String)
    Public Sub ShowError(message As String) Implements ICalculatorView.ShowError
        Errors.Add(message)                     ' 메시지 박스 대신 기록
    End Sub
    Public Event CalculateRequested As EventHandler(Of OperationEventArgs) Implements ICalculatorView.CalculateRequested
    Public Sub ClickOperator(op As Operation)      ' 버튼 클릭 흉내
        RaiseEvent CalculateRequested(Me, New OperationEventArgs(op))
    End Sub
    ' ...
End Class

' 테스트: 0으로 나누기 → 오류 메시지 1건, 결과 비어 있음
<TestMethod> Public Sub Divide_By_Zero_Shows_Error()
    Dim view As New FakeCalculatorView With {.Number1Text = "5", .Number2Text = "0"}
    Dim p As New CalculatorPresenter(view, New Calculator())
    view.ClickOperator(Operation.Divide)
    Assert.AreEqual("0으로 나눌 수 없습니다.", view.Errors.Single())
    Assert.AreEqual("", view.ResultText)
End Sub
```

> **View 인터페이스 설계 팁**
> - 속성은 컨트롤이 아니라 **값**으로: `TextBox`가 아니라 `String`, `ComboBox`가 아니라 `SelectedPriority As Priority`.
> - 색상처럼 WinForms 타입이 필요한 표시는 **의미**로 전달: `Color.Red` 대신 `RowState.Overdue` → View가 빨간색으로 그림.
> - 포커스 이동도 의미로: `FocusField(CalculatorField.Number1)`.

## 공통 규칙 (모든 과제에 적용)

- **사용자에게 스택 트레이스를 보여주지 않는다.** 예외는 잡아서 이해할 수 있는 한국어 메시지로 바꿔 `MessageBox`로 보여준다.
- **예상 가능한 오류는 예외가 아니라 검증으로 막는다.** 예: 숫자 변환은 `Integer.Parse` + `Try/Catch` 대신 `Integer.TryParse`.
- **예상 못한 예외는 삼키지 않는다.** `Catch ex As Exception` 후 아무것도 안 하는 코드 금지. 최소한 메시지 표시 + 로그.
- **컨트롤 이름 규칙**: `txt`(TextBox), `btn`(Button), `lbl`(Label), `cbo`(ComboBox), `chk`(CheckBox), `rdo`(RadioButton), `lst`(ListBox), `lvw`(ListView), `dgv`(DataGridView), `num`(NumericUpDown), `dtp`(DateTimePicker), `mnu`(메뉴 항목), `sts`(StatusStrip 항목).
- **창 크기 변경 대응**: 모든 과제는 창을 키우거나 줄여도 레이아웃이 깨지지 않아야 한다(`MinimumSize` 지정 + `Anchor`/`Dock`).

## 배치도 읽는 법

각 과제의 UI 배치도는 텍스트로 그렸습니다.

```
┌──────────────┐   창/그룹 테두리
[  버튼  ]          Button
[__________]        TextBox
[ 항목     ▼]       ComboBox
( ) / (•)           RadioButton (꺼짐/켜짐)
[ ] / [v]           CheckBox (꺼짐/켜짐)
<컨트롤명>           컨트롤 Name 속성
```
