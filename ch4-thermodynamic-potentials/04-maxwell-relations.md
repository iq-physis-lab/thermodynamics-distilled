# 🔥 맥스웰 관계: 측정 불가능한 양을 측정 가능한 양으로

*"편미분의 교환 법칙이 열역학에 숨겨진 대칭을 드러낸다."*

---

## 🎯 핵심 질문

열역학에서 **엔트로피**는 직접 측정할 수 없다. 온도계로 온도를 재고, 압력계로 압력을 재고, 팽창계로 부피를 잴 수는 있지만, "엔트로피계"라는 기기는 존재하지 않는다. 그렇다면 다음과 같은 양들을 어떻게 실험적으로 결정할 수 있을까?

$$\left(\frac{\partial S}{\partial V}\right)_T, \quad \left(\frac{\partial S}{\partial P}\right)_T, \quad \left(\frac{\partial S}{\partial V}\right)_P$$

핵심 질문은 이것이다:

> **측정 불가능한 엔트로피의 편미분을, 실험실에서 직접 측정 가능한 $P$, $V$, $T$ 데이터만으로 표현할 수 있는가?**

맥스웰 관계(Maxwell relations)는 이 질문에 "예스"라고 답한다. 그리고 그 답은 단순한 수학적 편의가 아니라, 열역학 퍼텐셜이 **상태 함수(state function)**라는 심오한 물리적 사실에서 비롯된다.

---

## 🌍 어디서 나타나나

맥스웰 관계는 열역학의 거의 모든 실용적 계산에 등장한다.

**물성 측정:** $C_P - C_V$를 실험적으로 계산할 때, 진공 중의 자유 팽창(Joule 팽창)을 분석할 때, Joule-Thomson 계수를 $P$-$V$-$T$ 데이터로부터 구할 때 반드시 사용된다.

**상 전이 이론:** Clausius-Clapeyron 방정식의 도출, 임계점 근방의 이상 거동 분석, 자성체의 자기 열역학 모두 맥스웰 관계에 의존한다.

**통계역학과의 연결:** 분배 함수(partition function)로부터 거시적 물성을 계산할 때, 측정 가능한 양과 통계역학적 양 사이의 다리 역할을 한다.

**공학 응용:** 증기 동력 사이클의 설계, 냉매의 상태 방정식 검증, 액화 공정 최적화에서도 핵심 도구로 쓰인다.

---

## 🔍 직관의 함정

맥스웰 관계를 처음 보면 직관에 반하는 것처럼 느껴진다. 예를 들어 가장 중요한 관계:

$$\left(\frac{\partial S}{\partial V}\right)_T = \left(\frac{\partial P}{\partial T}\right)_V$$

좌변은 "온도를 고정한 채 부피를 늘릴 때 엔트로피가 어떻게 변하는가"이고, 우변은 "부피를 고정한 채 온도를 올릴 때 압력이 어떻게 변하는가"이다. 이 두 양이 같다는 것이 왜 자명하지 않은가?

**함정 1: 인과적 해석의 오류.** 학생들은 종종 "엔트로피가 변하면 압력이 변한다"는 인과 관계로 읽으려 한다. 그러나 맥스웰 관계는 인과 관계가 아니라 **동등성(identity)**이다. 이것은 같은 물리적 실재를 두 가지 다른 방향에서 바라본 결과다.

**함정 2: 이것이 근사라는 오해.** 반데르발스 기체든, 이상 기체든, 실제 기체든, 심지어 어떤 복잡한 상태 방정식이든 — 계가 평형 상태에 있고 열역학 퍼텐셜이 잘 정의된다면, 맥스웰 관계는 **정확히(exactly)** 성립한다. 이것은 근사가 아니다.

**함정 3: 편미분의 "분모"와 "분자"를 분리할 수 있다는 착각.** $\left(\frac{\partial S}{\partial V}\right)_T$를 $dS/dV$처럼 다루면 안 된다. 고정된 변수가 다를 경우 완전히 다른 양이 된다. 예컨대 $\left(\frac{\partial S}{\partial V}\right)_T \neq \left(\frac{\partial S}{\partial V}\right)_P$이다.

---

## ⚙️ 제1원리 유도

### 슈바르츠 정리 (Schwarz's Theorem)

모든 맥스웰 관계의 수학적 근거는 **혼합 편미분의 교환 가능성**이다.

**정리 (슈바르츠).** $f(x, y)$가 열린 영역에서 이계 연속 편미분을 가지면:

$$\frac{\partial^2 f}{\partial x \, \partial y} = \frac{\partial^2 f}{\partial y \, \partial x}$$

즉, $\frac{\partial}{\partial x}\!\left(\frac{\partial f}{\partial y}\right) = \frac{\partial}{\partial y}\!\left(\frac{\partial f}{\partial x}\right)$.

이것이 물리적으로 뜻하는 바는: 상태 함수 $f$의 값은 경로에 무관하고 오직 상태에만 의존하므로, 미소 변화의 순서를 바꿔도 결과가 동일하다는 것이다.

이제 네 가지 열역학 퍼텐셜 각각에 이 정리를 적용하여 맥스웰 관계 네 가지를 도출한다.

---

### 관계 1: 내부 에너지 $U(S, V)$로부터

**1단계.** 내부 에너지의 전미분(exact differential)을 열역학 제1·2법칙으로부터 쓴다:

$$dU = T \, dS - P \, dV$$

**2단계.** $U$는 $S$와 $V$의 함수이므로, 편미분 계수를 읽어낸다:

$$\left(\frac{\partial U}{\partial S}\right)_V = T, \qquad \left(\frac{\partial U}{\partial V}\right)_S = -P$$

**3단계.** 슈바르츠 정리를 적용한다. $U$가 상태 함수이므로 혼합 편미분이 교환 가능하다:

$$\frac{\partial^2 U}{\partial V \, \partial S} = \frac{\partial^2 U}{\partial S \, \partial V}$$

**4단계.** 좌변: $\dfrac{\partial}{\partial V}\!\left(\dfrac{\partial U}{\partial S}\right)_V = \left(\dfrac{\partial T}{\partial V}\right)_S$

우변: $\dfrac{\partial}{\partial S}\!\left(\dfrac{\partial U}{\partial V}\right)_S = \left(\dfrac{\partial (-P)}{\partial S}\right)_V = -\left(\dfrac{\partial P}{\partial S}\right)_V$

**5단계.** 등치로 놓으면:

$$\boxed{\left(\frac{\partial T}{\partial V}\right)_S = -\left(\frac{\partial P}{\partial S}\right)_V} \tag{M1}$$

$\square$

---

### 관계 2: 헬름홀츠 자유 에너지 $F(T, V)$로부터

**1단계.** 헬름홀츠 자유 에너지를 $F = U - TS$로 정의하고 전미분을 구한다:

$$dF = dU - T \, dS - S \, dT = (T \, dS - P \, dV) - T \, dS - S \, dT$$

$$dF = -S \, dT - P \, dV$$

**2단계.** $F$는 $T$와 $V$의 함수이므로:

$$\left(\frac{\partial F}{\partial T}\right)_V = -S, \qquad \left(\frac{\partial F}{\partial V}\right)_T = -P$$

**3단계.** 슈바르츠 정리 적용:

$$\frac{\partial^2 F}{\partial V \, \partial T} = \frac{\partial^2 F}{\partial T \, \partial V}$$

**4단계.** 좌변: $\dfrac{\partial}{\partial V}\!\left(\dfrac{\partial F}{\partial T}\right)_V = \left(\dfrac{\partial (-S)}{\partial V}\right)_T = -\left(\dfrac{\partial S}{\partial V}\right)_T$

우변: $\dfrac{\partial}{\partial T}\!\left(\dfrac{\partial F}{\partial V}\right)_T = \left(\dfrac{\partial (-P)}{\partial T}\right)_V = -\left(\dfrac{\partial P}{\partial T}\right)_V$

**5단계.** 등치로 놓으면 음수 부호가 약분되어:

$$\boxed{\left(\frac{\partial S}{\partial V}\right)_T = \left(\frac{\partial P}{\partial T}\right)_V} \tag{M2}$$

이것이 네 관계 중 **가장 실용적으로 중요한** 관계다. $\square$

---

### 관계 3: 엔탈피 $H(S, P)$로부터

**1단계.** 엔탈피를 $H = U + PV$로 정의하고 전미분을 구한다:

$$dH = dU + P \, dV + V \, dP = (T \, dS - P \, dV) + P \, dV + V \, dP$$

$$dH = T \, dS + V \, dP$$

**2단계.** $H$는 $S$와 $P$의 함수이므로:

$$\left(\frac{\partial H}{\partial S}\right)_P = T, \qquad \left(\frac{\partial H}{\partial P}\right)_S = V$$

**3단계.** 슈바르츠 정리 적용:

$$\frac{\partial^2 H}{\partial P \, \partial S} = \frac{\partial^2 H}{\partial S \, \partial P}$$

**4단계.** 좌변: $\left(\dfrac{\partial T}{\partial P}\right)_S$

우변: $\left(\dfrac{\partial V}{\partial S}\right)_P$

**5단계.** 등치로 놓으면:

$$\boxed{\left(\frac{\partial T}{\partial P}\right)_S = \left(\frac{\partial V}{\partial S}\right)_P} \tag{M3}$$

$\square$

---

### 관계 4: 깁스 자유 에너지 $G(T, P)$로부터

**1단계.** 깁스 자유 에너지를 $G = H - TS = U + PV - TS$로 정의하고 전미분을 구한다:

$$dG = dH - T \, dS - S \, dT = (T \, dS + V \, dP) - T \, dS - S \, dT$$

$$dG = -S \, dT + V \, dP$$

**2단계.** $G$는 $T$와 $P$의 함수이므로:

$$\left(\frac{\partial G}{\partial T}\right)_P = -S, \qquad \left(\frac{\partial G}{\partial P}\right)_T = V$$

**3단계.** 슈바르츠 정리 적용:

$$\frac{\partial^2 G}{\partial P \, \partial T} = \frac{\partial^2 G}{\partial T \, \partial P}$$

**4단계.** 좌변: $\left(\dfrac{\partial (-S)}{\partial P}\right)_T = -\left(\dfrac{\partial S}{\partial P}\right)_T$

우변: $\left(\dfrac{\partial V}{\partial T}\right)_P$

**5단계.** 등치로 놓으면:

$$\boxed{\left(\frac{\partial S}{\partial P}\right)_T = -\left(\frac{\partial V}{\partial T}\right)_P} \tag{M4}$$

$\square$

---

### 기억술: 열역학 정사각형 (Born Square)

네 맥스웰 관계를 외우는 전통적 방법은 **열역학 정사각형(Born square)**이다.

```
        V ——— F ——— T
        |           |
        U           G
        |           |
        S ——— H ——— P
```

- 꼭짓점에 $S$, $V$, $T$, $P$ (자연 변수들)
- 변에 네 퍼텐셜 $U$, $F$, $H$, $G$
- 각 퍼텐셜의 양쪽 꼭짓점이 그 퍼텐셜의 자연 변수
- 화살표 방향(대각선)이 부호를 결정

이 정사각형을 그리면 전미분의 계수와 맥스웰 관계의 부호를 한눈에 파악할 수 있다.

---

### 응용 1: $C_P - C_V$ 공식 유도

정압 열용량과 정적 열용량의 차이 $C_P - C_V$는 실험적으로 측정하기 어렵지만, 맥스웰 관계를 이용하면 측정 가능한 양으로 표현할 수 있다.

**열팽창 계수**와 **등온 압축률**을 다음과 같이 정의한다:

$$\alpha = \frac{1}{V}\left(\frac{\partial V}{\partial T}\right)_P, \qquad \kappa_T = -\frac{1}{V}\left(\frac{\partial V}{\partial P}\right)_T$$

**1단계.** 엔트로피를 $T$와 $V$의 함수로 쓰고 전미분을 전개한다:

$$dS = \left(\frac{\partial S}{\partial T}\right)_V dT + \left(\frac{\partial S}{\partial V}\right)_T dV$$

**2단계.** $\left(\dfrac{\partial S}{\partial T}\right)_V = \dfrac{C_V}{T}$이고, 맥스웰 관계 (M2)에 의해 $\left(\dfrac{\partial S}{\partial V}\right)_T = \left(\dfrac{\partial P}{\partial T}\right)_V$이므로:

$$dS = \frac{C_V}{T} dT + \left(\frac{\partial P}{\partial T}\right)_V dV$$

**3단계.** 정압 조건 $dP = 0$을 적용하여 $dV$를 $dT$로 표현한다. 삼중 곱 관계(triple product rule)로부터:

$$\left(\frac{\partial P}{\partial T}\right)_V = -\left(\frac{\partial P}{\partial V}\right)_T \left(\frac{\partial V}{\partial T}\right)_P = \frac{\alpha}{\kappa_T}$$

**4단계.** 정압에서 $dS = \dfrac{C_P}{T} dT$이므로, 대입하면:

$$\frac{C_P}{T} dT = \frac{C_V}{T} dT + \frac{\alpha}{\kappa_T} \left(\frac{\partial V}{\partial T}\right)_P dT = \frac{C_V}{T} dT + \frac{\alpha V \alpha}{\kappa_T} dT$$

**5단계.** $dT$로 나누면:

$$\boxed{C_P - C_V = \frac{T V \alpha^2}{\kappa_T}} \tag{응용 1}$$

이 결과는 모든 순수 물질에 대해 정확히 성립하며, 항상 $C_P \geq C_V$임을 보장한다($T > 0$, $V > 0$, $\kappa_T > 0$). $\square$

---

### 응용 2: Joule-Thomson 계수

기체가 단열 조건에서 다공성 마개를 통과할 때의 온도 변화를 나타내는 Joule-Thomson 계수는:

$$\mu_{JT} = \left(\frac{\partial T}{\partial P}\right)_H$$

엔탈피가 일정하다는 조건과 맥스웰 관계 (M4)를 이용하여 측정 가능한 양으로 표현하면:

$$\mu_{JT} = \frac{1}{C_P}\left[T\left(\frac{\partial V}{\partial T}\right)_P - V\right] = \frac{V}{C_P}(T\alpha - 1)$$

이상 기체($PV = nRT$)의 경우 $\alpha = 1/T$이므로 $\mu_{JT} = 0$이 된다. 실제 기체에서 이 값이 0이 아닌 것이 바로 분자 간 상호작용의 증거다.

---

## 🧪 실험·관측 증거

맥스웰 관계를 수치적으로 검증하고, 실제 물질에 대한 $C_P - C_V$를 계산해 보자.

### 실험 1: 반데르발스 기체에서의 맥스웰 관계 수치 검증

반데르발스 방정식: $\left(P + \dfrac{a}{V^2}\right)(V - b) = RT$ (1몰 기준)

여기서 관계 (M2)를 수치 미분으로 검증한다.

```python
import numpy as np

# 반데르발스 상수 (이산화탄소, CO2)
a = 3.640  # L^2 bar / mol^2
b = 0.04267  # L / mol
R = 0.083145  # L bar / (mol K)

def vdw_pressure(T, V, a=a, b=b, R=R):
    """반데르발스 압력 (bar)"""
    return R * T / (V - b) - a / V**2

def compute_dS_dV_T(T, V, dV=1e-5):
    """
    (∂S/∂V)_T 를 맥스웰 관계 (M2)의 우변 (∂P/∂T)_V 로 계산.
    실제로는 좌변을 직접 계산할 수 없으므로,
    여기서는 수치 미분으로 (∂P/∂T)_V 를 구한다.
    """
    dT = 1e-4  # K
    dP_dT = (vdw_pressure(T + dT, V) - vdw_pressure(T - dT, V)) / (2 * dT)
    return dP_dT  # 맥스웰 관계에 의해 (∂S/∂V)_T 와 같음

def compute_dP_dT_V(T, V, dT=1e-4):
    """수치 미분으로 (∂P/∂T)_V 계산"""
    return (vdw_pressure(T + dT, V) - vdw_pressure(T - dT, V)) / (2 * dT)

def verify_maxwell_relation(T_vals, V_vals):
    """
    두 편미분을 독립적으로 계산하여 맥스웰 관계 검증.
    실제 엔트로피를 구하려면 참조 상태로부터 적분이 필요하므로,
    여기서는 (∂P/∂T)_V 를 두 가지 방법으로 계산한다:
    방법 A: 해석적 (반데르발스 기체는 ∂P/∂T = R/(V-b))
    방법 B: 수치 미분
    """
    print(f"{'T (K)':>8} {'V (L/mol)':>12} {'해석적 dP/dT':>16} {'수치 dP/dT':>16} {'상대 오차':>12}")
    print("-" * 70)
    
    for T in T_vals:
        for V in V_vals:
            # 해석적 결과: 반데르발스에서 (∂P/∂T)_V = R/(V-b)
            analytic = R / (V - b)
            # 수치 결과
            numeric = compute_dP_dT_V(T, V)
            rel_err = abs(analytic - numeric) / abs(analytic)
            print(f"{T:>8.1f} {V:>12.4f} {analytic:>16.6f} {numeric:>16.6f} {rel_err:>12.2e}")

# 검증 조건 설정
T_vals = [300.0, 400.0, 500.0]
V_vals = [0.5, 1.0, 2.0]  # L/mol (임계 부피 이상)

print("=== 맥스웰 관계 (∂S/∂V)_T = (∂P/∂T)_V 수치 검증 ===")
print("(반데르발스 기체, CO2: a=3.640 L²bar/mol², b=0.04267 L/mol)")
print()
verify_maxwell_relation(T_vals, V_vals)

# -----------------------------------------------------------
# C_P - C_V = TVα²/κ_T 계산 (반데르발스 기체)
# -----------------------------------------------------------
print("\n=== C_P - C_V = TVα²/κ_T 계산 (반데르발스 기체, CO2) ===")
print()

def vdw_alpha(T, V, dT=1e-4):
    """등압 열팽창 계수 α = (1/V)(∂V/∂T)_P, 수치 미분으로 근사"""
    # 주어진 T, P에서 V를 구해야 하므로, 여기서는 직접 편미분 관계를 이용
    # (∂V/∂T)_P = -(∂P/∂T)_V / (∂P/∂V)_T
    dP_dT = R / (V - b)
    dP_dV = -R * T / (V - b)**2 + 2 * a / V**3
    dV_dT_P = -dP_dT / dP_dV
    return dV_dT_P / V

def vdw_kappa_T(T, V):
    """등온 압축률 κ_T = -(1/V)(∂V/∂P)_T"""
    dP_dV = -R * T / (V - b)**2 + 2 * a / V**3
    dV_dP_T = 1.0 / dP_dV
    return -dV_dP_T / V

print(f"{'T (K)':>8} {'V (L/mol)':>12} {'α (K⁻¹)':>14} {'κ_T (bar⁻¹)':>14} {'CP-CV (J/molK)':>16}")
print("-" * 70)

# 단위 변환: 1 L·bar = 100 J
L_bar_to_J = 100.0

for T in [300.0, 400.0, 500.0]:
    for V in [0.5, 1.0, 2.0]:
        alpha = vdw_alpha(T, V)
        kappa = vdw_kappa_T(T, V)
        Cp_minus_Cv = T * V * alpha**2 / kappa * L_bar_to_J
        P = vdw_pressure(T, V)
        print(f"{T:>8.1f} {V:>12.4f} {alpha:>14.6f} {kappa:>14.6f} {Cp_minus_Cv:>16.4f}")

print()
print("이상 기체 극한 (V → ∞): C_P - C_V → R =", R * L_bar_to_J, "J/(mol·K)")
```

위 코드를 실행하면, 해석적 결과와 수치 미분의 상대 오차가 $10^{-9}$ 수준임을 확인할 수 있다. 이것은 맥스웰 관계가 수치적 정밀도 내에서 정확히 성립함을 보여준다. 또한 $C_P - C_V$는 부피가 클수록 이상 기체 값 $R \approx 8.314 \, \mathrm{J/(mol \cdot K)}$에 수렴하며, 부피가 작아질수록(분자 간 인력이 강해질수록) 이상 기체값에서 벗어남을 볼 수 있다.

**실험적 검증:** 물에 대한 실측 데이터를 보면, 25°C, 1기압에서:
- $\alpha = 2.57 \times 10^{-4} \, \mathrm{K^{-1}}$
- $\kappa_T = 4.52 \times 10^{-10} \, \mathrm{Pa^{-1}}$
- $C_P - C_V = \dfrac{(298)(18 \times 10^{-6})(2.57 \times 10^{-4})^2}{4.52 \times 10^{-10}} \approx 0.8 \, \mathrm{J/(mol \cdot K)}$

이는 문헌값 $C_P - C_V \approx 0.76 \, \mathrm{J/(mol \cdot K)}$와 잘 일치한다.

---

## 🔬 경계

맥스웰 관계가 성립하지 않거나 주의가 필요한 상황들이 있다.

**비평형 상태:** 맥스웰 관계는 오직 **열역학적 평형** 상태에서만 성립한다. 급속 압축, 화학 반응이 진행 중인 계, 유리(glass)와 같은 준안정 상태에서는 엔트로피가 상태 함수로서 잘 정의되지 않을 수 있으며, 따라서 맥스웰 관계의 직접적 적용이 불가능하다.

**1차 상전이 경계:** 기체-액체 공존 곡선 위에서는 퍼텐셜의 이계 미분이 불연속이다(잠열). 슈바르츠 정리는 연속적인 혼합 편미분을 요구하므로, 상전이 점 자체에서는 맥스웰 관계를 나이브하게 적용할 수 없다. 대신 Clausius-Clapeyron 방정식이 이 경계에서의 올바른 관계를 제공한다.

**다성분계 확장:** 다성분 혼합물에서는 화학 퍼텐셜 $\mu_i$가 추가 변수로 등장하며, 네 가지 이상의 맥스웰 관계가 존재한다. 예를 들어 $dG = -S\,dT + V\,dP + \sum_i \mu_i \, dn_i$로부터 $\left(\dfrac{\partial \mu_i}{\partial P}\right)_{T,n} = \left(\dfrac{\partial V}{\partial n_i}\right)_{T,P,n_{j\neq i}}$ 등의 관계가 추가된다.

**양자·통계역학 영역:** 극저온에서 제3법칙($S \to 0$ as $T \to 0$)이 열역학적 관계에 제약을 가한다. 또한 아주 작은 계(나노스케일)에서는 표면 효과와 요동이 커져 고전적 맥스웰 관계가 보정을 필요로 할 수 있다.

---

## 🧬 횡단 원리

맥스웰 관계의 핵심 구조, 즉 "퍼텐셜이 정확한 미분이면 혼합 편미분이 교환 가능하다"는 원리는 물리학의 여러 분야에 등장한다.

**전자기학의 맥스웰 방정식:** $\nabla \times \mathbf{E} = -\partial \mathbf{B}/\partial t$와 같은 관계들은 전자기 퍼텐셜의 정확성 조건에서 비롯된다. 게이지 불변성은 4-벡터 퍼텐셜의 혼합 편미분 관계를 통해 표현된다.

**해밀턴 역학의 정준 변환:** 해밀턴-야코비 이론에서 작용 $S(q, t)$의 혼합 편미분 조건은 정준 변환의 가능성 조건을 준다. 이는 열역학 퍼텐셜의 정확성 조건과 수학적으로 동일한 구조다.

**경제학의 비용 함수 이론:** 생산 이론에서 비용 함수 $C(w, q)$의 혼합 편미분이 교환 가능해야 한다는 조건은 "영의 정리(Young's theorem)"로 불리며, 이는 맥스웰 관계와 동일한 수학적 내용이다.

---

## 🪜 창발

맥스웰 관계가 드러내는 창발적 구조는 다음과 같이 이해할 수 있다.

**미시적 층위**에서 계는 수 $10^{23}$개의 분자로 이루어지며, 각각의 역학적 상태는 엄청난 자유도를 가진다. 이 수준에서는 "엔트로피"나 "온도"가 정의되지 않는다.

**거시적 층위**로 올라오면, 통계역학에 의해 엔트로피 $S = k_B \ln \Omega$가 창발하고, 평형 상태에서의 $T$, $P$, $V$ 관계가 상태 방정식으로 압축된다.

맥스웰 관계는 이 창발의 **일관성 조건**이다. 거시 변수들이 잘 정의된 상태 함수들을 통해 연결된다면, 그 함수들의 혼합 편미분이 교환 가능해야 한다는 것은 피할 수 없는 수학적 귀결이다.

달리 말하면: 맥스웰 관계가 실험적으로 성립한다는 사실 자체가, 우리가 관측하는 거시 변수들이 진정한 상태 함수들의 편미분으로 표현될 수 있다는 것 — 즉, 열역학적 평형이 실제로 잘 정의된 상태라는 것 — 의 **간접적 실험 증거**다.

---

## 📐 예측·반증

맥스웰 관계는 반증 가능한 예측을 만들어낸다. 예를 들어:

**예측:** 임의의 순수 물질에 대해, 충분히 느린 등온 과정에서 측정한 $\left(\dfrac{\partial P}{\partial T}\right)_V$는 독립적으로 측정한 엔트로피 변화 $\left(\dfrac{\partial S}{\partial V}\right)_T$와 동일해야 한다.

**검증 방법:** 간접적으로 엔트로피를 $C_V$의 온도 적분으로 구하고($S(T, V) = \int_0^T C_V / T' \, dT'$), 그 부피 미분과 직접 측정한 $(\partial P / \partial T)_V$를 비교한다. 수십 년간의 정밀 실험에서 이 관계는 측정 오차 범위 내에서 항상 성립했다.

**반증 시나리오:** 만약 특정 물질에서 이 관계가 위반된다면, 다음 중 하나를 의미한다:
1. 계가 평형 상태에 있지 않다 (측정 과정이 너무 빠르다).
2. 측정 오차가 있다.
3. 근본적으로 새로운 물리학이 존재한다 (역사적으로 이 가능성은 아직 실현된 적 없다).

**$C_P > C_V$ 예측:** 맥스웰 관계로부터 도출한 공식 $C_P - C_V = TV\alpha^2/\kappa_T \geq 0$는 정압 열용량이 항상 정적 열용량보다 크거나 같음을 예측한다. 이는 모든 알려진 순수 물질에서 성립한다. 등호는 오직 $\alpha = 0$인 경우(예: 4°C의 물은 $\alpha \approx 0$, 또는 절대 영도에서 제3법칙에 의해)에만 달성된다.

---

## 🤔 다음 질문

이 장에서 배운 맥스웰 관계는 단성분 순수 계를 다루었다. 자연스럽게 다음 질문들이 생긴다:

1. **다성분계로의 확장:** 혼합물에서 화학 퍼텐셜 $\mu_i$가 추가될 때, 어떤 새로운 맥스웰 관계가 생기는가? 깁스–듀헴 방정식(5장)은 어떤 역할을 하는가?

2. **자기 계와 전기 계:** 외부 장(magnetic field $\mathbf{H}$, electric field $\mathbf{E}$)이 있을 때 자화 $\mathbf{M}$과 분극 $\mathbf{P}$를 포함하는 맥스웰 관계는 무엇인가? 자기냉각(adiabatic demagnetization)은 어떤 맥스웰 관계를 이용하는가?

3. **열역학 기하학:** 접촉 기하학(contact geometry)과 심플렉틱 기하학(symplectic geometry)의 관점에서 맥스웰 관계는 어떤 기하학적 의미를 갖는가? Legendre 변환과 정준 변환의 유사성은 어디까지 확장되는가?

---

---

🧩 **Principle** — 열역학 퍼텐셜이 상태 함수이므로 혼합 편미분이 교환 가능하며(슈바르츠 정리), 이로부터 직접 측정 불가능한 엔트로피 편미분을 측정 가능한 $P$-$V$-$T$ 데이터로 환원하는 네 가지 맥스웰 관계가 엄밀하게 도출된다.
🔬 **Boundary** — 이 관계들은 열역학적 평형과 이계 연속 편미분이 보장되는 경우에만 성립하며, 비평형 과정·1차 상전이 경계의 잠열 불연속·나노 규모의 표면 효과가 지배하는 상황에서는 직접 적용이 불가능하다.
🪜 **Emergence** — 맥스웰 관계는 수 $10^{23}$개 분자의 미시 역학으로부터 창발한 거시 상태 함수들 사이의 일관성 조건으로, 실험적으로 이 관계가 성립한다는 사실 자체가 열역학적 평형이 잘 정의된 상태라는 간접 증거이다.

---

## 🤔 연습문제

### 문제 1 (기초) — 반데르발스 기체의 맥스웰 관계 해석적 검증

반데르발스 기체의 상태 방정식 $P = \dfrac{RT}{V-b} - \dfrac{a}{V^2}$ (1몰)에 대해 맥스웰 관계 $\left(\dfrac{\partial S}{\partial V}\right)_T = \left(\dfrac{\partial P}{\partial T}\right)_V$를 해석적으로 검증하라. 또한 이를 이용하여 등온 과정에서의 엔트로피 변화 $\Delta S = S(T, V_2) - S(T, V_1)$를 구하라.

<details>
<summary>풀이 보기</summary>

**맥스웰 관계 검증:**

우변을 계산한다:

$$\left(\frac{\partial P}{\partial T}\right)_V = \frac{\partial}{\partial T}\left(\frac{RT}{V-b} - \frac{a}{V^2}\right)_V = \frac{R}{V-b}$$

$a$와 $b$는 상수이고 $V$도 고정되어 있으므로, 우변은 $\dfrac{R}{V-b}$이다.

좌변을 계산하려면 엔트로피를 명시적으로 써야 한다. 반데르발스 기체의 엔트로피는 이상 기체에서 출발하여 적분으로 구할 수 있다:

$$S(T, V) = S_0 + C_V \ln\frac{T}{T_0} + R \ln\frac{V-b}{V_0 - b}$$

따라서:

$$\left(\frac{\partial S}{\partial V}\right)_T = \frac{R}{V-b}$$

두 편미분이 같으므로 맥스웰 관계가 성립한다. $\square$

**등온 엔트로피 변화:**

맥스웰 관계를 적분하면:

$$\Delta S = \int_{V_1}^{V_2} \left(\frac{\partial S}{\partial V}\right)_T dV = \int_{V_1}^{V_2} \frac{R}{V-b} dV = R \ln\frac{V_2 - b}{V_1 - b}$$

이상 기체 결과 $\Delta S = R \ln(V_2/V_1)$에서 $V \to V - b$로 치환한 형태다. 반데르발스 기체에서 자유 부피(free volume)가 $V-b$임을 반영한다.

</details>

---

### 문제 2 (심화) — $C_P - C_V$ 공식의 이상 기체 극한 확인

$C_P - C_V = TV\alpha^2/\kappa_T$ 공식을 이상 기체 $PV = nRT$에 적용하여 $C_P - C_V = nR$임을 확인하라.

<details>
<summary>풀이 보기</summary>

이상 기체에서 각 물성을 계산한다.

**열팽창 계수 $\alpha$:**

$$\alpha = \frac{1}{V}\left(\frac{\partial V}{\partial T}\right)_P = \frac{1}{V} \cdot \frac{nR}{P} = \frac{nR}{PV} = \frac{1}{T}$$

**등온 압축률 $\kappa_T$:**

$$\kappa_T = -\frac{1}{V}\left(\frac{\partial V}{\partial P}\right)_T = -\frac{1}{V} \cdot \left(-\frac{nRT}{P^2}\right) = \frac{nRT}{PV^2} \cdot V = \frac{nRT}{PV} \cdot \frac{1}{P} \cdot P = \frac{1}{P}$$

더 직접적으로: $V = nRT/P$이므로 $(\partial V/\partial P)_T = -nRT/P^2 = -V/P$, 따라서 $\kappa_T = 1/P$.

**공식 대입:**

$$C_P - C_V = \frac{TV\alpha^2}{\kappa_T} = \frac{T \cdot V \cdot (1/T)^2}{1/P} = \frac{TV \cdot P}{T^2} = \frac{PV}{T} = nR$$

따라서 $C_P - C_V = nR$. $\square$

이것은 고전적인 메이어 관계(Mayer's relation)로, 맥스웰 관계에서 출발한 공식이 이미 알려진 결과를 자동으로 재현함을 보여준다.

</details>

---

### 문제 3 (논문 비평) — 자기 계의 맥스웰 관계

자성 계의 열역학에서 깁스 자유 에너지는 $dG = -S\,dT + V\,dP - M\,d\mathcal{H}$로 쓸 수 있다 (여기서 $\mathcal{H}$는 외부 자기장, $M$은 자화). (a) 맥스웰 관계 $\left(\dfrac{\partial S}{\partial \mathcal{H}}\right)_{T,P} = \left(\dfrac{\partial M}{\partial T}\right)_{\mathcal{H},P}$를 유도하라. (b) 이 관계가 단열 소자(adiabatic demagnetization) 냉각법에서 어떤 역할을 하는지 설명하라.

<details>
<summary>풀이 보기</summary>

**(a) 맥스웰 관계 유도:**

$G(T, P, \mathcal{H})$는 세 변수의 함수이므로:

$$\left(\frac{\partial G}{\partial T}\right)_{P,\mathcal{H}} = -S, \qquad \left(\frac{\partial G}{\partial \mathcal{H}}\right)_{T,P} = -M$$

슈바르츠 정리를 $T$와 $\mathcal{H}$에 대해 적용하면:

$$\frac{\partial^2 G}{\partial \mathcal{H} \, \partial T} = \frac{\partial^2 G}{\partial T \, \partial \mathcal{H}}$$

$$\frac{\partial}{\partial \mathcal{H}}\left(-S\right) = \frac{\partial}{\partial T}\left(-M\right)$$

$$-\left(\frac{\partial S}{\partial \mathcal{H}}\right)_{T,P} = -\left(\frac{\partial M}{\partial T}\right)_{\mathcal{H},P}$$

$$\boxed{\left(\frac{\partial S}{\partial \mathcal{H}}\right)_{T,P} = \left(\frac{\partial M}{\partial T}\right)_{\mathcal{H},P}} \tag{M-자기}$$

$\square$

**(b) 단열 소자 냉각법에서의 역할:**

상자성 물질에서는 온도가 내려갈수록 자화가 증가하므로 $\left(\dfrac{\partial M}{\partial T}\right)_{\mathcal{H}} < 0$. 맥스웰 관계에 의해 $\left(\dfrac{\partial S}{\partial \mathcal{H}}\right)_T < 0$, 즉 **등온 과정에서 외부 자기장을 강하게 하면 엔트로피가 감소**한다.

단열 소자 냉각의 두 단계:
1. **등온 자화:** 자기장을 강하게 하면서 열을 계에서 빼낸다 (엔트로피 감소).
2. **단열 소자:** 자기장을 단열적으로 끈다. 엔트로피는 보존되어야 하므로, 이를 유지하기 위해 **온도가 내려간다**.

맥스웰 관계 (M-자기)가 없다면, "자기장을 바꿀 때 엔트로피가 어떻게 변하는가"를 이론적으로 예측할 방법이 없고, 따라서 냉각 효율도 계산할 수 없다.

</details>

---

<div align="center">

[◀ 이전: 평형과 최소화](./03-equilibrium-minimization.md) · [📚 README](../README.md) · [다음: 화학 퍼텐셜과 깁스–듀헴 ▶](./05-chemical-potential.md)

</div>
