# 06. 재고 관리 (다중 폼)

> 난이도 ★★★★☆ · 예상 소요 8~10시간

## 목표

상품 등록과 입고/출고를 관리하는 소규모 재고 관리 프로그램을 만든다. **여러 개의 폼**을 띄우고 데이터를 주고받는 방법, 그리고 **폼 코드에서 비즈니스 로직을 분리**하는 구조를 익힌다.

## 학습 포인트

- 모달(`ShowDialog`) vs 모덜리스(`Show`) 폼
- **화면마다 View + Presenter 한 쌍**, 화면 전환은 `IScreenFactory`로 추상화 (Presenter가 다른 Form을 직접 `New` 하지 않음)
- 대화상자 결과 돌려받기: Presenter의 `Result` 속성, 생성자로 데이터 넘기기
- 서비스 이벤트로 화면 간 통지 (`InventoryService.StockChanged` → 여러 Presenter가 구독/해제)
- 계층 분리: Model / Service / Presenter / View, 솔루션을 `Core` · `WinForms` · `Tests` 3개 프로젝트로 분리
- 서비스에서 **사용자 정의 예외**(`InsufficientStockException`) 던지기 → Presenter에서 잡아 View에 메시지 표시 요청
- `NumericUpDown`, `Decimal` 금액 계산, 통화 서식(`"N0"`, `"C"`)
- 거래 이력(트랜잭션 로그)과 재고 수량의 일관성

## 화면 구성

```
MainForm (상품 목록)
 ├─ [상품 등록/수정]  → ProductEditForm   (모달)
 ├─ [입고] / [출고]   → StockMoveForm     (모달)
 └─ [이력 보기]       → HistoryForm       (모덜리스, 하나만)
```

### MainForm

```
┌─ 재고 관리 ────────────────────────────────────────────────────────────[_][□][X]┐
│ [상품 등록] [수정] [삭제] │ [▲ 입고] [▼ 출고] │ [이력 보기]  [ ] 재고 부족만 보기 │
│ <btnNew> <btnEdit><btnDelete> <btnStockIn><btnStockOut> <btnHistory> <chkLowOnly>│
├────────────────────────────────────────────────────────────────────────────────┤
│ ┌──────────┬────────────────┬────────┬──────────┬────────┬────────┬──────────┐ │
│ │ 코드      │ 상품명          │ 분류    │ 단가      │ 현재고  │ 안전재고│ 재고금액  │ │
│ │──────────┼────────────────┼────────┼──────────┼────────┼────────┼──────────│ │
│ │ P-0001   │ 무선 마우스      │ 전자    │  25,000  │    42  │    10  │1,050,000 │ │
│ │ P-0002   │ A4 용지         │ 사무    │   5,500  │  ⚠ 3  │    20  │   16,500 │ │← 빨강 배경
│ │ P-0003   │ 볼펜(흑)        │ 사무    │     800  │   150  │    50  │  120,000 │ │
│ │                                                     <dgvProducts>          │ │
│ └────────────────────────────────────────────────────────────────────────────┘ │
├────────────────────────────────────────────────────────────────────────────────┤
│ 상품 3종 · 총 재고금액 1,186,500원 · 재고 부족 1종                 <stsSummary>  │
└────────────────────────────────────────────────────────────────────────────────┘
```

### ProductEditForm (등록/수정 공용)

```
┌─ 상품 등록 ──────────────────────────[X]┐     ← 수정 시 제목 "상품 수정"
│ 상품 코드   [P-0004______]  <txtCode>    │     ← 수정 시 ReadOnly
│ 상품명*     [______________] <txtName>   │
│ 분류*       [사무       ▼]  <cboCategory>│     ← DropDown(직접 입력 가능)
│ 단가(원)*   [      5,500 ▲▼] <numPrice>  │
│ 안전재고    [         20 ▲▼] <numSafety> │
│ 초기 재고   [          0 ▲▼] <numInitial>│     ← 등록 시에만 보임
│ 비고        [______________] <txtNote>   │
│                                          │
│                  [  확인  ] [  취소  ]    │
│                  <btnOK>    <btnCancel>  │
└──────────────────────────────────────────┘
```

### StockMoveForm (입고/출고 공용)

```
┌─ 출고 ────────────────────────────────[X]┐
│ 상품        P-0002 A4 용지               │
│ 현재 재고   3 개                         │
│ 수량*       [        1 ▲▼]  <numQty>     │
│ 출고 후     2 개  (안전재고 20 미만!)      │  ← 실시간 계산, 경고 시 빨강
│ 일자        [2026-11-30 ▼] <dtpDate>     │
│ 거래처      [_____________] <txtPartner> │
│ 메모        [_____________] <txtMemo>    │
│                  [  확인  ] [  취소  ]    │
└──────────────────────────────────────────┘
```

### HistoryForm

```
┌─ 입출고 이력 ─────────────────────────────────────────────[_][□][X]┐
│ 상품 [전체          ▼]  기간 [2026-11-01▼] ~ [2026-11-30▼] [조회]   │
│ ┌──────────────────┬────────┬──────────┬──────┬────────┬────────┐ │
│ │ 일시              │ 구분   │ 상품      │ 수량  │ 이후재고│ 거래처 │ │
│ │──────────────────┼────────┼──────────┼──────┼────────┼────────│ │
│ │ 2026-11-30 14:02 │ 출고   │ A4 용지   │  -17 │      3 │ 총무팀 │ │
│ │ 2026-11-28 09:15 │ 입고   │ A4 용지   │  +20 │     20 │ 문구사 │ │
│ └──────────────────────────────────────────────────────────────────┘│
│ 입고 합계 +20 · 출고 합계 -17                                       │
└──────────────────────────────────────────────────────────────────────┘
```

## MVP 구조 (필수)

공통 규칙은 [README의 MVP 구조](../README.md#mvp-구조-모든-과제-필수)를 따른다. 이 과제부터 **솔루션 3분할(A-07)과 Presenter 단위 테스트(A-08)가 필수**다.

```
Inventory.sln
├─ Inventory.Core/                 (net8.0 클래스 라이브러리 — WinForms 참조 불가)
│   Models/      Product.vb, StockTransaction.vb, MoveType.vb, ProductRow.vb, HistoryRow.vb
│   Services/    InventoryService.vb          ' 모든 업무 규칙
│                InventoryExceptions.vb       ' InventoryException(부모), InsufficientStockException,
│                                             ' DuplicateProductException, ProductNotFoundException, ...
│                IInventoryStore.vb, JsonInventoryStore.vb, IClock.vb
│   Views/       IMainView.vb, IProductEditView.vb, IStockMoveView.vb, IHistoryView.vb
│   Presenters/  MainPresenter.vb, ProductEditPresenter.vb, StockMovePresenter.vb, HistoryPresenter.vb
│   Navigation/  IScreenFactory.vb
├─ Inventory.WinForms/             (net8.0-windows, Core 참조)
│   Program.vb                     ' 서비스 생성 → ScreenFactory 생성 → MainForm + MainPresenter 조립
│   Forms/       MainForm.vb, ProductEditForm.vb, StockMoveForm.vb, HistoryForm.vb
│   WinFormsScreenFactory.vb       ' IScreenFactory 구현: Form + Presenter 생성, ShowDialog / Show
└─ Inventory.Tests/                (Core 참조)
    Fakes/       FakeMainView.vb, FakeStockMoveView.vb, ..., FakeScreenFactory.vb, InMemoryInventoryStore.vb, FakeClock.vb
    InventoryServiceTests.vb, StockMovePresenterTests.vb, ...
```

### 화면 전환 추상화

```vb
' Inventory.Core/Navigation/IScreenFactory.vb
Public Interface IScreenFactory
    ''' 등록(product = Nothing) 또는 수정. 저장된 상품을 반환, 취소 시 Nothing
    Function ShowProductEditor(product As Product) As Product
    ''' 입고/출고. 처리되었으면 True
    Function ShowStockMove(productCode As String, type As MoveType) As Boolean
    ''' 모덜리스 이력 창. 이미 열려 있으면 앞으로 가져오고 필터만 변경 (F-09, F-11)
    Sub ShowHistory(productCode As String)
End Interface
```

`MainPresenter`는 `IScreenFactory`만 알고, 실제로 어떤 Form이 뜨는지는 모른다. 테스트에서는 `FakeScreenFactory`가 "사용자가 등록 창에서 이 상품을 저장했다"는 상황을 흉내 낸다.

### Presenter별 책임

| Presenter | View | 책임 |
|---|---|---|
| `MainPresenter` | `IMainView` | 목록·필터(F-07)·상태바(F-12), 버튼 활성화(E-14), 삭제 규칙 처리(E-09~E-10), 다른 화면 열기 |
| `ProductEditPresenter` | `IProductEditView` | 등록/수정 모드(F-02), 코드 자동 채번 표시(F-01), V-01~V-06 검증, 성공 시 `Result` 설정 후 `view.Close(ok:=True)` (F-03) |
| `StockMovePresenter` | `IStockMoveView` | 처리 후 재고 실시간 계산·경고(F-04), E-01~E-06 처리, `InventoryException`을 잡아 메시지로 |
| `HistoryPresenter` | `IHistoryView` | 조회 조건, 합계, `StockChanged` 구독·**View가 닫힐 때 구독 해제** (F-10) |

```vb
Public Interface IStockMoveView
    Property Title As String                    ' "입고" / "출고"
    Property ProductText As String
    Property CurrentStockText As String
    ReadOnly Property Quantity As Integer
    Property AfterStockText As String
    Property AfterStockWarning As Boolean       ' True면 View가 빨간색으로 (색은 View가 결정)
    ReadOnly Property MoveDate As Date
    ReadOnly Property Partner As String
    ReadOnly Property Memo As String
    Property ConfirmEnabled As Boolean
    Sub ShowWarning(message As String)
    Function Confirm(message As String) As Boolean
    Sub Close(ok As Boolean)                    ' View가 DialogResult를 설정하고 닫힘

    Event QuantityChanged As EventHandler
    Event ConfirmRequested As EventHandler
End Interface
```

나머지 View 인터페이스(`IMainView`, `IProductEditView`, `IHistoryView`)는 위 형식을 참고해 직접 설계한다.

### 구조 점검 항목

| ID | 점검 |
|---|---|
| A-01 | `Inventory.Core`가 `net8.0`(`-windows` 아님)이며 빌드된다 — Presenter에 WinForms 의존이 없다는 증거. |
| A-02 | Form 클래스 안에서 `Product.Quantity -= …` 같은 데이터 변경이 없다. 데이터 변경은 `InventoryService` 메서드로만. |
| A-03 | Presenter 안에 `New ProductEditForm` 같은 Form 생성 코드가 없다. 모두 `IScreenFactory` 경유. |
| A-04 | 금액 서식(`N0`)을 적용하는 위치가 Presenter(또는 Row DTO 생성부) 한 곳이다. |
| A-05 | `HistoryPresenter`가 View 종료 시 `StockChanged` 구독을 해제한다. 이력 창을 10번 열고 닫은 뒤 입고해도 핸들러는 1번(열려 있을 때)만 실행된다. |

## 기능 요구사항

| ID | 요구사항 |
|---|---|
| F-01 | 상품 코드는 `P-0001` 형식으로 자동 채번 (현재 최대 번호 + 1). 사용자가 직접 수정 가능. |
| F-02 | 등록/수정은 **하나의 View(`ProductEditForm`) + 하나의 Presenter(`ProductEditPresenter`)**로 처리한다. Presenter 생성자에 `Product`를 넘기면 수정 모드, `Nothing`이면 등록 모드. |
| F-03 | 확인 버튼은 검증 통과 시에만 창이 닫힌다(`DialogResult.OK`). 저장된 상품은 `ProductEditPresenter.Result`로 꺼내고, `IScreenFactory.ShowProductEditor`가 이를 반환한다. |
| F-04 | 입고/출고 폼은 현재 재고와 처리 후 재고를 **수량 변경 즉시** 계산해 보여준다. 처리 후 재고가 안전재고 미만이면 빨간색 경고 문구. |
| F-05 | 입고/출고가 확정되면 `StockTransaction`이 기록되고 상품 재고가 바뀐다. **두 작업은 항상 함께 성공하거나 함께 실패**해야 한다. |
| F-06 | 상품 초기 재고 등록도 "입고" 이력으로 남긴다 (거래처 = "초기 등록"). |
| F-07 | 현재고 < 안전재고 인 행은 연빨강 배경 + ⚠ 아이콘. `재고 부족만 보기` 체크 시 해당 상품만 표시. |
| F-08 | 그리드 더블클릭 = 수정. 행 우클릭 컨텍스트 메뉴: 수정/입고/출고/이력/삭제. |
| F-09 | `HistoryForm`은 모덜리스로 열리고 **이미 열려 있으면 새로 만들지 않고 앞으로 가져온다**(`Activate`). |
| F-10 | `HistoryForm`이 열린 상태에서 MainForm에서 입출고하면 이력 화면이 **자동 갱신**된다 (`HistoryPresenter`가 서비스의 `StockChanged` 이벤트 구독). |
| F-11 | 이력 화면에서 특정 상품을 선택하고 열었다면(F-08 컨텍스트 메뉴) 해당 상품으로 필터된 상태로 시작. |
| F-12 | 하단 상태바: 상품 종류 수, 총 재고금액(Σ 단가×현재고), 재고 부족 종류 수. |
| F-13 | 금액은 모두 `Decimal`로 계산하고 `N0` 서식(천 단위 쉼표)으로 표시. |

## 예외/검증 요구사항

### 상품 등록/수정 (ProductEditForm)

| ID | 대상 | 규칙 | 메시지 |
|---|---|---|---|
| V-01 | 코드 | 필수, `^P-\d{4}$` | 상품 코드는 P-0000 형식이어야 합니다. |
| V-02 | 코드 | 중복 불가 (서비스에서 `DuplicateProductException`) | 이미 존재하는 상품 코드입니다: P-0001 |
| V-03 | 상품명 | 필수, 1~50자, 같은 분류 내 중복 불가 | 같은 분류에 동일한 상품명이 있습니다. |
| V-04 | 분류 | 필수. 목록에 없는 새 분류 입력 시 "새 분류 '{x}'를 추가할까요?" | — |
| V-05 | 단가 | 0 이상 10,000,000 이하 (NumericUpDown 범위로 제한). 0이면 "단가가 0원입니다. 계속할까요?" | — |
| V-06 | 수정 시 단가 변경 | 변경 전/후 단가를 보여주고 확인 | 단가를 25,000원 → 27,000원으로 변경합니다. |

### 입출고 (StockMoveForm / InventoryService)

| ID | 상황 | 기대 동작 |
|---|---|---|
| E-01 | 수량 0 | 확인 버튼 비활성 |
| E-02 | 출고 수량 > 현재고 | 서비스가 `InsufficientStockException(현재고, 요청수량)` 발생 → Presenter가 잡아 "재고가 부족합니다. (현재 3개, 요청 5개)" 표시 요청, 창은 닫히지 않음 |
| E-03 | 출고 후 재고가 안전재고 미만 | 경고만 표시하고 처리는 허용 ("출고 후 재고가 안전재고(20) 미만이 됩니다. 계속할까요?") |
| E-04 | 입고 후 재고가 `Integer.MaxValue` 초과 | `OverflowException` → "수량이 너무 큽니다." (`Checked` 연산 확인) |
| E-05 | 거래 일자가 미래 | "미래 날짜로는 입출고할 수 없습니다." |
| E-06 | 거래 일자가 그 상품의 마지막 거래보다 이전 | "마지막 거래(2026-11-28) 이전 날짜입니다. 계속할까요?" |
| E-07 | 저장(파일 쓰기) 실패 | 메모리상의 재고 변경과 이력 추가를 **되돌린다**(롤백). "저장에 실패해 처리를 취소했습니다." |
| E-08 | 서비스에 존재하지 않는 상품 코드로 호출 | `ProductNotFoundException` — 다른 창에서 삭제된 경우를 대비 |

### 삭제

| ID | 상황 | 기대 동작 |
|---|---|---|
| E-09 | 재고가 0이 아닌 상품 삭제 | "재고가 남아 있는 상품(42개)은 삭제할 수 없습니다. 출고 또는 재고 조정 후 삭제하세요." |
| E-10 | 이력이 있는 상품 삭제 | 실제 삭제 대신 `IsDiscontinued=True` (단종 처리). 목록에서 숨김, 이력은 유지 |
| E-11 | 이력 창에서 보고 있는 상품이 단종됨 | 이력 창은 정상 동작 (상품명 뒤에 "(단종)") |

### 공통

| ID | 상황 | 기대 동작 |
|---|---|---|
| E-12 | 서비스에서 발생한 **사용자 정의 예외** | Presenter에서 `InventoryException`으로 잡아 `view.ShowWarning(ex.Message)` |
| E-13 | 그 외 예상 못한 예외 | 오류 메시지 + `error.log`에 시간·스택 트레이스 기록 |
| E-14 | 선택된 행 없이 수정/입고/출고/삭제 | 버튼이 애초에 비활성화되어 있어야 함 |

## 테스트 시나리오

- [ ] 상품 등록(초기 재고 10) → 목록 추가 + 이력에 "입고 10, 초기 등록"
- [ ] 코드 `P-0001`로 중복 등록 → V-02, 폼 닫히지 않음, 입력값 유지
- [ ] 등록 폼 취소 → 아무것도 추가되지 않음
- [ ] 수정 → 단가 변경 확인 메시지 → 그리드 및 상태바 총액 갱신
- [ ] 재고 3개 상품 5개 출고 → E-02, 폼 유지
- [ ] 출고 후 안전재고 미만 → E-03 경고, 계속 시 행이 빨갛게
- [ ] 이력 창 열어둔 채로 입고 → 이력 창 자동 갱신 (F-10)
- [ ] 이력 보기 버튼 두 번 → 창 하나만 (F-09)
- [ ] 저장 파일을 읽기 전용으로 바꾸고 출고 → E-07, 재고 수치가 원래대로
- [ ] 재고 있는 상품 삭제 → E-09 / 재고 0이고 이력 있는 상품 삭제 → 목록에서 사라지지만 이력에는 남음

### 단위 테스트 (필수)

- [ ] `InventoryService`: E-02(재고 부족 예외와 `Available`/`Requested` 값), E-04(오버플로), E-07(저장소가 예외를 던지면 재고·이력 모두 원래대로)
- [ ] `StockMovePresenter` + Fake View: 수량 변경 → `AfterStockText`, `AfterStockWarning` 값 확인 (F-04)
- [ ] `StockMovePresenter` + Fake View: 재고 부족 출고 → `ShowWarning` 1회, `Close` 호출 안 됨 (E-02)
- [ ] `ProductEditPresenter` + Fake View: 중복 코드 → 오류 표시, `Result Is Nothing`, `Close` 호출 안 됨 (V-02)
- [ ] `MainPresenter` + `FakeScreenFactory`: 등록 창이 상품을 반환하도록 설정 → `ShowProducts`로 받은 목록에 추가됨 / `Nothing` 반환 → 변화 없음
- [ ] `HistoryPresenter`: View 닫힘 이벤트 후 입고 → Fake View의 `ShowRows` 호출 횟수가 늘지 않음 (A-05)

## 힌트

```vb
' ── Core/Services: 사용자 정의 예외 (부모 클래스를 두면 Presenter에서 한 번에 잡기 쉽다)
Public Class InventoryException
    Inherits Exception
    Public Sub New(message As String)
        MyBase.New(message)
    End Sub
End Class

Public Class InsufficientStockException
    Inherits InventoryException
    Public ReadOnly Property Available As Integer
    Public ReadOnly Property Requested As Integer
    Public Sub New(available As Integer, requested As Integer)
        MyBase.New($"재고가 부족합니다. (현재 {available}개, 요청 {requested}개)")
        Me.Available = available : Me.Requested = requested
    End Sub
End Class

' ── Core/Presenters/StockMovePresenter.vb
Private Sub OnConfirmRequested(sender As Object, e As EventArgs)
    Try
        _service.StockOut(_productCode, _view.Quantity, _view.MoveDate, _view.Partner, _view.Memo)
        _view.Close(ok:=True)                 ' 성공 시에만 닫힘
    Catch ex As InventoryException
        _view.ShowWarning(ex.Message)
    End Try
End Sub

' ── WinForms/WinFormsScreenFactory.vb
Public Function ShowStockMove(productCode As String, type As MoveType) As Boolean _
    Implements IScreenFactory.ShowStockMove
    Using form As New StockMoveForm()
        Dim presenter As New StockMovePresenter(form, _service, productCode, type)
        Return form.ShowDialog(_owner) = DialogResult.OK
    End Using
End Function

Private _historyForm As HistoryForm
Public Sub ShowHistory(productCode As String) Implements IScreenFactory.ShowHistory
    If _historyForm Is Nothing OrElse _historyForm.IsDisposed Then
        _historyForm = New HistoryForm()
        _historyPresenter = New HistoryPresenter(_historyForm, _service)
        _historyForm.Show(_owner)
    End If
    _historyPresenter.FilterBy(productCode)
    _historyForm.Activate()
End Sub
```

- 버튼의 `DialogResult` 속성을 디자이너에서 `OK`로 지정하면 검증 실패해도 창이 닫힙니다. `None`으로 두고 `IStockMoveView.Close(ok)` 구현에서 `Me.DialogResult = …`로 설정하세요.
- 롤백(E-07): 변경 전 값을 기억 → 저장 시도 → 실패 시 복원. 또는 "복사본에 적용 → 저장 성공 → 원본 교체" 방식. **이 로직은 `InventoryService` 안에** 있어야 Presenter 테스트와 무관하게 서비스 테스트로 검증할 수 있습니다.
- 구독 해제(A-05): `IHistoryView`에 `Event Closed As EventHandler`를 두고, `HistoryPresenter`가 그 이벤트에서 `RemoveHandler _service.StockChanged, …`를 합니다. 해제하지 않으면 닫힌 폼을 갱신하려다 `ObjectDisposedException`이 날 수 있습니다.
- `_owner`(메인 창)는 `WinFormsScreenFactory` 생성자에서 받습니다. 조립 순서: `MainForm` 생성 → `New WinFormsScreenFactory(mainForm, service)` → `New MainPresenter(mainForm, service, factory)`.

## 확장 과제

1. 재고 조정(실사) 기능: 실제 수량 입력 → 차이만큼 `Adjust` 이력
2. 이력을 Excel(`ClosedXML`) 또는 CSV로 내보내기
3. 이동평균 단가 계산 (입고 단가가 매번 다를 때)
