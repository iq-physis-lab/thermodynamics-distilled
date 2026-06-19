# 🔥 이상기체: $PV = nRT$, 그리고 내부에너지는 왜 온도만의 함수인가

*"이상기체는 존재하지 않지만, 그 수학은 영원히 존재한다."*

---

## 🎯 핵심 질문

이상기체 상태방정식 $PV = nRT$는 학교에서 "외워야 할 공식"처럼 가르쳐진다. 그러나 이 방정식이 어디서 왔는지, 그리고 더 놀라운 사실인 — 이상기체의 내부에너지가 압력이나 부피가 아니라 오직 온도에만 의존한다는 것 — 은 실험으로 어떻게 증명하는가?

> **핵심 질문: 이상기체에서 $(\partial U/\partial V)_T = 0$임을 어떻게 실험적으로 증명하는가? 그리고 이 사실은 기체 분자의 어떤 물리적 성질을 반영하는가?**

답의 핵심: 1845년 줄(Joule)의 자유 팽창 실험이 이 질문에 답했다. 단열 자유 팽창에서 온도가 변하지 않는다는 관측은 이상기체의 내부에너지가 부피에 무관함을 직접 증명한다. 이것은 분자들이 서로 상호작용하지 않는다는 이상기체 모형의 핵심 가정과 정확히 대응한다.

---

## 🌍 어디서 나타나나

**진공 기술**: 실험실 진공 펌프에서 기체를 희박하게 만들수록 이상기체 근사가 정확해진다. 입자가속기의 빔 파이프($P \sim 10^{-10}\,\mathrm{Pa}$)에서는 이상기체 법칙이 매우 정확하다.

**대기 과학**: 지구 대기는 상온·저압에서 이상기체에 가깝다. 단열 감률, 대기 혼합, 구름 형성의 기본 계산이 이상기체 상태방정식을 사용한다.

**항성 물리학**: 별 내부의 플라즈마는 전하를 띠지만, 압력이 충분히 높지 않은 영역에서는 이상 기체 방정식을 적용한다. 태양 대기의 압력·온도 구조 계산에 사용된다.

**반도체 공정**: 화학기상증착(CVD)에서 전구체 기체의 유량·압력·온도 관계 계산에 이상기체 법칙을 사용한다.

**풍선**: 헬륨 풍선이 고도에 따라 팽창하는 것, 타이어 압력이 온도에 따라 변하는 것 모두 $PV = nRT$의 귀결이다.

---

## 🔍 직관의 함정

**함정 1 — "이상기체 법칙은 3개의 실험 법칙을 합친 것뿐"**: 보일의 법칙($PV = $ const at $T$), 샤를의 법칙($V \propto T$ at $P$), 아보가드로 법칙($V \propto n$ at $P, T$)을 단순히 합쳤다고 생각하는 경우가 많다. 맞다. 그러나 이 "합침"이 왜 가능한지 — 즉 이 세 독립 법칙이 단 하나의 상태방정식으로 결합되는 이유 — 는 분자 운동론에서 도출할 때 비로소 이해된다.

**함정 2 — "이상기체는 낮은 압력, 높은 온도에서 항상 성립한다"**: 이것은 정성적으로는 맞지만, 양적으로는 주의가 필요하다. 수소($H_2$)는 300 K, 100 atm에서도 이상기체로부터 1% 미만으로 벗어나는 반면, 이산화탄소($CO_2$)는 같은 조건에서 수십 % 벗어날 수 있다. 이상기체 근사의 품질은 반데르발스 계수에 의존한다.

**함정 3 — "$U = U(T)$는 자명하다"**: 이상기체에서 내부에너지가 온도만의 함수라는 것은 전혀 자명하지 않다. 물의 내부에너지는 온도와 압력 모두에 의존한다. $(\partial U/\partial V)_T = 0$은 분자 간 인력이 없다는 것을 전제로 하며, 이것은 실험적으로 확인해야 할 가정이다.

---

## ⚙️ 제1원리 유도

### 1단계: 분자 운동론에서 $PV = nRT$ 유도

$N$개의 분자가 부피 $V$의 용기에 들어 있다. 각 분자는 질량 $m$, 속도 $\vec{v}$를 가진다. $x$방향 속도 $v_x$를 가진 분자가 면적 $A$의 벽에 충돌하면 운동량 변화는 $2mv_x$이고, 단위 시간에 벽에 충돌하는 횟수는 $v_x \cdot A \cdot (N/V) / 2$ (한쪽 방향 분자만 기여):

$$P = \frac{F}{A} = \frac{N}{V} \cdot m \langle v_x^2 \rangle$$

등방성에 의해 $\langle v_x^2 \rangle = \langle v_y^2 \rangle = \langle v_z^2 \rangle = \frac{1}{3}\langle v^2 \rangle$:

$$P = \frac{N}{V} \cdot m \cdot \frac{1}{3}\langle v^2 \rangle = \frac{2}{3}\frac{N}{V} \cdot \frac{1}{2}m\langle v^2 \rangle = \frac{2}{3}\frac{N}{V} \cdot \langle E_{\text{kin}} \rangle$$

따라서:

$$PV = \frac{2}{3}N \langle E_{\text{kin}} \rangle$$

온도를 $\langle E_{\text{kin}} \rangle = \frac{3}{2}kT$ (볼츠만 정의)로 정의하면:

$$PV = \frac{2}{3}N \cdot \frac{3}{2}kT = NkT = nN_A kT = nRT$$

$$\boxed{PV = nRT}$$

여기서 $R = N_A k = 8.314\,\mathrm{J/(mol\cdot K)}$. $\square$

### 2단계: 줄의 자유 팽창 실험과 $(\partial U/\partial V)_T = 0$

**실험 설정**: 단열 용기 안에서 기체가 진공으로 자유 팽창한다. 진공으로의 팽창이므로 기체가 외부에 하는 일은 없다: $\delta W = P_{\text{external}} dV = 0$ (외부 압력이 0). 단열이므로 $\delta Q = 0$.

제1법칙에 의해:

$$\Delta U = 0 \implies U_{\text{final}} = U_{\text{initial}}$$

즉 자유 팽창 후 내부에너지가 변하지 않는다. 부피는 변했지만 (예: $V \to 2V$) $U$가 같다.

**줄의 관측**: 온도가 (측정 오차 범위 내에서) 변하지 않았다 → $\Delta U = 0, \Delta V \neq 0$ → $U$는 $V$에 의존하지 않는다.

**편미분으로 표현**:

$$\left(\frac{\partial U}{\partial V}\right)_T = 0$$

따라서 이상기체에서:

$$\boxed{U = U(T) \text{ 만의 함수}}$$

$\square$

### 3단계: $(\partial U/\partial V)_T = 0$의 열역학 항등식 검증

제2법칙에서 유도되는 열역학 항등식 (ch3에서 엄밀하게 다룬다):

$$\left(\frac{\partial U}{\partial V}\right)_T = T\left(\frac{\partial P}{\partial T}\right)_V - P$$

이상기체 $PV = nRT$에서 $\left(\frac{\partial P}{\partial T}\right)_V = \frac{nR}{V} = \frac{P}{T}$를 대입:

$$\left(\frac{\partial U}{\partial V}\right)_T = T \cdot \frac{P}{T} - P = P - P = 0 \quad \checkmark$$

이 항등식은 상태방정식 $PV = nRT$가 주어지면, $(\partial U/\partial V)_T = 0$이 제2법칙으로부터 자동으로 따라옴을 보여준다. $\square$

### 4단계: 등분배 정리 예고 $U = \frac{f}{2}nRT$

$U = U(T)$이고, 각 자유도마다 $\frac{1}{2}kT$의 에너지가 배분된다는 등분배 정리로부터:

$$\boxed{U = \frac{f}{2}nRT}$$

여기서 $f$는 총 자유도 수이다. 이것은 통계역학의 결과이며, 제2법칙과 볼츠만 통계에서 엄밀하게 유도된다 (→ L2 통계역학).

---

## 🧪 실험·관측 증거

### 실험 1 — 줄 계수와 자유 팽창 온도 변화 측정

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import fsolve

R = 8.314  # J/(mol·K)

# 반데르발스 기체의 줄 계수 (자유 팽창에서 온도 변화)
# (∂T/∂V)_U = -(∂U/∂V)_T / Cv = (a n^2 / V^2) / Cv
# 이상기체: a = 0 → (∂T/∂V)_U = 0

# 반데르발스 상수 (단위: Pa·m^6/mol^2, m^3/mol)
gases_vdw = {
    'He':   {'a': 0.00346, 'b': 23.71e-6, 'Cv_R': 1.5},
    'H2':   {'a': 0.02476, 'b': 26.61e-6, 'Cv_R': 2.5},
    'N2':   {'a': 0.13700, 'b': 38.71e-6, 'Cv_R': 2.5},
    'CO2':  {'a': 0.36440, 'b': 42.67e-6, 'Cv_R': 3.5},
    'H2O':  {'a': 0.55360, 'b': 30.49e-6, 'Cv_R': 3.0},
}

T0 = 300.0  # K
n = 1.0     # mol
V1 = 1e-3   # 초기 부피 (1 L)
V2 = 2e-3   # 최종 부피 (2 L) — 자유 팽창

print("자유 팽창 온도 변화 (반데르발스 기체 vs 이상기체)")
print(f"{'기체':8s}  {'a (Pa·m⁶/mol²)':18s}  {'ΔT (mK)':12s}  {'ΔT/T₀ (%)':12s}")
print("-" * 60)

delta_T_list = []
names_list = []

for name, params in gases_vdw.items():
    a = params['a']
    b = params['b']
    Cv = params['Cv_R'] * R

    # 자유 팽창: ΔU = 0
    # 반데르발스 에너지: U = -an²/V + Cv·T (단순화)
    # -an²/V2 + Cv·T2 = -an²/V1 + Cv·T1
    delta_T = (a * n**2 / Cv) * (1/V1 - 1/V2)  # T2 - T1

    pct = delta_T / T0 * 100
    delta_T_list.append(delta_T * 1000)  # mK로 변환
    names_list.append(name)
    print(f"{name:8s}  {a:.5f}             {delta_T*1000:+10.2f} mK  {pct:+.4f}%")

print(f"\n이상기체:  ΔT = 0 (정확히)")
print("\n→ 이상기체(a=0)에서 자유 팽창 온도 변화 없음")
print("→ a가 클수록 (인력이 강할수록) 팽창 시 온도 하강 커짐")

# 시각화
fig, axes = plt.subplots(1, 2, figsize=(13, 5))

# 줄 계수 vs a
a_vals = [gases_vdw[n]['a'] for n in names_list]
axes[0].scatter(a_vals, delta_T_list, s=100, c='royalblue', zorder=5)
for i, name in enumerate(names_list):
    axes[0].annotate(name, (a_vals[i], delta_T_list[i]),
                     textcoords='offset points', xytext=(5, 5), fontsize=11)
axes[0].axhline(y=0, color='red', linestyle='--', label='이상기체 (a=0)')
axes[0].set_xlabel("반데르발스 상수 a (Pa·m⁶/mol²)")
axes[0].set_ylabel("자유 팽창 온도 변화 ΔT (mK)")
axes[0].set_title("줄 계수: 분자 간 인력과 온도 변화")
axes[0].legend()
axes[0].grid(True, alpha=0.3)

# PV/nRT vs P (이상기체에서의 편차)
P_range = np.linspace(1e5, 1e7, 200)  # 1~100 atm
T_test = 300.0

for name, params in gases_vdw.items():
    a = params['a']
    b = params['b']

    # 반데르발스 방정식에서 V를 수치 해석
    pv_nrt = []
    for P in P_range:
        def vdw_eq(V):
            return (P + a*n**2/V**2) * (V - n*b) - n*R*T_test
        V_sol = fsolve(vdw_eq, n*R*T_test/P)[0]
        pv_nrt.append(P * V_sol / (n * R * T_test))

    axes[1].plot(P_range / 1e5, pv_nrt, label=name)

axes[1].axhline(y=1.0, color='black', linewidth=2, linestyle='-', label='이상기체')
axes[1].set_xlabel("압력 P (atm)")
axes[1].set_ylabel("PV/nRT (압축 인수)")
axes[1].set_title("실제 기체의 이상기체 근사 범위 (300 K)")
axes[1].legend()
axes[1].grid(True, alpha=0.3)
axes[1].set_ylim([0.8, 1.4])

plt.tight_layout()
plt.savefig('ideal_gas_joule.png', dpi=150, bbox_inches='tight')
plt.show()
```

**해석**: 이상기체(a=0)에서 자유 팽창 온도 변화는 정확히 0이다. 실제 기체에서는 분자 간 인력 상수 $a$에 비례하는 작은 온도 하강이 발생한다. 오른쪽 그래프는 낮은 압력에서 모든 기체가 이상기체에 수렴함을 보여준다.

### 실험 2 — 내부에너지의 상태함수성 직접 검증

```python
import numpy as np

R = 8.314
n = 1.0
Cv = 1.5 * R  # 단원자 이상기체

# 이상기체 내부에너지: U = Cv * T (+ 상수)
# 다양한 (T, V, P) 상태에서 U = U(T)만 성립하는지 확인

states = {
    'A': {'T': 300, 'V': 1e-3},
    'B': {'T': 300, 'V': 2e-3},  # 같은 온도, 다른 부피
    'C': {'T': 300, 'V': 5e-3},  # 같은 온도, 더 큰 부피
    'D': {'T': 600, 'V': 1e-3},  # 다른 온도, 같은 부피
    'E': {'T': 600, 'V': 2e-3},  # 다른 온도, 다른 부피
}

# 각 상태의 압력 및 내부에너지 계산
print("이상기체 상태와 내부에너지")
print(f"{'상태':6s} {'T (K)':10s} {'V (mL)':10s} {'P (atm)':10s} {'U (J)':12s}")
print("-" * 52)
for label, s in states.items():
    P = n * R * s['T'] / s['V']
    U = Cv * s['T']
    print(f"{label:6s} {s['T']:10.0f} {s['V']*1e6:10.1f} {P/101325:10.2f} {U:12.2f}")

print("\n핵심 관측:")
U_A = Cv * states['A']['T']
U_B = Cv * states['B']['T']
U_C = Cv * states['C']['T']
print(f"  U(A) = U(B) = U(C) = {U_A:.2f} J  (같은 온도 T=300K, 부피 달라도 U 동일)")
print(f"  U(D) = U(E) = {Cv * 600:.2f} J  (같은 온도 T=600K, 부피 달라도 U 동일)")
print(f"\n→ 이상기체의 U는 오직 T에만 의존: U = Cv·T")

# 자유 팽창 A → B: ΔU = 0, ΔW = 0, ΔQ = 0 확인
print(f"\n자유 팽창 A → B 검증:")
print(f"  ΔU = U(B) - U(A) = {U_B - U_A:.4f} J  (0이어야 함)")
print(f"  ΔW = 0 (진공 팽창)")
print(f"  ΔQ = ΔU + ΔW = {U_B - U_A:.4f} J  (열 교환 없음 ✓)")
```

**해석**: 이상기체에서 온도가 같으면 압력과 부피가 다르더라도 내부에너지 $U$는 동일하다. 이것이 $U = U(T)$의 수치적 확인이며, 줄의 자유 팽창 실험의 이론적 기반이다.

---

## 🔬 경계

- **고압·저온**: 분자 간 인력과 부피 배제 효과가 커지면 이상기체에서 벗어난다. 반데르발스 방정식이 1차 보정이다.
- **임계점 근방**: 기체-액체 상전이 임계점 근방에서 밀도 요동이 극대화되어 이상기체 근사가 완전히 무너진다.
- **상대론적 기체**: 고에너지 입자($kT \sim mc^2$)에서는 상대론적 운동에너지가 필요하고 $PV = nRT$가 수정된다.
- **양자 기체**: $kT \lesssim \frac{\hbar^2}{2mkT} \cdot \frac{N}{V}^{2/3}$ 조건 (드브로이 파장 $\gtrsim$ 입자 간격)에서 페르미-디랙 또는 보즈-아인슈타인 통계를 사용해야 한다.
- **극희박 기체**: 분자 충돌 횟수가 매우 적어 열역학 평형에 도달하지 못하는 경우 (희박 기체 역학, Knudsen 수 $\gg 1$) 상태방정식 자체가 무의미해진다.

---

## 🧬 횡단 원리

**통계역학 (분자 운동론)**: $PV = nRT$는 입자들의 운동량 전달로부터 압력을 계산하여 유도된다. 온도는 평균 운동에너지의 정의이다. 이 유도에서 분자 간 상호작용이 없다는 가정($a = 0$)이 $(\partial U/\partial V)_T = 0$을 야기한다.

**정보 이론**: 이상기체의 볼츠만 엔트로피 $S = Nk[\ln(V/N) + \frac{3}{2}\ln(T) + \text{const}]$는 위상 공간 부피의 로그이다. 이로부터 상태방정식이 회복된다.

**반데르발스 기체**: $\left(P + \frac{an^2}{V^2}\right)\left(V - nb\right) = nRT$. 인력 항 $a$와 부피 배제 항 $b$가 이상기체로부터의 편차를 기술한다. $a \to 0, b \to 0$이면 이상기체 극한이 된다.

---

## 🪜 창발

이상기체 상태방정식은 수십억 개의 분자 충돌로부터 창발한다. 개별 분자는 무작위로 운동하지만, 그 통계적 집단 행동이 $P, V, T, n$이라는 단 4개의 매크로 변수 사이의 명확한 관계 $PV = nRT$로 압축된다. 이 "정보 압축"이 열역학의 창발성의 전형이다.

더 나아가, $(\partial U/\partial V)_T = 0$이라는 결과도 창발적이다: 개별 분자 수준에서는 분자 간 힘이 (약하지만) 존재하지만, 극희박 기체의 집단 행동에서 이 힘의 효과가 통계적으로 사라지면서 이상기체라는 단순한 창발 모형이 성립한다.

---

## 📐 예측·반증

**예측 1**: 이상기체의 자유 팽창에서 온도 변화는 $0$이다 (줄 계수 = 0). 실제로는 매우 정밀한 온도계가 필요하며, 희박 기체에서 이 값은 측정 불확도 범위 내에서 0이다.

**예측 2**: 이상기체의 $PV/nRT = 1$은 압력과 온도에 무관하다. 실제로 고온·저압 조건에서 모든 기체는 이 값에 수렴한다.

**예측 3**: 이상기체를 이용한 온도계 (기체 온도계)는 기체의 종류에 무관하게 동일한 온도를 측정해야 한다. 수소, 헬륨, 질소 기체 온도계가 모두 같은 값을 주는 것이 절대온도 척도의 기반이다.

**반증 조건**: 단열 자유 팽창에서 이상적 기체 조건(극희박, 고온)임에도 불구하고 측정 가능한 온도 변화가 재현 가능하게 관측된다면, 이상기체 모형은 근본적으로 수정되어야 한다.

---

## 🤔 다음 질문

이상기체의 상태방정식과 $U = U(T)$를 알았다. 이제 실제 과정 — 등온 팽창, 단열 압축 — 에서 기체가 하는 일을 계산하고, 서로 다른 과정들을 $PV$ 도표에서 어떻게 비교하는가?

→ **[다음: 단열·등온 과정 ▶](./04-adiabatic-isothermal.md)**

---

🧩 **Principle** — 이상기체에서 단열 자유 팽창 시 온도 변화가 없다는 실험 결과로부터 $(\partial U/\partial V)_T = 0$이 확립된다. 이는 분자 간 인력이 없다는 모형 가정과 정확히 대응하며, $U = U(T)$ 즉 $U = \frac{f}{2}nRT$를 도출한다.

🔬 **Boundary** — 고압·저온, 임계점 근방, 상대론적·양자 체제에서 이상기체 근사는 파괴된다. 반데르발스 방정식이 1차 보정이며, 더 정밀한 기술에는 비리얼 전개(virial expansion)가 필요하다.

🪜 **Emergence** — $PV = nRT$는 수십억 개의 무질서한 분자 충돌로부터 창발하는 결정론적 관계이다. 개별 분자가 아닌 집단의 통계적 행동이 이 단순한 수식으로 압축된다.

---

## 🤔 연습문제

### 문제 1 (기초)

표준 상태(0°C, 1 atm)에서 이상기체 1 몰의 부피를 계산하라. 또한 같은 온도에서 압력을 2 atm으로 두 배 하면 부피는 어떻게 변하는가?

<details><summary>해설</summary>

$T = 273.15\,\mathrm{K}$, $P = 101325\,\mathrm{Pa}$, $n = 1\,\mathrm{mol}$:

$$V = \frac{nRT}{P} = \frac{(1)(8.314)(273.15)}{101325} = 0.02241\,\mathrm{m}^3 = 22.41\,\mathrm{L}$$

이것이 표준 몰 부피 $22.4\,\mathrm{L/mol}$이다.

$P' = 2 \times 101325\,\mathrm{Pa}$로 두 배:

$$V' = \frac{nRT}{P'} = \frac{(1)(8.314)(273.15)}{2 \times 101325} = 11.21\,\mathrm{L}$$

보일의 법칙: 온도 일정 → 부피 반감. $\square$

</details>

### 문제 2 (심화)

열역학 항등식 $\left(\frac{\partial U}{\partial V}\right)_T = T\left(\frac{\partial P}{\partial T}\right)_V - P$를 이용하여, 반데르발스 기체에서 $\left(\frac{\partial U}{\partial V}\right)_T = \frac{an^2}{V^2}$임을 유도하라. 이것의 물리적 의미는?

<details><summary>해설</summary>

반데르발스 상태방정식:

$$P = \frac{nRT}{V - nb} - \frac{an^2}{V^2}$$

$T$에 대한 편미분:

$$\left(\frac{\partial P}{\partial T}\right)_V = \frac{nR}{V - nb}$$

항등식에 대입:

$$\left(\frac{\partial U}{\partial V}\right)_T = T \cdot \frac{nR}{V-nb} - \left(\frac{nRT}{V-nb} - \frac{an^2}{V^2}\right)$$

$$= \frac{nRT}{V-nb} - \frac{nRT}{V-nb} + \frac{an^2}{V^2} = \frac{an^2}{V^2}$$

$$\boxed{\left(\frac{\partial U}{\partial V}\right)_T = \frac{an^2}{V^2} > 0}$$

**물리적 의미**: 부피가 증가할 때 분자 간 평균 거리가 멀어진다. 인력 상수 $a > 0$이면 분자들을 서로 멀리 떼어놓는 데 에너지가 필요하다. 이 에너지가 내부에너지 증가로 나타난다. 자유 팽창에서 이상기체는 온도가 변하지 않지만 반데르발스 기체는 온도가 하강한다 — 팽창에 내부에너지를 소비하기 때문이다. $\square$

</details>

### 문제 3 (논문 비평)

한 논문이 "$PV = nRT$와 $(\partial U/\partial V)_T = 0$은 이상기체의 독립된 두 가정이며, 둘 다 실험으로 확인해야 한다"고 주장한다. 이 주장은 옳은가?

<details><summary>해설</summary>

**반은 옳고, 반은 틀리다.**

$PV = nRT$는 독립적으로 실험 확인이 필요하다: 기체 온도계를 이용한 측정, 보일/샤를/아보가드로 법칙의 검증이 이에 해당한다.

그러나 **$(\partial U/\partial V)_T = 0$은 $PV = nRT$로부터 논리적으로 따라온다**. 열역학 제2법칙으로부터 도출되는 항등식:

$$\left(\frac{\partial U}{\partial V}\right)_T = T\left(\frac{\partial P}{\partial T}\right)_V - P$$

에 $PV = nRT$ 즉 $\left(\frac{\partial P}{\partial T}\right)_V = P/T$를 대입하면:

$$\left(\frac{\partial U}{\partial V}\right)_T = T \cdot \frac{P}{T} - P = 0$$

이것은 **논리적 귀결**이므로 추가적인 독립 실험 확인이 필요하지 않다. 줄의 자유 팽창 실험은 이 논리적 귀결을 **독립적으로 검증**한 것으로, 이상기체 상태방정식의 신뢰성을 높이는 교차 검증이다.

따라서 두 주장은 독립된 가정이 아니라, 제2법칙이 있으면 하나가 다른 하나를 논리적으로 함의한다. 실험 확인의 의미는 "독립 가정의 검증"이 아니라 "내적 일관성의 교차 검증"이다. $\square$

</details>

---

<div align="center">

[◀ 이전: 열용량과 비열](./02-heat-capacity.md) · [📚 README](../README.md) · [다음: 단열·등온 과정 ▶](./04-adiabatic-isothermal.md)

</div>
