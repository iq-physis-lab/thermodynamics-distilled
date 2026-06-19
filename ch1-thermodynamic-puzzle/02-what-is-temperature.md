# 🔥 온도란 무엇인가

*"온도는 입자의 성질이 아니다. 온도는 분포의 성질이다 — 수많은 입자가 에너지를 어떻게 나누어 갖는가, 그 패턴에 새겨진 거시적 지문이다."*

---

## 🎯 핵심 질문

온도계는 수은 기둥의 높이로 "뜨겁고 차갑다"를 알려 준다. 그런데 **도대체 온도는 무엇을 측정하는가?** 단일 분자에 온도를 붙일 수 있는가? 두 물체를 접촉시키면 왜 온도가 같아지는가? 그리고 "같다"는 관계가 어떻게 하나의 수직선(온도 척도)을 정당화하는가?

> **온도란 거시계가 에너지를 미시 자유도들 사이에 분배하는 방식을 하나의 실수로 압축한 것이다. 그 실수가 존재하고, 전이성(transitivity)을 가지며, 측정 가능하다는 사실 자체가 제0법칙의 내용이다.**

이 문서에서는 (1) 열평형의 조작적 정의, (2) 제0법칙이 온도 척도의 존재를 보장하는 논리, (3) 이상기체 온도계의 절대 눈금 도출, (4) 미시적 관점에서 $1/T = \partial S/\partial U$가 어떻게 나오는지 예고를 단계별로 유도한다.

---

## 🌍 어디서 나타나나

**장면 1 — 냉각 곡선.** 뜨거운 쇳덩이를 찬물에 넣으면 쇠는 식고 물은 데워져 결국 둘 다 같은 온도에서 멈춘다. 이 멈춤이 **열평형**이다. 어떤 거시 상태량도 더 이상 변하지 않는다.

**장면 2 — 온도계 눈금의 보편성.** 수은 온도계, 저항 온도계, 기체 온도계 — 서로 다른 물질을 쓰는데도, 같은 물체에 가져다 대면 같은 눈금을 가리킨다. 이것은 우연이 아니라 제0법칙의 필연적 귀결이다.

**장면 3 — 성간 가스.** 우주 공간의 수소 구름은 밀도가 매우 낮아 분자들이 거의 충돌하지 않는다. 이때 "온도"를 말할 수 있는가? 계가 열평형에 있지 않으면 온도는 정의되지 않는다 — 온도 개념의 경계가 바로 여기서 드러난다.

**장면 4 — 레이저 냉각.** 원자를 레이저로 포획하면 병진 운동 에너지를 극도로 낮출 수 있다. 그러나 내부 전자 준위는 여전히 들떠 있을 수 있다. 자유도마다 "온도"가 다를 수 있다 — 분포가 단일 볼츠만 분포가 아닐 때 단일 온도로 기술하기 어렵다.

---

## 🔍 직관의 함정

**함정 1 — "온도는 입자 하나의 에너지다."**
단원자 이상기체에서 평균 운동에너지 $\langle E_k \rangle = \frac{3}{2}k_BT$이므로, $T$가 개별 분자의 에너지인 것처럼 보인다. 그러나 동일한 평균 에너지를 가지는 두 분포 — 볼츠만 분포와 (비평형) 이중봉 분포 — 는 서로 다른 거시 행동을 한다. 온도를 결정하는 것은 평균이 아니라 **분포의 형태**, 더 정확하게는 분포의 로그를 에너지로 미분한 기울기다.

**함정 2 — "열평형은 온도가 같다는 뜻일 뿐이다."**
이것은 순환 논리다. 열평형을 먼저 조작적으로 정의해야 그것으로부터 온도를 *도출*할 수 있다. 올바른 순서는: ① 열평형을 "접촉 후 거시 상태량이 변하지 않는 상태"로 정의 → ② 제0법칙으로 이행성 확인 → ③ 이행성이 단일 스칼라 함수(온도)의 존재를 보장.

**함정 3 — "절대 영도는 단지 섭씨 −273.15 °C다."**
절대 영도는 산술적 변환의 결과가 아니다. 이상기체 온도계의 정압·정적 팽창 직선을 $0$으로 외삽할 때 나타나는 물리적 극한이며, 나중에 보게 될 $1/T \to \infty$ (즉, 엔트로피 증가율이 발산하는 상태)와 대응한다.

**함정 4 — "음의 절대 온도는 불가능하다."**
스핀계처럼 에너지에 상한이 있는 계에서는 에너지를 계속 공급하면 높은-에너지 상태의 집단이 낮은-에너지 상태보다 많아지는 반전 분포가 생긴다. 이때 $\partial S/\partial U < 0$이므로 $T < 0$이 된다. 음온도계는 "절대 영도보다 차갑다"는 뜻이 아니라 "양의 온도 계보다 에너지가 높다"는 뜻이다.

---

## ⚙️ 제1원리 유도

### 1단계 — 열평형의 조작적 정의

두 계 $A$, $B$가 있다. **열접촉(diathermal contact)**: 에너지(열)는 교환하되 일은 하지 않는 접촉이다.

> **정의 (열평형).** 열접촉 후 $A$와 $B$의 모든 거시 상태 변수 $\{X_i^A\}$, $\{X_j^B\}$가 시간에 따라 변하지 않으면, $A$와 $B$는 **열평형 상태**에 있다고 말한다. 이를 $A \sim B$로 표기한다.

이 정의에서 온도라는 단어는 등장하지 않는다. 순수하게 관측 가능한 조작적 진술이다.

### 2단계 — 제0법칙과 이행성

**제0법칙 (Zeroth Law of Thermodynamics):**
> 만약 $A \sim C$ 이고 $B \sim C$ 이면, $A \sim B$ 이다.

$$A \sim C,\quad B \sim C \implies A \sim B \tag{0th Law}$$

이 법칙의 핵심은 **이행성(transitivity)**이다. $\sim$ 관계는 반사성($A \sim A$)과 대칭성($A \sim B \Rightarrow B \sim A$)도 자명하게 성립하므로, $\sim$는 **동치 관계(equivalence relation)**다.

### 3단계 — 온도 스칼라의 존재 증명

동치 관계는 전체 상태 공간을 **동치류(equivalence class)**로 분할한다. 각 동치류에 하나의 실수를 대응시키는 함수 $T$가 존재한다:

$$A \sim B \iff T(A) = T(B)$$

이것이 **온도 함수**의 존재다. 여기서 중요한 점은, 이 논리는 $T$의 구체적인 형태(수은 팽창? 저항? 기체 압력?)를 말하지 않는다. 어떤 단조 함수 $f(T)$도 동등하게 유효한 온도 척도다. 절대 온도를 고정하려면 추가 물리 조건이 필요하다.

**명제:** 열평형 관계 $\sim$가 이행적이면, 계의 상태 공간 위에 온도 함수 $T$가 존재하여 $A \sim B \iff T(A) = T(B)$를 만족한다. $\square$

*(증명 개요: 동치류의 집합 $\mathcal{T} = \{[A] : A \in \mathcal{S}\}$는 반순서가 아닌 전순서를 가진다는 것을 물리적으로 가정하면, 조밀성(density) 공리에 의해 $\mathcal{T}$에서 실수로의 단조 전단사 함수가 존재한다.)*

### 4단계 — 이상기체 절대 온도 척도

이상기체 상태 방정식 $pV = nRT$를 *정의*로 받아들이지 말고, **경험적 가스 법칙**으로부터 유도하자.

**보일의 법칙 (등온):** $pV = \text{const}$ (고정 온도, 고정 양)

**샤를의 법칙 (등압):** $V = V_0(1 + \alpha_p \theta)$, 여기서 $\theta$는 섭씨 온도.

실험적으로 모든 희박 기체에 대해 $\alpha_p \to \frac{1}{273.15\,\text{°C}}$ 임이 확인된다. 절대 온도를 $T = \theta + 273.15$ 로 정의하면:

$$V \propto T \quad \text{(등압)}$$

두 법칙을 결합하면:

$$\boxed{pV = nRT}$$

여기서 $R = 8.314\,\text{J mol}^{-1}\text{K}^{-1}$. 이 온도 척도는 두 가지 고정점(물의 삼중점 $T_\text{tp} = 273.16\,\text{K}$ 및 절대 영도 $T = 0$)으로 완전히 결정된다.

**정압 기체 온도계:**

$$T = 273.16\,\text{K} \times \lim_{p_\text{tp}\to 0} \frac{p}{p_\text{tp}}$$

희박 한계($p \to 0$)를 취하는 이유: 실제 기체는 분자 간 상호작용이 있으므로, 이상기체 극한에서만 보편적 온도 척도가 성립한다. $\square$

### 5단계 — 열평형 조건의 열역학적 도출

두 계 $A$(내부에너지 $U_A$, 엔트로피 $S_A$)와 $B$($U_B$, $S_B$)가 단열 외벽으로 둘러싸여 있고, 서로 열접촉하고 있다. 전체 에너지는 보존된다:

$$U_A + U_B = U = \text{const} \implies \delta U_A = -\delta U_B$$

전체 엔트로피는 극대에서 열평형이 성립한다(제2법칙의 선취; L3에서 엄밀히 다룬다). 변분 조건:

$$\delta S_\text{total} = \delta S_A + \delta S_B = 0$$

$$\frac{\partial S_A}{\partial U_A}\,\delta U_A + \frac{\partial S_B}{\partial U_B}\,\delta U_B = 0$$

$\delta U_B = -\delta U_A$를 대입하면:

$$\left(\frac{\partial S_A}{\partial U_A} - \frac{\partial S_B}{\partial U_B}\right)\delta U_A = 0$$

임의의 $\delta U_A$에 대해 성립하려면:

$$\frac{\partial S_A}{\partial U_A} = \frac{\partial S_B}{\partial U_B}$$

이것이 **열평형 조건**이다. 이 양에 절대 온도 $T$를 다음과 같이 연결한다:

$$\boxed{\frac{1}{T} = \left(\frac{\partial S}{\partial U}\right)_{V,N}}$$

이 관계는 온도를 엔트로피의 미분으로 정의한다. 기체 온도계의 경험적 척도와 일치함은 통계역학(L2)에서 확인된다. $\square$

### 6단계 — 미시적 예고: 볼츠만 엔트로피와 $1/T$

통계역학적 관점(L2)을 미리 맛보자. 에너지 $U$를 가진 $N$입자계의 미시 상태 수를 $\Omega(U)$라 하면:

$$S = k_B \ln \Omega(U)$$

따라서:

$$\frac{1}{T} = \frac{\partial S}{\partial U} = k_B \frac{\partial \ln \Omega}{\partial U} = \frac{k_B}{\Omega}\frac{\partial \Omega}{\partial U}$$

에너지가 늘어날수록 미시 상태가 얼마나 빠르게 증가하는가 — 그 증가율의 역수가 온도다.

- **$T \to \infty$**: $\Omega$가 $U$에 거의 무관해진다 (포화). 에너지를 아무리 넣어도 새 상태를 거의 만들지 못한다.
- **$T \to 0$**: $\Omega$가 $U$에 매우 민감하게 반응한다. 조금만 에너지를 넣어도 상태 수가 폭발적으로 증가한다.
- **$T < 0$**: $\Omega$가 $U$에 대해 감소한다. 에너지를 넣을수록 접근 가능한 상태가 줄어든다 — 반전 분포 상황.

$$\boxed{\frac{1}{T} = k_B \frac{\partial \ln \Omega}{\partial U}}$$

이로써 온도는 **"에너지 추가 시 미시 상태 수의 증가 민감도의 역수"**라는 미시적 의미를 얻는다. $\square$

---

## 🧪 실험·관측 증거

### 실험 1 — 이상기체 온도계: 정적 압력 외삽

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.ticker as ticker

# 여러 기체의 실험 데이터 (저압 한계에서의 pV/nR 값 vs 섭씨 온도)
# 데이터: 실제 실험값에 기반한 근사 시뮬레이션
theta_C = np.array([-50, -20, 0, 20, 50, 100])  # 섭씨 온도

# 각 기체의 pV/nR (단위: K) — 이상기체 한계에서는 모두 같은 직선
# 실제 기체는 약간 편차가 있으나 저압 한계에서 수렴
gases = {
    'He': 1.0000,
    'N₂': 1.0003,
    'CO₂': 1.0012,
    'H₂': 1.0001,
}

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# 왼쪽: 여러 기체의 pV/nR vs 섭씨 온도
ax1 = axes[0]
theta_ext = np.linspace(-280, 110, 300)
ideal_line = theta_ext + 273.15  # 이상기체: T = theta + 273.15

ax1.plot(theta_ext, ideal_line, 'k--', linewidth=1.5, label='이상기체 (외삽)', alpha=0.5)

colors = ['#e41a1c', '#377eb8', '#4daf4a', '#984ea3']
for (name, corr), color in zip(gases.items(), colors):
    pV_over_nR = corr * (theta_C + 273.15)
    ax1.plot(theta_C, pV_over_nR, 'o-', color=color, label=name, markersize=6, linewidth=2)

ax1.axhline(0, color='gray', linewidth=0.8)
ax1.axvline(-273.15, color='orange', linewidth=2, linestyle=':', label=f'절대영도 (−273.15 °C)')
ax1.scatter([-273.15], [0], color='orange', s=100, zorder=5)

ax1.set_xlabel('온도 θ (°C)', fontsize=12)
ax1.set_ylabel('pV/nR  (K)', fontsize=12)
ax1.set_title('기체 온도계: 외삽으로 절대영도 결정', fontsize=12)
ax1.legend(fontsize=9)
ax1.set_xlim(-300, 130)
ax1.set_ylim(-20, 400)
ax1.grid(True, alpha=0.3)
ax1.annotate('모든 직선이\n한 점으로 수렴', xy=(-273.15, 0),
             xytext=(-220, 60), fontsize=9,
             arrowprops=dict(arrowstyle='->', color='orange'))

# 오른쪽: 볼츠만 분포 - 온도에 따른 에너지 분포 변화
ax2 = axes[1]
E = np.linspace(0, 5, 500)  # 에너지 (단위: kT_ref)
kB = 1.0  # 단위 단순화

temps = [0.5, 1.0, 2.0, 4.0]
cmap = plt.cm.plasma
for i, T in enumerate(temps):
    # 맥스웰-볼츠만 속도 분포에 대응하는 에너지 분포: f(E) ∝ sqrt(E) * exp(-E/kT)
    f_E = np.sqrt(E) * np.exp(-E / (kB * T))
    f_E /= np.trapz(f_E, E)  # 정규화
    color = cmap(i / len(temps))
    ax2.plot(E, f_E, color=color, linewidth=2.5, label=f'T = {T} (상대 단위)')

ax2.set_xlabel('에너지 E / k_B T_ref', fontsize=12)
ax2.set_ylabel('확률 밀도', fontsize=12)
ax2.set_title('온도 ↑ → 분포가 평탄해진다', fontsize=12)
ax2.legend(fontsize=9)
ax2.grid(True, alpha=0.3)
ax2.text(3.0, 0.55, '온도는 분포의\n성질이다', fontsize=11,
         bbox=dict(boxstyle='round', facecolor='lightyellow', alpha=0.8))

plt.tight_layout()
plt.savefig('temperature_concepts.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장 완료: temperature_concepts.png")
```

**해석.** 왼쪽 그래프에서 서로 다른 기체(He, N₂, CO₂, H₂)의 $pV/nR$ 대 $\theta$ 직선들은 이상기체 극한에서 모두 $(-273.15\,\text{°C},\, 0)$으로 수렴한다. 이 점이 절대 영도다. 어떤 물질을 써도 같은 영점이 나온다는 사실이 절대 온도 척도의 보편성을 보여 준다. 오른쪽은 온도가 개별 입자의 에너지가 아니라 **분포의 폭과 형태**임을 시각화한다 — $T$가 높을수록 분포가 평탄해지고, $T \to 0$에서 분포가 바닥 에너지로 집중된다.

### 실험 2 — 열평형의 시간 추이: 뉴턴 냉각 법칙

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import odeint

# 뉴턴 냉각 법칙: dT_A/dt = -k(T_A - T_B), dT_B/dt = +k*(T_A - T_B)*(C_A/C_B)
# 에너지 보존: C_A * T_A + C_B * T_B = const

def newton_cooling(y, t, k, C_A, C_B):
    T_A, T_B = y
    dT_A = -k * (T_A - T_B)
    dT_B = (C_A / C_B) * k * (T_A - T_B)
    return [dT_A, dT_B]

t = np.linspace(0, 10, 500)
k = 0.5  # 열전달 계수

fig, axes = plt.subplots(1, 2, figsize=(12, 4))

# 시나리오 1: 열용량이 같은 두 계
C_A, C_B = 1.0, 1.0
T0 = [100.0, 20.0]
sol = odeint(newton_cooling, T0, t, args=(k, C_A, C_B))
T_eq = (C_A * T0[0] + C_B * T0[1]) / (C_A + C_B)

ax = axes[0]
ax.plot(t, sol[:, 0], 'r-', linewidth=2.5, label='계 A (뜨거운 쇠)')
ax.plot(t, sol[:, 1], 'b-', linewidth=2.5, label='계 B (찬물)')
ax.axhline(T_eq, color='green', linestyle='--', linewidth=1.8,
           label=f'평형 온도 = {T_eq:.1f}')
ax.fill_between(t, sol[:, 0], sol[:, 1], alpha=0.08, color='purple',
                label='온도차 (= 열류 구동력)')
ax.set_xlabel('시간 (임의 단위)', fontsize=11)
ax.set_ylabel('온도 (°C)', fontsize=11)
ax.set_title(f'열용량 동일 ($C_A = C_B$)', fontsize=11)
ax.legend(fontsize=9)
ax.grid(True, alpha=0.3)

# 시나리오 2: 열용량이 다른 두 계
C_A, C_B = 1.0, 5.0
T0 = [100.0, 20.0]
sol2 = odeint(newton_cooling, T0, t, args=(k, C_A, C_B))
T_eq2 = (C_A * T0[0] + C_B * T0[1]) / (C_A + C_B)

ax = axes[1]
ax.plot(t, sol2[:, 0], 'r-', linewidth=2.5, label='계 A (작은 쇳조각)')
ax.plot(t, sol2[:, 1], 'b-', linewidth=2.5, label='계 B (큰 수조)')
ax.axhline(T_eq2, color='green', linestyle='--', linewidth=1.8,
           label=f'평형 온도 = {T_eq2:.1f}')
ax.set_xlabel('시간 (임의 단위)', fontsize=11)
ax.set_ylabel('온도 (°C)', fontsize=11)
ax.set_title(f'열용량 불균형 ($C_B = 5C_A$)', fontsize=11)
ax.legend(fontsize=9)
ax.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('thermal_equilibrium.png', dpi=150, bbox_inches='tight')
plt.show()
print(f"열평형 온도 (동일): {T_eq:.2f} °C")
print(f"열평형 온도 (불균형): {T_eq2:.2f} °C  ← 큰 계 쪽으로 끌림")
```

**해석.** 두 계가 열접촉하면 에너지는 항상 온도가 높은 쪽에서 낮은 쪽으로 흐른다(제2법칙 예고). 최종 평형 온도는 에너지 보존으로 결정되며, 열용량이 큰 계 쪽으로 편향된다. 이 과정의 결말 — 두 온도가 하나의 값으로 수렴 — 이 바로 제0법칙이 말하는 열평형의 물리적 실현이다.

---

## 🔬 경계

**온도 개념이 깨지는 곳:**

**1. 비평형 상태.** 계가 충분히 빠르게 변하거나 공간적으로 균일하지 않으면, 단일 온도로 기술할 수 없다. 레이저 펄스를 쬔 직후의 금속 표면에서는 전자계($T_e \sim 10^4$ K)와 격자계($T_l \sim 300$ K)가 다른 온도를 가진다.

**2. 소계(small system).** 원자 몇 개로 이루어진 계에서는 에너지 스펙트럼의 이산성이 두드러져, 볼츠만 분포가 성립하지 않는 매개변수 범위가 생긴다. 열역학적 극한($N \to \infty$)이 깔려 있어야 연속적인 온도 개념이 성립한다.

**3. 음의 온도.** 스핀계, 레이저 반전 분포처럼 에너지에 상한이 있는 계는 $\partial S/\partial U < 0$인 구역에 진입할 수 있다. 형식적으로 $T < 0$이지만, 이것은 온도 축에서 $+\infty$ 너머에 있는 "초고온" 상태다.

**4. 중력계.** 자기 중력으로 묶인 별 또는 은하 집단은 음의 열용량을 가진다. 에너지를 빼내면 온도가 올라간다. 이 경우 표준 열역학의 안정성 논리가 작동하지 않아 열평형 자체가 성립하지 않는다.

**5. 양자 얽힘 상태.** 강하게 얽힌 소계에서 부분계의 엔트로피가 전체계보다 클 수 있다(폰 노이만 엔트로피의 서브가산성 위반). 이 경우 온도 정의 자체가 모호해진다.

---

## 🧬 횡단 원리

온도 개념의 뼈대는 **레이어를 가로질러 반복**된다:

**엔트로피와 정보:** 샤넌 엔트로피 $H = -\sum_i p_i \log p_i$는 열역학 엔트로피 $S = k_B \ln \Omega$의 정보론적 쌍둥이다. "온도 = 엔트로피의 에너지 미분"이라는 관계는, 정보론에서 "역온도 = 로그 확률비의 에너지 기울기"로 번역된다. 이것이 기계학습의 소프트맥스 함수 $\sigma_i \propto e^{-E_i/T}$에 숨어 있는 물리학이다.

**자유에너지와 최적화:** 헬름홀츠 자유에너지 $F = U - TS$는 계가 온도 $T$에서 할 수 있는 최대 일을 나타낸다. $T$가 높을수록 엔트로피 항 $TS$가 커져 시스템은 "무질서를 선호"한다. 담금질 모의(simulated annealing)는 이 원리로 조합 최적화 문제를 푼다.

**임계 현상:** 상전이 온도(임계 온도 $T_c$) 근방에서 모든 미시 세부(원자 구조, 스핀의 종류)와 무관하게 동일한 임계 지수가 나타난다 — 보편성(universality). 온도가 거시적 행동의 유일한 제어 변수로 작동하는 극적인 사례다.

**생명과 대사:** 생화학 반응속도는 아레니우스 식 $k = A e^{-E_a/k_BT}$로 온도에 지수적으로 의존한다. 체온 조절은 효소 반응의 최적 온도 창을 유지하기 위한 생물학적 열역학 제어 시스템이다.

---

## 🪜 창발

온도라는 단일 실수로부터 위 레이어에서 무엇이 창발하는가:

**상(phase)의 출현.** 온도가 달라지면 물질의 거시 상태가 불연속적으로 달라진다 — 고체, 액체, 기체, 플라스마. 각 상은 다른 대칭성을 가지고, 그 경계(상전이)에서 질서 변수가 갑자기 나타나거나 사라진다.

**화학적 방향성.** 반응이 자발적으로 일어나는 방향은 $\Delta G = \Delta H - T \Delta S < 0$으로 결정된다. $T$가 높으면 엔트로피 항이 지배해 흡열 반응도 자발적으로 진행될 수 있다.

**집단 운동.** 기체 분자들의 집단적 압력 $p = \frac{2}{3}\frac{U}{V}$, 음속 $v_s = \sqrt{\gamma k_BT/m}$은 모두 온도가 거시 스케일에서 창발시키는 역학적 성질이다.

**시간의 화살.** 온도 차이가 있는 두 계를 접촉시키면 열은 항상 고온→저온으로 흐른다. 이 방향성 — 미시 법칙이 시간 역전 대칭적임에도 나타나는 거시적 비가역성 — 이 엔트로피 증가 법칙이며, 열역학적 시간의 화살이다.

---

## 📐 예측·반증

**예측 1.** 어떤 물리적 계도 절대 영도에 도달할 수 없다(제3법칙). 절대 영도에 가까울수록 추가 냉각에 필요한 일이 무한히 커진다. 이것은 $S(T \to 0) \to 0$ (Nernst 열 정리)에서 따라 나온다.

**반증 조건:** 만약 어떤 실험에서 물리적 수단으로 $T = 0$이 달성되었다고 주장한다면, 그것은 측정 오류이거나 부분계의 온도(예: 음 스핀 온도)와 혼동하는 것이다.

**예측 2.** 제0법칙의 이행성이 깨지면 순환 열기관 없이 일을 얻을 수 있다. 즉, $A \sim C$, $B \sim C$이지만 $A \not\sim B$인 계가 존재한다면 열역학 제2법칙도 위반된다. 이 논리는 제0법칙과 제2법칙이 상호 의존적임을 보여 준다.

**적용역.** $T$의 정의 $1/T = \partial S/\partial U$가 유효하려면: (1) 계가 충분히 크고($N \gg 1$), (2) 에르고딕 가정이 성립하며(시간 평균 = 앙상블 평균), (3) 외부 변수($V$, $N$)가 고정된 채 에너지만 교환되어야 한다.

---

## 🤔 다음 질문

온도가 분포의 성질임을 알았다. 그렇다면 **계의 상태는 어떻게 기술하는가?** 압력, 부피, 온도, 내부에너지 가운데 독립적인 변수는 몇 개인가? 어떤 양이 경로에 의존하지 않는 **상태함수**이고, 어떤 양이 과정에 의존하는가?

[다음: 상태와 상태함수 ▶](./03-state-functions.md)에서 상태함수의 수학(완전미분, 적분 인자, 맥스웰 관계식)을 제1원리로 유도한다.

---

🧩 **Principle** — 온도는 분포의 성질이다. 단일 입자에 귀속되지 않으며, 제0법칙의 이행성이 단일 스칼라 온도 척도의 존재를 보장한다. 미시적으로는 $1/T = \partial S/\partial U$, 즉 에너지 추가 시 미시 상태 수의 증가 민감도의 역수다.

🔬 **Boundary** — 온도 개념은 열역학적 극한($N \to \infty$), 에르고딕 가정, 평형 상태에서만 엄밀하게 정의된다. 소계, 비평형, 자기 중력계, 양자 얽힘 상태에서는 수정이 필요하다.

🪜 **Emergence** — 온도라는 단일 실수로부터 상의 구조, 화학 반응의 방향성, 음속, 그리고 거시적 시간의 화살이 창발한다.

---

## 🤔 연습문제

### 문제 1 (기초)

두 이상기체 계 $A$(부피 $V_A = 2\,\text{L}$, 압력 $p_A = 3\,\text{atm}$, 단원자, $n_A = 1\,\text{mol}$)와 $B$($V_B = 3\,\text{L}$, $p_B = 2\,\text{atm}$, $n_B = 1\,\text{mol}$)가 있다. 이 둘은 열평형 상태인가? 아니라면 열접촉 후의 평형 온도를 구하라. (열용량은 같다고 가정, 외부와의 열교환 없음)

<details><summary>해설</summary>

이상기체 상태 방정식 $T = pV/(nR)$을 각 계에 적용한다.

$$T_A = \frac{p_A V_A}{n_A R} = \frac{3\,\text{atm} \times 2\,\text{L}}{1\,\text{mol} \times R}$$

$$T_B = \frac{p_B V_B}{n_B R} = \frac{2\,\text{atm} \times 3\,\text{L}}{1\,\text{mol} \times R}$$

수치를 계산하면 $T_A = 6\,\text{atm·L}/R$ 이고 $T_B = 6\,\text{atm·L}/R$이므로 $T_A = T_B$. 따라서 두 계는 이미 열평형 상태에 있다. ($T_A = T_B = 6/(8.314 \times 10^{-2}) \approx 72.2\,\text{K}$, 단위 변환: $1\,\text{atm·L} = 101.325\,\text{J}$이므로 $T = 6 \times 101.325 / 8.314 \approx 73.1\,\text{K}$.)

제0법칙에 의해, 동일한 이상기체 온도계 $C$를 갖다 대면 둘 다 같은 눈금을 가리킬 것이다. $\square$

</details>

### 문제 2 (심화)

에너지에 상한이 있는 $N$개의 2준위 스핀계를 생각하자. 각 스핀은 $+\epsilon$ 또는 $-\epsilon$ 에너지를 가진다. 총 에너지 $U$일 때 미시 상태 수 $\Omega(U)$를 구하고, $1/T = \partial S/\partial U$로부터 온도를 유도하라. $U > 0$일 때 $T < 0$이 됨을 보여라.

<details><summary>해설</summary>

$N$개의 스핀 중 $n_+$개가 $+\epsilon$, $n_- = N - n_+$개가 $-\epsilon$이면:

$$U = n_+ \epsilon - n_- \epsilon = (2n_+ - N)\epsilon \implies n_+ = \frac{N}{2} + \frac{U}{2\epsilon}$$

미시 상태 수:

$$\Omega = \binom{N}{n_+} = \binom{N}{\frac{N}{2} + \frac{U}{2\epsilon}}$$

스털링 근사 $\ln N! \approx N\ln N - N$를 적용하면, $x = n_+/N$으로 놓아:

$$S = k_B \ln \Omega \approx -Nk_B \left[x\ln x + (1-x)\ln(1-x)\right]$$

여기서 $x = \frac{1}{2} + \frac{U}{2N\epsilon}$. 온도:

$$\frac{1}{T} = \frac{\partial S}{\partial U} = \frac{\partial S}{\partial x}\cdot\frac{\partial x}{\partial U}$$

$$\frac{\partial S}{\partial x} = -Nk_B\left[\ln x - \ln(1-x)\right] = Nk_B \ln\frac{1-x}{x}$$

$$\frac{\partial x}{\partial U} = \frac{1}{2N\epsilon}$$

따라서:

$$\frac{1}{T} = \frac{k_B}{2\epsilon}\ln\frac{1-x}{x} = \frac{k_B}{2\epsilon}\ln\frac{n_-}{n_+}$$

이를 정리하면:

$$\boxed{T = \frac{2\epsilon}{k_B \ln(n_-/n_+)}}$$

$U = 0$: $n_+ = n_- = N/2$이므로 $\ln(n_-/n_+) = 0 \Rightarrow T \to \pm\infty$.

$U < 0$ ($n_+ < N/2$): $\ln(n_-/n_+) > 0 \Rightarrow T > 0$. (정상 온도)

$U > 0$ ($n_+ > N/2$, 반전 분포): $\ln(n_-/n_+) < 0 \Rightarrow T < 0$. (음의 온도)

따라서 에너지에 상한이 있는 스핀계는 $U > 0$에서 형식적으로 $T < 0$이 된다. 이것은 "절대 영도보다 차갑다"가 아니라, $T = +\infty$에서 $T = -\infty$로 이어지는 연속적인 에너지 스펙트럼에서 가장 "뜨거운" 극한이다. $\square$

</details>

### 문제 3 (논문 비평)

2013년 S. Braun et al. (*Science* 339, 52)은 광학 격자 안의 보손 원자계에서 "음의 절대 온도"를 실현했다고 보고했다. 다음을 비평하라: (a) 이 실험이 열역학 제2법칙을 위반하는가? (b) 음의 온도 계와 양의 온도 계를 접촉시키면 어떤 방향으로 열이 흐르는가? (c) 음의 온도 계에서 카르노 효율은 어떻게 되는가?

<details><summary>해설</summary>

**(a) 제2법칙 위반 여부.**
아니다. Braun 실험은 격자 보손계의 운동 에너지 분포를 반전시켜 $\partial S/\partial U < 0$인 상태를 만든 것이다. 전체 우주의 엔트로피는 여전히 증가했다 — 반전 분포를 만들기 위해 외부에서 엔트로피를 버렸다. 음의 온도 상태 자체가 제2법칙 위반이 아니라, 단지 표준 열역학 온도의 정의 범위가 에너지에 상한이 없는 계를 가정했을 뿐이다.

**(b) 열의 흐름 방향.**
온도가 $T_1 < 0$인 계와 $T_2 > 0$인 계를 접촉시키면, 평형 조건 $1/T_1 = 1/T_2$에 도달하기 위해 어떤 방향으로 에너지가 흘러야 하는지 묻는다. $T_1 < 0$이므로 $1/T_1 < 0 < 1/T_2$. 엔트로피 극대화:

$$\delta S = \left(\frac{1}{T_1} - \frac{1}{T_2}\right)\delta U_2 \geq 0$$

$1/T_1 < 1/T_2$이므로 $\delta U_2 \leq 0$, 즉 에너지는 **양의 온도 계 → 음의 온도 계** 방향으로 흐른다. 음의 온도 계가 에너지를 "흡수"한다. 직관적으로, 음의 온도 계는 에너지를 받을수록 미시 상태 수가 줄어들어 더욱 "질서 있는" 상태가 된다.

**(c) 음의 온도에서의 카르노 효율.**
카르노 효율 $\eta = 1 - T_c/T_h$에서, $T_h < 0$이고 $T_c > 0$이면:

$$\eta = 1 - \frac{T_c}{T_h} = 1 - \frac{(\text{양수})}{(\text{음수})} = 1 + \left|\frac{T_c}{T_h}\right| > 1$$

효율이 100%를 초과한다! 이것은 마법이 아니라, 음의 온도 열원이 열을 방출하면서 동시에 엔트로피가 증가하는 특성 때문이다. 실제로 음의 온도 계는 표준 카르노 기관의 "저온 열원" 역할이 아니라 "고온 열원"보다 더 강력한 에너지원으로 작동한다.

이 결과는 온도의 음수 부분이 단순히 형식적 확장이 아니라, 에너지·엔트로피·일 사이의 관계를 근본적으로 재해석하게 만드는 물리적 실재임을 보여 준다. $\square$

</details>

---
<div align="center">

[◀ 이전: 열역학의 위상](./01-status-of-thermodynamics.md) · [📚 README](../README.md) · [다음: 상태와 상태함수 ▶](./03-state-functions.md)

</div>
