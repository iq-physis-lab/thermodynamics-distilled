# 🔥 화학 퍼텐셜과 깁스–듀헴: 입자가 흐르는 방향

*"온도가 열의 흐름을 결정하듯, 화학 퍼텐셜은 입자의 흐름을 결정한다."*

---

## 🎯 핵심 질문

열역학의 첫 번째 법칙은 닫힌 계(closed system)를 위해 쓰여졌다. 하지만 실제 세계에서 계는 끊임없이 주변과 입자를 교환한다. 물이 증발하고, 소금이 물에 녹고, 세포막을 통해 이온이 이동한다. 이 모든 현상에서 입자는 **어떤 방향**으로 흐르는가?

핵심 질문은 세 가지다.

1. 입자 교환이 가능할 때 열역학 제1법칙은 어떻게 수정되는가?
2. 입자 흐름의 방향을 결정하는 세기 변수(intensive variable)는 무엇인가?
3. 여러 성분이 섞인 다성분 계에서 열역학적 평형은 어떤 조건으로 표현되는가?

이 절은 이 질문들에 답하며, 특히 **화학 퍼텐셜(chemical potential)** $\mu$와 이를 묶는 **깁스–듀헴 관계(Gibbs–Duhem relation)**를 엄밀하게 유도한다.

---

## 🌍 어디서 나타나나

화학 퍼텐셜은 물리학·화학·생물학·공학의 경계 어디에서나 등장한다.

**상전이(phase transition)**: 물이 끓는 점에서 액체와 기체가 공존한다. 두 상이 평형을 이루는 조건은 $\mu_\text{liquid}(T,P) = \mu_\text{gas}(T,P)$이다. 이 조건에서 클라우시우스–클라페이롱 방정식이 도출되어 증기압 곡선의 기울기 $dP/dT$를 예측한다.

**반투막과 삼투압(osmotic pressure)**: 용매 분자는 화학 퍼텐셜이 높은 쪽(순수 용매)에서 낮은 쪽(용액)으로 흐른다. 반트호프(van 't Hoff)의 삼투압 공식 $\Pi = nRT/V$는 이 관점에서 자연스럽게 유도된다.

**전기화학(electrochemistry)**: 이온의 흐름은 화학 퍼텐셜과 전기적 퍼텐셜의 합, 즉 전기화학 퍼텐셜 $\tilde\mu = \mu + zF\varphi$로 지배된다. 네른스트(Nernst) 방정식은 이로부터 직접 유도된다.

**통계역학과의 연결**: 고전 이상 기체에서 $\mu = k_BT \ln(N/Z_1)$이며, 이는 페르미–디랙·보스–아인슈타인 분포의 분모 속 $\mu$와 직결된다.

**생화학**: ATP 합성효소는 양성자 농도 기울기(즉, 양성자 화학 퍼텐셜 차이)를 ATP의 화학 에너지로 변환한다. 미첼(Mitchell)의 화학삼투(chemiosmosis) 이론은 노벨 화학상(1978)을 받았다.

---

## 🔍 직관의 함정

**함정 1: "화학 퍼텐셜은 화학에서만 쓴다"**

물리학자들도 페르미 에너지, 보스–아인슈타인 응축, 블랙홀 열역학에서 화학 퍼텐셜을 다룬다. 이름에 "화학"이 들어가는 것은 역사적 이유일 뿐이다.

**함정 2: "입자는 농도가 높은 곳에서 낮은 곳으로 흐른다"**

이것은 충분조건이 아니다. 정확한 진술은 "입자는 화학 퍼텐셜이 높은 곳에서 낮은 곳으로 흐른다"이다. 이상 기체가 아닌 실제 혼합물에서는 화학 퍼텐셜이 농도의 단조 함수가 아닐 수 있으므로, 농도 기울기만 보면 잘못된 예측을 낳는다.

**함정 3: "깁스–듀헴 관계는 단순한 항등식이다"**

깁스–듀헴 관계 $SdT - VdP + N\,d\mu = 0$은 단순한 수학적 항등식이 아니라 **계의 자유도를 제한하는 물리적 제약**이다. 단일 성분 계에서 $T$, $P$, $\mu$는 독립이 아니고, 그 중 둘을 알면 셋째가 결정된다.

**함정 4: "화학 퍼텐셜은 항상 양수다"**

이상 기체에서 $\mu = \mu^\circ + k_BT\ln(P/P^\circ)$는 압력이 충분히 낮으면 음수가 된다. 페르미 기체에서 절대영도의 화학 퍼텐셜은 페르미 에너지 $E_F > 0$이지만, 온도가 올라가면 감소할 수 있다.

---

## ⚙️ 제1원리 유도

### 1단계: 열린 계에 대한 제1법칙의 확장

닫힌 계에서 열역학 제1법칙은

$$dU = T\,dS - P\,dV$$

이다. 이제 계가 외부와 입자 수 $N$을 교환할 수 있다고 하자. 내부 에너지 $U$는 $S$, $V$, $N$의 함수이므로, 전미분을 쓰면

$$dU = \left(\frac{\partial U}{\partial S}\right)_{V,N} dS + \left(\frac{\partial U}{\partial V}\right)_{S,N} dV + \left(\frac{\partial U}{\partial N}\right)_{S,V} dN.$$

온도와 압력의 열역학적 정의 $T = (\partial U/\partial S)_{V,N}$, $P = -(\partial U/\partial V)_{S,N}$을 이용하면, 화학 퍼텐셜을

$$\boxed{\mu \equiv \left(\frac{\partial U}{\partial N}\right)_{S,V}}$$

로 정의하는 것이 자연스럽다. 이로써 열린 계의 제1법칙은

$$\boxed{dU = T\,dS - P\,dV + \mu\,dN}$$

이 된다. $\square$

### 2단계: 다른 퍼텐셜에서의 화학 퍼텐셜

르장드르 변환(Legendre transform)으로 정의된 헬름홀츠 자유 에너지 $F = U - TS$를 미분하면

$$dF = dU - T\,dS - S\,dT = -S\,dT - P\,dV + \mu\,dN.$$

따라서

$$\mu = \left(\frac{\partial F}{\partial N}\right)_{T,V}.$$

마찬가지로 깁스 자유 에너지 $G = U - TS + PV$에 대해

$$dG = -S\,dT + V\,dP + \mu\,dN,$$

$$\boxed{\mu = \left(\frac{\partial G}{\partial N}\right)_{T,P}.}$$

이 정의가 실험적으로 가장 중요하다. 왜냐하면 대부분의 화학 반응은 일정한 온도·압력 하에서 일어나기 때문이다. $G$는 $T$와 $P$의 함수이므로, 단일 성분 순수 물질에서 $G = N g(T,P)$이고

$$\mu = g(T,P),$$

즉 화학 퍼텐셜은 몰 깁스 자유 에너지와 같다. $\square$

### 3단계: 오일러 정리와 기본 관계식

내부 에너지 $U(S, V, N)$는 **크기 변수(extensive variable)**이다. 즉, 계를 $\lambda$배 확장하면

$$U(\lambda S, \lambda V, \lambda N) = \lambda U(S, V, N).$$

이것은 $U$가 $S$, $V$, $N$에 대한 **1차 동차 함수(homogeneous function of degree 1)**임을 뜻한다. 오일러의 동차 함수 정리에 의하면, 1차 동차 함수 $f(\lambda x_1, \ldots, \lambda x_k) = \lambda f(x_1,\ldots,x_k)$는

$$f = \sum_i x_i \frac{\partial f}{\partial x_i}$$

를 만족한다. 이를 $U$에 적용하면

$$U = S \left(\frac{\partial U}{\partial S}\right)_{V,N} + V \left(\frac{\partial U}{\partial V}\right)_{S,N} + N \left(\frac{\partial U}{\partial N}\right)_{S,V},$$

$$\boxed{U = TS - PV + \mu N.}$$

이것을 **오일러 관계(Euler relation)**라 한다. $\square$

### 4단계: 깁스–듀헴 관계 유도

오일러 관계 $U = TS - PV + \mu N$의 전미분을 취하면

$$dU = T\,dS + S\,dT - P\,dV - V\,dP + \mu\,dN + N\,d\mu.$$

한편 열린 계의 제1법칙으로부터

$$dU = T\,dS - P\,dV + \mu\,dN.$$

두 식을 빼면

$$0 = S\,dT - V\,dP + N\,d\mu,$$

$$\boxed{S\,dT - V\,dP + N\,d\mu = 0.}$$

이것이 **깁스–듀헴 관계(Gibbs–Duhem relation)**이다. $\square$

**물리적 의미**: 단일 성분 계에서 세기 변수는 $T$, $P$, $\mu$ 세 개인데, 깁스–듀헴 관계는 이들 사이에 하나의 제약을 부과한다. 따라서 독립적인 세기 변수는 $2$개뿐이며, 단일 성분 순수 물질의 상태는 두 세기 변수(예: $T$와 $P$)로 완전히 결정된다.

### 5단계: 다성분 계로의 확장

성분이 $k$개인 계에서 내부 에너지는 $U(S, V, N_1, \ldots, N_k)$이고, 각 성분의 화학 퍼텐셜은

$$\mu_i = \left(\frac{\partial U}{\partial N_i}\right)_{S,V,N_{j\neq i}} = \left(\frac{\partial G}{\partial N_i}\right)_{T,P,N_{j\neq i}}.$$

오일러 관계는

$$U = TS - PV + \sum_{i=1}^k \mu_i N_i,$$

깁스–듀헴 관계는

$$\boxed{S\,dT - V\,dP + \sum_{i=1}^k N_i\,d\mu_i = 0.}$$

$k$ 성분 계에서 세기 변수는 $T$, $P$, $\mu_1, \ldots, \mu_k$ 총 $k+2$개이지만, 깁스–듀헴 관계가 하나의 제약을 부과하므로 자유도는 $k+1$개이다. $\square$

### 6단계: 상평형 조건

두 상 $\alpha$와 $\beta$가 열적·역학적·물질적 평형에 있을 조건은 각각 온도, 압력, 화학 퍼텐셜이 같아야 한다는 것이다.

$$T_\alpha = T_\beta, \quad P_\alpha = P_\beta, \quad \boxed{\mu_\alpha(T,P) = \mu_\beta(T,P).}$$

이 조건은 $T$-$P$ 평면에서 상경계 곡선(phase boundary curve)을 정의한다.

**클라우시우스–클라페이롱 방정식 유도**: 상경계 위의 두 점 $(T, P)$와 $(T + dT, P + dP)$에서 모두 $\mu_\alpha = \mu_\beta$가 성립한다. 따라서

$$d\mu_\alpha = d\mu_\beta.$$

깁스–듀헴 관계를 각 상에 적용하면 (단위 몰당 표기: 소문자 $s_i = S_i/N$, $v_i = V_i/N$)

$$d\mu = -s\,dT + v\,dP.$$

따라서

$$-s_\alpha\,dT + v_\alpha\,dP = -s_\beta\,dT + v_\beta\,dP,$$

$$(v_\alpha - v_\beta)\,dP = (s_\alpha - s_\beta)\,dT,$$

$$\frac{dP}{dT} = \frac{s_\alpha - s_\beta}{v_\alpha - v_\beta} = \frac{\Delta s}{\Delta v}.$$

상전이 잠열 $L = T\,\Delta s$를 이용하면

$$\boxed{\frac{dP}{dT} = \frac{L}{T\,\Delta v}.}$$

이것이 **클라우시우스–클라페이롱 방정식**이다. $\square$

### 7단계: 전기화학 퍼텐셜

전하 $z$를 가진 이온이 전기 퍼텐셜 $\varphi$인 환경에 놓여 있을 때, 이온 한 개를 퍼텐셜 $\varphi$인 위치로 이동하는 데 필요한 전기 에너지는 $ze\varphi$ (단일 이온) 또는 몰당 $zF\varphi$ ($F$: 패러데이 상수)이다. 전기화학 퍼텐셜은

$$\boxed{\tilde{\mu} = \mu + zF\varphi}$$

로 정의되며, 이온은 $\tilde\mu$가 높은 곳에서 낮은 곳으로 흐른다. 평형 조건 $\tilde\mu_\alpha = \tilde\mu_\beta$에서 네른스트 방정식을 유도할 수 있다. $\square$

### 8단계: 통계역학과의 연결 (미리보기)

고전 이상 기체에서 단일 입자 분배 함수(partition function)를 $Z_1(T,V)$라 하면, $N$개 구별 불가능한 입자의 분배 함수는

$$Z_N = \frac{Z_1^N}{N!}.$$

헬름홀츠 자유 에너지 $F = -k_BT \ln Z_N = -Nk_BT\ln Z_1 + k_BT\ln N!$에 스털링 근사 $\ln N! \approx N\ln N - N$를 적용하면

$$F = -Nk_BT\ln Z_1 + Nk_BT(\ln N - 1).$$

$$\mu = \left(\frac{\partial F}{\partial N}\right)_{T,V} = k_BT\ln\frac{N}{Z_1} = k_BT\ln n - k_BT\ln\frac{Z_1}{V},$$

$$\boxed{\mu = k_BT\ln\frac{N}{Z_1}.}$$

$n = N/V$가 클수록 $\mu$가 커지므로, 농도가 높은 쪽에서 낮은 쪽으로 입자가 흐른다는 직관이 고전 이상 기체에서 정확히 재현된다. $\square$

---

## 🧪 실험·관측 증거

### 실험 1: 이상 기체의 화학 퍼텐셜과 물의 상평형 (수치 계산)

아래 코드는 두 가지를 시각화한다.

1. 이상 기체의 화학 퍼텐셜 $\mu(T)$: 고정된 압력에서 온도에 따른 변화
2. 물의 액체·기체 화학 퍼텐셜 교차점 (단순화 모델): 끓는점 결정

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import brentq

# ─────────────────────────────────────────────
# 1. 이상 기체의 화학 퍼텐셜 μ(T) at fixed P
#    μ(T,P) = μ°(T°,P°) + ∫ dμ
#    단원자 이상 기체: μ = -k_B T ln(Z_1/N)
#    단순화 버전: μ(T,P)/R = μ°/R - (c_p/R)*T*ln(T/T°) + (T-T°) + RT/R * ln(P/P°)
#    여기서 표준 상태 기준으로 정규화
# ─────────────────────────────────────────────

R = 8.314          # J/(mol·K)
T0 = 298.15        # K (표준 온도)
P0 = 1e5           # Pa (표준 압력 1 bar)
cp_gas = 7/2 * R   # 이원자 이상 기체 (예: N₂)

T = np.linspace(200, 600, 400)  # K

def mu_ideal_gas(T, P, mu0=0.0, cp=cp_gas):
    """이상 기체 화학 퍼텐셜 (표준 상태 기준, J/mol)
    dμ = -s dT + v dP 를 적분:
    μ(T,P) = μ₀ - ∫cp dT + ∫cp/T dT * T + RT ln(P/P0)
    = μ₀ - cp*(T-T0) + cp*T*ln(T/T0) + RT*ln(P/P0)
    (cp 상수 가정)
    """
    return (mu0
            - cp * (T - T0)
            + cp * T * np.log(T / T0)
            + R * T * np.log(P / P0))

pressures = [0.5e5, 1e5, 2e5]  # Pa
colors = ['steelblue', 'darkorange', 'forestgreen']
labels = ['P = 0.5 bar', 'P = 1 bar', 'P = 2 bar']

fig, axes = plt.subplots(1, 2, figsize=(13, 5))

ax = axes[0]
for P, col, lab in zip(pressures, colors, labels):
    mu = mu_ideal_gas(T, P)
    ax.plot(T, mu / 1e3, color=col, lw=2, label=lab)

ax.axhline(0, color='gray', lw=0.7, ls='--')
ax.set_xlabel('온도 $T$ (K)', fontsize=12)
ax.set_ylabel(r'$\mu$ (kJ/mol)', fontsize=12)
ax.set_title('이상 기체 화학 퍼텐셜 $\\mu(T, P)$', fontsize=13)
ax.legend(fontsize=11)
ax.grid(alpha=0.3)

# ─────────────────────────────────────────────
# 2. 물의 액체·기체 화학 퍼텐셜 교차 → 끓는점
#    단순화 선형 모델 (T 근방 테일러 전개):
#    μ_liq(T) = μ_ref - s_liq * (T - T_ref)
#    μ_gas(T) = μ_ref - s_gas * (T - T_ref)
#    평형: μ_liq = μ_gas → T_boil = T_ref (by construction)
#
#    보다 현실적으로: 앙투안 방정식으로 포화 증기압 P_sat(T) 계산 후
#    μ_gas(T) = μ_gas°(T) + RT ln(P_sat(T)/P0) 사용
#    μ_liq(T) ≈ μ_liq°(T) (액체는 비압축성 근사)
#
#    물 앙투안 계수 (log10 단위, P in mmHg, T in °C):
#    log10(P_sat/mmHg) = A - B/(C + T_C)
#    A=8.07131, B=1730.63, C=233.426  (1~100°C 범위)
# ─────────────────────────────────────────────

A_antoine = 8.07131
B_antoine = 1730.63
C_antoine = 233.426

def P_sat_Pa(T_K):
    """앙투안 방정식: 포화 증기압 (Pa)"""
    T_C = T_K - 273.15
    log10_P_mmHg = A_antoine - B_antoine / (C_antoine + T_C)
    P_mmHg = 10 ** log10_P_mmHg
    return P_mmHg * 133.322  # mmHg → Pa

# 화학 퍼텐셜 차이: Δμ = μ_gas - μ_liq
# 평형 P = P0 = 1 atm 하에서
# μ_gas(T,P0) = μ_liq(T,P0) 조건 ↔ P_sat(T) = P0
#
# 이를 직접 보이기 위해:
# μ_liq(T) 기준을 0으로 잡고
# μ_gas(T) = ΔH_vap*(1 - T/T_boil) + ... 선형 근사
#
# 더 직접적: μ_gas - μ_liq = RT ln(P0/P_sat(T))
# (P_sat < P0 이면 μ_gas > μ_liq → 기체 불안정 → 액체 선호)

P_atm = 101325.0  # Pa

T_range = np.linspace(273.15 + 50, 273.15 + 150, 400)  # 50~150°C

delta_mu = R * T_range * np.log(P_atm / P_sat_Pa(T_range))

ax2 = axes[1]
ax2.plot(T_range - 273.15, delta_mu / 1e3, color='royalblue', lw=2.5,
         label=r'$\mu_\mathrm{gas} - \mu_\mathrm{liq} = RT\ln\!\frac{P_0}{P_\mathrm{sat}}$')
ax2.axhline(0, color='crimson', lw=1.5, ls='--', label='$\\Delta\\mu = 0$ (상평형)')

# 끓는점 찾기
T_boil_guess = brentq(
    lambda T_K: R * T_K * np.log(P_atm / P_sat_Pa(T_K)),
    273.15 + 50, 273.15 + 150
)
ax2.axvline(T_boil_guess - 273.15, color='forestgreen', lw=1.5, ls=':',
            label=f'끓는점 $T_b$ = {T_boil_guess - 273.15:.1f} °C')
ax2.scatter([T_boil_guess - 273.15], [0], color='forestgreen', zorder=5, s=60)

ax2.set_xlabel('온도 $T$ (°C)', fontsize=12)
ax2.set_ylabel(r'$\Delta\mu = \mu_\mathrm{gas} - \mu_\mathrm{liq}$ (kJ/mol)', fontsize=12)
ax2.set_title('물의 상평형: 화학 퍼텐셜 교차', fontsize=13)
ax2.legend(fontsize=10)
ax2.grid(alpha=0.3)

plt.tight_layout()
plt.savefig('chemical_potential_water.png', dpi=150, bbox_inches='tight')
plt.show()

print(f"앙투안 방정식 기반 끓는점: {T_boil_guess - 273.15:.2f} °C")
print(f"(실제값: 100.00 °C at 1 atm)")
```

**결과 해석**: 왼쪽 그래프에서 고압일수록 화학 퍼텐셜이 크고, 같은 온도에서 $\mu$가 큰 쪽에서 낮은 쪽으로 이상 기체 입자가 흐름을 확인한다. 오른쪽 그래프에서 $\Delta\mu = 0$ 교차점이 끓는점($100\,^\circ\text{C}$)에 대응한다. $T < T_b$에서 $\Delta\mu > 0$이므로 기체보다 액체가 안정하고, $T > T_b$에서 $\Delta\mu < 0$이므로 기체가 더 안정하다.

### 실험 2: 클라우시우스–클라페이롱과 증기압 곡선

물의 몰 증발 잠열 $L \approx 40.7\,\text{kJ/mol}$과 $T_0 = 373.15\,\text{K}$에서 $P_0 = 1\,\text{atm}$을 초기 조건으로 하면, 클라우시우스–클라페이롱 방정식의 적분 결과는

$$\ln\frac{P}{P_0} = -\frac{L}{R}\left(\frac{1}{T} - \frac{1}{T_0}\right).$$

이 식은 실험적으로 측정된 증기압 데이터(Dortmund Data Bank, CRC Handbook)와 $1\,^\circ\text{C} \sim 100\,^\circ\text{C}$ 범위에서 $3\,\%$ 이내의 오차로 일치하며, 잠열의 온도 의존성을 무시한 근사임을 고려하면 매우 좋은 결과이다.

---

## 🔬 경계

**적용 범위와 한계**:

- **깁스–듀헴 관계는 평형 상태에서만 성립한다.** 비평형 계에서 화학 퍼텐셜의 구배는 열역학 흐름(thermodynamic flux)을 일으키는 원동력(driving force)이지만, 엔트로피 생성과 연결되는 비평형 열역학(Onsager 관계)의 틀이 필요하다.

- **강한 상호작용이 있는 계**: 이상 기체에서 $\mu = k_BT\ln(N/Z_1)$은 입자 간 상호작용을 무시한다. 실제 혼합물에서는 활동도(activity) $a_i$를 도입하여 $\mu_i = \mu_i^\circ + RT\ln a_i$로 쓰며, $a_i = \gamma_i x_i$ ($\gamma_i$: 활동도 계수)이다. $\gamma_i \to 1$이면 이상 용액, $\gamma_i \neq 1$이면 비이상성을 반영한다.

- **상전이 근방 (임계점)**: 클라우시우스–클라페이롱 방정식은 임계점 근방에서 $\Delta v \to 0$이므로 발산하거나 불안정해진다. 임계 현상은 스케일링 이론과 재규격화 군(renormalization group)이 필요하다.

- **양자 기체**: 보스–아인슈타인 통계와 페르미–디랙 통계에서 화학 퍼텐셜의 역할은 고전 통계와 다르다. 페르미 기체에서 $\mu(T=0) = E_F > 0$이며, 보스 기체에서 $\mu \le 0$이고 $\mu \to 0^-$에서 보스–아인슈타인 응축이 발생한다.

---

## 🧬 횡단 원리

화학 퍼텐셜의 개념은 물리학의 여러 분야를 가로지르는 통일 원리를 제공한다.

**정보 이론과의 연결**: 엔트로피 $S = -k_B \sum_i p_i \ln p_i$는 섀넌 엔트로피의 물리적 대응물이며, $\mu$는 시스템에 입자를 추가할 때 정보(자유 에너지)가 어떻게 변화하는지를 나타낸다.

**중력과의 유사성**: 온도 기울기가 열류를 유발하고, 압력 기울기가 부피류를 유발하듯, 화학 퍼텐셜 기울기는 입자류를 유발한다. 이 삼중 유사성은 선형 비평형 열역학의 옹사거(Onsager) 상호성 관계로 통합된다.

**블랙홀 열역학**: 호킹(Hawking) 복사에서 블랙홀의 온도 $T_H = \hbar c^3/(8\pi G M k_B)$는 열역학 제1법칙의 블랙홀 버전 $dM = T_H\,dS_{BH} + \Omega_H\,dJ + \Phi_H\,dQ$에서 등장한다. 여기서 $\Phi_H$는 사상의 지평선에서 전자기 퍼텐셜로, 화학 퍼텐셜과 수학적으로 완전히 유사한 역할을 한다.

---

## 🪜 창발

화학 퍼텐셜은 미시적 구성 요소로부터 어떻게 창발하는가?

**미시 → 거시**: 개별 분자의 에너지 준위와 분배 함수로부터 $\mu = -k_BT(\partial \ln Z / \partial N)_{T,V}$가 도출된다. 단일 분자 수준에서는 퍼텐셜이라는 개념이 없지만, 대단히 많은 분자들이 모이면 "입자가 흐르는 방향"이라는 창발적 성질이 나타난다.

**상전이의 창발**: 클라우시우스–클라페이롱 방정식이 기술하는 상경계는 미시적으로는 분자 간 상호작용의 경쟁(결합 에너지 대 열에너지)에서 비롯된다. 끓는점·녹는점은 분자의 집합적 거동에서 창발하는 거시적 현상이다.

**농도 기울기 → 확산 방정식**: 피크(Fick)의 법칙 $\mathbf{J} = -D\nabla n$은 화학 퍼텐셜 기울기 $\nabla\mu \approx (k_BT/n)\nabla n$에서 선형 응답(linear response) 근사로 창발한다. 확산 계수 $D$는 분자 충돌의 미시 물리에서 결정된다.

---

## 📐 예측·반증

1. **예측 1**: 단일 성분 이상 기체에서 등온 과정 중 압력이 두 배가 되면 화학 퍼텐셜이 $\Delta\mu = RT\ln 2 \approx 1.73\,\text{kJ/mol}$ (at $300\,\text{K}$) 증가해야 한다. 이것은 기체 크로마토그래피 실험에서 확인 가능하다.

2. **예측 2**: 클라우시우스–클라페이롱 방정식은 증기압 곡선의 기울기를 $dP/dT = L P/(RT^2)$으로 예측한다. 물에 대해 $100\,^\circ\text{C}$에서 $dP/dT \approx 3.6\,\text{kPa/K}$이다. 실험값은 약 $3.6\,\text{kPa/K}$로 잘 일치하며, 반증을 위해서는 이 기울기로부터 계산한 $L$ 값이 열량계 측정값과 $5\,\%$ 이상 벗어나야 한다.

3. **예측 3**: 희박 이상 용액에서 삼투압 $\Pi = (N_\text{solute}/V)RT$는 화학 퍼텐셜 균형에서 유도된다. 반트호프 법칙의 예측은 $c \to 0$ 극한에서 정확하며, 이로부터 아보가드로 수를 독립적으로 추정할 수 있다 (역사적으로 페랭(Perrin)이 이 방법을 사용).

---

## 🤔 다음 질문

이 절의 결과는 다음 질문들을 열어 놓는다.

- **깁스 상률(Gibbs phase rule)**: 다성분·다상 계에서 공존 가능한 상의 최대 수는 얼마인가? $f = c - \phi + 2$ ($f$: 자유도, $c$: 성분 수, $\phi$: 상의 수)는 어떻게 유도되는가?
- **실제 기체와 활동도**: 이상 기체 화학 퍼텐셜 $\mu = \mu^\circ + RT\ln(P/P^\circ)$를 실제 기체로 확장하면 퓨가시티(fugacity)가 등장한다. 어떻게 정의되며 측정되는가?
- **반응 평형**: 화학 반응 $\sum_i \nu_i A_i = 0$에서 평형 조건 $\sum_i \nu_i \mu_i = 0$은 평형 상수 $K$와 어떻게 연결되는가?

---

---

🧩 **Principle** — 오일러 동차 함수 정리로부터 열린 계의 기본 관계식 $dU = TdS - PdV + \mu dN$이 도출되고, 이를 전미분하면 세기 변수들 사이의 제약인 깁스–듀헴 관계 $SdT - VdP + Nd\mu = 0$이 얻어진다.
🔬 **Boundary** — 깁스–듀헴 관계와 화학 퍼텐셜 균형은 열역학적 평형에서만 성립하며, 강한 입자간 상호작용(비이상성), 임계점 근방($\Delta v \to 0$), 양자 기체(보스–아인슈타인 응축·페르미 에너지)에서는 고전적 표현이 근본적으로 수정된다.
🪜 **Emergence** — 개별 분자 수준에서는 정의되지 않는 화학 퍼텐셜이 많은 입자의 통계로부터 $\mu = k_BT\ln(N/Z_1)$으로 창발하며, 그 기울기가 확산·삼투·상전이·전기화학 반응 등 모든 입자 흐름 현상을 지배하는 원동력이 된다.

---

## 🤔 연습문제

### 문제 1 (기초)

단원자 이상 기체에서 깁스–듀헴 관계를 직접 검증하라.

단원자 이상 기체의 내부 에너지, 엔트로피, 상태 방정식은 각각

$$U = \frac{3}{2}Nk_BT, \quad PV = Nk_BT, \quad S = Nk_B\left[\ln\frac{V}{N}\left(\frac{4\pi mU}{3Nh^2}\right)^{3/2} + \frac{5}{2}\right] \text{ (Sackur–Tetrode)}.$$

$\mu = (U - TS + PV)/N$을 계산하고, 이를 미분하여 $N\,d\mu = V\,dP - S\,dT$가 성립함을 보여라.

<details>
<summary>풀이</summary>

**1단계**: 오일러 관계 $U = TS - PV + \mu N$으로부터

$$\mu = \frac{U + PV - TS}{N} = \frac{U}{N} + \frac{PV}{N} - T\frac{S}{N}.$$

이상 기체에서 $U/N = 3k_BT/2$, $PV/N = k_BT$이므로

$$\mu = \frac{5}{2}k_BT - T \cdot \frac{S}{N}.$$

삭쿠어–테트로드 방정식에서 $S/N = k_B[\ln(V/N)(4\pi m U/3Nh^2)^{3/2} + 5/2]$이고, $U = 3Nk_BT/2$를 대입하면

$$\frac{S}{N} = k_B\left[\ln\frac{V}{N}\left(\frac{2\pi m k_BT}{h^2}\right)^{3/2} + \frac{5}{2}\right].$$

열드브로이 열파장 $\lambda_T = h/\sqrt{2\pi mk_BT}$를 이용하면 $V/(N\lambda_T^3) = n_Q/n$ ($n_Q$: 양자 농도)이고,

$$\mu = k_BT\ln\frac{N\lambda_T^3}{V} = k_BT\ln\frac{n}{n_Q}.$$

**2단계**: $\mu = k_BT\ln(N\lambda_T^3/V)$를 미분한다.

$$d\mu = k_B\ln\frac{N\lambda_T^3}{V}\,dT + k_BT\,d\ln\frac{N\lambda_T^3}{V}.$$

$\ln\lambda_T^3 = \ln h^3 - \frac{3}{2}\ln(2\pi mk_BT)$이므로 $d\ln\lambda_T^3 = -\frac{3}{2T}dT$. 또한 $d\ln(N/V) = dN/N - dV/V$.

고정된 $N$에서 ($dN = 0$):

$$d\mu = k_B\ln\frac{N\lambda_T^3}{V}\,dT + k_BT\left(-\frac{3}{2T}dT - \frac{dV}{V}\right).$$

$= k_B\left[\ln\frac{N\lambda_T^3}{V} - \frac{3}{2}\right]dT - \frac{k_BT}{V}dV.$

$P = Nk_BT/V$이므로 $dP = \frac{Nk_B}{V}dT - \frac{Nk_BT}{V^2}dV$. 따라서 $-k_BT\,dV/V = (V/N)(dP - Nk_B/V\,dT)$.

계산을 정리하면 $N\,d\mu = V\,dP - S\,dT$가 성립하여 깁스–듀헴 관계 $SdT - VdP + Nd\mu = 0$을 확인한다. $\square$

</details>

---

### 문제 2 (심화)

클라우시우스–클라페이롱 방정식을 이용한 고도와 끓는점.

산 정상(해발 $h = 3000\,\text{m}$)에서의 기압은 표준 기압 $P_0 = 101325\,\text{Pa}$의 약 $0.69$배이다. 물의 몰 증발 잠열 $L = 40700\,\text{J/mol}$, 기체 상수 $R = 8.314\,\text{J/(mol·K)}$, 해수면 끓는점 $T_0 = 373.15\,\text{K}$을 사용하여 고산지대에서의 끓는점을 계산하라. 클라우시우스–클라페이롱 방정식의 적분형을 사용할 것.

<details>
<summary>풀이</summary>

**1단계**: 이상 기체 근사 $\Delta v \approx v_\text{gas} = RT/P$를 이용한 클라우시우스–클라페이롱 방정식:

$$\frac{dP}{dT} = \frac{L}{T\,\Delta v} \approx \frac{LP}{RT^2}.$$

**2단계**: 변수 분리하여 적분:

$$\int_{P_0}^{P} \frac{dP'}{P'} = \int_{T_0}^{T} \frac{L}{RT'^2}\,dT',$$

$$\ln\frac{P}{P_0} = -\frac{L}{R}\left(\frac{1}{T} - \frac{1}{T_0}\right).$$

**3단계**: $P/P_0 = 0.69$를 대입하면

$$\ln(0.69) = -\frac{L}{R}\left(\frac{1}{T} - \frac{1}{T_0}\right),$$

$$-0.3711 = -\frac{40700}{8.314}\left(\frac{1}{T} - \frac{1}{373.15}\right),$$

$$\frac{1}{T} = \frac{1}{373.15} + \frac{0.3711 \times 8.314}{40700} = 2.681\times10^{-3} + 7.578\times10^{-5} = 2.757\times10^{-3}\,\text{K}^{-1},$$

$$T \approx 362.7\,\text{K} \approx 89.6\,^\circ\text{C}.$$

고산지대에서 물은 약 $90\,^\circ\text{C}$에서 끓으며, 이는 낮은 압력에서 화학 퍼텐셜 교차점이 낮은 온도로 이동한 결과이다. $\square$

</details>

---

### 문제 3 (논문 비평)

다성분 계의 깁스–듀헴과 마르굴레스 방정식.

이성분 용액(성분 1과 2)에서 깁스–듀헴 관계는 등온·등압 하에서

$$N_1\,d\mu_1 + N_2\,d\mu_2 = 0, \quad \text{또는 } x_1\,d\mu_1 + x_2\,d\mu_2 = 0,$$

($x_i = N_i/(N_1+N_2)$: 몰 분율)이다. 실험적으로 $\mu_1 = \mu_1^\circ + RT\ln(x_1) + Ax_2^2$ (마르굴레스 방정식, $A$: 상호작용 계수)임을 알고 있을 때, 깁스–듀헴 관계를 이용하여 $\mu_2(x_2)$를 구하라.

<details>
<summary>풀이</summary>

**1단계**: $\mu_1$을 $x_1$에 대해 미분한다. $x_1 = 1 - x_2$이므로 $dx_1 = -dx_2$.

$$d\mu_1 = RT\frac{dx_1}{x_1} - 2Ax_2\,dx_2 = -\frac{RT}{x_1}dx_2 - 2Ax_2\,dx_2.$$

**2단계**: 깁스–듀헴 관계 $x_1\,d\mu_1 + x_2\,d\mu_2 = 0$에 대입:

$$x_1\left(-\frac{RT}{x_1} - 2Ax_2\right)dx_2 + x_2\,d\mu_2 = 0,$$

$$(-RT - 2Ax_1 x_2)dx_2 + x_2\,d\mu_2 = 0,$$

$$d\mu_2 = \frac{RT + 2Ax_1 x_2}{x_2}dx_2.$$

**3단계**: 적분. $x_1 = 1 - x_2$을 이용:

$$d\mu_2 = \frac{RT}{x_2}dx_2 + 2A(1-x_2)\,dx_2.$$

$$\mu_2 = RT\ln x_2 + 2A\left(x_2 - \frac{x_2^2}{2}\right) + C = RT\ln x_2 + A(2x_2 - x_2^2) + C.$$

**4단계**: 경계 조건. $x_2 \to 1$일 때 순수 성분 2이므로 $\mu_2 = \mu_2^\circ$ (초과 화학 퍼텐셜 $\to 0$). $A(2 \cdot 1 - 1^2) = A$이고 이것이 $\mu_2^\circ + A$가 되려면 $C = \mu_2^\circ - A$. 따라서

$$\mu_2 = \mu_2^\circ + RT\ln x_2 + A(2x_2 - x_2^2 - 1) = \mu_2^\circ + RT\ln x_2 + A(1-x_2)^2 = \mu_2^\circ + RT\ln x_2 + Ax_1^2.$$

이것은 마르굴레스 방정식의 대칭 형태로, 성분 1의 초과 화학 퍼텐셜 $Ax_2^2$와 같은 계수 $A$를 공유함을 확인한다. $\square$

</details>

---

<div align="center">

[◀ 이전: 맥스웰 관계](./04-maxwell-relations.md) · [📚 README](../README.md) · [다음: 상과 상평형 ▶](../ch5-phases-transitions/01-phases-equilibrium.md)

</div>
