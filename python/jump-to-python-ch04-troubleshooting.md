# 🐍 점프 투 파이썬 4장 트러블슈팅 (오답 노트)

> 4장(함수, 입출력) 연습문제를 풀면서 만난 에러와 실수를 **[① 에러 코드/메시지 → ② 원인 분석 → ③ 수정 코드 → ④ 한 줄 요약]** 순서로 정리한 복습용 노트입니다.

## 📌 목차

| # | 연습문제 | 주제 | 에러 종류 |
|---|----------|------|-----------|
| 1 | Q1 | [홀수 짝수 판별 함수를 람다와 조건부 표현식으로 줄이기](#사례-1-홀수-짝수-판별-함수를-람다와-조건부-표현식으로-줄이기-q1) | `SyntaxError` |
| 2 | Q2 | [입력 개수에 상관없는 함수는 `*args`로 만든다](#사례-2-입력-개수가-정해지지-않은-함수는-args-q2) | `TypeError` |

---

## 사례 1: 홀수 짝수 판별 함수를 람다와 조건부 표현식으로 줄이기 (Q1)

> **문제:** 주어진 자연수가 홀수인지 짝수인지 판별해 주는 함수 `is_odd`를 작성하기 (홀수면 `True`, 짝수면 `False`)

### 📖 먼저, 세 가지 표현법 알아보기

같은 함수를 **세 가지 방법**으로 쓸 수 있습니다. 아래로 갈수록 짧아집니다.

**방법 1. 일반적인 함수 (`def` + `if`/`else`)**

```python
def is_odd(number):
    if number % 2 == 1:   # 2로 나눈 나머지가 1이면 홀수 (3장 사례 1 참고)
        return True
    else:
        return False
```

**방법 2. 조건부 표현식으로 `if`/`else`를 한 줄로**

```python
def is_odd(number):
    return True if number % 2 == 1 else False
```

- **조건부 표현식**: `참일 때 값 if 조건 else 거짓일 때 값`
- "조건이 맞으면 앞의 값, 아니면 `else` 뒤의 값"을 한 줄로 고르는 표현입니다.

**방법 3. 람다(`lambda`)로 함수 자체를 한 줄로**

```python
is_odd = lambda x: True if x % 2 == 1 else False
```

- **람다**: `lambda 매개변수: 돌려줄 값`
- `def`처럼 함수를 만들지만, 이름 없이 **한 줄짜리 간단한 함수**를 만들 때 씁니다.
- `return`을 쓰지 않아도 콜론(`:`) 뒤의 값이 자동으로 돌려집니다.

**`def` ↔ `lambda` 대응 관계**

```
def is_odd(x):              is_odd = lambda x: ...
    return ...         ──▶            ▲       ▲
                                   매개변수  돌려줄 값 (return 생략)
```

### ① 에러 발생 코드 및 메시지

```python
is_odd = lambda x: True if x % 2 == 1
print(is_odd(3))
```

```
SyntaxError: expected 'else' after 'if' expression
```

### ② 원인 분석

1. **조건부 표현식은 `else`가 꼭 있어야 합니다.**
   - 조건부 표현식은 "둘 중 하나의 값을 고르는" 표현이라, 조건이 거짓일 때 돌려줄 값(`else ...`)이 없으면 문장이 완성되지 않습니다.
   - 그래서 "`if` 뒤에 `else`가 와야 해요"라는 `SyntaxError`가 납니다.
2. **일반 `if`문과 헷갈리기 쉽습니다.**

   | 구분 | 모양 | `else` |
   |------|------|--------|
   | `if`문 (여러 줄) | `if 조건:` ↵ `실행할 코드` | 생략 가능 |
   | 조건부 표현식 (한 줄) | `값1 if 조건 else 값2` | **반드시 필요** |

3. **람다 안에는 `return`이나 여러 줄짜리 `if`문을 쓸 수 없습니다.**
   - 람다는 콜론 뒤에 "값 하나"만 올 수 있어서, `if`/`else`가 필요하면 한 줄짜리 조건부 표현식을 씁니다.

### ③ 수정된 코드 (정답)

```python
is_odd = lambda x: True if x % 2 == 1 else False

print(is_odd(3))
print(is_odd(4))
```

```
True
False
```

> 📝 (참고) `x % 2 == 1` 자체가 이미 `True`/`False`를 돌려주는 비교식이라서, 더 짧게 `is_odd = lambda x: x % 2 == 1`로 써도 결과가 같습니다.

### ④ 한 줄 핵심 요약

> 💡 **`def` 함수는 `lambda 매개변수: 값`으로, `if`/`else`는 `값1 if 조건 else 값2`로 한 줄에! 단, 조건부 표현식에 `else`는 필수.**

---

## 사례 2: 입력 개수가 정해지지 않은 함수는 `*args` (Q2)

> **문제:** 입력으로 들어오는 모든 수의 평균값을 계산해 주는 함수 작성하기 (단, 입력으로 들어오는 수의 개수는 정해져 있지 않다)

### ① 에러 발생 코드 및 메시지

```python
def avg_numbers(args):
    result = 0
    for i in args:
        result += i
    return result / len(args)

print(avg_numbers(1, 2))
```

```
TypeError: avg_numbers() takes 1 positional argument but 2 were given
```

### ② 원인 분석

1. **매개변수 하나에는 값 하나만 들어갑니다.**
   - `def avg_numbers(args)`는 "값을 딱 1개 받는 함수"입니다.
   - 그런데 `avg_numbers(1, 2)`로 2개를 넣었으니 "1개만 받는데 2개가 들어왔어요"라는 `TypeError`가 납니다.
2. **매개변수 앞에 별표 `*`를 붙이면 개수에 상관없이 받을 수 있습니다.**
   - `*args`는 "들어오는 값을 몇 개든 전부 모아서 **튜플**로 묶어 달라"는 뜻입니다.

   ```
   avg_numbers(1, 2)          ──▶  args = (1, 2)
   avg_numbers(1, 2, 3, 4, 5) ──▶  args = (1, 2, 3, 4, 5)
   ```

3. **`args`는 튜플이라 `for`로 하나씩 꺼내고 `len()`으로 개수를 셀 수 있습니다.** (3장 사례 2, 3 참고)
   - 이름은 꼭 `args`가 아니어도 되지만(`*numbers` 등), 관례적으로 `args`(arguments, 인수들)를 많이 씁니다.

### ③ 수정된 코드 (정답)

```python
def avg_numbers(*args):    # 입력 개수에 상관없이 튜플로 모아 받음
    result = 0
    for i in args:
        result += i
    return result / len(args)

print(avg_numbers(1, 2))
print(avg_numbers(1, 2, 3, 4, 5))
```

```
1.5
3.0
```

> 📝 (참고) 이미 리스트에 담긴 숫자를 넘길 때는 호출할 때 `*`를 붙여 풀어 줍니다. 예: `avg_numbers(*[10, 20, 30])` → `20.0`

### ④ 한 줄 핵심 요약

> 💡 **입력 개수가 정해지지 않았으면 `def 함수(*args)`! 들어온 값은 전부 튜플로 모인다.**

---

## ✅ 한눈에 보는 요약

| # | 실수 | 올바른 방법 |
|---|------|-------------|
| 1 | `lambda x: True if x % 2 == 1` | `lambda x: True if x % 2 == 1 else False` |
| 2 | `def avg_numbers(args):` 에 값 여러 개 전달 | `def avg_numbers(*args):` |
