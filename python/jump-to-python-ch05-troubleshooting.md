# 🐍 점프 투 파이썬 5장 트러블슈팅 (오답 노트)

> 5장(클래스, 모듈, 패키지, 예외 처리, 내장 함수, 표준 라이브러리) 연습문제를 풀면서 만난 에러와 실수를 **[① 에러 코드/메시지 → ② 원인 분석 → ③ 수정 코드 → ④ 한 줄 요약]** 순서로 정리한 복습용 노트입니다.

## 📌 목차

| # | 연습문제 | 주제 | 에러 종류 |
|---|----------|------|-----------|
| 1 | Q2 | [`add` 메서드 오버라이딩으로 최댓값 제한하기](#사례-1-add-메서드-오버라이딩으로-최댓값-제한하기-q2) | `NameError` |

---

## 사례 1: `add` 메서드 오버라이딩으로 최댓값 제한하기 (Q2)

> **문제:** 아래 `Calculator` 클래스를 상속해서, 값이 **100 이상 되지 않도록** 제한하는 `MaxLimitCalculator` 클래스 만들기 (`add` 메서드를 오버라이딩할 것)
>
> ```python
> class Calculator:
>     def __init__(self):
>         self.value = 0
>
>     def add(self, val):
>         self.value += val
>
> cal = MaxLimitCalculator()
> cal.add(50)        # 50 더하기
> cal.add(60)        # 60 더하기
> print(cal.value)   # 100 출력 (110이 아니라 100에서 멈춰야 함)
> ```

### 📖 먼저, 상속과 오버라이딩이란?

- **상속**: `class 자식(부모):` 처럼 쓰면, 자식 클래스가 부모 클래스의 기능(`__init__`, `add` 등)을 **그대로 물려받습니다.**
- **오버라이딩(overriding)**: 물려받은 메서드를 자식 클래스에서 **같은 이름으로 다시 만들어 덮어쓰는 것**입니다. 그러면 자식 객체에서는 부모의 것 대신 **새로 만든 메서드가 실행**됩니다.

```
Calculator (부모)                 MaxLimitCalculator (자식)
├─ __init__  ───── 그대로 물려받음 ──▶ __init__   (value = 0)
└─ add       ───── 덮어씀 ✏️ ───────▶ add        (더한 뒤 100 넘으면 100으로)
```

👉 그래서 "오버라이딩하라" = **자식 클래스 안에 `def add(self, val):`를 다시 만들어라**라는 뜻입니다.

### ① 에러 발생 코드 및 메시지

```python
class MaxLimitCalculator(Calculator):
    if self.value >= 100:
        print("100 이상의 값은 가질 수 없습니다.")
```

```
NameError: name 'self' is not defined
```

### ② 원인 분석

1. **`self`는 메서드(`def`) 안에서만 쓸 수 있습니다.**
   - `self`는 "이 메서드를 호출한 **객체 자기 자신**"을 가리키는 이름으로, `def 메서드이름(self, ...)`처럼 **메서드의 첫 번째 매개변수**로 받아야 생깁니다.
   - 위 코드는 `if`문을 `def` 없이 **클래스 바로 아래**에 적었습니다. 이 위치의 코드는 객체가 만들어지기도 전, **클래스를 정의하는 순간 딱 한 번** 실행됩니다.
   - 그 순간에는 아직 객체도, `self`도 없으니 "`self`라는 이름이 정의되지 않았어요"라는 `NameError`가 납니다.

   ```
   class MaxLimitCalculator(Calculator):
       if self.value >= 100:      ← 클래스를 만드는 순간 바로 실행됨
            ▲                        아직 객체가 없어서 self가 없음 ❌

   class MaxLimitCalculator(Calculator):
       def add(self, val):        ← cal.add(50)을 부를 때 실행됨
           self.value += val         self = cal (호출한 객체) ✅
   ```

2. **오버라이딩을 하려면 `def add(self, val):`로 메서드를 다시 만들어야 합니다.**
   - 문제는 "`add`를 덮어써라"였는데, 위 코드에는 `def add`가 없어서 `cal.add(60)`을 하면 부모의 `add`가 그대로 실행됩니다. → 값 제한이 전혀 안 됨
   - 새 `add` 안에서는 부모가 하던 일(`self.value += val`)도 **다시 적어 줘야** 값이 더해집니다. 덮어쓴 순간 부모의 `add`는 실행되지 않기 때문입니다.

3. **`print()`로 경고만 하면 값은 그대로 110이 됩니다.**
   - `def add` 안에 넣어서 에러를 없애도, `print("100 이상의 값은 가질 수 없습니다.")`만 하면 메시지만 나오고 `cal.value`는 `110`이 됩니다.
   - 문제는 값을 **100에서 멈추게** 하는 것이므로, 넘으면 **`self.value = 100`**으로 값을 직접 바꿔야 합니다.

4. **`>=`가 아니라 `>`로 비교합니다.**
   - 기대 출력이 `100`이므로, 값이 정확히 100인 것은 괜찮고 **100을 넘을 때만** 100으로 맞춥니다. (`>= 100`이어도 100으로 바꾸니 결과는 같지만, "100을 넘으면"이라는 뜻이 더 정확히 드러나는 것은 `> 100`)

### ③ 수정된 코드 (정답)

```python
class Calculator:
    def __init__(self):
        self.value = 0

    def add(self, val):
        self.value += val


class MaxLimitCalculator(Calculator):
    def add(self, val):              # 부모의 add를 같은 이름으로 덮어쓰기 (오버라이딩)
        self.value += val            # 부모가 하던 "더하기"도 다시 적어 줌
        if self.value > 100:         # 100을 넘으면
            self.value = 100         # 100으로 고정


cal = MaxLimitCalculator()
cal.add(50)
cal.add(60)
print(cal.value)
```

```
100
```

**실행 흐름**

```
cal = MaxLimitCalculator()  → __init__ (부모에게 물려받음) → value = 0
cal.add(50)                 → 자식의 add 실행 → value = 50        (100 안 넘음)
cal.add(60)                 → 자식의 add 실행 → value = 110 → 100 (100 넘어서 고정)
print(cal.value)            → 100
```

> 📝 (참고) 부모 `Calculator`로 같은 계산을 하면 `110`이 나옵니다. 자식에서 오버라이딩한 `add`가 대신 실행되었기 때문에 `100`에서 멈춘 것입니다.

### ④ 한 줄 핵심 요약

> 💡 **오버라이딩 = 자식 클래스에 같은 이름의 `def add(self, val):`를 다시 만들기! `self`는 `def` 안에서만 쓸 수 있고, 제한은 `print`가 아니라 `self.value = 100`으로 값을 바꿔야 한다.**

---

## ✅ 한눈에 보는 요약

| # | 실수 | 올바른 방법 |
|---|------|-------------|
| 1 | 클래스 바로 아래에 `if self.value >= 100:` + `print(...)` | `def add(self, val):` 안에서 더한 뒤 `if self.value > 100: self.value = 100` |
