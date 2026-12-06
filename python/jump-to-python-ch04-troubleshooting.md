# 🐍 점프 투 파이썬 4장 트러블슈팅 (오답 노트)

> 4장(함수, 입출력) 연습문제를 풀면서 만난 에러와 실수를 **[① 에러 코드/메시지 → ② 원인 분석 → ③ 수정 코드 → ④ 한 줄 요약]** 순서로 정리한 복습용 노트입니다.

## 📌 목차

| # | 연습문제 | 주제 | 에러 종류 |
|---|----------|------|-----------|
| 1 | Q1 | [홀수 짝수 판별 함수를 람다와 조건부 표현식으로 줄이기](#사례-1-홀수-짝수-판별-함수를-람다와-조건부-표현식으로-줄이기-q1) | `SyntaxError` |
| 2 | Q2 | [입력 개수에 상관없는 함수는 `*args`로 만든다](#사례-2-입력-개수가-정해지지-않은-함수는-args-q2) | `TypeError` |
| 3 | Q3 | [`input()` 결과는 문자열이라 `int(input())`으로 바꾼다](#사례-3-input-결과를-숫자로-바꾸기는-intinput-q3) | 결과 착각 (`36`) + `AttributeError` |
| 4 | Q4 | [`"".join([...])` 하나하나 쪼개 보기](#사례-4-joinyou-need-python-쪼개서-이해하기-q4) | `AttributeError` |
| 5 | Q5 | [파일은 쓰고 나서 `close()`로 닫는다](#사례-5-파일은-쓰고-나서-close로-닫기-q5) | 에러 없음 (빈 내용 출력) |
| 6 | Q6 | [줄 바꿈은 `/n`이 아니라 `\n`](#사례-6-줄-바꿈은-n이-아니라-n-q6) | 에러 없음 (`/n`이 글자로 저장됨) |
| 7 | Q7 | [파일 내용을 읽어 `replace()`로 바꾸기](#사례-7-파일-내용을-읽어-replace로-바꾸기-q7) | `AttributeError` + `NameError` |
| 8 | Q8 | [`sys.argv`로 실행할 때 값 넘겨받기 (VS Code 에디터 vs 터미널)](#사례-8-sysargv로-실행할-때-값-넘겨받기-q8) | `SyntaxError` + `ValueError` + `TypeError` (2종) |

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

## 사례 3: `input()` 결과를 숫자로 바꾸기는 `int(input())` (Q3)

> **문제:** 두 숫자를 입력받아 더한 값을 출력하는 아래 프로그램에서 `3`과 `6`을 입력했더니 `9`가 아닌 `36`이 나왔다. 올바르게 고치기
>
> ```python
> input1 = input("첫번째 숫자를 입력하세요: ")
> input2 = input("두번째 숫자를 입력하세요: ")
> total = input1 + input2
> print("두 수의 합은 %s 입니다" % total)
> ```

### ① 코드 및 예상과 다른 결과 / 에러 메시지

**[실수 1] `input()`을 그대로 더함 → 에러는 없지만 결과가 이상함**

```
첫번째 숫자를 입력하세요: 3
두번째 숫자를 입력하세요: 6
두 수의 합은 36 입니다
```

- ❌ 예상한 결과: `9`
- ✅ 실제 결과: `36`

**[실수 2] 숫자로 바꾸려고 `int.input()`을 씀 → 에러**

```python
input1 = int.input("첫번째 숫자를 입력하세요: ")
```

```
AttributeError: type object 'int' has no attribute 'input'
```

### ② 원인 분석

1. **`input()`은 무엇을 입력하든 항상 문자열(`str`)로 돌려줍니다.**
   - 키보드로 `3`을 입력해도 파이썬은 숫자 `3`이 아니라 글자 `"3"`으로 받습니다.
   - 문자열끼리 `+`를 하면 덧셈이 아니라 **이어 붙이기**가 됩니다.

   ```
   "3" + "6"  ──▶  "36"   (문자열 이어 붙이기)
    3  +  6   ──▶   9     (숫자 덧셈)
   ```

2. **그래서 `int()`로 문자열을 정수로 바꿔야 합니다.**
   - `int("3")` → `3` 처럼, `int()`는 괄호 안의 값을 정수로 바꿔 주는 함수입니다.

3. **그런데 왜 `int.input()`은 에러가 날까?**
   - **점(`.`)은 "앞에 있는 것이 가진 기능을 꺼내 쓴다"는 뜻입니다.**
     - `"abc".upper()`는 "문자열이 가진 `upper` 기능을 써라", `a.sort()`는 "리스트 `a`가 가진 `sort` 기능을 써라"라는 뜻입니다.
   - 따라서 `int.input()`은 **"`int`가 가진 `input`이라는 기능을 꺼내라"**라는 뜻이 됩니다.
   - 하지만 `input()`은 `int`에 속한 기능이 아니라, `print()`·`len()`처럼 **혼자 쓰는 내장 함수**입니다. `int` 안에는 `input`이 없으니 "`int`에는 `input`이라는 속성이 없어요"라는 `AttributeError`가 납니다. (3장 사례 3의 `A.len()`과 같은 실수)

4. **`int(input())`은 안쪽 괄호부터 차례로 실행됩니다.**

   ```
   int( input("숫자: ") )
          ① 먼저 실행 → 사용자가 3 입력 → "3" (문자열)
   ② 그 결과를 int()에 넣음 → int("3") → 3 (정수)
   ```

   - 즉 "입력을 받고(`input`) → 그 결과를 정수로 바꾼다(`int`)"는 두 단계를 **함수 안에 함수를 넣어서** 한 줄로 쓴 것입니다.

### ③ 수정된 코드 (정답)

```python
input1 = int(input("첫번째 숫자를 입력하세요: "))
input2 = int(input("두번째 숫자를 입력하세요: "))
total = input1 + input2
print("두 수의 합은 %s 입니다" % total)
```

```
첫번째 숫자를 입력하세요: 3
두번째 숫자를 입력하세요: 6
두 수의 합은 9 입니다
```

> 📝 (참고) `int()`는 정수 모양의 문자열만 바꿀 수 있습니다. `3.5`나 `abc`를 입력하면 `ValueError: invalid literal for int() with base 10`이 납니다. 소수까지 받으려면 `float(input())`을 씁니다.

### ④ 한 줄 핵심 요약

> 💡 **`input()`은 항상 문자열! 숫자로 쓰려면 `int(input())`처럼 안에 넣어 감싼다. `int.input()`은 "int 안의 input"이라는 뜻이라 에러.**

---

## 사례 4: `"".join(["you", "need", "python"])` 쪼개서 이해하기 (Q4)

> **문제:** 다음 중 출력 결과가 다른 것 한 개를 고르기
>
> ```python
> print("you" "need" "python")                  # ①
> print("you" + "need" + "python")              # ②
> print("you", "need", "python")                # ③
> print("".join(["you", "need", "python"]))     # ④
> ```

### 📖 먼저, `print("".join(["you", "need", "python"]))` 하나씩 쪼개 보기

안쪽부터 바깥쪽으로 한 조각씩 살펴봅니다.

```
print(  ""  .  join(  ["you", "need", "python"]  )  )
  ④     ①   ②   ②          ③
```

| 조각 | 무엇인가 | 설명 |
|------|----------|------|
| ① `""` | 빈 문자열 | 따옴표 안에 아무것도 없는 문자열. 여기서는 **단어 사이에 끼워 넣을 "풀"** 역할 |
| ② `.join(...)` | 문자열의 기능(메서드) | "괄호 안의 묶음을 **앞의 문자열로 이어 붙여라**"라는 뜻 |
| ③ `["you", "need", "python"]` | 리스트 | 이어 붙일 단어 3개가 들어 있는 묶음 |
| ④ `print(...)` | 출력 함수 | 완성된 문자열을 화면에 출력 |

**실행 순서**

```
1) ["you", "need", "python"]          → 단어 3개짜리 리스트 준비
2) "".join(리스트)                     → 단어 사이에 "" (아무것도 없음)을 끼워 연결
      "you" + "" + "need" + "" + "python"
3) 결과 문자열                          → "youneedpython"
4) print("youneedpython")             → youneedpython 출력
```

**사이에 끼우는 문자열을 바꾸면?**

| 코드 | 결과 |
|------|------|
| `"".join(["you", "need", "python"])` | `youneedpython` |
| `" ".join(["you", "need", "python"])` | `you need python` |
| `"-".join(["you", "need", "python"])` | `you-need-python` |

👉 **`"끼울 문자".join(리스트)`** = "리스트의 문자열들 사이사이에 끼울 문자를 넣어 하나로 합친다"

**보기 ①~④ 비교 (정답: ③)**

| 보기 | 동작 | 결과 |
|------|------|------|
| ① `"you" "need" "python"` | 문자열을 나란히 쓰면 자동으로 이어 붙음 | `youneedpython` |
| ② `"you" + "need" + "python"` | `+`로 문자열 이어 붙이기 | `youneedpython` |
| ③ `"you", "need", "python"` | `print()`에 쉼표로 여러 값을 넘기면 **사이에 띄어쓰기**를 넣어 출력 | `you need python` ✅ |
| ④ `"".join([...])` | 빈 문자열로 이어 붙이기 | `youneedpython` |

### ① 에러 발생 코드 및 메시지

```python
print(["you", "need", "python"].join(""))
```

```
AttributeError: 'list' object has no attribute 'join'
```

### ② 원인 분석

1. **`join`은 리스트가 아니라 문자열이 가진 기능입니다.**
   - 점(`.`) 앞에 오는 것이 기능의 주인입니다. (4장 사례 3 참고)
   - 리스트에는 `join`이 없으니 "리스트에는 `join` 속성이 없어요"라는 `AttributeError`가 납니다.
2. **주인공은 "끼워 넣을 문자열"입니다.**
   - 영어 문장처럼 "리스트를 합쳐라"로 생각하면 리스트를 앞에 쓰기 쉽지만, 파이썬에서는 **"이 문자열(`""`)로 리스트를 이어라"**라고 써야 합니다.
3. **(참고) 리스트 안에는 문자열만 있어야 합니다.**
   - `"".join([1, 2, 3])`처럼 숫자가 들어 있으면 `TypeError: sequence item 0: expected str instance, int found`가 납니다.

### ③ 수정된 코드 (정답)

```python
print("".join(["you", "need", "python"]))
```

```
youneedpython
```

### ④ 한 줄 핵심 요약

> 💡 **`"끼울문자".join(리스트)`: 문자열이 주인공! 리스트 안의 문자열을 끼울 문자로 이어 붙여 하나의 문자열로 만든다.**

---

## 사례 5: 파일은 쓰고 나서 `close()`로 닫기 (Q5)

> **문제:** `test.txt` 파일에 `Life is too short` 문자열을 저장한 뒤, 다시 그 파일을 읽어서 출력하는 아래 프로그램을 예상한 값이 나오도록 수정하기

### ① 코드 및 예상과 다른 결과

```python
f1 = open("test.txt", 'w')
f1.write("Life is too short")

f2 = open("test.txt", 'r')
print(f2.read())
```

- ❌ 예상한 결과: `Life is too short`
- ✅ 실제 결과: **아무것도 출력되지 않음** (빈 줄)

> ⚠️ 빨간 에러 메시지가 뜨지는 않지만, 저장한 내용이 읽히지 않는 **논리 오류**입니다. 에러가 안 나서 오히려 원인을 찾기 더 어렵습니다.

### ② 원인 분석

1. **`write()`는 파일에 바로 쓰지 않고, 일단 "임시 보관함(버퍼)"에 모아 둡니다.**
   - 컴퓨터는 디스크(파일)에 쓰는 작업이 느리기 때문에, 내용을 메모리 속 임시 보관함에 모았다가 **한꺼번에** 파일에 씁니다.
   - 그래서 `f1.write(...)` 직후에는 글자가 아직 보관함에만 있고, 실제 `test.txt` 파일은 **비어 있는 상태**입니다.

   ```
   f1.write("Life is too short")
        │
        ▼
   [ 임시 보관함(버퍼) ]  "Life is too short"   ← 아직 여기에만 있음
        │
        ✕  (close()를 안 해서 파일로 넘어가지 않음)
        ▼
   [ test.txt 파일 ]      ""  (비어 있음)
        │
        ▼
   f2.read()  ──▶  ""  (빈 내용을 읽음)
   ```

2. **`close()`를 해야 보관함의 내용이 파일에 저장됩니다.**
   - `close()`는 "이제 다 썼다"는 신호라서, 보관함에 남은 내용을 **파일에 모두 옮겨 적고** 파일을 닫습니다.
   - 따라서 `f2`로 읽기 전에 반드시 `f1.close()`를 해야 저장된 내용을 읽을 수 있습니다.
3. **(참고) `'w'` 모드는 파일을 열자마자 기존 내용을 지웁니다.**
   - `open("test.txt", 'w')`를 하는 순간 파일이 빈 파일로 새로 만들어지기 때문에, 저장이 안 된 상태에서 읽으면 빈 내용이 나옵니다.
4. **파일을 닫지 않으면 생기는 다른 문제들**
   - 프로그램이 갑자기 끝나면 보관함에 있던 내용이 **사라질 수 있습니다.**
   - 열어 둔 파일이 많아지면 컴퓨터 자원을 계속 차지하고, 다른 프로그램이 그 파일을 쓰지 못하는 경우도 있습니다.

### ③ 수정된 코드 (정답)

```python
f1 = open("test.txt", 'w')
f1.write("Life is too short")
f1.close()                     # 닫아야 버퍼 내용이 파일에 저장됨

f2 = open("test.txt", 'r')
print(f2.read())
f2.close()                     # 읽은 파일도 다 썼으면 닫아 주기
```

```
Life is too short
```

**더 좋은 방법: `with`문으로 자동으로 닫기**

```python
with open("test.txt", 'w') as f1:
    f1.write("Life is too short")
# with 블록이 끝나면 자동으로 f1.close()가 실행됨

with open("test.txt", 'r') as f2:
    print(f2.read())
```

```
Life is too short
```

- `with`문을 쓰면 블록(들여쓴 부분)을 벗어나는 순간 파이썬이 알아서 파일을 닫아 줍니다. `close()`를 깜빡할 일이 없습니다.

### ④ 한 줄 핵심 요약

> 💡 **`write()`한 내용은 `close()`해야 파일에 저장된다! 깜빡하지 않으려면 `with open(...) as f:`를 쓰자.**

---

## 사례 6: 줄 바꿈은 `/n`이 아니라 `\n` (Q6)

> **문제:** 사용자의 입력을 파일(`test.txt`)에 저장하는 프로그램 작성하기 (단, 프로그램을 다시 실행해도 기존 내용은 유지하고 새로 입력한 내용을 추가해야 한다)

### ① 코드 및 예상과 다른 결과

```python
user_input = input("저장할 내용을 입력하세요: ")
f = open('test.txt', 'a')
f.write(user_input)
f.write("/n")          # 줄을 바꾸려고 했지만...
f.close()
```

프로그램을 두 번 실행해서 `Life is too short`, `you need python`을 입력했을 때 `test.txt`의 내용:

- ❌ 예상한 결과:

  ```
  Life is too short
  you need python
  ```

- ✅ 실제 결과: 줄이 안 바뀌고 `/n`이 **글자 그대로** 저장됨

  ```
  Life is too short/nyou need python/n
  ```

### ② 원인 분석

1. **줄 바꿈은 슬래시(`/`)가 아니라 백슬래시(`\`)를 씁니다.**
   - 백슬래시 `\`는 "바로 뒤 글자를 **특별한 기능**으로 바꿔라"는 신호입니다. 이런 조합을 **이스케이프 코드**라고 합니다.
   - 슬래시 `/`는 그냥 평범한 글자라서, `"/n"`은 `/`와 `n` 두 글자일 뿐입니다.

   | 코드 | 글자 수 | 의미 |
   |------|---------|------|
   | `"/n"` | 2 | 그냥 `/`와 `n`이라는 두 글자 |
   | `"\n"` | 1 | 줄 바꿈 기능을 하는 **보이지 않는 문자 1개** |

   - 자주 쓰는 이스케이프 코드: `\n`(줄 바꿈), `\t`(탭), `\\`(백슬래시 글자 자체), `\'`·`\"`(따옴표 글자 자체)
   - 💡 키보드에서 `\`는 보통 `Enter` 키 위에 있고, 한글 키보드에서는 `₩`(원화 기호)로 보이기도 합니다. 둘은 같은 키입니다.

2. **`'a'` 모드로 열어야 기존 내용이 유지됩니다.**
   - `'w'`(쓰기)는 열 때마다 기존 내용을 **지우고** 새로 쓰고, `'a'`(추가, append)는 기존 내용 **맨 뒤에 이어서** 씁니다. (4장 사례 5 참고)
   - 그래서 이어서 쓸 때마다 `\n`으로 줄을 바꿔 줘야 다음 내용이 새 줄에서 시작합니다.

3. **`'\n'`과 `"\n"`은 차이가 있을까? → 완전히 같습니다!**
   - 파이썬에서는 **작은따옴표 `' '`와 큰따옴표 `" "` 모두 똑같은 문자열**을 만듭니다. `'\n' == "\n"`을 실행하면 `True`가 나옵니다.
   - 책이나 예시 코드에서 `'\n'`으로 쓰는 것은 **취향(스타일) 차이**일 뿐, `"\n"`으로 써도 결과는 똑같이 줄이 바뀝니다.
   - 따옴표 종류가 의미 있는 경우는 **문자열 안에 따옴표가 들어갈 때**뿐입니다.

     | 코드 | 결과 |
     |------|------|
     | `"I'm ok"` | ✅ 큰따옴표로 감싸서 안의 작은따옴표를 글자로 사용 |
     | `'I'm ok'` | ❌ `'I'`에서 문자열이 끝난 걸로 읽혀서 `SyntaxError` |
     | `'I\'m ok'` | ✅ `\'`로 작은따옴표를 글자로 사용 |

   - 👉 같은 코드 안에서는 한 가지 따옴표로 **통일**해서 쓰면 읽기 편합니다.

### ③ 수정된 코드 (정답)

```python
user_input = input("저장할 내용을 입력하세요: ")
f = open('test.txt', 'a')   # 'a': 기존 내용 뒤에 이어서 쓰기
f.write(user_input)
f.write('\n')               # 백슬래시 n = 줄 바꿈 ("\n"으로 써도 똑같음)
f.close()
```

프로그램을 두 번 실행한 뒤 `test.txt`의 내용:

```
Life is too short
you need python
```

> 📝 (참고) `f.write(user_input + '\n')`처럼 한 줄로 합쳐 써도 됩니다.

### ④ 한 줄 핵심 요약

> 💡 **줄 바꿈은 백슬래시 `\n`! `/n`은 그냥 글자다. `'\n'`과 `"\n"`은 똑같으니 편한 따옴표로 통일하자.**

---

## 사례 7: 파일 내용을 읽어 `replace()`로 바꾸기 (Q7)

> **문제:** 아래 내용을 지닌 `test.txt` 파일에서 `java`라는 문자열을 `python`으로 바꾸어 저장하기
>
> ```
> Life is too short
> you need java
> ```

### ① 에러 발생 코드 및 메시지

**[실수 1] 파일 내용을 `print(f.read())`로 변수에 저장**

```python
f = open('test.txt', 'r')
body = print(f.read())
f.close()

body = body.replace('java', 'python')
```

```
Life is too short
you need java

AttributeError: 'NoneType' object has no attribute 'replace'
```

**[실수 2] `replace()`를 혼자 씀**

```python
body = replace('java', 'python')
```

```
NameError: name 'replace' is not defined
```

### ② 원인 분석

#### 1. 왜 `print(f.read())`를 변수에 넣으면 안 될까?

- **`print()`는 화면에 "보여 주기만" 하고, 값을 돌려주지 않습니다.**
  - `print()`가 끝나고 돌려주는 값은 `None`(아무것도 없음)입니다.
  - 그래서 `body = print(f.read())`를 하면 파일 내용은 **화면에 한 번 찍히고 사라지고**, `body`에는 `None`이 저장됩니다.

  ```
  body = print( f.read() )
                 ① 파일 내용을 읽어 문자열로 돌려줌 → "Life is too short\nyou need java\n"
          ② print()가 화면에 출력 → 돌려주는 값은 None
   ③ body = None
  ```

- `None`에는 `replace` 기능이 없으니 `AttributeError`가 납니다. (2장 사례 3의 `b = a.sort()`와 같은 원리)
- 👉 **변수에 담을 때는 값을 돌려주는 `f.read()`만 씁니다.** `print()`는 내용을 확인하고 싶을 때 따로 씁니다.

  | 코드 | 화면 출력 | `body`에 저장되는 값 |
  |------|-----------|----------------------|
  | `body = print(f.read())` | 파일 내용 | `None` ❌ |
  | `body = f.read()` | 없음 | 파일 내용 문자열 ✅ |

#### 2. 왜 `replace()`만 쓰면 안 되고 `body.replace()`로 써야 할까?

- **`replace()`는 혼자 쓰는 함수가 아니라 문자열이 가진 기능(메서드)입니다.**
  - `print()`, `len()`, `input()`은 혼자 쓰는 **내장 함수**지만, `replace()`는 `upper()`, `join()`처럼 **문자열에 붙어서만** 쓸 수 있습니다.
  - 그냥 `replace(...)`라고 쓰면 파이썬은 "어떤 문자열을 바꾸라는 거지?"를 알 수 없고, `replace`라는 내장 함수도 없으니 "`replace`라는 이름이 정의되지 않았어요"라는 `NameError`가 납니다.
- **`body.replace('java', 'python')`** = "`body`에 담긴 문자열에서 `'java'`를 찾아 `'python'`으로 바꾼 결과를 돌려줘"

#### 3. 점(`.`) 앞에 오는 것을 "변수"라고 불러도 될까?

- **틀린 말은 아니지만, 정확한 용어는 "객체(object)"입니다.**

  ```
  body  .  replace('java', 'python')
   ▲          ▲         ▲
  객체      메서드     인수
  (문자열)  (문자열의 기능)  (메서드에 넘기는 값)
  ```

  | 용어 | 뜻 | 이 코드에서 |
  |------|----|-------------|
  | **객체** | 점 앞에 오는 "기능의 주인" (값 자체) | `body`에 담긴 **문자열** |
  | **메서드** | 특정 객체가 가진 기능(함수) | `replace` |
  | **인수** | 메서드에 넘겨주는 값 | `'java'`, `'python'` |

- 변수 `body`는 문자열 객체에 붙인 **이름표**일 뿐이고(2장 사례 8 참고), 실제로 `replace` 기능을 가진 주인은 **그 안의 문자열**입니다.
  - 그래서 변수 없이 문자열을 바로 써도 됩니다: `"Life is too short".replace("short", "long")` → `Life is too long`
- 👉 정리하면 **"문자열 객체의 `replace` 메서드를 호출한다"**고 말합니다. 편하게 "문자열 변수에 `.replace()`를 붙인다"고 이해해도 괜찮습니다.

#### 4. `replace()`는 원본을 바꾸지 않고 "새 문자열"을 돌려줍니다

- 문자열은 한번 만들어지면 바뀌지 않는 자료형입니다. 그래서 `replace()`는 원본은 그대로 두고 **바뀐 새 문자열을 돌려줍니다.**
- `body.replace('java', 'python')`만 쓰고 다시 저장하지 않으면 `body`는 그대로라서 파일에 `java`가 남습니다.
- 👉 반드시 **`body = body.replace(...)`**처럼 결과를 다시 변수에 담아야 합니다. (리스트의 `.sort()`가 원본을 바꾸고 `None`을 돌려주는 것과 반대!)

#### 5. `'java'`와 `"java"`는 다를까? → 완전히 같습니다!

- 4장 사례 6에서 본 것처럼 파이썬에서는 작은따옴표와 큰따옴표가 **똑같은 문자열**을 만듭니다. (`'java' == "java"` → `True`)
- 책에서 `'java'`로 쓴 것은 스타일일 뿐이라 `body.replace("java", "python")`으로 써도 결과가 같습니다. 한 코드 안에서 한 가지로 통일하면 됩니다.

### ③ 수정된 코드 (정답)

```python
f = open('test.txt', 'r')
body = f.read()                          # print() 없이 읽은 내용을 변수에 저장
f.close()

body = body.replace('java', 'python')    # 바뀐 새 문자열을 다시 body에 저장

f = open('test.txt', 'w')                # 'w'로 다시 열어 새 내용으로 덮어쓰기
f.write(body)
f.close()
```

실행 후 `test.txt`의 내용:

```
Life is too short
you need python
```

### ④ 한 줄 핵심 요약

> 💡 **변수에는 `f.read()`만 담기(`print()`는 `None`을 돌려줌)! `replace`는 문자열 객체의 메서드라 `body = body.replace('a', 'b')`처럼 앞에 붙이고 결과를 다시 저장한다.**

---

## 사례 8: `sys.argv`로 실행할 때 값 넘겨받기 (Q8)

> **문제:** 아래처럼 실행했을 때 입력값을 모두 더해 출력하는 스크립트 `C:\doit\myargv.py` 작성하기
>
> ```
> C:\doit> python myargv.py 1 2 3 4 5 6 7 8 9 10
> 55
> ```

### 📖 먼저, VS Code의 두 화면 구분하기

VS Code 화면의 **위쪽(에디터)**과 **아래쪽(터미널)**은 서로 **완전히 다른 곳**입니다.

```
┌─────────────────────────────────────────────┐
│  📝 에디터 (위쪽)          myargv.py        │
│  ─────────────────────────────────────────  │
│  import sys                                 │  ← 파이썬 코드를 "적고 고치는" 작업대
│  numbers = sys.argv[1:]                     │     (적기만 하고, 실행되지는 않음)
│  ...                                        │
├─────────────────────────────────────────────┤
│  💻 터미널 (아래쪽)                          │
│  C:\doit> python myargv.py 1 2 3 4 5 ...    │  ← 컴퓨터에 "명령을 내리는" 곳
│  55                                         │     (파일을 실행하고 결과를 봄)
└─────────────────────────────────────────────┘
```

| 구분 | 에디터 (위쪽) | 터미널 (아래쪽) |
|------|---------------|-----------------|
| 역할 | **작업대**: 코드를 적고 고치는 곳 | **명령 창**: 컴퓨터에 명령을 내리는 곳 |
| 여기에 쓰는 것 | 파이썬 코드 (`import sys`, `for`, `print` …) | 실행 명령어 (`cd`, `python 파일이름` …) |
| 저장 | `Ctrl + S`로 `.py` 파일에 저장 | 저장하지 않음 (입력하면 바로 실행) |

- **`python myargv.py`의 뜻** = "**`myargv.py` 파일 안에 적힌 파이썬 명령어들을 실행해 줘**"
- 즉, **① 에디터에서 `sys.argv`를 쓴 코드를 적고 저장 → ② 터미널에서 `python 파일이름 값들`로 실행**하는 순서입니다.

### 📖 `sys.argv`란? 왜 쓸까?

- **`sys.argv`** = 프로그램을 **실행하는 순간** 명령어 뒤에 붙여 넘긴 값들을 담은 **리스트**
- 띄어쓰기를 기준으로 하나씩 나뉘어 들어가고, **0번은 항상 파일 이름 자신**입니다.

  ```
  python  myargv.py   1        2        3      ...   10
            argv[0]  argv[1]  argv[2]  argv[3]  ...  argv[10]
  ```

  ```python
  sys.argv  # ['myargv.py', '1', '2', '3', '4', '5', '6', '7', '8', '9', '10']
  ```

- **왜 쓸까?**

  | | `input()` | `sys.argv` |
  |---|---|---|
  | 값을 받는 때 | 프로그램이 실행된 **도중** (키보드로 하나씩 입력) | 프로그램을 실행하는 **순간** (명령어 뒤에 한꺼번에) |
  | 장점 | 사용자와 대화하듯 입력받기 | 코드를 고치지 않고 **넘기는 값만 바꿔서** 바로 실행 가능 |

  - 같은 프로그램을 값만 바꿔 여러 번 돌릴 때 편합니다. `python myargv.py 1 2 3` → `6`, `python myargv.py 10 20` → `30`
  - 입력값의 **개수가 정해져 있지 않아도** 리스트로 모두 받을 수 있습니다. (4장 사례 2의 `*args`와 비슷)

### ① 에러 발생 코드 및 메시지

**[실수 1] 에디터(파일 안)에 실행 명령어를 적음**

```python
# myargv.py (에디터)
import sys
python myargv.py 1 2 3
```

```
    python myargv.py 1 2 3
           ^^^^^^
SyntaxError: invalid syntax
```

**[실수 2] `sys.argv`를 처음부터 전부 더함**

```python
import sys
result = 0
for number in sys.argv:
    result += int(number)
print(result)
```

```
ValueError: invalid literal for int() with base 10: 'myargv.py'
```

**[실수 3] 숫자로 바꾸지 않고 더함**

```python
import sys
result = 0
for number in sys.argv[1:]:
    result += number
print(result)
```

```
TypeError: unsupported operand type(s) for +=: 'int' and 'str'
```

**[실수 4] 값을 꺼낼 때 대괄호 대신 소괄호를 씀**

```python
import sys
print(sys.argv(1))
```

```
TypeError: 'list' object is not callable
```

### ② 원인 분석

1. **[실수 1] `python 파일이름`은 파이썬 코드가 아니라 터미널 명령어입니다.**
   - 에디터에 적은 내용은 모두 "파이썬 코드"로 읽힙니다. `python myargv.py 1 2 3`은 파이썬 문법이 아니라서 `SyntaxError`가 납니다.
   - 반대로 터미널에 `import sys` 같은 파이썬 코드를 바로 치면, 터미널(PowerShell 등)이 알아듣지 못하는 명령이라 오류가 납니다.
   - 👉 **코드는 에디터에, 실행 명령은 터미널에!**
2. **[실수 2] `sys.argv[0]`은 숫자가 아니라 파일 이름입니다.**
   - `sys.argv`를 처음부터 돌면 첫 값인 `'myargv.py'`를 `int()`로 바꾸려다 "정수로 바꿀 수 없는 글자예요"라는 `ValueError`가 납니다.
   - 👉 실제로 넘긴 값만 쓰려면 **`sys.argv[1:]`**로 0번을 빼고 슬라이싱합니다. (2장 사례 2 참고)
3. **[실수 3] `sys.argv`의 값은 모두 문자열입니다.**
   - 터미널에서 `1`을 넘겨도 `input()`처럼 문자열 `'1'`로 들어옵니다. (4장 사례 3 참고)
   - 정수 `0`에 문자열을 더하려니 `TypeError`가 납니다. 👉 **`int(number)`**로 바꿔서 더해야 합니다.
4. **[실수 4] 왜 `sys.argv()`가 아니라 `sys.argv[]`일까?**
   - **`sys.argv`는 함수가 아니라 리스트(값이 담긴 변수)이기 때문입니다.**
     - 괄호 모양에 따라 하는 일이 완전히 다릅니다.

     | 괄호 | 하는 일 | 예시 |
     |------|---------|------|
     | 소괄호 `()` | 함수·메서드를 **실행(호출)**한다 | `print("hi")`, `len(a)`, `sys.exit()` |
     | 대괄호 `[]` | 리스트·문자열 등에서 값을 **꺼낸다** (인덱싱·슬라이싱) | `a[0]`, `pin[7:]`, `sys.argv[1:]` |

   - `sys.argv(1)`은 "`sys.argv`를 실행해라"라는 뜻이 되는데, 리스트는 실행할 수 있는 것이 아니라서 "리스트는 호출할 수 없어요(`not callable`)"라는 `TypeError`가 납니다. (2장 사례 2의 `pin(0:7)`과 같은 실수)
   - **같은 `sys` 안에서도 종류가 다릅니다.**

     | 이름 | 종류 | 쓰는 법 |
     |------|------|---------|
     | `sys.argv` | 리스트 (값) | `sys.argv[1]`, `sys.argv[1:]` 처럼 **대괄호로 꺼내기** |
     | `sys.exit` | 함수 (기능) | `sys.exit()` 처럼 **소괄호로 실행** |
     | `sys.path` | 리스트 (값) | `sys.path.append(...)` 처럼 리스트 메서드 사용 |

   - 💡 구분하는 팁: `print(type(sys.argv))`를 찍으면 `<class 'list'>`가 나옵니다. 리스트면 `[]`로 꺼낸다!

### ③ 수정된 코드 (정답)

**에디터 (`C:\doit\myargv.py`에 저장)**

```python
import sys

numbers = sys.argv[1:]          # 0번(파일 이름)을 빼고 넘겨받은 값만
result = 0
for number in numbers:
    result += int(number)       # 문자열 → 정수로 바꿔서 더하기
print(result)
```

**터미널 (파일이 있는 폴더로 이동한 뒤 실행)**

```
C:\> cd doit
C:\doit> python myargv.py 1 2 3 4 5 6 7 8 9 10
55
```

> 📝 (참고) 터미널에서 `python myargv.py`를 실행했는데 "파일을 찾을 수 없다"는 오류가 나면, 터미널의 현재 위치가 파일이 있는 폴더가 아닌 것입니다. `cd 폴더이름`으로 먼저 이동하세요.

### ④ 한 줄 핵심 요약

> 💡 **코드는 에디터(작업대)에 적고, 터미널에서 `python 파일이름 값들`로 실행! `sys.argv`는 함수가 아닌 문자열 리스트라 `()`가 아닌 `[]`로 꺼내고, 0번은 파일 이름이니 `sys.argv[1:]` + `int()`로 쓴다.**

---

## ✅ 한눈에 보는 요약

| # | 실수 | 올바른 방법 |
|---|------|-------------|
| 1 | `lambda x: True if x % 2 == 1` | `lambda x: True if x % 2 == 1 else False` |
| 2 | `def avg_numbers(args):` 에 값 여러 개 전달 | `def avg_numbers(*args):` |
| 3 | `input1 + input2` (결과 `36`) / `int.input()` | `int(input())` 으로 감싸서 정수로 변환 |
| 4 | `["you", "need", "python"].join("")` | `"".join(["you", "need", "python"])` |
| 5 | `write()` 후 닫지 않고 바로 `read()` | `f1.close()` 후 읽기, 또는 `with open(...) as f:` |
| 6 | `f.write("/n")` | `f.write('\n')` (`"\n"`도 동일), 이어 쓰기는 `'a'` 모드 |
| 7 | `body = print(f.read())` / `replace('java', 'python')` | `body = f.read()` / `body = body.replace('java', 'python')` |
| 8 | 에디터에 `python myargv.py ...` 적기 / `sys.argv` 전부 더하기 / `int()` 없이 더하기 / `sys.argv(1)` | 코드는 에디터, 실행은 터미널 / `sys.argv[1:]` / `int(number)` / `sys.argv[1]` (리스트라 대괄호) |
