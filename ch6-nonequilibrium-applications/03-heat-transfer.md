# 🔥 열전달

*"모든 것은 결국 평형을 향해 열을 흘린다. 그 세 가지 경로가 우주의 거시 구조를 결정한다."*

---

## 🎯 핵심 질문

열은 왜, 얼마나 빠르게, 어떤 경로로 이동하는가?

> **열전도·대류·복사의 각 메커니즘을 제1원리에서 유도하라. 그리고 흑체복사의 거시 법칙이 왜 고전 물리학으로 설명되지 않는가?**

답의 예고: 전도는 푸리에 법칙 $\mathbf{q} = -k\nabla T$로 기술되며, 이는 포논·전자의 확산으로부터 창발한다. 복사는 슈테판-볼츠만 법칙 $j = \sigma T^4$로 표현되는데, 이 $T^4$ 의존성은 고전 통계로 설명되지 않으며 플랑크의 양자 가설을 촉발했다 — 즉 열역학의 거시 법칙이 자신의 미시 설명이 불완전함을 스스로 드러내는 사례다.

---

## 🌍 어디서 나타나나

- **건물 단열:** 열전도가 벽을 통해 에너지를 소산시키므로 건축 설계의 핵심 인자.
- **CPU 냉각:** 반도체 소자의 발열 밀도가 증가함에 따라 방열판·히트파이프 설계가 성능을 결정.
- **태양에너지:** 태양은 흑체에 가까운 5778 K 복사원으로, 지구 에너지 수지의 입력.
- **지구 기후:** 온실 효과는 대기가 적외선 복사를 재흡수함으로써 지표 온도를 높이는 복사 열전달 현상.
- **우주 망원경:** 우주 진공에서 복사가 유일한 열교환 수단이므로, 제임스 웹 우주망원경의 차폐막이 6겹인 것은 슈테판-볼츠만 법칙의 직접 응용.

---

## 🔍 직관의 함정

**함정 1 — "열전도는 직관적으로 당연하다"**
$q \propto \nabla T$는 왜 성립하는가? 분자들의 평균 자유 경로가 온도 기울기의 스케일보다 훨씬 짧을 때 국소 평형이 유지되고 선형 응답이 작동한다. 열전도도 $k$는 비열, 밀도, 분자 속도, 평균 자유 경로의 복합 결과다 — 단순한 현상이 아니다.

**함정 2 — "복사는 표면에서만 일어난다"**
기체 매질(대기, 화염)에서 복사는 부피 전체에서 방출·흡수된다. 복사 수송 방정식(RTE)은 방향·주파수·위치에 의존하는 강도장(intensity field)으로 기술된다.

**함정 3 — "흑체복사의 $T^4$ 법칙은 고전 통계역학으로 유도할 수 있다"**
불행히도 그렇지 않다. 레일리-진스(Rayleigh-Jeans) 법칙은 고주파에서 발산(자외선 파탄, ultraviolet catastrophe)하며, $T^4$ 전체 복사 강도는 고전적으로는 무한대가 된다. 이것이 플랑크가 $E = h\nu$ 양자화를 도입하게 된 역사적 동기다.

---

## ⚙️ 제1원리 유도

### 1단계 — 푸리에 열전도 법칙의 운동론적 유도

기체에서 열전도도를 분자 운동론으로부터 유도한다.

$x$-방향으로 온도 기울기 $dT/dx$가 있다고 하자. 한 쪽에서 분자들이 충돌 없이 이동하는 평균 자유 경로 $\ell$만큼 오가면서 에너지를 운반한다.

평균 자유 경로 $\ell$ 거리에서 오는 분자의 온도: $T(x \pm \ell)$

단위 시간, 단위 면적당 $+x$ 방향으로의 에너지 흐름(단원자 이상기체):

$$q_+ = \frac{1}{6} n \bar{v} \cdot C_v (T - \ell \,dT/dx)$$
$$q_- = \frac{1}{6} n \bar{v} \cdot C_v (T + \ell \,dT/dx)$$

여기서 $\frac{1}{6}$은 6방향 중 한 방향의 기여, $\bar{v} = \sqrt{8k_BT/(\pi m)}$은 평균 속력이다.

순 열 흐름:

$$q = q_+ - q_- = -\frac{1}{3} n \bar{v} C_v \ell \frac{dT}{dx}$$

따라서 열전도도:

$$k = \frac{1}{3} \rho c_v \bar{v} \ell = \frac{1}{3} \rho c_v \bar{v} \cdot \frac{1}{n\sigma_{\rm coll}}$$

$$\boxed{\mathbf{q} = -k\nabla T, \qquad k = \frac{1}{3}\rho c_v \bar{v} \ell}$$

이상기체에서 $k \propto \sqrt{T}$ ($\bar{v} \propto \sqrt{T}$, $\ell \propto 1/(n) \propto T/P$ → 압력 무관). $\square$

---

### 2단계 — 열확산 방정식

에너지 보존(열원 없는 경우):

$$\rho c_p \frac{\partial T}{\partial t} = -\nabla \cdot \mathbf{q} = \nabla \cdot (k \nabla T)$$

$k$가 공간에 무관하면:

$$\frac{\partial T}{\partial t} = \alpha \nabla^2 T, \qquad \alpha = \frac{k}{\rho c_p}$$

$$\boxed{\frac{\partial T}{\partial t} = \alpha \nabla^2 T}$$

여기서 $\alpha\,[\text{m}^2/\text{s}]$는 **열확산율**(thermal diffusivity)이다. 이 방정식은 가우시안 해를 가지며, 온도 분포가 $\sqrt{\alpha t}$ 스케일로 퍼져 나간다. $\square$

---

### 3단계 — 흑체복사와 슈테판-볼츠만 법칙

**복사 에너지 밀도의 모드 계수:**

전자기 복사의 주파수 $\nu$에서 $\nu + d\nu$ 사이의 모드 수(3D 공동 부피 $V$ 기준):

$$g(\nu)d\nu = \frac{8\pi V \nu^2}{c^3} d\nu$$

**고전 통계(레일리-진스):** 각 모드에 에너지 $k_BT$ 배분(등분배 정리):

$$u_{\rm RJ}(\nu) = \frac{8\pi \nu^2}{c^3} k_B T$$

이를 $\nu$에 대해 적분하면 발산 — **자외선 파탄**.

**플랑크의 양자 가설:** 에너지를 $E = nh\nu$ ($n = 0, 1, 2, \ldots$) 단위로 양자화하면, 평균 에너지:

$$\langle E \rangle = \frac{\sum_{n=0}^\infty nh\nu\, e^{-nh\nu/k_BT}}{\sum_{n=0}^\infty e^{-nh\nu/k_BT}}$$

기하급수 합: $\sum_{n=0}^\infty x^n = 1/(1-x)$, $x = e^{-h\nu/k_BT}$

$$\langle E \rangle = \frac{h\nu}{e^{h\nu/k_BT} - 1}$$

따라서 **플랑크 분포:**

$$u(\nu, T) = \frac{8\pi h\nu^3}{c^3} \cdot \frac{1}{e^{h\nu/k_BT} - 1}$$

$$\boxed{u(\nu, T) = \frac{8\pi h\nu^3}{c^3(e^{h\nu/k_BT} - 1)}}$$

$\square$

---

### 4단계 — 슈테판-볼츠만 법칙 유도

전체 에너지 밀도를 $\nu$에 대해 적분한다:

$$u(T) = \int_0^\infty u(\nu, T)\,d\nu = \frac{8\pi h}{c^3}\int_0^\infty \frac{\nu^3}{e^{h\nu/k_BT}-1}d\nu$$

치환 $x = h\nu/k_BT$:

$$u(T) = \frac{8\pi h}{c^3}\cdot\frac{(k_BT)^4}{h^4}\int_0^\infty \frac{x^3}{e^x - 1}dx = \frac{8\pi k_B^4}{c^3 h^3} T^4 \cdot \frac{\pi^4}{15}$$

여기서 $\int_0^\infty x^3/(e^x-1)dx = \pi^4/15$ (리만 제타 함수 $\zeta(4) = \pi^4/90$과 감마 함수로 계산).

표면으로부터의 복사 강도(반구 적분 + $c/4$ 인자):

$$j = \frac{c}{4} u(T) = \frac{2\pi^5 k_B^4}{15 c^2 h^3} T^4 \equiv \sigma_{\rm SB} T^4$$

$$\boxed{j = \sigma_{\rm SB} T^4, \qquad \sigma_{\rm SB} = \frac{2\pi^5 k_B^4}{15 c^2 h^3} \approx 5.670 \times 10^{-8}\,\text{W m}^{-2}\text{K}^{-4}}$$

$T^4$ 의존성은 순수히 양자 통계(보스-아인슈타인 분포)와 광자의 3D 상태 밀도($\nu^2$)로부터 나온다. $\square$

---

### 5단계 — 빈의 변위 법칙

플랑크 분포의 최댓값 위치: $\partial u/\partial\nu = 0$을 풀면

$$h\nu_{\rm max} = 2.821\, k_BT$$

파장으로 표현하면($\lambda = c/\nu$, $u(\lambda)d\lambda = u(\nu)|d\nu/d\lambda|d\lambda$):

$$\boxed{\lambda_{\rm max} T = b = \frac{hc}{4.965\, k_B} \approx 2.898 \times 10^{-3}\,\text{m·K}}$$

태양($T = 5778\,\text{K}$): $\lambda_{\rm max} \approx 502\,\text{nm}$ (녹색광) — 인간 눈의 최대 감도와 일치하는 것은 우연이 아니다.

---

## 🧪 실험·관측 증거

### 실험 1 — 플랑크 분포와 레일리-진스 비교

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import constants

# 물리 상수
h = constants.h          # 플랑크 상수
c = constants.c          # 빛의 속도
k_B = constants.k        # 볼츠만 상수
sigma_SB = constants.sigma  # 슈테판-볼츠만 상수

def planck_nu(nu, T):
    """플랑크 분포 (주파수)"""
    x = h * nu / (k_B * T)
    return (8 * np.pi * h * nu**3 / c**3) / (np.exp(x) - 1)

def rayleigh_jeans(nu, T):
    """레일리-진스 분포 (고전 근사)"""
    return 8 * np.pi * nu**2 * k_B * T / c**3

def wien_approx(nu, T):
    """빈 근사 (고주파 근사)"""
    x = h * nu / (k_B * T)
    return (8 * np.pi * h * nu**3 / c**3) * np.exp(-x)

temperatures = [3000, 5778, 10000]  # K (전구, 태양, 뜨거운 별)
colors = ['red', 'orange', 'blue']

fig, axes = plt.subplots(1, 2, figsize=(14, 6))

# 왼쪽: 여러 온도에서 플랑크 분포
nu_range = np.logspace(11, 16, 1000)  # 주파수 범위 [Hz]

for T, color in zip(temperatures, colors):
    u = planck_nu(nu_range, T)
    axes[0].loglog(nu_range, u, color=color, linewidth=2, label=f'T = {T} K')
    # 최대 주파수 표시
    nu_max = 2.821 * k_B * T / h
    u_max = planck_nu(nu_max, T)
    axes[0].scatter([nu_max], [u_max], color=color, s=80, zorder=5)

axes[0].set_xlabel('주파수 ν [Hz]')
axes[0].set_ylabel('에너지 밀도 u(ν) [J·s/m³]')
axes[0].set_title('플랑크 분포 (다양한 온도)')
axes[0].legend()
axes[0].grid(True, alpha=0.3)

# 가시광선 영역 표시
nu_vis = np.array([4e14, 7.5e14])
axes[0].axvspan(nu_vis[0], nu_vis[1], alpha=0.1, color='green', label='가시광')

# 오른쪽: T=5778K에서 세 분포 비교
T_sun = 5778
nu_compare = np.linspace(1e12, 5e15, 2000)
u_planck = planck_nu(nu_compare, T_sun)
u_rj = rayleigh_jeans(nu_compare, T_sun)
u_wien = wien_approx(nu_compare, T_sun)

# 자외선 파탄 확인 구간
mask_low = nu_compare < 1e14
mask_high = nu_compare > 3e14

axes[1].plot(nu_compare/1e14, u_planck, 'b-', linewidth=2.5, label='플랑크 (양자)')
axes[1].plot(nu_compare/1e14, u_rj, 'r--', linewidth=2, label='레일리-진스 (고전)')
axes[1].plot(nu_compare/1e14, u_wien, 'g:', linewidth=2, label='빈 근사')

axes[1].set_ylim(0, np.max(u_planck) * 1.5)
axes[1].set_xlim(0, 50)
axes[1].set_xlabel('주파수 ν [×10¹⁴ Hz]')
axes[1].set_ylabel('에너지 밀도 u(ν)')
axes[1].set_title(f'T = {T_sun} K (태양): 고전 vs 양자')
axes[1].legend()
axes[1].grid(True, alpha=0.3)
axes[1].axvspan(4, 7.5, alpha=0.1, color='green', label='가시광')

# 자외선 파탄 화살표
axes[1].annotate('자외선 파탄\n(레일리-진스 발산)',
                xy=(30, rayleigh_jeans(3e15, T_sun)),
                xytext=(25, np.max(u_planck) * 1.2),
                arrowprops=dict(arrowstyle='->', color='red'),
                color='red', fontsize=9)

plt.tight_layout()
plt.savefig('planck_comparison.png', dpi=150, bbox_inches='tight')
plt.show()

# 슈테판-볼츠만 검증
from scipy.integrate import quad

def integrand(nu, T):
    return planck_nu(nu, T)

print("슈테판-볼츠만 법칙 수치 검증:")
for T in [300, 1000, 5778]:
    # 수치 적분
    result, _ = quad(integrand, 1e9, 1e17, args=(T,), limit=200)
    j_numerical = result * c / 4  # 표면 복사 강도
    j_formula = sigma_SB * T**4
    print(f"T={T:5d} K: 수치={j_numerical:.4e}, 공식={j_formula:.4e}, "
          f"오차={abs(j_numerical-j_formula)/j_formula*100:.2f}%")
```

**해석:** 레일리-진스 법칙은 저주파(장파장)에서는 플랑크 분포와 잘 일치하지만, 고주파에서 급격히 발산한다. 플랑크 분포는 전 주파수 범위를 올바르게 기술하며, 수치 적분값이 $\sigma_{\rm SB}T^4$와 오차 1% 미만으로 일치함을 확인한다.

---

### 실험 2 — 1D 열확산 방정식 수치해

```python
import numpy as np
import matplotlib.pyplot as plt

# 1D 열확산 방정식: ∂T/∂t = α ∇²T
# 경계 조건: T(0,t) = T_hot, T(L,t) = T_cold
# 초기 조건: T(x,0) = T_initial (균일)

L = 1.0      # 봉 길이 [m]
alpha = 1e-4 # 열확산율 [m²/s] (강철 근사)
T_hot = 200  # K (고온단)
T_cold = 0   # K (저온단)
T_init = 100 # K (초기 균일 온도)

N = 100           # 공간 격자 수
x = np.linspace(0, L, N)
dx = L / (N - 1)

# 안정성 조건: dt < dx²/(2α)
dt = 0.4 * dx**2 / alpha
t_max = 1000  # 최대 시간 [s]
n_steps = int(t_max / dt)

T = np.ones(N) * T_init
T[0] = T_hot
T[-1] = T_cold

save_times = [0, 10, 50, 200, 1000]
save_steps = [int(t/dt) for t in save_times]

fig, axes = plt.subplots(1, 2, figsize=(14, 6))

# 왼쪽: 시간에 따른 온도 분포
colors_time = plt.cm.cool(np.linspace(0, 1, len(save_times)))

for step in range(n_steps + 1):
    if step in save_steps:
        t = step * dt
        idx = save_steps.index(step)
        axes[0].plot(x, T, color=colors_time[idx], linewidth=2,
                    label=f't = {save_times[idx]} s')
    
    # 유한차분 업데이트 (FTCS 방법)
    T_new = T.copy()
    T_new[1:-1] = T[1:-1] + alpha * dt / dx**2 * (T[2:] - 2*T[1:-1] + T[:-2])
    T_new[0] = T_hot
    T_new[-1] = T_cold
    T = T_new

# 정적 상태 해석해 (선형)
T_steady = T_hot + (T_cold - T_hot) * x / L
axes[0].plot(x, T_steady, 'k--', linewidth=2, label='정상 상태 (해석해)')
axes[0].set_xlabel('위치 x [m]')
axes[0].set_ylabel('온도 T [K]')
axes[0].set_title('1D 열전도: 시간 발전')
axes[0].legend(fontsize=8)
axes[0].grid(True, alpha=0.3)

# 오른쪽: 복사 냉각 시뮬레이션 (뉴턴 방식 근사)
# 물체가 주변 환경으로 복사 냉각될 때
T_env = 10   # K (우주 배경 온도 근사)
emissivity = 0.95
mass = 1.0   # kg
cp = 500     # J/(kg·K)
A = 0.01     # m² (표면적)

T_obj_history = [1000, 500, 300, 200, 100]  # K (다양한 초기 온도)
t_cooling = np.linspace(0, 10000, 5000)  # 초

for T_0 in T_obj_history:
    T_curr = T_0
    T_traj = [T_0]
    dt_cool = t_cooling[1] - t_cooling[0]
    
    for _ in range(len(t_cooling)-1):
        dQ = emissivity * sigma_SB * A * (T_curr**4 - T_env**4)
        dT = -dQ * dt_cool / (mass * cp)
        T_curr = max(T_curr + dT, T_env)
        T_traj.append(T_curr)
    
    axes[1].plot(t_cooling/3600, T_traj, linewidth=1.5, label=f'$T_0$ = {T_0} K')

axes[1].axhline(T_env, color='gray', linestyle='--', label=f'환경 온도 {T_env} K')
axes[1].set_xlabel('시간 [시간]')
axes[1].set_ylabel('물체 온도 [K]')
axes[1].set_title(f'복사 냉각 ($\\varepsilon$ = {emissivity}, A = {A} m²)')
axes[1].legend(fontsize=8)
axes[1].grid(True, alpha=0.3)
axes[1].set_ylim(0, 1100)

plt.tight_layout()
plt.savefig('heat_transfer_simulations.png', dpi=150, bbox_inches='tight')
plt.show()

print(f"열확산 시간 스케일 τ = L²/α = {L**2/alpha:.0f} s")
print(f"태양 복사 강도: σT⁴ = {sigma_SB * 5778**4:.3e} W/m²")
print(f"지구 표면 복사 (300K): σT⁴ = {sigma_SB * 300**4:.1f} W/m²")
```

**해석:** 열확산 시뮬레이션은 초기 불연속 온도 분포가 $\tau = L^2/\alpha$ 시간 스케일에서 선형 정상 상태로 이완함을 보여준다. 복사 냉각에서 $T^4$ 의존성 때문에 고온에서의 냉각 속도가 훨씬 빠르며, 저온에서는 냉각이 극도로 느려진다.

---

## 🔬 경계

- **비-푸리에 열전도(hyperbolic heat equation):** 열신호 전파가 유한 속도를 갖는 경우(펨토초 레이저 가열, 나노스케일 디바이스), $q = -k\nabla T$는 $\tau\partial q/\partial t + q = -k\nabla T$ (캐타니오-베르나우 방정식)로 수정된다.
- **근접장 복사:** 두 물체 거리가 특성 파장($\lambda_{\rm th} = hc/(k_BT)$)보다 가까울 때 에버내센트 파(evanescent wave)가 기여하여 슈테판-볼츠만을 크게 초과하는 열전달이 가능하다.
- **플랑크 분포와 실제 재료:** 실제 물체는 방사율 $\varepsilon(\lambda, T, \theta) \le 1$이며, 파장·온도·각도에 의존한다. 흑체는 이상화다.
- **양자 열전도:** 나노선의 열전도에서 양자화된 열 전도도 $\kappa_0 = \pi^2 k_B^2 T / (3h)$ (Landauer 공식)가 하한을 설정한다.

---

## 🧬 횡단 원리

- **흑체복사 → 양자 통계:** 플랑크 분포는 보스-아인슈타인 분포의 화학 퍼텐셜 $\mu = 0$ 극한이다 — 광자는 보존되지 않으므로 $\mu = 0$. 이것이 양자역학(Layer 3)으로 가는 열역학의 문이다.
- **CMB(우주 마이크로파 배경):** 빅뱅 이후 38만 년에 방출된 광자들이 지금 2.725 K 흑체 스펙트럼으로 관측된다. 플랑크 법칙이 우주론적 증거로 작용한다.
- **전도·대류·복사의 경쟁:** 지구 대기에서 열대류(대류권)와 복사(성층권 이상)의 경쟁이 기온 감률(lapse rate)을 결정하고 기후 시스템을 구성한다.

---

## 🪜 창발

슈테판-볼츠만 $j \propto T^4$는 어떻게 창발하는가?

미시적으로: 광자는 스핀-1 보손이므로 보스-아인슈타인 통계를 따른다. 광자수는 보존되지 않아 $\mu=0$이 된다. 3D 공간에서 광자의 상태 밀도가 $\nu^2$에 비례하고, 각 모드의 평균 에너지가 $h\nu/(e^{h\nu/k_BT}-1)$이면, 적분 $\int \nu^3/(e^x-1)d\nu \propto T^4$가 따라온다.

$T^4$ 법칙은 $(k_BT$의 에너지 스케일) $\times$ ($T^3$의 모드 수 스케일)의 곱이며, 이는 4차원 시공간에서 광자가 질량 없는 보손이라는 사실의 직접적 창발이다.

---

## 📐 예측·반증

**슈테판-볼츠만의 반증 조건:** 이상적 흑체로부터 $j \ne \sigma T^4$를 측정한다면 — 즉 플랑크 법칙을 따르지 않는 복사가 관측된다면 — 광자의 통계(보즈-아인슈타인), 시공간의 차원성(3+1), 또는 에너지-주파수 관계($E=h\nu$) 중 하나가 틀린 것이다. CMB 스펙트럼이 플랑크 법칙과 0.01% 이내로 일치한다는 COBE/FIRAS 측정은 이 모든 것을 강력히 지지한다.

**적용역:**
- 푸리에 법칙: 연속체, 국소 평형, 평균 자유 경로 ≪ 온도 기울기 스케일.
- 슈테판-볼츠만: 이상 흑체, 원거리장($d \gg \lambda_{\rm th}$), 열평형 복사.
- 대류: 뉴턴 냉각 $q = h(T_{\rm s} - T_\infty)$는 현상론적 근사 — $h$는 유동 조건에 강하게 의존.

---

## 🤔 다음 질문

- 플랑크 분포의 미시적 유도가 광자의 양자화를 *요구*하는 이유는 무엇인가? (→ Layer 3)
- 비평형 방사 수송: 항성 내부에서 광자 평균 자유 경로가 시스템 크기보다 짧을 때 복사 수송 방정식은 어떻게 바뀌는가?
- 포논 열전도도의 온도 의존성: 고온($T \gg \Theta_D$, 데바이 온도)과 저온($T \ll \Theta_D$)에서 각각 어떻게 달라지는가?

---

🧩 **Principle** — 열전도 $\mathbf{q}=-k\nabla T$와 복사 $j=\sigma_{\rm SB}T^4$는 각각 분자 충돌 확산과 보즈-아인슈타인 광자 통계에서 창발한다. 복사의 $T^4$ 법칙은 고전 통계로는 유도 불가능하며 — 자외선 파탄 — 양자화를 요구한다.

🔬 **Boundary** — 푸리에 법칙은 연속체·국소평형 조건에서 유효하며, 근접장 복사·나노 열전도에서는 양자 수정이 필요하다.

🪜 **Emergence** — 슈테판-볼츠만 $T^4$는 광자의 무질량 보즈-아인슈타인 통계와 3+1차원 상태 밀도($\nu^2$)의 결합으로 창발한다.

---

## 🤔 연습문제

### 문제 1 (기초)
태양을 온도 $T_\odot = 5778\,\text{K}$, 반지름 $R_\odot = 6.96 \times 10^8\,\text{m}$인 흑체로 근사할 때:

(a) 태양 표면에서의 복사 강도 $j$를 계산하라.

(b) 지구-태양 거리 $d = 1.496 \times 10^{11}\,\text{m}$에서의 태양 복사 조도(solar irradiance)를 계산하고, 태양 상수 $S_\odot \approx 1361\,\text{W/m}^2$와 비교하라.

<details><summary>해설</summary>

**(a)** 슈테판-볼츠만 법칙:

$$j = \sigma_{\rm SB} T_\odot^4 = 5.670 \times 10^{-8} \times 5778^4$$

$5778^4 = (5.778 \times 10^3)^4 = 1.115 \times 10^{15}\,\text{K}^4$

$$j = 5.670 \times 10^{-8} \times 1.115 \times 10^{15} = 6.32 \times 10^7\,\text{W/m}^2$$

**(b)** 태양 전체 복사 출력:

$$L_\odot = 4\pi R_\odot^2 \cdot j = 4\pi (6.96 \times 10^8)^2 \times 6.32 \times 10^7$$

$$= 4\pi \times 4.844 \times 10^{17} \times 6.32 \times 10^7 = 3.84 \times 10^{26}\,\text{W}$$

지구 거리에서의 조도(구면 확산):

$$S = \frac{L_\odot}{4\pi d^2} = \frac{3.84 \times 10^{26}}{4\pi (1.496 \times 10^{11})^2} = \frac{3.84 \times 10^{26}}{2.813 \times 10^{23}} \approx 1365\,\text{W/m}^2$$

실제 태양 상수 1361 W/m²와 0.3% 오차 — 흑체 근사가 잘 작동함. $\square$

</details>

---

### 문제 2 (심화)
두께 $L$, 열전도도 $k$인 평판 벽 양면에 각각 $T_1 > T_2$의 온도가 유지된다. 벽 양면에서 복사 방출도 발생한다($\varepsilon = 0.9$).

(a) 전도와 복사가 병렬로 작동할 때 총 열 흐름 밀도를 $T_1$, $T_2$, $k$, $L$, $\varepsilon$, $\sigma_{\rm SB}$로 표현하라.

(b) $T_1 = 500\,\text{K}$, $T_2 = 300\,\text{K}$, $k = 1\,\text{W/(m·K)}$, $L = 0.1\,\text{m}$, $\varepsilon = 0.9$ 조건에서 전도와 복사의 기여 비율을 계산하라.

<details><summary>해설</summary>

**(a)** 두 메커니즘은 독립적으로 작동하므로 (단순한 1D 벽 모델에서):

전도 기여: $q_{\rm cond} = k(T_1 - T_2)/L$

복사 기여(양면 평균 사용하지 않고, 두 표면이 마주보는 경우의 순 복사): $q_{\rm rad} = \varepsilon \sigma_{\rm SB}(T_1^4 - T_2^4)$

총 열 흐름:
$$q_{\rm total} = \frac{k(T_1 - T_2)}{L} + \varepsilon\sigma_{\rm SB}(T_1^4 - T_2^4)$$

**(b)** 수치 계산:

$$q_{\rm cond} = \frac{1 \times (500 - 300)}{0.1} = 2000\,\text{W/m}^2$$

$$q_{\rm rad} = 0.9 \times 5.670 \times 10^{-8} \times (500^4 - 300^4)$$
$$= 5.103 \times 10^{-8} \times (6.25 \times 10^{10} - 8.1 \times 10^9)$$
$$= 5.103 \times 10^{-8} \times 5.44 \times 10^{10} = 2776\,\text{W/m}^2$$

$$q_{\rm total} = 2000 + 2776 = 4776\,\text{W/m}^2$$

비율: 전도 41.9%, 복사 58.1%.

고온(500 K)에서 복사가 전도보다 이미 지배적이다. $T \propto 1000\,\text{K}$ 이상이면 복사가 압도적으로 중요해진다. $\square$

</details>

---

### 문제 3 (논문 비평)
COBE 위성의 FIRAS 계측기(Mather et al. 1994, *ApJ*)는 우주 마이크로파 배경(CMB) 스펙트럼이 $T = 2.725\,\text{K}$의 플랑크 분포와 $10^{-4}$ 수준으로 일치함을 보였다. 이 측정의 열역학적·우주론적 의미를 서술하고, CMB가 "열적 평형 상태의 복사"임을 주장하는 것이 정당한지 비판적으로 평가하라.

<details><summary>해설</summary>

**측정의 의미:**

CMB의 플랑크 스펙트럼 일치는 두 가지를 동시에 의미한다:

1. **광자 통계의 검증:** 플랑크 법칙의 유도에 사용된 보즈-아인슈타인 통계와 에너지 양자화 $E = h\nu$가 우주론적 스케일에서 유효함.
2. **초기 우주의 열평형:** 빅뱅 후 38만 년(재결합 시기)에 우주가 광자-물질 상호작용이 충분히 빨라 국소 열평형을 유지했음.

**비판적 평가:**

"열적 평형" 주장의 정당성:
- CMB 광자들은 재결합 이후 약 138억 년간 거의 상호작용 없이 자유 전파했으므로, 현재 광자들은 *서로* 열평형에 있지 않다.
- 플랑크 스펙트럼이 유지되는 것은 팽창하는 우주에서 로렌츠 변환에 의해 플랑크 분포의 함수 형태가 보존되기 때문($T \to T/a$, $a$: 스케일 인자)이다. 이는 열평형이 아니라 *단열 팽창*의 결과다.
- 따라서 "CMB는 열평형 복사"라는 주장은 부정확하다. 더 정확한 표현은 "CMB 스펙트럼이 플랑크 분포를 매우 정확하게 따르며, 이는 재결합 시기의 열평형 초기 조건과 이후의 단열 우주 팽창을 반영한다"이다.

실제로 FIRAS의 스펙트럼 이방성 측정은 화학 퍼텐셜 $|\mu| < 9 \times 10^{-5}$ (95% CL)로 완벽한 플랑크 분포에서의 이탈이 극히 작음을 보여준다 — 이는 우주가 재결합 이전에 극히 효율적으로 열화(thermalisation)됐음을 의미한다. $\square$

</details>

---

<div align="center">

[◀ 이전: 비평형 열역학 맛보기](./02-nonequilibrium.md) · [📚 README](../README.md) · [다음: 열역학의 한계 ▶](./04-limits-of-thermo.md)

</div>
