# 🔥 반데르발스 기체: 실제 기체의 제1원리

*"이상 기체는 점 입자들의 공허한 약속이다. 반데르발스는 그 약속을 깨고 분자의 현실을 방정식에 새겼다."*

---

## 🎯 핵심 질문

이상 기체 방정식 $PV = nRT$는 놀랍도록 단순하다. 그러나 실험실에서 기체를 압축하면 이상 기체가 예측하는 것과 전혀 다른 일이 벌어진다. 압력을 충분히 높이면 기체는 갑자기 **액체로 변한다.** 이상 기체 방정식은 이 현상을 설명하지 못한다.

> **왜 이상 기체는 절대로 액화되지 않는가? 그리고 어떤 최소한의 수정으로 기체-액체 상전이를 포착할 수 있는가?**

반데르발스(Johannes Diderik van der Waals)는 1873년 분자 간 인력과 유한한 분자 크기라는 두 가지 물리적 사실을 이상 기체 방정식에 도입했다. 결과로 얻은 방정식은 임계점을 가지며, 그 임계점에서 $P_c v_c / (RT_c) = 3/8$이라는 놀랍도록 보편적인 비율이 도출된다. 이 유도를 단계적으로 구성하고, 맥스웰 등면적 작도로 불안정 구간을 제거하여 물리적 상평형 곡선을 복원한다.

---

## 🌍 어디서 나타나나

반데르발스 방정식은 단순한 교과서 모델이 아니다. 다음 상황에서 직접 등장한다.

- **화학공학의 상평형 계산**: 냉매, 천연가스, 이산화탄소 포집 공정에서 기체-액체 평형을 계산할 때 반데르발스 방정식의 후계자들(Peng-Robinson, Soave-Redlich-Kwong 상태방정식)이 쓰인다. 이들은 모두 반데르발스 구조를 계승한다.
- **임계 현상의 원형**: 임계점 근방에서 보편 지수(critical exponents)가 나타난다. 반데르발스 방정식이 예측하는 지수는 실험과 완전히 일치하지는 않지만(mean-field 근사의 한계), 임계점 개념 자체를 제시한 것은 반데르발스다.
- **대응 상태의 법칙**: 서로 다른 물질들의 환산 변수(reduced variables) $P_r, v_r, T_r$로 표현된 상태방정식이 보편적 형태를 가진다는 사실은 화학공학 설계의 핵심 도구다.
- **초임계 유체**: $T > T_c$, $P > P_c$인 초임계 상태는 기체도 액체도 아닌 독특한 용매 특성을 가진다. 초임계 $\mathrm{CO}_2$ 추출, 초임계 물 산화가 실제 산업 공정에 쓰인다.

---

## 🔍 직관의 함정

**함정 1 — "이상 기체 방정식은 저압에서만 틀린다"**

이 말은 반만 맞다. 저압, 고온에서 이상 기체는 좋은 근사다. 그러나 이상 기체 방정식은 **어떤 온도에서도 액화를 예측하지 못한다.** $PV = nRT$에서 $P$를 아무리 높여도 $V$는 0에 근접할 뿐, 불연속적인 상전이는 절대 나타나지 않는다. 이것은 저압 보정의 문제가 아니라 방정식의 구조적 결함이다.

**함정 2 — "반데르발스 방정식의 불안정 구간(∂P/∂v > 0)은 실험적으로 관측 가능하다"**

$\partial P / \partial v > 0$인 구간은 열역학적으로 불안정하다. 이 구간에서 부피를 늘리면 압력이 오히려 올라간다는 것은 압축률이 음수임을 의미하며, 이는 평형 조건을 위반한다. 실험에서 이 구간은 관측되지 않는다 — 시스템은 맥스웰 작도가 예측하는 평탄한 압력(상공존)으로 도약한다. 일부 준안정 상태(과냉각 액체, 과열 증기)는 짧은 시간 관측되지만, 진정한 불안정 구간은 아니다.

**함정 3 — "보편비 3/8은 단순한 우연이다"**

$P_c v_c / (RT_c) = 3/8$은 우연이 아니다. 이 값은 반데르발스 방정식의 구조, 즉 임계점 조건 $\partial P / \partial v = \partial^2 P / \partial v^2 = 0$으로부터 **강제적으로** 도출된다. 실제 기체의 측정값은 대략 0.27~0.29로 3/8 = 0.375보다 작은데, 이는 반데르발스 방정식이 mean-field 근사임을 보여주는 증거다. 그러나 그 값이 물질에 무관하다는 보편성은 실험으로도 확인된다.

---

## ⚙️ 제1원리 유도

### Step 1: 이상 기체 방정식의 두 가지 수정

이상 기체를 가정하는 두 조건은:
1. 분자 간 상호작용 없음
2. 분자의 크기 무시

**수정 1 — 분자 간 인력**: 실제 분자들은 서로 당긴다. 용기 벽 근처의 분자는 내부 분자들로부터 안쪽으로 당겨지므로, 벽에 가하는 압력이 이상 기체보다 **감소**한다. 이 감소량은 벽 근처 분자 밀도(∝ $1/v$)와 내부에서 당기는 분자 밀도(∝ $1/v$)의 곱에 비례한다. 따라서 압력 감소량은 $a/v^2$에 비례한다. 유효 압력:

$$P_\text{eff} = P + \frac{a}{v^2}$$

여기서 $v = V/n$은 몰부피, $a > 0$은 인력의 강도를 나타내는 물질별 상수다.

**수정 2 — 유한 분자 크기**: 실제 분자는 부피를 차지한다. 분자들이 서로 뚫고 지나갈 수 없으므로, 분자가 자유롭게 움직일 수 있는 유효 부피는 $v - b$이다. 여기서 $b > 0$은 몰당 제외 부피(excluded volume)로, 한 분자 부피의 4배에 해당한다.

두 수정을 결합하면:

$$\boxed{\left(P + \frac{a}{v^2}\right)(v - b) = RT}$$

이것이 **반데르발스 방정식**이다. $a = b = 0$으로 놓으면 이상 기체 방정식으로 환원된다. $\square$

---

### Step 2: 임계점 조건 설정

반데르발스 방정식을 $P$에 대해 정리하면:

$$P = \frac{RT}{v - b} - \frac{a}{v^2}$$

$P$-$v$ 등온선을 그리면 $T$가 높을 때는 단조 감소하지만, $T$가 낮을 때는 극대값과 극솟값이 나타나는 **S자 곡선**이 된다. 임계 온도 $T_c$에서 이 극대와 극소가 **하나의 점으로 수렴**한다. 이 임계점에서 1차, 2차 도함수가 동시에 0이어야 한다:

$$\frac{\partial P}{\partial v}\bigg|_{T = T_c} = 0 \qquad \text{(극값 조건)}$$

$$\frac{\partial^2 P}{\partial v^2}\bigg|_{T = T_c} = 0 \qquad \text{(극대=극소 조건)}$$

$P$를 $v$로 편미분하면:

$$\frac{\partial P}{\partial v} = -\frac{RT}{(v-b)^2} + \frac{2a}{v^3}$$

$$\frac{\partial^2 P}{\partial v^2} = \frac{2RT}{(v-b)^3} - \frac{6a}{v^4}$$

두 조건을 연립한다:

$$-\frac{RT_c}{(v_c - b)^2} + \frac{2a}{v_c^3} = 0 \tag{I}$$

$$\frac{2RT_c}{(v_c - b)^3} - \frac{6a}{v_c^4} = 0 \tag{II}$$

$\square$

---

### Step 3: $P_c$, $v_c$, $T_c$ 유도

식 (I)에서:

$$RT_c = \frac{2a(v_c - b)^2}{v_c^3} \tag{I'}$$

식 (II)에서:

$$RT_c = \frac{3a(v_c - b)^3}{v_c^4} \tag{II'}$$

(I')과 (II')을 같다고 놓으면:

$$\frac{2a(v_c - b)^2}{v_c^3} = \frac{3a(v_c - b)^3}{v_c^4}$$

$a \neq 0$이고 $v_c \neq b$이므로 양변을 $a(v_c-b)^2/v_c^3$으로 나누면:

$$2 = \frac{3(v_c - b)}{v_c}$$

$$2v_c = 3v_c - 3b$$

$$\boxed{v_c = 3b}$$

이를 (I')에 대입하면 ($v_c - b = 2b$, $v_c^3 = 27b^3$):

$$RT_c = \frac{2a \cdot 4b^2}{27b^3} = \frac{8a}{27b}$$

$$\boxed{T_c = \frac{8a}{27Rb}}$$

반데르발스 방정식에 $v = v_c = 3b$, $T = T_c$를 대입하면:

$$P_c = \frac{RT_c}{v_c - b} - \frac{a}{v_c^2} = \frac{R \cdot \frac{8a}{27Rb}}{2b} - \frac{a}{9b^2} = \frac{4a}{27b^2} - \frac{3a}{27b^2} = \frac{a}{27b^2}$$

$$\boxed{P_c = \frac{a}{27b^2}}$$

$\square$

---

### Step 4: 보편비 $P_c v_c / (RT_c) = 3/8$ 유도

이제 세 임계값을 직접 대입한다:

$$\frac{P_c v_c}{RT_c} = \frac{\dfrac{a}{27b^2} \cdot 3b}{R \cdot \dfrac{8a}{27Rb}}$$

분자: $\dfrac{a}{27b^2} \cdot 3b = \dfrac{a}{9b}$

분모: $R \cdot \dfrac{8a}{27Rb} = \dfrac{8a}{27b}$

따라서:

$$\frac{P_c v_c}{RT_c} = \frac{\dfrac{a}{9b}}{\dfrac{8a}{27b}} = \frac{a}{9b} \cdot \frac{27b}{8a} = \frac{27}{72} = \frac{3}{8}$$

$$\boxed{\frac{P_c v_c}{RT_c} = \frac{3}{8}}$$

이 값은 물질 상수 $a$, $b$에 무관하다. 이는 모든 반데르발스 기체가 임계점에서 동일한 압축 인수를 가짐을 의미한다. 이상 기체의 $Z = PV/nRT = 1$과 비교하면, $3/8 = 0.375$는 임계점에서 실제 기체의 비이상성을 정량화한다. $\square$

---

### Step 5: 환산 변수와 대응 상태의 법칙

환산(reduced) 변수를 정의한다:

$$P_r = \frac{P}{P_c}, \qquad v_r = \frac{v}{v_c}, \qquad T_r = \frac{T}{T_c}$$

즉 $P = P_c P_r = \dfrac{a}{27b^2} P_r$, $v = v_c v_r = 3b \, v_r$, $T = T_c T_r = \dfrac{8a}{27Rb} T_r$을 반데르발스 방정식에 대입한다:

$$\left(\frac{a}{27b^2} P_r + \frac{a}{9b^2 v_r^2}\right)(3b\, v_r - b) = R \cdot \frac{8a}{27Rb} T_r$$

좌변의 첫 인수:

$$\frac{a}{27b^2}\left(P_r + \frac{3}{v_r^2}\right)$$

두 번째 인수: $b(3v_r - 1)$

우변: $\dfrac{8a}{27b} T_r$

따라서:

$$\frac{a}{27b^2}\left(P_r + \frac{3}{v_r^2}\right) \cdot b(3v_r - 1) = \frac{8a}{27b} T_r$$

양변을 $\dfrac{a}{27b^2}$로 나누고 정리하면:

$$\boxed{\left(P_r + \frac{3}{v_r^2}\right)\!\left(3v_r - 1\right) = 8T_r}$$

이것이 **환산 반데르발스 방정식**이다. 물질 상수 $a$, $b$가 완전히 사라졌다. 이것이 **대응 상태의 법칙(law of corresponding states)**이다: 서로 다른 기체라도 환산 변수로 표현하면 동일한 상태방정식을 만족한다. $\square$

---

### Step 6: 맥스웰 등면적 작도

$T < T_c$에서 반데르발스 등온선은 $\partial P / \partial v > 0$인 불안정 구간을 포함한다. 이 구간은 물리적으로 실현 불가능하다. 실제 시스템은 어떻게 행동하는가?

기체-액체 상공존(two-phase coexistence)에서 깁스 자유에너지 $G = H - TS$는 두 상에서 같아야 한다. 등온 과정에서 $dG = v\, dP$이므로, 기체 상태 $(v_g)$에서 액체 상태 $(v_l)$로 가는 경로를 따라:

$$G_g - G_l = \int_{v_l}^{v_g} v\, dP = 0$$

부분 적분을 이용하면 $\int v\, dP = [Pv]_{v_l}^{v_g} - \int P\, dv$이므로:

$$P^*(v_g - v_l) = \int_{v_l}^{v_g} P(v)\, dv$$

여기서 $P^*$는 상공존 압력이다. 이 조건을 기하학적으로 해석하면: **반데르발스 등온선에서 수평선 $P = P^*$이 S자 곡선과 만드는 두 면적이 서로 같아야 한다.** 이것이 **맥스웰 등면적 작도(Maxwell equal-area construction)**이다.

$$\boxed{P^*(v_g - v_l) = \int_{v_l}^{v_g} P_\text{vdW}(v)\, dv}$$

이 조건으로 결정된 $P^*$, $v_l$, $v_g$가 물리적 상공존 상태를 정의한다. $T \to T_c$에서 $v_l \to v_g \to v_c$이며, 상전이의 불연속성이 사라진다. $\square$

---

## 🧪 실험·관측 증거

### 실험 1 — 반데르발스 등온선과 맥스웰 작도

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import brentq
from scipy.integrate import quad

# -----------------------------------------------------------------------
# 반데르발스 방정식 — 환산 변수 (Pr, vr, Tr)
# (Pr + 3/vr^2)(3*vr - 1) = 8*Tr
# -----------------------------------------------------------------------

def P_vdw(vr, Tr):
    """환산 반데르발스 압력 Pr(vr, Tr)"""
    return 8 * Tr / (3 * vr - 1) - 3 / vr**2

def verify_universal_ratio():
    """
    보편비 Pc*vc/(R*Tc) = 3/8 수치 검증.
    임의의 a, b 값에 대해 Pc, vc, Tc를 계산하고 비율을 확인한다.
    """
    print("=" * 50)
    print("보편비 Pc*vc/(R*Tc) 수치 검증")
    print("=" * 50)
    R = 8.314  # J/(mol·K)

    test_cases = [
        ("CO2",    0.3658, 4.286e-5),
        ("H2O",    0.5536, 3.049e-5),
        ("N2",     0.1370, 3.870e-5),
        ("임의값", 0.50,   5.00e-5),
    ]

    for name, a, b in test_cases:
        Pc = a / (27 * b**2)
        vc = 3 * b
        Tc = 8 * a / (27 * R * b)
        ratio = Pc * vc / (R * Tc)
        print(f"{name:6s}: Pc={Pc/1e5:.4f} bar, vc={vc*1e6:.2f} cm³/mol, "
              f"Tc={Tc:.2f} K, Pc*vc/(R*Tc) = {ratio:.6f}")

    print(f"\n이론값 3/8 = {3/8:.6f}")
    print("모든 물질에서 보편비 3/8이 성립함을 확인")

verify_universal_ratio()

# -----------------------------------------------------------------------
# 맥스웰 등면적 작도
# 주어진 Tr < 1 에서 상공존 압력 P* 와 vl, vg 를 구한다.
# -----------------------------------------------------------------------

def maxwell_construction(Tr, vr_min=0.40, vr_max=8.0):
    """
    등면적 조건 f(P*) = 0 을 풀어 상공존 압력 P*, 액체 vl, 기체 vg 를 반환.
    f(P*) = integral_{vl}^{vg} [P_vdw(v,Tr) - P*] dv = 0
    """
    # S자 곡선의 극대·극소 위치를 찾아 vl, vg 초기 범위 설정
    vr_arr = np.linspace(vr_min, vr_max, 2000)
    Pr_arr = P_vdw(vr_arr, Tr)

    # 극대 (불안정 구간 왼쪽 경계 부근) 와 극소 (오른쪽 경계 부근)
    # ∂P/∂v = 0: -8Tr/(3vr-1)^2 + 6/vr^3 = 0
    # => 6(3vr-1)^2 = 8Tr * vr^3  (수치적으로 풀기)
    def dPdv(vr, Tr):
        return -8 * Tr / (3 * vr - 1)**2 + 6 / vr**3

    # 극대와 극소 vr 탐색
    sign_changes = np.where(np.diff(np.sign(dPdv(vr_arr, Tr))))[0]
    if len(sign_changes) < 2:
        return None  # Tr >= 1이면 극값 없음

    v_local_max = brentq(dPdv, vr_arr[sign_changes[0]], vr_arr[sign_changes[0]+1],
                         args=(Tr,))
    v_local_min = brentq(dPdv, vr_arr[sign_changes[1]], vr_arr[sign_changes[1]+1],
                         args=(Tr,))

    P_max = P_vdw(v_local_max, Tr)
    P_min = P_vdw(v_local_min, Tr)

    # 등면적 조건: P*에 대한 함수
    def area_difference(Pstar):
        """
        수평선 P* 와 반데르발스 등온선 사이 면적 차이.
        P_vdw(vl) = P_vdw(vg) = Pstar 를 먼저 찾는다.
        """
        # vl: 액체 쪽 교점 (v < v_local_max)
        try:
            vl = brentq(lambda v: P_vdw(v, Tr) - Pstar, vr_min + 0.01, v_local_max)
        except ValueError:
            return np.nan
        # vg: 기체 쪽 교점 (v > v_local_min)
        try:
            vg = brentq(lambda v: P_vdw(v, Tr) - Pstar, v_local_min, vr_max - 0.01)
        except ValueError:
            return np.nan
        # 면적 차 = integral P_vdw dv - P*(vg - vl)
        area, _ = quad(lambda v: P_vdw(v, Tr), vl, vg)
        return area - Pstar * (vg - vl)

    # P* 는 P_min 과 P_max 사이에 존재
    Pstar = brentq(area_difference, P_min * 1.001, P_max * 0.999)

    # 최종 vl, vg
    vl = brentq(lambda v: P_vdw(v, Tr) - Pstar, vr_min + 0.01, v_local_max)
    vg = brentq(lambda v: P_vdw(v, Tr) - Pstar, v_local_min, vr_max - 0.01)

    return Pstar, vl, vg

# -----------------------------------------------------------------------
# 그림 1: 반데르발스 등온선 (환산 변수)
# -----------------------------------------------------------------------
fig, axes = plt.subplots(1, 2, figsize=(14, 6))

vr = np.linspace(0.42, 5.0, 1000)
Tr_values = [0.80, 0.85, 0.90, 0.95, 1.00, 1.10, 1.30]
colors = plt.cm.RdBu_r(np.linspace(0.1, 0.9, len(Tr_values)))

ax1 = axes[0]
for Tr, color in zip(Tr_values, colors):
    Pr = P_vdw(vr, Tr)
    label = f"$T_r = {Tr:.2f}$"
    ax1.plot(vr, Pr, color=color, lw=1.8, label=label)

ax1.axhline(1.0, color='k', lw=0.8, ls='--', alpha=0.4, label='$P_r = 1$ (임계압)')
ax1.axvline(1.0, color='k', lw=0.8, ls=':', alpha=0.4)
ax1.plot(1.0, 1.0, 'k*', ms=12, label='임계점 $(1,1)$')
ax1.set_xlim(0.4, 5.0)
ax1.set_ylim(-0.2, 2.5)
ax1.set_xlabel('$v_r = v/v_c$', fontsize=13)
ax1.set_ylabel('$P_r = P/P_c$', fontsize=13)
ax1.set_title('반데르발스 등온선 (환산 변수)', fontsize=13)
ax1.legend(fontsize=9, loc='upper right')
ax1.grid(alpha=0.3)

# -----------------------------------------------------------------------
# 그림 2: 맥스웰 등면적 작도 (Tr = 0.85)
# -----------------------------------------------------------------------
ax2 = axes[1]
Tr_demo = 0.85
result = maxwell_construction(Tr_demo)

if result:
    Pstar, vl, vg = result
    # 전체 등온선
    ax2.plot(vr, P_vdw(vr, Tr_demo), 'b-', lw=2, label=f'$T_r = {Tr_demo}$ 반데르발스')

    # 수평선 P*
    vr_coex = np.linspace(vl, vg, 500)
    ax2.hlines(Pstar, vl, vg, colors='r', lw=2.5, label=f'$P^* = {Pstar:.4f}$ (맥스웰)')
    ax2.plot([vl, vg], [Pstar, Pstar], 'ro', ms=8)

    # 면적 음영: A1 (등온선이 P* 위) 와 A2 (등온선이 P* 아래)
    # 극대·극소 위치 재계산
    def dPdv(vr_val):
        return -8 * Tr_demo / (3 * vr_val - 1)**2 + 6 / vr_val**3

    vr_arr2 = np.linspace(0.40, 8.0, 2000)
    sc = np.where(np.diff(np.sign(dPdv(vr_arr2))))[0]
    v_lmax = brentq(dPdv, vr_arr2[sc[0]], vr_arr2[sc[0]+1])
    v_lmin = brentq(dPdv, vr_arr2[sc[1]], vr_arr2[sc[1]+1])

    # A1: vl ~ v_lmax 구간에서 P_vdw > P*
    vr_A1 = np.linspace(vl, v_lmax, 300)
    Pr_A1 = P_vdw(vr_A1, Tr_demo)
    ax2.fill_between(vr_A1, Pstar, Pr_A1, where=(Pr_A1 > Pstar),
                     alpha=0.25, color='green', label='면적 $A_1$')

    # A2: v_lmax ~ v_lmin 구간에서 P_vdw < P*
    vr_A2 = np.linspace(v_lmax, v_lmin, 300)
    Pr_A2 = P_vdw(vr_A2, Tr_demo)
    ax2.fill_between(vr_A2, Pstar, Pr_A2, where=(Pr_A2 < Pstar),
                     alpha=0.25, color='orange', label='면적 $A_2$')

    # A3: v_lmin ~ vg 구간에서 P_vdw > P*
    vr_A3 = np.linspace(v_lmin, vg, 300)
    Pr_A3 = P_vdw(vr_A3, Tr_demo)
    ax2.fill_between(vr_A3, Pstar, Pr_A3, where=(Pr_A3 > Pstar),
                     alpha=0.25, color='green')

    # 면적 수치 계산
    A1, _ = quad(lambda v: max(P_vdw(v, Tr_demo) - Pstar, 0), vl, v_lmax)
    A2, _ = quad(lambda v: max(Pstar - P_vdw(v, Tr_demo), 0), v_lmax, v_lmin)
    A3, _ = quad(lambda v: max(P_vdw(v, Tr_demo) - Pstar, 0), v_lmin, vg)

    ax2.annotate(f'$A_1$ = {A1:.5f}', xy=(0.5*(vl+v_lmax), Pstar+0.04),
                 fontsize=10, color='darkgreen', ha='center')
    ax2.annotate(f'$A_2$ = {A2:.5f}', xy=(0.5*(v_lmax+v_lmin), Pstar-0.07),
                 fontsize=10, color='darkorange', ha='center')
    ax2.annotate(f'$A_3$ = {A3:.5f}', xy=(0.5*(v_lmin+vg), Pstar+0.04),
                 fontsize=10, color='darkgreen', ha='center')
    ax2.annotate(f'$A_1+A_3 \\approx A_2$?\n→ 맥스웰 조건 성립',
                 xy=(3.5, 0.55), fontsize=9, color='navy',
                 bbox=dict(boxstyle='round', fc='lightyellow', ec='navy', alpha=0.8))

print(f"\n맥스웰 작도 결과 (Tr={Tr_demo})")
print(f"  상공존 압력 P* = {Pstar:.6f} Pc")
print(f"  액체 몰부피   vl = {vl:.6f} vc")
print(f"  기체 몰부피   vg = {vg:.6f} vc")
print(f"  면적 A1 = {A1:.6f},  A2 = {A2:.6f},  A3 = {A3:.6f}")
print(f"  A1+A3 = {A1+A3:.6f}  (A2와 비교: 오차 {abs(A1+A3-A2):.2e})")

ax2.set_xlim(0.4, 5.5)
ax2.set_ylim(0.3, 1.5)
ax2.set_xlabel('$v_r = v/v_c$', fontsize=13)
ax2.set_ylabel('$P_r = P/P_c$', fontsize=13)
ax2.set_title(f'맥스웰 등면적 작도 ($T_r = {Tr_demo}$)', fontsize=13)
ax2.legend(fontsize=9, loc='upper right')
ax2.grid(alpha=0.3)

plt.tight_layout()
plt.savefig('van_der_waals_maxwell.png', dpi=150, bbox_inches='tight')
plt.show()
print("\n그림 저장 완료: van_der_waals_maxwell.png")
```

**해석**: 왼쪽 그림에서 $T_r = 1.00$의 등온선은 임계점 $(v_r, P_r) = (1, 1)$에서 변곡점을 가지며 $\partial P / \partial v = \partial^2 P / \partial v^2 = 0$을 만족한다. $T_r < 1$의 등온선들은 S자 형태를 보이며, $T_r > 1$에서는 단조 감소 곡선으로 돌아간다. 오른쪽 그림에서 $T_r = 0.85$ 등온선에 대한 맥스웰 작도가 나타난다. 녹색 면적($A_1 + A_3$)과 주황색 면적($A_2$)이 수치적으로 거의 정확히 같음을 코드가 확인해 준다. 이 수평선 $P^*$이 실제 실험에서 관측되는 상전이 압력이다.

---

## 🔬 경계

반데르발스 방정식이 틀리는 조건들:

**1. 임계점 근방의 보편 지수**: 반데르발스 방정식은 mean-field 이론이다. 임계점에서 비열 $C_V \propto |T - T_c|^{-\alpha}$, 질서 매개변수 $\rho_l - \rho_g \propto (T_c - T)^\beta$ 등의 임계 지수를 예측하지만, 반데르발스가 주는 값($\alpha = 0$, $\beta = 1/2$)은 실험값($\beta \approx 0.326$)과 다르다. 이는 임계점 근방에서 상관 길이가 발산하여 mean-field 가정이 붕괴하기 때문이다.

**2. 고압 영역**: $v \to b$에 가까워지면 반데르발스 방정식은 압력이 무한히 커지는 경성(hard-core) 반발을 과장한다. 실제 분자는 부드러운 척력 퍼텐셜을 가진다.

**3. 수소 결합과 비등방성 인력**: 물처럼 방향성 인력을 가진 분자는 단순한 $a/v^2$ 항으로 기술할 수 없다. 물의 보편비는 $P_c v_c / (RT_c) \approx 0.23$으로 $3/8$과 크게 다르다.

**4. 정량적 상평형 계산**: 화학공학에서는 Peng-Robinson 방정식이나 NIST WebBook 데이터를 사용한다. 반데르발스 방정식은 정성적 이해의 도구다.

---

## 🧬 횡단 원리

반데르발스 방정식의 구조는 다른 분야에서도 반복된다:

**Landau 이론와 연결**: 임계점 근방에서 자유에너지를 질서 매개변수의 거듭제곱으로 전개하는 Landau 이론은 반데르발스 방정식과 수학적으로 동형이다. 두 이론 모두 mean-field이며, 동일한 임계 지수를 낸다.

**자기 상전이와의 유사성**: 강자성체의 Weiss mean-field 이론에서 자화 $M$이 자기장 $H$와 온도 $T$에 의존하는 방정식은 반데르발스 방정식과 동일한 S자 구조를 가진다. 기체-액체 임계점과 자기 임계점은 같은 보편성 분류(universality class)에 속하지 않지만, mean-field 수준에서는 수학적으로 동일하다.

**르장드르 구조**: 맥스웰 작도의 조건 $G_l = G_g$는 깁스 자유에너지의 르장드르 쌍대성에서 직접 나온다. 이 구조는 열역학 전반에서 반복된다.

---

## 🪜 창발

반데르발스 방정식은 미시 → 거시 창발의 전형적 사례다:

**분자 수준**: 개별 분자들은 레너드-존스 퍼텐셜 $U(r) = 4\epsilon[(\sigma/r)^{12} - (\sigma/r)^6]$ 로 상호작용한다. 인력의 우물 깊이 $\epsilon$과 분자 크기 $\sigma$가 각각 $a$와 $b$에 대응한다.

**통계역학적 도출**: 비리얼 전개(virial expansion) $P = \rho RT [1 + B_2(T)\rho + B_3(T)\rho^2 + \cdots]$에서 두 번째 비리얼 계수 $B_2(T) = b - a/(RT)$가 반데르발스 수정에 정확히 대응한다. 반데르발스 방정식은 비리얼 전개를 특정 방식으로 재합산(resummation)한 것이다.

**거시 수준**: 분자 간 상호작용의 결과로 상전이라는 집단 현상이 나타난다. 하나의 분자가 "액체가 될 결정"을 하는 것이 아니라, 수많은 분자의 집단 행동에서 상의 경계가 창발한다.

---

## 📐 예측·반증

반데르발스 방정식의 예측과 그 검증 가능성:

**예측 1**: 환산 변수로 표현한 등온선은 물질에 무관한 보편 형태를 가진다. → 다양한 기체($\mathrm{Ar}$, $\mathrm{N_2}$, $\mathrm{CO_2}$, $\mathrm{CH_4}$)의 $P_r$-$v_r$ 등온선이 동일 곡선에 겹치는지 실험으로 확인 가능. 정성적으로는 성립하지만 정량적으로는 편차가 있다.

**예측 2**: 상공존 곡선의 형태. 클라우시우스-클라페롱 방정식과 맥스웰 작도를 결합하면 포화 증기압 $P^*(T)$가 예측된다. 실험값과 비교하면 저온에서 큰 오차가 생긴다.

**반증 조건**: $P_c v_c / (RT_c)$의 측정값이 물질마다 크게 달라서 $3/8$에 수렴하지 않는다면, 대응 상태의 법칙 자체가 틀린 것이다. 실제로 이 값은 단순 구형 분자에서 0.27~0.30 범위이며 물질마다 다르다. 이는 반데르발스 방정식의 한계를 보여 주지만, 보편성이 **완전히** 성립하지 않음을 보이는 것이지 열역학의 반증은 아니다.

---

## 🤔 다음 질문

반데르발스 방정식이 답한 것보다 더 많은 질문을 열어 놓는다:

- 맥스웰 작도가 예측하는 상공존 압력 $P^*(T)$과 잠열 $L$의 관계는 무엇인가? → 다음 장: 잠열과 클라우시우스-클라페롱 방정식
- 임계점에서 보편 지수가 mean-field 예측과 왜 다른가? → 렌정규화군(renormalization group) 이론
- 세 번째 상(고체)은 반데르발스 방정식으로 어떻게 기술하는가? → 삼중점과 고체-액체-기체 상평형

---

🧩 **Principle** — 반데르발스 방정식 $(P + a/v^2)(v-b) = RT$는 분자 간 인력($a/v^2$)과 유한 크기($b$) 두 가지 수정으로 기체-액체 상전이를 포착한다. 임계점은 $\partial P/\partial v = \partial^2 P / \partial v^2 = 0$으로 정의되며, 보편비 $P_c v_c / (RT_c) = 3/8$이 물질 상수에 무관하게 도출된다.

🔬 **Boundary** — Mean-field 근사이므로 임계점 근방의 보편 지수를 잘못 예측한다. 수소 결합, 비등방성 분자, 고압 영역에서 정량적 오차가 크다. 화학공학 실제 계산에는 Peng-Robinson 등 개선된 상태방정식을 사용한다.

🪜 **Emergence** — 분자 간 인력이라는 이체 상호작용에서 기체-액체 상전이라는 집단 현상이 창발한다. 맥스웰 작도의 등면적 조건은 깁스 자유에너지 최소화 원리의 기하학적 표현이다.

---

## 🤔 연습문제

### 문제 1 (기초) — 이산화탄소의 임계 상수

이산화탄소($\mathrm{CO_2}$)의 반데르발스 상수는 $a = 0.3658\ \mathrm{Pa \cdot m^6/mol^2}$, $b = 4.286 \times 10^{-5}\ \mathrm{m^3/mol}$이다.

**(a)** $P_c$, $v_c$, $T_c$를 계산하라.

**(b)** 보편비 $P_c v_c / (RT_c)$를 계산하고 $3/8$과 비교하라.

**(c)** 실제 $\mathrm{CO_2}$의 임계 상수는 $T_c = 304.2\ \mathrm{K}$, $P_c = 73.8\ \mathrm{bar}$이다. 반데르발스 예측과의 오차율을 계산하고, 오차의 물리적 원인을 논하라.

<details><summary>해설</summary>

$R = 8.314\ \mathrm{J/(mol \cdot K)}$.

**(a)**

$$v_c = 3b = 3 \times 4.286 \times 10^{-5} = 1.286 \times 10^{-4}\ \mathrm{m^3/mol}$$

$$P_c = \frac{a}{27b^2} = \frac{0.3658}{27 \times (4.286\times10^{-5})^2} = \frac{0.3658}{4.957 \times 10^{-8}} \approx 7.38 \times 10^6\ \mathrm{Pa} = 73.8\ \mathrm{bar}$$

$$T_c = \frac{8a}{27Rb} = \frac{8 \times 0.3658}{27 \times 8.314 \times 4.286\times10^{-5}} = \frac{2.926}{9.617\times10^{-3}} \approx 304.3\ \mathrm{K}$$

**(b)**

$$\frac{P_c v_c}{RT_c} = \frac{7.38\times10^6 \times 1.286\times10^{-4}}{8.314 \times 304.3} = \frac{949.3}{2529} \approx 0.3751 \approx \frac{3}{8}$$

**(c)** 실제 $T_c = 304.2\ \mathrm{K}$와의 오차는 $< 0.1\ \%$로 매우 작다. 이 경우 $\mathrm{CO_2}$에 대해 반데르발스 방정식이 우연히 잘 맞는다. 그러나 실제 $P_c v_c/(RT_c) \approx 0.274$이고 반데르발스 예측 $3/8 = 0.375$와는 약 37\% 오차가 있다. 이는 $\mathrm{CO_2}$ 분자의 사중극자 상호작용과 비등방성 인력이 단순 $a/v^2$ 항으로 포착되지 않기 때문이다. $\square$

</details>

---

### 문제 2 (심화) — 환산 반데르발스 방정식의 S자 곡선 범위

환산 반데르발스 방정식 $(P_r + 3/v_r^2)(3v_r - 1) = 8T_r$에서:

**(a)** 임계 이하($T_r < 1$) 등온선에서 극대와 극소가 존재하는 $v_r$ 범위를 $T_r$의 함수로 구하라. 힌트: $\partial P_r / \partial v_r = 0$ 조건이 두 개의 실수근을 가지는 조건을 찾아라.

**(b)** $T_r \to 0$ 극한에서 극대 압력 $P_{r,\mathrm{max}}$와 극소 압력 $P_{r,\mathrm{min}}$의 점근 거동을 구하라.

**(c)** 스피노달 곡선(spinodal curve, $\partial P_r / \partial v_r = 0$의 궤적)을 $P_r$-$v_r$ 평면에서 매개변수 형태로 표현하라.

<details><summary>해설</summary>

**(a)** $\partial P_r / \partial v_r = 0$:

$$-\frac{8T_r}{(3v_r-1)^2} + \frac{6}{v_r^3} = 0 \implies 8T_r v_r^3 = 6(3v_r - 1)^2$$

이를 전개하면:

$$8T_r v_r^3 - 54 v_r^2 + 36 v_r - 6 = 0$$

이 3차 방정식이 두 개의 양의 실수근을 가지려면(그리고 $v_r > 1/3$) $T_r < 1$이어야 한다. 판별식 분석을 생략하고 수치적으로 확인하면, $T_r = 1$에서 이중근 $v_r = 1$, $T_r < 1$에서 두 개의 서로 다른 실수근이 존재한다.

**(b)** $T_r \to 0$ 극한: 극대 위치 $v_{r,\mathrm{max}} \to 1/3^+$, 극소 위치 $v_{r,\mathrm{min}} \to \infty$. 극대 압력 $P_{r,\mathrm{max}} \to \infty$, 극소 압력 $P_{r,\mathrm{min}} \to 0$.

**(c)** $\partial P_r / \partial v_r = 0$을 만족하는 $(v_r, T_r)$ 쌍에서:

$$T_r = \frac{6(3v_r-1)^2}{8v_r^3} = \frac{3(3v_r-1)^2}{4v_r^3}$$

이를 반데르발스 방정식에 대입하면 스피노달 압력:

$$P_{r,\mathrm{spin}} = \frac{8T_r}{3v_r - 1} - \frac{3}{v_r^2} = \frac{6(3v_r-1)}{v_r^3} - \frac{3}{v_r^2} = \frac{3(6v_r-2-v_r)}{v_r^3} = \frac{3(5v_r - 2)}{v_r^3}$$

따라서 스피노달 곡선의 매개변수 표현($v_r$을 매개변수로):

$$T_r = \frac{3(3v_r-1)^2}{4v_r^3}, \qquad P_r = \frac{3(5v_r-2)}{v_r^3}, \qquad v_r \in \left(\frac{1}{3}, \infty\right) \setminus \{1\}$$

$v_r = 1$ (임계점)에서 $T_r = 1$, $P_r = 1$로 수렴한다. $\square$

</details>

---

### 문제 3 (논문 비평) — 보편비의 실험값과 mean-field 한계

아래 표는 여러 기체의 실측 임계 상수로부터 계산한 압축 인수 $Z_c = P_c v_c / (RT_c)$이다.

| 물질 | $T_c\ (\mathrm{K})$ | $P_c\ (\mathrm{bar})$ | $v_c\ (\mathrm{cm^3/mol})$ | $Z_c$ |
|------|-------------------|--------------------|--------------------------|-------|
| $\mathrm{Ar}$ | 150.8 | 48.7 | 74.9 | 0.291 |
| $\mathrm{N_2}$ | 126.2 | 34.0 | 89.5 | 0.290 |
| $\mathrm{CH_4}$ | 190.6 | 46.1 | 98.6 | 0.286 |
| $\mathrm{H_2O}$ | 647.1 | 220.6 | 55.9 | 0.229 |
| $\mathrm{CO_2}$ | 304.2 | 73.8 | 94.0 | 0.274 |

**(a)** 모든 $Z_c$가 반데르발스 예측 $3/8 = 0.375$보다 작다. 이것은 반데르발스 방정식이 과연 어떤 물리적 효과를 **과소평가**하고 있다는 증거인가, 아니면 **과대평가**하고 있다는 증거인가? 논리적으로 설명하라.

**(b)** $\mathrm{H_2O}$의 $Z_c = 0.229$가 비활성 기체($\mathrm{Ar}$: 0.291)보다 훨씬 작다. 이 차이의 분자론적 원인을 반데르발스 방정식의 한계와 연결하여 설명하라.

**(c)** 반데르발스 방정식을 수정하여 $Z_c$를 조절하는 방법으로 Peng-Robinson 방정식 $P = RT/(v-b) - a(T) / [v(v+b) + b(v-b)]$이 있다. 이 방정식의 $Z_c \approx 0.307$임을 정성적으로 설명하고, 인력 항의 분모 $v(v+b)+b(v-b)$가 갖는 물리적 의미를 논하라.

<details><summary>해설</summary>

**(a)** $Z_c = P_c v_c / (RT_c)$에서 $Z_c < 3/8$이라는 것은, 실제 기체의 임계 몰부피 $v_c$가 반데르발스 예측보다 **작다**는 것을 의미한다. 반데르발스 방정식은 $v_c = 3b$를 예측하는데, 실제 임계 부피는 이보다 작다. 이는 반데르발스 방정식이 분자 간 인력을 **과소평가**하여 분자들이 실제보다 더 넓게 퍼져 있다고 예측하기 때문이다. 다시 말해, $a/v^2$ 형태의 인력 항이 임계점 근방에서 실제 인력의 강도와 공간적 비균질성을 충분히 반영하지 못한다.

**(b)** 물($\mathrm{H_2O}$)의 수소 결합은 방향성이 강한 단거리 인력이다. 반데르발스 방정식의 $a/v^2$ 항은 등방성 장거리 인력만을 기술하므로, 수소 결합을 전혀 포착하지 못한다. 수소 결합으로 인해 물 분자들은 임계점에서도 강하게 뭉치려 하므로 $v_c$가 비활성 기체에 비해 상대적으로 훨씬 작아지고, 결과적으로 $Z_c$가 크게 감소한다. 비활성 기체($\mathrm{Ar}$, $\mathrm{N_2}$)는 등방성 반데르발스 인력만 가지므로 $Z_c$가 $3/8$에 그나마 가깝다.

**(c)** Peng-Robinson 방정식의 인력 항 분모 $v(v+b)+b(v-b) = v^2 + 2bv - b^2$는 분자들이 단순히 점으로 척력을 주고받는 것이 아니라, 유한 크기의 분자들이 인접할 때 기하학적 구조에 따라 인력의 유효 범위가 달라짐을 반영한다. 이 항은 $b \to 0$에서 $v^2$으로 환원되어 반데르발스의 $a/v^2$로 돌아가지만, 유한 $b$에서는 임계점 근방에서 반데르발스보다 더 강한 인력을 예측한다. 그 결과 임계 부피가 더 작게 예측되고 $Z_c$가 0.307로 감소한다. 정확한 $Z_c$를 0.274~0.291 수준으로 맞추려면 추가적인 온도 의존 항 $a(T) = a_0[1 + \kappa(1 - \sqrt{T_r})]^2$이 필요하다. $\square$

</details>

---

<div align="center">

[◀ 이전: 상도표](./02-phase-diagrams.md) · [📚 README](../README.md) · [다음: 잠열과 1차 전이 ▶](./04-latent-heat.md)

</div>
