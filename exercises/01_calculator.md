# 01. 사칙연산 계산기

> 난이도 ★☆☆☆☆ · 예상 소요 2~3시간

## 목표

두 개의 숫자를 입력받아 사칙연산 결과를 보여주는 계산기를 만든다. 가장 기본적인 컨트롤 배치, 이벤트 처리, 숫자 변환과 예외 처리를 익힌다.

## 학습 포인트

- Form, Label, TextBox, Button, ListBox 기본 속성
- 여러 버튼이 **하나의 이벤트 핸들러를 공유**하기 (`Handles btnAdd.Click, btnSub.Click, ...`)
- `sender`를 `Button`으로 캐스팅해서 어떤 버튼이 눌렸는지 구분
- `Decimal.TryParse` vs `Decimal.Parse` 차이
- `DivideByZeroException`, `OverflowException`
- `AcceptButton`, `CancelButton`, `TabIndex`
- **MVP 기본형**: View 인터페이스 정의, Form이 이벤트만 전달, Presenter가 검증·계산 지시, `Sub Main`에서 조립

## UI 배치도

```
┌─ 사칙연산 계산기 ──────────────────────────────[_][□][X]┐
│                                                         │
│  첫 번째 수   [_______________________]  <txtNum1>      │
│                                                         │
│  두 번째 수   [_______________________]  <txtNum2>      │
│                                                         │
│   [  +  ]   [  -  ]   [  ×  ]   [  ÷  ]   [ 초기화 ]    │
│  <btnAdd> <btnSub>  <btnMul>  <btnDiv>   <btnClear>     │
│                                                         │
│  결과         [ 12 + 3 = 15                        ]    │
│               <lblResult> (테두리 있는 Label, 굵게)      │
│                                                         │
│  ┌─ 계산 기록 ─────────────────────────────────────┐    │
│  │ 12 + 3 = 15                                    │    │
│  │ 10 ÷ 4 = 2.5                                   │    │
│  │                                   <lstHistory> │    │
│  └────────────────────────────────────────────────┘    │
│                                    [ 기록 지우기 ]       │
│                                  <btnClearHistory>      │
└─────────────────────────────────────────────────────────┘
```

## 컨트롤 목록

| Name | 종류 | 주요 속성 |
|---|---|---|
| `CalculatorForm` | Form | Text="사칙연산 계산기", StartPosition=CenterScreen, MinimumSize=480×400, AcceptButton=없음 |
| `txtNum1`, `txtNum2` | TextBox | TextAlign=Right, MaxLength=20, Anchor=Top,Left,Right |
| `btnAdd`/`btnSub`/`btnMul`/`btnDiv` | Button | Text="+", "-", "×", "÷", 크기 동일 |
| `btnClear` | Button | Text="초기화", 폼의 **CancelButton**으로 지정 (Esc 키) |
| `lblResult` | Label | AutoSize=False, BorderStyle=FixedSingle, Font Bold 12pt, TextAlign=MiddleRight |
| `grpHistory` | GroupBox | Text="계산 기록", Anchor=Top,Bottom,Left,Right |
| `lstHistory` | ListBox | Dock=Fill (GroupBox 안) |
| `btnClearHistory` | Button | Text="기록 지우기", Anchor=Bottom,Right |

**TabIndex 순서**: txtNum1 → txtNum2 → btnAdd → btnSub → btnMul → btnDiv → btnClear → lstHistory → btnClearHistory

## MVP 구조 (필수)

공통 규칙은 [README의 MVP 구조](../README.md#mvp-구조-모든-과제-필수)를 따른다.

```
01_Calculator/
  Program.vb
  Models/      Operation.vb (Enum), CalculationRecord.vb, Calculator.vb, CalculationHistory.vb
  Views/       ICalculatorView.vb, CalculatorForm.vb
  Presenters/  CalculatorPresenter.vb
01_Calculator.Tests/   FakeCalculatorView.vb, CalculatorPresenterTests.vb
```

| 클래스 | 책임 |
|---|---|
| `Calculator` (Model) | `Calculate(a, op, b) As CalculationRecord`. 0으로 나누면 `DivideByZeroException`, 범위 초과 시 `OverflowException`을 **던진다** |
| `CalculationRecord` (Model) | 계산 한 건(A, Op, B, Result). `ToString()`이 `12 + 3 = 15` 형식 문자열 반환 |
| `CalculationHistory` (Model) | 최신순 목록, 최대 20개 유지(F-03), 전체 삭제 |
| `CalculatorPresenter` | 입력 문자열 → 숫자 변환·검증(E-01, E-02, E-05, E-06), 0 나누기 사전 검증(E-03), 예외 처리(E-04, E-07), 기록 갱신 지시, 버튼 활성화 결정 |
| `CalculatorForm` (View) | 컨트롤 ↔ 인터페이스 속성 연결, 버튼 클릭을 이벤트로 전달, `MessageBox` 표시 |

```vb
Public Enum CalculatorField
    Number1
    Number2
End Enum

Public Interface ICalculatorView
    Property Number1Text As String
    Property Number2Text As String
    Property ResultText As String
    Property ClearHistoryEnabled As Boolean
    Sub ShowHistory(entries As IReadOnlyList(Of String))
    Sub FocusField(field As CalculatorField, selectAll As Boolean)
    Sub ShowError(message As String)
    Sub ShowWarning(message As String)
    Function Confirm(message As String) As Boolean

    Event CalculateRequested As EventHandler(Of OperationEventArgs)   ' 연산 버튼 (F-09)
    Event ClearRequested As EventHandler                              ' 초기화 / Esc
    Event ClearHistoryRequested As EventHandler
    Event HistoryItemActivated As EventHandler(Of IndexEventArgs)     ' 기록 더블클릭 (F-08)
End Interface
```

### 구조 점검 항목

| ID | 점검 |
|---|---|
| A-01 | `CalculatorForm.vb`에 `TryParse`, `Select Case`, `Try/Catch`, 연산 기호(`+`, `÷`)에 대한 분기가 없다. |
| A-02 | 기록 20개 제한은 `CalculationHistory`에만 있다. Form은 `ShowHistory`로 받은 목록을 그대로 그린다. |
| A-03 | `기록 지우기` 버튼의 활성화 여부를 Form이 스스로 계산하지 않는다 (`ClearHistoryEnabled`로 받음). |
| A-04 | `CalculatorPresenter.vb`에 `Imports System.Windows.Forms`가 없다. |

## 기능 요구사항

| ID | 요구사항 |
|---|---|
| F-01 | 두 수를 입력하고 연산 버튼을 누르면 결과가 `lblResult`에 `{수1} {연산자} {수2} = {결과}` 형식으로 표시된다. |
| F-02 | 계산이 성공할 때마다 같은 문자열이 `lstHistory`의 **맨 위**에 추가된다. (최신이 위) |
| F-03 | 기록은 최대 **20개**까지만 유지한다. 21번째가 추가되면 가장 오래된 기록을 삭제한다. |
| F-04 | 결과는 소수점 이하 최대 **10자리**까지 표시하고, 불필요한 뒤쪽 0은 표시하지 않는다. (예: `2.5000` → `2.5`) |
| F-05 | 정수/소수 모두 입력 가능하다. 음수도 가능하다. |
| F-06 | `초기화` 버튼 또는 **Esc** 키를 누르면 두 입력칸과 결과가 비워지고 커서가 `txtNum1`로 이동한다. 기록은 유지된다. |
| F-07 | `기록 지우기`를 누르면 "기록을 모두 지우시겠습니까?" 확인 후 기록을 삭제한다. 기록이 없으면 버튼은 비활성화되어 있다. |
| F-08 | 기록 항목을 **더블클릭**하면 해당 계산의 두 수가 입력칸에 다시 채워진다. |
| F-09 | 네 개의 연산 버튼은 **하나의 이벤트 핸들러**로 처리한다. |

## 예외/검증 요구사항

| ID | 상황 | 기대 동작 |
|---|---|---|
| E-01 | 입력칸이 비어 있음 (공백만 있는 경우 포함) | "첫 번째 수를 입력하세요." 메시지(경고 아이콘), 해당 입력칸에 포커스 |
| E-02 | 숫자가 아닌 값 (`abc`, `1.2.3`, `12a`) | "숫자 형식이 올바르지 않습니다: abc" 메시지, 해당 입력칸 전체 선택 + 포커스 |
| E-03 | 0으로 나누기 | "0으로 나눌 수 없습니다." 메시지. 결과칸은 비우고 기록에 추가하지 않는다. |
| E-04 | 결과가 `Decimal` 범위를 초과 (예: `79228162514264337593543950335 × 2`) | "계산 결과가 너무 큽니다." 메시지. `OverflowException`을 잡아서 처리. |
| E-05 | 입력 앞뒤 공백 (`" 12 "`) | 공백을 제거하고 정상 계산 |
| E-06 | 천 단위 구분 기호 (`1,000`) | 정상 숫자로 인식 (`NumberStyles` 활용) |
| E-07 | 어떤 오류가 나도 프로그램이 종료되면 안 된다 | 예상 못한 예외는 `Catch ex As Exception`으로 잡아 "알 수 없는 오류: {메시지}" 표시 |

> **설계 힌트**: E-01, E-02, E-05, E-06은 `TryParse`로 "검증"하고, E-03은 계산 전에 `If 수2 = 0` 으로 "검증"하고, E-04만 `Try/Catch`로 "예외 처리"합니다. 검증과 예외 처리의 차이를 느껴보세요.

## 테스트 시나리오

- [ ] `12` + `3` → `12 + 3 = 15`
- [ ] `10` ÷ `4` → `10 ÷ 4 = 2.5`
- [ ] `1` ÷ `3` → `1 ÷ 3 = 0.3333333333` (10자리)
- [ ] `-5` × `-2` → `-5 × -2 = 10`
- [ ] `1,000` + `1` → `1,000 + 1 = 1001` 또는 `1000 + 1 = 1001` (표기 방식은 자유, 일관되게)
- [ ] 첫 번째 칸 비우고 `+` → E-01 메시지, `txtNum1`에 포커스
- [ ] `abc` + `1` → E-02 메시지, `abc` 전체 선택
- [ ] `5` ÷ `0` → E-03 메시지, 기록 추가 안 됨
- [ ] `79228162514264337593543950335` × `2` → E-04 메시지, 프로그램 정상 유지
- [ ] 21번 계산 → 기록 20개 유지, 가장 오래된 것이 사라짐
- [ ] Esc → 입력 초기화, 기록은 그대로
- [ ] 기록 0개일 때 `기록 지우기` 비활성화 → 계산 1회 후 활성화
- [ ] 기록 더블클릭 → 입력칸에 값 복원
- [ ] 창 크기를 키우면 입력칸 가로 폭과 기록 목록이 함께 커짐

### Presenter 단위 테스트 (권장)

- [ ] 첫 번째 수 빈칸 → `Errors`/`Warnings`에 E-01 메시지 1건, `FocusField(Number1, …)` 호출됨
- [ ] `5` ÷ `0` → E-03 메시지, `ResultText = ""`, 기록 0건
- [ ] 21번 계산 → `ShowHistory`로 마지막에 받은 목록이 20개, 첫 항목이 최신
- [ ] 시작 직후 `ClearHistoryEnabled = False`, 계산 1회 후 `True`
- [ ] `Calculator` 단독 테스트: `Decimal.MaxValue × 2` → `OverflowException`

## 힌트

```vb
' ── View (CalculatorForm.vb): 어떤 버튼인지 → Operation으로 바꿔 전달만 한다
Private Sub Operator_Click(sender As Object, e As EventArgs) _
    Handles btnAdd.Click, btnSub.Click, btnMul.Click, btnDiv.Click
    Dim op = CType(DirectCast(sender, Button).Tag, Operation)   ' 디자이너에서 Tag 지정 또는 Load에서 설정
    RaiseEvent CalculateRequested(Me, New OperationEventArgs(op))
End Sub

Public Sub ShowError(message As String) Implements ICalculatorView.ShowError
    MessageBox.Show(Me, message, "오류", MessageBoxButtons.OK, MessageBoxIcon.Error)
End Sub

' ── Presenter (CalculatorPresenter.vb): 검증 → 계산 → 표시 지시
Private Sub OnCalculateRequested(sender As Object, e As OperationEventArgs)
    Dim a As Decimal, b As Decimal
    If Not TryReadNumber(_view.Number1Text, CalculatorField.Number1, "첫 번째 수", a) Then Return
    If Not TryReadNumber(_view.Number2Text, CalculatorField.Number2, "두 번째 수", b) Then Return
    If e.Operation = Operation.Divide AndAlso b = 0D Then
        _view.ResultText = ""
        _view.ShowError("0으로 나눌 수 없습니다.") : Return
    End If

    Try
        Dim record = _calculator.Calculate(a, e.Operation, b)   ' CalculationRecord 반환
        _history.Add(record)
        _view.ResultText = record.ToString()
        RefreshHistory()           ' _view.ShowHistory(...), _view.ClearHistoryEnabled = ...
    Catch ex As OverflowException
        _view.ShowError("계산 결과가 너무 큽니다.")
    End Try
End Sub
```

- 소수점 뒤 0 제거: `result.ToString("0.##########")`
- 천 단위 쉼표 허용: `Decimal.TryParse(s, NumberStyles.Number, CultureInfo.CurrentCulture, value)`
- 기록 맨 위 추가: `lstHistory.Items.Insert(0, text)`

## 확장 과제

1. 키보드 `+ - * /` 키로도 연산 버튼이 눌리도록 (`KeyPreview = True` + `KeyDown`)
2. 나머지(`%`), 거듭제곱(`^`) 버튼 추가 — 거듭제곱의 오버플로는 어떻게 처리할까?
3. 연산 버튼을 `Select Case` 대신 `Dictionary(Of String, Func(Of Decimal, Decimal, Decimal))`로 처리해 보기
