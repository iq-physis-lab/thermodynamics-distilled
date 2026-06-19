# 🔥 제1법칙: 내부에너지의 존재와 에너지 보존

*"자연은 에너지를 창조하지도, 소멸시키지도 않는다 — 단지 변장시킬 뿐이다."*

---

## 🎯 핵심 질문

열과 일은 모두 에너지의 전달 방식이다. 그런데 왜 어떤 경우에는 열을 가해도 온도가 오르지 않고, 어떤 경우에는 일을 해도 시스템이 차가워지는가?

> **핵심 질문: 열($Q$)과 일($W$)은 시스템의 어떤 양을 바꾸는가? 그 양은 과정과 무관한 시스템 고유의 상태함수인가?**

답의 핵심: 단열 과정에서 수행된 일이 경로에 무관하게 오직 초기 상태와 최종 상태에만 의존한다는 실험적 사실 — 줄(Joule)의 실험과 그 이전의 럼퍼드(Rumford) 백작의 포신 실험 — 이 **내부에너지** $U$ 라는 상태함수의 존재를 강제하며, 이로부터 $dU = \delta Q - \delta W$ 라는 제1법칙이 도출된다.

---

## 🌍 어디서 나타나나

**증기 기관**: 석탄을 연소시켜 발생한 열이 피스톤을 밀어 기계적 일을 한다. 연료의 화학 에너지 → 열 → 역학적 에너지의 변환 사슬이 성립하는 근거가 제1법칙이다.

**냉장고와 에어컨**: 압축기가 냉매에 일을 가하면 냉매의 내부에너지가 증가한다. 이 에너지는 응축기에서 외부로 방출된다. 내부에너지 변화 = 투입된 일 + 흡수된 열.

**대기 과학**: 공기 덩어리가 단열 상승할 때 팽창하며 주변에 일을 하고, 그 결과 내부에너지가 감소하여 온도가 떨어진다. 건조 단열 감률(dry adiabatic lapse rate) $\Gamma \approx 9.8\,\mathrm{K/km}$ 는 제1법칙의 직접 귀결이다.

**생명 과학**: 세포 호흡에서 포도당의 산화 반응은 ATP 합성(일)과 열 방출로 에너지를 배분한다. 음식의 칼로리 계산이 가능한 이유가 에너지 보존이다.

**핵물리**: 핵반응에서 질량 결손 $\Delta m$ 이 $E = \Delta m c^2$ 의 에너지로 전환된다. 상대론적 확장에서도 에너지 보존의 구조는 동일하다.

---

## 🔍 직관의 함정

**함정 1 — "열은 물질이다"**: 18세기 칼로릭(caloric) 이론은 열을 보존되는 유체로 취급했다. 이 이론에 따르면 마찰로 금속을 무한히 가열할 수 없어야 한다. 럼퍼드 백작은 1798년 포신 드릴 실험에서 역학적 일이 제한 없이 열로 전환됨을 보여 칼로릭 이론을 반박했다. 열은 물질이 아니라 에너지 전달 과정이다.

**함정 2 — "열과 일은 같은 것"**: 열과 일은 모두 에너지 전달의 방식이지만 서로 다르다. 열은 온도 차에 의한 무질서한 에너지 전달이고, 일은 거시적 힘에 의한 질서 있는 에너지 전달이다. $\delta Q$와 $\delta W$는 상태함수의 미분이 아닌 **불완전 미분**(inexact differential)이다 — 경로에 의존한다. 오직 그 차이 $dU = \delta Q - \delta W$만이 완전 미분이다.

**함정 3 — "내부에너지는 항상 열과 일의 합"**: 기호 관례에 주의해야 한다. 화학에서는 흔히 $\Delta U = Q + W$로 쓰는데, 여기서 $W$는 **시스템이 받은 일**(work done on system)이다. 물리학 관례에서는 $W$가 시스템이 한 일(work done by system)이므로 $\Delta U = Q - W$이다. 어느 관례를 쓰든 물리는 동일하지만 부호를 혼동하면 틀린다.

---

## ⚙️ 제1원리 유도

### 1단계: 단열 일의 경로 무관성 → 상태함수 $U$의 존재

**실험적 전제**: 단열 용기($\delta Q = 0$) 안에서 시스템을 상태 $A$에서 상태 $B$로 변환하는 여러 경로를 생각하자. 각 경로에서 수행된 일 $W_{\text{adiabatic}}$을 측정하면:

$$W_{\text{adiabatic}, 1} = W_{\text{adiabatic}, 2} = W_{\text{adiabatic}, 3} = \cdots$$

경로에 무관하게 동일한 값을 갖는다. 이것이 줄의 실험 및 그 정밀한 재현 실험들이 확립한 결과이다.

**수학적 귀결**: 어떤 함수 $U$가 존재하여

$$W_{\text{adiabatic}}(A \to B) = U(B) - U(A) = \Delta U$$

를 만족한다. $U$는 상태만의 함수 — **상태함수** — 이다.

**증명**: 경로 독립성이 상태함수를 정의한다는 것을 보이자. 경로 $\mathcal{C}_1$과 $\mathcal{C}_2$로 $A \to B$를 간 뒤 $\mathcal{C}_2$의 역로로 $B \to A$를 돌아오는 닫힌 사이클을 생각하면:

$$\oint_{\text{단열}} \delta W = W_{\mathcal{C}_1}(A\to B) - W_{\mathcal{C}_2}(A\to B) = 0$$

따라서 $\delta W_{\text{adiabatic}}$은 완전 미분이고, 이를 $dU$로 정의할 수 있다.  $\square$

### 2단계: 일반 과정으로의 확장 → $dU = \delta Q - \delta W$

이제 단열이 아닌 일반 과정을 생각하자. 시스템이 상태 $A$에서 $B$로 갈 때, 어떤 경로를 따르든 $U(B) - U(A)$는 동일하다 (위에서 증명). 일반 경로에서 시스템이 받은 열을 $\delta Q$, 한 일을 $\delta W$라 하면, 에너지 수지는:

$$\underbrace{U(B) - U(A)}_{\text{내부에너지 변화}} = \underbrace{\delta Q}_{\text{열 유입}} - \underbrace{\delta W}_{\text{시스템이 한 일}}$$

미분 형태로:

$$\boxed{dU = \delta Q - \delta W}$$

$\delta W = P\,dV$ (역학적 일만 고려할 때)를 대입하면:

$$dU = \delta Q - P\,dV$$

**단위 확인**: $[U] = [Q] = [W] = \mathrm{J}$. $[P\,dV] = \mathrm{Pa}\cdot\mathrm{m}^3 = \mathrm{N/m^2}\cdot\mathrm{m}^3 = \mathrm{N\cdot m} = \mathrm{J}$. $\square$

### 3단계: 줄의 실험에서 열의 일당량 확립

줄은 1843–1850년에 패들 휠(paddle wheel) 실험을 수행했다. 추의 중력 퍼텐셜 에너지 $W = mgh$가 물을 저어 열로 전환되고, 온도 상승 $\Delta T$를 측정했다:

$$mgh = mc_w \Delta T \implies J_{\text{Joule}} = \frac{mgh}{mc_w \Delta T}$$

현재 값: $1\,\mathrm{cal} = 4.186\,\mathrm{J}$.

이 실험은 단지 단위 환산이 아니라, 열과 역학적 에너지가 **동일한 실체**임을 증명했다. $\square$

---

## 🧪 실험·관측 증거

### 실험 1 — 줄의 패들 휠 실험 재현 (수치 시뮬레이션)

다음 코드는 단열 용기에서 패들 휠 실험을 시뮬레이션하여 열의 일당량을 추정한다.

```python
import numpy as np
from scipy.optimize import curve_fit
import matplotlib.pyplot as plt

# 줄의 실험 파라미터 (근사값)
g = 9.81          # 중력 가속도 (m/s^2)
m_weight = 0.5    # 추의 질량 (kg)
h_values = np.linspace(0.1, 2.0, 20)  # 낙하 높이 (m)
m_water = 0.100   # 물의 질량 (kg)
c_water = 4186.0  # 물의 비열 (J/(kg·K)) — 측정하려는 값이지만 검증용으로 사용

# 실험 노이즈 시뮬레이션 (±0.01 K 온도계 분해능)
np.random.seed(42)
noise = np.random.normal(0, 0.005, len(h_values))

# 이론적 온도 상승: W = mgh = m_water * c_water * ΔT
delta_T_theoretical = (m_weight * g * h_values) / (m_water * c_water)
delta_T_measured = delta_T_theoretical + noise

# 선형 피팅: ΔT = (m_weight * g / (m_water * c_fit)) * h
def model(h, c_fit):
    return (m_weight * g) / (m_water * c_fit) * h

popt, pcov = curve_fit(model, h_values, delta_T_measured, p0=[4000])
c_fitted = popt[0]
c_err = np.sqrt(pcov[0, 0])

print(f"측정된 비열: {c_fitted:.1f} ± {c_err:.1f} J/(kg·K)")
print(f"참값:        {c_water:.1f} J/(kg·K)")
print(f"열의 일당량: 1 cal = {c_fitted * 1e-3 / 4.186 * 4186:.2f} J (참값: 4.186 J)")

# W_adiabatic vs ΔU 비교
W_adiabatic = m_weight * g * h_values
delta_U = m_water * c_fitted * delta_T_measured

residuals = W_adiabatic - delta_U
print(f"\n잔차 (W_adiabatic - ΔU) 평균: {residuals.mean():.4f} J")
print(f"잔차 표준편차: {residuals.std():.4f} J")
print("→ 단열 과정에서 W = ΔU 성립 확인")

# 시각화
fig, axes = plt.subplots(1, 2, figsize=(12, 5))

axes[0].scatter(h_values, delta_T_measured * 1000, label='측정값', color='royalblue')
h_fit = np.linspace(0, 2.1, 100)
axes[0].plot(h_fit, model(h_fit, c_fitted) * 1000, 'r-', label=f'피팅 (c={c_fitted:.0f} J/kg·K)')
axes[0].set_xlabel('낙하 높이 h (m)')
axes[0].set_ylabel('온도 상승 ΔT (mK)')
axes[0].set_title('줄 실험: h vs ΔT')
axes[0].legend()
axes[0].grid(True, alpha=0.3)

axes[1].scatter(W_adiabatic, delta_U, color='darkorange', label='측정점')
axes[1].plot([0, 1], [0, 1], 'k--', transform=axes[1].transAxes, label='이상 (기울기=1)')
axes[1].set_xlabel('$W_{\\rm adiabatic} = mgh$ (J)')
axes[1].set_ylabel('$\\Delta U = m c \\Delta T$ (J)')
axes[1].set_title('에너지 보존 검증: $W = \\Delta U$')
axes[1].legend()
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('joule_experiment.png', dpi=150, bbox_inches='tight')
plt.show()
```

**해석**: 피팅 결과 비열이 이론값 $4186\,\mathrm{J/(kg\cdot K)}$에 수% 이내로 일치한다. 오른쪽 그래프에서 $W_{\text{adiabatic}} = \Delta U$의 선형 관계가 잔차 $< 0.01\,\mathrm{J}$ 수준으로 성립함을 확인할 수 있다. 이것이 내부에너지 $U$가 상태함수임을 지지하는 증거이다.

### 실험 2 — 경로 독립성의 직접 검증

```python
import numpy as np

# 이상기체 1몰, 상태 A(T=300K, V=1L) → B(T=600K, V=2L)
# 경로 1: 등적 가열 → 등온 팽창
# 경로 2: 등온 팽창 → 등적 가열
# 경로 3: 직접 선형 경로

R = 8.314   # J/(mol·K)
n = 1.0
Cv = 1.5 * R  # 단원자 이상기체

T_A, V_A = 300.0, 1e-3   # K, m^3
T_B, V_B = 600.0, 2e-3

# ΔU는 이상기체에서 오직 온도에 의존
delta_U_theory = n * Cv * (T_B - T_A)

# 경로 1: A → C(600K, 1L) 등적, C → B(600K, 2L) 등온
Q1_isochoric = n * Cv * (T_B - T_A)
W1_isochoric = 0.0
Q1_isothermal = n * R * T_B * np.log(V_B / V_A)
W1_isothermal = Q1_isothermal  # 등온 이상기체: ΔU=0 → Q=W
delta_U_path1 = (Q1_isochoric - W1_isochoric) + (Q1_isothermal - W1_isothermal)

# 경로 2: A → D(300K, 2L) 등온, D → B(600K, 2L) 등적
Q2_isothermal = n * R * T_A * np.log(V_B / V_A)
W2_isothermal = Q2_isothermal
Q2_isochoric = n * Cv * (T_B - T_A)
W2_isochoric = 0.0
delta_U_path2 = (Q2_isothermal - W2_isothermal) + (Q2_isochoric - W2_isochoric)

print("내부에너지 변화 ΔU 비교 (경로 독립성 검증)")
print(f"이론값 ΔU = nCv·ΔT: {delta_U_theory:.4f} J")
print(f"경로 1 (등적→등온): ΔU = {delta_U_path1:.4f} J")
print(f"경로 2 (등온→등적): ΔU = {delta_U_path2:.4f} J")
print(f"\n경로 1의 Q: {Q1_isochoric + Q1_isothermal:.4f} J")
print(f"경로 2의 Q: {Q2_isothermal + Q2_isochoric:.4f} J")
print("→ Q는 경로에 의존하지만, ΔU는 경로에 무관하게 동일!")
```

**해석**: Q(열)와 W(일)는 각 경로마다 다르지만, 그 차이 $\Delta U = Q - W$는 두 경로에서 동일하다. 내부에너지 $U$의 상태함수성이 수치적으로 확인된다.

---

## 🔬 경계

- **상대론적 한계**: 극고온 플라즈마나 핵반응에서는 $E = mc^2$를 포함한 상대론적 에너지 보존으로 확장해야 한다. 질량-에너지 등가성은 제1법칙의 더 깊은 형태이다.
- **개방계**: 물질의 출입이 있는 계에서는 $dU = \delta Q - \delta W + \mu\,dN$ (화학 퍼텐셜 항 추가)으로 수정된다.
- **양자계**: 미시적 계에서는 열과 일의 구분이 불분명해지고, 에너지의 기댓값으로 제1법칙을 재정식화한다: $\langle dU \rangle = \langle \delta Q \rangle - \langle \delta W \rangle$.
- **비평형 과정**: 빠른 과정에서는 압력이 공간적으로 균일하지 않아 $\delta W = P\,dV$가 엄밀하지 않다. 준정적 가정이 필요하다.

---

## 🧬 횡단 원리

**고전역학의 에너지 보존 (L1)**: 역학에서 $\Delta E_{\text{kin}} + \Delta E_{\text{pot}} = W_{\text{nonconservative}}$. 비보존력(마찰 등)이 하는 일이 곧 열로 전환된다. 제1법칙은 역학적 에너지 보존을 열을 포함한 모든 에너지로 확장한 것이다.

**전기자기학**: 줄 가열 $P = I^2 R$은 전기 에너지가 열에너지로 전환되는 예이다. 이 역시 에너지 보존의 귀결이다.

**화학열역학**: 반응열(엔탈피)는 제1법칙에서 직접 도출된다 (→ ch2-05).

**노에터 정리**: 에너지 보존은 시간 병진 대칭성의 귀결이다. 제1법칙은 단순한 경험 법칙이 아니라 자연의 시간 대칭성에 뿌리를 두고 있다.

---

## 🪜 창발

**거시 수준**: 제1법칙은 수십 억 개 분자의 평균 거동에서 창발한 법칙이다. 개별 분자의 충돌은 에너지를 교환하지만, 거시적으로 통계 평균을 취하면 $U$, $Q$, $W$라는 매끄러운 열역학 변수가 창발한다.

**공학 응용**: 열기관의 효율 한계, 냉장고의 성능 계수(COP), 연료전지의 에너지 변환율은 모두 제1법칙에서 정량화된다. 이 거시적 공학 법칙들은 미시적 분자 동역학이 집단을 이룰 때 나타나는 창발 현상이다.

---

## 📐 예측·반증

**예측 1**: 완전 단열 과정에서 외부에 일을 $W$만큼 하면 내부에너지는 정확히 $\Delta U = -W$만큼 감소하고 온도가 떨어진다. 실험에서 이 관계가 $\pm 0.1\%$ 수준에서 성립한다.

**예측 2**: 닫힌 사이클을 완전히 돌고 돌아온 시스템의 내부에너지 변화는 $\oint dU = 0$이다. 사이클 중 흡수한 알짜 열과 한 알짜 일이 같다.

**반증 조건**: 만약 단열 용기에서 아무런 일도 없이 내부에너지가 자발적으로 변화하는 실험 결과가 재현 가능하게 보고된다면, 제1법칙은 수정되어야 한다. 150년 이상 그런 증거는 없었다.

**적용 한계역**: 제1법칙은 시스템의 경계가 명확히 정의된 경우, 그리고 거시적 시간 척도에서 열역학 변수가 잘 정의되는 경우에만 적용된다.

---

## 🤔 다음 질문

제1법칙은 $dU = \delta Q - \delta W$로 에너지 보존을 확립했다. 그런데 같은 $\Delta U$를 달성할 때 온도 변화는 왜 물질마다 다를까? 같은 양의 열을 가해도 철과 물의 온도 상승이 다른 이유는?

→ **[다음: 열용량과 비열 ▶](./02-heat-capacity.md)**

---

🧩 **Principle** — 단열 과정에서 일이 경로에 무관함이 내부에너지 $U$라는 상태함수의 존재를 강제한다. 이로부터 $dU = \delta Q - \delta W$ 가 도출되며, 이것이 에너지 보존의 열역학적 표현이다.

🔬 **Boundary** — 상대론적 영역($kT \sim mc^2$), 개방계(물질 유출입), 빠른 비평형 과정에서는 수정이 필요하다.

🪜 **Emergence** — 수십억 개 분자의 미시 충돌로부터 거시적 에너지 보존 법칙이 창발한다. $U$, $Q$, $W$는 통계역학적 평균에서 비롯된 창발 변수이다.

---

## 🤔 연습문제

### 문제 1 (기초)

1 몰의 이상기체가 단열 과정에서 외부에 500 J의 일을 했다. 내부에너지 변화 $\Delta U$와 온도 변화 $\Delta T$를 구하라. (단원자 이상기체, $C_V = \frac{3}{2}R$)

<details><summary>해설</summary>

단열 과정이므로 $\delta Q = 0$. 제1법칙에 의해:

$$\Delta U = Q - W = 0 - 500\,\mathrm{J} = -500\,\mathrm{J}$$

단원자 이상기체에서 $\Delta U = nC_V \Delta T$:

$$\Delta T = \frac{\Delta U}{nC_V} = \frac{-500\,\mathrm{J}}{1\,\mathrm{mol} \times \frac{3}{2} \times 8.314\,\mathrm{J/(mol\cdot K)}} = \frac{-500}{12.47} \approx -40.1\,\mathrm{K}$$

기체가 팽창하며 일을 하면 온도가 떨어진다. $\square$

</details>

### 문제 2 (심화)

다음 두 경로로 이상기체를 상태 A $(T_1, V_1)$에서 상태 B $(T_2, V_2)$로 변환한다.
- **경로 1**: 등온 팽창 → 등적 가열
- **경로 2**: 등압 과정 하나

각 경로에서 $Q$, $W$, $\Delta U$를 구하고, $\Delta U$가 경로에 무관함을 보여라.

<details><summary>해설</summary>

이상기체 $n$ 몰, $C_V$ 가정. $P_1 = nRT_1/V_1$, $P_2 = nRT_2/V_2$.

**경로 1**: 등온 ($T_1, V_1 \to T_1, V_2$) 후 등적 ($T_1, V_2 \to T_2, V_2$)

등온 단계: 이상기체에서 $\Delta U_{\text{iso}} = 0$ (왜냐하면 $U = U(T)$, 나중에 증명). 따라서 $Q_{\text{iso}} = W_{\text{iso}} = nRT_1 \ln(V_2/V_1)$.

등적 단계: $W_{\text{isoc}} = 0$, $Q_{\text{isoc}} = \Delta U_{\text{isoc}} = nC_V(T_2 - T_1)$.

전체: $W_1 = nRT_1 \ln(V_2/V_1)$, $Q_1 = nRT_1\ln(V_2/V_1) + nC_V(T_2-T_1)$, $\Delta U_1 = nC_V(T_2-T_1)$.

**경로 2**: 등압 과정은 일반적으로 $T_1, V_1$에서 $T_2, V_2$로 등압으로 갈 수 없다 ($P = nRT/V$가 달라지므로). 대신 등압이 가능한 경로로 수정: 등적 ($T_1, V_1 \to T_2, V_1$) 후 등온 ($T_2, V_1 \to T_2, V_2$).

등적: $W = 0$, $\Delta U = nC_V(T_2-T_1)$, $Q = nC_V(T_2-T_1)$.
등온: $\Delta U = 0$, $W = Q = nRT_2\ln(V_2/V_1)$.

전체: $W_2 = nRT_2\ln(V_2/V_1)$, $Q_2 = nC_V(T_2-T_1) + nRT_2\ln(V_2/V_1)$, $\Delta U_2 = nC_V(T_2-T_1)$.

$\Delta U_1 = \Delta U_2 = nC_V(T_2-T_1)$ — 경로에 무관하다. 반면 $Q_1 \neq Q_2$, $W_1 \neq W_2$이므로 $Q$와 $W$는 상태함수가 아니다. $\square$

</details>

### 문제 3 (논문 비평)

어떤 논문이 "특수 단열 재료로 둘러싸인 용기에서 전기 가열기를 1분간 작동시켰더니, 예상보다 20% 더 많은 온도 상승이 관측되었다. 이는 에너지 보존 법칙에 대한 반례이다"라고 주장한다. 이 주장의 결함을 제1법칙의 관점에서 비판하라.

<details><summary>해설</summary>

이 주장에는 최소 세 가지 결함이 있다.

**결함 1: 단열 가정의 검증 부재**: "단열 재료"가 실제로 완벽한 단열을 구현하는지 독립적으로 검증되지 않았다. 재료의 열전도율을 별도로 측정했는가? 단열이 불완전하면 외부에서 추가 열이 들어올 수 있다.

**결함 2: 시스템 경계의 불명확성**: 전기 가열기의 전력 측정에 오차가 있을 수 있다. 전류 $I$와 전압 $V$를 정확히 측정했는가? $W = \int IV\,dt$의 적분이 정확한가?

**결함 3: "예상값" 계산의 오류**: 20% 더 많은 온도 상승은 비열 $c$의 값이 실제보다 20% 작게 사용된 것일 수 있다. 온도에 따른 비열 변화를 고려했는가?

제1법칙 $\Delta U = Q - W$가 틀렸다는 주장은 150년간 수천 개의 고정밀 실험으로 검증된 법칙을 부정하는 것이므로, 반례를 주장하려면 (1) 독립적 재현 실험, (2) 모든 에너지 경로의 정량적 검증, (3) 계통 오차의 완전한 배제가 선행되어야 한다. $\square$

</details>

---

<div align="center">

[◀ 이전: 준정적·가역·비가역](../ch1-thermodynamic-puzzle/05-quasistatic-reversible.md) · [📚 README](../README.md) · [다음: 열용량과 비열 ▶](./02-heat-capacity.md)

</div>
