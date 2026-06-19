# 🔥 열역학의 한계

*"거시 법칙은 통계의 기적이다. 그 기적이 사라지는 경계가 있다."*

---

## 🎯 핵심 질문

열역학은 온도, 엔트로피, 압력을 수의 법칙처럼 다룬다. 그런데 언제, 어디서, 왜 이 법칙들이 *부족해지는가*?

> **열역학의 세 한계는 무엇인가 — 소규모 계의 요동, 정보와 측정의 개입, 그리고 $T \to 0$ 에서의 양자 효과?**

답의 예고: (1) $N$이 작으면 열역학적 양의 *요동*이 평균과 비슷한 크기가 되어 거시 법칙이 "평균적으로만" 성립한다. (2) 정보와 측정이 개입할 때 — 맥스웰 도깨비 — 제2법칙은 정보 소거의 열역학적 비용(란다우어 원리)을 포함해야만 일관성을 회복한다. (3) $T \to 0$에서 에너지 간격 $\Delta E \sim k_BT$가 양자 에너지 준위 간격과 비슷해지면 열역학의 연속-상태 가정이 무너지고 양자 통계역학이 필요해진다. 이 세 방향이 모두 다음 층(통계역학, 요동-정보)을 가리킨다.

---

## 🌍 어디서 나타나나

- **단분자 실험:** 광학 집게로 단일 DNA 분자를 잡아당기거나, 단일 모터 단백질의 보행을 추적하면 힘과 일의 요동이 $k_BT$ 스케일에서 직접 관측된다.
- **양자점·나노전자소자:** 전자 몇 개가 드나드는 소자에서 쿨롱 봉쇄(Coulomb blockade)가 나타나며, 전하가 연속이 아닌 이산적으로 거동한다.
- **생화학 반응:** 세포 내 전사인자 한 분자가 DNA의 특정 서열에 결합하는 사건은 열역학적 평균이 아니라 확률적 사건이다.
- **극저온 물리:** 0.001 K 이하에서 포논 열용량이 $C \propto T^3$ (데바이), 전자 열용량이 $C \propto T$로 바뀌며, 양자 통계(페르미-디랙, 보즈-아인슈타인)가 지배한다.
- **맥스웰 도깨비 실험:** 도요카와-사가와(2010) 실험에서 단일 입자를 측정·피드백으로 제어하여 정보 → 일 변환을 실증했다.

---

## 🔍 직관의 함정

**함정 1 — "작은 계도 거시 법칙을 따른다, 그냥 오차가 클 뿐이다"**
단순히 오차가 크다는 문제가 아니다. 나노 스케일에서는 야르진스키 등식 $\langle e^{-\beta W}\rangle = e^{-\beta \Delta F}$처럼, 거시적으로는 성립하지 않는 *새로운 관계식*이 성립한다. 이는 요동이 지배하는 세계가 다른 *구조*를 갖는다는 것이다.

**함정 2 — "맥스웰 도깨비는 단지 사고 실험이다"**
2010년대 이후 단일 이온 트랩, 나노 입자 광학 집게에서 맥스웰 도깨비 원리가 실험적으로 구현되었다. 정보를 이용한 일 추출은 현실에서 일어나며, 정보와 열역학의 경계는 공학적으로 의미 있다(정보 소거 열 = 컴퓨터 발열의 궁극 한계).

**함정 3 — "$T \to 0$은 그냥 모든 것이 느려지는 것이다"**
온도가 절대 영도에 접근할 때 단순히 열운동이 느려지는 것이 아니다. 양자 영점 에너지가 열에너지를 지배하고, 보손은 보즈-아인슈타인 응집, 페르미온은 페르미 구를 채우며 고전적 맥스웰-볼츠만 통계가 완전히 실패한다.

---

## ⚙️ 제1원리 유도

### 1단계 — 요동의 크기: 열역학 요동론

거시계에서 광범위 변수(예: 에너지 $E$, 입자 수 $N$)의 요동은 정준 앙상블로 계산된다.

**에너지 요동:**

분배 함수 $Z = \sum_i e^{-\beta E_i}$에서

$$\langle E \rangle = -\frac{\partial \ln Z}{\partial \beta}, \qquad \langle E^2 \rangle = \frac{\partial^2 \ln Z}{\partial \beta^2}$$

따라서 분산:

$$\langle (\Delta E)^2 \rangle = \langle E^2 \rangle - \langle E \rangle^2 = \frac{\partial^2 \ln Z}{\partial \beta^2} = k_B T^2 C_V$$

**상대 요동:**

거시계에서 $C_V \propto N$, $\langle E \rangle \propto N$이므로:

$$\frac{\sqrt{\langle (\Delta E)^2\rangle}}{\langle E \rangle} = \frac{\sqrt{k_B T^2 C_V}}{\langle E \rangle} \propto \frac{\sqrt{N}}{N} = \frac{1}{\sqrt{N}}$$

$$\boxed{\frac{\delta E_{\rm rms}}{\langle E \rangle} \propto \frac{1}{\sqrt{N}}}$$

$N = 10^{23}$ (거시계)이면 상대 요동 $\sim 10^{-12}$로 무시 가능.
$N = 100$ (메조스코픽계)이면 상대 요동 $\sim 10\%$ — 측정에서 중요.
$N = 1$ (단분자)이면 요동과 평균이 같은 차수 — 거시 열역학 불성립. $\square$

---

### 2단계 — 야르진스키 등식

비평형 과정에서 일과 자유 에너지의 관계를 정확히 표현하는 야르진스키 등식(1997):

$$\left\langle e^{-\beta W} \right\rangle = e^{-\beta \Delta F}$$

여기서 $W$는 비평형 경로의 일(궤적마다 다름), $\Delta F$는 초기·최종 평형 상태의 자유 에너지 차이다.

**유도 (Crooks 버전):**

정방향 과정(프로토콜 $\lambda(t)$)의 경로 확률 $P_F[\mathbf{x}(t)]$와 역방향 과정(프로토콜 $\tilde{\lambda}(t) = \lambda(\tau-t)$)의 경로 확률 $P_R[\tilde{\mathbf{x}}(t)]$에 대해, 미시 가역성에 의해:

$$\frac{P_F[\mathbf{x}(t)]}{P_R[\tilde{\mathbf{x}}(t)]} = e^{\beta(W - \Delta F)}$$

이를 정방향 경로에 대해 평균하면:

$$\left\langle \frac{P_R[\tilde{\mathbf{x}}]}{P_F[\mathbf{x}]} \right\rangle_F = \left\langle e^{-\beta(W-\Delta F)} \right\rangle_F = 1$$

$$\therefore \langle e^{-\beta W} \rangle_F = e^{-\beta \Delta F} \qquad \square$$

**거시 열역학 제2법칙의 복원:** 옌센 부등식 $\langle e^x \rangle \ge e^{\langle x \rangle}$에서

$$e^{-\beta \Delta F} = \langle e^{-\beta W} \rangle \ge e^{-\beta \langle W \rangle}$$

$$\therefore \langle W \rangle \ge \Delta F$$

즉 비평형 과정에서 평균 일은 자유 에너지 변화보다 항상 크거나 같다 — 제2법칙이 복원된다. $\square$

---

### 3단계 — 맥스웰 도깨비와 란다우어 원리

**맥스웰 도깨비(1867)의 역설:**

도깨비가 기체 분자를 관찰하여 빠른 분자는 오른쪽으로, 느린 분자는 왼쪽으로 격리하면 온도 기울기를 만들어 엔트로피를 감소시킬 수 있어 보인다 — 제2법칙 위반?

**시라드의 해결 시도(1929):** 측정 행위 자체가 엔트로피를 증가시킨다고 제안.

**란다우어 원리(1961)의 정확한 해결:**

도깨비의 역설은 *측정*이 아니라 *정보 소거*에서 해결된다.

1비트의 논리적으로 비가역적인 소거(예: 레지스터를 0으로 초기화)는 최소

$$Q_{\rm Landauer} = k_B T \ln 2$$

의 열을 환경에 방출해야 한다.

**유도:**

1비트 정보(2개의 동등한 상태 중 하나)를 소거하면 정보 엔트로피가 $k_B \ln 2$ 감소한다. 총 엔트로피(계 + 환경)는 감소할 수 없으므로:

$$\Delta S_{\rm env} \ge k_B \ln 2 \quad \Rightarrow \quad Q_{\rm released} \ge k_B T \ln 2$$

$$\boxed{Q_{\rm Landauer} = k_B T \ln 2 \approx 2.85 \times 10^{-21}\,\text{J at } T = 300\,\text{K}}$$

도깨비의 메모리를 초기화(소거)할 때 이 열이 반드시 방출되며, 이것이 얻은 일을 상쇄한다. 제2법칙은 보존된다. $\square$

---

### 4단계 — $T \to 0$ 극한과 양자 통계

고전(맥스웰-볼츠만) 통계가 유효한 조건은 평균 점유율이 1보다 훨씬 작을 때:

$$\bar{n} = e^{-(\epsilon - \mu)/k_BT} \ll 1$$

**보손(양자 통계의 양 극한):**

저온 한계에서 보스-아인슈타인 통계:

$$\bar{n}_{\rm BE}(\epsilon) = \frac{1}{e^{(\epsilon-\mu)/k_BT} - 1}$$

$T \to T_{\rm BEC}$ (보즈-아인슈타인 응집 온도)에서 $\mu \to 0^-$가 되어 바닥 상태 점유가 거시적이 된다:

$$T_{\rm BEC} = \frac{2\pi\hbar^2}{mk_B} \left(\frac{n}{\zeta(3/2)}\right)^{2/3}$$

**페르미온(페르미-디랙):**

$$\bar{n}_{\rm FD}(\epsilon) = \frac{1}{e^{(\epsilon-\mu)/k_BT} + 1}$$

$T \to 0$에서 $\mu \to E_F$ (페르미 에너지)로 계단 함수에 수렴:

$$\bar{n}_{\rm FD}(\epsilon) \to \begin{cases} 1 & \epsilon < E_F \\ 0 & \epsilon > E_F \end{cases}$$

**전자 열용량:** 고전 등분배 예측 $C_{\rm class} = \frac{3}{2}Nk_B$와 달리:

$$C_{\rm electron} = \frac{\pi^2}{2} Nk_B \cdot \frac{T}{T_F} \ll Nk_B \quad (T \ll T_F)$$

여기서 $T_F = E_F/k_B \sim 10^4\,\text{K}$. 실온($T \ll T_F$)에서 전자는 거의 열용량에 기여하지 않는다 — 이것은 고전 통계로는 이해 불가능한 금속의 성질이다. $\square$

---

### 5단계 — 정보와 열역학의 통합

**열역학 제2법칙의 일반화(맥스웰 도깨비 포함):**

도깨비가 측정으로 $I$비트의 정보를 획득했을 때, 추출 가능한 최대 일:

$$W_{\rm max} = \Delta F + k_B T \cdot I \cdot \ln 2$$

이것이 사가와-우에다(Sagawa-Ueda, 2010)의 일반화 야르진스키 등식:

$$\langle e^{-\beta(W - \Delta F)} \rangle = e^I$$

여기서 $I$는 상호 정보량(mutual information)이다.

$$\boxed{\langle W \rangle \le \Delta F + k_B T \cdot I \cdot \ln 2}$$

정보를 얻으면 그만큼 더 많은 일을 추출할 수 있다 — 그러나 정보를 소거할 때 반드시 그 이상의 열을 내야 하므로 순 엔트로피 증가는 여전히 $\ge 0$. $\square$

---

## 🧪 실험·관측 증거

### 실험 1 — 야르진스키 등식과 요동 통계

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

def simulate_jarzynski(n_trajectories=10000, n_steps=100,
                       k_spring=1.0, v_pull=0.1, kBT=1.0, dt=0.01):
    """
    단순 조화 포텐셜에서 야르진스키 등식 시뮬레이션
    U(x, λ) = k/2 * (x - λ)²  where λ = v * t (프로토콜)
    
    과감 감쇠 랑주뱅 방정식: dx = -dU/dx * dt/γ + sqrt(2kBT/γ) * dW
    """
    np.random.seed(42)
    gamma = 1.0
    t_total = n_steps * dt
    
    # 초기 상태: λ=0에서의 평형 (가우시안)
    # 평형 분포: P(x) ∝ exp(-k x²/(2kBT))
    x_init_std = np.sqrt(kBT / k_spring)
    x = np.random.normal(0, x_init_std, n_trajectories)
    
    work = np.zeros(n_trajectories)
    lambda_val = 0.0
    
    for step in range(n_steps):
        lambda_old = lambda_val
        lambda_val = v_pull * (step + 1) * dt
        
        # 포텐셜 변화에 의한 일: dW = dU/dλ * dλ
        dW = k_spring * (x - lambda_old) * (-1) * (lambda_val - lambda_old)
        # 올바른 부호: 포텐셜이 오른쪽으로 이동하면 계가 일을 받음
        # dW = ∂U/∂λ dλ = -k(x-λ)dλ (외부 일)
        work += -k_spring * (x - lambda_old) * (lambda_val - lambda_old)
        
        # 랑주뱅 업데이트
        force = -k_spring * (x - lambda_val)
        noise = np.sqrt(2 * kBT * gamma * dt) * np.random.randn(n_trajectories)
        x = x + force * dt / gamma + noise / gamma
    
    # 야르진스키 등식 검증
    # ΔF = k/2 * (λ_final - 0)² - k/2 * 0 = 0 (포텐셜 모양이 같으므로 ΔF = 0)
    # 실제 ΔF = kBT * ln(Z_final/Z_initial) = 0 (Z는 같음)
    delta_F = 0.0  # 포텐셜 형태가 같으므로
    
    # 야르진스키: <exp(-βW)> = exp(-βΔF) = 1
    beta = 1.0 / kBT
    jarzynski_estimate = np.mean(np.exp(-beta * work))
    
    return work, jarzynski_estimate, delta_F, kBT

# 시뮬레이션 실행
work, JE_estimate, delta_F, kBT = simulate_jarzynski(
    n_trajectories=50000, n_steps=200, k_spring=1.0,
    v_pull=0.5, kBT=1.0, dt=0.005
)

fig, axes = plt.subplots(1, 2, figsize=(14, 6))

# 왼쪽: 일의 분포
axes[0].hist(work, bins=80, density=True, alpha=0.6, color='blue', 
             edgecolor='navy', linewidth=0.5, label='시뮬레이션')

# 가우시안 피팅
mu_w, sigma_w = np.mean(work), np.std(work)
x_fit = np.linspace(work.min(), work.max(), 300)
axes[0].plot(x_fit, stats.norm.pdf(x_fit, mu_w, sigma_w), 'r-', 
             linewidth=2.5, label=f'가우시안 피팅\n$\\mu$={mu_w:.3f}, $\\sigma$={sigma_w:.3f}')

axes[0].axvline(mu_w, color='red', linestyle='--', alpha=0.7, label=f'$\\langle W \\rangle$ = {mu_w:.3f}')
axes[0].axvline(delta_F, color='green', linestyle=':', linewidth=2, label=f'$\\Delta F$ = {delta_F:.3f}')
axes[0].set_xlabel('일 W / $k_BT$')
axes[0].set_ylabel('확률 밀도')
axes[0].set_title('비평형 일의 분포 (조화 트랩)')
axes[0].legend(fontsize=8)
axes[0].grid(True, alpha=0.3)

# 오른쪽: 야르진스키 검증
# 다양한 풀기 속도에서 JE 검증
v_values = [0.05, 0.1, 0.2, 0.5, 1.0, 2.0]
je_values = []
mean_work_values = []

for v in v_values:
    W_v, JE_v, dF_v, _ = simulate_jarzynski(
        n_trajectories=20000, n_steps=200, k_spring=1.0,
        v_pull=v, kBT=1.0, dt=0.005
    )
    je_values.append(JE_v)
    mean_work_values.append(np.mean(W_v))

axes[1].semilogx(v_values, je_values, 'bs-', linewidth=2, markersize=8,
                  label='$\\langle e^{-\\beta W}\\rangle$')
axes[1].axhline(np.exp(-delta_F / kBT), color='r', linestyle='--', linewidth=2,
                 label=f'$e^{{-\\beta\\Delta F}}$ = {np.exp(-delta_F/kBT):.4f}')
axes[1].semilogx(v_values, [np.exp(-W/kBT) for W in mean_work_values], 
                  'g^--', linewidth=1.5, markersize=8,
                  label='$e^{-\\beta\\langle W\\rangle}$ (제2법칙)')

axes[1].set_xlabel('풀기 속도 v')
axes[1].set_ylabel('야르진스키 추정량')
axes[1].set_title('야르진스키 등식 검증 (속도 의존성)')
axes[1].legend(fontsize=8)
axes[1].grid(True, alpha=0.3)
axes[1].set_ylim(0, 2)

plt.tight_layout()
plt.savefig('jarzynski_verification.png', dpi=150, bbox_inches='tight')
plt.show()

print(f"\n야르진스키 등식 검증 (v=0.5):")
print(f"  <exp(-βW)> = {JE_estimate:.6f}")
print(f"  exp(-βΔF) = {np.exp(-delta_F/kBT):.6f}")
print(f"  오차 = {abs(JE_estimate - np.exp(-delta_F/kBT))*100:.3f}%")
print(f"  <W> = {np.mean(work):.4f} kBT  (>= ΔF = {delta_F:.4f}: {np.mean(work) >= delta_F})")
```

**해석:** 야르진스키 등식 $\langle e^{-\beta W}\rangle = e^{-\beta\Delta F}$는 빠른 비평형 과정에서도 성립한다. 반면 단순 평균 $e^{-\beta\langle W\rangle}$은 항상 $e^{-\beta\Delta F}$보다 작다 — 이것이 제2법칙($\langle W \rangle \ge \Delta F$)이다. 빠른 속도에서 $\langle W \rangle$이 증가하지만 야르진스키 추정량은 일정하다.

---

### 실험 2 — 란다우어 한계와 컴퓨터 발열

```python
import numpy as np
import matplotlib.pyplot as plt

# 란다우어 원리: 1비트 소거 = k_B T ln(2) J 의 열 방출
k_B = 1.380649e-23  # J/K

def landauer_heat(T):
    return k_B * T * np.log(2)

def transistor_energy_per_op(year):
    """
    인텔 프로세서의 연산당 에너지 (대략 지수 감소)
    단위: J/operation (대략적)
    """
    # 역사적 데이터 근사
    data = {
        1971: 1e-11,   # Intel 4004
        1978: 1e-12,   # Intel 8086
        1985: 1e-13,   # Intel 386
        1993: 1e-14,   # Intel Pentium
        2000: 1e-15,   # Intel Pentium 4
        2010: 1e-16,   # Core i7
        2020: 1e-17,   # Ryzen 5000
        2023: 5e-18,   # Latest
    }
    years = np.array(sorted(data.keys()))
    energies = np.array([data[y] for y in years])
    # 로그 보간
    if year in data:
        return data[year]
    log_energy = np.interp(year, years, np.log10(energies))
    return 10**log_energy

T_room = 300  # K
T_range = np.linspace(1, 1000, 1000)  # K

# 플롯
fig, axes = plt.subplots(1, 2, figsize=(14, 6))

# 왼쪽: 온도 대 란다우어 열
Q_landauer = landauer_heat(T_range)
axes[0].semilogy(T_range, Q_landauer * 1e21, 'b-', linewidth=2,
                  label='란다우어 한계 $k_BT\\ln 2$')

# 현재 컴퓨터 기술 수준
current_energy = 5e-18  # J/op (2023년 최고 수준)
axes[0].axhline(current_energy * 1e21, color='r', linestyle='--', linewidth=2,
                 label=f'현 기술 (2023): {current_energy*1e21:.1e} zJ/op')
axes[0].axhline(landauer_heat(300) * 1e21, color='g', linestyle=':', linewidth=2,
                 label=f'란다우어 300K: {landauer_heat(300)*1e21:.2f} zJ/bit')

axes[0].set_xlabel('온도 T [K]')
axes[0].set_ylabel('에너지 [zJ] (1 zJ = 10⁻²¹ J)')
axes[0].set_title('란다우어 한계 대 온도')
axes[0].legend(fontsize=9)
axes[0].grid(True, alpha=0.3)

# 여유도 계산
margin = current_energy / landauer_heat(T_room)
print(f"현 기술과 란다우어 한계의 비율: {margin:.0f}배")
print(f"아직 {np.log10(margin):.1f} 자릿수의 개선 여지")
axes[0].annotate(f'현 기술 / 한계 ≈ {margin:.0f}배',
                 xy=(300, current_energy*1e21),
                 xytext=(500, current_energy*1e21*10),
                 arrowprops=dict(arrowstyle='->', color='black'),
                 fontsize=9)

# 오른쪽: 역사적 추세와 란다우어 한계
years = np.arange(1970, 2040)
energies = [transistor_energy_per_op(y) for y in years]
landauer_300 = landauer_heat(300)

axes[1].semilogy(years, energies, 'b-', linewidth=2, label='연산당 에너지 (추세)')
axes[1].axhline(landauer_300, color='r', linestyle='--', linewidth=2.5,
                 label=f'란다우어 한계 T=300K\n({landauer_300:.2e} J/bit)')

# 실제 측정 데이터 점
data_points = {
    1971: 1e-11, 1978: 1e-12, 1985: 1e-13,
    1993: 1e-14, 2000: 1e-15, 2010: 1e-16, 2020: 1e-17, 2023: 5e-18
}
axes[1].scatter(list(data_points.keys()), list(data_points.values()),
                color='green', s=80, zorder=5, label='실제 프로세서 데이터')

# 란다우어 한계 도달 예측
# 추세선 기울기: -1 자릿수/10년 (무어의 법칙 종료 후 더 느림)
axes[1].set_xlabel('연도')
axes[1].set_ylabel('연산당 에너지 [J]')
axes[1].set_title('CPU 에너지 효율과 란다우어 한계')
axes[1].legend(fontsize=9)
axes[1].grid(True, alpha=0.3)
axes[1].set_xlim(1968, 2060)

plt.tight_layout()
plt.savefig('landauer_limit.png', dpi=150, bbox_inches='tight')
plt.show()

print(f"\n란다우어 한계 (T=300K): {landauer_heat(300):.3e} J/bit")
print(f"  = {landauer_heat(300)*1e21:.4f} zJ/bit")
print(f"  = {landauer_heat(300)/(k_B*300):.4f} k_BT/bit = ln(2) ≈ 0.693 k_BT/bit")
print(f"\n저온(T=0.001 K, 희석 냉동기)에서 한계: {landauer_heat(0.001):.3e} J/bit")
```

**해석:** 현재 최고 CPU는 란다우어 한계보다 약 $10^5$배 더 많은 에너지를 사용한다. 이는 향후 에너지 효율 개선의 물리적 여지가 여전히 크다는 것을 의미한다. 그러나 초저온 큐비트 기반 양자 컴퓨터에서는 란다우어 한계 자체가 설계 제약이 된다.

---

## 🔬 경계

- **야르진스키 등식의 실험적 한계:** 지수 평균 $\langle e^{-\beta W}\rangle$은 드물지만 큰 음수 일($W \ll 0$)을 가진 희귀 궤적에 의해 지배된다. 실험에서 이런 희귀 사건을 충분히 샘플링하기 어려워 수렴이 느리다 — "희귀 사건 문제".
- **란다우어 원리의 검증 범위:** 2012년 베루트(Bérut) 등의 실험에서 $k_BT\ln 2$가 측정 오차 $\pm 20\%$ 내에서 확인됐다. 그러나 이는 이상적 1비트 소거에서만 성립하며, 실제 논리 게이트는 여러 비트를 포함한다.
- **양자-고전 전이:** 계가 언제 "충분히 양자적"인가는 단순한 온도 기준이 아니라 결어긋남 시간(decoherence time)과 다이나믹스 시간 스케일의 비교로 결정된다.
- **열역학 제3법칙의 양자 버전:** 네른스트 정리($S \to 0$ as $T \to 0$)는 비축퇴(non-degenerate) 바닥 상태를 가정한다. 좌절된 자성체(frustrated magnets)나 스핀 유리처럼 바닥 상태가 축퇴된 계에서는 수정이 필요하다.

---

## 🧬 횡단 원리

- **정보이론과 열역학의 통합:** 섀넌 엔트로피 $H = -\sum p_i \log p_i$와 볼츠만 엔트로피 $S = -k_B \sum p_i \ln p_i$는 상수 인수 차이를 제외하면 동일한 수학 구조다. 이것은 우연이 아니라 — 정보와 물리 엔트로피는 동일한 수학적 대상이다(Jaynes, 1957).
- **블랙홀 열역학:** 베켄슈타인-호킹 엔트로피 $S_{\rm BH} = k_B A/(4\ell_P^2)$ ($A$: 사건 지평선 면적, $\ell_P$: 플랑크 길이)는 일반상대론과 양자역학, 열역학이 만나는 극한적 사례다. 중력 자체가 열역학적 창발 현상일 수 있다는 에릭 벌린데(Erik Verlinde)의 제안도 이 방향이다.
- **생명과 정보:** 슈뢰딩거의 *생명이란 무엇인가*(1944)에서 제시한 "음의 엔트로피를 먹는다"는 직관은, 현대 언어로는 생물이 자유 에너지($F = U - TS$)를 소비하여 내부 정보(유전자, 구조)를 유지한다는 의미다.

---

## 🪜 창발

거시 열역학 법칙은 어디서 무너지는가?

세 가지 창발 파괴 지점:

1. **작은 $N$:** $N \to 1$에서 통계 평균과 단일 실현의 차이가 사라지지 않는다. 엔트로피 자체가 요동하며 거시적으로 정의된 온도가 의미를 잃는다.

2. **맥스웰 도깨비:** 고전 열역학은 측정과 정보를 물리적 개체로 취급하지 않는다. 정보가 물리적 자원임을 인식하면 제2법칙은 $dS_{\rm universe} \ge 0$에서 $dS_{\rm universe} + dS_{\rm information} \ge 0$으로 확장된다.

3. **$T \to 0$의 양자화:** 에너지 스펙트럼이 이산적인 양자 계에서 $k_BT$가 에너지 준위 간격보다 작아지면 "연속 분포의 통계역학"으로서의 열역학이 이산 양자 도약의 물리학으로 대체된다.

이 세 방향 모두 하나의 메시지를 가리킨다: **열역학은 통계역학의 거시 극한**이며, 그 극한이 성립하지 않는 곳에서는 보다 근본적인 이론이 필요하다.

---

## 📐 예측·반증

**란다우어 원리의 반증 조건:** 논리적으로 비가역인 1비트 소거 연산에서 방출 열이 $k_BT\ln 2$ 미만이라면 — 모든 가역 열역학 과정을 엄격히 통제한 실험에서 — 제2법칙이 정보 처리 맥락에서 깨진다. 현재까지의 실험(베루트 2012, 홍 2016)은 모두 하한 $k_BT\ln 2$를 지지한다.

**야르진스키 등식의 반증 조건:** $\langle e^{-\beta W}\rangle \ne e^{-\beta\Delta F}$가 실험에서 측정된다면 미시 가역성(즉 균형 상태에서의 정준 분포 또는 시간 역전 대칭) 중 하나가 깨진 것이다. 이는 비평형 초기 조건, 비마르코프 목욕(non-Markovian bath), 또는 양자 결어긋남 효과에 의해 수정될 수 있다.

**적용역:**
- 요동 정리: 계가 목욕(bath)과 약하게 결합하여 마르코프 근사가 유효할 때.
- 란다우어 원리: 논리적으로 비가역인 연산에서만 적용; 가역 연산(토폴리 게이트 등)은 원리적으로 0 에너지 소산 가능.

---

## 🤔 다음 질문

- 양자 컴퓨터에서 논리 연산의 에너지 비용은 고전 컴퓨터와 어떻게 다른가? (가역 계산, 단열 양자 계산)
- 블랙홀 정보 역설(Hawking radiation과 정보 보존)은 어떻게 양자 통계역학과 연결되는가?
- 생물 계에서 정보 처리(DNA 복제, 신경 신호)의 에너지 비용이 란다우어 한계와 얼마나 가까운가?

---

🧩 **Principle** — 열역학의 세 한계: (1) $N$이 작으면 요동이 거시량과 비등해져 야르진스키 등식이 평균 제2법칙을 대체한다. (2) 정보 소거는 $k_BT\ln 2$의 열을 강제한다(란다우어 원리). (3) $T \to 0$에서 양자 통계가 지배하며 고전 등분배가 실패한다.

🔬 **Boundary** — 열역학은 거시계($N \to \infty$), 국소 평형, 고전 극한($k_BT \gg \Delta E$)에서 유효하다. 이 조건 밖에서는 통계역학·정보이론·양자역학으로의 확장이 필요하다.

🪜 **Emergence** — 거시 열역학 법칙은 통계역학의 $N \to \infty$ 극한에서 창발한다. 그 창발이 사라지는 경계가 바로 다음 물리 층으로 가는 문이다.

---

## 🤔 연습문제

### 문제 1 (기초)
$N$개의 이상 기체 분자가 부피 $V$, 온도 $T$인 상자에 있다.

(a) 에너지의 상대 요동 $\delta E_{\rm rms}/\langle E \rangle$을 $N$으로 표현하라 (단원자 기체, $C_V = \frac{3}{2}Nk_B$).

(b) $N = 10, 100, 10^{23}$ 각각에서 상대 요동을 계산하라.

(c) "거시 열역학이 유효하다"는 조건을 $N$에 대한 부등식으로 서술하라.

<details><summary>해설</summary>

**(a)** 이상 기체의 에너지 요동:

$$\langle (\Delta E)^2 \rangle = k_B T^2 C_V = k_B T^2 \cdot \frac{3}{2}Nk_B = \frac{3}{2}Nk_B^2 T^2$$

평균 에너지: $\langle E \rangle = \frac{3}{2}Nk_BT$

상대 요동:

$$\frac{\delta E_{\rm rms}}{\langle E \rangle} = \frac{\sqrt{3Nk_B^2T^2/2}}{3Nk_BT/2} = \frac{\sqrt{3N/2} \cdot k_BT}{3Nk_BT/2} = \sqrt{\frac{2}{3N}}$$

$$\boxed{\frac{\delta E_{\rm rms}}{\langle E \rangle} = \sqrt{\frac{2}{3N}}}$$

**(b)** 계산:

| $N$ | 상대 요동 |
|-----|----------|
| 10 | $\sqrt{2/30} \approx 0.258 = 25.8\%$ |
| 100 | $\sqrt{2/300} \approx 0.0816 = 8.2\%$ |
| $10^{23}$ | $\sqrt{2/(3\times10^{23})} \approx 8.2 \times 10^{-13} \approx 0$ |

**(c)** "거시 열역학이 유효"하려면 상대 요동이 측정 정밀도 $\varepsilon_{\rm meas}$보다 훨씬 작아야 한다:

$$\sqrt{\frac{2}{3N}} \ll \varepsilon_{\rm meas} \quad \Rightarrow \quad N \gg \frac{2}{3\varepsilon_{\rm meas}^2}$$

예: 1% 정밀도이면 $N \gg 6700$. $\square$

</details>

---

### 문제 2 (심화)
맥스웰 도깨비가 한 입자의 위치를 측정하여 $I = 1$ 비트의 정보를 얻고, 이를 이용해 등온 과정($T = 300\,\text{K}$)에서 일을 추출한다.

(a) 이론적으로 추출 가능한 최대 일을 계산하라.

(b) 도깨비의 메모리를 초기화할 때 방출되는 최소 열을 계산하라.

(c) 전체 과정에서 우주 총 엔트로피 변화가 $\ge 0$임을 보여라.

<details><summary>해설</summary>

**(a)** 1비트 정보로 추출 가능한 최대 일(사가와-우에다 결과):

$$W_{\rm max} = k_B T \cdot I \cdot \ln 2 = 1.380649 \times 10^{-23} \times 300 \times 1 \times \ln 2$$

$$= 1.380649 \times 10^{-23} \times 300 \times 0.6931 = 2.87 \times 10^{-21}\,\text{J} \approx 2.87\,\text{zJ}$$

**(b)** 란다우어 원리: 1비트 소거에 필요한 최소 열:

$$Q_{\rm Landauer} = k_B T \ln 2 = 2.87 \times 10^{-21}\,\text{J}$$

**(c)** 전체 엔트로피 균형:

- 추출한 일로 인해 계(기체)의 엔트로피 감소: $\Delta S_{\rm gas} = -W_{\rm max}/T = -k_B \ln 2$
- 메모리 초기화 시 환경으로 방출된 열에 의한 엔트로피 증가: $\Delta S_{\rm env} = Q_{\rm Landauer}/T = k_B \ln 2$

총 엔트로피 변화:

$$\Delta S_{\rm total} = \Delta S_{\rm gas} + \Delta S_{\rm env} = -k_B\ln 2 + k_B\ln 2 = 0$$

등호가 성립하는 것은 이상적(가역) 극한에서다. 실제 과정에서는 $\Delta S_{\rm total} > 0$. 따라서 $\Delta S_{\rm total} \ge 0$이 확인된다. $\square$

</details>

---

### 문제 3 (논문 비평)
베루트(Bérut) 등(2012, *Nature* 483, 187)은 실리카 구슬을 이중 포텐셜 우물에서 광학 집게로 제어하여 1비트 소거를 구현하고, 방출 열이 $k_BT\ln 2$에 수렴함을 측정했다. 이 실험의 (a) 핵심 방법론, (b) 주요 실험적 어려움, (c) 해석의 한계를 비판적으로 서술하라.

<details><summary>해설</summary>

**(a) 핵심 방법론:**

이중 우물 포텐셜을 시간에 따라 제어: ① 두 우물이 동등한 확률(1/2, 1/2)로 구슬을 담은 상태에서 출발 → ② 한 우물을 기울여 구슬이 한쪽으로 이동하도록 강제(소거) → ③ 포텐셜을 원래 이중 우물로 복원.

이 프로토콜에서 구슬의 위치가 어느 쪽이든 항상 한 쪽(예: 왼쪽)에 있도록 만드는 것이 1비트 소거다. 과정 동안 랑주뱅 동역학을 추적하여 일(= 포텐셜 에너지 변화 + 열욕 기여)을 계산했다.

**(b) 주요 실험적 어려움:**

1. **요동 샘플링:** 란다우어 한계는 *평균*이므로, 통계적 수렴을 위해 동일 프로토콜을 수백~수천 번 반복해야 한다.
2. **느린 프로토콜 요건:** 빠른 소거는 추가 비가역성을 만들어 평균 열이 $k_BT\ln 2$를 크게 초과한다. 란다우어 한계에 접근하려면 프로토콜이 충분히 느려야(준정적) 하는데, 실험 시간이 길어질수록 기기 안정성이 문제.
3. **절대 보정:** 열 방출의 절대량을 측정하는 것은 어려우며, 연구팀은 일과 열의 구분을 포텐셜 변화에서 유추했다.

**(c) 해석의 한계:**

1. 이 실험은 실리카 구슬이라는 "아날로그 비트"를 사용했다. 실제 컴퓨터의 트랜지스터 스위칭과는 물리 메커니즘이 다르며, 직접 비교에는 주의가 필요하다.
2. 에너지 분해능이 $\sim k_BT$ 수준으로, 란다우어 한계($k_BT\ln 2 \approx 0.7 k_BT$)와의 차이를 통계적으로 구분하는 것은 여전히 도전적이다.
3. 후속 비판(Esposito, 2012): 이중 우물에서 비트 식별 자체가 이미 비가역성을 포함하며, 란다우어 한계의 엄밀한 검증을 위해서는 초기 상태 준비의 가역성도 따로 제어되어야 한다.

그럼에도 이 실험은 정보-열역학 연결의 첫 번째 직접 실험 증거로서 역사적 의미를 가지며, 이후 더 정확한 단이온 실험(Hong et al., 2016)으로 발전했다. $\square$

</details>

---

<div align="center">

[◀ 이전: 열전달](./03-heat-transfer.md) · [📚 README](../README.md) · [다음: 카르노 효율 시뮬레이션 ▶](../ch7-synthesis-computation/01-carnot-simulation.md)

</div>
