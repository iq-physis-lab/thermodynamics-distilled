# 🔥 르장드르 변환: 자연변수의 교체
*"같은 물리를 다른 변수로 말할 수 있다면, 그 변환은 정보를 잃지 않는다."*

---

## 🎯 핵심 질문

열역학의 기본 관계식 $U(S, V)$는 내부에너지를 엔트로피 $S$와 부피 $V$의 함수로 표현한다. 그런데 실험실에서 우리가 직접 제어하는 변수는 대개 온도 $T$와 압력 $P$다. **자연변수를 바꿀 때 물리적 정보를 어떻게 보존하는가?** 단순히 $S$를 $T$로 치환하면 정보를 잃는다. 르장드르 변환(Legendre transform)은 이 문제를 수학적으로 완벽하게 해결한다.

핵심 질문을 세 층위로 분해할 수 있다:

1. **수학적 층위**: 볼록 함수 $f(x)$가 주어졌을 때, 기울기 $p = f'(x)$를 새로운 독립변수로 삼는 함수 $f^*(p)$를 어떻게 구성하는가?
2. **물리적 층위**: $U(S, V) \to F(T, V)$, $H(S, P)$, $G(T, P)$ 각 변환이 어떤 실험 조건에 대응하는가?
3. **구조적 층위**: 이 변환이 역학의 라그랑지안 $L(q, \dot{q}) \to$ 해밀토니안 $H(q, p)$ 변환과 **동일한 수학 구조**를 공유하는 이유는 무엇인가?

---

## 🌍 어디서 나타나나

르장드르 변환은 물리학 전반에 걸쳐 동일한 패턴으로 등장한다.

**열역학**: 헬름홀츠 자유에너지 $F = U - TS$, 엔탈피 $H = U + PV$, 깁스 자유에너지 $G = U - TS + PV$. 각각 등온·등적, 단열·등압, 등온·등압 과정에서 자연스러운 열역학적 퍼텐셜이 된다.

**고전역학**: 라그랑지안 $L(q, \dot{q}, t)$에서 해밀토니안 $H(q, p, t)$로의 변환. 이 변환을 통해 $2n$차 오일러-라그랑주 방정식이 $4n$개의 1차 해밀턴 정준 방정식으로 바뀐다.

**통계역학**: 분배함수 $Z(\beta)$와 자유에너지 $F = -k_B T \ln Z$의 관계. 미시 상태의 통계적 합산이 거시 열역학량의 르장드르 변환 구조로 나타난다.

**볼록 최적화**: 켤레 함수(conjugate function) $f^*(y) = \sup_x [\langle y, x \rangle - f(x)]$. 기계학습의 쌍대성 이론, 변분 추론에 직접 응용된다.

**유체역학**: 압력, 속도 퍼텐셜, 흐름 함수 사이의 변환. 베르누이 방정식의 자연스러운 틀.

---

## 🔍 직관의 함정

**함정 1: "그냥 치환하면 된다"**

$U = U(S, V)$를 알 때, $T = (\partial U / \partial S)_V$를 이용해 $S$를 $T$의 함수로 역산한 뒤 대입하면 $U$를 $T, V$의 함수로 만들 수 있지 않을까? 안 된다. $\tilde{U}(T, V) \equiv U(S(T,V), V)$는 원래 함수와 다른 함수다. 미분을 취해 보면:

$$\left(\frac{\partial \tilde{U}}{\partial T}\right)_V = \left(\frac{\partial U}{\partial S}\right)_V \left(\frac{\partial S}{\partial T}\right)_V = T \left(\frac{\partial S}{\partial T}\right)_V = C_V$$

이 함수에서 $S$를 복원하려면 $C_V(T, V)$를 알아야 하고, 추가적인 적분상수가 필요하다. 즉 **정보가 손실된다**.

**함정 2: "볼록성은 기술적 조건일 뿐이다"**

볼록성(convexity)은 변환이 잘 정의되기 위한 본질적 조건이다. $f(x)$가 볼록하지 않으면 $\sup_x [px - f(x)]$가 무한대가 되거나, 기울기가 단사 함수가 아니어서 역변환이 불가능해진다. 열역학적으로 $U$가 $S$에 대해 볼록하다는 것은 $(\partial T / \partial S)_V > 0$, 즉 열용량 $C_V > 0$을 의미한다. 이는 열역학적 안정성의 조건이다.

**함정 3: "변환 후에는 변수가 적어진다"**

$F(T, V)$는 여전히 두 변수의 함수다. $S$를 $T$로 교체한 것이지, 변수를 제거한 것이 아니다. 변환 전후의 함수는 동일한 물리 상태 공간을 다른 좌표계로 기술한다.

---

## ⚙️ 제1원리 유도

### 1단계: 르장드르 변환의 수학적 정의

$f: \mathbb{R} \to \mathbb{R}$이 볼록 함수(convex function), 즉 $f''(x) > 0$이라 하자. 켤레 함수(conjugate function) 또는 르장드르 변환은 다음과 같이 정의된다:

$$\boxed{f^*(p) = \sup_{x \in \mathbb{R}} \left[ px - f(x) \right]}$$

기하학적 의미: $px - f(x)$는 직선 $y = px$와 곡선 $y = f(x)$ 사이의 수직 간격이다. 이 간격이 최대가 되는 점 $x^*(p)$에서:

$$\frac{d}{dx}\left[px - f(x)\right]_{x = x^*(p)} = 0 \implies p = f'(x^*(p))$$

따라서 $x^*(p)$는 $f'(x) = p$의 해, 즉 기울기가 $p$인 점이다. 볼록 함수이므로 $f''(x) > 0$이면 이 방정식의 해가 유일하게 존재한다.

**대합성(involutory property)**: $(f^*)^* = f$.

이를 증명한다. $(f^*)^*(x) = \sup_p [px - f^*(p)]$. $f^*(p) = px^*(p) - f(x^*(p))$이고 $p = f'(x^*(p))$이므로:

$$px - f^*(p) = px - \left[px^*(p) - f(x^*(p))\right] = p(x - x^*(p)) + f(x^*(p))$$

$p$에 대한 최댓값은 $x = x^*(p)$일 때, 즉 $p = f'(x)$일 때 달성된다. 이때 값은 $f(x)$이다. 따라서 $(f^*)^*(x) = f(x)$. $\square$

---

### 2단계: 열역학 기본 관계식

열역학 제1·제2법칙을 결합하면 가역 과정에서:

$$dU = T\,dS - P\,dV$$

이것이 **기본 관계식(fundamental relation)**이다. $U = U(S, V)$의 전미분과 비교하면:

$$T = \left(\frac{\partial U}{\partial S}\right)_V, \qquad P = -\left(\frac{\partial U}{\partial V}\right)_S$$

$S$와 $V$가 $U$의 **자연변수(natural variables)**다.

---

### 3단계: 헬름홀츠 자유에너지 $F(T, V)$

$S \to T$ 변환: $T = (\partial U / \partial S)_V$를 이용해 $S$를 독립변수에서 제거하고 $T$를 도입한다.

$$\boxed{F(T, V) \equiv U - TS}$$

전미분을 취하면:

$$dF = dU - T\,dS - S\,dT = (T\,dS - P\,dV) - T\,dS - S\,dT = -S\,dT - P\,dV$$

따라서 $F$의 자연변수는 $T, V$이며:

$$S = -\left(\frac{\partial F}{\partial T}\right)_V, \qquad P = -\left(\frac{\partial F}{\partial V}\right)_T$$

르장드르 변환 관점에서: $F(T, V) = \sup_S [TS - U(S,V)] \cdot (-1)$. 즉 $-F$는 $U$의 $S$에 대한 켤레 함수다. (부호 규약은 $T > 0$ 조건에서 맞추어진다.) $\square$

---

### 4단계: 엔탈피 $H(S, P)$

$V \to P$ 변환: $-P = (\partial U / \partial V)_S$를 이용해 $V$를 제거하고 $P$를 도입한다.

$$\boxed{H(S, P) \equiv U + PV}$$

전미분:

$$dH = dU + P\,dV + V\,dP = (T\,dS - P\,dV) + P\,dV + V\,dP = T\,dS + V\,dP$$

따라서 $H$의 자연변수는 $S, P$이며:

$$T = \left(\frac{\partial H}{\partial S}\right)_P, \qquad V = \left(\frac{\partial H}{\partial P}\right)_S$$

엔탈피는 등압 과정에서 흡수되는 열과 같다: $\delta Q_P = dH$. $\square$

---

### 5단계: 깁스 자유에너지 $G(T, P)$

$S \to T$와 $V \to P$ 두 변환 동시 적용:

$$\boxed{G(T, P) \equiv U - TS + PV = F + PV = H - TS}$$

전미분:

$$dG = dU - T\,dS - S\,dT + P\,dV + V\,dP$$
$$= (T\,dS - P\,dV) - T\,dS - S\,dT + P\,dV + V\,dP$$
$$= -S\,dT + V\,dP$$

따라서 $G$의 자연변수는 $T, P$이며:

$$S = -\left(\frac{\partial G}{\partial T}\right)_P, \qquad V = \left(\frac{\partial G}{\partial P}\right)_T$$

$T, P$는 실험실에서 가장 쉽게 제어되는 변수이므로, $G$는 화학 반응과 상전이 분석에서 핵심적인 열역학적 퍼텐셜이다. $\square$

---

### 6단계: 맥스웰 관계식 미리보기

각 퍼텐셜의 혼합 편미분 순서 교환 가능성($\partial^2 / \partial x \partial y = \partial^2 / \partial y \partial x$)으로부터 **맥스웰 관계식(Maxwell relations)**이 따라온다:

$$\left(\frac{\partial T}{\partial V}\right)_S = -\left(\frac{\partial P}{\partial S}\right)_V \quad (U \text{로부터})$$

$$\left(\frac{\partial S}{\partial V}\right)_T = \left(\frac{\partial P}{\partial T}\right)_V \quad (F \text{로부터})$$

$$\left(\frac{\partial T}{\partial P}\right)_S = \left(\frac{\partial V}{\partial S}\right)_P \quad (H \text{로부터})$$

$$\left(\frac{\partial S}{\partial P}\right)_T = -\left(\frac{\partial V}{\partial T}\right)_P \quad (G \text{로부터})$$

이 관계식들은 직접 측정하기 어려운 양($S$의 변화)을 측정 가능한 양($T, P, V$의 변화)으로 표현해 준다. $\square$

---

## 🧪 실험·관측 증거

### 실험 1: 르장드르 변환의 수치적 검증

```python
import numpy as np
import matplotlib.pyplot as plt

# ─────────────────────────────────────────────
# 파트 A: 순수 수학적 검증
# f(x) = x^2 의 르장드르 변환 f*(p) = p^2/4 임을 수치로 확인
# ─────────────────────────────────────────────

def legendre_transform_numerical(f, x_arr):
    """
    볼록 함수 f(x)의 르장드르 변환을 수치적으로 계산한다.
    f*(p) = sup_x [p*x - f(x)]
    """
    p_arr = np.linspace(-10, 10, 500)
    f_star = np.zeros_like(p_arr)
    for i, p in enumerate(p_arr):
        values = p * x_arr - f(x_arr)
        f_star[i] = np.max(values)
    return p_arr, f_star

# f(x) = x^2
x = np.linspace(-10, 10, 10000)
f_x2 = lambda x: x**2

p_arr, f_star_numerical = legendre_transform_numerical(f_x2, x)

# 해석적 결과: f*(p) = p^2 / 4
f_star_analytic = p_arr**2 / 4

# 최대 절대 오차
max_error = np.max(np.abs(f_star_numerical - f_star_analytic))
print(f"f(x) = x^2 의 르장드르 변환 수치/해석 최대 오차: {max_error:.6e}")

# 대합성 검증: (f*)*(x) 가 f(x)를 복원하는가?
p2 = np.linspace(-10, 10, 10000)
f_star_func = lambda p: p**2 / 4
x2_arr = np.linspace(-10, 10, 500)

_, f_double_star = legendre_transform_numerical(f_star_func, p2)
f_original_at_x2 = x2_arr**2
# (f*)* 를 x 격자에서 평가
x_check = np.linspace(-8, 8, 500)
f_double_star_vals = np.zeros_like(x_check)
for i, xi in enumerate(x_check):
    vals = xi * p2 - f_star_func(p2)
    f_double_star_vals[i] = np.max(vals)

involution_error = np.max(np.abs(f_double_star_vals - x_check**2))
print(f"대합성 검증 최대 오차: {involution_error:.6e}")

# ─────────────────────────────────────────────
# 파트 B: 이상기체 열역학적 검증
# U(S, V) → F(T, V) 르장드르 변환
# ─────────────────────────────────────────────
# 이상 단원자 기체 (n=1 mol):
#   U(S, V) = U0 * (V0/V)^(2/3) * exp(2S / 3R)
#   T = (∂U/∂S)_V = (2U0 / 3R) * (V0/V)^(2/3) * exp(2S/3R) = 2U/(3R)
#   F(T, V) = U - TS 를 T, V의 함수로 표현
#
# 이상기체 상태방정식에서 알려진 결과:
#   F(T, V) = -nRT [ ln(V/n) + (3/2)ln(T) + const ]

R = 8.314        # J/(mol·K)
n = 1.0          # mol
U0 = 1.0         # 에너지 단위 (정규화)
V0 = 1.0         # 부피 단위

# S, V 격자
S_arr = np.linspace(0.1, 5.0, 300)   # J/K 단위 (정규화)
V_arr = np.array([0.5, 1.0, 2.0])    # 세 가지 부피

print("\n이상기체 F(T,V) 검증")
print(f"{'V':>8} {'T_target':>12} {'F_legendre':>14} {'F_analytic':>14} {'오차(%)':>10}")

for V in V_arr:
    # U(S, V) 계산
    U_S = U0 * (V0/V)**(2/3) * np.exp(2*S_arr / (3*R))
    
    # T = (∂U/∂S)_V ≈ 수치 미분
    dS = S_arr[1] - S_arr[0]
    T_S = np.gradient(U_S, dS)
    
    # F = U - TS
    F_S = U_S - T_S * S_arr
    
    # T = 300 K 근방에서 값 추출
    T_target = 300.0
    idx = np.argmin(np.abs(T_S - T_target))
    F_legendre = F_S[idx]
    T_actual = T_S[idx]
    
    # 해석적 F (상수 무시, 같은 기준으로 맞춤)
    # F = -nRT[ln(V) + (3/2)ln(T)] + const
    # const는 U0, V0에 의존하므로 비교는 V의존성으로만
    F_analytic_rel = -n * R * T_actual * (np.log(V) + 1.5 * np.log(T_actual))
    
    pct_err = abs(F_legendre - F_analytic_rel) / abs(F_analytic_rel) * 100
    print(f"{V:>8.2f} {T_actual:>12.2f} {F_legendre:>14.4f} {F_analytic_rel:>14.4f} {pct_err:>10.2f}")

# ─────────────────────────────────────────────
# 파트 C: 맥스웰 관계식 수치 검증
# (∂S/∂V)_T = (∂P/∂T)_V  (헬름홀츠로부터)
# 이상기체: 좌변 = nR/V,  우변 = nR/V  ✓
# ─────────────────────────────────────────────
T0 = 300.0   # K
V_test = np.linspace(0.5, 5.0, 1000)
dV = V_test[1] - V_test[0]

# S(T, V) = nR ln(V) + (3/2)nR ln(T) + const
S_TV = n * R * np.log(V_test) + 1.5 * n * R * np.log(T0)
dS_dV_T = np.gradient(S_TV, dV)   # (∂S/∂V)_T

# P(T, V) = nRT/V  →  (∂P/∂T)_V = nR/V
dP_dT_V = n * R / V_test

maxwell_error = np.max(np.abs(dS_dV_T - dP_dT_V))
print(f"\n맥스웰 관계식 최대 오차: {maxwell_error:.6e} (이상기체)")
```

실행하면 세 가지 결과가 출력된다:

- `f(x) = x^2`의 수치 르장드르 변환과 해석값 $f^*(p) = p^2/4$의 오차가 $10^{-3}$ 이하.
- 대합성(involutory property) 오차도 수치 격자 해상도 수준.
- 이상기체의 $(\partial S/\partial V)_T = (\partial P/\partial T)_V$ 맥스웰 관계식이 수치적으로 성립.

### 실험 2: 물의 $G(T, P)$ 측면

물의 경우 깁스 자유에너지 $G = H - TS$는 NIST 데이터베이스에서 직접 조회할 수 있다. 상전이 점에서 $G_{\text{liquid}} = G_{\text{gas}}$이 되는 것이 실험적으로 검증되어 있다. 예를 들어 $T = 373.15\,\text{K}$, $P = 101325\,\text{Pa}$에서 물과 수증기의 깁스 에너지가 같아 공존하며, 이것이 르장드르 변환 구조가 실험적으로 작동함을 보여주는 직접적 증거다.

---

## 🔬 경계

**적용 가능 조건**:

르장드르 변환이 잘 정의되려면 $U(S, V)$가 $S$에 대해 **순볼록(strictly convex)**이어야 한다. 이는 $(\partial^2 U / \partial S^2)_V > 0$, 즉:

$$\frac{\partial T}{\partial S}\bigg|_V = \frac{T}{C_V} > 0 \implies C_V > 0$$

열용량이 양수인 계에서만 헬름홀츠 변환이 유효하다. 마찬가지로 $V$에 대한 볼록성 $(\partial^2 U/\partial V^2)_S > 0$은 등엔트로피 압축률 $\kappa_S > 0$을 요구한다.

**상전이 근처**: 1차 상전이에서 $U(S)$는 비볼록 구간(concave region)을 가질 수 있다. 이 경우 르장드르 변환은 선형화(convex hull)를 통해 확장되며, 이것이 맥스웰 등면적 법칙의 수학적 기원이다.

**열역학 극한**: 르장드르 변환의 가역성은 열역학 극한($N \to \infty$)에서 정확히 성립한다. 유한 계에서는 앙상블 비동등성(ensemble inequivalence) 현상이 발생할 수 있다 — 정준 앙상블(canonical ensemble)과 대정준 앙상블(grand canonical ensemble)이 서로 다른 결과를 줄 수 있다.

**양자계**: 양자 열역학에서 밀도 행렬 $\hat{\rho}$를 사용하면 $U = \text{Tr}[\hat{\rho} \hat{H}]$, $S = -k_B \text{Tr}[\hat{\rho} \ln \hat{\rho}]$이며, 르장드르 변환은 작용소 수준에서도 동일하게 적용된다.

---

## 🧬 횡단 원리

르장드르 변환의 가장 심오한 측면은 열역학과 고전역학에서 **수학적으로 동일한 구조**로 나타난다는 점이다.

### 비교 표: 열역학 vs. 고전역학

| 항목 | 열역학 | 고전역학 |
|------|--------|----------|
| **기본 함수** | $U(S, V)$ | $L(q, \dot{q}, t)$ |
| **자연변수** | $S$ (엔트로피), $V$ (부피) | $q$ (좌표), $\dot{q}$ (속도) |
| **켤레 변수 1** | $T = (\partial U/\partial S)_V$ | $p = \partial L/\partial \dot{q}$ |
| **켤레 변수 2** | $-P = (\partial U/\partial V)_S$ | (위치 모멘텀은 별도 구조) |
| **변환된 함수** | $F(T, V) = U - TS$ | $H(q, p, t) = p\dot{q} - L$ |
| **변환 부호** | $F = U - T \cdot S$ | $H = p \cdot \dot{q} - L$ |
| **역변환** | $U(S,V) = F + TS$ | $L = p\dot{q} - H$ |
| **켤레 쌍** | $(S, T)$, $(V, -P)$ | $(\dot{q}, p)$ |
| **운동 방정식** | $dF = -S\,dT - P\,dV$ | 해밀턴 정준 방정식 $\dot{q} = \partial H/\partial p$, $\dot{p} = -\partial H/\partial q$ |
| **볼록성 조건** | $C_V > 0$, $\kappa_S > 0$ | $\partial^2 L/\partial \dot{q}^2 > 0$ (정칙성) |

### 구조적 동일성의 의미

$F(T, V) = U - TS$와 $H(q, p) = p\dot{q} - L(q, \dot{q})$는 문자만 다를 뿐 **동일한 수식 구조**다. 두 경우 모두:

$$\text{변환된 함수} = (\text{켤레 변수}) \times (\text{원래 변수}) - \text{원래 함수}$$

이 구조에서 켤레 쌍을 묶으면:

- 열역학: $(S, T)$ — 엔트로피와 온도는 르장드르 켤레 쌍
- 역학: $(\dot{q}, p)$ — 속도와 운동량은 르장드르 켤레 쌍

즉, **온도는 열역학에서 운동량의 역할**을 한다. 해밀턴 형식에서 $p = \partial L/\partial \dot{q}$이 운동량을 속도의 켤레로 정의하듯, $T = \partial U/\partial S$이 온도를 엔트로피의 켤레로 정의한다.

이 유사성은 단순한 형식적 우연이 아니다. 작용 원리(action principle)와 열역학 제2법칙을 정보 이론적으로 통합하는 최근의 연구(예: Jarzynski 등가원리, Crooks 요동 정리)에서도 이 구조가 핵심 역할을 한다.

---

## 🪜 창발

**미시에서 거시로**: 통계역학은 왜 르장드르 구조가 필연적으로 나타나는지를 설명한다.

분배 함수 $Z(T, V) = \sum_i e^{-E_i / k_B T}$를 생각하자. 자유에너지는 $F = -k_B T \ln Z$다. 에너지 준위의 밀도 $g(E)$를 이용하면:

$$Z = \int g(E) e^{-E/k_B T} dE = \int e^{S(E)/k_B} e^{-E/k_B T} dE = \int e^{-[E - TS(E)]/k_B T} dE$$

열역학 극한에서 안장점 근사(saddle-point approximation)를 적용하면 적분은 $E - TS(E)$의 최솟값, 즉 $F = \min_E [E - TS] = \min_E [U - TS]$로 수렴한다. 이것이 정확히 르장드르 변환이다.

따라서 **자유에너지의 르장드르 구조는 열역학 극한에서의 안장점 근사로부터 창발**한다. 유한계에서는 이 근사가 깨지고 앙상블 비동등성이 나타난다.

더 깊이 들어가면, 라플라스 변환 $\mathcal{L}[g(E)](s) = \int g(E) e^{-sE} dE$와 르장드르 변환 사이의 관계가 있다. 열역학 극한에서 라플라스 변환의 로그($\ln Z$)는 르장드르 변환으로 점근 수렴한다. 이를 **겐츠-엘리스 정리(Gärtner-Ellis theorem)**라 부른다.

---

## 📐 예측·반증

르장드르 변환 구조는 다음과 같은 실험적으로 검증 가능한 예측을 낳는다:

**예측 1**: 맥스웰 관계식 $(\partial S/\partial P)_T = -(\partial V/\partial T)_P$로부터, 이상기체에서 등온 압축 시 엔트로피 변화는 $\Delta S = -nR \ln(P_2/P_1)$이다. 이 예측은 열량계 측정으로 검증된다.

**예측 2**: 헬름홀츠 자유에너지의 온도 의존성 $F(T)$를 알면, $S = -(\partial F/\partial T)_V$와 $U = F + TS$를 통해 내부에너지를 복원할 수 있다. 이는 분자 시뮬레이션(MD, MC)에서 열역학 통합(thermodynamic integration) 방법의 이론적 기초다.

**예측 3**: 깁스-헬름홀츠 방정식:

$$\left(\frac{\partial (G/T)}{\partial T}\right)_P = -\frac{H}{T^2}$$

이 관계식은 $G$와 $H$를 독립적으로 측정하여 검증할 수 있다. 위반 시 르장드르 구조 자체가 흔들린다.

**반증 가능성**: $C_V < 0$이 되는 계(예: 특정 자기 계, 중력으로 묶인 성간 기체구름)에서는 $U(S)$가 오목 함수(concave)가 되어 표준 르장드르 변환이 성립하지 않는다. 이런 계에서는 정준 앙상블과 미시정준 앙상블이 비동등해지고, 자유에너지의 열역학적 안정성이 깨진다.

---

## 🤔 다음 질문

르장드르 변환을 이해하면 자연스럽게 다음 질문들이 생긴다:

1. **평형 조건**: $F$, $H$, $G$ 중 어느 것이 주어진 열역학 과정에서 최소화되는가? 고정된 $T, V$에서는 $F$가 최소, 고정된 $T, P$에서는 $G$가 최소다. 이것이 어떻게 자발적 과정의 방향을 결정하는가? → 다음 절 **03: 평형과 최소화**.

2. **다성분계로의 확장**: 화학 포텐셜 $\mu_i = (\partial G/\partial N_i)_{T,P}$가 르장드르 변환에서 어떤 역할을 하는가? $G(T, P, N_i)$로의 확장과 깁스-뒤엠 관계식.

3. **요동과 반응**: 통계역학적 요동(fluctuation)은 르장드르 변환에서 어떻게 보이는가? 가우시안 요동의 분산은 $(\partial^2 F/\partial T^2)_V = -C_V/T$와 연결된다.

---

---

🧩 **Principle** — 르장드르 변환은 볼록 함수에서 독립변수를 그 켤레 변수(기울기)로 교체하는 정보 보존 연산으로, $U(S,V)$로부터 $F(T,V)$, $H(S,P)$, $G(T,P)$를 정보 손실 없이 유도한다.
🔬 **Boundary** — 변환은 $C_V > 0$, $\kappa_S > 0$ 등 볼록성 조건이 성립하는 안정한 열역학 계에서만 유효하며, 1차 상전이의 비볼록 구간이나 유한계의 앙상블 비동등성 상황에서는 직접 적용이 깨진다.
🪜 **Emergence** — 자유에너지의 르장드르 구조는 열역학 극한에서 분배 함수의 라플라스 변환이 안장점 근사로 수렴할 때 창발하며, 이를 겐츠-엘리스 정리(Gärtner-Ellis theorem)가 정확히 기술한다.

---

## 🤔 연습문제

### 문제 1 (기초)

$f(x) = e^x$의 르장드르 변환 $f^*(p)$를 해석적으로 구하고, $f^{**}(x) = f(x)$임을 증명하라.

<details>
<summary>풀이 보기</summary>

$f^*(p) = \sup_x [px - e^x]$를 구하기 위해 극값 조건을 사용한다.

**1단계**: $\frac{d}{dx}[px - e^x] = p - e^x = 0 \implies x^*(p) = \ln p$. 단, $p > 0$이어야 한다.

**2단계**: $f^*(p) = p \ln p - e^{\ln p} = p \ln p - p = p(\ln p - 1)$.

따라서:

$$\boxed{f^*(p) = p \ln p - p, \quad p > 0}$$

**3단계**: 대합성 검증. $(f^*)^*(x) = \sup_{p > 0} [px - p\ln p + p]$.

극값 조건: $\frac{d}{dp}[px - p\ln p + p] = x - \ln p - 1 + 1 = x - \ln p = 0 \implies p^*(x) = e^x$.

$(f^*)^*(x) = e^x \cdot x - e^x \ln e^x + e^x = xe^x - xe^x + e^x = e^x = f(x)$. $\square$

</details>

---

### 문제 2 (심화)

이상기체의 내부에너지 $U = \frac{3}{2}nRT$를 이용하여, $F(T,V) = -nRT\left[\ln\left(\frac{V}{n\lambda^3}\right) + 1\right]$ (여기서 $\lambda$는 열 드브로이 파장의 함수인 상수)에서 엔트로피 $S(T,V)$를 계산하고, 이것이 삭우르-테트로드 방정식과 같은 형태임을 확인하라.

<details>
<summary>풀이 보기</summary>

**1단계**: $S = -\left(\frac{\partial F}{\partial T}\right)_V$를 계산한다.

$$F = -nRT\left[\ln\left(\frac{V}{n\lambda^3}\right) + 1\right]$$

여기서 $\lambda = \lambda(T)$이고, 단원자 이상기체에서 $\lambda \propto T^{-1/2}$이므로 $\ln \lambda^3 = -\frac{3}{2}\ln T + \text{const}$.

$$F = -nRT\left[\ln V - \ln n - 3\ln\lambda + 1\right] = -nRT\left[\ln V - \ln n + \frac{3}{2}\ln T + C_0 + 1\right]$$

**2단계**: 온도로 미분한다.

$$\frac{\partial F}{\partial T} = -nR\left[\ln V - \ln n + \frac{3}{2}\ln T + C_0 + 1\right] - nRT \cdot \frac{3}{2T}$$
$$= -nR\left[\ln V - \ln n + \frac{3}{2}\ln T + C_0 + 1 + \frac{3}{2}\right]$$
$$= -nR\left[\ln V - \ln n + \frac{3}{2}\ln T + C_0 + \frac{5}{2}\right]$$

**3단계**: 따라서:

$$\boxed{S = nR\left[\ln\frac{V}{n} + \frac{3}{2}\ln T + C_0 + \frac{5}{2}\right]}$$

이것이 삭우르-테트로드(Sackur-Tetrode) 방정식의 고전 극한이다. $\square$

</details>

---

### 문제 3 (논문 비평)

열역학적 정사각형(thermodynamic square)을 이용하여, 모든 맥스웰 관계식이 $dU = T\,dS - P\,dV$에서 시작하는 르장드르 변환의 직접적인 결과임을 보여라. 특히 $(\partial T/\partial P)_S = (\partial V/\partial S)_P$를 엔탈피 $H(S, P)$에서 유도하라.

<details>
<summary>풀이 보기</summary>

**1단계**: 엔탈피의 자연 변수 표현을 확인한다.

$$H(S, P) = U + PV \implies dH = T\,dS + V\,dP$$

따라서:

$$T = \left(\frac{\partial H}{\partial S}\right)_P, \qquad V = \left(\frac{\partial H}{\partial P}\right)_S$$

**2단계**: $H$의 혼합 편미분 교환 조건을 적용한다.

$$\frac{\partial^2 H}{\partial P \partial S} = \frac{\partial^2 H}{\partial S \partial P}$$

좌변: $\frac{\partial}{\partial P}\left(\frac{\partial H}{\partial S}\right)_P = \left(\frac{\partial T}{\partial P}\right)_S$

우변: $\frac{\partial}{\partial S}\left(\frac{\partial H}{\partial P}\right)_S = \left(\frac{\partial V}{\partial S}\right)_P$

**3단계**: 따라서:

$$\boxed{\left(\frac{\partial T}{\partial P}\right)_S = \left(\frac{\partial V}{\partial S}\right)_P}$$

이 관계식은 예를 들어 단열 압축 시 온도 변화를 엔트로피-부피 관계로 연결한다. 물리적으로는 단열 압축에서의 온도 증가율과 등압 팽창에서의 부피-엔트로피 관계가 동일하다는 사실을 담고 있다. $\square$

</details>

---

<div align="center">

[◀ 이전: 자유에너지](./01-free-energy.md) · [📚 README](../README.md) · [다음: 평형과 최소화 ▶](./03-equilibrium-minimization.md)

</div>
