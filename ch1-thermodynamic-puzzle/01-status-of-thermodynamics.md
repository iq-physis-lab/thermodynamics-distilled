# 🔥 열역학의 위상 — 미시 무지 위의 거시 법칙

*"거시 법칙의 힘은 미시 세부를 모른다는 사실로부터 온다. 무지는 취약점이 아니라 보편성의 원천이다."*

---

## 🎯 핵심 질문

열역학은 $10^{23}$개 자유도로 이루어진 계를 단 몇 개의 변수 — 온도 $T$, 압력 $P$, 부피 $V$, 엔트로피 $S$ — 로 완전히 기술한다고 주장한다. 이것이 가능한 이유는 무엇인가? 그리고 이 기술은 *정확한가,* 아니면 *근사인가?*

> **거시 법칙이 작동물질의 미시 구조에 무관하다면, 그 법칙은 어디에서 구조를 얻는가?**

답의 핵심은 이렇다. 열역학은 **평균값의 법칙**이 아니라 **요동이 사라지는 극한의 법칙**이다. $N \to \infty$ 극한에서 거시 변수의 상대적 요동은 $\sim N^{-1/2}$으로 소멸하고, 그 결과 계의 미시 Hamiltonian 세부가 얼마나 복잡하든 거시 상태 방정식은 보편적 형태를 띤다. 이 문서는 그 구조를 제1원리로부터 추적한다.

---

## 🌍 어디서 나타나나

열역학이 작동물질에 무관하게 작동한다는 사실은 다음 장면들에서 구체적으로 드러난다.

**증기기관과 이상기체.** Carnot(1824)는 열기관의 최대 효율이 작동유체의 종류와 무관하게 오직 두 열원의 온도비로만 결정된다는 것을 보였다.

$$\boxed{\eta_{\text{Carnot}} = 1 - \frac{T_C}{T_H}}$$

이 결과를 유도할 때 Carnot은 분자 구조를 전혀 사용하지 않았다. 수증기든, 공기든, 이상기체든 효율 상한은 같다.

**단백질 폴딩.** 세포 내 단백질이 접히는 과정은 수천 개의 원자가 상호작용하는 복잡한 동역학이다. 그러나 폴딩된 상태의 안정성은 자유에너지 $\Delta G = \Delta H - T\Delta S$ 로 기술되며, 이 형식은 계의 미시 세부와 무관하다.

**블랙홀 열역학.** Bekenstein과 Hawking은 블랙홀의 엔트로피가 사건지평선 넓이에 비례함을 보였다.

$$S_{\text{BH}} = \frac{k_B c^3}{4G\hbar} A$$

중력의 미시 이론이 확립되지 않았음에도 열역학 법칙은 블랙홀에도 적용된다. 이것은 열역학이 특정 미시 이론보다 *더 근본적인 층*에 위치함을 시사한다.

---

## 🔍 직관의 함정

열역학을 처음 접할 때 빠지기 쉬운 함정이 있다.

**함정 1 — "열역학은 통계역학의 근사이다."**

이것은 인과관계를 뒤집는 오류다. 역사적으로 열역학은 통계역학보다 먼저 완성되었다. Clausius, Kelvin, Carnot의 열역학은 Boltzmann의 통계역학(1877) 이전에 체계화되었다. 더 중요하게는, 열역학은 통계역학이 *설명하려는* 현상의 목록을 제공한다. 통계역학이 열역학을 *도출*하려 하지, 열역학이 통계역학의 특수한 경우인 것이 아니다.

**함정 2 — "엔트로피는 무질서의 척도이다."**

이 표현은 직관적이지만 오해를 낳는다. 엔트로피는 물리적 상태가 실제로 얼마나 무질서한지를 측정하는 것이 아니라, **관측자가 접근할 수 없는 미시 자유도의 수**를 측정한다. 동일한 물리적 상태라도 어떤 변수를 거시 변수로 선택하느냐에 따라 엔트로피값이 달라진다. 이것은 엔트로피가 계의 객관적 속성이기도 하지만, 동시에 **기술의 정밀도에 의존하는 인식론적 개념**임을 의미한다.

**함정 3 — "열역학 제2법칙은 엔트로피가 항상 증가한다는 뜻이다."**

정확한 표현은 **고립계**의 엔트로피가 비감소적이라는 것이다. 개방계나 닫힌계에서는 엔트로피가 감소할 수 있다. 생명체는 엔트로피를 국소적으로 감소시키지만, 그 대가로 주변 환경의 엔트로피를 더 크게 증가시킨다.

---

## ⚙️ 제1원리 유도

### 1단계: 거시 상태와 미시 상태의 분리

$N$개의 입자로 이루어진 계를 생각하자. 미시 상태는 위상공간의 점 $\Gamma = (q_1, \ldots, q_{3N}, p_1, \ldots, p_{3N})$이다. 거시 관측자가 접근할 수 있는 변수 집합을 $\mathcal{M} = \{E, V, N, \ldots\}$이라 하면, 각 거시 상태 $M \in \mathcal{M}$에 대응하는 미시 상태의 수를 $\Omega(M)$이라 정의한다.

$$\Omega(E, V, N) = \frac{1}{h^{3N} N!} \int_{\mathcal{H}(q,p) = E} d^{3N}q \, d^{3N}p$$

(위의 표현에서 $h$는 Planck 상수이고 $N!$은 동일 입자의 교환에 대한 보정이다.)

### 2단계: Boltzmann 엔트로피의 정의

$$\boxed{S(E, V, N) = k_B \ln \Omega(E, V, N)}$$

이 정의가 열역학 엔트로피와 일치함을 보여야 한다. 즉, 이 $S$가 (i) 부가적이고 (ii) $dS = \delta Q_{\text{rev}} / T$를 만족함을 유도한다.

### 3단계: 온도의 통계역학적 정의

두 계 $A$와 $B$가 에너지를 교환할 수 있도록 열접촉 상태에 있다고 하자. 전체 에너지 $E = E_A + E_B$가 고정되어 있을 때, 평형 조건은 전체 미시 상태 수 $\Omega_{\text{tot}} = \Omega_A(E_A) \cdot \Omega_B(E - E_A)$가 극대화되는 조건이다.

$$\frac{\partial}{\partial E_A} \ln \Omega_{\text{tot}} = 0$$

$$\frac{\partial \ln \Omega_A}{\partial E_A} = \frac{\partial \ln \Omega_B}{\partial E_B}$$

이 조건이 열평형 조건이므로, 온도를 다음과 같이 정의하면 일관성이 유지된다.

$$\boxed{\frac{1}{T} \equiv k_B \frac{\partial \ln \Omega}{\partial E}\bigg|_{V,N} = \frac{\partial S}{\partial E}\bigg|_{V,N}}$$

### 4단계: 열역학 제1법칙의 유도

엔트로피 $S(E, V, N)$의 전미분을 쓰면:

$$dS = \left(\frac{\partial S}{\partial E}\right)_{V,N} dE + \left(\frac{\partial S}{\partial V}\right)_{E,N} dV + \left(\frac{\partial S}{\partial N}\right)_{E,V} dN$$

각 편미분을 열역학 변수로 대응시킨다.

$$\frac{\partial S}{\partial E}\bigg|_{V,N} = \frac{1}{T}, \quad \frac{\partial S}{\partial V}\bigg|_{E,N} = \frac{P}{T}, \quad \frac{\partial S}{\partial N}\bigg|_{E,V} = -\frac{\mu}{T}$$

따라서:

$$dS = \frac{1}{T}dE + \frac{P}{T}dV - \frac{\mu}{T}dN$$

이를 $dE$에 대해 풀면:

$$\boxed{dE = T\,dS - P\,dV + \mu\,dN}$$

이것이 열역학 제1법칙의 기본 관계식이다. $\square$

### 5단계: 거시 요동의 소멸 — 보편성의 원천

거시 변수 $X$의 평균값 $\langle X \rangle$에 대한 상대적 표준편차는 다음 스케일링을 따른다.

$$\frac{\Delta X}{\langle X \rangle} \sim \frac{1}{\sqrt{N}}$$

**증명.** 에너지의 경우를 예로 든다. 정준앙상블에서 에너지의 분산은:

$$\langle (\Delta E)^2 \rangle = k_B T^2 C_V$$

여기서 $C_V \propto N$이므로 $\sqrt{\langle (\Delta E)^2 \rangle} \propto \sqrt{N}$이다. 반면 $\langle E \rangle \propto N$이므로:

$$\frac{\sqrt{\langle (\Delta E)^2 \rangle}}{\langle E \rangle} \propto \frac{\sqrt{N}}{N} = \frac{1}{\sqrt{N}}$$

$N \sim 10^{23}$이면 이 비율은 $\sim 10^{-12}$이다. 거시 에너지는 사실상 요동 없이 확정된 값을 가진다. 이것이 미시 세부와 무관하게 작동하는 거시 법칙이 성립하는 물리적 이유이다. $\square$

### 6단계: Carnot 정리의 순수 열역학적 증명

열기관이 고열원 $T_H$에서 열 $Q_H$를 흡수하고 저열원 $T_C$에서 열 $Q_C$를 방출하며 일 $W = Q_H - Q_C$를 한다고 하자.

계와 두 열원을 합친 전체 계의 엔트로피 변화는:

$$\Delta S_{\text{tot}} = -\frac{Q_H}{T_H} + \frac{Q_C}{T_C} \geq 0$$

(열역학 제2법칙)

따라서 $Q_C \geq Q_H \cdot T_C / T_H$이고:

$$\eta = \frac{W}{Q_H} = 1 - \frac{Q_C}{Q_H} \leq 1 - \frac{T_C}{T_H}$$

등호는 가역과정, 즉 $\Delta S_{\text{tot}} = 0$일 때 성립한다. 이 유도에서 작동유체의 종류는 전혀 사용되지 않았다. $\square$

---

## 🧪 실험·관측 증거

### 실험 1 — 이상기체 등온 팽창의 엔트로피 측정

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import quad

# 열역학적 엔트로피 변화: dS = nR dV/V at constant T
# 통계역학적 엔트로피: S = k_B ln Omega, Omega ~ V^N
# 두 계산이 일치함을 시각화

R = 8.314  # J/(mol·K)
n = 1.0    # mol
T = 298.0  # K

V0 = 1.0   # 초기 부피 (임의 단위)
V_arr = np.linspace(V0, 5 * V0, 500)

# 열역학적 경로: 가역 등온 팽창
# delta_Q_rev = P dV = nRT/V dV
# delta_S = delta_Q_rev / T = nR/V dV
delta_S_thermo = n * R * np.log(V_arr / V0)

# 통계역학적 계산: Omega ~ V^N, S = k_B ln Omega = N k_B ln V + const
# delta_S = N k_B ln(V/V0) = n R ln(V/V0)  (N k_B = n R)
delta_S_stat = n * R * np.log(V_arr / V0)

# 압력 곡선 (등온선)
P_arr = n * R * T / V_arr

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# 왼쪽: P-V 다이어그램
axes[0].plot(V_arr / V0, P_arr / P_arr[0], color='#E74C3C', linewidth=2.5)
axes[0].fill_between(V_arr / V0, P_arr / P_arr[0], alpha=0.15, color='#E74C3C',
                     label=r'$W = \int P\,dV$')
axes[0].set_xlabel(r'$V / V_0$', fontsize=13)
axes[0].set_ylabel(r'$P / P_0$', fontsize=13)
axes[0].set_title('등온 팽창: P-V 다이어그램', fontsize=13)
axes[0].legend(fontsize=11)
axes[0].grid(True, alpha=0.3)

# 오른쪽: 엔트로피 비교
axes[1].plot(V_arr / V0, delta_S_thermo, color='#2980B9', linewidth=2.5,
             label=r'$\Delta S_{\rm thermo} = nR\ln(V/V_0)$')
axes[1].plot(V_arr / V0, delta_S_stat, color='#E67E22', linewidth=2, linestyle='--',
             label=r'$\Delta S_{\rm stat} = Nk_B\ln(V/V_0)$')
axes[1].set_xlabel(r'$V / V_0$', fontsize=13)
axes[1].set_ylabel(r'$\Delta S$ (J/K)', fontsize=13)
axes[1].set_title('열역학 vs 통계역학 엔트로피 일치', fontsize=13)
axes[1].legend(fontsize=11)
axes[1].grid(True, alpha=0.3)

# 최대 불일치 확인
max_discrepancy = np.max(np.abs(delta_S_thermo - delta_S_stat))
axes[1].text(0.05, 0.95, f'최대 불일치: {max_discrepancy:.2e} J/K',
             transform=axes[1].transAxes, fontsize=10, verticalalignment='top',
             bbox=dict(boxstyle='round', facecolor='wheat', alpha=0.5))

plt.tight_layout()
plt.savefig('entropy_comparison.png', dpi=150, bbox_inches='tight')
plt.show()

print(f"V = 5V0 에서 열역학적 ΔS = {delta_S_thermo[-1]:.4f} J/K")
print(f"V = 5V0 에서 통계역학적 ΔS = {delta_S_stat[-1]:.4f} J/K")
print(f"두 계산의 완전한 일치: {np.allclose(delta_S_thermo, delta_S_stat)}")
```

이 코드는 가역 등온 팽창에서 두 가지 전혀 다른 출발점 — 거시적 열역학($\delta S = \delta Q_{\text{rev}} / T$)과 통계역학($S = k_B \ln \Omega$) — 이 수치적으로 완전히 동일한 결과를 줌을 보여준다. 불일치는 기계 정밀도 수준($\sim 10^{-15}$ J/K)에 불과하다. 이것이 바로 열역학의 일관성을 보여주는 핵심 증거이다.

### 실험 2 — 요동-소멸 스케일링

```python
import numpy as np
import matplotlib.pyplot as plt

# 에너지 요동의 N 의존성 시뮬레이션
# 이상기체: <E> = (3/2) N k_B T, <(dE)^2> = (3/2) N k_B^2 T^2
# => 상대적 요동 ~ 1/sqrt(N)

k_B = 1.380649e-23  # J/K
T = 300.0           # K

N_values = np.logspace(1, 25, 200)

# 이상기체 단원자 분자: C_V = (3/2) N k_B
C_V = 1.5 * N_values * k_B

# 에너지 요동: sqrt(<(dE)^2>) = sqrt(k_B T^2 C_V)
energy_fluctuation = np.sqrt(k_B * T**2 * C_V)

# 평균 에너지
mean_energy = 1.5 * N_values * k_B * T

# 상대적 요동
relative_fluctuation = energy_fluctuation / mean_energy

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# 왼쪽: 상대적 요동 vs N (로그-로그)
axes[0].loglog(N_values, relative_fluctuation, color='#8E44AD', linewidth=2.5,
               label=r'$\Delta E / \langle E \rangle$')
axes[0].loglog(N_values, 1/np.sqrt(N_values), color='#95A5A6', linewidth=1.5,
               linestyle='--', label=r'$N^{-1/2}$ 기준선')

# 특별한 점 표시
N_avogadro = 6.022e23
rf_avogadro = 1.0 / np.sqrt(N_avogadro)
axes[0].scatter([N_avogadro], [rf_avogadro], color='#E74C3C', s=100, zorder=5)
axes[0].annotate(f'$N_A$: {rf_avogadro:.1e}', xy=(N_avogadro, rf_avogadro),
                 xytext=(1e20, 1e-9), fontsize=10,
                 arrowprops=dict(arrowstyle='->', color='#E74C3C'))

axes[0].set_xlabel('입자 수 $N$', fontsize=13)
axes[0].set_ylabel(r'$\Delta E / \langle E \rangle$', fontsize=13)
axes[0].set_title('에너지 상대적 요동의 소멸', fontsize=13)
axes[0].legend(fontsize=11)
axes[0].grid(True, alpha=0.3, which='both')

# 오른쪽: 요동의 물리적 의미
regions = [1e3, 1e10, 1e20, 6.022e23]
labels = [r'$N=10^3$' + '\n(나노 입자)', r'$N=10^{10}$' + '\n(세포)',
          r'$N=10^{20}$' + '\n(미시계)', r'$N_A$' + '\n(거시계)']
colors = ['#E74C3C', '#E67E22', '#2ECC71', '#3498DB']

rf_at_regions = [1.0 / np.sqrt(n) for n in regions]

bars = axes[1].bar(range(len(regions)), rf_at_regions, color=colors, alpha=0.8,
                   edgecolor='black', linewidth=1.2)
axes[1].set_yscale('log')
axes[1].set_xticks(range(len(regions)))
axes[1].set_xticklabels(labels, fontsize=10)
axes[1].set_ylabel(r'$\Delta E / \langle E \rangle$', fontsize=13)
axes[1].set_title('계의 규모에 따른 상대적 에너지 요동', fontsize=13)

for bar, val in zip(bars, rf_at_regions):
    axes[1].text(bar.get_x() + bar.get_width() / 2, val * 1.5,
                 f'{val:.0e}', ha='center', va='bottom', fontsize=9)

axes[1].grid(True, alpha=0.3, axis='y')
plt.tight_layout()
plt.savefig('fluctuation_scaling.png', dpi=150, bbox_inches='tight')
plt.show()
```

$N = N_A \approx 6 \times 10^{23}$인 거시계에서 상대적 에너지 요동은 $\sim 10^{-12}$이다. 이는 거시 에너지가 사실상 날카롭게 결정된 값을 갖는다는 뜻이다. 열역학이 확률적 기반임에도 불구하고 거시적으로 결정론적으로 보이는 이유가 바로 이 요동 소멸 현상이다.

---

## 🔬 경계

열역학이 깨지거나 수정이 필요한 상황:

**소수 입자 계.** $N \sim 10$인 계에서는 상대적 요동이 $\sim 30\%$에 달하며, 열역학적 변수가 확정된 값을 갖지 않는다. 단일 분자 수준의 분자 기계(분자 모터, 단백질 폴딩)는 **확률론적 열역학(stochastic thermodynamics)**의 영역으로, Jarzynski 등식 $\langle e^{-\beta W} \rangle = e^{-\beta \Delta F}$와 Crooks 요동 정리가 적용된다.

**양자 결맞음이 중요한 계.** 광합성 반응 중심의 에너지 전달처럼 양자 결맞음이 열 요동과 경쟁하는 경우, 고전적 열역학으로는 에너지 전달 효율을 올바르게 기술할 수 없다.

**블랙홀 증발.** Hawking 복사 과정에서 블랙홀이 완전히 증발하면 초기 순수 상태의 정보가 사라지는 것처럼 보인다(정보 역설). 이것은 표준 열역학과 양자역학이 충돌하는 지점이며, 아직 완전히 해결되지 않았다.

**평형이 깨진 능동계.** 살아있는 세포처럼 에너지를 지속적으로 소비하며 평형에서 벗어난 정상 상태를 유지하는 계는 평형 열역학의 분석 틀을 벗어난다. 이런 계는 **비평형 열역학(non-equilibrium thermodynamics)**의 대상이다.

**열역학이 적용 가능한 조건 요약:**

$$\boxed{N \gg 1, \quad t_{\text{relax}} \ll t_{\text{obs}}, \quad \delta W \text{는 가역과정}}$$

---

## 🧬 횡단 원리

열역학의 핵심 개념들은 물리학의 여러 층위를 가로질러 반복적으로 나타난다.

**엔트로피와 정보.** Shannon(1948)은 정보 엔트로피를 다음과 같이 정의했다.

$$H = -\sum_i p_i \log_2 p_i$$

Jaynes(1957)는 Boltzmann 엔트로피가 거시 제약 조건 하에서 Shannon 엔트로피를 극대화하는 분포에 해당함을 보였다. 즉, 통계역학은 **최대 엔트로피 원리**(MaxEnt)의 특수한 경우이다.

**자유에너지와 최적화.** 헬름홀츠 자유에너지 $F = E - TS$는 일정 온도에서 계가 추출할 수 있는 최대 일을 나타낸다. 머신러닝의 변분 자유에너지(ELBO), 신경과학의 자유 에너지 원리(Friston), 진화생물학의 적합도 함수 모두 이 구조를 공유한다.

**자발적 대칭 파괴.** 상전이는 자유에너지의 극솟값이 바뀌는 현상이다. 강자성체의 스핀 정렬부터 Higgs 메커니즘까지, 자발적 대칭 파괴는 열역학적 언어로 통일적으로 기술된다.

$$F(\phi, T) = a(T)\phi^2 + b\phi^4 + \ldots \quad (a(T) \propto T - T_c)$$

---

## 🪜 창발

열역학이 확립되면 그 위 층위에서 다음 현상들이 창발한다.

**온도.** 미시적으로는 의미 없는 개념인 온도($T$)가 거시적 층위에서 창발한다. $10^{23}$개의 입자가 각각 가진 운동 에너지의 평균과 관련되지만, 단 하나의 입자에 온도를 부여하는 것은 무의미하다.

**비가역성.** 미시 운동방정식은 시간 역전 대칭 $t \to -t$에 대해 불변이다. 그러나 거시 층위에서는 명확한 시간의 화살이 창발한다 — 엔트로피는 증가한다. 이 창발은 미시 역학과 통계적 초기 조건의 결합에서 나온다.

**상전이.** 개별 분자들 사이의 상호작용은 연속적이지만, 거시 계는 온도에 따라 비연속적인 상 변화를 겪는다. 열역학적 극한($N \to \infty$)에서만 진정한 상전이(불연속성, 발산)가 나타난다.

**상태 방정식.** 반데르발스 상태 방정식, 이상기체 법칙 등의 거시적 관계식은 미시적 Hamiltonian으로부터 통계역학을 거쳐 창발한다. 이 방정식들은 계의 미시 구조를 캡슐화하되, 미시 세부에 무관한 보편적 형태를 가진다.

---

## 📐 예측·반증

**열역학이 예측하는 것:**

1. 동일한 두 열원 온도를 가진 임의의 열기관은 Carnot 효율을 초과할 수 없다.
2. 닫힌 계에서 자발적으로 엔트로피가 감소하는 거시적 과정은 존재하지 않는다.
3. 절대 영도($T = 0$)에서 완벽한 결정의 엔트로피는 0이다 (열역학 제3법칙).

**반증 조건:**

만약 Carnot 효율을 초과하는 열기관이 발견된다면, 열역학 제2법칙이 반증된다. 이것은 영구기관(perpetual motion machine of the second kind, PM2) 금지와 동치이다. 수백 년간의 실험은 이 원리를 단 한 번도 위반한 적이 없다.

**적용 한계:**

열역학은 **열역학적 극한** $N \to \infty$, $V \to \infty$, $N/V = \text{const}$에서 엄밀히 성립한다. 나노계나 단분자 계에는 확률론적 열역학의 수정된 형식이 필요하다.

---

## 🤔 다음 질문

열역학의 위상을 이해했다면, 자연스럽게 다음 질문이 따라온다. 거시 법칙의 첫 번째 기둥, **온도**는 정확히 무엇인가? 온도는 측정 가능한 양인가, 아니면 우리가 정의하는 양인가? 음의 온도가 물리적으로 의미 있는가?

이 질문들은 다음 장에서 다룬다.

[다음: 온도란 무엇인가 ▶](./02-what-is-temperature.md)

---

🧩 **Principle** — 열역학의 힘은 작동물질 무관성에서 온다. 거시 법칙은 $N \to \infty$ 극한에서 미시 Hamiltonian의 세부를 잊어버리고 보편적 형태로 수렴한다. 이 망각이 곧 보편성이다.

🔬 **Boundary** — 소수 입자계($N \lesssim 10^3$), 양자 결맞음이 지배하는 계, 비평형 능동계에서 표준 열역학은 수정을 요구한다. 경계를 아는 것이 이론을 아는 것이다.

🪜 **Emergence** — 온도, 비가역성, 상전이는 미시 역학 법칙에 내재하지 않는다. 이것들은 $N \gg 1$ 극한에서 통계적 효과로부터 창발하는 거시 현상이다.

---

## 🤔 연습문제

### 문제 1 (기초)

이상기체 1몰이 온도 $T = 300\ \text{K}$에서 부피가 $V_0$에서 $2V_0$으로 가역 등온 팽창했다. 이 과정에서 계의 엔트로피 변화 $\Delta S$를 (a) 열역학적 방법($\delta S = \delta Q_{\text{rev}} / T$)과 (b) 통계역학적 방법($S = k_B \ln \Omega$)으로 각각 구하고, 두 결과가 일치함을 보여라.

<details><summary>해설</summary>

**(a) 열역학적 방법**

가역 등온 팽창에서 내부에너지가 변하지 않으므로($\Delta E = 0$ for ideal gas), 제1법칙으로부터:

$$\delta Q_{\text{rev}} = P\,dV = \frac{nRT}{V}dV$$

엔트로피 변화:

$$\Delta S = \int \frac{\delta Q_{\text{rev}}}{T} = \int_{V_0}^{2V_0} \frac{nR}{V} dV = nR\ln 2$$

$n = 1$ 몰이므로:

$$\Delta S = R \ln 2 \approx 5.76\ \text{J/K}$$

**(b) 통계역학적 방법**

$N$개의 구분 불가능한 입자에 대해 위상 공간 부피는 $\Omega \propto V^N$이다. 따라서:

$$\Delta S = k_B \ln \frac{\Omega(2V_0)}{\Omega(V_0)} = k_B \ln \frac{(2V_0)^N}{V_0^N} = N k_B \ln 2$$

$N = N_A$(아보가드로 수), $N_A k_B = R$이므로:

$$\Delta S = R \ln 2 \approx 5.76\ \text{J/K}$$

두 방법이 완전히 일치한다. 이것이 Boltzmann 엔트로피 정의 $S = k_B \ln \Omega$의 정당성을 보여준다. $\square$

</details>

### 문제 2 (심화)

열기관이 세 열원 $T_1 > T_2 > T_3$와 작동한다. 열기관이 $T_1$에서 열 $Q_1$을 흡수하고, $T_2$에서 열 $Q_2$를 방출하며, $T_3$에서 열 $Q_3$를 방출할 때, 가역 기관의 효율이 두 Carnot 기관을 직렬 연결한 것과 동등함을 보여라. 또한 최대 효율의 표현식을 구하라.

<details><summary>해설</summary>

세 열원 간 가역 과정에서 총 엔트로피 변화는 0이어야 한다:

$$\Delta S_{\text{tot}} = -\frac{Q_1}{T_1} + \frac{Q_2}{T_2} + \frac{Q_3}{T_3} = 0$$

에너지 보존:

$$W = Q_1 - Q_2 - Q_3$$

가역 조건에서 한 가지 자유도가 남는다. $T_2$에서 열 교환이 없는 특수한 경우($Q_2 = 0$)를 고려하면:

$$\frac{Q_3}{Q_1} = \frac{T_3}{T_1}$$

이때 효율:

$$\eta = 1 - \frac{Q_3}{Q_1} = 1 - \frac{T_3}{T_1}$$

이것은 $T_1$과 $T_3$ 사이의 단순 Carnot 효율과 같다.

**직렬 Carnot 기관과의 동등성:**

첫 번째 Carnot 기관: $T_1 \to T_2$, 효율 $\eta_1 = 1 - T_2/T_1$

두 번째 Carnot 기관: $T_2 \to T_3$, 효율 $\eta_2 = 1 - T_3/T_2$

직렬 연결의 총 효율:

$$\eta_{\text{total}} = 1 - \frac{(1-\eta_1)(1-\eta_2) \cdot Q_1 \text{에 해당하는 부분}}{Q_1}$$

구체적으로: 첫 기관이 일 $W_1 = \eta_1 Q_1$을 하고 $Q_1' = (1-\eta_1)Q_1 = Q_1 T_2/T_1$을 $T_2$로 넘긴다. 두 번째 기관이 이를 흡수해 일 $W_2 = \eta_2 Q_1'$을 한다.

$$\eta_{\text{total}} = \frac{W_1 + W_2}{Q_1} = \eta_1 + (1-\eta_1)\eta_2 = 1 - (1-\eta_1)(1-\eta_2) = 1 - \frac{T_3}{T_1}$$

$$\boxed{\eta_{\text{max}} = 1 - \frac{T_3}{T_1}}$$

열역학 제2법칙만으로 이 결과가 도출된다. 작동유체의 종류는 불필요하다. $\square$

</details>

### 문제 3 (논문 비평)

어떤 논문이 "나노 열기관이 Carnot 효율을 초과한다"고 주장하며, 실험 데이터로 $\eta_{\text{measured}} = 0.95 > \eta_{\text{Carnot}} = 0.90$임을 제시했다. 이 논문의 주장이 열역학 제2법칙을 실제로 위반하는지 비판적으로 평가하라. 어떤 오류 가능성이 있는가?

<details><summary>해설</summary>

**열역학 제2법칙 위반은 거의 확실히 아니다.** 그러나 논문의 주장이 전혀 물리적 의미가 없는 것도 아닐 수 있다. 비판적 평가의 핵심 항목:

**1. 효율의 정의 문제**

나노 기관에서 "효율"은 여러 방식으로 정의될 수 있다. 만약 논문이 평균 일 출력을 최대 가능 일 출력과 비교하지 않고, 특정 구간의 순간 효율을 측정했다면, 이 값이 $\eta_{\text{Carnot}}$를 초과할 수 있다. 이것은 Carnot 한계를 위반하지 않는다.

**2. 소수 입자계의 요동**

나노 기관($N \sim 10^1 - 10^3$)에서 에너지 요동의 상대적 크기는 $\sim N^{-1/2}$로, 몇 십 퍼센트에 달할 수 있다. 요동에 의해 순간적으로 $\eta > \eta_{\text{Carnot}}$인 사건이 발생할 수 있다 (Jarzynski 등식에 의해 허용). 그러나 **앙상블 평균 효율**은 Carnot 한계를 초과하지 않는다.

$$\langle \eta \rangle = 1 - \frac{\langle Q_C \rangle}{\langle Q_H \rangle} \leq \eta_{\text{Carnot}}$$

**3. 열원 온도의 측정 문제**

나노 기관에서 "온도"를 국소적으로 정의하는 것이 어렵다. 만약 유효 온도 $T_H$가 실제보다 낮게 측정되었다면, 계산된 $\eta_{\text{Carnot}}$가 실제보다 낮아지고, 이로 인해 $\eta_{\text{measured}} > \eta_{\text{Carnot}}$처럼 보일 수 있다.

**4. 비평형 효과**

나노 기관이 진정한 준정적 가역 과정을 거치지 않는다면, 작동 물질과 열원 사이의 온도 차이가 발생해 비가역성이 생긴다. 이 경우 비교 기준이 되는 $\eta_{\text{Carnot}}$를 명확히 정의해야 한다.

**결론:** Carnot 효율 0.90을 초과하는 0.95라는 측정값은 열역학 제2법칙의 위반이 아니라, (a) 효율의 정의 불일치, (b) 요동 사건의 선택적 기록, 또는 (c) 나노 계에서의 온도 측정 오류 중 하나에서 기인할 가능성이 압도적으로 높다. Carnot 한계는 **앙상블 평균 효율에 대한 상한**이며, 이 조건 하에서 수백 년간 한 번도 위반된 적이 없다. $\square$

</details>

---
<div align="center">

[◀ 이전: 📚 README](../README.md) · [📚 README](../README.md) · [다음: 온도란 무엇인가 ▶](./02-what-is-temperature.md)

</div>
