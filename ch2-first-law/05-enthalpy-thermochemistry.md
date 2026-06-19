# 🔥 엔탈피와 열화학: 정압 반응의 에너지 부기

*"화학 반응은 등압 조건에서 일어난다 — 자연은 엔탈피를 선호한다."*

---

## 🎯 핵심 질문

화학 실험실의 반응 대부분은 열린 비커나 플라스크에서 일어나며, 대기압이 일정하게 유지된다. 이 경우 우리가 측정하는 열($Q_P$)은 내부에너지 변화($\Delta U$)와 정확히 같지 않다. 기체를 생성하거나 소비하는 반응에서는 부피 변화에 따른 팽창 일이 추가되기 때문이다.

> **핵심 질문: 등압 조건에서 측정한 반응열 $Q_P$와 내부에너지 변화 $\Delta U$의 차이는 무엇이며, 헤스 법칙은 왜 성립하는가?**

답의 핵심: 엔탈피 $H \equiv U + PV$를 정의하면, 정압 과정에서 $Q_P = \Delta H$가 된다. $H$는 $U$와 $PV$의 합이므로 상태함수이다. 상태함수의 경로 무관성이 헤스 법칙 — 반응열은 경로에 무관하고 시작·끝 물질에만 의존한다 — 의 엄밀한 기반을 제공한다.

---

## 🌍 어디서 나타나나

**화학 공업**: 암모니아 합성(하버-보슈법), 에탄올 발효, 폴리머 중합반응의 에너지 수지 계산에 반응 엔탈피 $\Delta H_{\text{rxn}}$이 사용된다. 발열인지 흡열인지가 반응기 설계를 결정한다.

**식품 과학**: 음식의 칼로리 측정은 산소 폭탄 열량계(bomb calorimeter, 등적)와 개방 계열량계(등압) 두 방식으로 한다. 영양 라벨의 "칼로리"는 엔탈피 기반이다.

**연료 기술**: 수소, 천연가스, 석유의 연소 엔탈피($\Delta H_{\text{comb}}$)가 에너지 밀도를 결정한다. 수소 연료전지 설계에 표준 생성 엔탈피 데이터가 필수이다.

**약학**: 결정 다형체(polymorph) 중 어느 형태가 더 안정한지 판별할 때 엔탈피 차이를 측정한다. 용해 엔탈피는 약물의 생체 내 흡수율에 영향을 준다.

**지질학**: 광물의 생성 엔탈피와 변환 엔탈피가 암석 변성 과정과 화산 활동의 에너지 균형을 결정한다.

---

## 🔍 직관의 함정

**함정 1 — "발열이면 $\Delta U < 0$"**: 발열 반응에서 열이 방출된다 → $Q < 0$ (화학 관례에서 $Q_P = \Delta H < 0$). 이것은 엔탈피 감소이지, 반드시 내부에너지 감소가 아니다. 기체를 생성하는 발열 반응에서 $\Delta(PV) > 0$이면 $\Delta U = \Delta H - \Delta(PV) = \Delta H - \Delta n_g RT$가 $\Delta H$보다 더 음수일 수도 있다.

**함정 2 — "헤스 법칙은 열의 가산성에 관한 경험 법칙"**: 헤스(1840)는 실험적으로 반응열이 중간 경로에 무관함을 발견했다. 그러나 이것은 단순 경험 법칙이 아니라 엔탈피가 상태함수라는 사실의 필연적 귀결이다. 경험 법칙처럼 기억하면 왜 성립하는지 이해하지 못한다.

**함정 3 — "$\Delta H = \Delta U$ (고체와 액체 반응)"**: 고체·액체 반응에서 부피 변화가 작으므로 $P\Delta V \approx 0$이라고 생각하기 쉽다. 그러나 정밀 열량계에서 이 차이는 측정 가능하다. 더 중요하게, 기체 생성·소비가 있는 경우($\Delta n_g \neq 0$) $\Delta H - \Delta U = \Delta n_g RT$가 수 kJ/mol 수준으로 유의미하다.

---

## ⚙️ 제1원리 유도

### 1단계: 엔탈피 $H = U + PV$의 정의와 정압 열의 동치

정압 과정($dP = 0$)에서 제1법칙:

$$dU = \delta Q_P - P\,dV$$

$$\delta Q_P = dU + P\,dV$$

$P$가 상수이므로 $P\,dV = d(PV)$:

$$\delta Q_P = dU + d(PV) = d(U + PV)$$

**엔탈피 정의**:

$$\boxed{H \equiv U + PV}$$

따라서:

$$\boxed{\delta Q_P = dH, \quad \Delta H = Q_P}$$

정압에서 가해진 열은 엔탈피 변화와 같다. $\square$

### 2단계: $H$는 상태함수

$U$는 상태함수이고, $P$와 $V$는 상태 변수이므로 $PV$도 상태함수이다. 두 상태함수의 합:

$$H = U + PV$$

는 상태함수이다. 따라서 $\Delta H = H_{\text{final}} - H_{\text{initial}}$은 경로에 무관하다. $\square$

### 3단계: 헤스 법칙의 유도

**헤스 법칙**: 화학 반응의 엔탈피 변화는 중간 반응 경로에 무관하며, 반응식을 선형 결합하면 그 엔탈피도 같은 계수로 결합된다.

**증명**: 반응 $A \to C$를 두 경로로 진행한다고 하자:
- 경로 1: $A \to C$ 직접 (엔탈피 $\Delta H_1$)
- 경로 2: $A \to B$ ($\Delta H_2$) 후 $B \to C$ ($\Delta H_3$)

$H$는 상태함수이므로:

$$\Delta H_1 = H(C) - H(A)$$

$$\Delta H_2 + \Delta H_3 = [H(B) - H(A)] + [H(C) - H(B)] = H(C) - H(A)$$

따라서:

$$\boxed{\Delta H_1 = \Delta H_2 + \Delta H_3}$$

이것이 헤스 법칙이다. "반응 경로에 무관하다"는 것은 엔탈피의 상태함수성의 직접 표현이다. $\square$

### 4단계: $\Delta H$와 $\Delta U$의 관계

등압 과정에서:

$$\Delta H = \Delta U + \Delta(PV)$$

이상기체에 대해 $PV = nRT$이므로 기체 부분의 $\Delta(PV) = \Delta n_g RT$ ($\Delta n_g$: 기체 몰 수 변화):

$$\boxed{\Delta H = \Delta U + \Delta n_g RT}$$

여기서 고체·액체의 부피 변화는 기체에 비해 무시한다.

**예**: 메탄 연소 $\mathrm{CH_4(g) + 2O_2(g) \to CO_2(g) + 2H_2O(l)}$

$\Delta n_g = 1 - (1+2) = -2$ (기체 몰 수 감소)

$$\Delta H = \Delta U + (-2)RT = \Delta U - 2RT$$

25°C에서: $\Delta H - \Delta U = -2 \times 8.314 \times 298 = -4955\,\mathrm{J/mol} \approx -5\,\mathrm{kJ/mol}$

이것은 $\Delta H_{\text{comb}} \approx -890\,\mathrm{kJ/mol}$의 약 0.6%로 작지만 측정 가능하다. $\square$

### 5단계: 표준 생성 엔탈피와 반응 엔탈피 계산

**표준 생성 엔탈피** $\Delta H_f^\circ$: 표준 상태(25°C, 1 bar)에서 원소 단체들로부터 화합물 1몰을 만드는 반응의 엔탈피 변화.

관례: 안정한 원소 단체의 $\Delta H_f^\circ = 0$ (예: $\mathrm{O_2(g)}, \mathrm{N_2(g)}, \mathrm{C(graphite)}$).

헤스 법칙으로부터:

$$\boxed{\Delta H_{\text{rxn}}^\circ = \sum_{\text{생성물}} \nu_i \Delta H_{f,i}^\circ - \sum_{\text{반응물}} \nu_j \Delta H_{f,j}^\circ}$$

이것이 헤스 법칙의 실용적 형태이다. 어떤 반응의 엔탈피도 성분 물질의 $\Delta H_f^\circ$ 데이터만 있으면 계산할 수 있다. $\square$

---

## 🧪 실험·관측 증거

### 실험 1 — 헤스 법칙 수치 검증: 탄소 산화 경로

```python
import numpy as np
import matplotlib.pyplot as plt

# 표준 생성 엔탈피 데이터 (kJ/mol, 25°C, 출처: NIST JANAF)
delta_Hf = {
    'C(s,graphite)': 0.0,
    'O2(g)':         0.0,
    'CO(g)':       -110.5,
    'CO2(g)':      -393.5,
    'H2(g)':         0.0,
    'H2O(l)':      -285.8,
    'H2O(g)':      -241.8,
    'CH4(g)':       -74.8,
    'C2H6(g)':      -84.7,
    'C6H6(l)':       49.0,  # 벤젠
    'C2H5OH(l)':   -277.7,  # 에탄올
}

def reaction_enthalpy(products, reactants):
    """
    products: dict {화학식: 계수}
    reactants: dict {화학식: 계수}
    반환: ΔH_rxn (kJ/mol)
    """
    dH = 0
    for species, coeff in products.items():
        dH += coeff * delta_Hf[species]
    for species, coeff in reactants.items():
        dH -= coeff * delta_Hf[species]
    return dH

# 헤스 법칙 검증 1: C → CO2 직접 vs 2단계
print("=" * 60)
print("헤스 법칙 검증 1: 탄소의 완전 산화")
print("=" * 60)

# 경로 1: C + O2 → CO2 (직접)
dH_direct = reaction_enthalpy(
    {'CO2(g)': 1},
    {'C(s,graphite)': 1, 'O2(g)': 1}
)
print(f"경로 1 (직접): C + O₂ → CO₂")
print(f"  ΔH₁ = {dH_direct:.1f} kJ/mol")

# 경로 2-1: C + 1/2 O2 → CO
dH_2a = reaction_enthalpy(
    {'CO(g)': 1},
    {'C(s,graphite)': 1, 'O2(g)': 0.5}
)
# 경로 2-2: CO + 1/2 O2 → CO2
dH_2b = reaction_enthalpy(
    {'CO2(g)': 1},
    {'CO(g)': 1, 'O2(g)': 0.5}
)
dH_2step = dH_2a + dH_2b

print(f"\n경로 2 (2단계):")
print(f"  단계 a: C + ½O₂ → CO,  ΔH₂ₐ = {dH_2a:.1f} kJ/mol")
print(f"  단계 b: CO + ½O₂ → CO₂, ΔH₂ᵦ = {dH_2b:.1f} kJ/mol")
print(f"  합계: ΔH₂ = {dH_2step:.1f} kJ/mol")
print(f"\n차이 |ΔH₁ - ΔH₂| = {abs(dH_direct - dH_2step):.4f} kJ/mol")
print("→ 헤스 법칙 성립: 경로에 무관하게 ΔH 동일")

# 헤스 법칙 검증 2: 여러 반응의 연소 엔탈피
print("\n" + "=" * 60)
print("표준 반응 엔탈피 계산 (헤스 법칙 응용)")
print("=" * 60)

reactions = {
    'CH₄ 연소': (
        {'CO2(g)': 1, 'H2O(l)': 2},
        {'CH4(g)': 1, 'O2(g)': 2}
    ),
    'H₂ 연소': (
        {'H2O(l)': 1},
        {'H2(g)': 1, 'O2(g)': 0.5}
    ),
    'C₂H₅OH 연소': (
        {'CO2(g)': 2, 'H2O(l)': 3},
        {'C2H5OH(l)': 1, 'O2(g)': 3}
    ),
    'C₆H₆ 연소': (
        {'CO2(g)': 6, 'H2O(l)': 3},
        {'C6H6(l)': 1, 'O2(g)': 7.5}
    ),
}

# 문헌 실험값 (kJ/mol)
literature = {
    'CH₄ 연소': -890.3,
    'H₂ 연소': -285.8,
    'C₂H₅OH 연소': -1366.8,
    'C₆H₆ 연소': -3267.6,
}

print(f"\n{'반응':15s} {'계산값':12s} {'문헌값':12s} {'오차':10s}")
print("-" * 52)
for name, (prod, react) in reactions.items():
    dH_calc = reaction_enthalpy(prod, react)
    dH_lit = literature[name]
    err = abs(dH_calc - dH_lit)
    print(f"{name:15s} {dH_calc:10.1f}   {dH_lit:10.1f}   {err:.1f} kJ/mol")

# ΔH vs ΔU 비교
print("\n" + "=" * 60)
print("ΔH vs ΔU 비교 (Δn_g ≠ 0인 반응)")
print("=" * 60)
R = 8.314e-3  # kJ/(mol·K)
T = 298.15    # K

reactions_delta_n = {
    'CH₄ 연소': -2,    # (1 CO2 + 0 H2O(l)) - (1 CH4 + 2 O2) = -2
    'H₂ 연소':  -0.5,  # 0 - (1 + 0.5) = -0.5
    'C₆H₆ 연소': -7.5, # 6 - (1 + 7.5) = -2.5 → 실은 6+0 - 7.5 = -1.5 아니라 계산
}
# 재계산
for name, (prod, react) in reactions.items():
    delta_n_g = 0
    gas_species = ['CO2(g)', 'H2(g)', 'O2(g)', 'CO(g)', 'CH4(g)', 'C2H6(g)', 'C6H6(g)', 'H2O(g)']
    for sp, c in prod.items():
        if '(g)' in sp:
            delta_n_g += c
    for sp, c in react.items():
        if '(g)' in sp:
            delta_n_g -= c
    dH = reaction_enthalpy(prod, react)
    dU = dH - delta_n_g * R * T
    print(f"{name:15s}: Δng={delta_n_g:+.1f}, ΔH={dH:8.1f}, ΔU={dU:8.1f}, "
          f"ΔH-ΔU={delta_n_g*R*T:+.2f} kJ/mol")
```

**해석**: 탄소 산화에서 직접 경로와 2단계 경로의 엔탈피 차이가 수치 오차($< 0.01\,\mathrm{kJ/mol}$) 범위 내에서 0이다. 헤스 법칙이 수치적으로 완벽히 성립한다. $\Delta H - \Delta U = \Delta n_g RT$는 기체 몰 수 변화에 비례하여 수 kJ/mol 수준이다.

### 실험 2 — 키르히호프 법칙: 반응 엔탈피의 온도 의존성

```python
import numpy as np
import matplotlib.pyplot as plt

R = 8.314  # J/(mol·K)

# 키르히호프 법칙: d(ΔH)/dT = ΔCp
# ΔH(T2) = ΔH(T1) + ∫_{T1}^{T2} ΔCp(T') dT'

# Cp 데이터 (Shomate 방정식: Cp = A + BT + CT^2 + DT^3 + E/T^2, J/mol/K)
# 데이터 출처: NIST WebBook (근사값)
shomate = {
    'H2O(g)': {'A': 30.09, 'B': 6.833e-3, 'C': 6.793e-6, 'D': -2.534e-9, 'E': 0.082},
    'CO2(g)': {'A': 24.99, 'B': 55.19e-3, 'C': -33.69e-6, 'D': 7.948e-9, 'E': -0.137},
    'CH4(g)': {'A': -0.703, 'B': 108.5e-3, 'C': -42.52e-6, 'D': 5.862e-9, 'E': 0.678},
    'O2(g)':  {'A': 31.32, 'B': -20.24e-3, 'C': 57.87e-6, 'D': -36.51e-9, 'E': -0.007},
}

def Cp_shomate(species, T):
    """Shomate 방정식으로 Cp 계산 (J/mol/K)"""
    p = shomate[species]
    return p['A'] + p['B']*T + p['C']*T**2 + p['D']*T**3 + p['E']/T**2

# CH4 + 2O2 → CO2 + 2H2O(g)
def delta_Cp_methane(T):
    return (Cp_shomate('CO2(g)', T) + 2*Cp_shomate('H2O(g)', T)
            - Cp_shomate('CH4(g)', T) - 2*Cp_shomate('O2(g)', T))

# 표준 엔탈피 (298K 기준, H2O 기체로)
# CH4(g) + 2O2(g) → CO2(g) + 2H2O(g): ΔH°298 ≈ -802.3 kJ/mol
dH_298 = -802300.0  # J/mol

# 키르히호프 적분으로 온도별 ΔH 계산
T_ref = 298.15
T_range = np.linspace(300, 2000, 200)

dH_T = np.zeros_like(T_range)
for i, T in enumerate(T_range):
    # 수치 적분
    T_int = np.linspace(T_ref, T, 1000)
    dCp_int = np.array([delta_Cp_methane(t) for t in T_int])
    dH_T[i] = dH_298 + np.trapz(dCp_int, T_int)

fig, axes = plt.subplots(1, 2, figsize=(13, 5))

# ΔH vs T
axes[0].plot(T_range, dH_T / 1e3, 'b-', linewidth=2)
axes[0].axhline(y=dH_298/1e3, color='r', linestyle='--',
                label=f'ΔH°₂₉₈ = {dH_298/1e3:.1f} kJ/mol')
axes[0].set_xlabel('온도 T (K)')
axes[0].set_ylabel('ΔH_rxn (kJ/mol)')
axes[0].set_title('CH₄ 연소 엔탈피의 온도 의존성\n(키르히호프 법칙)')
axes[0].legend()
axes[0].grid(True, alpha=0.3)

# ΔCp vs T
dCp_range = np.array([delta_Cp_methane(T) for T in T_range])
axes[1].plot(T_range, dCp_range, 'g-', linewidth=2)
axes[1].axhline(y=0, color='k', linestyle='--', alpha=0.4)
axes[1].set_xlabel('온도 T (K)')
axes[1].set_ylabel('ΔCp (J/mol·K)')
axes[1].set_title('$\\Delta C_P$ vs 온도\n(생성물 Cp - 반응물 Cp)')
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('enthalpy_kirchhoff.png', dpi=150, bbox_inches='tight')
plt.show()

print(f"키르히호프 법칙: ΔH(T) = ΔH°₂₉₈ + ∫ΔCp dT")
print(f"  ΔH(298 K) = {dH_298/1e3:.1f} kJ/mol")
print(f"  ΔH(1000K) = {dH_T[np.argmin(abs(T_range-1000))]/1e3:.1f} kJ/mol")
print(f"  ΔH(2000K) = {dH_T[-1]/1e3:.1f} kJ/mol")
print(f"\n→ 반응 엔탈피는 온도와 함께 변화함 (ΔCp ≠ 0이기 때문)")
```

**해석**: 키르히호프 법칙 $d(\Delta H)/dT = \Delta C_P$에 따라 반응 엔탈피는 온도와 함께 변한다. 메탄 연소에서 고온으로 갈수록 엔탈피가 덜 음수(덜 발열)가 되는데, 이는 생성물 $C_P$의 합이 반응물보다 크기 때문이다.

---

## 🔬 경계

- **표준 상태 정의**: IUPAC 표준 상태는 25°C(298.15 K), 1 bar이다. 구버전 표준(1 atm)과 혼동하면 수십 J/mol 수준의 오차가 생긴다.
- **비이상 기체**: 고압 반응에서 $\Delta(PV) \neq \Delta n_g RT$이며 실제 기체 상태방정식을 사용해야 한다.
- **위상 변화 포함**: 반응물이나 생성물이 상전이점을 지날 경우 용해 엔탈피, 기화 엔탈피가 추가된다. 비열도 상변이 근방에서 급변한다.
- **핵반응**: 원자핵 반응에서는 질량-에너지 등가성($E = mc^2$)이 관여하며, 화학 열역학의 엔탈피 개념은 핵에너지 척도에서 무의미하게 작다.
- **비평형 열화학**: 매우 빠른 연소 반응에서는 국소 평형이 성립하지 않아 단일 $\Delta H$ 값이 의미없고, 화염 온도 분포를 별도로 계산해야 한다.

---

## 🧬 횡단 원리

**화학 퍼텐셜**: 엔탈피는 상수 엔트로피·압력에서의 열역학 퍼텐셜이다: $dH = T\,dS + V\,dP$. 이것이 깁스 자유에너지 $G = H - TS$와 연결되며, 화학 반응의 자발성을 결정한다 (ch4-05).

**본드 에너지**: 엔탈피를 분자의 화학결합 에너지로 설명하는 접근이 있다. 반응 엔탈피 ≈ (반응물 결합 에너지 합) - (생성물 결합 에너지 합). 이것은 근사적이지만 분자 수준의 직관을 제공한다.

**통계역학**: $H = U + PV$에서 $PV = NkT$(이상기체)이고 $U$는 분자 에너지의 통계 평균이다. $\Delta H_f^\circ$는 궁극적으로 분자의 전자 구조와 핵 배열에서 계산될 수 있다 (양자 화학).

---

## 🪜 창발

엔탈피는 유용한 창발 변수이다. 화학 반응에서 원자들이 새로운 결합을 형성하고 끊는 미시 과정의 에너지 총합이 거시적 $\Delta H$라는 단 하나의 숫자로 압축된다. 헤스 법칙은 이 창발 변수가 상태함수임을 보여주며, 수천 개의 반응 엔탈피를 단 수백 개의 $\Delta H_f^\circ$ 데이터로 체계화한다. 이 경제성이 열화학 데이터베이스의 힘이다.

---

## 📐 예측·반증

**예측 1**: 임의의 반응에 대해 $\Delta H_{\text{rxn}}^\circ = \sum \nu_i \Delta H_{f,i}^\circ$로 계산한 값이 독립적인 열량계 측정과 $\pm 1\,\mathrm{kJ/mol}$ 이내에서 일치해야 한다. 이것은 현재 고정밀 열량계로 $\pm 0.1\,\mathrm{kJ/mol}$ 수준에서 확인된다.

**예측 2**: 헤스 법칙에 의해 어떤 순환 반응에서도 $\sum \Delta H_i = 0$. 이것이 성립하지 않는다면 에너지 보존 자체가 위반된다.

**예측 3**: 키르히호프 법칙 $d(\Delta H)/dT = \Delta C_P$에 의해, $\Delta C_P > 0$인 반응은 고온에서 덜 발열이다. 이것은 연소 온도 계산의 기반이다.

**반증 조건**: 정밀 열량계에서 동일 반응을 두 가지 독립적 경로로 수행했을 때 엔탈피 차이가 $1\,\mathrm{kJ/mol}$을 넘고 계통 오차로 설명할 수 없다면, 헤스 법칙 — 즉 엔탈피의 상태함수성 — 이 재검토되어야 한다.

---

## 🤔 다음 질문

엔탈피가 정압 반응열을 완전히 설명하지만, 왜 어떤 발열 반응은 자발적으로 일어나지 않고, 어떤 흡열 반응은 자발적으로 진행하는가? 에너지만으로는 자발성을 설명할 수 없다.

→ **[다음: 제2법칙의 두 진술 ▶](../ch3-second-law-entropy/01-second-law-statements.md)**

---

🧩 **Principle** — 엔탈피 $H \equiv U + PV$는 상태함수이며, 정압 조건에서 $\Delta H = Q_P$이다. 헤스 법칙은 엔탈피의 상태함수성의 직접 귀결이며, 반응 경로가 아닌 시작·끝 상태만이 $\Delta H$를 결정한다.

🔬 **Boundary** — 고압 비이상 기체, 상변이 포함, 핵반응, 비평형 빠른 과정에서는 단순한 $\Delta H_f^\circ$ 덧셈으로 충분하지 않다. 반응 엔탈피는 또한 온도에 의존하며 (키르히호프 법칙), 상수가 아니다.

🪜 **Emergence** — $\Delta H$는 수백만 개의 원자 결합 재배열 에너지의 통계적 총합이 단 하나의 거시 숫자로 창발한 것이다. 수천 개의 반응이 수백 개의 $\Delta H_f^\circ$ 값으로 체계화된다는 사실이 이 창발 변수의 강력한 경제성을 보여준다.

---

## 🤔 연습문제

### 문제 1 (기초)

다음 데이터를 이용하여 에탄올 연소 반응의 엔탈피를 헤스 법칙으로 계산하라:
- $\Delta H_f^\circ[\mathrm{C_2H_5OH(l)}] = -277.7\,\mathrm{kJ/mol}$
- $\Delta H_f^\circ[\mathrm{CO_2(g)}] = -393.5\,\mathrm{kJ/mol}$
- $\Delta H_f^\circ[\mathrm{H_2O(l)}] = -285.8\,\mathrm{kJ/mol}$

반응: $\mathrm{C_2H_5OH(l) + 3O_2(g) \to 2CO_2(g) + 3H_2O(l)}$

<details><summary>해설</summary>

헤스 법칙:

$$\Delta H_{\text{rxn}}^\circ = \sum_{\text{생성물}} \nu_i \Delta H_{f,i}^\circ - \sum_{\text{반응물}} \nu_j \Delta H_{f,j}^\circ$$

생성물: $2\,\Delta H_f^\circ[\mathrm{CO_2}] + 3\,\Delta H_f^\circ[\mathrm{H_2O(l)}]$

반응물: $\Delta H_f^\circ[\mathrm{C_2H_5OH(l)}] + 3\,\Delta H_f^\circ[\mathrm{O_2(g)}]$

$\Delta H_f^\circ[\mathrm{O_2(g)}] = 0$ (원소 단체)이므로:

$$\Delta H_{\text{rxn}}^\circ = [2(-393.5) + 3(-285.8)] - [(-277.7) + 0]$$

$$= [-787.0 - 857.4] - [-277.7]$$

$$= -1644.4 + 277.7 = -1366.7\,\mathrm{kJ/mol}$$

$$\boxed{\Delta H_{\text{rxn}}^\circ = -1366.7\,\mathrm{kJ/mol}}$$

발열 반응 ($\Delta H < 0$). 에탄올 46 g (1몰)이 연소될 때 약 1367 kJ의 열이 방출된다. 참고: 에탄올 1 mL ≈ 0.789 g이므로 약 23.4 kJ/mL. $\square$

</details>

### 문제 2 (심화)

25°C에서 다이아몬드($\Delta H_f^\circ = +1.895\,\mathrm{kJ/mol}$)와 흑연($\Delta H_f^\circ = 0$)의 연소 반응을 이용하여, 다이아몬드 → 흑연 상전이 엔탈피를 계산하라. 또한 이 결과가 다이아몬드가 열역학적으로 흑연보다 불안정함을 의미하는지 논하라.

<details><summary>해설</summary>

**연소 반응**:
- 흑연: $\mathrm{C(graphite) + O_2(g) \to CO_2(g)}$, $\Delta H_1 = \Delta H_f^\circ[\mathrm{CO_2}] - 0 = -393.5\,\mathrm{kJ/mol}$
- 다이아몬드: $\mathrm{C(diamond) + O_2(g) \to CO_2(g)}$, $\Delta H_2 = \Delta H_f^\circ[\mathrm{CO_2}] - \Delta H_f^\circ[\mathrm{diamond}] = -393.5 - 1.895 = -395.4\,\mathrm{kJ/mol}$

**헤스 법칙으로 상전이 엔탈피**:
반응 2 - 반응 1 = $\mathrm{C(diamond) \to C(graphite)}$

$$\Delta H_{\text{diamond} \to \text{graphite}} = \Delta H_2 - \Delta H_1 = -395.4 - (-393.5) = -1.895\,\mathrm{kJ/mol}$$

이것은 $\Delta H_f^\circ[\mathrm{diamond}] - \Delta H_f^\circ[\mathrm{graphite}] = 1.895 - 0 = 1.895\,\mathrm{kJ/mol}$ (흑연 → 다이아몬드)의 부호를 뒤집은 값과 같다.

**열역학적 안정성 논의**: $\Delta H < 0$이므로 다이아몬드에서 흑연으로의 변환은 발열 과정이다. 엔탈피 기준으로 흑연이 다이아몬드보다 안정하다.

그러나 자발성은 엔탈피만으로 결정되지 않고 깁스 자유에너지 $\Delta G = \Delta H - T\Delta S$로 결정된다. 상온에서 다이아몬드 → 흑연 변환은 $\Delta G < 0$이지만 활성화 에너지가 매우 크기 때문에 실제로는 일어나지 않는다. "열역학적으로 불안정하지만 운동학적으로 안정하다"는 상황이다. $\square$

</details>

### 문제 3 (논문 비평)

한 논문이 "등적 열량계(bomb calorimeter)로 측정한 연소 에너지 $q_V$와 개방형 열량계로 측정한 연소 열 $q_P$는 어떤 반응에서도 같아야 한다. 이는 에너지 보존의 귀결이다"고 주장한다. 이 주장의 오류를 분석하고, 두 값의 올바른 관계를 유도하라.

<details><summary>해설</summary>

이 주장은 틀렸다.

**오류**: $q_V = \Delta U$이고 $q_P = \Delta H$인데, $\Delta H = \Delta U + \Delta(PV)$이므로 일반적으로 $q_P \neq q_V$이다. 에너지 보존은 이 두 값이 같다고 요구하지 않는다 — 두 측정이 서로 다른 과정(등적 vs 등압)을 거치기 때문이다.

**올바른 관계**:

등적 과정에서: $\Delta U = q_V$ (제1법칙, $W = 0$)

등압 과정에서: $\Delta H = q_P$, 그리고 $\Delta H = \Delta U + \Delta(PV) \approx \Delta U + \Delta n_g RT$

따라서:

$$q_P = q_V + \Delta n_g RT$$

**예시 — 포도당 연소**:

$\mathrm{C_6H_{12}O_6(s) + 6O_2(g) \to 6CO_2(g) + 6H_2O(l)}$

$\Delta n_g = 6 - 6 = 0$ → $q_P = q_V$. 이 경우에만 두 값이 같다.

**예시 — 메탄 연소**:

$\mathrm{CH_4(g) + 2O_2(g) \to CO_2(g) + 2H_2O(l)}$

$\Delta n_g = 1 - 3 = -2$. $q_P - q_V = (-2)(8.314)(298) = -4955\,\mathrm{J/mol} \approx -5\,\mathrm{kJ/mol}$.

연소 실험에서 폭탄 열량계의 $q_V = -802.3\,\mathrm{kJ/mol}$이면 등압 반응열은 $q_P = -802.3 + (-4.96) = -807.3\,\mathrm{kJ/mol}$ (물이 기체일 때) 또는 기체물→액체물 축합을 포함한 $-890.3\,\mathrm{kJ/mol}$이 된다. 정확한 계산은 반응 조건(생성 물의 상)에 따라 달라진다. $\square$

</details>

---

<div align="center">

[◀ 이전: 단열·등온 과정](./04-adiabatic-isothermal.md) · [📚 README](../README.md) · [다음: 제2법칙의 두 진술 ▶](../ch3-second-law-entropy/01-second-law-statements.md)

</div>
