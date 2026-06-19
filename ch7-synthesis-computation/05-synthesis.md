# 🔥 종합: 온도는 분포의 성질, 엔트로피는 시간의 화살

*"법칙들은 섬이 아니다. 카르노의 한계, 볼츠만의 엔트로피, 깁스의 자유에너지 — 이 모두는 하나의 대륙에서 솟아난 봉우리들이다. 분배함수 $Z$가 그 지반이다."*

---

## 🎯 핵심 질문

**열역학의 거시 법칙과 미시 통계는 하나의 수학적 구조로 통합될 수 있는가?**

이 마지막 문서에서 Chapter 7의 모든 실마리를 하나로 묶는다:

1. **카르노 효율** (문서 01): $\eta_C = 1 - T_c/T_h$ 는 엔트로피 상태함수의 귀결
2. **PV·TS 면적** (문서 02): $W = \oint P\,dV$, $Q = \oint T\,dS$ 의 기하학적 일치
3. **반데르발스 임계점** (문서 03): 분자 상호작용에서 창발하는 상전이
4. **미시 온도** (문서 04): $T = (\partial S/\partial E)^{-1}$, 볼츠만 분포의 도출

이 모든 것이 **분배함수 $Z(T, V, N)$ 하나**로부터 유도된다:

$$Z = \sum_i e^{-E_i/k_BT} \implies F = -k_BT\ln Z \implies S = -\frac{\partial F}{\partial T}, \quad P = -\frac{\partial F}{\partial V}, \quad \mu = \frac{\partial F}{\partial N}$$

이 사슬을 수치로 완전히 검증하고, L2 통계역학과 L6 엔트로피-시간으로의 다리를 놓는다.

---

## 🌍 어디서 나타나나

이 장의 종합은 물리학의 모든 스케일에 걸쳐 있다:

- **분자 단위**: 분배함수 → 화학 반응 평형 상수 $K_{eq} = e^{-\Delta G/RT}$
- **재료 과학**: 자유에너지 최소화 → 합금의 상태도, 결정 성장
- **생물 물리**: 단백질 접힘은 자유에너지 지형(free energy landscape)의 최솟값 탐색
- **우주론**: 빅뱅 이후 우주의 엔트로피 증가 → 시간의 방향성
- **정보 과학**: 알고리즘의 계산 복잡도와 열역학적 엔트로피 생성의 Landauer 원리

---

## 🔍 직관의 함정

**함정 1**: "엔트로피는 어디서나 증가한다"

닫힌 계(고립계)에서만 항상 증가한다. 열린 계(생명체, 냉장고 내부)에서는 국소 엔트로피가 감소할 수 있다 — 대신 환경의 엔트로피가 더 크게 증가한다. 전체(우주)의 엔트로피는 항상 증가한다.

**함정 2**: "자유에너지 최소화 = 에너지 최소화"

아니다. 자유에너지 $F = E - TS$는 에너지 $E$와 엔트로피 기여 $-TS$의 경쟁이다. 고온에서는 엔트로피 항이 지배하므로, 에너지가 높아도 엔트로피가 충분히 크다면 그 상태가 더 안정하다. 이것이 상전이의 본질이다.

**함정 3**: "분배함수는 어렵다. 실용적인 열역학에는 필요 없다"

분배함수 없이도 거시 열역학은 작동한다 — 그러나 "왜"를 설명하지 못한다. 비열의 온도 의존성, 슈트키 이상, 흑체 복사, 화학 평형 — 이 모두는 분배함수 없이는 유도가 아닌 경험 공식에 그친다.

**함정 4**: "엔트로피 증가가 시간의 방향을 만든다"

더 정확하게는: **낮은 엔트로피의 초기 조건**이 시간의 화살을 만든다. 기초 물리 법칙(뉴턴, 슈뢰딩거, 디랙)은 시간 역전 대칭이다. 엔트로피 증가는 이 법칙들에 추가로 낮은 엔트로피 초기 조건을 부과할 때만 나타난다. 왜 초기 우주의 엔트로피가 낮았는가 — 이것이 아직 해결되지 않은 심오한 질문이다.

---

## ⚙️ 제1원리 유도

### 분배함수에서 모든 열역학 함수로

계의 미시 에너지 준위 $\{E_i\}$와 온도 $T$가 주어질 때, 정준 앙상블(canonical ensemble)에서:

$$Z(T, V, N) = \sum_i e^{-E_i/k_BT} = \sum_i e^{-\beta E_i}$$

여기서 $\beta \equiv 1/(k_BT)$.

**헬름홀츠 자유에너지**:

$$\boxed{F = -k_BT\ln Z = -\frac{1}{\beta}\ln Z}$$

이것은 단순한 정의가 아니라 **자유에너지 = 최대 가역일**이라는 열역학 관계에서 도출된다.

**엔트로피**: 열역학에서 $dF = -SdT - PdV + \mu dN$ 이므로:

$$\boxed{S = -\left(\frac{\partial F}{\partial T}\right)_{V,N} = k_B\ln Z + k_B T \frac{\partial \ln Z}{\partial T}}$$

직접 계산하면:

$$S = k_B\left(\ln Z + \beta\langle E\rangle\right) = -k_B\sum_i p_i \ln p_i$$

여기서 $p_i = e^{-\beta E_i}/Z$. 이것이 깁스-볼츠만 엔트로피 공식이다. $\square$

**내부 에너지**:

$$\langle E\rangle = -\frac{\partial \ln Z}{\partial \beta} = k_BT^2\frac{\partial \ln Z}{\partial T}$$

**압력**:

$$P = -\left(\frac{\partial F}{\partial V}\right)_{T,N} = k_BT\frac{\partial \ln Z}{\partial V}$$

**화학 포텐셜**:

$$\mu = \left(\frac{\partial F}{\partial N}\right)_{T,V} = -k_BT\frac{\partial \ln Z}{\partial N}$$

이상기체의 경우 $Z = (z_{single})^N/N!$ ($z_{single}$: 단입자 분배함수)이면, 이로부터 $PV = Nk_BT$가 유도된다. $\square$

### 엔트로피가 상태 함수임의 통계역학적 증명

엔트로피가 상태 함수라는 것은 경로에 무관하게 두 평형 상태 사이의 $\Delta S$가 고유하게 정의된다는 것이다.

$S = k_B\ln\Omega(E,V,N)$ 으로 정의되면, $\Omega$는 평형 거시 상태 $(E, V, N)$의 함수이므로 $S$도 마찬가지로 상태의 함수다. 경로에 의존하지 않는다.

카르노 사이클에서 $\Delta S_{total} = 0$ 임을 확인하자:

$$\Delta S_{1\to2} = Q_h/T_h, \quad \Delta S_{3\to4} = -Q_c/T_c$$

가역 카르노 사이클에서: $Q_h/T_h = Q_c/T_c$ (이것이 $\eta_C = 1 - T_c/T_h$의 유도 근거). 따라서:

$$\Delta S_{total} = Q_h/T_h - Q_c/T_c = 0 \quad (\text{가역 사이클})$$

비가역 과정에서는 $\Delta S_{total} > 0$. $\square$

### 자유에너지 원리와 상전이

일정 온도·부피에서 계는 자유에너지 $F$를 최소화하는 상태로 이완된다. 이것이 평형의 통계역학적 의미다.

2상(액체·기체)이 공존할 때 화학 포텐셜이 같아야 한다:

$$\mu_{liq}(T, P) = \mu_{gas}(T, P)$$

분배함수 언어로: $F_{liq}/N = F_{gas}/N$ → 두 상의 몰 자유에너지가 같다.

클라우지우스-클라페이론 방정식은 이 조건의 $T$-편미분에서 나온다:

$$\frac{dP}{dT} = \frac{L}{T\Delta v}$$

여기서 $L$은 잠열, $\Delta v = v_{gas} - v_{liq}$. $\square$

---

## 🧪 실험·관측 증거

### 실험 1: 통합 시각화 — 카르노 효율, 경로 독립 엔트로피, 자유에너지 지형

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import quad

# ============================================================
# 종합 시각화 1: 카르노 효율, 엔트로피 상태함수, 자유에너지 지형
# 세 가지 핵심 결과를 하나의 그림에서 통합 표현
# ============================================================

k_B = 1.38e-23   # 볼츠만 상수
R = 8.314        # 기체 상수
gamma = 1.4      # 이원자 이상기체 비열비

# ============================================================
# 1-A. 카르노 효율의 보편성: 다양한 냉각·가열 온도에서 시각화
# ============================================================
Tc_range = np.linspace(100, 800, 100)   # 저온 열원 [K]
Th_values = [500, 700, 900, 1200]       # 고온 열원 [K]
colors_carnot = ['#1565C0', '#2E7D32', '#F57F17', '#B71C1C']

fig, axes = plt.subplots(2, 3, figsize=(16, 10))
fig.suptitle('Chapter 7 종합: 온도는 분포의 성질, 엔트로피는 시간의 화살',
             fontsize=13, fontweight='bold')

# (1,1) 카르노 효율 곡선
ax1 = axes[0, 0]
for Th, col in zip(Th_values, colors_carnot):
    Tc_valid = Tc_range[Tc_range < Th]
    eta_C = 1 - Tc_valid / Th
    ax1.plot(Tc_valid, eta_C * 100, color=col, lw=2.5,
             label=f'$T_h$ = {Th} K')
ax1.set_xlabel('저온 열원 $T_c$ [K]', fontsize=11)
ax1.set_ylabel('카르노 효율 $\\eta_C$ [%]', fontsize=11)
ax1.set_title('카르노 효율 $\\eta_C = 1 - T_c/T_h$', fontsize=11)
ax1.legend(fontsize=8.5)
ax1.grid(True, alpha=0.3)
ax1.fill_between([100, 800], 100, 0, alpha=0.05, color='red')
ax1.text(400, 90, '2법칙 금지 영역\n(η>ηC 불가능)', fontsize=9,
         ha='center', color='darkred',
         bbox=dict(boxstyle='round', facecolor='lightyellow', alpha=0.6))

# ============================================================
# 1-B. 엔트로피 상태함수: 두 경로를 비교
# 이상기체 (T1,V1) → (T2,V2) 를 두 다른 경로로 이동
# 경로 1: 등온 팽창 → 등적 가열
# 경로 2: 등적 가열 → 등온 팽창
# 두 경로의 ΔS가 같아야 함 (상태함수 증명)
# ============================================================
n = 1.0     # 몰수
T1, V1 = 300.0, 0.01  # 초기 상태 [K, m³]
T2, V2 = 600.0, 0.02  # 최종 상태

Cv = R / (gamma - 1)

# 경로 1: (T1,V1) → (T1,V2) → (T2,V2)
# 1a: 등온 팽창 (T1 고정, V1→V2)
dS_1a = n * R * np.log(V2/V1)  # dS_iso = nR ln(V2/V1)
# 1b: 등적 가열 (V2 고정, T1→T2)
dS_1b = n * Cv * np.log(T2/T1)  # dS_isoV = nCv ln(T2/T1)
dS_path1 = dS_1a + dS_1b

# 경로 2: (T1,V1) → (T2,V1) → (T2,V2)
# 2a: 등적 가열 (V1 고정, T1→T2)
dS_2a = n * Cv * np.log(T2/T1)
# 2b: 등온 팽창 (T2 고정, V1→V2)
dS_2b = n * R * np.log(V2/V1)
dS_path2 = dS_2a + dS_2b

# 일반식: 이상기체의 엔트로피 ΔS = nCv ln(T2/T1) + nR ln(V2/V1)
dS_exact = n * Cv * np.log(T2/T1) + n * R * np.log(V2/V1)

ax2 = axes[0, 1]

# TS 공간에서 두 경로 시각화
# 경로 1
T_path1 = np.array([T1, T1, T2])
S_path1_cumulative = np.array([0, dS_1a, dS_1a + dS_1b])

T_smooth1a = np.full(50, T1)
S_smooth1a = np.linspace(0, dS_1a, 50)
T_smooth1b = np.linspace(T1, T2, 50)
S_smooth1b = np.full(50, dS_1a) + n * Cv * np.log(T_smooth1b / T1)
S_path1_cont = np.concatenate([S_smooth1a, S_smooth1b])
T_path1_cont = np.concatenate([T_smooth1a, T_smooth1b])

# 경로 2
T_smooth2a = np.linspace(T1, T2, 50)
S_smooth2a = n * Cv * np.log(T_smooth2a / T1)
T_smooth2b = np.full(50, T2)
S_smooth2b = np.linspace(dS_2a, dS_2a + dS_2b, 50)
S_path2_cont = np.concatenate([S_smooth2a, S_smooth2b])
T_path2_cont = np.concatenate([T_smooth2a, T_smooth2b])

ax2.plot(S_path1_cont, T_path1_cont, 'b-', lw=2.5, label='경로 1: 등온→등적')
ax2.plot(S_path2_cont, T_path2_cont, 'r--', lw=2.5, label='경로 2: 등적→등온')
ax2.scatter([0, dS_exact], [T1, T2], s=120, color='black', zorder=7)
ax2.annotate('초기 상태\n(T1,S=0)', (0, T1), xytext=(-0.3, 320), fontsize=9)
ax2.annotate(f'최종 상태\n(T2,ΔS={dS_exact:.3f})', (dS_exact, T2),
             xytext=(dS_exact + 0.1, T2 - 40), fontsize=9)

ax2.set_xlabel('엔트로피 변화 $\\Delta S$ [J/K]', fontsize=11)
ax2.set_ylabel('온도 T [K]', fontsize=11)
ax2.set_title('엔트로피는 상태함수\n(경로 무관)', fontsize=11)
ax2.legend(fontsize=9)
ax2.grid(True, alpha=0.3)
ax2.text(0.02, 0.7,
         f'경로 1: ΔS = {dS_path1:.5f} J/K\n'
         f'경로 2: ΔS = {dS_path2:.5f} J/K\n'
         f'해석값:  ΔS = {dS_exact:.5f} J/K\n'
         f'오차: {abs(dS_path1-dS_path2):.2e} J/K',
         transform=ax2.transAxes, fontsize=9,
         bbox=dict(boxstyle='round', facecolor='lightgreen', alpha=0.8))

print("엔트로피 상태함수 검증:")
print(f"  경로 1 ΔS = {dS_path1:.6f} J/K")
print(f"  경로 2 ΔS = {dS_path2:.6f} J/K")
print(f"  해석값  ΔS = {dS_exact:.6f} J/K")
print(f"  두 경로 차이: {abs(dS_path1-dS_path2):.2e} J/K")

# ============================================================
# 1-C. 자유에너지 지형: 상전이에서의 이중 우물 구조
# 깁스 자유에너지 G(T, 질서 파라미터 m)
# 란다우 이론: G = a(T)(m²/2) + b(m⁴/4) 모델
# ============================================================
ax3 = axes[0, 2]

m = np.linspace(-2, 2, 500)   # 질서 파라미터 (예: 자화)
b_coeff = 1.0                  # 4차 계수 (양수: 안정)
Tc_landau = 1.0               # 란다우 임계 온도 (단위화)
T_list_landau = [0.5, 0.8, 1.0, 1.2, 1.5]
colors_landau = ['#1A237E', '#1976D2', '#FF8F00', '#E53935', '#880E4F']

for T_L, col_L in zip(T_list_landau, colors_landau):
    a_coeff = T_L - Tc_landau   # a(T) = T - Tc (부호 변환에서 상전이)
    G = a_coeff * m**2 / 2 + b_coeff * m**4 / 4
    G_shifted = G - G.min()     # 최솟값을 0으로 이동 (시각화 편의)
    ls = '-' if T_L <= Tc_landau else '--'
    ax3.plot(m, G_shifted, color=col_L, lw=2, ls=ls,
             label=f'T = {T_L:.1f} Tc {"(T<Tc)" if T_L < Tc_landau else ""}')

# 임계점 표시
ax3.axvline(x=0, color='gray', lw=0.8, alpha=0.5)
ax3.axhline(y=0, color='gray', lw=0.8, alpha=0.5)
ax3.set_xlabel('질서 파라미터 $m$', fontsize=11)
ax3.set_ylabel('자유에너지 $G(m) - G_{min}$', fontsize=11)
ax3.set_title('란다우 자유에너지 지형\n$G = a(T)m^2/2 + bm^4/4$', fontsize=11)
ax3.legend(fontsize=8.5)
ax3.grid(True, alpha=0.3)
ax3.set_ylim(-0.1, 2)
ax3.text(0.5, 0.7,
         '$T > T_c$: 단일 우물 (m=0 안정)\n$T < T_c$: 이중 우물 (m≠0 안정)\n상전이 = 우물 형태 변화',
         transform=ax3.transAxes, fontsize=9,
         bbox=dict(boxstyle='round', facecolor='lightyellow', alpha=0.8))

# ============================================================
# 1-D. 엔트로피 생성과 시간의 화살 (비가역 혼합)
# ============================================================
ax4 = axes[1, 0]
# 두 이상기체가 혼합될 때 엔트로피 변화 (깁스 혼합 엔트로피)
# ΔS_mix = -nR Σ x_i ln x_i, x_i = 몰분율
x1_range = np.linspace(0.001, 0.999, 500)
x2_range = 1 - x1_range
dS_mix = -R * (x1_range * np.log(x1_range) + x2_range * np.log(x2_range))

ax4.plot(x1_range, dS_mix, 'b-', lw=2.5)
ax4.fill_between(x1_range, 0, dS_mix, alpha=0.2, color='blue', label='혼합 엔트로피')
ax4.axhline(y=R * np.log(2), color='red', ls='--', lw=2,
            label=f'최대 $\\Delta S = R\\ln2 = {R*np.log(2):.2f}$ J/mol·K')
ax4.set_xlabel('몰분율 $x_1$', fontsize=11)
ax4.set_ylabel('혼합 엔트로피 $\\Delta S_{mix}$ [J/mol·K]', fontsize=11)
ax4.set_title('혼합 엔트로피: 비가역성의 정량화\n$\\Delta S_{mix} = -R\\sum x_i\\ln x_i > 0$', fontsize=11)
ax4.legend(fontsize=9)
ax4.grid(True, alpha=0.3)
ax4.text(0.3, 0.5, '혼합은 자발적\n(ΔS > 0)\n비혼합은 비자발적\n→ 시간의 화살',
         transform=ax4.transAxes, fontsize=9,
         bbox=dict(boxstyle='round', facecolor='lightblue', alpha=0.8))

# ============================================================
# 1-E. 비열 이상과 온도: 아인슈타인 고체
# ============================================================
ax5 = axes[1, 1]
# 아인슈타인 고체: C_V/3Nk_B = (θ/T)² * e^(θ/T) / (e^(θ/T) - 1)²
# θ = hν/k_B: 아인슈타인 온도

theta_E = 1000.0  # 아인슈타인 온도 [K]
T_cv = np.linspace(50, 5000, 500)
u = theta_E / T_cv
C_einstein = 3 * R * u**2 * np.exp(u) / (np.exp(u) - 1)**2
C_classical = np.full_like(T_cv, 3 * R)  # 뒬롱-프티 한계

ax5.plot(T_cv, C_einstein, 'b-', lw=2.5, label='아인슈타인 모델')
ax5.axhline(y=3*R, color='red', ls='--', lw=2, label=f'뒬롱-프티 한계: 3R = {3*R:.1f} J/mol·K')
ax5.axvline(x=theta_E, color='gray', ls=':', lw=1.5,
            label=f'아인슈타인 온도 θ_E = {theta_E:.0f} K')
# 저온 한계: C → 0 (3법칙)
ax5.fill_between(T_cv, 0, C_einstein,
                 where=(T_cv < theta_E), alpha=0.15, color='blue',
                 label='양자 효과 지배 구간')
ax5.set_xlabel('온도 T [K]', fontsize=11)
ax5.set_ylabel('비열 $C_V$ [J/mol·K]', fontsize=11)
ax5.set_title('아인슈타인 고체 비열\n(양자화→3법칙)', fontsize=11)
ax5.legend(fontsize=8.5)
ax5.grid(True, alpha=0.3)

# ============================================================
# 1-F. 자유에너지, 엔트로피, 내부에너지의 온도 의존성 (조화 진동자)
# ============================================================
ax6 = axes[1, 2]
hbar_omega = 1.38e-23 * theta_E  # 에너지 단위 [J]

T_thermo = np.linspace(100, 3000, 500)
beta_arr = 1.0 / (k_B * T_thermo)
Z_osc = 1.0 / (2 * np.sinh(beta_arr * hbar_omega / 2))  # 1D 조화 진동자 분배함수
# Z = sum_{n=0}^∞ e^{-β·ℏω(n+1/2)} = e^{-βℏω/2} / (1 - e^{-βℏω})
Z_osc_full = np.exp(-beta_arr * hbar_omega / 2) / (1 - np.exp(-beta_arr * hbar_omega))
F_osc = -k_B * T_thermo * np.log(Z_osc_full)
E_osc = -np.gradient(np.log(Z_osc_full), beta_arr)  # E = -∂lnZ/∂β
S_osc = (E_osc - F_osc) / T_thermo

# 단위 정규화 (k_B theta_E 기준)
E_unit = k_B * theta_E

ax6.plot(T_thermo / theta_E, F_osc / E_unit, 'b-', lw=2, label='$F/k_B\\theta$ (자유에너지)')
ax6.plot(T_thermo / theta_E, E_osc / E_unit, 'r-', lw=2, label='$E/k_B\\theta$ (내부에너지)')
ax6.plot(T_thermo / theta_E, T_thermo * S_osc / E_unit, 'g-', lw=2, label='$TS/k_B\\theta$ (엔트로피 기여)')
ax6.axhline(y=0, color='gray', lw=0.5)
ax6.axhline(y=0.5, color='purple', ls=':', lw=1.5, label='영점 에너지 $ℏω/2$')

ax6.set_xlabel('$T/\\theta_E$', fontsize=11)
ax6.set_ylabel('에너지 $/ k_B\\theta_E$', fontsize=11)
ax6.set_title('조화 진동자: $F, E, TS$의 온도 의존성', fontsize=11)
ax6.legend(fontsize=8)
ax6.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('synthesis_unified_thermodynamics.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장 완료: synthesis_unified_thermodynamics.png")
```

### 실험 2: 분배함수 $Z \to F \to S \to T$ 사슬의 수치 검증

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.misc import derivative
from scipy.integrate import quad

# ============================================================
# 종합 검증: 분배함수 Z(T)에서 모든 열역학 함수 도출
# 이상기체 단원자 분자 (N=1, 3차원 박스에서 입자 하나)
# 과 2준위계를 비교
# ============================================================

k_B = 1.38e-23
h = 6.626e-34      # 플랑크 상수 [J·s]
m_mol = 4e-3 / 6.022e23  # He 원자 질량 [kg]
L = 1e-2           # 박스 한 변의 길이 [m]

# ============================================================
# 이상기체 (연속 에너지 준위 근사)
# 3D 입자 분배함수: z = V (2πmk_BT/h²)^(3/2) = V/λ³
# λ = h/√(2πmk_BT): 드브로이 열 파장
# ============================================================
V = L**3  # 박스 부피 [m³]

T_range = np.linspace(50, 5000, 1000)

def z_ideal(T):
    """이상기체 단입자 분배함수"""
    lambda_th = h / np.sqrt(2 * np.pi * m_mol * k_B * T)
    return V / lambda_th**3

def Z_N(T, N=1):
    """N=1 이상기체 분배함수 (단입자)"""
    return z_ideal(T)

# 헬름홀츠 자유에너지
F_arr = np.array([-k_B * T * np.log(Z_N(T)) for T in T_range])

# 엔트로피: S = -dF/dT (수치 미분)
S_numerical = -np.gradient(F_arr, T_range)

# 내부 에너지: E = F + TS
E_from_F = F_arr + T_range * S_numerical

# 해석적 결과 (이상기체 단원자)
S_analytic_ideal = k_B * (np.log(z_ideal(T_range)) + 3.0/2)  # Sackur-Tetrode 근사
E_analytic_ideal = 3.0/2 * k_B * T_range   # <E> = (3/2)k_BT

# 분배함수에서 E 직접 계산: E = -d(lnZ)/dβ = k_BT² d(lnZ)/dT
ln_Z_arr = np.log(np.array([Z_N(T) for T in T_range]))
E_from_lnZ = k_B * T_range**2 * np.gradient(ln_Z_arr, T_range)

# 비열: C_V = dE/dT
Cv_from_E = np.gradient(E_from_lnZ, T_range)
Cv_analytic = np.full_like(T_range, 3.0/2 * k_B)

print("이상기체 단원자 (N=1) 분배함수 Z → F → S → E 사슬 검증:")
print(f"{'T[K]':>8} {'Z':>12} {'F/k_BT':>10} {'S/k_B(수치)':>14} {'S/k_B(해석)':>14} {'E/(3/2k_BT)':>14}")
print("-" * 80)
for idx in [100, 200, 400, 700]:
    T = T_range[idx]
    print(f"{T:>8.0f} {Z_N(T):>12.4e} {F_arr[idx]/(k_B*T):>10.4f} "
          f"{S_numerical[idx]/k_B:>14.4f} {S_analytic_ideal[idx]/k_B:>14.4f} "
          f"{E_from_lnZ[idx]/(1.5*k_B*T):>14.6f}")

# ============================================================
# 2준위계 분배함수 체계 검증
# ============================================================
epsilon = 1.38e-21   # 준위 간격 [J] ≈ 100 k_B

def Z_two_level(T):
    """2준위계 분배함수: Z = e^{βε/2} + e^{-βε/2} = 2cosh(ε/2k_BT)"""
    beta = 1.0 / (k_B * T)
    return np.exp(beta * epsilon / 2) + np.exp(-beta * epsilon / 2)

T_2 = np.linspace(50, 10000, 1000)
beta_2 = 1.0 / (k_B * T_2)

Z_2 = np.array([Z_two_level(T) for T in T_2])
ln_Z_2 = np.log(Z_2)
F_2 = -k_B * T_2 * ln_Z_2
S_2_num = -np.gradient(F_2, T_2)
E_2_num = k_B * T_2**2 * np.gradient(ln_Z_2, T_2)
Cv_2 = np.gradient(E_2_num, T_2)

# 해석적 결과
p_plus = np.exp(-beta_2 * epsilon / 2) / Z_2
p_minus = np.exp(beta_2 * epsilon / 2) / Z_2
E_2_analytic = -epsilon/2 * (p_plus - p_minus)  # <E> = -ε/2 tanh(ε/2k_BT) (부호 주의)
E_2_analytic = -(epsilon/2) * np.tanh(epsilon / (2 * k_B * T_2))
Cv_2_analytic = k_B * (epsilon / (2 * k_B * T_2))**2 / np.cosh(epsilon / (2 * k_B * T_2))**2

# ============================================================
# 시각화: Z → F → S → E → C_V 체인
# ============================================================
fig, axes = plt.subplots(2, 3, figsize=(16, 10))
fig.suptitle('분배함수 $Z \\to F \\to S \\to E \\to C_V$ 전체 사슬 수치 검증',
             fontsize=13, fontweight='bold')

# (1,1) 분배함수 Z(T)
ax = axes[0, 0]
T_plot = T_2
ax.plot(T_plot, np.array([Z_two_level(T) for T in T_plot]), 'b-', lw=2.5,
        label='Z(T) = 2 cosh(ε/2k_BT)')
ax.set_xlabel('T [K]', fontsize=11)
ax.set_ylabel('분배함수 Z', fontsize=11)
ax.set_title('분배함수 $Z = \\sum e^{-E_i/k_BT}$', fontsize=11)
ax.legend(fontsize=9)
ax.grid(True, alpha=0.3)

# Z의 고온 한계와 저온 한계
ax.axhline(y=2.0, color='red', ls='--', lw=1.5,
           label='고온 한계: Z→2 (모든 상태 균등)')
ax.annotate('고온: Z → 2\n(등확률 분포)', xy=(8000, 2.0),
            xytext=(6000, 3), fontsize=8, color='red',
            arrowprops=dict(arrowstyle='->', color='red'))

# (1,2) 자유에너지 F
ax = axes[0, 1]
ax.plot(T_2, F_2 / k_B / epsilon * k_B, 'g-', lw=2.5,
        label='$F = -k_BT\\ln Z$')
ax.axhline(y=-epsilon/2, color='gray', ls=':', lw=1.5, alpha=0.7,
           label='저온 한계: F → -ε/2')
ax.set_xlabel('T [K]', fontsize=11)
ax.set_ylabel('$F / \\varepsilon$', fontsize=11)
ax.set_title('헬름홀츠 자유에너지 $F = -k_BT\\ln Z$', fontsize=11)
ax.legend(fontsize=9)
ax.grid(True, alpha=0.3)

# (1,3) 엔트로피 S = -dF/dT
ax = axes[0, 2]
S_2_analytic = -k_B * (p_plus * np.log(p_plus + 1e-300) + p_minus * np.log(p_minus + 1e-300))
ax.plot(T_2, S_2_num / k_B, 'b-', lw=2.5, label='S (수치: $-\\partial F/\\partial T$)')
ax.plot(T_2, S_2_analytic / k_B, 'r--', lw=2, label='S (해석: $-k_B\\sum p\\ln p$)')
ax.axhline(y=np.log(2), color='green', ls=':', lw=1.5,
           label=f'고온 최대: S = k_B ln2 = {np.log(2):.3f} $k_B$')
ax.set_xlabel('T [K]', fontsize=11)
ax.set_ylabel('$S / k_B$', fontsize=11)
ax.set_title('엔트로피 $S = -\\partial F/\\partial T$\n(수치 vs 해석)', fontsize=11)
ax.legend(fontsize=9)
ax.grid(True, alpha=0.3)
# 오차 확인
err_S = np.max(np.abs(S_2_num[50:-50] - S_2_analytic[50:-50])) / k_B
ax.text(0.6, 0.2, f'최대 오차: {err_S:.4f} $k_B$',
        transform=ax.transAxes, fontsize=10,
        bbox=dict(boxstyle='round', facecolor='lightgreen', alpha=0.8))

# (2,1) 내부 에너지 E = -d(lnZ)/dβ
ax = axes[1, 0]
ax.plot(T_2, E_2_num / epsilon, 'b-', lw=2.5,
        label='E (수치: $k_BT^2\\partial\\ln Z/\\partial T$)')
ax.plot(T_2, E_2_analytic / epsilon, 'r--', lw=2,
        label='E (해석: $-\\varepsilon/2 \\tanh$)')
ax.axhline(y=0, color='gray', lw=0.5)
ax.axhline(y=-0.5, color='purple', ls=':', lw=1.5, label='저온 한계: E → -ε/2')
ax.set_xlabel('T [K]', fontsize=11)
ax.set_ylabel('$E / \\varepsilon$', fontsize=11)
ax.set_title('내부 에너지 $\\langle E\\rangle = -\\partial\\ln Z/\\partial\\beta$', fontsize=11)
ax.legend(fontsize=9)
ax.grid(True, alpha=0.3)
err_E = np.max(np.abs(E_2_num[50:-50] - E_2_analytic[50:-50])) / epsilon
ax.text(0.4, 0.2, f'최대 오차: {err_E:.5f} ε',
        transform=ax.transAxes, fontsize=10,
        bbox=dict(boxstyle='round', facecolor='lightgreen', alpha=0.8))

# (2,2) 비열 C_V = dE/dT (슈트키 이상)
ax = axes[1, 1]
T_theta = epsilon / k_B  # 특성 온도
ax.plot(T_2 / T_theta, Cv_2 / k_B, 'b-', lw=2.5,
        label='$C_V$ (수치: $\\partial E/\\partial T$)')
ax.plot(T_2 / T_theta, Cv_2_analytic / k_B, 'r--', lw=2,
        label='$C_V$ (해석: Schottky)')
peak_idx = np.argmax(Cv_2_analytic)
ax.scatter([T_2[peak_idx] / T_theta], [Cv_2_analytic[peak_idx] / k_B],
           s=100, color='red', zorder=7,
           label=f'최대: T ≈ {T_2[peak_idx]/T_theta:.2f} θ')
ax.set_xlabel('$T/\\theta$  ($\\theta = \\varepsilon/k_B$)', fontsize=11)
ax.set_ylabel('$C_V / k_B$', fontsize=11)
ax.set_title('비열: 슈트키 이상\n$C_V = k_B(\\varepsilon/2k_BT)^2 \\text{sech}^2(...)$', fontsize=11)
ax.legend(fontsize=9)
ax.grid(True, alpha=0.3)

# (2,3) 열역학 항등식 F = E - TS 수치 검증
ax = axes[1, 2]
TS_2 = T_2 * S_2_analytic
F_from_E_minus_TS = E_2_analytic - TS_2
residual = F_2 - F_from_E_minus_TS  # F - (E - TS), 0이어야 함

ax.plot(T_2, residual / k_B, 'purple', lw=2, label='잔차: $F - (E-TS)$ / $k_B$')
ax.axhline(y=0, color='red', ls='--', lw=1.5, label='이론값: 0')
ax.set_xlabel('T [K]', fontsize=11)
ax.set_ylabel('잔차 / $k_B$ [K]', fontsize=11)
ax.set_title('열역학 항등식 검증\n$F = E - TS$ (잔차가 0에 가까워야)', fontsize=11)
ax.legend(fontsize=9)
ax.grid(True, alpha=0.3)
max_residual = np.max(np.abs(residual[10:-10])) / k_B
ax.text(0.3, 0.7, f'최대 잔차: {max_residual:.4f} $k_B$\n(수치 미분 오차)',
        transform=ax.transAxes, fontsize=10,
        bbox=dict(boxstyle='round', facecolor='lightgreen', alpha=0.8))

print(f"\n열역학 항등식 F = E - TS 검증:")
print(f"  F - (E-TS) 최대 잔차: {max_residual:.6f} k_B · K")
print(f"  (수치 미분 오차로 인한 잔차, 물리적으로 0)")

plt.tight_layout()
plt.savefig('partition_function_chain.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장 완료: partition_function_chain.png")
```

두 실험은 이 장의 핵심 주제를 종합한다: 카르노 효율, 경로 독립 엔트로피, 자유에너지 지형, 음의 비열이 모두 분배함수 하나에서 흘러나온다.

---

## 🔬 경계

**분배함수 형식의 한계:**
1. **비평형 계**: 정준 앙상블은 열평형 가정이다. 먼 비평형(레이저, 생명, 난류)은 분배함수로 기술되지 않는다. 비평형 열역학(온사게르, 프리고진)이 필요하다.
2. **상호작용이 강한 계**: Z = z₁^N/N! 은 독립 입자 근사. 강한 상관관계(초전도체, 강자성체)에서는 평균장 이론이나 재규격화군이 필요하다.
3. **열역학 한계**: $N \to \infty$, $V \to \infty$, $N/V = \text{const}$ 극한에서만 거시 열역학이 완전히 회복된다. 나노계에서는 유한 크기 효과가 중요하다.
4. **양자 중력**: 블랙홀 열역학($S = A/4G$, 호킹 복사)에서 분배함수 형식의 한계와 새로운 가능성이 동시에 나타난다.

---

## 🧬 횡단 원리

**정보 이론**: $S = -k_B \sum p_i \ln p_i$ 는 섀넌 정보 엔트로피 $H = -\sum p_i \log p_i$ 와 동형. 물리적 엔트로피는 "모름의 양"(amount of ignorance)의 자연 척도다.

**복잡계·창발**: 생명, 경제, 언어는 국소 엔트로피를 낮추면서 전체 엔트로피를 높이는 구조다. 이것이 복잡성 창발의 열역학적 조건이다.

**우주론**: 빅뱅 초기 우주의 낮은 엔트로피 상태가 모든 구조(별, 은하, 생명)의 가능 조건이다. 팽창하는 우주에서 중력 자유도의 엔트로피는 아직 완전히 이해되지 않은 열린 문제다.

**양자 정보**: 양자 얽힘의 엔트로피(폰 노이만 엔트로피) $S = -\text{Tr}(\rho \ln \rho)$ 는 볼츠만 엔트로피의 양자 일반화. 블랙홀 정보 역설, 홀로그래피 원리의 핵심.

---

## 🪜 창발

이 장 전체에서 우리가 보여준 창발의 계층:

**Layer 1 (미시)**: 에너지 준위 $\{E_i\}$, 양자 역학, 분자 상호작용

**Layer 2 (메조)**: 분배함수 $Z = \sum e^{-\beta E_i}$, 볼츠만 분포 $p_i = e^{-\beta E_i}/Z$

**Layer 3 (거시)**: 자유에너지 $F = -k_BT\ln Z$, 엔트로피 $S = -\partial F/\partial T$, 온도 $T$

**Layer 4 (현상)**: 카르노 효율, 상전이, 비열 이상, 화학 평형

**창발의 핵심 메커니즘**: 분배함수는 모든 미시 상태를 온도 $T$에 가중 합산한다. 이 가중합 하나가 거시 열역학 전체를 생성한다. 이것이 열역학의 "기적"이자 아름다움이다: **하나의 함수 $Z(T,V,N)$으로 무한히 많은 분자의 집단 거동이 완전히 기술된다.**

---

## 📐 예측·반증

**예측 1**: 이상기체의 비열 $C_V = (3/2)nR$ (단원자) 또는 $(5/2)nR$ (이원자)은 온도와 무관하다.

이것은 에너지 준위 간격이 $k_BT$보다 훨씬 작은 고온 한계에서만 성립한다. 수소에서 $T < 100\,\text{K}$이면 회전 자유도가 얼어붙어 $C_V \to (3/2)R$로 감소하는 것이 관측됐다. 이것이 분배함수의 예측이다.

**예측 2**: 슈트키 비열 이상 — 2준위계의 비열은 온도 증가에 따라 최댓값을 지나 감소한다.

이것은 핵 스핀계, 자성 결함 등에서 실험으로 확인됐다. 최대 비열 위치 $T_{peak} \approx 0.42\epsilon/k_B$ 는 분배함수로 예측 가능하며 반증 가능하다.

**예측 3**: 반데르발스 기체의 임계 지수 $\beta = 1/2$ (공존 곡선의 기울기 지수) — 실제로는 $\beta \approx 0.326$. 이것은 반데르발스(= 평균장)가 임계 요동을 무시하기 때문이며, 정확한 임계 지수를 위해서는 재규격화군이 필요하다.

---

## 🤔 다음 질문

Chapter 7의 종합이 완료됐다. 앞으로 가야 할 곳:

1. **통계역학의 심화** → L2 Statistical Mechanics: 양자 통계(페르미-디락, 보즈-아인슈타인), 이징 모델과 상전이, 파인만 경로 적분

2. **엔트로피와 시간의 더 깊은 탐구** → L6 Entropy-Time-Everywhere: 화살표의 기원, 비평형 통계역학, 볼츠만 H 정리, 유재혁 반론, 맥스웰 악마

3. **자유에너지 방법론의 확장**: 열역학 적분(thermodynamic integration), 자유에너지 섭동, 우산 표집(umbrella sampling) — 계산 화학·생물물리의 핵심 도구

4. **궁극의 질문**: 왜 초기 우주의 엔트로피는 낮았는가? → 이것이 열역학, 중력, 우주론의 교차점이며 아직 열린 문제다.

이 시리즈 (Thermodynamics Distilled, Physis Layer 2)는 여기서 완결된다. 우리가 얻은 것: 온도는 분포의 성질이고, 엔트로피는 시간의 화살이며, 이 모두는 분배함수 하나에서 유도된다. **Derive, don't accept.**

---

🧩 **Principle** — 분배함수 $Z = \sum_i e^{-E_i/k_BT}$ 는 열역학의 생성 함수다. $F = -k_BT\ln Z$ 에서 $S, P, \mu, C_V$ 등 모든 거시 열역학 함수가 유도된다. 이것이 거시 법칙과 미시 통계를 잇는 다리다.

🔬 **Boundary** — 열평형 가정, 열역학 극한, 독립 입자 근사를 벗어나는 계(비평형, 나노, 강상관)에서는 분배함수 형식이 수정되거나 대체되어야 한다.

🪜 **Emergence** — 카르노 효율, 상전이 잠열, 슈트키 이상, 볼츠만 분포 — 이 모두는 에너지 준위라는 미시 입력과 열평형이라는 통계 원리로부터 창발하는 거시 현상이다. 엔트로피 증가라는 시간의 화살은 낮은 엔트로피 초기 조건에서 창발하는 통계적 필연이다.

---

## 🤔 연습문제

### 문제 1 (기초)
이원자 이상기체 $(N_2)$의 단입자 분배함수 $z(T) = z_{trans} \cdot z_{rot} \cdot z_{vib}$를 계산하라. 각 자유도의 기여: 병진 $z_{trans} = V/\lambda_{th}^3$, 회전 $z_{rot} = T/\theta_{rot}$ ($\theta_{rot} = 2.88\,\text{K}$ for N₂), 진동 $z_{vib} = 1/(1-e^{-\theta_{vib}/T})$ ($\theta_{vib} = 3374\,\text{K}$). 비열 $C_V = -k_B\beta^2 \partial^2\ln Z/\partial\beta^2$ 를 계산하고, 고온·저온 한계에서 뒬롱-프티 및 냉동 진동 한계로의 수렴을 확인하라.

<details><summary>해설</summary>

**분배함수의 인수분해**

독립 자유도의 분배함수는 곱으로 인수분해된다: $\ln z = \ln z_{trans} + \ln z_{rot} + \ln z_{vib}$.

각 자유도의 에너지 기여 $\langle E_i \rangle = k_BT^2\,\partial\ln z_i/\partial T$를 계산한다.

**병진 자유도** ($z_{trans} = V/\lambda_{th}^3$, $\lambda_{th} = h/\sqrt{2\pi mk_BT}$):

$$\ln z_{trans} = \ln V + \frac{3}{2}\ln\frac{2\pi mk_BT}{h^2}$$

$$\langle E_{trans}\rangle = k_BT^2 \cdot \frac{3}{2T} = \frac{3}{2}k_BT, \quad C_{V,trans} = \frac{3}{2}k_B$$

**회전 자유도** (고온 근사 $T \gg \theta_{rot}$): $\ln z_{rot} = \ln T - \ln\theta_{rot}$

$$\langle E_{rot}\rangle = k_BT^2\cdot\frac{1}{T} = k_BT, \quad C_{V,rot} = k_B$$

$T = 300\,\text{K} \gg \theta_{rot} = 2.88\,\text{K}$이므로 상온에서 회전 자유도는 완전히 활성화된다.

**진동 자유도** ($u \equiv \theta_{vib}/T = 3374/T$):

$$\ln z_{vib} = -\ln(1 - e^{-u})$$

$$\langle E_{vib}\rangle = k_BT^2 \cdot \frac{u e^{-u}}{T(1-e^{-u})} = k_BT\cdot\frac{u e^{-u}}{1-e^{-u}} = \frac{k_B\theta_{vib}}{e^u - 1}$$

비열:

$$C_{V,vib} = k_B\frac{u^2 e^u}{(e^u - 1)^2}$$

**전체 비열**: $C_V = C_{V,trans} + C_{V,rot} + C_{V,vib} = \frac{3}{2}k_B + k_B + C_{V,vib} = \frac{5}{2}k_B + C_{V,vib}$.

**온도 한계 확인**:

- **고온 한계** $T \gg \theta_{vib} = 3374\,\text{K}$: $u \to 0$이면 $u^2e^u/(e^u-1)^2 \to 1$, 따라서 $C_V \to (5/2 + 1)k_B = (7/2)k_B$. 이것이 이원자 기체의 완전 활성화 뒬롱-프티 한계다.

- **저온 한계** $T \ll \theta_{vib}$: $u \gg 1$이면 $u^2 e^u/(e^u-1)^2 \approx u^2 e^{-u} \to 0$. 진동 자유도가 얼어붙어 $C_V \to (5/2)k_B$. 상온($T \approx 300\,\text{K}$)에서 $u = 3374/300 \approx 11.2 \gg 1$이므로 $C_{V,vib} \approx (11.2)^2 e^{-11.2} \approx 125.4 \times 1.36\times10^{-5} \approx 1.7\times10^{-3}\,k_B \approx 0$이다. 상온 N₂의 비열은 사실상 $(5/2)k_B$이며, 이것이 측정값과 일치한다.

$\square$

</details>

### 문제 2 (심화)
거대 정준 앙상블(grand canonical ensemble)에서 분배함수 $\Xi = \sum_{N=0}^{\infty} \sum_i e^{-\beta(E_i - \mu N)}$ 를 도입하고, 이로부터 페르미-디락 분포 $\langle n_i \rangle = 1/(e^{\beta(E_i-\mu)} + 1)$ 를 유도하라. 고온 극한에서 볼츠만 분포로 수렴함을 보이고, 절대 영도에서의 페르미 에너지 $E_F$ 를 3차원 자유 전자 기체에 대해 계산하라.

<details><summary>해설</summary>

**페르미-디락 분포의 유도**

단일 양자 상태 $i$ (에너지 $\epsilon_i$)를 고려한다. 페르미온의 경우 이 상태에 입자가 0개 또는 1개 있을 수 있다. 이 상태에 대한 거대 분배함수:

$$\xi_i = \sum_{n_i=0,1} e^{-\beta(n_i\epsilon_i - \mu n_i)} = 1 + e^{-\beta(\epsilon_i - \mu)}$$

평균 점유수:

$$\langle n_i \rangle = \frac{\sum_{n_i} n_i e^{-\beta n_i(\epsilon_i-\mu)}}{\xi_i} = \frac{0 \cdot 1 + 1 \cdot e^{-\beta(\epsilon_i-\mu)}}{1 + e^{-\beta(\epsilon_i-\mu)}}$$

분자·분모를 $e^{-\beta(\epsilon_i-\mu)}$로 나누면:

$$\boxed{\langle n_i\rangle = \frac{1}{e^{\beta(\epsilon_i-\mu)} + 1}}$$

전체 거대 분배함수 $\Xi = \prod_i \xi_i$ (독립 상태의 곱).

**고온 극한에서 볼츠만 분포로 수렴**

$k_BT \gg |\epsilon_i - \mu|$ 인 경우 즉, $e^{\beta(\epsilon_i-\mu)} \gg 1$ (희박 기체 조건):

$$\langle n_i \rangle \approx e^{-\beta(\epsilon_i-\mu)} = e^{\mu/k_BT} \cdot e^{-\epsilon_i/k_BT} \propto e^{-\epsilon_i/k_BT}$$

이것이 볼츠만 분포이다. 희박 기체에서 페르미온 통계는 볼츠만 통계로 수렴한다.

**3차원 자유 전자 기체의 페르미 에너지 ($T=0$)**

$T=0$에서 페르미-디락 분포는 계단 함수: $\epsilon < E_F$이면 $\langle n\rangle = 1$, $\epsilon > E_F$이면 $\langle n\rangle = 0$.

3차원 박스에서 에너지 준위 밀도(상태 밀도):

$$g(\epsilon) = \frac{V}{2\pi^2}\left(\frac{2m}{\hbar^2}\right)^{3/2}\sqrt{\epsilon}$$

스핀 자유도 2를 포함. 총 전자 수 조건:

$$N = \int_0^{E_F} g(\epsilon)\,d\epsilon = \frac{V}{2\pi^2}\left(\frac{2m}{\hbar^2}\right)^{3/2}\cdot\frac{2}{3}E_F^{3/2}$$

$n = N/V$로 정리하면:

$$E_F = \frac{\hbar^2}{2m}\left(3\pi^2 n\right)^{2/3}$$

구리 ($n = 8.49\times10^{28}\,\text{m}^{-3}$, $m = m_e = 9.11\times10^{-31}\,\text{kg}$)에 대해:

$$E_F = \frac{(1.055\times10^{-34})^2}{2\times9.11\times10^{-31}}(3\pi^2\times8.49\times10^{28})^{2/3} \approx 7.0\,\text{eV}$$

이 에너지에 해당하는 페르미 온도 $T_F = E_F/k_B \approx 8.1\times10^4\,\text{K}$이다. 상온($T = 300\,\text{K} \ll T_F$)에서 전도 전자는 사실상 절대 영도 상태에 있으며, 고전 볼츠만 통계가 크게 틀린 이유가 여기 있다.

$\square$

</details>

### 문제 3 (논문 비평)
Jaynes (1957, *Phys. Rev.* 106, 620 & 108, 171)의 최대 엔트로피 원리 논문을 검토하라. 그가 열역학 분배함수를 베이즈 추론의 특수 사례로 재해석하는 핵심 주장을 요약하고, 이 해석의 장점(물리적 선입견 없이 분포 도출)과 비판(열역학 제2법칙의 주관성 문제)을 균형 있게 논하라. 현대 최대 엔트로피 방법(MaxEnt)이 스펙트럼 분석, 영상 복원, 기계 학습에 어떻게 적용되는지 예를 들어 설명하라.

<details><summary>해설</summary>

**Jaynes의 핵심 주장 요약**

Jaynes는 볼츠만 분포를 "물리적 사실"이 아닌 **최소 정보 원리(principle of maximum entropy)**의 귀결로 재해석했다.

기존 접근: "계는 에너지 보존 + 등확률 원리에 따라 볼츠만 분포를 가진다" — 이것은 물리 법칙에 의존한다.

Jaynes의 접근: "우리가 평균 에너지 $\langle E \rangle$만 알 때, **우리의 무지(ignorance)**를 가장 공정하게 표현하는 분포는 섀넌 엔트로피 $H = -\sum p_i\ln p_i$를 최대화하는 분포다." 이 추론 원리만으로 볼츠만 분포가 도출된다. 즉, $\beta = 1/k_BT$는 에너지 제약의 라그랑주 승수이며 물리에서 나오는 것이 아니라 **우리의 정보 상태**에서 나온다.

이것은 확률론을 Bayesian으로 해석하는 관점: 확률은 관찰자의 신념(degree of belief)이며, 엔트로피는 그 신념의 불확실성 척도.

**장점**

1. **보편성**: 어떤 계에든 적용 가능하다. 에너지 이외의 제약(각운동량, 입자수, 상관관계)을 추가하면 자동으로 최적 분포가 나온다 — 물리적 선입견 없이.

2. **일관성**: 베이즈 추론의 논리적 구조(Cox 공리)로부터 MaxEnt가 정보 업데이트의 유일한 일관된 방법임이 증명된다.

3. **새로운 예측**: 기존 볼츠만 통계를 복원하면서도 일반화된 앙상블(maximum caliber 등)을 통해 비평형 계로 확장 가능하다.

**비판**

1. **주관성 문제**: 열역학 제2법칙이 "우리의 무지"에서 비롯된다면, 엔트로피 증가는 자연 법칙이 아니라 **관찰자 의존적**인가? 물리적 엔트로피가 정보 엔트로피와 같다는 것은 논란이 있다.

2. **초기 분포(prior) 선택**: MaxEnt는 사전 분포(measure)의 선택에 의존한다. 이산 준위에서는 균등 사전이 자연스럽지만, 연속 계에서 불변 측도(invariant measure)의 선택이 모호할 수 있다.

3. **비평형의 한계**: MaxEnt는 평형 통계역학을 잘 설명하지만, 진정한 비평형 계에서 어떤 제약을 MaxEnt에 입력해야 하는지가 항상 자명하지 않다.

**현대 MaxEnt의 응용**

- **스펙트럼 분석**: NMR, 레이저 분광에서 불완전한 FID 데이터로부터 고해상도 스펙트럼을 복원한다. MaxEnt는 데이터에 일치하면서 가장 "평탄한"(정보량이 최소인) 스펙트럼을 선택한다. 링 외부 스펙트럼(MAXENT NMR)이 그 예다.

- **영상 복원**: 전파망원경(VLBI, 이벤트 호라이즌 망원경)에서 희소 u-v 평면 데이터로부터 최대 엔트로피 영상을 복원한다. 2019년 블랙홀 이미지가 이 방법을 사용했다.

- **기계 학습**: 언어 모델의 소프트맥스 출력, 최대 엔트로피 텍스트 분류기(Berger et al. 1996), 정보 이론적 정규화는 모두 MaxEnt 원리의 응용이다. 생성 모델의 에너지 기반 학습(EBM)도 분배함수 $Z = \sum e^{-E_\theta(x)}$ 를 직접 최적화한다.

$\square$

</details>

---

<div align="center">

[◀ 이전: 거시→미시 다리](./04-macro-to-micro.md) · [📚 README](../README.md) · [다음: 📚 README ▶](../README.md)

</div>
