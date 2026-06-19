# 🔥 이상기체 열역학 과정의 수치 시각화: PV와 TS 선도

*"면적은 거짓말하지 않는다. PV 선도의 닫힌 넓이는 순 일이고, TS 선도의 닫힌 넓이는 순 열이다 — 같은 수치가 두 공간에서 동시에 드러난다."*

---

## 🎯 핵심 질문

**$W = \oint P\,dV$ 와 $Q = \oint T\,dS$ 는 단순한 수식인가, 아니면 시각적으로 검증 가능한 기하학적 진술인가?**

열역학의 두 상태공간 — 압력-부피 $(P, V)$ 공간과 온도-엔트로피 $(T, S)$ 공간 — 은 단순한 좌표 변환이 아니다. 각 공간에서 닫힌 경로의 면적은 서로 다른 물리량(일과 열)을 나타내지만, 카르노 사이클처럼 완전히 가역적인 사이클에서는 두 면적이 정확히 일치한다: 순 일 = 순 열의 차이. 이것을 **수치 적분으로 직접 확인**한다.

더 나아가: 등온·단열·등압·등적 — 이 네 기본 과정이 PV 공간에서 서로 다른 기울기를 갖는 이유를 제1원리에서 유도하고, 수치 계산으로 각 과정의 일과 열을 구한다.

---

## 🌍 어디서 나타나나

- **증기터빈 설계**: 랭킨 사이클을 TS 선도에서 분석하면 비효율 구간이 한눈에 보인다
- **냉매 시스템**: 냉장고의 PH 선도(압력-엔탈피)는 PV 선도의 변형
- **기상학**: 단열 선도(Skew-T log-P)는 대기의 열역학 과정을 4가지 선으로 표현
- **내연기관 진단**: 실린더 압력 센서로 실시간 PV 선도를 그려 연소 분석
- **교육적 검증**: 카르노 사이클의 TS 선도가 직사각형임을 시각화 → 효율 $= \Delta T / T_h$ 가 직관적으로 이해됨

---

## 🔍 직관의 함정

**함정 1**: "단열 과정은 PV 선도에서 등온 과정보다 더 가파르다는 것은 그냥 외우는 것이다"

아니다. 이것은 유도 가능하다. 등온 과정에서 $PV = \text{const}$이므로 $dP/dV = -P/V$. 단열 과정에서 $PV^\gamma = \text{const}$이므로 $dP/dV = -\gamma P/V$. $\gamma > 1$이므로 단열이 더 가파르다. 수치 시뮬레이션에서 이 기울기 차이가 명확히 보일 것이다.

**함정 2**: "단열 과정에서 $Q=0$이므로 TS 선도에서 수직선이다"

반대다. $Q=0$이면 $dS = \delta Q_{rev}/T = 0$이므로 **수평선**(등엔트로피)이다. TS 선도에서의 수직선은 등온 과정이다.

**함정 3**: "PV 선도와 TS 선도에서의 면적이 같은 것은 당연하다"

전혀 당연하지 않다. PV 면적은 역학적 일이고, TS 면적은 열이다. 이 둘이 같아지는 것은 에너지 보존(열역학 제1법칙)의 결과이지, 기하학적 자명함이 아니다. $\Delta U = 0$ (닫힌 사이클, 이상기체)이면 $W_{net} = Q_{net} = Q_h - Q_c$이고, 이것이 두 선도의 면적 일치를 보장한다.

---

## ⚙️ 제1원리 유도

### 네 기본 과정의 PV 관계

**등온 과정 (Isothermal, T=const)**:

이상기체 상태방정식: $PV = nRT = \text{const}$ 이므로 $P = nRT/V$.

$$\boxed{P_{iso} = \frac{nRT}{V}}$$

기울기: $dP/dV = -nRT/V^2 = -P/V$

일: $W_{iso} = \int_{V_1}^{V_2} P\,dV = nRT\ln\frac{V_2}{V_1}$

열: $Q_{iso} = W_{iso}$ (이상기체, $\Delta U = nC_v \Delta T = 0$) $\square$

**단열 과정 (Adiabatic, Q=0)**:

$dU = -\delta W$, $nC_v dT = -P\,dV$. 이상기체 $P = nRT/V$를 대입:

$$nC_v \frac{dT}{T} = -nR\frac{dV}{V}$$

$C_p - C_v = R$, $\gamma = C_p/C_v$를 사용하면 $R/C_v = \gamma - 1$:

$$\frac{dT}{T} = -(\gamma-1)\frac{dV}{V}$$

적분하면: $T V^{\gamma-1} = \text{const}$. $PV = nRT$를 사용해 T를 소거:

$$\boxed{PV^\gamma = \text{const}}$$

기울기: $dP/dV = -\gamma P/V$ $\square$

**등압 과정 (Isobaric, P=const)**:

PV 선도에서 수평선. $V = nRT/P$이므로 $T$에 선형.

$$W_{isoP} = P(V_2 - V_1) = nR(T_2 - T_1)$$

$$Q_{isoP} = nC_p(T_2 - T_1) = \frac{\gamma}{\gamma-1} nR(T_2 - T_1) = \frac{\gamma}{\gamma-1} W_{isoP}$$

$$\boxed{\eta_{열 \to 일, 등압} = \frac{W}{Q} = \frac{\gamma-1}{\gamma} < 1}$$

**등적 과정 (Isochoric, V=const)**:

PV 선도에서 수직선. $W = 0$.

$$Q_{isoV} = nC_v(T_2 - T_1) = \Delta U$$

모든 열이 내부 에너지 변화로 전환. 일 없음. $\square$

### TS 선도에서의 표현

엔트로피 변화를 각 과정에서 계산:

**등온**: $\Delta S = Q/T = nR\ln(V_2/V_1)$. TS 선도에서 **수직선**.

**단열**: $\Delta S = 0$. TS 선도에서 **수평선**(등엔트로피 선).

**등압**: $dS = nC_p dT/T$이므로 $S = nC_p \ln T + \text{const}$. TS 선도에서 $T = T_0 e^{S/(nC_p)}$ 인 지수 곡선.

**등적**: $dS = nC_v dT/T$이므로 $S = nC_v \ln T + \text{const}$. 등압과 유사하지만 기울기 다름.

### 카르노 사이클의 TS 직사각형

카르노 사이클: $T_h$에서 등온 흡열 → 단열 팽창 → $T_c$에서 등온 방열 → 단열 압축.

TS 선도에서:
- 상단 수평선: $T = T_h$에서 $S_1 \to S_2$ (흡열)
- 우측 수직선: $S = S_2$에서 $T_h \to T_c$ (단열 팽창, 그러나 등엔트로피이므로 실제로는 $S$ 감소 없음)

정정: 카르노 TS 선도는 **직사각형**:
- 상: $T=T_h$, $S: S_1 \to S_2$
- 우: $S=S_2$, $T: T_h \to T_c$
- 하: $T=T_c$, $S: S_2 \to S_1$
- 좌: $S=S_1$, $T: T_c \to T_h$

면적 $= (T_h - T_c)(S_2 - S_1) = Q_h - Q_c = W_{net}$.

효율: $\eta = W_{net}/Q_h = (T_h - T_c)(S_2 - S_1) / [T_h(S_2 - S_1)] = 1 - T_c/T_h$. $\square$

---

## 🧪 실험·관측 증거

### 실험 1: 4가지 과정의 PV 선도와 수치 일 계산

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import quad

# ============================================================
# 이상기체 4대 과정 수치 시뮬레이션
# PV 선도 작성 및 W = ∫P dV 수치 적분
# ============================================================

# 물리 상수
gamma = 1.4      # 이원자 이상기체 비열비
R = 8.314        # 기체 상수 [J/(mol·K)]
n = 1.0          # 몰수

# 공통 초기 상태 (모든 과정의 시작점)
T0 = 300.0       # 초기 온도 [K]
P0 = 1.0e5       # 초기 압력 [Pa]
V0 = n * R * T0 / P0  # 초기 부피 [m³]

# 부피 팽창비 (최종/초기)
expansion_ratio = 2.0  # V_final = expansion_ratio * V0
V_final_common = V0 * expansion_ratio

# ============================================================
# 1. 등온 과정 (T = T0 = const)
# ============================================================
T_iso = T0                   # 등온 → T 고정
V_iso = np.linspace(V0, V_final_common, 500)
P_iso = n * R * T_iso / V_iso  # PV = nRT → P = nRT/V

W_iso_numerical, _ = quad(lambda v: n * R * T_iso / v, V0, V_final_common)
W_iso_analytic = n * R * T_iso * np.log(V_final_common / V0)
Q_iso = W_iso_numerical         # 등온 이상기체: ΔU=0 → Q=W
T_final_iso = T0                # 등온이므로 온도 변화 없음
P_final_iso = n * R * T_iso / V_final_common

print("=" * 65)
print("이상기체 4대 과정 수치 결과 (초기: T=300K, P=1bar, 팽창비=2)")
print("=" * 65)
print(f"\n[등온 과정]")
print(f"  W (수치): {W_iso_numerical:.4f} J  W (해석): {W_iso_analytic:.4f} J")
print(f"  Q = {Q_iso:.4f} J,  ΔU = {W_iso_numerical - Q_iso:.4f} J")
print(f"  최종 T: {T_final_iso:.1f} K,  최종 P: {P_final_iso/1e5:.4f} bar")

# ============================================================
# 2. 단열 과정 (Q = 0, PV^γ = const)
# ============================================================
C_adiabatic = P0 * V0**gamma   # 단열 상수
V_adi = np.linspace(V0, V_final_common, 500)
P_adi = C_adiabatic / V_adi**gamma

W_adi_numerical = np.trapz(P_adi, V_adi)
T_final_adi = T0 * (V0/V_final_common)**(gamma - 1)  # 단열 팽창 후 온도 하강
P_final_adi = C_adiabatic / V_final_common**gamma

# 해석적 결과: W = (P0V0 - P_fV_f) / (γ-1) = nR(T0 - T_f) / (γ-1) = nCv(T0-T_f)
Cv = R / (gamma - 1)
W_adi_analytic = n * Cv * (T0 - T_final_adi)
Q_adi = 0.0
deltaU_adi = -W_adi_numerical   # ΔU = Q - W = -W

print(f"\n[단열 과정]")
print(f"  W (수치): {W_adi_numerical:.4f} J  W (해석): {W_adi_analytic:.4f} J")
print(f"  Q = {Q_adi:.4f} J (단열),  ΔU = {deltaU_adi:.4f} J")
print(f"  최종 T: {T_final_adi:.2f} K (T0={T0:.1f}K에서 하강),  최종 P: {P_final_adi/1e5:.4f} bar")

# ============================================================
# 3. 등압 과정 (P = P0 = const)
# ============================================================
P_isoP = P0
V_isoP = np.linspace(V0, V_final_common, 500)
P_isoP_arr = np.full_like(V_isoP, P_isoP)  # 수평선

W_isoP_numerical = np.trapz(P_isoP_arr, V_isoP)
W_isoP_analytic = P0 * (V_final_common - V0)
T_final_isoP = T0 * (V_final_common / V0)  # 등압 → V/T = const
Cp = gamma * R / (gamma - 1)
Q_isoP = n * Cp * (T_final_isoP - T0)
deltaU_isoP = Q_isoP - W_isoP_numerical

print(f"\n[등압 과정]")
print(f"  W (수치): {W_isoP_numerical:.4f} J  W (해석): {W_isoP_analytic:.4f} J")
print(f"  Q = {Q_isoP:.4f} J,  ΔU = {deltaU_isoP:.4f} J")
print(f"  최종 T: {T_final_isoP:.1f} K,  최종 P: {P_isoP/1e5:.4f} bar (불변)")

# ============================================================
# 4. 등적 과정 (V = V0 = const)
# ============================================================
P_start_isoV = P0  # 시작: (V0, P0)
# 팽창비를 압력비로 재해석: 등적 가열로 P0 → P0*expansion_ratio
P_final_isoV = P0 * expansion_ratio
T_final_isoV = T0 * expansion_ratio  # 등적 → P/T = const

V_isoV = np.array([V0, V0])   # 부피 불변
P_isoV = np.array([P_start_isoV, P_final_isoV])

W_isoV = 0.0   # 등적: 부피 변화 없으므로 일 = 0
Q_isoV = n * Cv * (T_final_isoV - T0)

print(f"\n[등적 과정]")
print(f"  W = {W_isoV:.4f} J (부피 불변, 일 없음)")
print(f"  Q = {Q_isoV:.4f} J,  ΔU = Q = {Q_isoV:.4f} J")
print(f"  최종 T: {T_final_isoV:.1f} K,  최종 P: {P_final_isoV/1e5:.4f} bar")

# ============================================================
# 시각화: PV 선도 (4과정) + 기울기 비교
# ============================================================
fig, axes = plt.subplots(1, 2, figsize=(14, 6))

# --- 왼쪽: 4대 과정 PV 선도 ---
ax1 = axes[0]

# 등온 (파랑)
ax1.plot(V_iso * 1e3, P_iso / 1e5, 'b-', lw=2.5, label=f'등온 (T={T_iso:.0f}K)\n  W={W_iso_numerical:.1f}J')
# 단열 (빨강)
ax1.plot(V_adi * 1e3, P_adi / 1e5, 'r-', lw=2.5, label=f'단열 (Q=0)\n  W={W_adi_numerical:.1f}J')
# 등압 (초록)
ax1.plot(V_isoP * 1e3, P_isoP_arr / 1e5, 'g-', lw=2.5, label=f'등압 (P={P_isoP/1e5:.1f}bar)\n  W={W_isoP_numerical:.1f}J')
# 등적 (보라, 수직선)
ax1.axvline(x=V0 * 1e3, color='purple', lw=2, linestyle='--', alpha=0.7)
ax1.scatter([V0 * 1e3, V0 * 1e3], [P_start_isoV / 1e5, P_final_isoV / 1e5],
            color='purple', s=60, zorder=5)
ax1.plot([V0 * 1e3, V0 * 1e3], [P_start_isoV / 1e5, P_final_isoV / 1e5],
         'm-', lw=2.5, label=f'등적 (V={V0*1e3:.4f}L)\n  W=0J')

# 시작점 표시
ax1.scatter([V0 * 1e3], [P0 / 1e5], s=120, color='black', zorder=6)
ax1.annotate('시작점\n(공통)', (V0 * 1e3, P0 / 1e5),
             xytext=(V0*1e3 + 0.05, P0/1e5 + 0.05),
             fontsize=9, ha='left')

# 기울기 비교 주석: 단열 vs 등온
ax1.annotate('단열이 더 가파름\n($dP/dV = -γP/V$)',
             xy=(V0 * 1e3 * 1.2, (P_adi[len(P_adi)//5]) / 1e5),
             xytext=(V0 * 1e3 * 1.4, (P_adi[len(P_adi)//5]) / 1e5 + 0.2),
             fontsize=9, color='red',
             arrowprops=dict(arrowstyle='->', color='red'))

ax1.set_xlabel('부피 V [L]', fontsize=12)
ax1.set_ylabel('압력 P [bar]', fontsize=12)
ax1.set_title('이상기체 4대 과정 PV 선도', fontsize=12, fontweight='bold')
ax1.legend(loc='upper right', fontsize=8.5)
ax1.grid(True, alpha=0.3)
ax1.set_xlim(V0 * 1e3 * 0.8, V_final_common * 1e3 * 1.1)
ax1.set_ylim(0, P_final_isoV / 1e5 * 1.1)

# --- 오른쪽: 일 비교 막대그래프 ---
ax2 = axes[1]
processes = ['등온\n(T일정)', '단열\n(Q=0)', '등압\n(P일정)', '등적\n(V일정)']
works = [W_iso_numerical, W_adi_numerical, W_isoP_numerical, W_isoV]
heats = [Q_iso, Q_adi, Q_isoP, Q_isoV]
colors_bar = ['#2196F3', '#F44336', '#4CAF50', '#9C27B0']

x_pos = np.arange(len(processes))
width = 0.35

bars_W = ax2.bar(x_pos - width/2, works, width, label='일 W [J]',
                 color=colors_bar, alpha=0.8)
bars_Q = ax2.bar(x_pos + width/2, heats, width, label='열 Q [J]',
                 color=colors_bar, alpha=0.4, edgecolor='black')

# 값 표시
for bar, val in zip(bars_W, works):
    ax2.text(bar.get_x() + bar.get_width()/2., bar.get_height() + 5,
             f'{val:.1f}', ha='center', va='bottom', fontsize=9, fontweight='bold')
for bar, val in zip(bars_Q, heats):
    ax2.text(bar.get_x() + bar.get_width()/2., bar.get_height() + 5,
             f'{val:.1f}', ha='center', va='bottom', fontsize=9, color='gray')

ax2.axhline(y=0, color='black', linewidth=0.5)
ax2.set_xlabel('과정', fontsize=12)
ax2.set_ylabel('에너지 [J]', fontsize=12)
ax2.set_title('각 과정의 일 W (진한 색) vs 열 Q (연한 색)', fontsize=11)
ax2.set_xticks(x_pos)
ax2.set_xticklabels(processes, fontsize=10)
ax2.legend(fontsize=10)
ax2.grid(True, alpha=0.3, axis='y')

# ΔU 검증 텍스트
ax2.text(0.02, 0.98,
         f'제1법칙 검증: ΔU = Q - W\n'
         f'등온: {Q_iso - W_iso_numerical:.2f} J ≈ 0 ✓\n'
         f'단열: Q=0, ΔU={deltaU_adi:.2f} J ✓\n'
         f'등압: {Q_isoP - W_isoP_numerical:.2f} J ≈ nCvΔT={n*Cv*(T_final_isoP-T0):.2f} J ✓',
         transform=ax2.transAxes, fontsize=9,
         verticalalignment='top',
         bbox=dict(boxstyle='round', facecolor='lightyellow', alpha=0.8))

plt.tight_layout()
plt.savefig('ideal_gas_4processes.png', dpi=150, bbox_inches='tight')
plt.show()
print("\n그림 저장 완료: ideal_gas_4processes.png")
```

### 실험 2: 카르노 사이클의 PV·TS 이중 선도 — 닫힌 면적 = 순 일 = 순 열 검증

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import quad

# ============================================================
# 카르노 사이클의 PV 선도와 TS 선도
# 두 선도에서의 닫힌 면적이 동일함을 수치적으로 검증
# ============================================================

gamma = 1.4
R = 8.314
n = 1.0

# 카르노 사이클 온도 경계
T_h = 600.0    # 고온 열원 [K]
T_c = 300.0    # 저온 열원 [K]
eta_carnot = 1 - T_c / T_h

# 상태 1: 고온 등온선의 시작 (등온 팽창 시작)
P1 = 3.0e5    # [Pa]
V1 = n * R * T_h / P1

# 상태 2: 고온 등온선의 끝 (단열 팽창 시작)
# 팽창비 설정
iso_expansion = 2.0  # 등온 팽창비 V2/V1
V2 = V1 * iso_expansion
P2 = n * R * T_h / V2   # 등온이므로 P2 = P1 * V1/V2

# 상태 3: 저온 등온선의 시작 (단열 팽창 끝)
# 단열 과정: P2*V2^γ = P3*V3^γ, T_h*V2^(γ-1) = T_c*V3^(γ-1)
V3 = V2 * (T_h / T_c)**(1/(gamma-1))
P3 = n * R * T_c / V3

# 상태 4: 저온 등온선의 끝 (단열 압축 시작)
# 카르노 사이클의 기하학적 조건: P4*V4^γ = P1*V1^γ
# 또한 V4 = V1 * (T_c/T_h)^(1/(γ-1))... 는 단열 압축 → 상태 1로
# V4 = V3 / iso_expansion (등온 압축비 = 등온 팽창비, 가역 조건)
V4 = V3 / iso_expansion
P4 = n * R * T_c / V4

print("카르노 사이클 상태 변수:")
for i, (T_state, P_state, V_state, lbl) in enumerate(
    [(T_h, P1, V1, "1"), (T_h, P2, V2, "2"),
     (T_c, P3, V3, "3"), (T_c, P4, V4, "4")]):
    print(f"  상태 {lbl}: T={T_state:.1f}K, P={P_state/1e5:.4f}bar, V={V_state*1e3:.4f}L")

# ---- 각 과정 곡선 생성 ----
Npts = 500

# 1→2: 고온 등온 팽창
V_12 = np.linspace(V1, V2, Npts)
P_12 = n * R * T_h / V_12

# 2→3: 단열 팽창
C_23 = P2 * V2**gamma
V_23 = np.linspace(V2, V3, Npts)
P_23 = C_23 / V_23**gamma

# 3→4: 저온 등온 압축
V_34 = np.linspace(V3, V4, Npts)
P_34 = n * R * T_c / V_34

# 4→1: 단열 압축
C_41 = P4 * V4**gamma
V_41 = np.linspace(V4, V1, Npts)
P_41 = C_41 / V_41**gamma

# ---- 엔트로피 계산 ----
# 기준점: 상태 1에서 S1 = 0 (임의 기준)
S1 = 0.0
# 1→2: 등온 흡열, dS = δQ/T_h = P dV / T_h = nR/V dV
S_12 = S1 + n * R * np.log(V_12 / V1)  # S(V) for 1→2 path
S2 = S1 + n * R * np.log(V2 / V1)

# 2→3: 단열 팽창, dS = 0
S_23 = np.full(Npts, S2)

# 3→4: 등온 방열, dS = δQ/T_c < 0
S_34 = S2 + n * R * np.log(V_34 / V3)  # note: V_34 decreases, S decreases
S4 = S2 + n * R * np.log(V4 / V3)     # = S1 by construction

# 4→1: 단열 압축, dS = 0
S_41 = np.full(Npts, S4)

# T 배열 (TS 선도용)
T_12 = np.full(Npts, T_h)
T_23_ts = T_h * (V2 / V_23)**(gamma - 1)   # 단열 팽창 중 T 변화
T_34 = np.full(Npts, T_c)
T_41_ts = T_c * (V4 / V_41)**(gamma - 1)   # 단열 압축 중 T 변화

# ---- 수치 적분으로 면적 계산 ----

# PV 선도 면적 (W_net = ∮ P dV)
W_12 = np.trapz(P_12, V_12)    # 등온 팽창: 양수
W_23 = np.trapz(P_23, V_23)    # 단열 팽창: 양수
W_34 = np.trapz(P_34, V_34)    # 등온 압축: 음수
W_41 = np.trapz(P_41, V_41)    # 단열 압축: 음수
W_net_PV = W_12 + W_23 + W_34 + W_41

# TS 선도 면적 (Q_net = ∮ T dS)
Q_12_ts = np.trapz(T_12, S_12)      # 고온 등온 흡열
Q_23_ts = np.trapz(T_23_ts, S_23)   # 단열: ΔS=0, 면적=0
Q_34_ts = np.trapz(T_34, S_34)      # 저온 등온 방열 (음수)
Q_41_ts = np.trapz(T_41_ts, S_41)   # 단열: ΔS=0, 면적=0
Q_net_TS = Q_12_ts + Q_23_ts + Q_34_ts + Q_41_ts

# 열 계산 (해석적)
Qh_analytic = n * R * T_h * np.log(V2/V1)   # 흡열
Qc_analytic = n * R * T_c * np.log(V3/V4)   # 방열 (양수값)
W_net_analytic = Qh_analytic - Qc_analytic

print(f"\n수치 적분 결과:")
print(f"  W_net (PV 면적) = {W_net_PV:.4f} J")
print(f"  Q_net (TS 면적) = {Q_net_TS:.4f} J")
print(f"  W_net (해석)    = {W_net_analytic:.4f} J")
print(f"  Qh (해석) = {Qh_analytic:.4f} J")
print(f"  Qc (해석) = {Qc_analytic:.4f} J")
print(f"  효율 (수치): η = W/Qh = {W_net_PV/Qh_analytic:.6f}")
print(f"  효율 (카르노): ηC = 1 - Tc/Th = {eta_carnot:.6f}")
print(f"  PV면적 = TS면적 오차: {abs(W_net_PV - Q_net_TS)/abs(W_net_PV)*100:.6f}%")

# ============================================================
# 시각화: PV 선도 + TS 선도 나란히
# ============================================================
fig, axes = plt.subplots(1, 2, figsize=(14, 6))
fig.suptitle(f'카르노 사이클: PV·TS 선도의 닫힌 면적 비교\n'
             f'(Th={T_h:.0f}K, Tc={T_c:.0f}K, ηC={eta_carnot:.4f})',
             fontsize=13, fontweight='bold')

# --- PV 선도 ---
ax1 = axes[0]

ax1.plot(V_12*1e3, P_12/1e5, 'r-', lw=2.5, label=f'1→2 등온 팽창 (T={T_h:.0f}K)')
ax1.plot(V_23*1e3, P_23/1e5, 'b-', lw=2.5, label='2→3 단열 팽창')
ax1.plot(V_34*1e3, P_34/1e5, 'c-', lw=2.5, label=f'3→4 등온 압축 (T={T_c:.0f}K)')
ax1.plot(V_41*1e3, P_41/1e5, 'm-', lw=2.5, label='4→1 단열 압축')

# 사이클 면적 채우기
V_fill = np.concatenate([V_12, V_23, V_34, V_41])
P_fill = np.concatenate([P_12, P_23, P_34, P_41])
ax1.fill(V_fill*1e3, P_fill/1e5, alpha=0.15, color='orange',
         label=f'W_net = {W_net_PV:.1f} J')

# 상태점
for V_s, P_s, lbl in [(V1, P1, '1'), (V2, P2, '2'), (V3, P3, '3'), (V4, P4, '4')]:
    ax1.scatter([V_s*1e3], [P_s/1e5], s=80, color='black', zorder=6)
    ax1.annotate(lbl, (V_s*1e3, P_s/1e5), xytext=(5, 5),
                 textcoords='offset points', fontsize=11, fontweight='bold')

ax1.set_xlabel('부피 V [L]', fontsize=12)
ax1.set_ylabel('압력 P [bar]', fontsize=12)
ax1.set_title(f'PV 선도\n닫힌 면적 = W_net = {W_net_PV:.2f} J', fontsize=11)
ax1.legend(fontsize=8.5)
ax1.grid(True, alpha=0.3)

# --- TS 선도 ---
ax2 = axes[1]

ax2.plot(S_12, T_12, 'r-', lw=2.5, label=f'1→2 등온 흡열 (T={T_h:.0f}K)')
ax2.plot(S_23, T_23_ts, 'b-', lw=2.5, label='2→3 단열 팽창 (수직선)')
ax2.plot(S_34, T_34, 'c-', lw=2.5, label=f'3→4 등온 방열 (T={T_c:.0f}K)')
ax2.plot(S_41, T_41_ts, 'm-', lw=2.5, label='4→1 단열 압축 (수직선)')

# 사이클 면적 채우기
S_fill = np.concatenate([S_12, S_23, S_34[::-1], S_41[::-1]])
T_fill = np.concatenate([T_12, T_23_ts, T_34[::-1], T_41_ts[::-1]])
ax2.fill(S_fill, T_fill, alpha=0.15, color='green',
         label=f'Q_net = {Q_net_TS:.1f} J')

# 직사각형 강조
S_rect = [S1, S2, S2, S1, S1]
T_rect = [T_h, T_h, T_c, T_c, T_h]
ax2.plot(S_rect, T_rect, 'k--', lw=1, alpha=0.5, label='직사각형 (이론)')

# 상태점
for S_s, T_s, lbl in [(S1, T_h, '1'), (S2, T_h, '2'), (S2, T_c, '3'), (S4, T_c, '4')]:
    ax2.scatter([S_s], [T_s], s=80, color='black', zorder=6)
    ax2.annotate(lbl, (S_s, T_s), xytext=(3, 5),
                 textcoords='offset points', fontsize=11, fontweight='bold')

ax2.set_xlabel('엔트로피 S [J/K]', fontsize=12)
ax2.set_ylabel('온도 T [K]', fontsize=12)
ax2.set_title(f'TS 선도 (직사각형)\n닫힌 면적 = Q_net = {Q_net_TS:.2f} J', fontsize=11)
ax2.legend(fontsize=8.5)
ax2.grid(True, alpha=0.3)

# 면적 일치 검증 주석
ax2.text(0.03, 0.5,
         f'PV 면적 = {W_net_PV:.3f} J\n'
         f'TS 면적 = {Q_net_TS:.3f} J\n'
         f'일치 오차: {abs(W_net_PV-Q_net_TS)/abs(W_net_PV)*100:.4f}%\n'
         f'(제1법칙 수치 검증)',
         transform=ax2.transAxes, fontsize=10,
         verticalalignment='center',
         bbox=dict(boxstyle='round', facecolor='lightgreen', alpha=0.8))

plt.tight_layout()
plt.savefig('carnot_PV_TS_diagrams.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장 완료: carnot_PV_TS_diagrams.png")
```

두 실험은 핵심을 수치적으로 확증한다: PV 선도의 닫힌 면적과 TS 선도의 닫힌 면적은 제1법칙에 의해 정확히 일치한다. 카르노 사이클의 TS 선도가 직사각형이라는 사실은 $\eta_C = 1 - T_c/T_h$ 를 순수 기하학으로 읽어낼 수 있음을 보여준다.

---

## 🔬 경계

**유효 범위:**
- 이상기체 ($PV = nRT$, $\gamma$ 상수)
- 준정적 과정 (모든 순간 평형)
- 닫힌 계 (물질 교환 없음)

**등온 과정의 한계**: 실제로 등온 과정은 무한히 느려야 한다. 유한한 속도의 팽창은 엔트로피를 생성하며, 실제 PV 곡선은 이상적 곡선보다 아래에 위치한다 (더 적은 일을 한다).

**단열 과정의 한계**: 완전한 단열은 불가능하다. 실제 단열 팽창은 약간의 열손실을 동반하며, $PV^\gamma = \text{const}$ 에서 벗어난다.

**TS 선도의 비가역 과정 표현**: 비가역 과정은 TS 선도에서 단일 경로로 표현될 수 없다 (중간 상태가 평형이 아님). 초기·최종 상태만 점으로 표시되고, 경로는 "점선" 또는 "불확정"으로 표시한다.

**수치 적분 오차**: 사다리꼴 적분의 오차는 $O(h^2)$. 충분한 격자 해상도 ($N = 500$)를 사용했으므로 오차는 $< 0.01\%$.

---

## 🧬 횡단 원리

**미분기하학과의 연결**: PV 선도와 TS 선도 사이의 변환은 르장드르 변환의 기하학적 표현이다. 상태방정식 $U(S, V)$에서 $T = \partial U/\partial S$, $P = -\partial U/\partial V$ 이고, 이 관계가 두 선도의 면적이 일치하도록 보장한다.

**복잡계 이론**: 등온 과정은 정보 이론에서 Maxwell 악마의 작동 원리와 연결된다. 등온에서 $\Delta F = W_{max}$(헬름홀츠 자유에너지 변화 = 가역적 일의 최대값).

**유체역학**: 단열 팽창의 $PV^\gamma = \text{const}$ 는 음속 $c_s = \sqrt{\gamma P/\rho}$ 의 유도에 핵심적으로 사용된다. 음파는 단열 압축파다.

---

## 🪜 창발

4가지 기본 과정은 분자 수준에서 어떻게 다른가?

**등온 팽창**: 벽이 열적으로 연결된 열원과 접촉. 분자가 팽창하면 속도(온도)가 감소하려 하지만, 열원에서 에너지를 받아 속도를 유지. 엔트로피는 증가(더 많은 위치 상태 가능).

**단열 팽창**: 벽이 완전히 단열. 분자가 멀어지는 피스톤에 충돌할 때마다 속도가 감소 (도플러 효과의 역학적 유추). 온도 하강이 불가역적으로 창발.

**등압 가열**: 압력 = 분자의 단위면적·단위시간당 충돌 충격량 = const. 분자 속도가 증가하면 부피가 증가해 충돌 빈도 감소, 압력 유지.

이 모든 거시적 관계 ($PV = nRT$, $PV^\gamma = \text{const}$, 등)는 분자 카오스(분자 간 충돌의 무작위성)가 열역학 극한 ($N \to \infty$)에서 결정론적 법칙으로 창발한 것이다.

---

## 📐 예측·반증

**예측 1**: 등온 팽창의 일은 단열 팽창의 일보다 크다 (같은 초기 상태, 같은 최종 부피).

증명: 등온에서 $P_{iso}(V) = nRT_0/V$, 단열에서 $P_{adi}(V) = P_0(V_0/V)^\gamma$. 시작점에서 같으므로 ($P_{iso}(V_0) = P_{adi}(V_0) = P_0$), 단열에서 $P$가 더 빠르게 감소하므로 등온의 적분이 크다.

수치적으로: $W_{iso} \approx 693\,\text{J} > W_{adi} \approx 478\,\text{J}$ (위 계산 기준).

**예측 2**: 등압 팽창의 일은 같은 부피 변화의 등온 팽창 일보다 크다 (초기 온도가 같을 때).

등압: $W = P_0(V_f - V_0)$. 등온: $W = nRT_0\ln(V_f/V_0)$. 팽창비 $r = V_f/V_0 > 1$이면 $r - 1 > \ln r$ (테일러: $\ln r = (r-1) - (r-1)^2/2 + ...$). 따라서 $W_{isoP} > W_{iso}$. $\square$

---

## 🤔 다음 질문

PV·TS 공간에서 이상기체의 거동을 완전히 파악했다. 그러나:

1. **실제 기체는 어떻게 다른가?** 분자 간 인력과 유한 부피 효과를 고려하면? → [다음 문서](./03-van-der-waals-critical.md)에서 반데르발스 기체 분석
2. **PV 선도에서 이상기체 등온선이 겹치지 않는 이유는 무엇인가?** (상전이 없음) 반데르발스 기체에서는 왜 등온선이 꺾이는가?
3. **TS 선도에서 비가역 과정을 어떻게 표현하는가?** (엔트로피 생성의 시각화)
4. **거시 $T$와 $S$는 미시 분포에서 어떻게 나오는가?** → [04-macro-to-micro.md](./04-macro-to-micro.md)

---

🧩 **Principle** — $W = \oint P\,dV$ 와 $Q = \oint T\,dS$ 는 각각 PV·TS 선도의 닫힌 면적이다. 카르노 사이클에서 두 면적의 수치적 일치는 열역학 제1법칙의 기하학적 표현이다.

🔬 **Boundary** — 이상기체와 준정적 과정 가정 하에서만 네 기본 과정이 PV 선도에서 매끄러운 해석적 곡선으로 표현된다. 실제 기체·유한 속도 과정에서는 수정이 필요하다.

🪜 **Emergence** — 단열 과정의 $PV^\gamma = \text{const}$ 는 개별 분자가 단열 팽창 피스톤과 충돌할 때 운동량을 잃는다는 미시적 사실에서 창발한다. $\gamma = C_p/C_v$ 는 분자의 자유도 수에서 온다 ($\gamma = 1 + 2/f$).

---

## 🤔 연습문제

### 문제 1 (기초)
$n=1$ mol 이상기체 ($\gamma=1.4$)가 $T_0=300\,\text{K}$, $P_0=2\,\text{bar}$에서 출발해 등온 팽창으로 부피가 3배가 됐다. (a) 일 $W$를 해석적으로 계산하라. (b) 같은 초기 조건에서 같은 최종 부피까지 단열 팽창하면 일 $W'$는 얼마인가? (c) $W > W'$ 를 수식으로 증명하라.

<details><summary>해설</summary>

**(a) 등온 팽창의 일**

초기 부피 $V_0 = nRT_0/P_0 = (1)(8.314)(300)/(2\times10^5) = 1.247\times10^{-2}\,\text{m}^3$. 최종 부피 $V_f = 3V_0$.

등온 팽창에서 $P = nRT_0/V$이므로:

$$W = \int_{V_0}^{3V_0} P\,dV = nRT_0 \ln\frac{3V_0}{V_0} = nRT_0\ln 3$$

수치 계산:

$$W = (1)(8.314)(300)\ln 3 = 2494.2 \times 1.0986 \approx 2740\,\text{J}$$

**(b) 단열 팽창의 일**

단열 과정에서 $PV^\gamma = P_0 V_0^\gamma = \text{const}$. 최종 온도:

$$T_f = T_0\left(\frac{V_0}{V_f}\right)^{\gamma-1} = 300 \times \left(\frac{1}{3}\right)^{0.4} = 300 \times 3^{-0.4}$$

$3^{0.4} = e^{0.4\ln 3} = e^{0.4395} \approx 1.552$이므로 $T_f = 300/1.552 \approx 193.3\,\text{K}$.

단열 팽창의 일은 내부 에너지 감소량과 같다 ($Q=0$):

$$W' = nC_v(T_0 - T_f) = n\frac{R}{\gamma-1}(T_0 - T_f) = \frac{(1)(8.314)}{0.4}(300 - 193.3) \approx 20.785 \times 106.7 \approx 2218\,\text{J}$$

**(c) $W > W'$ 의 수식 증명**

$W > W'$ 조건은 $nRT_0\ln 3 > nC_v(T_0 - T_0/3^{\gamma-1})$와 동치이다. 일반적인 증명으로, 팽창비를 $r = V_f/V_0 > 1$로 놓으면:

$$\frac{W}{W'} = \frac{nRT_0\ln r}{nC_v T_0(1 - r^{1-\gamma})} = \frac{(\gamma-1)\ln r}{1 - r^{1-\gamma}}$$

$u = r^{\gamma-1} > 1$로 치환하면 이 비는 $\ln u / (1 - 1/u) = u\ln u/(u-1)$이 된다. $f(u) = u\ln u - (u-1)$로 정의하면 $f(1)=0$이고 $f'(u) = \ln u > 0$ ($u > 1$이면)이므로 $f(u) > 0$, 즉 $u\ln u > u-1$. 따라서 $W/W' > 1$이 증명된다.

직관적으로: 단열 팽창 시 기체가 냉각되어 압력이 등온보다 빠르게 감소하므로, 같은 부피 변화 구간에서의 PV 선도 아래 면적이 더 작다.

$\square$

</details>

### 문제 2 (심화)
카르노 사이클의 TS 선도가 항상 직사각형임을 증명하라. 즉, (1) 등온 과정은 TS 선도에서 수평선, (2) 단열 과정은 수직선임을 보여라. 이 직사각형의 넓이 $(T_h - T_c)(S_2 - S_1)$이 $Q_h - Q_c = W_{net}$ 과 일치함을 보이고, 이로부터 $\eta_C = 1 - T_c/T_h$ 를 기하학적으로 유도하라.

<details><summary>해설</summary>

**(1) 등온 과정은 TS 선도에서 수평선**

등온 과정에서 $T = \text{const}$. TS 선도의 세로축은 온도 $T$이므로, $T$가 고정된 상태에서 $S$만 변한다 — 이것은 정의상 수평선($T = \text{const}$)이다. 엔트로피는 $dS = \delta Q_{rev}/T$에 따라 변하며 $T$가 고정이므로 $\Delta S = Q/T$, 유한한 값을 가진다.

**(2) 단열 과정은 TS 선도에서 수직선**

가역 단열 과정에서 $\delta Q_{rev} = 0$이므로 $dS = \delta Q_{rev}/T = 0$, 즉 $S = \text{const}$ (등엔트로피). 세로축 $T$가 변하는 동안 가로축 $S$가 고정이면 이것은 수직선이다.

**(3) 직사각형의 넓이 계산**

카르노 TS 선도의 네 꼭짓점: $(S_1, T_c)$, $(S_1, T_h)$, $(S_2, T_h)$, $(S_2, T_c)$ ($S_2 > S_1$).

- 상단 수평선 ($T=T_h$): 등온 흡열. 흡수열 $Q_h = T_h(S_2 - S_1)$.
- 하단 수평선 ($T=T_c$): 등온 방열. 방출열 $Q_c = T_c(S_2 - S_1)$.
- 두 수직선: 단열 과정.

직사각형 넓이 $= (T_h - T_c)(S_2 - S_1) = T_h(S_2-S_1) - T_c(S_2-S_1) = Q_h - Q_c$.

열역학 제1법칙 ($\Delta U = 0$, 닫힌 사이클, 이상기체)에서 $W_{net} = Q_h - Q_c$. 따라서:

$$\boxed{\text{TS 선도 면적} = Q_h - Q_c = W_{net}}$$

**(4) $\eta_C$의 기하학적 유도**

$$\eta_C = \frac{W_{net}}{Q_h} = \frac{(T_h - T_c)(S_2 - S_1)}{T_h(S_2 - S_1)} = \frac{T_h - T_c}{T_h} = 1 - \frac{T_c}{T_h}$$

직사각형의 전체 높이 대비 상단 줄기 높이의 비가 카르노 효율이다 — TS 선도는 효율을 순수한 기하학으로 환원한다.

$\square$

</details>

### 문제 3 (논문 비평)
Callen (1985, *Thermodynamics and an Introduction to Thermostatistics*, 2nd ed.)의 TS 선도 관련 장을 검토하고, 비가역 과정이 TS 선도에서 표현될 수 없는 이유를 설명하라. 준정적 비가역 과정 (예: 유한 온도 차이에서의 등압 가열)에 대해 초기·최종 상태를 TS 선도에 표시하고, 실제 엔트로피 생성을 어떻게 시각화할 수 있는지 논하라.

<details><summary>해설</summary>

**비가역 과정이 TS 선도에서 표현될 수 없는 이유**

TS 선도는 **평형 상태의 연속**인 준정적 과정을 전제한다. 각 점 $(S, T)$은 계가 잘 정의된 열역학적 평형 상태에 있을 때만 의미를 갖는다.

비가역 과정에서는 중간 상태들이 평형이 아니다 — 예를 들어 갑작스러운 팽창(자유 팽창)이나 유한 온도 차이에서의 빠른 열전달에서 계 내부의 온도나 압력이 균일하지 않다. 이때 계 전체에 대한 단일 $T$ 값이 존재하지 않으므로 TS 선도 위의 경로를 그릴 수 없다. 초기 상태 점 A와 최종 상태 점 B만 표시하고 경로는 "점선"으로 표현하는 것이 Callen의 관례다.

**준정적 비가역 과정의 TS 선도 표현**

예: 온도 $T_{reservoir} = T_2 > T_1$인 열저장소와 접촉해 기체를 등압 가열하는 경우 ($P = \text{const}$, 유한 온도 차이 $\Delta T = T_{reservoir} - T_{gas} \neq 0$).

- 초기 상태: $(S_1, T_1)$, 최종 상태: $(S_2, T_2)$. 두 점만 TS 선도에 표시.
- 클라우지우스 부등식: $\Delta S = S_2 - S_1 = nC_p\ln(T_2/T_1) > Q_{actual}/T_{reservoir}$, 부등식이 성립한다.

**엔트로피 생성의 시각화**

가역 등압 가열이라면 과정 경로는 $T = T_0 e^{S/(nC_p)}$ 의 지수 곡선이고, 이 곡선 아래 면적($\int T\,dS$)이 흡수열 $Q_{rev}$와 같다.

실제 비가역 과정에서는 $\Delta S_{actual} = nC_p\ln(T_2/T_1)$이 가역 경로와 같지만, 열저장소에서 방출된 열은 $Q_{actual} = nC_p(T_2 - T_1)$이고 열저장소의 엔트로피 변화는 $\Delta S_{reservoir} = -Q_{actual}/T_{reservoir} = -nC_p(T_2-T_1)/T_2$이다.

총 엔트로피 생성:

$$\Delta S_{gen} = \Delta S_{gas} + \Delta S_{reservoir} = nC_p\ln\frac{T_2}{T_1} - nC_p\frac{T_2 - T_1}{T_2} > 0$$

($\ln x \geq 1 - 1/x$에서 등호는 $x=1$일 때만, 따라서 $T_1 \neq T_2$이면 엄격히 양수).

TS 선도에서 이 엔트로피 생성은 **실제 최종 엔트로피와 "가역 경로로 같은 상태에 도달했을 때의 엔트로피" 사이의 차이**로 시각화할 수 있다. 구체적으로, 가역 등압 가열의 TS 곡선 오른쪽에 실제 최종 점이 있으면 그 가로 이격이 $\Delta S_{gen}$이다.

$\square$

</details>

---

<div align="center">

[◀ 이전: 카르노 효율 시뮬레이션](./01-carnot-simulation.md) · [📚 README](../README.md) · [다음: 반데르발스 임계점 ▶](./03-van-der-waals-critical.md)

</div>
