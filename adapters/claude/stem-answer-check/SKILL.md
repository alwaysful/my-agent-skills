---
name: "stem-answer-check"
description: "수학·과학·공학 문제집이나 시험 문제를 만들거나 답지를 검산할 때 사용한다. 코드로 먼저 풀고, 다른 방법으로 다시 풀어 정답과 풀이를 대조한다."
---

# 수학·과학 문제 검산

정답은 코드로 먼저 구하고, 풀이는 그 결과를 보고 쓴다. 그다음 처음과 다른 방법으로 다시 풀어 대조한다. 대학 수학, 물리, 화학, 공학, 통계 등 답을 계산하거나 증명할 수 있는 과목에 쓴다.

사용자나 프로젝트가 정한 문제 수, 번호, 형식, 표기는 그대로 따른다. 이 스킬은 검산 방법만 정한다.

## 순서

1. **조건 정리.** 기호, 정의역, 단위, 좌표계, 부호 약속을 적는다. 문제에 없는 조건이 있어야 풀린다면 문제에 그 조건을 넣는다.
2. **코드로 풀기.** 계산 문제마다 짧은 Python 코드를 짜서 실행한다. 정확한 값은 SymPy, 수치 문제는 SciPy를 쓴다.
3. **풀이 쓰기.** 코드 결과를 보고 가정, 사용한 식, 대입, 답(단위 포함) 순서로 쓴다. 중간식의 값도 코드와 맞춘다.
4. **다른 방법으로 다시 풀기.** 아래 표에서 처음 쓰지 않은 방법을 골라 푼다. 같은 식을 다시 계산하는 것은 검산이 아니다.
5. **대조.** 문제, 답지의 정답, 풀이의 마지막 식, 코드 결과가 모두 같은지 본다. 답지에 실제로 적힌 식을 코드에 옮겨 비교한다.
6. **고치기.** 다르면 원인을 찾아 고치고 그 문제를 4번부터 다시 한다. 답에 맞추려고 풀이를 바꾸지 않는다. 끝내 확인하지 못하면 프로젝트의 표시를 쓰고, 없으면 `[확인 필요]`로 적는다.

코드를 실행할 수 없으면 손으로 두 가지 방법을 써서 풀고, 코드로 확인하지 못했다고 밝힌다.

## 과목별 재검산 방법

| 과목 | 다시 확인하는 방법 |
|---|---|
| 미적분 | 부정적분은 미분해 보기, 정적분은 수치적분, 극한은 가까운 값 대입 |
| 방정식·부등식 | 원래 식에 대입, 무연근과 빠진 해 확인, 경계값 확인 |
| 미분방정식 | `checkodesol`로 대입하고 초기·경계조건도 따로 확인 |
| 선형대수 | $AP=PD$, $Ax=b$처럼 곱해서 확인, 랭크와 차원 확인 |
| 확률·통계 | 경우를 전부 세기, 전체 확률이 1인지 확인, 시뮬레이션은 보조로만 |
| 이산수학·정수론 | 작은 $n$에서 전수 확인, 점화식과 닫힌 식 비교 |
| 역학 | 에너지·운동량 보존, 힘으로 푼 답과 에너지로 푼 답 비교 |
| 전자기학 | 발산·회전, 경계조건, 직접 적분과 가우스·앙페르 법칙 비교 |
| 열·통계물리 | 상태함수의 경로 무관성, 제1·제2법칙, 고온·저온 극한 |
| 양자역학 | 규격화, 고유방정식에 대입, 기댓값이 실수인지 확인 |
| 화학 | 원자 수와 전하 보존, 한계반응물, 평형식에 농도 대입 |
| 회로·제어·신호 | 키르히호프 법칙, 전력 합, 초기값·최종값, 주파수 0과 무한대 |

모든 계산 문제에서 단위, 크기, 부호, 극한도 함께 본다.

## 공통 코드

`sympy`가 없으면 `pip install sympy scipy`로 설치한다.

```python
import random
import sympy as sp

def same(a, b, points=None, tol=1e-9, n=6):
    """두 식이 같은지 확인한다. 기호로 먼저, 안 되면 여러 점에서 수치로."""
    a, b = sp.sympify(a), sp.sympify(b)
    if sp.simplify(a - b) == 0:
        return "기호 일치"
    syms = sorted(a.free_symbols | b.free_symbols, key=str)
    rng = random.Random(0)
    def pick(s):
        v = rng.randint(1, 9)
        if not s.is_integer:
            v = sp.Rational(10*v + 3, 17)
        return v if s.is_nonnegative else rng.choice([-1, 1])*v
    used = 0
    for p in points or [{s: pick(s) for s in syms} for _ in range(n)]:
        try:
            x, y = (complex(sp.N(e.subs(p), 30)) for e in (a, b))
        except TypeError:
            continue
        if x != x or y != y:
            continue
        used += 1
        if abs(x - y) > max(tol*max(abs(x), abs(y)), 1e-25):
            return f"불일치 {p}: {x} / {y}"
    return f"수치 일치 {used}점(증명 아님)" if used else "판정 불가"
```

- `points`에는 문제의 정의역 안의 점을 준다. 예: $0<r<a$이면 `[{r: 1, a: 2}]`.
- "수치 일치"는 계산 문제의 답을 대조할 때만 쓰고, 증명의 근거로 쓰지 않는다.
- 소수로 반올림한 답은 `same`으로 비교하지 말고, 제시한 유효숫자까지 반올림해 비교한다.
- `sympify`에는 직접 쓴 식만 넣는다. 외부에서 받은 문자열은 코드로 실행될 수 있다.

### 예시

```python
t = sp.symbols('t', positive=True)
x = sp.symbols('x', real=True)

# 미적분: 답을 미분해 피적분함수와 비교
print(same(sp.diff((x - 1)*sp.exp(x), x), x*sp.exp(x)))

# 미분방정식: 대입과 초기조건
y = sp.Function('y')
sol = sp.Eq(y(t), 3*sp.cos(2*t) + sp.sin(2*t)/2)
print(sp.checkodesol(sp.Eq(y(t).diff(t, 2) + 4*y(t), 0), sol)[0],
      sol.rhs.subs(t, 0), sol.rhs.diff(t).subs(t, 0))

# 화학: C3H8 + O2 -> CO2 + H2O 의 계수 (행은 C, H, O)
M = sp.Matrix([[3, 0, -1, 0], [8, 0, 0, -2], [0, 2, -2, -1]])
v = M.nullspace()[0]
print(list(v*sp.ilcm(*[e.q for e in v])))

# 단위: J 와 N·m 의 차원 비교
from sympy.physics.units import joule, newton, meter
from sympy.physics.units.systems.si import SI
dim = SI.get_dimensional_expr
print(SI.get_dimension_system().equivalent_dims(dim(joule), dim(newton*meter)))
```

### 직교곡선좌표의 벡터 연산

```python
def ops(q, h):
    """좌표 q와 척도인자 h의 grad, div, curl. 성분은 단위벡터 기준이다."""
    H = h[0]*h[1]*h[2]
    grad = lambda f: [sp.simplify(sp.diff(f, q[i])/h[i]) for i in range(3)]
    div = lambda F: sp.simplify(sum(sp.diff(H/h[i]*F[i], q[i]) for i in range(3))/H)
    def curl(F):
        out = []
        for i in range(3):
            j, k = (i + 1) % 3, (i + 2) % 3
            out.append(sp.simplify((sp.diff(h[k]*F[k], q[j]) - sp.diff(h[j]*F[j], q[k]))/(h[j]*h[k])))
        return out
    return grad, div, curl

# 직각 h=(1, 1, 1), 원통 (r, phi, z) h=(1, r, 1), 구 (R, theta, phi) h=(1, R, R sin theta)
R = sp.symbols('R', positive=True)
th, ph = sp.symbols('theta phi', real=True)
grad, div, curl = ops((R, th, ph), (1, R, R*sp.sin(th)))
print(div([R, 0, 0]), curl(grad(R**2*sp.cos(th))))
```

원점이나 축처럼 식이 정의되지 않는 곳은 이 계산에 나타나지 않는다. 점전하의 델타함수 같은 항은 따로 확인한다.

## SymPy를 쓸 때

- 분수는 `sp.Rational(1, 2)`로 쓴다. `0.5`나 `1/2`를 넣으면 정확한 값이 아니다.
- `positive=True` 같은 가정은 문제에 있을 때만 붙인다. $\sqrt{x^2}=x$는 $x\ge0$일 때만 맞다.
- `solveset`은 기본이 복소수 범위다. 실수해는 `domain=sp.S.Reals`를 준다.
- `ConditionSet`은 풀지 못했다는 뜻이고, 해가 없다는 뜻이 아니다.
- `nsolve`는 시작점 근처의 해 하나만 준다. 다른 해가 없다는 근거로 쓰지 않는다.
- 약분하며 사라진 분모의 0은 정의역에서 따로 뺀다.

## 증명·서술 문제

1. 각 단계에서 쓴 정리와 그 조건을 확인한다. 미분가능성, 수렴, 적분과 극한의 교환, 0으로 나누기를 특히 본다.
2. 간단한 경우와 경계 사례를 코드로 넣어 반례를 찾는다. 반례가 없다고 증명된 것은 아니다.
3. 증명 속 계산식은 코드로 확인하고, 논리는 처음부터 다시 읽어 확인한다.
4. 필요조건과 충분조건, "모든"과 "어떤"을 바꿔 쓰지 않았는지 본다.

## 객관식과 숫자 변형

- 오답 보기는 실제로 하는 실수(부호, 2배 누락, 반지름과 지름, 단위)로 만들고 값도 코드로 계산한다. 보기끼리 값이 겹치지 않고 정답이 하나인지 확인한다.
- 숫자를 바꾼 문제는 난수 시드를 고정하고, 바꾼 문제마다 정답을 새로 계산한다. 근호 안이 음수가 되는 등 조건을 벗어나는 값은 버린다.

## 마지막 확인

- 모든 번호에 문제, 정답, 풀이가 하나씩 있다.
- 고친 문제는 문제집과 답지 양쪽에 반영했다.
- 검산 결과를 사용자에게 알릴 때는 코드로 확인한 수, 손으로만 확인한 수, 고친 번호, 확인하지 못한 번호를 적는다. 하지 않은 검산을 했다고 쓰지 않는다.

## 출처

다음 두 스킬의 검산 방식을 바탕으로 새로 정리했다. 둘 다 MIT 라이선스다.
- `sympy`, K-Dense-AI/scientific-agent-skills, Copyright (c) 2025 K-Dense Inc.
- `worked-problem-generator`, baratilab/mechanical-engineering-skills, Copyright (c) 2026 Amir Barati Farimani
