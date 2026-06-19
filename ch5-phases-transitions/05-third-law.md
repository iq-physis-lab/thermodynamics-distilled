# 🔥 제3법칙: 절대영도와 엔트로피의 하한

*"온도란 에너지 분포의 폭이다. 그 폭이 0으로 수렴할 때, 무질서도 역시 하나의 값으로 수렴한다."*

---

## 🎯 핵심 질문

열역학 제1법칙은 에너지가 보존된다고 말하고, 제2법칙은 엔트로피가 고립계에서 증가한다고 말한다. 그런데 여기서 자연스럽게 등장하는 질문이 있다: 엔트로피에는 하한이 존재하는가? 그리고 그 하한에 실제로 도달할 수 있는가?

> **핵심 질문: 절대영도($T = 0$)에서 계의 엔트로피는 얼마인가? 그리고 냉각 과정을 통해 실제로 $T = 0$에 도달할 수 있는가?**

답은 놀랍도록 명쾌하다. 1906년 발터 네른스트(Walther Nernst)는 실험적 관찰로부터, 막스 플랑크(Max Planck)는 통계역학적 논거로부터, 그리고 양자역학은 근본적 이유를 제공하는 방식으로 이 질문에 답한다. $T \to 0$에서 엔트로피는 유한한 상수(보통 0)로 수렴하며, $T = 0$은 유한한 수의 단계로는 절대 도달할 수 없다. 이 두 사실이 열역학 제3법칙의 핵심이다. 이 문서에서 우리는 이 결론을 받아들이는 것이 아니라 직접 유도한다.

---

## 🌍 어디서 나타나나

제3법칙은 추상적 원리처럼 보이지만, 실제로 매우 다양한 곳에서 나타난다.

**화학 열역학:** 화학 반응의 절대 엔트로피를 계산할 때, 우리는 $S(T) = \int_0^T \frac{C_P(T')}{T'} dT'$를 사용한다. 이 적분이 수렴하려면 $T \to 0$에서 $C_P \to 0$이어야 한다. 제3법칙이 없으면 절대 엔트로피 자체가 정의되지 않는다.

**저온 물리학:** 희석 냉각기(dilution refrigerator), 단열 소자화(adiabatic demagnetization), 레이저 냉각 등 현대의 모든 극저온 기술은 제3법칙의 장벽, 즉 절대영도에의 접근이 점점 어려워진다는 사실과 싸운다.

**양자 컴퓨팅:** 초전도 큐비트는 절대영도 근방(~15 mK)에서 작동한다. 왜 그렇게 낮은 온도가 필요한지, 그 한계가 어디에 있는지 이해하는 것은 제3법칙에서 시작한다.

**우주론:** 우주 마이크로파 배경(CMB)의 온도는 현재 약 2.7 K이며, 우주 팽창에 따라 계속 낮아진다. 그러나 제3법칙은 우주 전체가 $T = 0$에 도달할 수 없음을 시사한다.

**물질의 상(phase):** 보스-아인슈타인 응축(BEC), 초전도성, 초유체성은 모두 $T \to 0$ 극한에서 양자 바닥 상태가 거시적으로 점유될 때 나타난다. 제3법칙은 이 현상들의 존재를 예고한다.

---

## 🔍 직관의 함정

**함정 1 — "절대영도에서 모든 운동이 멈춘다"**

고전 물리학의 관점에서는 $T = 0$이 모든 열운동이 정지하는 상태처럼 보인다. 그러나 양자역학은 이를 허용하지 않는다. 불확정성 원리 $\Delta x \cdot \Delta p \geq \hbar/2$에 의해, 위치가 확정된 입자는 운동량의 불확정성이 0이 될 수 없다. 따라서 절대영도에서도 입자는 영점 에너지(zero-point energy) $E_0 = \frac{1}{2}\hbar\omega$를 가지고 진동한다. 운동이 멈추는 것이 아니라, 에너지 상태 분포가 단 하나의 상태(바닥 상태)로 수렴하는 것이다.

**함정 2 — "냉각을 계속하면 언젠가 $T = 0$에 도달한다"**

직관적으로는 충분히 많은 냉각 단계를 거치면 $T = 0$에 도달할 것 같다. 그러나 이는 틀렸다. 핵심은 엔트로피-온도 다이어그램에 있다. $T \to 0$으로 갈수록 서로 다른 외부 매개변수(자기장, 압력 등) 하에서의 엔트로피 곡선들이 수렴하기 때문에, 각 단열 과정이 이전보다 적은 양의 온도 감소를 만들어낸다. 유한한 단계로는 결코 $T = 0$에 도달할 수 없다.

**함정 3 — "네른스트 정리와 플랑크의 진술은 같은 것이다"**

이 두 진술은 다르다. 네른스트의 정리(1906)는 등온 과정에서 $T \to 0$일 때 $\Delta S \to 0$이라고 말한다. 즉, 서로 다른 상태들 사이의 엔트로피 차이가 0으로 수렴한다는 것이다. 플랑크의 더 강한 진술(1912)은 완전 결정(perfect crystal)의 경우 $S_0 = 0$이라고 말한다. 이는 엔트로피의 절댓값이 0임을 주장한다. 네른스트 정리만으로는 모든 상태에서의 $S$가 같은 상수로 수렴한다고 말할 수 있지만, 그 상수가 반드시 0이어야 한다는 보장은 없다. 유리(glass)나 무정형 고체에서 잔류 엔트로피(residual entropy)가 존재하는 것이 바로 이 차이를 보여주는 증거다.

---

## ⚙️ 제1원리 유도

### 1. 네른스트 정리: $\Delta S \to 0$ as $T \to 0$

네른스트는 저온에서의 전기화학 및 열화학 측정 결과를 분석한 끝에 다음을 발견했다.

**네른스트 정리:** 계가 열평형 상태에 있을 때, 어떤 등온 과정에 대한 엔트로피 변화 $\Delta S$는 $T \to 0$에서 0으로 수렴한다:

$$\lim_{T \to 0} \Delta S_{\text{등온}} = 0$$

이를 상태 A에서 상태 B로의 전이에 적용하면:

$$\lim_{T \to 0} [S_B(T) - S_A(T)] = 0$$

이는 곧 두 상태의 엔트로피가 $T \to 0$에서 동일한 극한값으로 수렴함을 의미한다:

$$S_A(0) = S_B(0) = S_0 \quad (\text{어떤 상수})$$

$\square$

### 2. 플랑크의 강화된 진술: $S_0 = 0$ (완전 결정에 대해)

통계역학에서 엔트로피는 볼츠만 공식으로 주어진다:

$$S = k_B \ln W$$

여기서 $W$는 계가 취할 수 있는 미시 상태의 수(배위수)다. $T \to 0$에서 계는 바닥 상태(ground state)로 수렴한다. 만약 바닥 상태가 비축퇴(non-degenerate), 즉 $W = 1$이면:

$$S_0 = k_B \ln 1 = 0$$

완전 결정(perfect crystal)은 바닥 상태에서 단 하나의 미시 배열을 가진다. 따라서:

$$\boxed{S_0(\text{완전 결정}) = k_B \ln 1 = 0}$$

이것이 플랑크의 진술이다. 네른스트 정리보다 강하다: 엔트로피 차이가 0이 아니라, 절댓값 자체가 0이다.

축퇴도(degeneracy) $g_0 > 1$인 경우(예: 스핀 자유도가 얼어붙지 않은 경우):

$$S_0 = k_B \ln g_0 \neq 0$$

이것이 잔류 엔트로피(residual entropy)의 기원이다. $\square$

### 3. 열역학적 귀결: $C_P \to 0$ 및 열팽창 계수 소멸

맥스웰 관계식으로부터:

$$\left(\frac{\partial S}{\partial P}\right)_T = -\left(\frac{\partial V}{\partial T}\right)_P$$

$T \to 0$에서 네른스트 정리에 의해 $S(T)$는 매개변수 $P$에 무관한 상수로 수렴하므로:

$$\lim_{T \to 0} \left(\frac{\partial S}{\partial P}\right)_T = 0$$

따라서:

$$\boxed{\lim_{T \to 0} \left(\frac{\partial V}{\partial T}\right)_P = 0}$$

즉, **$T \to 0$에서 열팽창 계수가 0으로 수렴**한다. 이는 실험으로 확인된 결과다.

열용량에 대해서는 엔트로피와 열용량의 관계를 사용한다:

$$S(T) = \int_0^T \frac{C_P(T')}{T'} dT'$$

$T \to 0$에서 $S(T) \to S_0$(유한값)이므로, 이 적분이 수렴하려면 반드시:

$$C_P \to 0 \quad \text{as} \quad T \to 0$$

이어야 한다. 더 정확히는, 데바이(Debye) 모형에서 $C_P \propto T^3$이므로 적분이 수렴한다:

$$\int_0^T \frac{aT'^3}{T'} dT' = \int_0^T aT'^2 dT' = \frac{aT^3}{3} \to 0$$

$$\boxed{\lim_{T \to 0} C_P = 0}$$

$\square$

### 4. 절대영도 도달 불가능성: 유한 단계로 $T = 0$에 도달할 수 없다

단열 소자화(adiabatic demagnetization)를 예로 들어 증명한다. 상태 공간에서 자기장 $B$를 매개변수로 사용한다.

$S$-$T$ 다이어그램에서 두 곡선을 생각하자: $S(T, B=B_1)$과 $S(T, B=0)$. 네른스트 정리에 의해:

$$\lim_{T \to 0} [S(T, B_1) - S(T, 0)] = 0$$

즉, **두 곡선은 $T \to 0$에서 같은 값으로 수렴(합쳐진다)**. 이 수렴이 핵심이다.

냉각 사이클 한 단계는 다음으로 구성된다:
- **등온 자기화:** $T_n$에서 $B: 0 \to B_1$. 이 과정에서 엔트로피가 $\Delta S_n < 0$만큼 감소 (열이 방출됨).
- **단열 탈자화:** $B: B_1 \to 0$. $S$가 일정하게 유지되면서 온도가 $T_n$에서 $T_{n+1}$로 감소.

단열 과정에서 엔트로피가 보존되므로:

$$S(T_{n+1}, 0) = S(T_n, B_1)$$

$T \to 0$에서 두 곡선이 수렴하므로 이 온도 감소 $\Delta T_n = T_n - T_{n+1}$는 $T_n \to 0$에 따라 단조 감소한다. 수렴 속도를 정량적으로 추정하면:

자기 엔트로피의 간단한 모형을 사용하자 (스핀-1/2 상자성체):

$$S(T, B) = Nk_B \left[\ln\left(2\cosh\frac{\mu_B B}{k_B T}\right) - \frac{\mu_B B}{k_B T}\tanh\frac{\mu_B B}{k_B T}\right]$$

$B \to 0$ 극한에서 $S \to Nk_B \ln 2$ (일정). $B > 0$이고 $T \to 0$이면 $S \to 0$.

각 단열 단계 후의 온도 비를 계산하면, 스핀 온도는 대략:

$$\frac{T_{n+1}}{T_n} = \frac{B_0'}{B_1}$$

여기서 $B_0'$는 초기 잔류 자기장(hyperfine field)이다. $B_1 > B_0'$인 한 $T_{n+1} < T_n$이지만:

$$T_n = T_0 \cdot \left(\frac{B_0'}{B_1}\right)^n \to 0 \quad \text{as} \quad n \to \infty$$

이 수열은 기하급수적으로 0에 가까워지지만, 유한한 $n$으로는 절대 0에 도달하지 못한다.

$$\boxed{T = 0 \text{은 유한한 수의 냉각 단계로는 도달 불가능하다.}}$$

이는 **절대영도 도달 불가능성(unattainability principle)**이다. 네른스트 정리와 동치임을 보일 수 있다: 만약 $T = 0$에 도달할 수 있다면, 유한한 단계에서 두 엔트로피 곡선이 분리되어 있어야 하는데, 이는 네른스트 정리에 모순된다. $\square$

### 5. 통계역학적 관점: 바닥 상태 지배

분배 함수(partition function)를 저온에서 전개하자. 에너지 준위를 $E_0 < E_1 \leq E_2 \leq \cdots$로 놓으면:

$$Z = \sum_n g_n e^{-E_n / k_B T} = g_0 e^{-E_0/k_B T} \left[1 + \frac{g_1}{g_0}e^{-(E_1-E_0)/k_B T} + \cdots\right]$$

$T \to 0$에서 $e^{-(E_1-E_0)/k_B T} \to 0$이므로:

$$Z \approx g_0 e^{-E_0/k_B T}$$

엔트로피를 계산하면:

$$S = k_B \left(\ln Z + \frac{\langle E \rangle}{k_B T}\right)$$

$$\ln Z \approx \ln g_0 - \frac{E_0}{k_B T}$$

$$\langle E \rangle \approx E_0 + \frac{g_1(E_1-E_0)}{g_0}e^{-(E_1-E_0)/k_B T} \to E_0 \quad (T \to 0)$$

따라서:

$$S \to k_B \ln g_0 - \frac{E_0}{k_B T} \cdot k_B + \frac{E_0}{k_B T} \cdot k_B = k_B \ln g_0$$

$$\boxed{S_0 = k_B \ln g_0}$$

$g_0 = 1$ (비축퇴 바닥 상태)이면 $S_0 = 0$. $g_0 > 1$이면 잔류 엔트로피가 남는다. $\square$

### 6. 양자 효과 예고: 축퇴도 $g_0$의 중요성

어떤 계에서 $g_0 > 1$인가?

- **핵 스핀(nuclear spin):** 핵 스핀 $I$를 가진 원자는 $2I+1$개의 스핀 상태를 가진다. 이 축퇴가 깨지는 온도(핵 스핀 온도 $T_N \sim \mu_N B / k_B \sim 10^{-7}$ K)는 통상적 극저온 실험 범위 밖이다. 따라서 실험적으로 측정 가능한 온도 범위에서는 핵 스핀이 완전히 무질서하며, 잔류 엔트로피 $Nk_B \ln(2I+1)$이 존재한다.

- **상자성 이온의 전자 스핀:** 결정장(crystal field)에 의해 대부분 분리되지만, 일부 계에서는 낮은 온도에서도 축퇴가 유지된다.

이 효과들은 Layer 3 (양자 통계역학)에서 보스-아인슈타인 통계, 페르미-디락 통계와 함께 심도 있게 다룰 것이다. 제3법칙의 한계는 곧 양자역학의 영역으로 가는 입구이다.

---

## 🧪 실험·관측 증거

### 실험 1 — 절대영도 도달 불가 시뮬레이션

아래 코드는 단열 탈자화 냉각의 여러 단계를 시뮬레이션하여, 온도가 기하급수적으로 0에 접근하지만 절대 도달하지 못함을 보인다. 또한 데바이 모형에 따른 $C_P \propto T^3$ 거동을 함께 플롯한다.

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.gridspec as gridspec

# ──────────────────────────────────────────────
# 파트 1: 단열 탈자화 냉각의 반복 시뮬레이션
# 각 단계마다 온도가 ratio = B_residual/B_applied 배 감소
# ──────────────────────────────────────────────

T0 = 1.0          # 초기 온도 (K, 정규화 단위)
B_applied = 10.0  # 인가 자기장 (단위: 잔류 자기장 기준)
B_residual = 1.0  # 잔류/초기 자기장 (핵 스핀 초미세 필드 등)
ratio = B_residual / B_applied  # 각 단계별 온도 감소 비율

n_steps = 30
temperatures = [T0]
for _ in range(n_steps):
    temperatures.append(temperatures[-1] * ratio)
temperatures = np.array(temperatures)
steps = np.arange(n_steps + 1)

# ──────────────────────────────────────────────
# 파트 2: 스핀-1/2 상자성체의 S-T 곡선
# S(T, B) = Nk [ln(2cosh(x)) - x*tanh(x)], x = μB/kT
# ──────────────────────────────────────────────

def entropy_spin_half(T_arr, B, mu=1.0, kB=1.0):
    """스핀-1/2 상자성체의 엔트로피 (Nk_B 단위)"""
    T_arr = np.asarray(T_arr, dtype=float)
    S = np.zeros_like(T_arr)
    for i, T in enumerate(T_arr):
        if T < 1e-10:
            S[i] = 0.0
        else:
            x = mu * B / (kB * T)
            S[i] = np.log(2 * np.cosh(x)) - x * np.tanh(x)
    return S

T_range = np.linspace(0.001, 2.0, 1000)
S_B0  = entropy_spin_half(T_range, B=0.0)   # B=0: S → ln(2) as T→0
S_B1  = entropy_spin_half(T_range, B=0.5)
S_B2  = entropy_spin_half(T_range, B=1.0)
S_B3  = entropy_spin_half(T_range, B=2.0)

# ──────────────────────────────────────────────
# 파트 3: 데바이 모형 열용량 C_P ∝ T^3
# ──────────────────────────────────────────────

T_debye = np.linspace(0.001, 1.0, 500)
T_D = 1.0  # 정규화된 데바이 온도
# 저온 극한: C_V = (12π^4/5) Nk_B (T/T_D)^3
Cv_debye = (12 * np.pi**4 / 5.0) * (T_debye / T_D)**3

# S = ∫(C/T)dT = (4π^4/5) Nk_B (T/T_D)^3 = Cv/3
S_debye = Cv_debye / 3.0

# ──────────────────────────────────────────────
# 플롯
# ──────────────────────────────────────────────

fig = plt.figure(figsize=(14, 10))
gs = gridspec.GridSpec(2, 2, hspace=0.4, wspace=0.35)

# (1) 온도 vs 냉각 단계
ax1 = fig.add_subplot(gs[0, 0])
ax1.plot(steps, temperatures, 'o-', color='steelblue', markersize=4, linewidth=1.5)
ax1.axhline(0, color='red', linestyle='--', linewidth=1, label='$T = 0$ (도달 불가)')
ax1.set_xlabel('냉각 단계 (n)', fontsize=12)
ax1.set_ylabel('온도 T (정규화)', fontsize=12)
ax1.set_title('단열 탈자화: 온도의 기하급수적 수렴', fontsize=11)
ax1.legend(fontsize=10)
ax1.set_yscale('log')
ax1.grid(True, alpha=0.3)

# (2) S-T 다이어그램 (네른스트 정리 시각화)
ax2 = fig.add_subplot(gs[0, 1])
ax2.plot(T_range, S_B0,  label='B = 0',   color='navy',   linewidth=2)
ax2.plot(T_range, S_B1,  label='B = 0.5', color='royalblue', linewidth=1.8)
ax2.plot(T_range, S_B2,  label='B = 1.0', color='dodgerblue', linewidth=1.8)
ax2.plot(T_range, S_B3,  label='B = 2.0', color='deepskyblue', linewidth=1.8)
ax2.axhline(np.log(2), color='gray', linestyle=':', linewidth=1, label=r'$\ln 2$ (B=0 극한)')
ax2.axvline(0, color='red', linestyle='--', linewidth=1)

# 냉각 경로 화살표 (단열 과정 + 등온 과정 교대)
T_path = [1.5, 1.5, 0.75, 0.75, 0.375, 0.375]
B_path_vals = [0.0, 2.0, 0.0, 2.0, 0.0, 2.0]
S_path = [entropy_spin_half([t], b)[0] for t, b in zip(T_path, B_path_vals)]
ax2.plot(T_path, S_path, 'r->', markersize=6, linewidth=1.5,
         color='tomato', label='냉각 경로')

ax2.set_xlabel('온도 T (정규화)', fontsize=12)
ax2.set_ylabel('엔트로피 S / Nk_B', fontsize=12)
ax2.set_title('S–T 다이어그램: 곡선 수렴 (네른스트 정리)', fontsize=11)
ax2.legend(fontsize=9, loc='lower right')
ax2.set_xlim(-0.05, 2.0)
ax2.set_ylim(-0.05, 0.82)
ax2.grid(True, alpha=0.3)

# (3) 데바이 모형: C_P vs T
ax3 = fig.add_subplot(gs[1, 0])
ax3.plot(T_debye, Cv_debye, color='darkgreen', linewidth=2, label=r'$C_V \propto T^3$ (Debye)')
ax3.set_xlabel('온도 T / T_D', fontsize=12)
ax3.set_ylabel(r'$C_V$ / Nk_B', fontsize=12)
ax3.set_title(r'데바이 모형: $C_V \to 0$ as $T \to 0$', fontsize=11)
ax3.legend(fontsize=10)
ax3.grid(True, alpha=0.3)

# (4) 데바이 모형: S vs T
ax4 = fig.add_subplot(gs[1, 1])
ax4.plot(T_debye, S_debye, color='purple', linewidth=2, label=r'$S \propto T^3$ (Debye)')
ax4.axhline(0, color='red', linestyle='--', linewidth=1, label='S = 0 (제3법칙)')
ax4.set_xlabel('온도 T / T_D', fontsize=12)
ax4.set_ylabel(r'$S$ / Nk_B', fontsize=12)
ax4.set_title(r'엔트로피 $S \to 0$ as $T \to 0$', fontsize=11)
ax4.legend(fontsize=10)
ax4.grid(True, alpha=0.3)

fig.suptitle('열역학 제3법칙: 절대영도 도달 불가능성 시뮬레이션\n'
             r'(스핀-$\frac{1}{2}$ 상자성체 + Debye 모형)',
             fontsize=13, fontweight='bold')

plt.savefig('third_law_simulation.png', dpi=150, bbox_inches='tight')
plt.show()
print("시뮬레이션 완료.")
print(f"\n[단열 탈자화 냉각]")
print(f"{'단계':>6}  {'온도 T':>14}")
for i in [0, 1, 2, 5, 10, 20, 30]:
    print(f"{i:>6}  {temperatures[i]:>14.6e}")
print(f"\n→ {n_steps}단계 후 T = {temperatures[-1]:.2e} (절대 0에는 도달하지 못함)")
```

이 시뮬레이션의 핵심 결과: 각 냉각 단계마다 온도가 $\text{ratio} = B_\text{잔류}/B_\text{인가}$ 배씩 감소한다. 30단계 후 온도는 초기값의 $10^{-30}$ 수준으로 낮아지지만, 정확히 0은 아니다. 로그 스케일로 보면 기하급수적 수렴이 명확하게 드러난다. $S$-$T$ 다이어그램에서는 서로 다른 자기장 값에 대한 엔트로피 곡선들이 $T \to 0$에서 하나의 점으로 수렴하는 것을 확인할 수 있다 — 이것이 바로 네른스트 정리의 기하학적 표현이다.

### 실험 2 — 네른스트 정리 열량 측정 검증

화학 반응 $\text{A} \to \text{B}$에서 엔트로피 변화 $\Delta S(T)$가 $T \to 0$에서 0으로 수렴하는지를 열용량 측정으로 검증할 수 있다. 열용량 데이터로부터:

$$\Delta S(T) = \Delta S(0) + \int_0^T \frac{\Delta C_P(T')}{T'} dT'$$

네른스트 정리가 맞다면 $\Delta S(0) = 0$이므로:

$$\Delta S(T) = \int_0^T \frac{\Delta C_P(T')}{T'} dT' \to 0 \quad (T \to 0)$$

```python
import numpy as np
import matplotlib.pyplot as plt

# 두 상(相) A, B의 열용량을 데바이 모형으로 모사
# C_P^A(T) = a_A * T^3,  C_P^B(T) = a_B * T^3
# a_A ≠ a_B → 두 상의 데바이 온도가 다름
# 실험적으로 측정한 뒤 수치 적분으로 ΔS(T) 계산

T_arr = np.linspace(1e-4, 300, 3000)  # 온도 범위 (K)

# 상 A: 데바이 온도 Θ_A = 300 K
# 상 B: 데바이 온도 Θ_B = 200 K
# 저온 극한: C_V = (12π^4/5) Nk_B (T/Θ)^3

kB = 1.380649e-23  # J/K
N_A = 6.022e23
R = kB * N_A  # 8.314 J/(mol·K)

Theta_A = 300.0  # K
Theta_B = 200.0  # K

def Cv_debye_full(T, Theta):
    """데바이 모형 전체 온도 범위 (수치 적분)"""
    def integrand(x):
        # x^4 e^x / (e^x - 1)^2 방지를 위한 안전 처리
        with np.errstate(over='ignore', invalid='ignore'):
            ex = np.exp(x)
            return np.where(x < 700, x**4 * ex / (ex - 1)**2, 0.0)
    
    Cv = np.zeros_like(T)
    for i, Ti in enumerate(T):
        if Ti < 1e-10:
            Cv[i] = 0.0
        else:
            x_D = Theta / Ti
            # 수치 적분
            x_vals = np.linspace(1e-6, x_D, 500)
            integrand_vals = integrand(x_vals)
            integral = np.trapz(integrand_vals, x_vals)
            Cv[i] = 9 * R * (Ti / Theta)**3 * integral
    return Cv

# 저온 근사 사용 (빠른 계산 + 충분히 정확)
def Cv_debye_lowT(T, Theta):
    return (12 * np.pi**4 / 5.0) * R * (T / Theta)**3

Cv_A = Cv_debye_lowT(T_arr, Theta_A)
Cv_B = Cv_debye_lowT(T_arr, Theta_B)
delta_Cv = Cv_B - Cv_A

# 수치 적분으로 ΔS(T) = ∫_0^T [ΔC_P/T'] dT' 계산
dT = T_arr[1] - T_arr[0]
integrand_arr = np.where(T_arr > 1e-10, delta_Cv / T_arr, 0.0)
delta_S = np.cumsum(integrand_arr) * dT  # 누적 적분

# 몇 가지 온도에서 ΔS 값 출력
T_check = [1, 5, 10, 50, 100, 200, 300]
print("네른스트 정리 검증: ΔS(T) = S_B(T) - S_A(T)")
print(f"{'T (K)':>8}  {'ΔC_P (J/mol·K)':>18}  {'ΔS (J/mol·K)':>16}")
for Tc in T_check:
    idx = np.argmin(np.abs(T_arr - Tc))
    print(f"{Tc:>8.1f}  {delta_Cv[idx]:>18.6f}  {delta_S[idx]:>16.8f}")

# 플롯
fig, axes = plt.subplots(1, 2, figsize=(12, 5))

axes[0].plot(T_arr, delta_Cv, color='darkorange', linewidth=1.8)
axes[0].set_xlabel('T (K)', fontsize=12)
axes[0].set_ylabel(r'$\Delta C_P$ (J/mol·K)', fontsize=12)
axes[0].set_title(r'$\Delta C_P(T) = C_P^B - C_P^A$', fontsize=11)
axes[0].set_xlim(0, 50)
axes[0].grid(True, alpha=0.3)
axes[0].axhline(0, color='k', linewidth=0.8)

axes[1].plot(T_arr, delta_S, color='crimson', linewidth=1.8,
             label=r'$\Delta S(T) = \int_0^T \frac{\Delta C_P}{T^\prime}dT^\prime$')
axes[1].axhline(0, color='red', linestyle='--', linewidth=1, label=r'$\Delta S \to 0$ ($T\to 0$)')
axes[1].set_xlabel('T (K)', fontsize=12)
axes[1].set_ylabel(r'$\Delta S$ (J/mol·K)', fontsize=12)
axes[1].set_title('네른스트 정리 검증: $\\Delta S \\to 0$ as $T \\to 0$', fontsize=11)
axes[1].set_xlim(0, 300)
axes[1].legend(fontsize=10)
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('nernst_calorimetry.png', dpi=150, bbox_inches='tight')
plt.show()
print("\n→ T → 0 극한에서 ΔS → 0: 네른스트 정리 수치적으로 확인.")
```

이 계산은 두 상이 서로 다른 데바이 온도를 가지더라도, 열용량 차이 $\Delta C_P \propto T^3$가 $T \to 0$에서 0으로 수렴하기 때문에 $\Delta S(T) = \int_0^T \Delta C_P / T' \, dT'$ 역시 0으로 수렴함을 보여준다. 실험실에서는 이 적분을 실제 열용량 측정 데이터에서 수행하여 네른스트 정리를 검증한다.

---

## 🔬 경계

**제3법칙이 깨지는 조건:**

**1. 유리(Glass) 및 무정형 고체의 잔류 엔트로피**

유리는 급랭(quenching)으로 만들어진 비평형 상태다. 상압에서 서서히 냉각하면 결정이 되어야 하지만, 빠른 냉각은 계를 준안정 상태에 가두어 버린다. 이 경우 $T \to 0$ 에서도 계는 단 하나의 미시 상태가 아닌 매우 많은 배위들 중 하나를 차지한다. 측정 가능한 잔류 엔트로피가 존재한다. 일산화탄소(CO) 결정의 잔류 엔트로피 $S_{\text{res}} \approx R\ln 2 \approx 5.76$ J/(mol·K)이 대표적 예다 — CO 분자의 방향(CO vs OC)이 무질서하게 얼어붙기 때문이다.

이것은 플랑크의 강한 형태($S_0 = 0$)가 깨지는 예이지만, **네른스트의 약한 형태($\Delta S \to 0$)를 깨는 것은 아니다**. 유리 상태에서 시작하든 결정 상태에서 시작하든, 각각의 내부에서의 등온 과정에 대한 엔트로피 변화는 여전히 $T \to 0$에서 0으로 수렴한다.

**2. 핵 스핀 축퇴 (Nuclear Spin Degeneracy)**

대부분의 원자는 핵 스핀을 가지며, 핵 스핀 상태들 사이의 에너지 간격은 $\sim \mu_N B / k_B \sim 10^{-7}$ K 수준이다. 통상적인 실험 온도(수 mK 이상)에서 핵 스핀은 완전히 무질서하며, 계는 기저 상태(유일한 최저 에너지 상태)에 있지 않다. 따라서 실용적 의미에서 잔류 엔트로피 $Nk_B \ln(2I+1)$이 존재한다. 이것이 현실 실험에서 제3법칙의 진정한 한계이다.

**3. 양자 임계점 (Quantum Critical Point) 근방**

양자 임계점 근방에서는 기저 상태 축퇴가 발생하거나, 광범위한 저에너지 들뜸이 존재하여 $C_P$가 $T^3$보다 느리게 0으로 수렴할 수 있다. 이 경우 엔트로피 적분의 수렴이 훨씬 느려진다.

---

## 🧬 횡단 원리

**정보 이론과의 연결:**

볼츠만 엔트로피 $S = k_B \ln W$는 섀넌 엔트로피 $H = -\sum_i p_i \ln p_i$와 밀접히 연결된다. $T \to 0$에서 확률 분포가 단 하나의 상태에 집중되면 ($p_0 \to 1$, $p_{i>0} \to 0$), $H \to 0$이 된다. 제3법칙은 물리적 언어로 표현된 정보 이론의 정리다: 계가 완전히 알려진 상태(확실성)에 있을 때 정보 엔트로피는 0이다.

**양자 컴퓨팅에서의 의미:**

초전도 큐비트가 수십 mK의 극저온이 필요한 이유는 두 가지다: (1) 열 요동 에너지 $k_BT$가 큐비트 에너지 간격 $\hbar\omega_{01}$보다 훨씬 작아야 한다 ($k_BT \ll \hbar\omega_{01}$). (2) 계가 바닥 상태에 충분히 가까이 있어야 큐비트의 초기화(initialization)가 가능하다. 제3법칙은 이 냉각의 한계를 설정한다.

**열역학적 컴퓨팅과 란다우어 한계:**

란다우어(Landauer)의 원리에 의하면, 정보 1 비트를 지우는 데 최소 $k_BT \ln 2$의 에너지가 필요하다. $T \to 0$에서 이 에너지가 0으로 수렴하지만, 제3법칙에 의해 $T = 0$은 도달 불가능하므로 정보 소거 비용은 항상 양수다.

**우주론:**

우주가 팽창함에 따라 CMB 온도는 $T_\text{CMB} \propto 1/a$ (여기서 $a$는 우주 척도 인자)로 감소한다. 먼 미래에 우주는 극도로 차갑지만 ($T \to$ 수 nK), 제3법칙은 우주가 $T = 0$에 도달할 수 없음을 보장한다. 우주의 엔트로피는 계속 증가하며 (제2법칙), 동시에 온도는 계속 감소하지만 0에는 도달하지 못한다.

---

## 🪜 창발

**보스-아인슈타인 응축 (BEC):**

$T \to 0$에서 입자들이 하나의 바닥 상태로 수렴한다는 제3법칙의 논리는 보스-아인슈타인 응축의 선행 조건이다. BEC는 거시적 수의 보손(boson)이 동일한 양자 상태(보통 최저 에너지 상태)를 점유할 때 발생한다. 임계 온도 $T_c$ 이하에서 거시적 응축이 일어나며, $T = 0$에서 모든 입자가 바닥 상태에 있다. 이것이 Layer 3에서 다룰 보스-아인슈타인 통계의 핵심이다.

**초전도성:**

BCS 이론에서 쿠퍼 쌍(Cooper pair)은 보손적 성질을 가지며, $T < T_c$에서 쌍들이 하나의 거시적 양자 상태를 형성한다 (BEC와의 유사성). 이 상태의 엔트로피는 정상 상태보다 낮다. $T \to 0$에서 초전도체의 엔트로피는 0에 수렴하고, 비열은 $e^{-\Delta/k_BT}$처럼 지수적으로 감소한다 (에너지 간격 $\Delta$ 때문).

**양자 임계점 (Quantum Critical Point):**

양자 상전이는 $T = 0$에서 외부 매개변수(압력, 자기장, 도핑 농도)를 변화시킴으로써 발생하는 상전이다. 이 전이점에서는 엔트로피의 온도 의존성이 비정상적이 되어 ($C/T$가 $T \to 0$에서 발산할 수 있다), 제3법칙의 경계 조건이 된다. 양자 임계점 근방의 물리는 제3법칙과 양자 통계역학이 교차하는 최전선이다.

---

## 📐 예측·반증

**반증 가능한 예측:**

1. **$C_P(T \to 0) \to 0$:** 모든 안정된 결정질 물질에서 $T \to 0$에 따라 열용량이 0으로 수렴해야 한다. 이것은 극저온 비열 측정으로 검증된다. 예외: 유리, 스핀 유리, 양자 임계 물질.

2. **열팽창 계수 소멸:** $T \to 0$에서 부피 열팽창 계수 $\alpha = \frac{1}{V}\left(\frac{\partial V}{\partial T}\right)_P \to 0$이어야 한다. 검증: 저온 X선 회절 또는 레이저 간섭 측정.

3. **엔트로피 수렴:** 화학 반응의 $\Delta S$가 $T \to 0$에서 0으로 수렴해야 한다. 반증: 만약 저온에서 $\Delta S \not\to 0$인 화학 변환이 발견된다면 네른스트 정리가 깨진다.

**측정된 위반 사례:**

- **CO 결정:** 잔류 엔트로피 $R\ln 2 \approx 5.76$ J/(mol·K). 이는 준안정 비평형 상태이므로 플랑크 형태를 위반하지만, 평형 열역학의 네른스트 형태는 위반하지 않는다.
- **얼음 (Ice):** 폴링(Pauling)의 잔류 엔트로피. 수소 결합 배열의 무질서 때문에 $S_0 \approx R\ln(3/2) \approx 3.37$ J/(mol·K).
- **핵 스핀계:** 온도 $T \gg 10^{-7}$ K에서 핵 스핀 자유도는 얼어붙지 않으므로, 측정되는 엔트로피에 항상 $Nk_B \ln(2I+1)$의 기여가 포함된다. 이것은 "제3법칙의 실용적 위반"이라고도 불린다.

---

## 🤔 다음 질문

---

🧩 **Principle** — 플랑크 형태($S_0 = 0$)와 네른스트 형태($\Delta S \to 0$)는 서로 독립적인가, 아니면 한 쪽에서 다른 쪽을 유도할 수 있는가? 비평형 상태에 대한 제3법칙의 확장은 어떻게 가능한가?

🔬 **Boundary** — 핵 스핀계를 포함할 때 제3법칙의 정확한 진술은 무엇인가? "완전 결정"의 정의를 어디까지 확장할 수 있는가 — 동위원소 혼합 결정(isotopically mixed crystal)은 어떤가?

🪜 **Emergence** — BEC와 초전도성은 $T \to 0$에서 나타나는 새로운 질서다. 이 거시적 양자 상태는 제3법칙이 말하는 "단 하나의 미시 상태"와 어떻게 연결되는가? 페르미온 계에서의 바닥 상태(페르미 바다)는 어떻게 다른가?

---

## 🤔 연습문제

### 문제 1 (기초)

구리(Cu)의 저온 비열은 전자 기여와 격자 기여의 합으로 주어진다:

$$C_V = \gamma T + A T^3$$

여기서 $\gamma = 0.695 \times 10^{-3}$ J/(mol·K²), $A = 4.73 \times 10^{-5}$ J/(mol·K⁴)이다.

(a) $T \to 0$에서 $C_V$가 0으로 수렴함을 확인하라.

(b) $T = 1$ K에서 구리의 엔트로피 $S(1\text{ K})$를 계산하라. 제3법칙을 기준점으로 사용하라.

(c) 전자 기여와 격자 기여 중 어느 쪽이 낮은 온도에서 더 우세한가? 두 기여가 같아지는 온도를 구하라.

<details><summary>해설</summary>

**(a) 수렴 확인:**

$$\lim_{T \to 0} C_V = \lim_{T \to 0} (\gamma T + AT^3) = 0 \quad \checkmark$$

**(b) 엔트로피 계산:**

제3법칙: $S(0) = 0$이므로

$$S(T) = \int_0^T \frac{C_V(T')}{T'} dT' = \int_0^T \left(\gamma + AT'^2\right) dT' = \gamma T + \frac{A}{3}T^3$$

$T = 1$ K에서:

$$S(1\text{ K}) = 0.695 \times 10^{-3} + \frac{4.73 \times 10^{-5}}{3} = 6.95 \times 10^{-4} + 1.577 \times 10^{-5}$$

$$\boxed{S(1\text{ K}) \approx 7.11 \times 10^{-4} \text{ J/(mol·K)}}$$

**(c) 교차 온도:**

전자 기여 $= \gamma T$, 격자 기여 $= AT^3$이 같아지는 조건:

$$\gamma T = AT^3 \implies T^2 = \frac{\gamma}{A} = \frac{0.695 \times 10^{-3}}{4.73 \times 10^{-5}} \approx 14.69 \text{ K}^2$$

$$\boxed{T_\text{교차} \approx 3.83 \text{ K}}$$

$T < 3.83$ K에서 전자 기여가 우세, $T > 3.83$ K에서 격자 기여가 우세하다. $\square$

</details>

### 문제 2 (심화)

스핀-1/2 상자성체 $N$개의 스핀을 단열 탈자화로 냉각한다. 초기 상태: $T_i = 1.0$ K, 자기장 $B_i = 2.0$ T. 최종 자기장: $B_f = 0.1$ T.

(a) 엔트로피 보존 조건으로부터 최종 온도 $T_f$를 구하라. 단, 고온 극한 $(\mu_B B \ll k_B T)$을 사용하라. 이 극한에서 $S \approx Nk_B[\ln 2 - \frac{1}{2}\left(\frac{\mu_B B}{k_B T}\right)^2]$.

(b) $n$번의 동일한 단열 탈자화 후의 온도를 $T_n$으로 쓰고, $T_n \to 0$이 되기 위해 필요한 단계 수 $n$에 대한 표현식을 구하라.

(c) 이 결과로부터 절대영도 도달 불가능성을 증명하라.

<details><summary>해설</summary>

**(a) 단열 탈자화에서의 최종 온도:**

고온 극한에서 단열 과정($dS = 0$) 조건:

$$S(T_i, B_i) = S(T_f, B_f)$$

$$Nk_B\left[\ln 2 - \frac{1}{2}\left(\frac{\mu_B B_i}{k_B T_i}\right)^2\right] = Nk_B\left[\ln 2 - \frac{1}{2}\left(\frac{\mu_B B_f}{k_B T_f}\right)^2\right]$$

$$\frac{B_i^2}{T_i^2} = \frac{B_f^2}{T_f^2} \implies \frac{T_f}{T_i} = \frac{B_f}{B_i}$$

$$T_f = T_i \cdot \frac{B_f}{B_i} = 1.0 \times \frac{0.1}{2.0} = 0.05 \text{ K}$$

$$\boxed{T_f = 0.05 \text{ K}}$$

**(b) $n$번 단계 후 온도:**

각 단계마다 온도 비가 $r = B_f/B_i$이므로:

$$T_n = T_0 \cdot r^n = T_0 \cdot \left(\frac{B_f}{B_i}\right)^n$$

**(c) 절대영도 도달 불가능성:**

$T_n = 0$이 되려면:

$$T_0 \cdot r^n = 0 \implies r^n = 0$$

$0 < r < 1$이므로 $r^n > 0$ for all finite $n$. 즉:

$$T_n > 0 \quad \forall n < \infty$$

오직 $n \to \infty$일 때만 $T_n \to 0$. 유한한 단계 수로는 $T = 0$에 도달할 수 없다. $\square$

</details>

### 문제 3 (논문 비평)

Giauque와 Ashley(1933)는 산화질소(NO) 결정의 잔류 엔트로피를 측정하여 $S_{\text{res}} = R\ln 2$임을 발견했다. NO 분자는 결정 내에서 방향(NO 또는 ON)이 무작위로 얼어붙어 두 방향이 거의 같은 에너지를 가진다.

(a) 이 결과가 플랑크의 강한 형태($S_0 = 0$)와 모순되는가? 네른스트의 약한 형태($\Delta S \to 0$)와는?

(b) "평형 상태에 있는 완전 결정"이라는 조건이 왜 중요한가?

(c) 만약 NO 결정을 충분히 천천히 냉각하여 진정한 열평형 상태에 도달시킬 수 있다면, 잔류 엔트로피가 존재할 것인가? 그 이유는?

<details><summary>해설</summary>

**(a) 모순 여부:**

플랑크의 강한 형태에 대한 관계: **모순처럼 보이지만, 실질적 모순은 아니다.** 플랑크의 진술은 "평형 상태에 있는 완전 결정"에 한정된다. NO 결정에서의 방향 무질서는 비평형(준안정) 상태가 얼어붙은 것이다. 이 계는 충분히 낮은 온도에서도 진정한 열평형에 도달하지 못한다 — 방향 재배열에 필요한 활성화 에너지가 너무 크기 때문이다.

네른스트의 약한 형태에 대해: **모순이 없다.** NO 결정 내에서 정의된 등온 과정들 각각에 대한 $\Delta S$는 여전히 $T \to 0$에서 0으로 수렴한다. 잔류 엔트로피는 절댓값의 문제이지, 엔트로피 변화의 문제가 아니다.

**(b) "평형 상태에 있는 완전 결정" 조건의 중요성:**

제3법칙의 정확한 진술은 비평형 상태를 명시적으로 배제한다. 유리, 무정형 고체, 급랭 결정은 진정한 최저 에너지 상태가 아니다. 이 계들은 에너지 경관(energy landscape)에서 높은 장벽으로 분리된 국소 최솟값에 갇혀 있다. 저온에서 이 장벽을 넘을 수 없으므로, 계는 평형에 도달하지 못하고 높은 엔트로피를 유지한다. 플랑크의 진술은 이런 계들을 애초에 배제한다.

**(c) 진정한 열평형에서의 잔류 엔트로피:**

만약 NO 분자들이 $T \to 0$에서 진정한 열평형에 도달할 수 있다면 (가상의 상황), **잔류 엔트로피는 존재하지 않을 것이다.** 열평형 상태에서 계는 볼츠만 분포를 따르며, $T \to 0$에서 모든 분자들이 더 낮은 에너지의 방향을 선택하여 완전히 정렬된 상태(유일한 바닥 상태)에 수렴한다. 두 방향의 에너지 차이가 아무리 작아도($\delta E \neq 0$), $T \to 0$에서 볼츠만 인수 $e^{-\delta E / k_B T} \to 0$이므로 더 높은 에너지 방향의 점유 확률은 0으로 수렴한다. 결국 $W = 1$이 되어 $S_0 = 0$이 된다. 실험에서 관측되는 잔류 엔트로피는 비평형 동역학의 결과이지, 평형 열역학의 예외가 아니다. $\square$

</details>

---

<div align="center">

[◀ 이전: 잠열과 1차 전이](./04-latent-heat.md) · [📚 README](../README.md) · [다음: 열기관과 냉동기 ▶](../ch6-nonequilibrium-applications/01-engines-refrigerators.md)

</div>
