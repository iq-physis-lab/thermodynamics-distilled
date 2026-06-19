# 🔥 평형과 최소화: 자유에너지 변분 원리

*"자연은 언제나 가장 낮은 가능성의 산으로 굴러 내려간다."*

---

## 🎯 핵심 질문

열역학적 평형은 단순히 "아무것도 변하지 않는 상태"가 아니다. 그것은 어떤 **범함수(functional)가 정류점(stationary point)에 도달한 상태**다. 이 장에서 우리는 다음 질문들을 엄밀하게 답한다.

1. 고립계에서 평형은 엔트로피 $S$가 최대화되는 조건으로 표현된다. 왜 최대인가? 왜 최소가 아닌가?
2. 열욕조(heat bath)와 접촉한 계에서 같은 조건이 Helmholtz 자유에너지 $F$의 **최소화**로 바뀌는 이유는 무엇인가?
3. 압력도 고정되면 Gibbs 자유에너지 $G$가 최소화된다. 이 세 가지 원리는 서로 다른 원리인가, 아니면 하나의 원리의 다른 표현인가?
4. 고전역학에서 최소작용 원리 $\delta S_{\text{action}} = 0$이 운동방정식을 결정하듯, 열역학에서 $\delta \Phi = 0$이 평형 조건을 결정한다. 이 유사성은 단순한 수학적 우연인가, 아니면 더 깊은 구조를 반영하는가?

핵심 주장을 먼저 선언한다.

$$\boxed{\delta \Phi = 0, \quad \delta^2 \Phi > 0}$$

여기서 $\Phi$는 제약 조건에 따라 $-S$ (고립계), $F$ (등온·등적), $G$ (등온·등압) 중 하나다. 이것이 열역학 평형의 **통일된 변분 원리**다.

---

## 🌍 어디서 나타나나

이 원리는 물리·화학·생물·공학 전반에 등장한다.

**화학 반응 평형**: 반응 $\text{A} \rightleftharpoons \text{B}$에서 평형 조성은 $\Delta G = 0$, 즉 Gibbs 자유에너지가 반응 좌표에 대해 최솟값을 가지는 지점이다. 르샤틀리에 원리는 이 최솟값의 위치가 외부 조건 변화에 따라 이동하는 방식을 기술한다.

**상전이(phase transition)**: 얼음과 물이 공존하는 온도에서 두 상의 Gibbs 자유에너지가 같다: $G_{\text{ice}} = G_{\text{water}}$. 이는 $G$의 두 개의 극솟값이 동일한 높이를 가질 때 발생한다.

**스피노달 분해(spinodal decomposition)**: 이원 합금이나 고분자 혼합물에서 $\partial^2 G / \partial x^2 < 0$인 조건이 성립하면, 어떤 작은 조성 요동도 성장하여 계가 자발적으로 상분리된다. 이것은 $G$의 볼록성 위반이 초래하는 불안정성이다.

**생화학적 ATP 가수분해**: 세포에서 ATP $\to$ ADP + P$_i$ 반응의 $\Delta G \approx -54\ \text{kJ/mol}$ (세포 조건)는 단순히 "에너지를 방출한다"는 말이 아니라, 반응이 진행되는 방향으로 Gibbs 자유에너지가 감소한다는 것을 뜻한다.

**소재 과학**: 금속 합금의 석출 경화(precipitation hardening), 세라믹 소결(sintering), 반도체 박막 성장 — 모두 자유에너지 최소화가 공정의 방향과 최종 미세구조를 결정한다.

---

## 🔍 직관의 함정

**함정 1: "계는 에너지를 최소화한다"**

이것은 부분적으로만 옳다. 진공 속 고립된 단순 기계 시스템에서는 퍼텐셜에너지가 최소화된다. 그러나 열역학적 계에서는 에너지 최소화와 엔트로피 최대화가 **경쟁**한다. 자유에너지 $F = U - TS$는 이 경쟁의 결과물이다. 낮은 온도에서는 에너지 항 $U$가 우세하고, 높은 온도에서는 엔트로피 항 $TS$가 우세한다. 얼음이 녹는 현상은 엔트로피 항이 에너지 항을 이기는 것이다.

**함정 2: "평형에서 엔트로피는 항상 증가한다"**

엔트로피 증가는 **과정**에 대한 진술이지, 평형 상태 자체에 대한 진술이 아니다. 등온·등적 조건에서 Helmholtz 자유에너지 $F$가 최소화되는 평형에서, 계의 엔트로피 $S_{\text{system}}$은 오히려 감소할 수도 있다. 다만 환경의 엔트로피 증가가 그것을 보상한다. 전체 엔트로피 $S_{\text{total}} = S_{\text{system}} + S_{\text{env}}$가 최대화된다.

**함정 3: "$\delta F = 0$과 $\delta S = 0$은 다른 원리다"**

이 장의 핵심 유도는 이 둘이 **동일한 원리의 다른 표현**임을 보인다. 이것이 르장드르 변환의 물리적 의미다.

---

## ⚙️ 제1원리 유도

### 유도 1: 고립계 — 엔트로피 최대화

열역학 제2법칙의 정밀한 진술: 고립계에서 일어나는 모든 자발적 과정에서 엔트로피는 증가한다.

$$dS \geq 0 \quad \text{(고립계, 자발적 과정)}$$

**1단계.** 고립계를 두 부분계 1, 2로 나눈다. 전체 에너지 $U = U_1 + U_2$, 전체 부피 $V = V_1 + V_2$, 전체 입자수 $N = N_1 + N_2$는 각각 보존된다.

**2단계.** 전체 엔트로피:

$$S_{\text{total}} = S_1(U_1, V_1, N_1) + S_2(U_2, V_2, N_2)$$

**3단계.** 평형 조건 $dS_{\text{total}} = 0$을 에너지 이동 $dU_1 = -dU_2$, 부피 이동 $dV_1 = -dV_2$, 입자 이동 $dN_1 = -dN_2$에 대해 적용한다.

$$dS_{\text{total}} = \left(\frac{\partial S_1}{\partial U_1} - \frac{\partial S_2}{\partial U_2}\right)dU_1 + \left(\frac{\partial S_1}{\partial V_1} - \frac{\partial S_2}{\partial V_2}\right)dV_1 + \left(\frac{\partial S_1}{\partial N_1} - \frac{\partial S_2}{\partial N_2}\right)dN_1 = 0$$

**4단계.** 열역학적 정의 $\partial S/\partial U = 1/T$, $\partial S/\partial V = P/T$, $\partial S/\partial N = -\mu/T$를 사용하면:

$$\frac{1}{T_1} = \frac{1}{T_2}, \quad \frac{P_1}{T_1} = \frac{P_2}{T_2}, \quad \frac{\mu_1}{T_1} = \frac{\mu_2}{T_2}$$

즉 **$T_1 = T_2$, $P_1 = P_2$, $\mu_1 = \mu_2$** — 열적, 역학적, 화학적 평형 조건이 한꺼번에 나온다.

**5단계.** 안정성 조건: 이 정류점이 최댓값이어야 하므로 $d^2 S < 0$이 필요하다.

$$\frac{\partial^2 S}{\partial U^2} = -\frac{1}{T^2 C_V} < 0 \implies C_V > 0$$

열용량이 양수여야 한다는 것은 계가 열을 흡수하면 온도가 오르는 일반적인 물리적 사실이다. $\square$

---

### 유도 2: 등온·등적계 — Helmholtz 자유에너지 최소화

이제 **핵심 유도**다. 계(system)가 온도 $T_0$의 열욕조(environment)와 접촉하고 있으며, 부피는 고정($V = \text{const}$)되어 있다고 하자.

**1단계.** 전체 계(system + environment)는 고립계이므로:

$$dS_{\text{total}} = dS_{\text{sys}} + dS_{\text{env}} \geq 0$$

**2단계.** 환경은 매우 크다고 가정하므로, 계가 열 $\delta Q$를 흡수할 때 환경의 엔트로피 변화는:

$$dS_{\text{env}} = -\frac{\delta Q}{T_0}$$

(음의 부호: 계가 흡수하면 환경은 잃는다.)

**3단계.** 열역학 제1법칙 (등적이므로 일 $\delta W = 0$):

$$dU_{\text{sys}} = \delta Q$$

따라서:

$$dS_{\text{env}} = -\frac{dU_{\text{sys}}}{T_0}$$

**4단계.** 전체 엔트로피 조건에 대입:

$$dS_{\text{sys}} - \frac{dU_{\text{sys}}}{T_0} \geq 0$$

$$T_0 \, dS_{\text{sys}} - dU_{\text{sys}} \geq 0$$

$$-d(U_{\text{sys}} - T_0 S_{\text{sys}}) \geq 0$$

**5단계.** $T_0$는 상수(열욕조 온도)이고 평형에서 $T_{\text{sys}} = T_0 \equiv T$이므로, Helmholtz 자유에너지 $F \equiv U - TS$를 정의하면:

$$\boxed{dF \leq 0 \quad \text{(등온·등적, 자발적 과정)}}$$

즉 $F$는 자발적 과정에서 감소하고, **평형에서 최솟값**을 가진다.

**6단계.** 평형 조건은 $\delta F = 0$이고, 안정성 조건은 $\delta^2 F > 0$ (F의 볼록성).

$$\delta F = 0, \quad \delta^2 F > 0 \implies \frac{\partial^2 F}{\partial V^2}\bigg|_T > 0, \quad \frac{\partial^2 F}{\partial N^2}\bigg|_{T,V} > 0$$

이는 등온 압축률이 양수여야 한다는 역학적 안정성 조건과 같다. $\square$

---

### 유도 3: 등온·등압계 — Gibbs 자유에너지 최소화

이제 계가 온도 $T_0$의 열욕조와 압력 $P_0$의 일욕조(pressure reservoir) 양쪽과 모두 접촉한다.

**1단계.** 전체 엔트로피 조건:

$$dS_{\text{total}} = dS_{\text{sys}} + dS_{\text{env}} \geq 0$$

**2단계.** 환경에서의 엔트로피 변화. 이번에는 열 교환뿐 아니라 일도 교환된다.

$$dS_{\text{env}} = -\frac{\delta Q_{\text{env}}}{T_0}$$

계가 흡수하는 열: 계가 환경에 대해 $P_0 dV_{\text{sys}}$만큼의 일을 할 때,

$$\delta Q = dU_{\text{sys}} + P_0 \, dV_{\text{sys}}$$

따라서:

$$dS_{\text{env}} = -\frac{dU_{\text{sys}} + P_0 \, dV_{\text{sys}}}{T_0}$$

**3단계.** 전체 조건:

$$dS_{\text{sys}} - \frac{dU_{\text{sys}} + P_0 \, dV_{\text{sys}}}{T_0} \geq 0$$

$$-\frac{1}{T_0}\left(dU_{\text{sys}} + P_0 \, dV_{\text{sys}} - T_0 \, dS_{\text{sys}}\right) \geq 0$$

$$d(U_{\text{sys}} + P_0 V_{\text{sys}} - T_0 S_{\text{sys}}) \leq 0$$

**4단계.** 평형에서 $T_{\text{sys}} = T_0 = T$, $P_{\text{sys}} = P_0 = P$이므로, Gibbs 자유에너지 $G \equiv U + PV - TS = H - TS$를 정의하면:

$$\boxed{dG \leq 0 \quad \text{(등온·등압, 자발적 과정)}}$$

**5단계.** 안정성 조건:

$$\frac{\partial^2 G}{\partial P^2}\bigg|_T = -\frac{\partial V}{\partial P}\bigg|_T = V \kappa_T$$

여기서 $\kappa_T = -(1/V)(\partial V/\partial P)_T > 0$은 등온 압축률이다. 안정성은 $\partial^2 G/\partial P^2 < 0$인데, 이는 $G$가 $P$에 대해 오목(concave)임을 의미한다. (주의: $G$의 볼록성은 집약량(intensive variable)인 $P$, $T$에 대해서가 아니라, 크기량(extensive variable)에 대해 적용된다.) $\square$

---

### 유도 4: 통일된 변분 원리와 최소작용 원리와의 대응

고전역학에서 최소작용 원리는:

$$\delta S_{\text{action}} = \delta \int_{t_1}^{t_2} L(q, \dot{q}, t)\, dt = 0$$

이로부터 오일러-라그랑주 방정식 $\frac{d}{dt}\frac{\partial L}{\partial \dot{q}} - \frac{\partial L}{\partial q} = 0$이 도출된다. 라그랑지안 $L$은 작용 범함수의 피적분항으로, 시스템의 **시간 발전을 지배하는 범함수**다.

열역학에서 평형은 시간 발전의 최종 상태이므로, 대응 관계는 다음과 같다.

| 고전역학 | 열역학 |
|---|---|
| 작용 $S_{\text{action}}[q(t)]$ | 열역학 퍼텐셜 $\Phi[\xi]$ |
| 라그랑지안 $L$ | 자유에너지 밀도 |
| 운동방정식 | 평형 조건 |
| $\delta S_{\text{action}} = 0$ | $\delta \Phi = 0$ |
| 변분변수: 경로 $q(t)$ | 변분변수: 반응 좌표 $\xi$, 조성 $x_i$ |

**핵심 대응**: 역학에서 $\delta S_{\text{action}} = 0$은 **가능한 모든 경로 중에서 실제 경로를 선택**한다. 열역학에서 $\delta G = 0$은 **가능한 모든 조성(또는 반응 좌표 값) 중에서 실제 평형 상태를 선택**한다.

더 깊이: 비평형 열역학에서 Onsager의 최소 엔트로피 생성 원리, 그리고 정보 기하학에서의 측지선은 모두 이 변분 구조의 연장이다. 자유에너지는 역학의 작용처럼 계의 상태 공간에서 **퍼텐셜 지형(potential landscape)**을 정의하고, 계는 이 지형에서 가장 낮은 골짜기를 향해 흘러간다.

통일된 변분 원리를 제약 조건에 따라 정리하면:

$$\boxed{\delta \Phi = 0, \quad \delta^2 \Phi > 0}$$

$$\Phi = \begin{cases} -S(U, V, N) & \text{고립계: } U, V, N \text{ 고정} \\ F(T, V, N) = U - TS & \text{등온·등적: } T, V, N \text{ 고정} \\ G(T, P, N) = U + PV - TS & \text{등온·등압: } T, P, N \text{ 고정} \\ \Omega(T, V, \mu) = F - \mu N & \text{등온·등적·등화학퍼텐셜: } T, V, \mu \text{ 고정} \end{cases}$$

$\square$

---

### 유도 5: 화학 평형 조건

$r$개의 반응물과 생성물이 참여하는 화학 반응을 반응 좌표 $\xi$로 기술한다. 성분 $i$의 몰수 변화는:

$$dN_i = \nu_i \, d\xi$$

여기서 $\nu_i$는 화학양론 계수 (반응물은 음수, 생성물은 양수).

등온·등압 조건에서 $G$의 변화:

$$dG = \sum_i \mu_i \, dN_i = \left(\sum_i \nu_i \mu_i\right) d\xi \equiv \Delta_r G \, d\xi$$

평형 조건 $dG/d\xi = 0$:

$$\boxed{\Delta_r G \equiv \sum_i \nu_i \mu_i = 0}$$

이상 기체나 이상 용액에서 $\mu_i = \mu_i^\circ + RT \ln(a_i)$ ($a_i$는 활동도)를 대입하면:

$$\Delta_r G^\circ + RT \ln \prod_i a_i^{\nu_i} = 0$$

$$\prod_i a_i^{\nu_i} = K_{eq} = e^{-\Delta_r G^\circ / RT}$$

이것이 열역학적 평형 상수 $K_{eq}$의 유도다. $\square$

---

## 🧪 실험·관측 증거

### 실험 1: Gibbs 자유에너지 최소화의 수치 시뮬레이션

아래 파이썬 코드는 단순 화학 평형 $\text{A} \rightleftharpoons \text{B}$에서 반응 좌표 $\xi$에 따른 Gibbs 자유에너지 $G(\xi)$를 계산하고, `scipy.optimize.minimize`로 최솟값을 찾는다.

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import minimize_scalar

# ─────────────────────────────────────────────────
# 단순 화학 평형: A ⇌ B
# 초기 조건: n_A0 = 1 mol, n_B0 = 0 mol
# 표준 Gibbs 에너지 차이: ΔG° = μ_B° - μ_A°
# 반응 좌표: ξ ∈ [0, 1]  (0이면 순수 A, 1이면 순수 B)
# ─────────────────────────────────────────────────

R = 8.314        # J/(mol·K)
T = 298.15       # K (25°C)
RT = R * T

# 표준 화학 퍼텐셜 차이 (임의 단위: RT = 1로 정규화)
# 세 가지 경우: ΔG° < 0 (생성물 우세), ΔG° = 0 (대칭), ΔG° > 0 (반응물 우세)
delta_G_std_values = [-2 * RT, 0.0, +2 * RT]
labels = [r'$\Delta_r G^\circ = -2RT$ (생성물 우세)',
          r'$\Delta_r G^\circ = 0$ (대칭)',
          r'$\Delta_r G^\circ = +2RT$ (반응물 우세)']
colors = ['steelblue', 'forestgreen', 'tomato']

# 반응 좌표 격자 (ξ = 0에서 A만, ξ = 1에서 B만)
xi = np.linspace(1e-6, 1 - 1e-6, 500)

def gibbs(xi_val, dG_std):
    """
    총 Gibbs 자유에너지 계산 (이상 혼합물 가정).
    n_A = 1 - xi,  n_B = xi  (초기 n_A=1, n_B=0)
    n_total = 1  (일정)
    x_A = 1 - xi,  x_B = xi  (몰 분율)

    G = n_A * mu_A + n_B * mu_B
      = n_A*(mu_A° + RT*ln(x_A)) + n_B*(mu_B° + RT*ln(x_B))
      = (1-xi)*RT*ln(1-xi) + xi*(dG_std + RT*ln(xi))
      (mu_A°를 기준으로 설정: mu_A° = 0, mu_B° = dG_std)
    """
    n_A = 1.0 - xi_val
    n_B = xi_val
    mu_A = RT * np.log(n_A)                # mu_A° = 0 기준
    mu_B = dG_std + RT * np.log(n_B)      # mu_B° = dG_std
    return n_A * mu_A + n_B * mu_B

# 그림 설정
fig, axes = plt.subplots(1, 2, figsize=(12, 5))
fig.suptitle(r'화학 평형 A $\rightleftharpoons$ B: Gibbs 자유에너지 최소화',
             fontsize=14, fontweight='bold')

ax1, ax2 = axes

# ── 왼쪽 패널: G(ξ) 곡선과 최솟값 ──
equilibrium_xis = []
for dG_std, label, color in zip(delta_G_std_values, labels, colors):
    G_vals = np.array([gibbs(x, dG_std) for x in xi])
    G_vals_normalized = G_vals / RT          # RT 단위로 정규화

    # scipy로 최솟값 탐색
    result = minimize_scalar(lambda x: gibbs(x, dG_std),
                             bounds=(1e-6, 1 - 1e-6),
                             method='bounded')
    xi_eq = result.x
    G_eq = result.fun / RT
    equilibrium_xis.append(xi_eq)

    ax1.plot(xi, G_vals_normalized, color=color, lw=2, label=label)
    ax1.plot(xi_eq, G_eq, 'o', color=color, ms=9, zorder=5)
    ax1.axvline(xi_eq, color=color, ls='--', alpha=0.4, lw=1)

ax1.set_xlabel(r'반응 좌표 $\xi$', fontsize=12)
ax1.set_ylabel(r'$G(\xi)\,/\,RT$', fontsize=12)
ax1.set_title(r'$G(\xi)$ 곡선과 평형점', fontsize=12)
ax1.legend(fontsize=9, loc='upper center')
ax1.grid(alpha=0.3)

# ── 오른쪽 패널: 평형 상수 K_eq vs ΔG° ──
dG_range = np.linspace(-5 * RT, 5 * RT, 300)
K_eq = np.exp(-dG_range / RT)
xi_eq_analytic = K_eq / (1 + K_eq)   # A⇌B에서 xi_eq = K/(1+K)

ax2.plot(dG_range / RT, xi_eq_analytic, 'k-', lw=2)
for dG_std, color in zip(delta_G_std_values, colors):
    K = np.exp(-dG_std / RT)
    xi_e = K / (1 + K)
    ax2.plot(dG_std / RT, xi_e, 'o', color=color, ms=10, zorder=5)

ax2.axhline(0.5, color='gray', ls=':', alpha=0.6, label=r'$\xi_{eq}=0.5$ (대칭점)')
ax2.axvline(0.0, color='gray', ls=':', alpha=0.6)
ax2.set_xlabel(r'$\Delta_r G^\circ\,/\,RT$', fontsize=12)
ax2.set_ylabel(r'평형 반응 좌표 $\xi_{eq}$', fontsize=12)
ax2.set_title(r'$\Delta_r G^\circ$에 따른 평형 조성', fontsize=12)
ax2.legend(fontsize=10)
ax2.grid(alpha=0.3)

plt.tight_layout()
plt.savefig('gibbs_minimization.png', dpi=150, bbox_inches='tight')
plt.show()

# ── 수치 검증: 해석해와 비교 ──
print("=" * 55)
print(f"{'ΔG°/RT':>10} | {'ξ_eq (수치)':>14} | {'ξ_eq (해석)':>14}")
print("-" * 55)
for dG_std, xi_num in zip(delta_G_std_values, equilibrium_xis):
    K = np.exp(-dG_std / RT)
    xi_analytic = K / (1 + K)
    print(f"{dG_std/RT:>10.2f} | {xi_num:>14.6f} | {xi_analytic:>14.6f}")
print("=" * 55)
print(f"\n평형 조건 확인: dG/dξ = Δ_r G = μ_B - μ_A = 0")
for dG_std, xi_num in zip(delta_G_std_values, equilibrium_xis):
    mu_A = RT * np.log(1 - xi_num)
    mu_B = dG_std + RT * np.log(xi_num)
    print(f"  ΔG°/RT={dG_std/RT:+.1f}: Δ_r G/RT = {(mu_B - mu_A)/RT:.2e}  (≈ 0 확인)")
```

**예상 출력**: `ΔG°/RT = -2.00`인 경우 $\xi_{eq} \approx 0.881$ (생성물이 88.1% 차지), `ΔG°/RT = 0`인 경우 $\xi_{eq} = 0.500$ (50:50 혼합), `ΔG°/RT = +2.00`인 경우 $\xi_{eq} \approx 0.119$. 수치해와 해석해 $\xi_{eq} = K_{eq}/(1+K_{eq})$의 일치가 확인된다.

### 실험 2: 이원 혼합물의 스피노달 분해 — Gibbs 볼록성 붕괴

이원 정칙 혼합물(regular solution)의 혼합 Gibbs 자유에너지:

$$\Delta G_{\text{mix}} = RT\left[x \ln x + (1-x)\ln(1-x)\right] + \Omega x(1-x)$$

여기서 $x$는 성분 1의 몰 분율, $\Omega$는 상호작용 매개변수. $\Omega > 2RT$이면 $\partial^2 \Delta G_{\text{mix}}/\partial x^2 < 0$인 영역이 존재하여 스피노달 분해가 발생한다. 이 조건은 $G$의 볼록성 조건 $\delta^2 G > 0$의 위반이다.

### 관측 증거: 르샤틀리에 원리

$\Delta_r G^\circ = -RT \ln K_{eq}$로부터 반트 호프(van 't Hoff) 방정식:

$$\frac{d \ln K_{eq}}{dT} = \frac{\Delta_r H^\circ}{RT^2}$$

발열 반응($\Delta_r H^\circ < 0$)에서는 온도 증가 시 $K_{eq}$가 감소 — 생성물이 줄어든다. 이것이 르샤틀리에 원리의 정량적 표현이다.

---

## 🔬 경계

이 변분 원리가 적용되지 않거나 수정되어야 하는 경우:

**경계 1: 비평형 정상 상태(NESS, Non-Equilibrium Steady State)**
살아있는 세포, 구동 화학 반응, 레이저 — 이런 계는 에너지 흐름이 지속되는 정상 상태에 있으며 $G$의 최솟값이 아니다. 비평형 열역학(Onsager, Prigogine)에서는 이를 최소 엔트로피 생성 원리로 기술하려 하지만, 이는 평형 변분 원리의 직접적인 일반화는 아니다.

**경계 2: 열역학적 한계 너머의 작은 계**
$N \sim 10$개의 분자로 이루어진 나노 계에서는 열역학적 한계(thermodynamic limit)가 성립하지 않는다. Gibbs 자유에너지의 볼록성, 르장드르 변환의 가역성 — 이 모든 것이 흔들린다. 대신 볼츠만 분포와 분배함수로 직접 계산해야 한다.

**경계 3: 장거리 상호작용**
중력이나 비차폐 쿨롱 상호작용이 지배하는 계에서는 열역학 퍼텐셜이 크기 변수에 대해 볼록이 아닐 수 있다. 이런 계는 앙상블 비동등성(ensemble inequivalence)을 보이며, $F$를 최소화하는 것과 $S$를 최대화하는 것이 다른 답을 줄 수 있다.

**경계 4: 유리 전이(glass transition)**
유리는 $G$의 전역 최솟값이 아닌 **국소 최솟값(metastable state)**에 갇혀 있다. 변분 원리는 전역 평형을 기술하며, 준안정 상태나 경로 의존성은 별도 취급이 필요하다.

---

## 🧬 횡단 원리

**통계역학으로의 다리**: 볼츠만 분포 $p_i \propto e^{-\beta E_i}$에서 Helmholtz 자유에너지는:

$$F = -k_B T \ln Z, \quad Z = \sum_i e^{-\beta E_i}$$

$\delta F = 0$의 변분 원리는 미시 상태들의 확률 분포에 대한 변분으로 이어진다:

$$F = \langle E \rangle - TS = \langle E \rangle + k_B T \sum_i p_i \ln p_i$$

이것을 $\{p_i\}$에 대해 $\sum p_i = 1$ 제약 하에 최소화하면 정확히 볼츠만 분포가 나온다. 즉 **볼츠만 분포는 Helmholtz 자유에너지를 최소화하는 확률 분포**다.

**정보 이론으로의 다리**: $-\sum p_i \ln p_i = S/k_B$는 Shannon 엔트로피와 같은 형태다. 최대 엔트로피 원리(Jaynes)는 열역학의 변분 원리를 베이즈 통계학의 최대 엔트로피 추론과 연결한다.

**장론으로의 다리**: 균일하지 않은 계(계면, 농도 기울기)에서 자유에너지는 밀도 범함수(density functional)로 일반화된다:

$$F[\rho(\mathbf{r})] = \int f[\rho(\mathbf{r}), \nabla\rho(\mathbf{r})] \, d^3r$$

이의 변분 $\delta F/\delta\rho = 0$이 평형 밀도 프로파일을 결정한다. 이것이 밀도범함수이론(DFT)과 Cahn-Hilliard 방정식의 출발점이다.

---

## 🪜 창발

낮은 수준(미시)에서 높은 수준(거시)으로 올라갈 때 변분 원리가 어떻게 창발하는가.

**미시 → 거시**: 해밀턴 역학은 시간 가역적이고 위상 공간 부피를 보존한다 (Liouville). 그런데 어떻게 비가역적 자유에너지 최소화가 창발하는가? 답은 **관측 가능한 거시 변수에 대한 투영(projection)**에 있다. 미시 자유도를 추적하지 않을 때, 관찰되지 않는 정보의 손실이 엔트로피 증가로 나타난다. 즉 $F$의 최소화는 미시 가역성과 거시 비가역성의 경계에서 창발한다.

**단일 분자 → 앙상블**: 단일 분자 실험(광족집게, AFM)에서 Jarzynski 등식 $\langle e^{-\beta W} \rangle = e^{-\beta \Delta F}$는 비평형 과정에서도 자유에너지 차이를 추출할 수 있음을 보인다. 이는 자유에너지 최소화가 앙상블 평균의 언어임을 확인한다 — 개별 사건은 제2법칙을 "위반"할 수 있으나 앙상블 평균은 항상 $\Delta F \leq \langle W \rangle$를 만족한다.

---

## 📐 예측·반증

이 이론에서 도출되는 **반증 가능한 예측**:

**예측 1**: 이원 이상 용액에서 $\partial^2 \Delta G_{\text{mix}}/\partial x^2 = 0$인 스피노달 선을 계산할 수 있다. 이 선 내부에서는 어떤 조성 요동도 성장해야 한다. 만약 실험에서 스피노달 선 내부의 균일 상이 무한정 안정하다면, 이 이론은 반증된다.

**예측 2**: $\Delta_r G^\circ = -RT \ln K_{eq}$ 관계는 다양한 온도, 압력, 용매 조건에서 독립적으로 측정된 $K_{eq}$와 $\Delta_r G^\circ$ 데이터로 검증된다. 어떤 반응에서라도 이 관계가 성립하지 않는다면, 이상 혼합물 가정이나 열역학 자체가 수정되어야 한다.

**예측 3**: Gibbs 자유에너지의 볼록성 $\partial^2 G/\partial \mu^2 < 0$ ($G$를 화학 퍼텐셜의 함수로 볼 때)으로부터 $(\partial N/\partial \mu)_{T,P} > 0$이 도출된다 — 화학 퍼텐셜이 높을수록 입자수가 많아진다. 이것의 위반은 음의 압축률을 의미하며, 기계적으로 불안정한 상태다. 실험에서 평형 상태에서 이런 상태가 관측된다면 이론이 반증된다.

---

## 🤔 다음 질문

이 장에서 다루지 않았지만 자연스럽게 이어지는 질문들:

1. **맥스웰 관계**: $F$와 $G$의 이계 혼합 편미분이 같다는 사실, $(\partial S/\partial V)_T = (\partial P/\partial T)_V$ 등은 어디서 오는가? 이것은 자유에너지의 정확성(exactness)에서 오는 수학적 항등식이다. → [다음 장]

2. **요동-소산 정리**: 평형 근방에서 요동의 크기는 자유에너지의 이계 도함수(볼록성)와 관련된다. $\langle (\Delta U)^2 \rangle = k_B T^2 C_V$. 이 관계는 어떻게 도출되는가?

3. **Legendre-Fenchel 변환**: 자유에너지가 볼록하지 않을 때 르장드르 변환은 어떻게 수정되는가? 이것이 상전이와 어떻게 연결되는가?

---

$$\boxed{\text{자유에너지 최소화} \equiv \text{전체 엔트로피 최대화} \equiv \delta\Phi = 0}$$

$$\boxed{\delta^2\Phi > 0 \iff \text{열역학적 안정성} \iff \text{퍼텐셜의 볼록성}}$$

$$\boxed{F \text{는 역학의 작용 } S_{\text{action}} \text{에 대응한다: 둘 다 변분 원리의 범함수다}}$$

---

🧩 **Principle** — 열역학 제2법칙으로부터, 고립계에서는 엔트로피가 최대화되고 등온·등적계에서는 $F$가, 등온·등압계에서는 $G$가 최소화되는 것이 모두 동일한 전체 엔트로피 최대화 원리의 다른 표현이다.
🔬 **Boundary** — 이 변분 원리는 열역학적 평형을 기술하며, 비평형 정상 상태(NESS)·나노 계·장거리 상호작용이 지배하는 계에서는 자유에너지의 볼록성과 전역 최솟값 개념 자체가 성립하지 않는다.
🪜 **Emergence** — 볼츠만 분포는 헬름홀츠 자유에너지를 확률 분포 $\{p_i\}$에 대해 최소화하는 분포로 창발하며, 이로부터 상전이·화학 평형·스피노달 분해 같은 집합적 현상이 모두 자유에너지 지형의 구조로 설명된다.

---

## 🤔 연습문제

### 문제 1 (기초)

반응 $\text{N}_2 + 3\text{H}_2 \rightleftharpoons 2\text{NH}_3$에서 $25\,^\circ\text{C}$의 표준 Gibbs 자유에너지 변화는 $\Delta_r G^\circ = -32.9\,\text{kJ/mol}$이다.

(a) 평형 상수 $K_p$를 계산하라.  
(b) 온도가 $500\,^\circ\text{C}$로 올라가면 ($\Delta_r H^\circ \approx -92\,\text{kJ/mol}$ 가정) 평형 상수는 어떻게 변하는가? 반트 호프 방정식을 적분하여 구하라.  
(c) 이 반응이 Haber 공정에서 고온 (400–500°C)을 사용함에도 불구하고 작동하는 이유를 자유에너지 관점에서 설명하라.

<details>
<summary>풀이 보기</summary>

**(a)** 평형 상수 계산:

$$\Delta_r G^\circ = -RT \ln K_p$$

$$K_p = \exp\!\left(-\frac{\Delta_r G^\circ}{RT}\right) = \exp\!\left(\frac{32900}{8.314 \times 298.15}\right) = \exp(13.27) \approx 5.9 \times 10^5$$

매우 큰 $K_p$는 $25\,^\circ\text{C}$에서 반응이 생성물 방향으로 강하게 진행됨을 나타낸다.

**(b)** 반트 호프 방정식 적분:

$$\frac{d\ln K_p}{dT} = \frac{\Delta_r H^\circ}{RT^2}$$

$\Delta_r H^\circ$가 온도에 무관하다고 가정하면:

$$\ln\frac{K_p(T_2)}{K_p(T_1)} = -\frac{\Delta_r H^\circ}{R}\left(\frac{1}{T_2} - \frac{1}{T_1}\right)$$

$T_1 = 298\,\text{K}$, $T_2 = 773\,\text{K}$:

$$\ln\frac{K_p(773)}{K_p(298)} = -\frac{-92000}{8.314}\left(\frac{1}{773} - \frac{1}{298}\right) = 11045 \times (-0.00207) \approx -22.9$$

$$K_p(773) = K_p(298) \times e^{-22.9} \approx 5.9 \times 10^5 \times 1.1 \times 10^{-10} \approx 6.5 \times 10^{-5}$$

발열 반응이므로 온도 증가는 $K_p$를 대폭 감소시킨다.

**(c)** 자유에너지 관점: $500\,^\circ\text{C}$에서 $K_p$가 매우 작아도 (평형 전환율이 낮아도), 반응 속도론적 이유(촉매가 필요한 활성화 에너지)로 저온에서는 반응이 너무 느리다. Haber 공정은 열역학(고압으로 $K_p$를 높임 — 르샤틀리에: 몰수 감소 방향)과 반응 속도론(고온으로 속도 증가)의 **절충점**을 찾는다. 고압은 $\Delta G^\circ$를 변화시키지는 않지만 (활동도를 통해) $Q < K_p$인 조건을 유지시켜 반응을 계속 진행시킨다.

</details>

---

### 문제 2 (심화)

2성분 이상 혼합물(ideal mixture)에서 혼합 Gibbs 자유에너지는:

$$\Delta G_{\text{mix}} = RT\left[x\ln x + (1-x)\ln(1-x)\right]$$

(a) $\partial^2 \Delta G_{\text{mix}}/\partial x^2 > 0$임을 모든 $x \in (0,1)$에서 증명하고, 이것의 물리적 의미를 설명하라.  
(b) 이제 정칙 혼합물(regular solution)에서 $\Delta G_{\text{mix}} = RT[x\ln x + (1-x)\ln(1-x)] + \Omega x(1-x)$라고 하자. 스피노달 분해가 시작되는 임계 조건 $\Omega_c$와 임계 조성 $x_c$를 구하라.  
(c) $\Omega = 3RT$일 때 스피노달 조성 범위를 수치적으로 구하라.

<details>
<summary>풀이 보기</summary>

**(a)** 이차 도함수:

$$\frac{\partial \Delta G_{\text{mix}}}{\partial x} = RT[\ln x - \ln(1-x)] = RT\ln\frac{x}{1-x}$$

$$\frac{\partial^2 \Delta G_{\text{mix}}}{\partial x^2} = RT\left[\frac{1}{x} + \frac{1}{1-x}\right] = \frac{RT}{x(1-x)} > 0 \quad \forall x \in (0,1)$$

물리적 의미: 이상 혼합물의 $G$는 항상 볼록이다. 즉 어떤 조성 요동도 $G$를 증가시키므로, 이상 혼합물은 전 조성 범위에서 안정하다. 혼합은 항상 자발적으로 일어난다.

**(b)** 정칙 혼합물의 이차 도함수:

$$\frac{\partial^2 \Delta G_{\text{mix}}}{\partial x^2} = \frac{RT}{x(1-x)} - 2\Omega$$

스피노달 조건 $\partial^2 \Delta G_{\text{mix}}/\partial x^2 = 0$:

$$\frac{RT}{x(1-x)} = 2\Omega$$

임계점에서는 $\partial^3 \Delta G/\partial x^3 = 0$도 동시에 성립. $\partial^3/\partial x^3 = RT(2x-1)/[x(1-x)]^2 = 0$이므로 $x_c = 1/2$.

임계 $\Omega$:

$$\frac{RT}{(1/2)(1/2)} = 2\Omega_c \implies \Omega_c = 2RT$$

**(c)** $\Omega = 3RT$일 때 스피노달 조건:

$$\frac{RT}{x(1-x)} = 2 \times 3RT = 6RT$$

$$x(1-x) = \frac{1}{6}$$

$$x^2 - x + \frac{1}{6} = 0 \implies x = \frac{1 \pm \sqrt{1 - 2/3}}{2} = \frac{1 \pm \sqrt{1/3}}{2}$$

$$x_{\text{spinodal}} = \frac{1 \pm 1/\sqrt{3}}{2} \approx 0.5 \pm 0.289$$

스피노달 범위: $x \in [0.211, 0.789]$. 이 범위 내의 조성에서는 어떤 작은 요동도 자발적으로 성장하여 상분리를 유발한다.

</details>

---

### 문제 3 (논문 비평)

Helmholtz 자유에너지의 볼록성과 안정성 조건의 물리적 의미를 논하라.

(a) $(\partial^2 F/\partial V^2)_T > 0$은 어떤 물리량의 양수 조건과 동치인지 보여라.  
(b) $(\partial^2 F/\partial T^2)_V \leq 0$임을 증명하고, 이것이 열용량과 어떻게 연결되는지 설명하라.  
(c) 만약 $(\partial^2 F/\partial V^2)_T = 0$이 된다면 무슨 일이 일어나는가? 반데르발스 기체의 맥락에서 설명하라.

<details>
<summary>풀이 보기</summary>

**(a)** $F = F(T, V, N)$에서:

$$\left(\frac{\partial F}{\partial V}\right)_T = -P$$

$$\left(\frac{\partial^2 F}{\partial V^2}\right)_T = -\left(\frac{\partial P}{\partial V}\right)_T = \frac{1}{V\kappa_T}$$

여기서 $\kappa_T = -(1/V)(\partial V/\partial P)_T$는 등온 압축률. 볼록성 조건:

$$\left(\frac{\partial^2 F}{\partial V^2}\right)_T > 0 \iff \kappa_T > 0$$

즉 압력이 증가할 때 부피가 줄어드는 일반적인 물리가 바로 볼록성 조건이다. 압축률이 음수면 계는 기계적으로 불안정하다.

**(b)** $(\partial F/\partial T)_V = -S$이므로:

$$\left(\frac{\partial^2 F}{\partial T^2}\right)_V = -\left(\frac{\partial S}{\partial T}\right)_V = -\frac{C_V}{T}$$

$C_V = T(\partial S/\partial T)_V > 0$ (열용량 양수 조건)이면:

$$\left(\frac{\partial^2 F}{\partial T^2}\right)_V = -\frac{C_V}{T} < 0$$

따라서 $F$는 $T$에 대해 오목이다. 이는 $G$가 $P$에 대해 오목인 것과 대응한다. ($F$와 $G$ 모두 강도 변수에 대해 오목이고, 크기 변수에 대해 볼록이다.)

**(c)** $(\partial^2 F/\partial V^2)_T = 0$은 $\kappa_T \to \infty$, 즉 등온 압축률이 발산함을 의미한다. 이것이 **스피노달 점**이다. 반데르발스 기체 $\left(P + a/V^2\right)(V-b) = RT$에서:

$$\left(\frac{\partial P}{\partial V}\right)_T = 0 \text{ (스피노달)}$$

임계점에서는 추가로 $(\partial^2 P/\partial V^2)_T = 0$. 스피노달 선 내부에서는 $(\partial P/\partial V)_T > 0$ — 압력이 증가하면 부피도 증가하는 비물리적 영역. 이 영역에서 $F$의 볼록성이 사라지고, 액체-기체 상전이가 맥스웰 등면적 구성(Maxwell equal-area construction)으로 기술된다.

</details>

---

<div align="center">

[◀ 이전: 르장드르 변환](./02-legendre-transform.md) · [📚 README](../README.md) · [다음: 맥스웰 관계 ▶](./04-maxwell-relations.md)

</div>
