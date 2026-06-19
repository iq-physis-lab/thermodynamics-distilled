# 🔥 단열·등온 과정: $PV$ 도표와 일의 기하학

*"$PV$ 도표의 곡선 아래 면적이 곧 일이다 — 이것은 은유가 아니라 정의이다."*

---

## 🎯 핵심 질문

기체를 팽창시키는 방법에는 여러 가지가 있다: 온도를 일정하게 유지하면서(등온), 열 교환 없이(단열), 압력을 일정하게(등압), 부피를 일정하게(등적). 이 과정들이 $PV$ 도표에서 서로 다른 곡선으로 나타나는 이유는 무엇이며, 왜 단열 팽창 곡선이 등온 팽창 곡선보다 더 가파른가?

> **핵심 질문: 등온 과정 $W = nRT\ln(V_2/V_1)$과 단열 조건 $PV^\gamma = $ const는 어떻게 유도되며, 닫힌 사이클의 $PV$ 도표 면적이 순 일과 같다는 것을 어떻게 증명하는가?**

답의 핵심: 등온 과정의 일은 $P = nRT/V$를 $V_1$부터 $V_2$까지 적분하여 구한다. 단열 조건 $PV^\gamma = $const는 $dU = -PdV$와 $U = C_V T$, $PV = nRT$를 결합한 미분방정식에서 유도된다. 닫힌 사이클 면적 = 순 일은 $W = \oint P\,dV$의 기하학적 해석이다.

---

## 🌍 어디서 나타나나

**카르노 기관**: 등온 팽창 → 단열 팽창 → 등온 압축 → 단열 압축의 4단계가 $PV$ 도표에서 카르노 사이클을 그린다. 그 면적이 순 일이며, 이것이 열효율의 출발점이다 (ch3).

**음속**: 음파는 너무 빠르게 진행하여 열 교환이 없다 — 단열 압축이다. $c = \sqrt{\gamma RT/M}$에서 $\gamma$가 등장하는 이유이다. (등온 가정 시 뉴턴의 음속 $c = \sqrt{RT/M}$보다 낮게 예측되어 실험과 맞지 않았다.)

**냉동 사이클**: 증기 압축 냉동기에서 압축기가 냉매를 단열 압축하고, 팽창 밸브에서 급격히 팽창(단열)하여 온도를 낮춘다. 이 사이클이 $PV$ 도표에서 일을 나타낸다.

**지구 맨틀 대류**: 맨틀 암석의 느린 대류는 준단열 과정에 가깝다. 단열 지수가 대류 안정성 조건을 결정한다.

**터보차저**: 공기를 단열 압축하면 온도가 상승한다. 인터쿨러는 이 압축 열을 제거하여 더 많은 공기를 밀어넣는다.

---

## 🔍 직관의 함정

**함정 1 — "단열 과정이 더 효율적이다"**: 단열 팽창에서 기체는 내부에너지를 써서 일을 하므로 온도가 내려간다. 등온 팽창에서는 열을 흡수하여 온도를 유지하면서 더 많은 일을 할 수 있다. 따라서 같은 부피 변화에서 등온 과정이 단열 과정보다 더 많은 일을 한다. "$PV$ 도표에서 등온 곡선이 단열 곡선보다 완만하므로 그 아래 면적이 더 크다"는 사실로 확인된다.

**함정 2 — "단열이면 온도 변화가 없다"**: 완전히 반대이다. 단열($Q=0$)이면 외부와 열 교환이 없으므로 기체가 일을 할 때 오직 내부에너지가 줄고 온도가 떨어진다. 온도가 일정한 것은 등온(isothermal)이다.

**함정 3 — "폴리트로픽 과정은 단순 일반화이다"**: $PV^n = $ const의 폴리트로픽 과정에서 $n = 0$ (등압), $n = 1$ (등온), $n = \gamma$ (단열), $n = \infty$ (등적)가 각각 나타난다. 이것들은 단순히 하나의 파라미터의 특수값이 아니라 서로 다른 물리 조건에서 나타나는 서로 다른 과정들이다. $n = \gamma$인 단열과 $n = 1$인 등온이 동시에 성립하려면 $\gamma = 1$이어야 하는데, 이는 이상기체에서 불가능하다 ($\gamma > 1$ 항상).

---

## ⚙️ 제1원리 유도

### 1단계: 등온 과정의 일

이상기체, 온도 $T$ 고정. 상태방정식 $PV = nRT$에서 $P = nRT/V$.

계가 $V_1$에서 $V_2$로 준정적으로 팽창할 때 한 일:

$$W_{\text{iso}} = \int_{V_1}^{V_2} P\,dV = \int_{V_1}^{V_2} \frac{nRT}{V}\,dV = nRT \int_{V_1}^{V_2} \frac{dV}{V}$$

$$\boxed{W_{\text{iso}} = nRT \ln\frac{V_2}{V_1}}$$

$V_2 > V_1$ (팽창)이면 $W > 0$. 등온에서 $\Delta U = 0$이므로 $Q = W$: 흡수한 열 전부를 일로 전환.

**대안 표현**: $P_1 V_1 = P_2 V_2 = nRT$를 이용하면:

$$W_{\text{iso}} = P_1 V_1 \ln\frac{V_2}{V_1} = P_1 V_1 \ln\frac{P_1}{P_2}$$

$\square$

### 2단계: 단열 조건 $PV^\gamma = $ const 유도

단열 준정적 과정: $\delta Q = 0$.

제1법칙: $dU = -P\,dV$. 이상기체에서 $dU = nC_V\,dT$:

$$nC_V\,dT = -P\,dV \quad \cdots (*)$$

이상기체 상태방정식 $PV = nRT$를 전미분:

$$P\,dV + V\,dP = nR\,dT \implies dT = \frac{P\,dV + V\,dP}{nR}$$

이것을 $(*)$에 대입:

$$nC_V \cdot \frac{P\,dV + V\,dP}{nR} = -P\,dV$$

$$C_V(P\,dV + V\,dP) = -R\cdot P\,dV$$

$$C_V P\,dV + C_V V\,dP = -RP\,dV$$

$$(C_V + R)P\,dV = -C_V V\,dP$$

마이어 관계 $C_P = C_V + R$를 사용:

$$C_P P\,dV = -C_V V\,dP$$

$$\frac{dP}{P} = -\frac{C_P}{C_V}\frac{dV}{V} = -\gamma\frac{dV}{V}$$

적분:

$$\ln P = -\gamma \ln V + \text{const}$$

$$\boxed{PV^\gamma = \text{const}}$$

$\square$

**대안 형태**: $TV^{\gamma-1} = \text{const}$와 $T^\gamma P^{1-\gamma} = \text{const}$도 $PV = nRT$와 결합하여 유도된다.

### 3단계: 단열 과정의 일

$PV^\gamma = P_1 V_1^\gamma \equiv K$이므로 $P = K/V^\gamma$:

$$W_{\text{ad}} = \int_{V_1}^{V_2} P\,dV = K\int_{V_1}^{V_2} V^{-\gamma}\,dV = K \cdot \frac{V^{1-\gamma}}{1-\gamma}\Bigg|_{V_1}^{V_2}$$

$$= \frac{K}{1-\gamma}(V_2^{1-\gamma} - V_1^{1-\gamma}) = \frac{P_2 V_2^\gamma \cdot V_2^{1-\gamma} - P_1 V_1^\gamma \cdot V_1^{1-\gamma}}{1-\gamma}$$

$$= \frac{P_2 V_2 - P_1 V_1}{1-\gamma} = \frac{nR(T_2 - T_1)}{1-\gamma}$$

마이어 관계와 $C_V = R/(\gamma - 1)$를 이용:

$$\boxed{W_{\text{ad}} = nC_V(T_1 - T_2) = -\Delta U}$$

단열이므로 $Q = 0 \implies W = -\Delta U$. 온도가 떨어지면($T_2 < T_1$) $W > 0$으로 기체가 일을 한다. $\square$

### 4단계: 폴리트로픽 과정의 일반화

$PV^n = $ const로 정의되는 폴리트로픽 과정에서:

$$W_{\text{poly}} = \frac{P_1 V_1 - P_2 V_2}{n - 1} = \frac{nR(T_1 - T_2)}{n - 1} \quad (n \neq 1)$$

특수 경우:
| $n$ | 과정 | $W$ |
|-----|------|-----|
| $0$ | 등압 ($P = $const) | $P(V_2 - V_1)$ |
| $1$ | 등온 | $nRT\ln(V_2/V_1)$ |
| $\gamma$ | 단열 | $nC_V(T_1 - T_2)$ |
| $\infty$ | 등적 | $0$ |

### 5단계: 닫힌 사이클 면적 = 순 일

닫힌 경로 $\mathcal{C}$를 따라 한 순 일:

$$W_{\text{net}} = \oint_{\mathcal{C}} P\,dV$$

**기하학적 의미**: 그린 정리에 의해 $\oint P\,dV$는 $PV$ 도표에서 닫힌 곡선이 둘러싸는 면적이다. 시계 반대 방향(팽창 시 위, 압축 시 아래) = $W_{\text{net}} > 0$ (열기관).

**증명**: $PV$ 도표에서 위 경로(팽창)의 일 $W_+$와 아래 경로(압축)의 일 $-W_-$의 차:

$$W_{\text{net}} = W_+ - W_- = \text{(위 경로 아래 면적)} - \text{(아래 경로 아래 면적)} = \text{(내부 면적)}$$

$\square$

---

## 🧪 실험·관측 증거

### 실험 1 — 등온·단열·폴리트로픽 과정의 $PV$ 도표

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.patches import FancyArrowPatch

R = 8.314
n = 1.0
gamma = 5/3  # 단원자 이상기체
T0 = 300.0   # K
V1 = 1e-3    # m^3
P1 = n * R * T0 / V1

V_range = np.linspace(V1, 4 * V1, 500)

# 각 과정의 P(V)
P_isothermal = n * R * T0 / V_range                  # 등온
P_adiabatic  = P1 * (V1 / V_range) ** gamma          # 단열
P_isobaric   = np.full_like(V_range, P1)              # 등압
# 폴리트로픽 n=1.2
n_poly = 1.2
P_poly12 = P1 * (V1 / V_range) ** n_poly

# 일 계산
def work_isothermal(V1, V2, T, n_mol=1.0):
    return n_mol * R * T * np.log(V2 / V1)

def work_adiabatic(V1, V2, P1, gamma):
    K = P1 * V1**gamma
    P2 = K / V2**gamma
    return (P1*V1 - P2*V2) / (gamma - 1)

def work_isobaric(P, V1, V2):
    return P * (V2 - V1)

V2 = 4 * V1
W_iso = work_isothermal(V1, V2, T0)
W_ad  = work_adiabatic(V1, V2, P1, gamma)
W_ip  = work_isobaric(P1, V1, V2)

print(f"V1 → 4V1 팽창 (단원자 이상기체, T₀={T0}K)")
print(f"{'과정':12s} {'W (J)':10s} {'비율 W/W_iso':12s}")
print(f"{'등온':12s} {W_iso:10.2f} {'1.000':12s}")
print(f"{'단열':12s} {W_ad:10.2f} {W_ad/W_iso:12.4f}")
print(f"{'등압':12s} {W_ip:10.2f} {W_ip/W_iso:12.4f}")
print(f"\n→ 등압 > 등온 > 단열 (팽창 일의 크기 순서)")

# 시각화
fig, axes = plt.subplots(1, 2, figsize=(13, 6))

# PV 도표
ax = axes[0]
ax.plot(V_range * 1e3, P_isothermal / 1e3, 'b-', linewidth=2,
        label=f'등온 ($T$=const), $W$={W_iso:.1f} J')
ax.plot(V_range * 1e3, P_adiabatic / 1e3, 'r-', linewidth=2,
        label=f'단열 ($PV^γ$=const), $W$={W_ad:.1f} J')
ax.plot(V_range * 1e3, P_isobaric / 1e3, 'g-', linewidth=2,
        label=f'등압 ($P$=const), $W$={W_ip:.1f} J')
ax.plot(V_range * 1e3, P_poly12 / 1e3, 'm--', linewidth=1.5,
        label=f'폴리트로픽 ($n$=1.2)')

ax.fill_between(V_range * 1e3, 0, P_isothermal / 1e3, alpha=0.1, color='blue')
ax.scatter([V1 * 1e3], [P1 / 1e3], color='black', s=100, zorder=6, label='시작점 A')

ax.set_xlabel('부피 V (L)', fontsize=12)
ax.set_ylabel('압력 P (kPa)', fontsize=12)
ax.set_title('$PV$ 도표: 다양한 열역학 과정\n(색칠 면적 = 등온 팽창 일)', fontsize=12)
ax.legend(fontsize=9, loc='upper right')
ax.set_xlim([0.8, 4.5])
ax.set_ylim([0, P1 / 1e3 * 1.1])
ax.grid(True, alpha=0.3)

# 카르노 사이클 (2개 등온 + 2개 단열)
ax2 = axes[1]
T_hot  = 400.0  # K
T_cold = 250.0  # K
VA = 0.8e-3  # m^3 (상태 A: T_hot, VA)
PA = n * R * T_hot / VA

# A → B: 등온 팽창 (T_hot)
VB = 2.0e-3
V_AB = np.linspace(VA, VB, 200)
P_AB = n * R * T_hot / V_AB

# B → C: 단열 팽창 (T_hot → T_cold)
# T_cold/T_hot = (VB/VC)^(γ-1) → VC = VB * (T_hot/T_cold)^(1/(γ-1))
VC = VB * (T_hot / T_cold) ** (1 / (gamma - 1))
PB = n * R * T_hot / VB
V_BC = np.linspace(VB, VC, 200)
K_BC = PB * VB**gamma
P_BC = K_BC / V_BC**gamma

# C → D: 등온 압축 (T_cold)
# TD와 동일 온도: T_cold = T_cold
# A → D의 단열 과정: VA/VD = (TC/T_hot)^(1/(γ-1))
VD = VA * (T_cold / T_hot) ** (1 / (gamma - 1))
V_CD = np.linspace(VC, VD, 200)
P_CD = n * R * T_cold / V_CD

# D → A: 단열 압축 (T_cold → T_hot)
PD = n * R * T_cold / VD
V_DA = np.linspace(VD, VA, 200)
K_DA = PD * VD**gamma
P_DA = K_DA / V_DA**gamma

all_V = np.concatenate([V_AB, V_BC, V_CD, V_DA]) * 1e3
all_P = np.concatenate([P_AB, P_BC, P_CD, P_DA]) / 1e3

ax2.plot(V_AB * 1e3, P_AB / 1e3, 'b-', linewidth=2, label=f'등온 팽창 ($T_H$={T_hot:.0f}K)')
ax2.plot(V_BC * 1e3, P_BC / 1e3, 'r-', linewidth=2, label='단열 팽창')
ax2.plot(V_CD * 1e3, P_CD / 1e3, 'g-', linewidth=2, label=f'등온 압축 ($T_C$={T_cold:.0f}K)')
ax2.plot(V_DA * 1e3, P_DA / 1e3, 'm-', linewidth=2, label='단열 압축')
ax2.fill(all_V, all_P, alpha=0.15, color='orange', label='순 일 (면적)')

# 꼭짓점 표시
for lbl, V, P_pt in [('A', VA, PA), ('B', VB, PB), ('C', VC, K_BC/VC**gamma),
                     ('D', VD, PD)]:
    ax2.scatter([V * 1e3], [P_pt / 1e3], color='black', s=80, zorder=6)
    ax2.annotate(lbl, (V * 1e3, P_pt / 1e3), textcoords='offset points',
                 xytext=(5, 5), fontsize=11, fontweight='bold')

# 일 계산
W_net_carnot = (P_AB[-1]*VB - P_AB[0]*VA) / 0  # 별도 계산
W_AB = n * R * T_hot * np.log(VB / VA)
W_BC = n * (gamma - 1) * R * (T_hot - T_cold) / (gamma - 1)  # nCv(T_hot-T_cold)
W_BC_exact = (PB*VB - K_BC/VC**gamma * VC) / (gamma - 1)
W_CD = n * R * T_cold * np.log(VD / VC)
W_DA_exact = (PD*VD - P_DA[-1]*VA) / (gamma - 1)
W_net = W_AB + W_BC_exact + W_CD + W_DA_exact

efficiency = W_net / (n * R * T_hot * np.log(VB / VA))
carnot_eff = 1 - T_cold / T_hot

ax2.set_xlabel('부피 V (L)', fontsize=12)
ax2.set_ylabel('압력 P (kPa)', fontsize=12)
ax2.set_title(f'카르노 사이클 ($T_H$={T_hot:.0f}K, $T_C$={T_cold:.0f}K)\n'
              f'순 일 = 면적 ≈ {W_net:.1f} J, 효율 ≈ {carnot_eff:.1%} (이론)', fontsize=11)
ax2.legend(fontsize=9, loc='upper right')
ax2.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('pv_diagram_processes.png', dpi=150, bbox_inches='tight')
plt.show()
```

**해석**: $PV$ 도표에서 (등압) > (등온) > (단열) 순서로 팽창 일이 크다. 단열 곡선이 등온 곡선보다 가파른 것은 $\gamma > 1$이기 때문이다. 카르노 사이클의 면적이 순 일과 같음을 수치적으로 확인할 수 있다.

### 실험 2 — 단열 지수 $\gamma$ 클레망-데조름(Clément-Desormes) 측정 시뮬레이션

```python
import numpy as np
from scipy.optimize import minimize_scalar

R = 8.314

# 클레망-데조름 방법: 단열 팽창 후 등적 재가열
# 1. 기체를 압력 P0+h1에서 출발 (h1 = 초과 압력 수두)
# 2. 단열 팽창하여 P0 (대기압)에서 멈춤
# 3. 등적으로 열 흡수 후 P0+h2로 상승
# γ = h1 / (h1 - h2)

def simulate_clement_desormes(gamma_true, n_trials=50, noise_std=0.002):
    """클레망-데조름 실험 시뮬레이션"""
    np.random.seed(99)
    h1_true = 0.100  # 초기 초과 압력 (m H2O 수두)

    # 이론: h2/h1 = 1 - 1/gamma
    h2_true = h1_true * (1 - 1/gamma_true)

    h1_meas = h1_true + np.random.normal(0, noise_std, n_trials)
    h2_meas = h2_true + np.random.normal(0, noise_std, n_trials)

    # γ = h1 / (h1 - h2)
    gamma_meas = h1_meas / (h1_meas - h2_meas)
    return gamma_meas

gases_gamma = {
    'Ar (단원자)': 5/3,
    'N₂ (이원자)': 7/5,
    'CO₂ (삼원자)': 1.289,
}

print("클레망-데조름 실험 시뮬레이션")
print(f"{'기체':18s} {'이론 γ':8s} {'측정 γ (평균±표준오차)':25s} {'오차%':8s}")
print("-" * 65)

for name, gamma_true in gases_gamma.items():
    gamma_meas = simulate_clement_desormes(gamma_true)
    mean_g = np.mean(gamma_meas)
    sem_g = np.std(gamma_meas) / np.sqrt(len(gamma_meas))
    error_pct = abs(mean_g - gamma_true) / gamma_true * 100
    print(f"{name:18s} {gamma_true:.4f}   {mean_g:.4f} ± {sem_g:.4f}            {error_pct:.2f}%")

# 음속으로 γ를 구하는 방법
print("\n음속을 이용한 γ 측정 (20°C, 공기)")
c_sound_exp = 343.2  # m/s (실험값)
T = 293.15  # K
M_air = 0.02897  # kg/mol (공기 몰질량)

# c = sqrt(γRT/M) → γ = c^2 * M / (RT)
gamma_from_sound = c_sound_exp**2 * M_air / (R * T)
print(f"측정 음속: {c_sound_exp} m/s")
print(f"γ = c²M/RT = {gamma_from_sound:.4f}")
print(f"이론값 (공기): {1.4:.4f}")
print(f"오차: {abs(gamma_from_sound - 1.4)/1.4*100:.2f}%")
```

**해석**: 클레망-데조름 방법은 단열 팽창과 등적 재가열의 압력 비율로 $\gamma$를 직접 측정한다. 음속 측정법도 $c = \sqrt{\gamma RT/M}$을 이용한 독립적인 $\gamma$ 결정 방법이다. 두 방법이 일치함이 단열 가정의 정당성을 지지한다.

---

## 🔬 경계

- **준정적 가정**: $W = \int P\,dV$는 준정적 과정에서만 엄밀하다. 급격한 팽창에서는 내부 압력이 균일하지 않아 외부 압력을 써야 한다: $W = \int P_{\text{ext}}\,dV$.
- **단열 가정의 실제성**: 완전한 단열은 불가능하다. 과정이 빠를수록(아디아바틱 과정의 시간 척도 << 열 확산 시간) 단열에 가깝다. 음파에서는 $\tau_{\text{acoustic}} \sim 10^{-4}$s, 열 확산 $\tau_{\text{thermal}} \sim 10^{-2}$s으로 단열 가정이 탁월하게 성립한다.
- **$\gamma$의 온도 의존성**: 진동 자유도의 온도 활성화로 $\gamma$는 고온에서 감소한다. 이원자 기체의 $\gamma$는 저온에서 $5/3$에 가깝고 고온에서 $9/7$에 가까워진다.
- **비가역 단열 과정**: 마찰 등이 있는 비가역 단열 과정에서는 $PV^\gamma = $ const가 성립하지 않는다. 실제 압축기의 효율은 등엔트로피(가역 단열) 과정과의 비교로 정의된다.

---

## 🧬 횡단 원리

**천체물리학**: 대류층이 있는 별에서 상승하는 플라즈마 덩어리는 단열 팽창하며 $\nabla_{\text{ad}} = (\partial \ln T / \partial \ln P)_{\text{ad}} = (\gamma-1)/\gamma$. 실제 온도 기울기가 이보다 크면 대류 불안정이 발생한다 (슈바르츠실트 기준).

**음향학**: 뉴턴이 음속을 $c = \sqrt{P/\rho}$ (등온 가정)로 계산했더니 실험보다 낮게 나왔다. 라플라스가 단열 압축($c = \sqrt{\gamma P/\rho}$)을 제안하여 해결했다. 이것이 1820년대의 중요한 열역학 논쟁이었다.

**공학 열역학**: 가스터빈, 제트 엔진, 로켓 엔진의 사이클 분석이 모두 단열-등온 과정의 조합이다. 효율 계산에 $PV^\gamma = $ const가 직접 등장한다.

---

## 🪜 창발

$PV$ 도표의 면적이 일이라는 사실은 미시적 충돌의 거시적 창발이다. 개별 분자가 벽에 충돌하는 미시 과정에서 거시적 압력 $P$와 부피 $V$가 창발하고, 그 곱의 적분 $\int P\,dV$가 창발적 기계적 일을 정의한다. 닫힌 사이클에서 분자들의 통계 평균 행동이 열을 일로 변환하는 거시 기관을 가능하게 한다.

---

## 📐 예측·반증

**예측 1**: 같은 두 상태 사이에서 등온 팽창 일 $W_{\text{iso}} = nRT\ln(V_2/V_1)$은 단열 팽창 일 $W_{\text{ad}} = nC_V(T_1 - T_2)$보다 항상 크다. 수치적으로: $V_2 = 2V_1$, $T = 300\,\mathrm{K}$, $\gamma = 5/3$에서 $W_{\text{iso}} = nRT\ln 2 \approx 1729n\,\mathrm{J}$, $T_2 = T_1/2^{\gamma-1} \approx 189\,\mathrm{K}$이므로 $W_{\text{ad}} = nC_V(300-189) = n \cdot \frac{3}{2}R \cdot 111 \approx 1385n\,\mathrm{J}$.

**예측 2**: 카르노 사이클의 $PV$ 면적은 $W_{\text{net}} = nR(T_H - T_C)\ln(V_B/V_A)$이고 카르노 효율 $\eta = 1 - T_C/T_H$을 만족해야 한다.

**반증 조건**: 단열 팽창에서 $PV^\gamma = $ const를 만족하지 않거나, 이상기체 등온 팽창에서 $W \neq nRT\ln(V_2/V_1)$가 측정 불확도를 벗어나 나온다면, 이상기체 모형이나 열역학 제1·2법칙이 재검토되어야 한다.

---

## 🤔 다음 질문

지금까지 $PV$ 도표와 일을 분석했다. 그런데 실험실이나 산업에서 대부분의 화학 반응과 물리 과정은 등압($P = $ const) 조건에서 일어난다. 이 경우에 에너지 변화를 어떻게 가장 편리하게 추적하는가?

→ **[다음: 엔탈피와 열화학 ▶](./05-enthalpy-thermochemistry.md)**

---

🧩 **Principle** — 등온: $W = nRT\ln(V_2/V_1)$. 단열: $PV^\gamma = $ const에서 $W = nC_V(T_1-T_2)$. 닫힌 $PV$ 사이클의 면적이 순 일이다. 이 세 결과 모두 $dU = \delta Q - P\,dV$와 이상기체 상태방정식의 직접 귀결이다.

🔬 **Boundary** — 단열 가정은 과정이 열 확산 시간보다 충분히 빠를 때만 유효하다. 준정적 가정($\delta W = P\,dV$)은 과정이 충분히 느릴 때만 유효하다. 이 두 요구 조건은 서로 모순처럼 보이지만, 음파처럼 "빠르지만 국소 평형을 유지하는" 과정에서 동시에 만족될 수 있다.

🪜 **Emergence** — $PV$ 도표는 수십억 개 분자의 통계적 행동을 단 두 축으로 압축한 창발적 표현이다. 면적이 일이라는 사실은 미시 충돌에서 거시 기계적 에너지로의 창발을 정확하게 기하학적으로 인코딩한다.

---

## 🤔 연습문제

### 문제 1 (기초)

이원자 이상기체($\gamma = 7/5$) 1몰이 $T_1 = 500\,\mathrm{K}$, $P_1 = 5\,\mathrm{atm}$에서 출발하여 $P_2 = 1\,\mathrm{atm}$까지 (a) 등온 팽창, (b) 단열 팽창한다. 각 경우의 최종 온도와 기체가 한 일을 구하라.

<details><summary>해설</summary>

초기 상태: $T_1 = 500\,\mathrm{K}$, $P_1 = 5 \times 101325 = 506625\,\mathrm{Pa}$, $V_1 = nRT_1/P_1 = (1)(8.314)(500)/506625 = 8.205 \times 10^{-3}\,\mathrm{m}^3$.

**(a) 등온 팽창**: $T_2 = T_1 = 500\,\mathrm{K}$. $V_2 = nRT_2/P_2 = (1)(8.314)(500)/101325 = 4.103 \times 10^{-2}\,\mathrm{m}^3$.

$$W_{\text{iso}} = nRT\ln\frac{V_2}{V_1} = (1)(8.314)(500)\ln\frac{4.103 \times 10^{-2}}{8.205 \times 10^{-3}}$$

$$= 4157 \times \ln 5 = 4157 \times 1.6094 = 6691\,\mathrm{J}$$

**(b) 단열 팽창**: $PV^\gamma = $ const. $T^\gamma P^{1-\gamma} = $ const에서:

$$T_2 = T_1 \left(\frac{P_2}{P_1}\right)^{(\gamma-1)/\gamma} = 500 \times \left(\frac{1}{5}\right)^{2/7}$$

$\ln(1/5)^{2/7} = -\frac{2}{7}\ln 5 = -\frac{2}{7}(1.6094) = -0.4598$, $e^{-0.4598} = 0.6313$.

$$T_2 = 500 \times 0.6313 = 315.6\,\mathrm{K}$$

$$W_{\text{ad}} = nC_V(T_1 - T_2) = (1)\left(\frac{5}{2}\times 8.314\right)(500 - 315.6)$$

$$= 20.785 \times 184.4 = 3832\,\mathrm{J}$$

등온이 단열보다 $6691 - 3832 = 2859\,\mathrm{J}$ 더 많은 일을 한다. $\square$

</details>

### 문제 2 (심화)

카르노 사이클에서 두 등온 과정의 일과 두 단열 과정의 일을 각각 계산하여, 순 일이 $W_{\text{net}} = nR(T_H - T_C)\ln(V_B/V_A)$임을 증명하라. ($T_H, T_C$: 고온·저온 열원 온도, $V_A, V_B$: 고온 등온 팽창의 시작·끝 부피)

<details><summary>해설</summary>

카르노 사이클의 네 상태: A$(T_H, V_A)$ → B$(T_H, V_B)$ → C$(T_C, V_C)$ → D$(T_C, V_D)$ → A.

**A→B (등온 팽창)**: $W_{AB} = nRT_H\ln(V_B/V_A)$

**B→C (단열 팽창)**: $T_H V_B^{\gamma-1} = T_C V_C^{\gamma-1}$ → $V_C/V_B = (T_H/T_C)^{1/(\gamma-1)}$. $W_{BC} = nC_V(T_H - T_C)$.

**C→D (등온 압축)**: $W_{CD} = nRT_C\ln(V_D/V_C) < 0$ (압축, $V_D < V_C$).

**D→A (단열 압축)**: $T_C V_D^{\gamma-1} = T_H V_A^{\gamma-1}$ → $V_D/V_A = (T_H/T_C)^{1/(\gamma-1)}$. $W_{DA} = nC_V(T_C - T_H) < 0$.

단열 과정 두 개의 합: $W_{BC} + W_{DA} = nC_V(T_H - T_C) + nC_V(T_C - T_H) = 0$.

등온 압축의 부피비: $V_D/V_C = V_A/V_B$ (두 단열 과정에서 $V_C/V_B = V_D/V_A$이므로).

따라서:

$$W_{CD} = nRT_C\ln\frac{V_D}{V_C} = nRT_C\ln\frac{V_A}{V_B} = -nRT_C\ln\frac{V_B}{V_A}$$

순 일:

$$W_{\text{net}} = W_{AB} + W_{CD} = nRT_H\ln\frac{V_B}{V_A} - nRT_C\ln\frac{V_B}{V_A}$$

$$= \boxed{nR(T_H - T_C)\ln\frac{V_B}{V_A}}$$

카르노 효율: $\eta = W_{\text{net}}/Q_{AB} = nR(T_H-T_C)\ln(V_B/V_A) / [nRT_H\ln(V_B/V_A)] = 1 - T_C/T_H$. $\square$

</details>

### 문제 3 (논문 비평)

한 논문이 "냉장 사이클에서 냉매의 단열 팽창 과정이 이상적으로 등엔트로피이므로 $PV^\gamma = $ const가 성립하고, 이 과정에서 외부에 일을 하지 않는다"고 주장한다. 이 주장의 물리적 오류를 분석하라.

<details><summary>해설</summary>

주장에는 두 가지 오류가 있다.

**오류 1: 냉매의 상변화 무시**: 냉동 사이클의 팽창 밸브에서 냉매는 단순 기체 팽창이 아니라 액체에서 기체로의 **상변화**를 수반하는 팽창이다. 상변화가 일어나는 과정에서는 $PV^\gamma = $ const가 성립하지 않는다 — 이것은 단상 이상기체에 대한 관계식이다. 실제 냉매(R-134a, CO₂ 등)는 팽창 밸브에서 기화(증발)하며 이 증발 잠열이 냉각 효과를 제공한다.

**오류 2: 팽창 밸브에서 일을 하지 않는다는 오해**: 팽창 밸브는 스로틀링(throttling) 과정으로, 등엔탈피($H = $ const) 과정이다. 이것은 $\delta W = 0$인 자유 팽창과 다르다. 스로틀링에서 $dH = 0$이지만 엔트로피는 증가하므로 등엔트로피가 아니다.

반면 팽창기(expander) 또는 터빈을 사용하는 경우에는 실제로 외부에 일을 하며 이것이 근사적으로 등엔트로피이다. 효율 높은 냉동 사이클에서 팽창 밸브 대신 팽창 터빈을 사용하면 이 일을 회수할 수 있다.

따라서 논문의 주장은 "팽창 밸브 = 등엔트로피 팽창"이라는 잘못된 전제 아래 이상기체 단열 방정식을 적용한 이중 오류를 범하고 있다. $\square$

</details>

---

<div align="center">

[◀ 이전: 이상기체](./03-ideal-gas.md) · [📚 README](../README.md) · [다음: 엔탈피와 열화학 ▶](./05-enthalpy-thermochemistry.md)

</div>
