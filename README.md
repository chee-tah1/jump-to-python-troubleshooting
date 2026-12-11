# 📘 점프 투 파이썬 오답 노트

[점프 투 파이썬](https://wikidocs.net/book/1)을 공부하면서 만난 에러와 실수를 정리한 저장소입니다.

각 사례는 다음 구조로 정리합니다.

> **① 에러 발생 코드 및 메시지 → ② 원인 분석 → ③ 수정된 코드 → ④ 한 줄 핵심 요약**

## 📂 폴더 구조

```
.
├── README.md
└── python/
    └── jump-to-python-chXX-troubleshooting.md   # 장(chapter)별 오답 노트 (ch02 ~ ch05, ...)
```

## 📌 학습 목차

| 장 | 문서 | 주요 내용 |
|----|------|-----------|
| 02 | [자료형 & 조건문 트러블슈팅](python/jump-to-python-ch02-troubleshooting.md) | `==` vs `=`, `else:` 들여쓰기, 문자열 슬라이싱, `.sort()`의 `None` 반환, 1개짜리 튜플 `(4,)`, 딕셔너리 키 규칙과 `pop()`, `set()` 중복 제거, 리스트 공유와 `copy()` |
| 03 | [제어문 트러블슈팅](python/jump-to-python-ch03-troubleshooting.md) | 나머지 `%`로 배수 판별, `range()`로 반복 범위 만들기, `len()`으로 리스트 길이 구하기, 리스트 컴프리헨션 |
| 04 | [함수 트러블슈팅](python/jump-to-python-ch04-troubleshooting.md) | 홀수 짝수 판별 함수, 조건부 표현식 `값1 if 조건 else 값2`, 람다 `lambda`, 개수 제한 없는 입력 `*args`, `input()`은 문자열 → `int(input())`, 문자열 이어 붙이기 `"".join()`, 파일 `close()`와 `with`문, 줄 바꿈 `\n`과 `'a'` 모드, `f.read()`와 `replace()` 메서드, `sys.argv`와 VS Code 에디터/터미널 구분 |
| 05 | [클래스 & 모듈 트러블슈팅](python/jump-to-python-ch05-troubleshooting.md) | 상속과 메서드 오버라이딩, `self`는 메서드 안에서만, 내장 함수 `all()`·`abs()`·`chr()`·`ord()`, `filter()`와 `lambda`, `round()` 반올림, `os.chdir()`와 `os.popen()`, `glob`으로 파일 찾기, `time.strftime()` 날짜 형식, `random`으로 로또 번호, `datetime.date`로 날짜 계산, `sorted()`와 `itemgetter`로 정렬, `itertools.combinations`로 조합, `permutations`로 순열, `zip_longest`로 짝짓기, `math.gcd` 최대공약수 |
