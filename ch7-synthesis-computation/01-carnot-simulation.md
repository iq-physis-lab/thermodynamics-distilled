# 🔥 카르노 한계의 수치 검증: 오토·디젤 사이클 시뮬레이션

*"효율의 상한은 신뢰가 아니라 증명이 필요하다. 카르노는 추측하지 않았다 — 유도했다."*

---

## 🎯 핵심 질문

**왜 실제 열기관은 카르노 효율보다 항상 낮은가?**

카르노 효율 $\eta_C = 1 - T_c/T_h$ 는 단순히 "실험적 관측"이 아니다. 이것은 열역학 제2법칙의 필연적 귀결이다. 그렇다면 오토 사이클, 디젤 사이클 같은 구체적인 사이클은 왜 이 한계에 도달하지 못하는가? 단순히 "마찰이 있기 때문"이 아니다. 이상적인 (마찰 없는, 준정적) 오토·디젤 사이클조차 같은 온도 범위의 카르노 효율에 미치지 못한다. 그 이유를 제1원리부터 유도하고 수치 시뮬레이션으로 확인한다.

핵심 질문을 더 날카롭게 하면: **등엔트로피 압축·팽창과 등적·등압 열교환의 조합은 왜 카르노의 두 등온 과정보다 비효율적인가?**

---

## 🌍 어디서 나타나나

- **자동차 엔진**: 현대 가솔린 엔진(오토 사이클 근사)은 압축비 $r \approx 10$에서 이론 효율 $\eta_{Otto} \approx 0.60$, 실제 효율 $\approx 0.35$
- **디젤 엔진**: 높은 압축비 $r \approx 20$에서 이론 효율 $\eta_{Diesel} \approx 0.65$, 트럭·선박의 동력원
- **발전소 증기 터빈**: 랭킨 사이클 변형, 초임계 증기 발전소 효율 $\approx 0.45$
- **냉장고·열펌프**: 역카르노 사이클의 실제 구현에서 COP 한계 분석
- **항공기 가스터빈**: 브레이튼 사이클, 같은 수학적 틀

이 모든 장치에서 "왜 더 효율적으로 만들 수 없는가"라는 질문의 답은 항상 카르노 한계로 귀결된다.

---

## 🔍 직관의 함정

**함정 1**: "마찰을 없애면 카르노 효율에 도달할 수 있다"

이것은 틀렸다. 이상적인 오토 사이클(모든 과정이 준정적, 마찰 없음)도 카르노 효율보다 낮다. 비가역성의 원인은 마찰만이 아니라 **유한 온도 차이에서의 열교환** 자체다.

카르노 사이클에서 열교환은 오직 두 등온선에서만 일어난다: $T_h$에서 열을 흡수하고 $T_c$에서 열을 방출. 오토 사이클에서 열교환은 **등적 과정**에서 일어나며, 이때 온도는 $T_c$에서 $T_h$까지 연속적으로 변한다. 이 과정에서 온도 차이가 작은 구간의 열교환은 더 낮은 카르노 효율에 "묶여" 있다.

**함정 2**: "압축비를 무한히 높이면 카르노 효율에 수렴한다"

오토 사이클 효율 $\eta_{Otto} = 1 - r^{1-\gamma}$는 $r \to \infty$일 때 1에 수렴하지만, 이것은 카르노 효율이 아니라 단지 100% 효율이다. 실제로 온도 범위를 고정하면 압축비가 클수록 카르노 효율도 커지므로, 항상 $\eta_{Otto} < \eta_C$가 유지된다.

**함정 3**: "디젤 사이클은 오토 사이클보다 항상 효율적이다"

같은 압축비에서는 오토가 더 높다. 디젤이 실용적인 이유는 더 높은 압축비를 사용할 수 있기 때문이다.

---

## ⚙️ 제1원리 유도

### 오토 사이클 효율 유도

오토 사이클은 4개의 과정으로 구성된다:

- **1→2**: 단열 압축 ($S$ 일정, 부피 $V_1 \to V_2$)
- **2→3**: 등적 열흡수 ($V$ 일정, 열 $Q_h$ 흡수)
- **3→4**: 단열 팽창 ($S$ 일정, 부피 $V_2 \to V_1$)
- **4→1**: 등적 열방출 ($V$ 일정, 열 $Q_c$ 방출)

압축비를 $r \equiv V_1/V_2$ 로 정의한다. 단열 과정에서 이상기체는 $TV^{\gamma-1} = \text{const}$ 를 만족한다.

**1→2 단열 압축**:

$$T_1 V_1^{\gamma-1} = T_2 V_2^{\gamma-1} \implies T_2 = T_1 r^{\gamma-1}$$

**3→4 단열 팽창**:

$$T_3 V_2^{\gamma-1} = T_4 V_1^{\gamma-1} \implies T_4 = T_3 r^{1-\gamma} = T_3 / r^{\gamma-1}$$

등적 과정에서 이상기체의 열교환은 $Q = nC_v \Delta T$:

$$Q_h = nC_v(T_3 - T_2), \quad Q_c = nC_v(T_4 - T_1)$$

효율은 다음과 같다:

$$\eta_{Otto} = 1 - \frac{Q_c}{Q_h} = 1 - \frac{T_4 - T_1}{T_3 - T_2}$$

$T_2 = T_1 r^{\gamma-1}$, $T_4 = T_3 r^{1-\gamma}$를 대입하면:

$$\eta_{Otto} = 1 - \frac{T_3 r^{1-\gamma} - T_1}{T_3 - T_1 r^{\gamma-1}} = 1 - \frac{r^{1-\gamma}(T_3 - T_1 r^{\gamma-1} \cdot r^{-(1-\gamma)} \cdot r^{1-\gamma})}{T_3 - T_1 r^{\gamma-1}}$$

분자를 정리하면 $T_3 r^{1-\gamma} - T_1 = r^{1-\gamma}(T_3 - T_1 r^{\gamma-1})$ 이므로:

$$\boxed{\eta_{Otto} = 1 - r^{1-\gamma} = 1 - \frac{1}{r^{\gamma-1}}}$$

$\square$

### 카르노 한계와의 비교

오토 사이클의 최고 온도 $T_h = T_3$, 최저 온도 $T_c = T_1$ 로 정의하면, 같은 온도 범위의 카르노 효율은:

$$\eta_C = 1 - \frac{T_c}{T_h} = 1 - \frac{T_1}{T_3}$$

오토 효율이 카르노보다 작음을 직접 증명하자. $\eta_{Otto} < \eta_C$ 이려면:

$$1 - r^{1-\gamma} < 1 - \frac{T_1}{T_3}$$

$$\frac{T_1}{T_3} < r^{1-\gamma} = \frac{T_1 r^{\gamma-1}}{T_3} \cdot \frac{1}{r^{(gamma-1)}} \cdot r^{1-\gamma}$$

단열 관계 $T_2 = T_1 r^{\gamma-1}$를 사용하면 $r^{1-\gamma} = T_1/T_2$. 따라서:

$$1 - \frac{T_1}{T_2} < 1 - \frac{T_1}{T_3}$$

$$\frac{T_1}{T_2} > \frac{T_1}{T_3} \iff T_3 > T_2$$

이것은 명백히 참이다: 등적 열흡수 과정 2→3에서 온도가 상승하므로 $T_3 > T_2$. $\square$

### 디젤 사이클 효율 유도

디젤 사이클은 오토와 달리 등압 열흡수를 사용한다:

- **1→2**: 단열 압축
- **2→3**: **등압** 열흡수 ($P$ 일정, 부피 $V_2 \to V_3$)
- **3→4**: 단열 팽창
- **4→1**: 등적 열방출

차단비(cutoff ratio)를 $r_c \equiv V_3/V_2$ 로 정의. 등압 열흡수:

$$Q_h = nC_p(T_3 - T_2) = n\gamma C_v(T_3 - T_2)$$

단열 과정들의 온도 관계:

$$T_2 = T_1 r^{\gamma-1}, \quad T_3 = T_2 r_c = T_1 r^{\gamma-1} r_c$$

$$T_4 = T_3 \left(\frac{V_3}{V_1}\right)^{\gamma-1} \cdot \frac{V_1^{\gamma-1}}{V_1^{\gamma-1}} = T_3 \left(\frac{r_c}{r}\right)^{\gamma-1} \cdot \text{...}$$

완전히 전개하면:

$$T_4 = T_1 r_c^\gamma$$

등적 열방출:

$$Q_c = nC_v(T_4 - T_1) = nC_v(T_1 r_c^\gamma - T_1) = nC_v T_1(r_c^\gamma - 1)$$

효율:

$$\eta_{Diesel} = 1 - \frac{Q_c}{Q_h} = 1 - \frac{C_v T_1(r_c^\gamma - 1)}{\gamma C_v (T_3 - T_2)}$$

$T_3 - T_2 = T_1 r^{\gamma-1}(r_c - 1)$ 을 대입:

$$\boxed{\eta_{Diesel} = 1 - \frac{r_c^\gamma - 1}{\gamma(r_c - 1)} \cdot r^{1-\gamma}}$$

$\square$

$r_c = 1$ (등적 극한)로 로피탈 규칙을 적용하면 $\eta_{Diesel} \to \eta_{Otto}$임을 확인할 수 있다.

---

## 🧪 실험·관측 증거

### 실험 1: 오토 사이클 수치 시뮬레이션 및 PV 선도

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import quad

# ============================================================
# 오토 사이클 수치 시뮬레이션
# 이상기체 (공기, γ = 7/5 = 1.4) 기준
# ============================================================

# 물리 상수 및 파라미터 설정
gamma = 7/5          # 이원자 이상기체의 비열비
R = 8.314            # 기체 상수 [J/(mol·K)]
n = 1.0              # 몰 수

# 초기 상태 (상태 1: 흡기 후)
T1 = 300.0           # 하사점 온도 [K]
P1 = 1.0e5           # 하사점 압력 [Pa]
V1 = n * R * T1 / P1 # 이상기체 상태방정식으로 부피 계산 [m³]

# 압축비 설정
r = 10.0             # 전형적인 가솔린 엔진 압축비

# 상사점(상태 2): 단열 압축 후
V2 = V1 / r
T2 = T1 * r**(gamma - 1)    # 단열 관계: T·V^(γ-1) = const
P2 = P1 * r**gamma           # 단열 관계: P·V^γ = const

# 상태 3: 등적 열흡수 후 (최고 온도/압력)
# 실제 엔진에서 연료 연소에 해당하는 온도비 설정
T3_T2_ratio = 3.0    # 연소로 인한 온도 상승비 (엔진 설계 파라미터)
T3 = T2 * T3_T2_ratio
P3 = P2 * T3 / T2    # 등적 → P/T = const
V3 = V2              # 등적 과정

# 상태 4: 단열 팽창 후 (다시 하사점 부피로)
V4 = V1
T4 = T3 * (V3/V4)**(gamma - 1)  # 단열 팽창
P4 = n * R * T4 / V4

print("=" * 50)
print("오토 사이클 상태 변수")
print("=" * 50)
print(f"상태 1: T={T1:.1f}K, P={P1/1e5:.2f}bar, V={V1*1e3:.4f}L")
print(f"상태 2: T={T2:.1f}K, P={P2/1e5:.2f}bar, V={V2*1e3:.4f}L")
print(f"상태 3: T={T3:.1f}K, P={P3/1e5:.2f}bar, V={V3*1e3:.4f}L")
print(f"상태 4: T={T4:.1f}K, P={P4/1e5:.2f}bar, V={V4*1e3:.4f}L")

# ---- 각 과정의 PV 곡선 생성 ----

# 과정 1→2: 단열 압축 (P·V^γ = const)
V_12 = np.linspace(V1, V2, 300)
C_12 = P1 * V1**gamma          # 단열 상수
P_12 = C_12 / V_12**gamma

# 과정 2→3: 등적 열흡수 (수직선)
V_23 = np.array([V2, V3])
P_23 = np.array([P2, P3])

# 과정 3→4: 단열 팽창 (P·V^γ = const)
V_34 = np.linspace(V3, V4, 300)
C_34 = P3 * V3**gamma
P_34 = C_34 / V_34**gamma

# 과정 4→1: 등적 열방출 (수직선)
V_41 = np.array([V4, V1])
P_41 = np.array([P4, P1])

# ---- 수치 적분으로 일 계산 ----
def trapz_work(V_arr, P_arr):
    """사다리꼴 공식으로 W = ∫P dV 계산"""
    return np.trapz(P_arr, V_arr)

W_12 = trapz_work(V_12, P_12)  # 단열 압축: 음수 (외부가 기체에 일을 함)
W_23 = 0.0                      # 등적 과정: 부피 변화 없으므로 일 = 0
W_34 = trapz_work(V_34, P_34)  # 단열 팽창: 양수 (기체가 외부에 일을 함)
W_41 = 0.0                      # 등적 과정: 일 = 0

W_net_numerical = W_12 + W_23 + W_34 + W_41

# ---- 열 계산 ----
Cv = R / (gamma - 1)             # 등적 비열 [J/(mol·K)]
Qh = n * Cv * (T3 - T2)         # 흡열 (2→3 등적 가열)
Qc = n * Cv * (T4 - T1)         # 방열 (4→1 등적 냉각, 양수값으로 표기)

# ---- 효율 계산 ----
# 해석적 공식
eta_otto_analytic = 1 - r**(1 - gamma)
# 수치 계산 결과
eta_otto_numerical = W_net_numerical / Qh
# 카르노 효율 (동일 온도 범위)
eta_carnot = 1 - T1 / T3

print(f"\n오토 효율 (해석적):  η = {eta_otto_analytic:.4f} = {eta_otto_analytic*100:.2f}%")
print(f"오토 효율 (수치적):  η = {eta_otto_numerical:.4f} = {eta_otto_numerical*100:.2f}%")
print(f"카르노 효율 (동일 범위): ηC = {eta_carnot:.4f} = {eta_carnot*100:.2f}%")
print(f"카르노 초과 여부: {'초과' if eta_otto_numerical > eta_carnot else '미달 (2법칙 만족)'}")
print(f"Qh = {Qh:.2f} J,  Qc = {Qc:.2f} J,  W_net = {W_net_numerical:.2f} J")

# ============================================================
# 시각화: PV 선도 및 효율 비교
# ============================================================
fig, axes = plt.subplots(1, 2, figsize=(14, 6))
fig.suptitle('오토 사이클 수치 시뮬레이션', fontsize=14, fontweight='bold')

# --- 왼쪽: PV 선도 ---
ax1 = axes[0]

# 각 과정 그리기
ax1.plot(V_12 * 1e3, P_12 / 1e5, 'b-', linewidth=2, label='1→2: 단열 압축')
ax1.plot(V_23 * 1e3, P_23 / 1e5, 'r-', linewidth=2, label='2→3: 등적 흡열')
ax1.plot(V_34 * 1e3, P_34 / 1e5, 'g-', linewidth=2, label='3→4: 단열 팽창')
ax1.plot(V_41 * 1e3, P_41 / 1e5, 'm-', linewidth=2, label='4→1: 등적 방열')

# 사이클 채우기 (순 일 = 면적)
V_cycle = np.concatenate([V_12, V_23, V_34, V_41])
P_cycle = np.concatenate([P_12, P_23, P_34, P_41])
ax1.fill(V_cycle * 1e3, P_cycle / 1e5, alpha=0.15, color='orange', label=f'순 일 ≈ {W_net_numerical:.1f} J')

# 상태점 표시
states_V = [V1, V2, V3, V4]
states_P = [P1, P2, P3, P4]
states_label = ['1\n(하사점)', '2\n(상사점)', '3\n(최고압)', '4\n(팽창 후)']
for i, (v, p, lb) in enumerate(zip(states_V, states_P, states_label)):
    ax1.scatter([v * 1e3], [p / 1e5], s=80, zorder=5, color='black')
    ax1.annotate(lb, (v * 1e3, p / 1e5), textcoords='offset points',
                 xytext=(8, 5), fontsize=9)

ax1.set_xlabel('부피 V [L]', fontsize=12)
ax1.set_ylabel('압력 P [bar]', fontsize=12)
ax1.set_title(f'오토 사이클 PV 선도 (r={r:.0f}, γ={gamma})', fontsize=11)
ax1.legend(loc='upper right', fontsize=9)
ax1.grid(True, alpha=0.3)
ax1.set_xlim(left=0)
ax1.set_ylim(bottom=0)

# --- 오른쪽: 압축비에 따른 효율 비교 ---
ax2 = axes[1]

r_range = np.linspace(2, 25, 200)  # 압축비 범위

# 오토 효율
eta_otto_arr = 1 - r_range**(1 - gamma)

# 카르노 효율 계산을 위한 온도 추적
# 같은 T1, 같은 연소 온도비 T3_T2_ratio 유지 시 T3/T1 변화
T2_arr = T1 * r_range**(gamma - 1)
T3_arr = T2_arr * T3_T2_ratio
eta_carnot_arr = 1 - T1 / T3_arr

ax2.plot(r_range, eta_otto_arr * 100, 'b-', linewidth=2.5, label='오토 효율 $\\eta_{Otto} = 1 - r^{1-\\gamma}$')
ax2.plot(r_range, eta_carnot_arr * 100, 'r--', linewidth=2.5, label='카르노 효율 $\\eta_C = 1 - T_c/T_h$')
ax2.fill_between(r_range, eta_otto_arr * 100, eta_carnot_arr * 100,
                 alpha=0.2, color='red', label='비가역 손실 영역')

# 현재 압축비 표시
ax2.axvline(x=r, color='gray', linestyle=':', alpha=0.7)
ax2.scatter([r], [eta_otto_analytic * 100], s=100, color='blue', zorder=5)
ax2.scatter([r], [eta_carnot * 100], s=100, color='red', zorder=5)
ax2.annotate(f'r={r:.0f}\nOtto: {eta_otto_analytic*100:.1f}%\nCarnot: {eta_carnot*100:.1f}%',
             xy=(r, (eta_otto_analytic + eta_carnot)/2 * 100),
             xytext=(r + 2, (eta_otto_analytic + eta_carnot)/2 * 100 - 5),
             fontsize=9, color='darkgreen',
             arrowprops=dict(arrowstyle='->', color='darkgreen'))

ax2.set_xlabel('압축비 r', fontsize=12)
ax2.set_ylabel('열효율 η [%]', fontsize=12)
ax2.set_title('압축비에 따른 오토 vs 카르노 효율', fontsize=11)
ax2.legend(fontsize=9)
ax2.grid(True, alpha=0.3)
ax2.set_ylim(0, 100)
ax2.text(15, 15, '$\\eta_{Otto} < \\eta_C$ 항상 성립\n(열역학 제2법칙)',
         fontsize=10, bbox=dict(boxstyle='round', facecolor='lightyellow', alpha=0.8))

plt.tight_layout()
plt.savefig('otto_cycle_simulation.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장 완료: otto_cycle_simulation.png")
```

### 실험 2: 디젤·오토·카르노 효율 압축비 비교

```python
import numpy as np
import matplotlib.pyplot as plt

# ============================================================
# 오토·디젤·카르노 효율의 압축비 의존성 비교
# 디젤 사이클에서 차단비(cutoff ratio)의 역할 분석
# ============================================================

gamma = 1.4           # 이원자 이상기체 비열비
T1 = 300.0            # 하사점 온도 [K]

# 압축비 범위
r_range = np.linspace(2, 30, 500)

# ---- 오토 사이클 효율 ----
eta_otto = 1 - r_range**(1 - gamma)

# ---- 디젤 사이클 효율 (여러 차단비) ----
rc_values = [1.5, 2.0, 3.0, 4.0]  # 차단비 목록
eta_diesel_list = []

for rc in rc_values:
    # η_Diesel = 1 - (r_c^γ - 1) / (γ(r_c - 1)) · r^(1-γ)
    diesel_factor = (rc**gamma - 1) / (gamma * (rc - 1))
    eta_d = 1 - diesel_factor * r_range**(1 - gamma)
    eta_diesel_list.append(eta_d)

# ---- 카르노 효율 ----
# 오토: T3 = T1·r^(γ-1)·(T3/T2 비율), 여기서 고정 T3/T1 = 10 가정
T3_T1_ratio = 10.0    # 연소 후 최고 온도 / 초기 온도
eta_carnot_otto = 1 - 1.0 / T3_T1_ratio  # 오토 기준 고정 온도 카르노

# 디젤: T3 = T1 · r^(γ-1) · rc, T_h 는 r과 rc에 모두 의존
# 각 압축비에서 디젤의 최고 온도 T3_diesel = T1 · r^(γ-1) · rc
# 카르노 효율도 r에 의존하게 됨

# ---- 그림 1: 기본 비교 (고정 카르노 기준) ----
fig, axes = plt.subplots(2, 2, figsize=(14, 10))
fig.suptitle('오토·디젤·카르노 효율 종합 비교', fontsize=14, fontweight='bold')

# (1,1) 오토 vs 고정 카르노
ax = axes[0, 0]
ax.plot(r_range, eta_otto * 100, 'b-', lw=2.5, label='오토 사이클')
ax.axhline(y=eta_carnot_otto * 100, color='r', linestyle='--', lw=2,
           label=f'카르노 (T3/T1={T3_T1_ratio:.0f}): {eta_carnot_otto*100:.1f}%')
ax.fill_between(r_range, eta_otto * 100, eta_carnot_otto * 100,
                where=(eta_otto < eta_carnot_otto), alpha=0.15, color='red',
                label='2법칙 금지 영역 위')
ax.set_xlabel('압축비 r', fontsize=11)
ax.set_ylabel('효율 η [%]', fontsize=11)
ax.set_title('오토 효율 vs 카르노 한계', fontsize=11)
ax.legend(fontsize=9)
ax.grid(True, alpha=0.3)
ax.set_ylim(0, 100)

# (1,2) 디젤 효율 (다양한 차단비)
ax = axes[0, 1]
colors = ['#2196F3', '#4CAF50', '#FF9800', '#9C27B0']
for rc, eta_d, col in zip(rc_values, eta_diesel_list, colors):
    ax.plot(r_range, eta_d * 100, color=col, lw=2, label=f'디젤 rc={rc:.1f}')
ax.plot(r_range, eta_otto * 100, 'k--', lw=2, label='오토 (rc→1)', alpha=0.7)
ax.axhline(y=eta_carnot_otto * 100, color='r', linestyle=':', lw=2,
           label=f'카르노 한계: {eta_carnot_otto*100:.1f}%')
ax.set_xlabel('압축비 r', fontsize=11)
ax.set_ylabel('효율 η [%]', fontsize=11)
ax.set_title('디젤 효율: 차단비 rc의 영향', fontsize=11)
ax.legend(fontsize=8)
ax.grid(True, alpha=0.3)
ax.set_ylim(0, 100)

# (2,1) 같은 압축비에서 오토 vs 디젤 비교 (r=20 절단면)
ax = axes[1, 0]
rc_fine = np.linspace(1.01, 5.0, 200)
r_fixed = 20.0  # 고정 압축비
eta_diesel_rc = 1 - (rc_fine**gamma - 1) / (gamma * (rc_fine - 1)) * r_fixed**(1 - gamma)
eta_otto_at_r20 = 1 - r_fixed**(1 - gamma)

ax.plot(rc_fine, eta_diesel_rc * 100, 'g-', lw=2.5, label=f'디젤 (r={r_fixed:.0f})')
ax.axhline(y=eta_otto_at_r20 * 100, color='b', linestyle='--', lw=2,
           label=f'오토 (r={r_fixed:.0f}): {eta_otto_at_r20*100:.1f}%')

# 카르노: T3 = T1·r^(γ-1)·rc 이므로 rc에 의존
T3_diesel = T1 * r_fixed**(gamma - 1) * rc_fine
eta_carnot_diesel_rc = 1 - T1 / T3_diesel
ax.plot(rc_fine, eta_carnot_diesel_rc * 100, 'r:', lw=2,
        label='카르노 (디젤 T_h 기준)')

ax.set_xlabel('차단비 rc', fontsize=11)
ax.set_ylabel('효율 η [%]', fontsize=11)
ax.set_title(f'r={r_fixed:.0f}에서 디젤 효율의 차단비 의존성', fontsize=11)
ax.legend(fontsize=9)
ax.grid(True, alpha=0.3)
ax.text(2.5, 45, '차단비↑ → 효율↓\n(오토가 같은 r에서 더 높다)',
        fontsize=9, bbox=dict(boxstyle='round', facecolor='lightyellow'))

# (2,2) 카르노 한계 초과 여부를 컬러맵으로 표시
ax = axes[1, 1]
r_grid = np.linspace(3, 30, 100)
rc_grid = np.linspace(1.01, 5.0, 100)
R_G, RC_G = np.meshgrid(r_grid, rc_grid)

# 디젤 효율 - 카르노 효율의 차이 (양수 = 카르노 초과, 즉 불가능)
T3_G = T1 * R_G**(gamma - 1) * RC_G
eta_d_G = 1 - (RC_G**gamma - 1) / (gamma * (RC_G - 1)) * R_G**(1 - gamma)
eta_c_G = 1 - T1 / T3_G
diff_G = eta_d_G - eta_c_G  # 항상 ≤ 0이어야 함

im = ax.contourf(R_G, RC_G, diff_G * 100, levels=20, cmap='RdBu_r')
ax.contour(R_G, RC_G, diff_G * 100, levels=[0], colors='black', linewidths=2)
plt.colorbar(im, ax=ax, label='η_Diesel − η_Carnot [%포인트]')
ax.set_xlabel('압축비 r', fontsize=11)
ax.set_ylabel('차단비 rc', fontsize=11)
ax.set_title('디젤 효율 - 카르노 효율\n(파란색 = 카르노 미달, 항상 파란색)', fontsize=10)

# 최댓값 확인
max_diff = diff_G.max()
print(f"\n디젤 효율 - 카르노 효율 최댓값: {max_diff*100:.6f}% (반드시 ≤ 0)")
if max_diff <= 0:
    print("열역학 제2법칙 검증: 디젤 효율은 항상 카르노 미만 ✓")
else:
    print("오류: 카르노 한계 초과 발생 — 코드 점검 필요")

plt.tight_layout()
plt.savefig('carnot_comparison_cycles.png', dpi=150, bbox_inches='tight')
plt.show()

# ---- 수치 요약 테이블 ----
print("\n" + "="*60)
print("압축비별 오토 효율 vs 카르노 효율 비교 (T1=300K, T3/T1=10)")
print("="*60)
print(f"{'r':>5} {'η_Otto':>10} {'η_Carnot':>12} {'차이':>10}")
print("-"*60)
for r_val in [6, 8, 10, 12, 15, 20]:
    e_otto = 1 - r_val**(1 - gamma)
    T2_val = T1 * r_val**(gamma - 1)
    T3_val = T2_val * 3.0  # T3/T2 = 3 고정
    e_carn = 1 - T1 / T3_val
    print(f"{r_val:>5} {e_otto*100:>10.2f}% {e_carn*100:>10.2f}% {(e_carn - e_otto)*100:>9.2f}%")
```

이 두 실험은 이상적인 오토·디젤 사이클에서도 카르노 효율이 결코 도달될 수 없는 상한임을 수치적으로 확인한다. 차이는 단순한 수치가 아니라 **열교환이 일어나는 온도 범위의 불일치**에서 비롯된다.

---

## 🔬 경계

이 분석의 경계 조건들:

**유효 범위:**
- 이상기체 가정: $PV = nRT$, 비열비 $\gamma$ 일정
- 준정적 과정: 모든 상태가 평형 상태의 연속
- 마찰·열손실 없음 (이상적 사이클)

**무효화되는 상황:**
1. **실제 기체**: 고온·고압에서 이상기체 편차 발생. 연소 생성물의 $\gamma$는 온도 의존적
2. **노킹(knocking)**: 실제 가솔린 엔진에서 압축비를 높이면 자기점화 발생, 효율 모델 붕괴
3. **개방 사이클**: 실제 엔진은 닫힌 사이클이 아니라 신선 공기를 흡입·배기
4. **유한 속도 열교환**: 실제 연소는 순간적이지 않음; 유한 시간 열역학(finite-time thermodynamics)이 필요
5. **디젤의 연소 시간**: 차단비 모델은 연소가 정확히 등압에서 끝난다고 가정하는 이상화

**유한 시간 카르노의 수정**: 최대 출력 조건에서의 효율(Curzon-Ahlborn 효율):

$$\eta_{CA} = 1 - \sqrt{\frac{T_c}{T_h}}$$

이는 최대 효율과 최대 출력 사이의 절충을 보여준다.

---

## 🧬 횡단 원리

**정보 이론과의 연결**: 카르노 효율의 한계는 정보 이론의 관점에서 샤논 엔트로피가 감소될 수 없다는 Landauer 원리와 동형이다. 비트 삭제에는 최소 $k_B T \ln 2$ 의 에너지가 필요하다.

**화학 반응과의 연결**: 카르노 효율 $\eta_C = 1 - T_c/T_h$ 는 전기화학에서 연료전지 효율의 상한과 같은 구조를 갖는다. 깁스 자유에너지 $\Delta G = \Delta H - T\Delta S$의 $\Delta G/\Delta H$ 비율이 유사한 역할을 한다.

**생물학과의 연결**: 미토콘드리아의 ATP 합성은 카르노 기관이 아니지만, 전기화학 포텐셜 차이를 "온도차"처럼 사용하는 유사 구조를 갖는다.

**경제학과의 연결**: 최적화 이론에서 생산 가능 곡선의 한계는 카르노 한계의 경제적 유추다 — 자원 배분의 이론적 상한.

---

## 🪜 창발

오토·디젤 사이클의 효율 공식은 개별 분자의 거동에서 어떻게 창발하는가?

**미시 수준**: 수억 개의 분자가 랜덤하게 운동. 각 분자는 결정론적 뉴턴 역학을 따르지만, 앙상블 평균이 열역학 법칙을 낳는다.

**메조 수준**: 압축비 $r$은 단순히 거시적 부피비지만, 미시적으로는 단열 압축에서 분자의 평균 운동 에너지가 $r^{\gamma-1}$배 증가함을 의미한다. 이것이 $T_2 = T_1 r^{\gamma-1}$의 의미다.

**창발의 핵심**: 비가역 열교환이 일어나는 등적 과정(2→3)에서, 분자들이 뜨거운 실린더 벽에 충돌할 때 에너지를 흡수한다. 이 과정은 가역적이지 않다: 온도가 연속적으로 변화하는 구간에서 열교환이 이루어지므로, 각 순간의 온도 차이에 해당하는 엔트로피가 생성된다. 이 **엔트로피 생성이 카르노와의 효율 차이를 만든다**.

$$\Delta S_{irreversible} = \int_{T_2}^{T_3} nC_v \frac{dT}{T} - \frac{Q_h}{T_h} > 0$$

이것이 오토 사이클이 카르노보다 비효율적인 이유의 미시적 설명이다.

---

## 📐 예측·반증

**반증 가능한 예측 1**: 오토 사이클에서 압축비 $r=8$, $\gamma=1.4$이면 $\eta_{Otto} = 1 - 8^{-0.4} \approx 0.565$. 이상적 조건 하의 엔진에서 측정된 효율이 이를 초과한다면 이상기체 모델이 틀린 것이다.

**반증 가능한 예측 2**: 디젤 차단비 $r_c > 1$이면 같은 압축비에서 $\eta_{Diesel} < \eta_{Otto}$. 이것은 $r_c > 1$일 때 $(r_c^\gamma - 1)/(\gamma(r_c-1)) > 1$임을 증명하면 된다:

$f(r_c) = (r_c^\gamma - 1)/(\gamma(r_c - 1))$에서 $f(1) = 1$ (로피탈), $f'(r_c) > 0$이므로 $r_c > 1 \Rightarrow f > 1 \Rightarrow \eta_{Diesel} < \eta_{Otto}$.

**반증 가능한 예측 3**: 어떤 열기관도 카르노 효율을 초과하지 않는다. 만약 초과한다면 제2법칙이 틀렸음을 의미하고, 영구기관이 가능하다. 아직 단 한 번도 관측된 바 없다.

---

## 🤔 다음 질문

카르노 한계가 존재한다는 것은 알았다. 그렇다면:

1. **등온·단열 이외의 과정으로도 카르노 효율에 도달할 수 있는가?** (가역성의 본질)
2. **PV 선도와 TS 선도에서 닫힌 면적은 각각 무엇을 의미하는가?** → [다음 문서](./02-ideal-gas-visualization.md)에서 시각화
3. **이상기체 근사가 무너지면?** → 반데르발스 기체에서 임계점 근처의 거동은? → [03-van-der-waals-critical.md](./03-van-der-waals-critical.md)
4. **효율의 열역학적 한계와 정보의 물리적 한계는 어떻게 연결되는가?** (Maxwell 악마)

---

🧩 **Principle** — 이상적(마찰 없는, 준정적) 사이클도 카르노 효율 $\eta_C = 1 - T_c/T_h$ 를 초과할 수 없다. 이것은 마찰의 부재가 아니라 **가역적 등온 열교환**이 필요조건이기 때문이다. 오토·디젤 사이클의 등적·등압 열교환은 유한 온도 차이에서 일어나므로 본질적으로 비가역 엔트로피를 생성한다.

🔬 **Boundary** — 이상기체, 준정적 과정, 일정 비열비 $\gamma$ 가정 하에서만 $\eta_{Otto} = 1 - r^{1-\gamma}$ 가 정확하다. 실제 엔진의 효율은 노킹, 열손실, 연소 불완전성, 가스 조성 변화로 인해 이보다 크게 낮다.

🪜 **Emergence** — 압축비라는 단 하나의 거시적 파라미터가 수억 분자의 앙상블 거동을 지배한다. 미시적 단열 압축의 온도 상승 $T \propto V^{1-\gamma}$ 이 거시 효율 공식 $\eta = 1 - r^{1-\gamma}$ 로 창발한다.

---

## 🤔 연습문제

### 문제 1 (기초)
압축비 $r=12$, $\gamma = 1.4$ 인 이상적 오토 사이클에서 $T_1 = 300\,\text{K}$, $T_3 = 2400\,\text{K}$ 일 때: (a) 오토 효율을 계산하라. (b) 같은 온도 범위의 카르노 효율을 계산하라. (c) 효율 차이의 원인을 등적 가열 과정에서의 엔트로피 생성으로 설명하라.

<details><summary>해설</summary>

**(a) 오토 효율 계산**

오토 효율 공식 $\eta_{Otto} = 1 - r^{1-\gamma}$에 $r=12$, $\gamma=1.4$를 대입한다.

$$\eta_{Otto} = 1 - 12^{1-1.4} = 1 - 12^{-0.4}$$

$12^{0.4} = e^{0.4\ln 12} = e^{0.4 \times 2.4849} = e^{0.9940} \approx 2.702$이므로:

$$\eta_{Otto} = 1 - \frac{1}{2.702} \approx 1 - 0.3701 \approx 0.630 = 63.0\%$$

단열 압축 후 온도를 확인하면 $T_2 = T_1 r^{\gamma-1} = 300 \times 12^{0.4} = 300 \times 2.702 = 810.6\,\text{K}$.

**(b) 카르노 효율 계산**

같은 온도 범위 $T_c = T_1 = 300\,\text{K}$, $T_h = T_3 = 2400\,\text{K}$:

$$\eta_C = 1 - \frac{T_c}{T_h} = 1 - \frac{300}{2400} = 1 - 0.125 = 0.875 = 87.5\%$$

효율 차이: $\eta_C - \eta_{Otto} = 87.5\% - 63.0\% = 24.5\%$.

**(c) 엔트로피 생성으로 설명**

오토 사이클의 등적 가열 과정(2→3)에서 기체 온도는 $T_2 = 810.6\,\text{K}$에서 $T_3 = 2400\,\text{K}$까지 연속적으로 상승한다. 열저장소 온도를 $T_h = T_3$로 고정하면, 온도 $T < T_3$인 구간에서 열전달이 일어날 때마다 엔트로피가 생성된다:

$$\Delta S_{gen} = \int_{T_2}^{T_3} nC_v \frac{dT}{T} - \frac{Q_h}{T_h} = nC_v\ln\frac{T_3}{T_2} - \frac{nC_v(T_3 - T_2)}{T_3}$$

수치 대입: $C_v = R/(\gamma-1) = R/0.4$. 비교를 위해 단위 몰로 정리하면 $\Delta S_{gen} > 0$임을 확인할 수 있다. 이 엔트로피 생성이 카르노 대비 손실 효율 $24.5\%$의 원인이다.

카르노 사이클에서 열교환은 오직 등온 과정($T = T_h$ 또는 $T = T_c$)에서만 일어나므로 $\Delta S_{gen} = 0$이다. 유한 온도 차이에서의 열교환은 본질적으로 비가역이며, 이것이 오토 사이클의 카르노 효율 미달 원인이다.

$\square$

</details>

### 문제 2 (심화)
디젤 사이클에서 차단비 $r_c \to 1$ 극한이 오토 사이클로 수렴함을 로피탈 규칙을 사용해 엄밀히 증명하라. 그런 다음, 같은 **최대 온도** $T_3$와 같은 **최저 온도** $T_1$을 갖는 오토와 디젤을 비교할 때, 어느 쪽이 더 효율적인지 일반적으로 판단하고 그 물리적 이유를 설명하라.

<details><summary>해설</summary>

**파트 1: $r_c \to 1$ 극한에서 $\eta_{Diesel} \to \eta_{Otto}$**

디젤 효율:

$$\eta_{Diesel} = 1 - \frac{r_c^\gamma - 1}{\gamma(r_c - 1)} \cdot r^{1-\gamma}$$

인수 $f(r_c) = \frac{r_c^\gamma - 1}{\gamma(r_c - 1)}$의 $r_c \to 1$ 극한을 계산한다. $r_c = 1$에서 분자와 분모 모두 0이 되므로 로피탈 규칙을 적용한다:

$$\lim_{r_c\to1} f(r_c) = \lim_{r_c\to1}\frac{\frac{d}{dr_c}(r_c^\gamma - 1)}{\frac{d}{dr_c}\gamma(r_c - 1)} = \lim_{r_c\to1}\frac{\gamma r_c^{\gamma-1}}{\gamma} = 1$$

따라서:

$$\lim_{r_c\to1}\eta_{Diesel} = 1 - 1 \cdot r^{1-\gamma} = 1 - r^{1-\gamma} = \eta_{Otto}$$

$\square$

물리적으로, $r_c \to 1$은 등압 열흡수 구간이 소멸되어 등적 열흡수로 수렴하는 극한이다.

**파트 2: 같은 $T_1$, $T_3$에서 오토 vs 디젤 효율 비교**

같은 최저 온도 $T_1$과 최고 온도 $T_3$를 가지되, 두 사이클의 압축비가 다를 수 있다.

오토 사이클: 단열 압축으로 $T_2 = T_1 r_{Otto}^{\gamma-1}$, 등적 열흡수로 $T_3$에 도달. 효율 $\eta_{Otto} = 1 - T_1/T_2 = 1 - T_1/(T_1 r_{Otto}^{\gamma-1})$.

디젤 사이클: 단열 압축으로 $T_2' = T_1 r_{Diesel}^{\gamma-1}$, 등압 열흡수로 $T_3 = T_2' r_c$. 즉 $r_c = T_3/T_2' = T_3/(T_1 r_{Diesel}^{\gamma-1})$.

같은 $T_3$를 갖기 위해 디젤의 압축비를 오토와 같이 맞추면 ($r_{Diesel} = r_{Otto} = r$), 오토에서 $T_2 = T_1 r^{\gamma-1}$ 이고 디젤에서 $r_c = T_3/T_2 > 1$. 이때:

$$\eta_{Diesel} = 1 - f(r_c) \cdot r^{1-\gamma}, \quad f(r_c) > 1 \text{ ($r_c > 1$)}$$

따라서 **같은 압축비에서 오토 사이클이 더 효율적이다**: $\eta_{Otto} > \eta_{Diesel}$.

물리적 이유: 오토에서는 열흡수가 최고 온도 $T_3$에 가장 가까운 등적 과정에서 일어난다. 디젤에서는 열흡수가 $T_2' < T_3$에서 $T_3$까지 연속적으로 이루어지며, 온도가 낮은 구간에서의 열흡수가 낮은 카르노 효율에 "묶인다". 이것이 디젤의 효율 저하 원인이다.

$\square$

</details>

### 문제 3 (논문 비평)
Curzon & Ahlborn (1975, *Am. J. Phys.* 43, 22)의 유한 시간 카르노 사이클 분석을 검토하라. 그들이 도출한 최대 출력 효율 $\eta_{CA} = 1 - \sqrt{T_c/T_h}$ 가 카르노 효율과 오토 효율 사이에 위치함을 수치적으로 확인하고, 이 결과가 실제 발전소 데이터와 얼마나 일치하는지 논하라. 이 모델의 핵심 가정은 무엇이며, 어떤 상황에서 무효화되는가?

<details><summary>해설</summary>

**Curzon-Ahlborn 효율의 도출 논리 요약**

Curzon & Ahlborn은 실제 열기관이 카르노 효율($\eta_C$)이 아닌 **최대 출력**으로 작동한다는 관찰에서 출발했다. 그들의 모델에서 열기관은 고온 열원 $T_h$와 저온 열원 $T_c$ 사이에서 작동하지만, 실제 열교환은 유한한 열전달 계수 $\alpha$에 의해 제한된다. 작동 유체는 $T_1$ ($T_c < T_1 < T_2 < T_h$)과 $T_2$ 사이를 오가며 카르노 사이클을 수행한다.

열전달 제한 조건: $\dot{Q}_h = \alpha(T_h - T_2)$, $\dot{Q}_c = \alpha(T_1 - T_c)$ (단순화를 위해 동일한 열전달 계수 가정). 사이클 시간은 등온 과정에서의 열전달 시간에 지배된다. 출력 $\dot{W} = \dot{Q}_h - \dot{Q}_c$를 $T_1$, $T_2$에 대해 최대화하면:

$$T_1 = \sqrt{T_c T_h} \cdot \left(\frac{T_c}{T_h}\right)^{1/4} \cdot ..., \quad \text{최적화 조건에서} \quad T_1/T_2 = \sqrt{T_c/T_h}$$

이를 정리하면:

$$\eta_{CA} = 1 - \frac{T_1}{T_2} = 1 - \sqrt{\frac{T_c}{T_h}}$$

**수치 비교: $\eta_{CA}$가 $\eta_C$와 $\eta_{Otto}$ 사이에 위치함**

$T_c = 300\,\text{K}$, $T_h = 2400\,\text{K}$, $r = 12$, $\gamma = 1.4$ 대입:

$$\eta_C = 1 - \frac{300}{2400} = 0.875$$

$$\eta_{CA} = 1 - \sqrt{\frac{300}{2400}} = 1 - \sqrt{0.125} = 1 - 0.354 = 0.646$$

$$\eta_{Otto} = 1 - 12^{-0.4} \approx 0.630$$

순서: $\eta_{Otto} \approx 0.630 < \eta_{CA} \approx 0.646 < \eta_C = 0.875$. 확인된다.

**실제 발전소 데이터와의 비교**

Curzon & Ahlborn이 원 논문에서 제시한 세 발전소 사례:
- 웨스트 서게이 발전소: $T_h = 838\,\text{K}$, $T_c = 298\,\text{K}$, 실측 $\eta = 0.36$, $\eta_{CA} = 1 - \sqrt{298/838} = 0.40$
- 쇼르한 발전소: $T_h = 923\,\text{K}$, $T_c = 298\,\text{K}$, 실측 $\eta = 0.40$, $\eta_{CA} = 0.43$
- 핵발전소: $T_h = 573\,\text{K}$, $T_c = 298\,\text{K}$, 실측 $\eta = 0.28$, $\eta_{CA} = 0.28$

실측값이 $\eta_{CA}$보다 다소 낮으나 카르노 효율보다 훨씬 낮은 실제 발전소 효율을 정성적으로 잘 예측한다.

**핵심 가정과 무효화 조건**

핵심 가정: (1) 내부 과정은 가역적이며 손실이 유일하게 유한 열전달 계수에서 발생한다. (2) 열전달이 뉴턴 냉각 법칙 $\dot{Q} \propto \Delta T$를 따른다. (3) 기계적 마찰, 열손실, 연소 불완전성 등 기타 비효율은 없다.

무효화 조건: 내부 마찰 손실이 큰 경우, 비뉴턴 열전달이 일어나는 극한 온도 조건, 작동 유체가 이상기체에서 크게 벗어나는 경우, 또는 단순한 2열원 모델로 환원되지 않는 복잡한 사이클(랭킨, 브레이튼)의 경우 $\eta_{CA}$는 실제 효율을 과대 예측한다.

$\square$

</details>

---

<div align="center">

[◀ 이전: 열역학의 한계](../ch6-nonequilibrium-applications/04-limits-of-thermo.md) · [📚 README](../README.md) · [다음: 이상기체 과정 시각화 ▶](./02-ideal-gas-visualization.md)

</div>
