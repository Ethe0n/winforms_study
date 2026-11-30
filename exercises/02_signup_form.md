# 02. 회원가입 폼

> 난이도 ★★☆☆☆ · 예상 소요 3~4시간

## 목표

다양한 입력 컨트롤로 구성된 회원가입 화면을 만들고, **입력 검증(Validation)**을 체계적으로 구현한다. 오류를 메시지 박스로 하나씩 띄우는 대신, 각 입력칸 옆에 아이콘으로 표시하는 방식(`ErrorProvider`)을 익힌다.

## 학습 포인트

- TextBox(`UseSystemPasswordChar`), ComboBox(`DropDownStyle`), RadioButton, CheckBox, DateTimePicker, NumericUpDown
- `ErrorProvider` 로 컨트롤별 오류 표시
- `Validating` / `Validated` 이벤트, `CausesValidation`, `Me.ValidateChildren()`
- `System.Text.RegularExpressions.Regex`
- 날짜 계산 (만 나이)
- 실시간 피드백 (`TextChanged`) vs 제출 시 검증
- **MVP**: 검증 규칙은 Model(`SignupValidator`), 언제 검증할지는 Presenter, 오류를 어떻게 보여줄지는 View

## UI 배치도

```
┌─ 회원가입 ───────────────────────────────────────────[X]┐
│                                                          │
│  ┌─ 계정 정보 ────────────────────────────────────────┐  │
│  │ 아이디*      [________________] [중복 확인]         │  │
│  │              <txtUserId>        <btnCheckId>       │  │
│  │              영문 소문자/숫자 4~16자  <lblIdHint>    │  │
│  │ 비밀번호*    [****************]                    │  │
│  │              <txtPassword>                         │  │
│  │              강도: ■■■□□ 보통   <pbStrength><lblStrength>│
│  │ 비밀번호 확인* [****************]  <txtPasswordConfirm>│
│  │ [ ] 비밀번호 표시  <chkShowPassword>                │  │
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│  ┌─ 개인 정보 ────────────────────────────────────────┐  │
│  │ 이름*        [________________]  <txtName>         │  │
│  │ 이메일*      [________________]  <txtEmail>        │  │
│  │ 휴대폰       [010▼]-[____]-[____]                  │  │
│  │              <cboPhone1><txtPhone2><txtPhone3>      │  │
│  │ 생년월일*    [2000-01-01    ▼]  만 26세  <dtpBirth><lblAge>│
│  │ 성별         (•) 선택 안 함 ( ) 남 ( ) 여            │  │
│  │              <rdoGenderNone><rdoMale><rdoFemale>   │  │
│  │ 관심 분야    [v] 개발 [ ] 디자인 [ ] 기획 [ ] 마케팅  │  │
│  │              <chkInterest1..4>                     │  │
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│  [v] (필수) 이용약관에 동의합니다   [약관 보기]          │
│  <chkAgreeTerms>                    <lnkTerms>(LinkLabel)│
│  [ ] (선택) 마케팅 정보 수신 동의   <chkAgreeMarketing>  │
│                                                          │
│                          [  가입하기  ]  [  취소  ]       │
│                          <btnSubmit>     <btnCancel>     │
└──────────────────────────────────────────────────────────┘
```

## 컨트롤 목록

| Name | 종류 | 주요 속성 |
|---|---|---|
| `SignupForm` | Form | FormBorderStyle=FixedDialog, MaximizeBox=False, AcceptButton=btnSubmit, CancelButton=btnCancel |
| `txtUserId` | TextBox | MaxLength=16, CharacterCasing=Lower |
| `btnCheckId` | Button | Text="중복 확인", **CausesValidation=False** |
| `txtPassword`, `txtPasswordConfirm` | TextBox | UseSystemPasswordChar=True, MaxLength=20 |
| `pbStrength` | ProgressBar | Minimum=0, Maximum=5 |
| `cboPhone1` | ComboBox | DropDownStyle=DropDownList, Items: 010, 011, 016, 017, 018, 019 |
| `txtPhone2`, `txtPhone3` | TextBox | MaxLength=4 |
| `dtpBirth` | DateTimePicker | Format=Short, MaxDate=오늘 |
| `lblAge` | Label | 생년월일 변경 시 자동 갱신 |
| `rdoGenderNone` | RadioButton | Checked=True |
| `lnkTerms` | LinkLabel | 클릭 시 약관 내용 MessageBox |
| `btnSubmit` | Button | Text="가입하기", 약관 미동의 시 Enabled=False |
| `btnCancel` | Button | Text="취소", **CausesValidation=False** |
| `errorProvider1` | ErrorProvider | BlinkStyle=NeverBlink |

## MVP 구조 (필수)

공통 규칙은 [README의 MVP 구조](../README.md#mvp-구조-모든-과제-필수)를 따른다. 이 과제의 핵심은 **검증 규칙(무엇이 오류인가)은 Model/Presenter에, 오류 표시 방법(ErrorProvider 아이콘)은 View에** 두는 것이다.

```
02_SignupForm/
  Program.vb
  Models/      SignupInput.vb (입력값 DTO), SignupField.vb (Enum), SignupValidator.vb,
               PasswordStrength.vb, AgeCalculator.vb, IUserIdChecker.vb, InMemoryUserIdChecker.vb
  Views/       ISignupView.vb, SignupForm.vb
  Presenters/  SignupPresenter.vb
02_SignupForm.Tests/
```

| 클래스 | 책임 |
|---|---|
| `SignupValidator` (Model) | 필드별 검증 함수 `Validate(field, input, idChecked) As String`(오류 없으면 `Nothing`), 전체 검증 `ValidateAll(input, idChecked) As IReadOnlyList(Of (Field As SignupField, Message As String))`. V-01~V-12 규칙이 **전부 여기에** 있다 |
| `PasswordStrength` (Model) | 비밀번호 → 점수(0~5)와 등급 문자열 (F-04) |
| `AgeCalculator` (Model) | 생년월일, 오늘 → 만 나이 (F-06, V-11). **오늘 날짜를 인자로 받아** 테스트 가능하게 |
| `IUserIdChecker` (Model) | `IsTaken(id) As Boolean`. 지금은 고정 목록 구현, 확장 과제에서 파일/비동기 구현으로 교체 |
| `SignupPresenter` | 필드 변경/이탈 시 해당 필드 검증 → `SetFieldError`, 중복 확인 상태 관리(F-03), 가입 버튼 활성화(F-07), 가입 처리(F-08), 취소 확인(F-10) |
| `SignupForm` (View) | 컨트롤 값 ↔ `SignupInput`, `SignupField` ↔ 컨트롤 매핑, `ErrorProvider` 표시, 휴대폰 칸 자동 포커스 이동(F-09 — 순수 UI 동작이므로 View에 둬도 됨) |

```vb
Public Enum SignupField
    UserId : Password : PasswordConfirm : Name : Email : Phone : BirthDate : Interests : Terms
End Enum

Public Interface ISignupView
    ReadOnly Property Input As SignupInput                  ' 현재 입력값 전체 (매번 컨트롤에서 읽어 생성)
    Sub SetFieldError(field As SignupField, message As String)   ' "" 또는 Nothing이면 지움 (V-13)
    Sub FocusField(field As SignupField)
    Sub SetIdCheckResult(message As String, isAvailable As Boolean)
    Sub SetPasswordStrength(score As Integer, label As String)
    Property PasswordVisible As Boolean
    Property AgeText As String
    Property SubmitEnabled As Boolean
    Sub UncheckInterest(index As Integer)
    Sub ResetForm()
    Sub ShowInfo(message As String)
    Sub ShowWarning(message As String)
    Function Confirm(message As String) As Boolean
    Sub CloseView()

    Event FieldChanged As EventHandler(Of FieldEventArgs)   ' TextChanged / ValueChanged / CheckedChanged
    Event FieldLeft As EventHandler(Of FieldEventArgs)      ' Validating
    Event CheckIdRequested As EventHandler
    Event ShowPasswordToggled As EventHandler
    Event InterestToggled As EventHandler(Of IndexEventArgs)
    Event SubmitRequested As EventHandler
    Event CancelRequested As EventHandler
    Event TermsLinkClicked As EventHandler
End Interface
```

### 구조 점검 항목

| ID | 점검 |
|---|---|
| A-01 | `SignupForm.vb`에 `Regex`, 날짜 계산, 오류 문구 문자열이 하나도 없다. |
| A-02 | 오류 메시지 문구는 `SignupValidator`에만 있다 (같은 문구가 두 곳에 있으면 실패). |
| A-03 | `SignupValidator`, `PasswordStrength`, `AgeCalculator`는 View·Presenter 없이 단독으로 테스트할 수 있다. |
| A-04 | Presenter는 `ErrorProvider`의 존재를 모른다. View를 "오류를 메시지 박스로 띄우는 버전"으로 바꿔도 Presenter 코드는 그대로다. |

## 기능 요구사항

| ID | 요구사항 |
|---|---|
| F-01 | `*` 표시된 항목은 필수 입력이다. |
| F-02 | `중복 확인`을 누르면 미리 정해둔 목록(`admin`, `root`, `test`, `user01`)에 있으면 "이미 사용 중인 아이디", 없으면 "사용 가능한 아이디"를 표시한다. |
| F-03 | 중복 확인 후 아이디를 **수정하면** 중복 확인 상태가 초기화된다. (다시 확인해야 함) |
| F-04 | 비밀번호를 입력할 때마다 강도를 0~5점으로 계산해 ProgressBar와 텍스트(`매우 약함/약함/보통/강함/매우 강함`)로 표시한다. 점수: 길이≥8, 길이≥12, 대문자 포함, 숫자 포함, 특수문자 포함 각 1점. |
| F-05 | `비밀번호 표시`를 체크하면 두 비밀번호 칸의 내용이 보인다. |
| F-06 | 생년월일을 바꾸면 `만 N세`가 즉시 갱신된다. (생일이 안 지났으면 1살 적게) |
| F-07 | 필수 약관에 동의해야 `가입하기` 버튼이 활성화된다. |
| F-08 | `가입하기`를 누르면 모든 항목을 검증하고, 통과하면 입력 내용 요약을 MessageBox로 보여준 뒤 폼을 초기화한다. (비밀번호는 `********`로 표시) |
| F-09 | 휴대폰 두 번째 칸에 4자리를 입력하면 자동으로 세 번째 칸으로 포커스가 이동한다. |
| F-10 | 입력 중인 내용이 하나라도 있는 상태에서 `취소`를 누르면 "작성 중인 내용이 사라집니다. 닫을까요?" 확인 후 닫는다. |

## 예외/검증 요구사항

검증 실패는 **`ErrorProvider`로 해당 컨트롤 옆에 표시**하는 것이 원칙이다. 가입하기를 눌렀을 때 실패 항목이 있으면 "입력 내용을 확인하세요. (N개 항목 오류)" 메시지 후 **첫 번째 오류 컨트롤에 포커스**한다.

| ID | 대상 | 규칙 | 오류 메시지 |
|---|---|---|---|
| V-01 | 아이디 | 필수 | 아이디를 입력하세요. |
| V-02 | 아이디 | `^[a-z0-9]{4,16}$`, 숫자로 시작 불가 | 영문 소문자로 시작하는 4~16자의 영문 소문자/숫자만 가능합니다. |
| V-03 | 아이디 | 중복 확인 완료 상태여야 함 | 아이디 중복 확인을 해주세요. |
| V-04 | 비밀번호 | 8~20자, 영문+숫자+특수문자 각 1개 이상 | 비밀번호는 8~20자이며 영문, 숫자, 특수문자를 모두 포함해야 합니다. |
| V-05 | 비밀번호 | 아이디를 포함하면 안 됨 (대소문자 무시) | 비밀번호에 아이디를 포함할 수 없습니다. |
| V-06 | 비밀번호 | 같은 문자 3번 연속 불가 (`aaa`, `111`) | 같은 문자를 3번 이상 연속 사용할 수 없습니다. |
| V-07 | 비밀번호 확인 | 비밀번호와 일치 | 비밀번호가 일치하지 않습니다. |
| V-08 | 이름 | 필수, 앞뒤 공백 제거 후 2~20자, 한글/영문/공백만 | 이름은 2~20자의 한글 또는 영문이어야 합니다. |
| V-09 | 이메일 | 필수, 이메일 형식 | 올바른 이메일 형식이 아닙니다. |
| V-10 | 휴대폰 | 선택 항목. 단, 두 칸 중 하나라도 입력했다면 둘 다 숫자 3~4자리 / 4자리 | 휴대폰 번호를 정확히 입력하세요. |
| V-11 | 생년월일 | 만 14세 이상, 120세 이하 | 만 14세 이상만 가입할 수 있습니다. / 생년월일을 확인하세요. |
| V-12 | 관심 분야 | 최대 3개까지 선택 | 관심 분야는 최대 3개까지 선택할 수 있습니다. (4번째 체크 시 즉시 체크 해제 + 메시지) |
| V-13 | 공통 | 오류가 수정되면 해당 `ErrorProvider` 표시가 즉시 사라져야 함 | — |
| V-14 | 공통 | `취소` / `중복 확인` 클릭 시에는 검증이 실행되지 않아야 함 | — (`CausesValidation=False`) |

> **주의**: `Validating`에서 `e.Cancel = True`를 하면 포커스가 그 컨트롤에 갇힙니다. 이 과제에서는 **포커스를 가두지 않는 방식**(오류만 표시)으로 구현하세요. 두 방식의 UX 차이를 직접 비교해 보는 것도 좋습니다.

## 테스트 시나리오

- [ ] 아무것도 입력하지 않고 약관만 체크 → 가입하기 → 필수 항목 모두 빨간 아이콘, 첫 항목(아이디)에 포커스
- [ ] 아이디 `1abc` → V-02, `ab` → V-02, `Abcd` 입력 시 자동으로 `abcd`로 변환
- [ ] 아이디 `admin` 중복 확인 → 사용 중 / `hello` → 사용 가능 → `hello2`로 수정 → V-03
- [ ] 비밀번호 `abc12345` → V-04 (특수문자 없음), `hello1!hello` (아이디 hello) → V-05, `aaa123!@` → V-06
- [ ] 비밀번호 입력 중 강도 표시가 실시간으로 변함
- [ ] 비밀번호 확인 불일치 → V-07, 일치하게 고치면 아이콘 사라짐
- [ ] 이름 `  홍길동  ` → 통과(공백 제거), `홍` → V-08, `홍길동1` → V-08
- [ ] 이메일 `a@b` / `a.b.com` / `@b.com` → V-09, `user@example.com` → 통과
- [ ] 휴대폰 2번째 칸만 입력 → V-10, 모두 비움 → 통과
- [ ] 생년월일을 10년 전으로 → V-11, 만 나이 계산이 생일 기준으로 정확한지 확인
- [ ] 관심 분야 4번째 체크 → 체크 해제되고 메시지
- [ ] 약관 체크 해제 → 가입하기 비활성
- [ ] 이름만 입력 후 취소 → 확인 메시지 / 아무것도 안 쓰고 취소 → 바로 닫힘
- [ ] 모든 항목 정상 → 요약 메시지에 비밀번호가 가려져 있음 → 폼 초기화됨

### 단위 테스트 (권장)

- [ ] `SignupValidator`: V-02, V-04, V-05, V-06, V-09 각각 통과/실패 케이스 1개 이상
- [ ] `AgeCalculator`: 생일 전날/당일/다음날 기준 만 나이 (오늘 = 2026-11-30 고정)
- [ ] `SignupPresenter` + Fake View: 중복 확인 성공 후 `FieldChanged(UserId)` 발생 → 다시 가입하면 V-03 오류
- [ ] `SignupPresenter` + Fake View: 아무 입력 없이 `CancelRequested` → `Confirm` 호출 없이 `CloseView` 호출됨

## 힌트

```vb
' ── Model (SignupValidator.vb): 입력값 → 오류 메시지(없으면 Nothing). UI를 전혀 모른다
Public Function ValidateUserId(input As SignupInput, idChecked As Boolean) As String
    Dim id = input.UserId.Trim()
    If id = "" Then Return "아이디를 입력하세요."
    If Not Regex.IsMatch(id, "^[a-z][a-z0-9]{3,15}$") Then Return "..."
    If Not idChecked Then Return "아이디 중복 확인을 해주세요."
    Return Nothing
End Function

' ── View (SignupForm.vb): 이탈 사실만 알리고, 오류 표시만 한다
Private Sub txtUserId_Validating(sender As Object, e As CancelEventArgs) Handles txtUserId.Validating
    RaiseEvent FieldLeft(Me, New FieldEventArgs(SignupField.UserId))
End Sub

Public Sub SetFieldError(field As SignupField, message As String) Implements ISignupView.SetFieldError
    errorProvider1.SetError(ControlOf(field), If(message, ""))   ' ControlOf: Select Case로 필드→컨트롤 매핑
End Sub

' ── Presenter (SignupPresenter.vb)
Private Sub OnFieldLeft(sender As Object, e As FieldEventArgs)
    _view.SetFieldError(e.Field, _validator.Validate(e.Field, _view.Input, _idChecked))
End Sub
```

- 만 나이: `age = today.Year - birth.Year`, `If birth.Date > today.AddYears(-age) Then age -= 1`
- 이메일 정규식 예: `^[^@\s]+@[^@\s]+\.[^@\s]+$` (완벽한 정규식은 없다 — 적당한 수준에서 타협)
- 가입 시 검증: 모든 검증 함수를 순서대로 돌며 `ErrorProvider` 설정, 첫 실패 컨트롤 기억

## 확장 과제

1. 검증 규칙을 `Dictionary(Of SignupField, Func(Of SignupInput, String))`로 등록해 루프 하나로 처리
2. `IUserIdChecker`를 `Function IsTakenAsync(id) As Task(Of Boolean)`로 바꾸고 `Await Task.Delay(800)`로 "서버 호출 흉내" — 확인 중엔 버튼 비활성, 텍스트 "확인 중..." (Presenter만 바뀌고 View는 거의 그대로인지 확인)
3. 가입 정보를 `users.json`에 저장하고, 중복 확인을 그 파일 기준으로 수행 (비밀번호는 SHA-256 해시로 저장)
