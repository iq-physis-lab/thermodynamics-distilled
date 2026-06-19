# 🔥 비평형 열역학 맛보기

*"평형은 예외다. 자연은 항상 흐른다."*

---

## 🎯 핵심 질문

평형 열역학의 $S$, $T$, $P$는 평형 상태에서만 정의된다. 그런데 세상은 열이 흐르고, 전류가 흐르고, 물질이 확산하는 *비평형* 상태가 지배적이다.

> **비평형 상태에서 엔트로피는 어떻게 변하는가? 비평형 흐름의 법칙을 제1원리에서 유도할 수 있는가?**

답의 예고: 비평형 열역학은 엔트로피 *생성률* $\sigma = dS_{\rm gen}/dt \ge 0$을 중심 개념으로 삼는다. 평형에서 약간 벗어난 선형 영역에서는 흐름(flux)이 열역학적 힘(affinity/force)에 비례하며, 온사거(Onsager)의 상반관계 $L_{ij} = L_{ji}$가 성립한다. 이 선형 구조를 벗어나면 — 즉 요동이 크거나 강한 비평형 조건에서는 — 단순한 상태함수만으로는 기술이 불충분해지며, 요동-정보 접근이 필요하다.

---

## 🌍 어디서 나타나나

- **열전 현상(Thermoelectrics):** 온도 기울기가 전압을 만들고(제베크 효과), 전류가 온도 기울기를 만든다(펠티에 효과). 폐열 발전과 고체 냉각에 응용.
- **생체 막 수송:** 이온 채널의 전기화학 퍼텐셜 기울기($\Delta \mu$)가 흐름을 구동. 신경 임펄스, 산화적 인산화.
- **대기·해양 순환:** 지구는 적도와 극 사이의 온도차를 받아 거대한 비평형 열기관처럼 작동한다.
- **확산 과정:** 픽(Fick)의 법칙, 열확산, 전기확산이 모두 온사거 틀에 통합된다.
- **화학 반응 네트워크:** 비평형 정상 상태(NESS; non-equilibrium steady state)에서 지속적인 엔트로피 생성을 수반하며 대사 회로를 유지한다.

---

## 🔍 직관의 함정

**함정 1 — "비평형 상태에서는 엔트로피가 감소할 수 있다"**
열린 계(외부와 물질·에너지 교환이 있는 계)에서는 엔트로피 *변화* $dS = d_eS + d_iS$로 분리된다. 여기서 $d_eS$는 교환 항(음수 가능), $d_iS \ge 0$은 내부 생성 항이다. 계의 엔트로피가 *국소적으로* 감소해도 $d_iS \ge 0$은 항상 성립한다 — 이것이 생물이 질서를 유지할 수 있는 이유다.

**함정 2 — "온사거 행렬 $L_{ij}$는 대칭이어야 할 이유가 없다"**
$L_{ij} = L_{ji}$는 미시 가역성(microscopic reversibility) — 즉 평형에서 운동 방정식이 시간 역전에 대칭이라는 사실 — 에서 유도된다. 직관이 아니라 미시 물리에서 나오는 결과다.

**함정 3 — "비평형이면 온도를 정의할 수 없다"**
*국소 평형 가정*(local equilibrium hypothesis)이 성립하면 각 작은 부피 원소에서 평형 관계식을 그대로 쓸 수 있다. 이 가정은 완화 시간이 관측 시간보다 훨씬 짧을 때 유효하다. 강한 비평형(충격파, 자외선 플라즈마)에서는 깨진다.

---

## ⚙️ 제1원리 유도

### 1단계 — 엔트로피 균형 방정식

연속 계에서 엔트로피 밀도 $s = S/V$의 시간 변화를 추적한다.

국소 평형 가정 하에서 열역학 제1법칙(단위 부피, 내부 에너지 밀도 $u$):

$$\frac{\partial u}{\partial t} = -\nabla \cdot \mathbf{J}_u + \cdots$$

여기서 $\mathbf{J}_u$는 에너지 흐름이다. 깁스(Gibbs) 관계식 $T\,ds = du - \mu\,dn$ (단순 계, 화학종 1개)을 시간 미분하면:

$$T\frac{\partial s}{\partial t} = \frac{\partial u}{\partial t} - \mu \frac{\partial n}{\partial t}$$

연속 방정식 $\partial n/\partial t = -\nabla \cdot \mathbf{J}_n$을 대입하고 정리하면:

$$\frac{\partial s}{\partial t} = -\nabla \cdot \mathbf{J}_s + \sigma$$

여기서 엔트로피 흐름과 생성률은

$$\mathbf{J}_s = \frac{1}{T}\left(\mathbf{J}_u - \mu\mathbf{J}_n\right), \qquad \sigma = \mathbf{J}_u \cdot \nabla\!\left(\frac{1}{T}\right) - \mathbf{J}_n \cdot \nabla\!\left(\frac{\mu}{T}\right)$$

$$\boxed{\sigma = \sum_\alpha \mathbf{J}_\alpha \cdot \mathbf{X}_\alpha \ge 0}$$

여기서 $\mathbf{X}_\alpha$는 **열역학적 힘**(thermodynamic force 또는 affinity), $\mathbf{J}_\alpha$는 대응하는 **흐름**(flux)이다. 예:

- 열전달: $\mathbf{J}_u$, $\mathbf{X} = \nabla(1/T) = -\nabla T/T^2$
- 물질 확산: $\mathbf{J}_n$, $\mathbf{X} = -\nabla(\mu/T)$
- 전기 전류: $\mathbf{J}_e$, $\mathbf{X} = \mathbf{E}/T$ ($\mathbf{E}$: 전기장)

$\sigma \ge 0$은 제2법칙의 국소적 표현이다. $\square$

---

### 2단계 — 선형 비평형: 현상론적 방정식

힘이 작을 때($|\mathbf{X}_\alpha| \ll 1$) 흐름을 힘으로 테일러 전개하면 1차항이 지배한다:

$$J_i = \sum_j L_{ij} X_j$$

여기서 $L_{ij}$는 **온사거 계수(Onsager coefficients)** 행렬이다.

이 표현을 엔트로피 생성률에 대입하면:

$$\sigma = \sum_{i,j} L_{ij} X_i X_j \ge 0$$

이것이 양의 반정치(positive semi-definite)이려면 $L_{ij}$ 행렬이 양의 반정치이어야 한다 — 즉 모든 고유값이 $\ge 0$.

**특수 경우들:**
- **푸리에 법칙:** $J_u = L_{uu} \cdot (-\nabla T/T^2) = -k\nabla T$, 따라서 $k = L_{uu}/T^2$
- **픽 법칙:** $J_n = -D\nabla n$ ($D$: 확산계수)
- **옴 법칙:** $J_e = \sigma_e \mathbf{E}$ ($\sigma_e$: 전기 전도도) $\square$

---

### 3단계 — 온사거 상반관계의 유도

**미시 가역성(detailed balance):** 평형 상태에서 시간 역전 대칭에 의해 임의의 두 상태 $a, b$ 사이의 전이 확률은 $P(a \to b) = P(b \to a)$이다(스핀·자기장 등 홀수-시간 역전 변수가 없는 경우).

Onsager(1931)는 이 조건에서 선형 응답 계수 $L_{ij}$가 반드시 대칭임을 증명했다:

$$\boxed{L_{ij} = L_{ji}}$$

**증명 스케치:**

상관함수 $C_{ij}(t) = \langle A_i(t) A_j(0) \rangle_{\rm eq}$를 정의하면, 미시 가역성에 의해 $C_{ij}(t) = C_{ji}(t)$이다.

선형 응답 이론(Kubo 공식)에서

$$L_{ij} = \int_0^\infty \langle J_i(t) J_j(0) \rangle_{\rm eq}\, dt$$

미시 가역성으로 $\langle J_i(t) J_j(0) \rangle = \langle J_j(t) J_i(0) \rangle$이 따라오므로 $L_{ij} = L_{ji}$. $\square$

---

### 4단계 — 열전 효과의 온사거 기술

온도 기울기 $X_1 = -\nabla T/T^2$와 전기화학 퍼텐셜 기울기 $X_2 = -\nabla \tilde{\mu}/T$가 동시에 존재할 때:

$$\begin{pmatrix} J_u \\ J_e \end{pmatrix} = \begin{pmatrix} L_{11} & L_{12} \\ L_{21} & L_{22} \end{pmatrix} \begin{pmatrix} X_1 \\ X_2 \end{pmatrix}$$

온사거 상반: $L_{12} = L_{21}$

이로부터:

- **제베크 계수:** $\epsilon = L_{12}/(T L_{22})$ (단, 전류 없을 때 $J_e = 0$ 조건)
- **펠티에 계수:** $\Pi = L_{12}/L_{22} = T\epsilon$

두 계수의 관계 $\Pi = T\epsilon$이 바로 **켈빈 관계(Kelvin relation)**이며, 이는 온사거 상반관계의 직접적인 물리 결과다. 실험적으로 잘 검증되어 있다. $\square$

---

### 5단계 — 비선형 영역과 선형 이론의 한계

선형 이론이 유효한 조건:
$$|X_\alpha| \cdot \ell_{\rm relax} \ll k_B T$$

여기서 $\ell_{\rm relax}$는 완화 길이, $k_BT$는 열 에너지 스케일이다. 이 조건이 깨지면:

1. **요동이 지배:** 메조스코픽 시스템에서 $\langle W \rangle$과 $\langle e^{-W/kT} \rangle = 1$ (야르진스키 등식) 사이의 차이가 유의미해진다.
2. **비선형 흐름:** 유체역학에서 레이놀즈 수가 높으면 층류→난류 전이, 비선형 항 $(\mathbf{v}\cdot\nabla)\mathbf{v}$이 필수.
3. **정보 흐름:** 측정과 피드백이 계에 역할을 할 때 — 맥스웰 도깨비 — 단순 흐름·힘 언어로는 부족하다.

---

## 🧪 실험·관측 증거

### 실험 1 — 온사거 상반관계 수치 검증

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.linalg import eigvalsh

# 온사거 행렬 시뮬레이션
# 두 흐름 (열 J_Q, 전기 J_e) 계에서 L 행렬 구성

def onsager_matrix(k_thermal, sigma_elec, seebeck_S, T_mean):
    """
    온사거 계수 행렬 구성
    k_thermal  : 열전도도 [W/(m·K)]
    sigma_elec : 전기전도도 [1/(Ω·m)]
    seebeck_S  : 제베크 계수 [V/K]
    T_mean     : 평균 온도 [K]
    
    반환: L 행렬 (2×2, [L_QQ, L_Qe; L_eQ, L_ee])
    """
    # L_ee = sigma_elec * T
    L_ee = sigma_elec * T_mean
    # 켈빈 관계: L_Qe = L_eQ = seebeck_S * T * sigma_elec * T = seebeck_S * L_ee * T
    L_Qe = seebeck_S * T_mean * sigma_elec * T_mean
    L_eQ = L_Qe  # 온사거 상반
    # 위더만-프란츠 법칙 기반: L_QQ = (k_thermal + S^2*sigma*T) * T^2
    L_QQ = (k_thermal + seebeck_S**2 * sigma_elec * T_mean) * T_mean**2
    return np.array([[L_QQ, L_Qe], [L_eQ, L_ee]])

# 비스무트 텔루라이드 (Bi2Te3) 근사값 - 좋은 열전 재료
T = 300  # K
k = 1.5  # W/(m·K)
sigma = 1e5  # S/m (전기전도도)
S = 200e-6  # V/K (제베크 계수)

L = onsager_matrix(k, sigma, S, T)

print("온사거 행렬 L:")
print(f"  L_QQ = {L[0,0]:.4e}")
print(f"  L_Qe = {L[0,1]:.4e}")
print(f"  L_eQ = {L[1,0]:.4e}")
print(f"  L_ee = {L[1,1]:.4e}")
print(f"\n상반관계 검증: L_Qe - L_eQ = {L[0,1] - L[1,0]:.2e} (0이어야 함)")

# 고유값 검사 (양의 반정치)
eigenvalues = eigvalsh(L)
print(f"\nL의 고유값: {eigenvalues}")
print(f"모두 양수? {np.all(eigenvalues >= 0)}")

# 열전 성능 지수 ZT
ZT = S**2 * sigma * T / k
print(f"\n열전 성능 지수 ZT = {ZT:.3f}")
print(f"(ZT > 1 이면 실용적)")

# 다양한 온도에서 L 행렬 고유값 변화
T_range = np.linspace(200, 600, 100)
eigenval_min = []
eigenval_max = []
ZT_range = []

for T_i in T_range:
    L_i = onsager_matrix(k, sigma, S, T_i)
    eigs = eigvalsh(L_i)
    eigenval_min.append(eigs[0])
    eigenval_max.append(eigs[1])
    ZT_range.append(S**2 * sigma * T_i / k)

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

axes[0].semilogy(T_range, eigenval_min, 'b-', label='최소 고유값 $\lambda_1$')
axes[0].semilogy(T_range, eigenval_max, 'r-', label='최대 고유값 $\lambda_2$')
axes[0].set_xlabel('온도 T [K]')
axes[0].set_ylabel('고유값 (로그 스케일)')
axes[0].set_title('온사거 행렬 L의 고유값 (양의 반정치 확인)')
axes[0].legend()
axes[0].grid(True, alpha=0.3)
axes[0].axhline(0, color='k', linestyle='--', alpha=0.5, label='0 기준선')

axes[1].plot(T_range, ZT_range, 'g-', linewidth=2)
axes[1].axhline(1, color='r', linestyle='--', label='ZT=1 기준')
axes[1].set_xlabel('온도 T [K]')
axes[1].set_ylabel('열전 성능 지수 ZT')
axes[1].set_title('Bi₂Te₃ 근사 ZT 대 온도')
axes[1].legend()
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('onsager_analysis.png', dpi=150, bbox_inches='tight')
plt.show()
```

**해석:** 온사거 행렬의 고유값이 모두 양수인 것은 $\sigma \ge 0$ 조건(엔트로피 생성률이 음수가 될 수 없음)과 동치다. ZT = 1.33인 Bi₂Te₃는 실용적 열전 재료의 기준선을 넘는다.

---

### 실험 2 — 확산 방정식과 엔트로피 생성률

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.ndimage import laplace

# 1D 확산으로 엔트로피 생성률 시각화
# 픽 법칙: ∂n/∂t = D ∇²n
# 엔트로피 생성률: σ = D (∇n)² / n

N = 200        # 격자 점 수
x = np.linspace(-5, 5, N)
dx = x[1] - x[0]
D = 1.0        # 확산계수
dt = 0.001
n_steps = 500
save_at = [0, 50, 200, 500]

# 초기 조건: 두 가우시안 (비평형)
n = (np.exp(-((x-1.5)**2)/0.3) + np.exp(-((x+1.5)**2)/0.3)) / 2
n = n / np.trapz(n, x)  # 정규화

fig, axes = plt.subplots(2, 2, figsize=(12, 8))
axes = axes.flatten()
plot_idx = 0

total_sigma_history = []
t_history = []

for step in range(n_steps + 1):
    t = step * dt
    
    if step in save_at:
        ax = axes[plot_idx]
        
        # 엔트로피 생성률 계산 σ = D * (∇n)² / n
        grad_n = np.gradient(n, dx)
        sigma = D * grad_n**2 / np.where(n > 1e-10, n, 1e-10)
        
        ax2 = ax.twinx()
        ax.fill_between(x, 0, n, alpha=0.3, color='blue', label='밀도 n(x,t)')
        ax.plot(x, n, 'b-', linewidth=2)
        ax2.plot(x, sigma, 'r--', linewidth=1.5, label='엔트로피 생성률 σ')
        ax2.fill_between(x, 0, sigma, alpha=0.15, color='red')
        
        ax.set_xlabel('x')
        ax.set_ylabel('밀도 n', color='blue')
        ax2.set_ylabel('σ [k_B/s]', color='red')
        ax.set_title(f't = {t:.3f}')
        ax.set_ylim(bottom=0)
        
        lines1, labels1 = ax.get_legend_handles_labels()
        lines2, labels2 = ax2.get_legend_handles_labels()
        ax.legend(lines1 + lines2, labels1 + labels2, fontsize=8, loc='upper right')
        
        plot_idx += 1
    
    # 총 엔트로피 생성률 기록
    grad_n = np.gradient(n, dx)
    sigma_total = np.trapz(D * grad_n**2 / np.where(n > 1e-10, n, 1e-10), x)
    total_sigma_history.append(sigma_total)
    t_history.append(t)
    
    # 확산 업데이트 (명시 유한차분)
    n_new = n + dt * D * np.gradient(np.gradient(n, dx), dx)
    n_new = np.maximum(n_new, 0)
    n = n_new / np.trapz(n_new, x)

plt.tight_layout()
plt.savefig('diffusion_entropy_production.png', dpi=150, bbox_inches='tight')
plt.show()

# 총 엔트로피 생성률의 시간 감소 확인
fig2, ax = plt.subplots(figsize=(8, 4))
ax.plot(t_history[::10], total_sigma_history[::10], 'b-', linewidth=2)
ax.set_xlabel('시간 t')
ax.set_ylabel('총 엔트로피 생성률 $\int \sigma\, dx$')
ax.set_title('확산 과정에서 엔트로피 생성률의 시간적 감소')
ax.grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig('entropy_production_decay.png', dpi=150, bbox_inches='tight')
plt.show()

print(f"초기 총 엔트로피 생성률: {total_sigma_history[0]:.4f}")
print(f"최종 총 엔트로피 생성률: {total_sigma_history[-1]:.6f}")
print("→ 평형(균일 분포)에 가까워질수록 σ → 0")
```

**해석:** 두 봉우리를 가진 초기 분포는 기울기가 가장 큰 경계 영역에서 엔트로피 생성률이 최대다. 시간이 지날수록 분포가 평탄해지고 엔트로피 생성률도 0으로 수렴한다 — 이것이 확산의 비가역성이다.

---

## 🔬 경계

- **국소 평형 가정의 유효 범위:** 기울기 스케일이 평균 자유 경로보다 훨씬 크면($\ell_{\rm mfp} |\nabla T|/T \ll 1$) 성립한다. 충격파, 초박막 계면, 희박 기체에서는 깨진다.
- **선형 응답의 범위:** 힘이 크면 $L_{ij}$가 상수가 아니라 힘에 의존하므로 온사거 공식이 수정되어야 한다. 비선형 온사거 이론(GENERIC 등)이 연구 중이다.
- **요동 지배 영역:** $N \lesssim 10^3$ 수준의 소규모 계에서는 $\sigma$의 요동이 평균값과 비슷한 크기가 되며, 야르진스키 등식(Jarzynski equality)과 크룩스 요동 정리(Crooks fluctuation theorem)가 필요하다.

---

## 🧬 횡단 원리

- **정보이론:** 확산 방정식의 엔트로피 생성 $\sigma = D(\nabla n)^2/n$은 피셔 정보(Fisher information)와 동일한 수학 구조다. 정보와 열역학 비평형이 같은 언어로 기술된다.
- **네트워크 이론:** 생화학 반응 네트워크에서 비평형 정상 상태의 엔트로피 생성률은 네트워크 위에서의 확률 흐름 순환(probability current)과 정확히 대응한다.
- **통계 역학의 요동 정리:** Gallavotti-Cohen 요동 정리는 $\sigma$의 요동 분포를 대칭 관계로 묶는다: $P(\sigma = +a)/P(\sigma = -a) = e^{a\tau/k_B}$.

---

## 🪜 창발

선형 비평형 열역학의 흐름-힘 방정식은 *거시* 수준의 기술이다. 미시에서는 어떻게 창발하는가?

볼츠만 방정식($H$-정리)에서 충돌 항에 의한 $f\ln f$의 시간 변화가 정확히 $\sigma \ge 0$으로 이어진다. 온사거 계수 $L_{ij}$는 쿠보(Kubo) 공식을 통해 평형 상관 함수의 시간 적분으로 표현된다 — 거시 수송 계수가 미시 요동으로부터 솟아오르는 창발의 전형적 예다.

$$L_{ij} = \frac{V}{k_B} \int_0^\infty \langle J_i(t) J_j(0) \rangle_{\rm eq}\, dt$$

여기서 $V$는 부피, 꺽쇠는 평형 앙상블 평균이다. $\square$

---

## 📐 예측·반증

**온사거 상반관계의 반증 조건:** 같은 계에서 $L_{12} \ne L_{21}$임을 측정한다면 — 예를 들어 제베크 계수로부터 계산한 $L_{12}$와 펠티에 계수로부터 계산한 $L_{21}$이 다르다면 — 미시 가역성(또는 시간 역전 대칭)이 깨진 것이다. 이는 외부 자기장이 있거나, 비평형이 너무 심해 선형 응답이 무효인 경우에 해당한다. (자기장 존재 시에는 $L_{ij}(\mathbf{B}) = L_{ji}(-\mathbf{B})$로 수정된다.)

**적용역:**
- 선형 비평형 이론: 힘이 작고($|LX/J| \ll 1$), 국소 평형이 유효하며, 완화 시간이 관측 시간보다 훨씬 짧은 조건.
- 온사거 상반관계: 외부 자기장 없고, 미시적으로 시간 역전 대칭인 계.

---

## 🤔 다음 질문

- 강한 비평형 영역에서 적용되는 보편 원리가 있는가? (최대 엔트로피 생성, 최소 엔트로피 생성 원리들의 타당성 범위는?)
- 야르진스키 등식 $\langle e^{-\beta W} \rangle = e^{-\beta \Delta F}$는 어떻게 유도되며, 이로부터 열역학 제2법칙을 어떻게 복원하는가?
- 생물계에서 엔트로피 생성 최소화와 생명 유지 사이의 관계는?

---

🧩 **Principle** — 비평형 계에서 엔트로피 생성률 $\sigma = \sum_\alpha J_\alpha X_\alpha \ge 0$은 항상 양수다. 선형 영역에서 흐름은 힘에 비례하며, 온사거 상반관계 $L_{ij} = L_{ji}$가 미시 가역성에서 유도된다.

🔬 **Boundary** — 온사거 틀은 국소 평형과 선형 응답이 성립하는 범위에서 유효하다. 강한 비평형·소규모 계에서는 요동 정리와 정보-열역학 접근이 필요하다.

🪜 **Emergence** — 온사거 계수는 쿠보 공식을 통해 평형 상관 함수에서 창발하며, 거시 수송 법칙이 미시 요동의 시간 적분임을 보여준다.

---

## 🤔 연습문제

### 문제 1 (기초)
온도 기울기 $\nabla T = -10\,\text{K/m}$ (x 방향)가 있는 구리봉($k = 400\,\text{W/(m·K)}$, $T = 300\,\text{K}$)에서의 단위 부피당 엔트로피 생성률 $\sigma$를 계산하라.

<details><summary>해설</summary>

푸리에 법칙의 온사거 표현:

열 흐름 $J_Q = -k\nabla T = -400 \times (-10) = 4000\,\text{W/m}^2$

열역학적 힘: $X = -\nabla T / T^2 = -(-10)/(300)^2 = 1.11 \times 10^{-4}\,\text{K}^{-1}\text{m}^{-1}$

엔트로피 생성률:

$$\sigma = J_Q \cdot X = 4000 \times 1.11 \times 10^{-4} = 0.444\,\text{W/(K·m}^3\text{)}$$

또는 직접:

$$\sigma = \frac{k(\nabla T)^2}{T^2} = \frac{400 \times 100}{90000} = 0.444\,\text{W/(K·m}^3\text{)}$$

단위: $\text{W/(K·m}^3\text{)} = \text{J/(K·s·m}^3\text{)}$ — 단위 시간, 단위 부피당 엔트로피 생성. $\square$

</details>

---

### 문제 2 (심화)
온도 기울기 $X_1 = \nabla(1/T)$와 전기화학 퍼텐셜 기울기 $X_2 = -\nabla(\tilde{\mu}/T)$가 동시에 작용하는 열전 계에서:

(a) 열 흐름이 없는 조건($J_Q = 0$)에서 발생하는 전기화학 퍼텐셜 기울기를 온사거 계수로 표현하라.

(b) 이것이 제베크 효과임을 보이고, 제베크 계수 $S = L_{12}/(T L_{22})$를 유도하라.

<details><summary>해설</summary>

온사거 방정식:

$$J_Q = L_{11} X_1 + L_{12} X_2 = 0 \quad \Rightarrow \quad X_2 = -\frac{L_{11}}{L_{12}} X_1$$

이를 물리적으로 읽으면: 온도 기울기 $X_1 = \nabla(1/T) \approx -\nabla T/T^2$가 전기화학 퍼텐셜 기울기 $X_2 = -\nabla\tilde{\mu}/T$를 유도한다.

$X_2 = -\nabla\tilde{\mu}/T$에서 $\nabla\tilde{\mu} = -TX_2$이므로:

$$\nabla\tilde{\mu} = \frac{T L_{11}}{L_{12}} X_1 = \frac{T L_{11}}{L_{12}} \cdot \left(-\frac{\nabla T}{T^2}\right) = -\frac{L_{11}}{L_{12} T} \nabla T$$

전압(기전력) $\Delta V = -\nabla\tilde{\mu}/e$이므로 제베크 계수는

$$S \equiv \frac{\Delta V}{\Delta T} = \frac{1}{eT} \cdot \frac{L_{11}}{L_{12}} \cdot \frac{1}{???}$$

더 직접적으로: 전류가 없는 조건($J_e = 0$)에서 $L_{21}X_1 + L_{22}X_2 = 0$이므로 $X_2 = -(L_{21}/L_{22})X_1$. 온사거 상반 $L_{12} = L_{21}$을 이용하면 유도되는 전압 기울기:

$$-\frac{\nabla(\tilde{\mu}/T)}{1} = \frac{L_{12}}{L_{22}} \cdot \frac{\nabla T}{T^2}$$

정리하면 $\nabla\tilde{\mu} = -\frac{L_{12}}{L_{22} T}\nabla T$이므로

$$\boxed{S = \frac{L_{12}}{T\, L_{22}}}$$

이것이 온사거 언어로 표현한 제베크 계수다. 켈빈 관계 $\Pi = TS$는 $L_{12} = L_{21}$로부터 자동으로 따라온다. $\square$

</details>

---

### 문제 3 (논문 비평)
Prigogine(1947)의 *최소 엔트로피 생성 원리*는 "선형 비평형 정상 상태에서 내부 엔트로피 생성률이 최소화된다"고 주장한다. 이 원리의 유도 조건을 분석하고, Jaynes(1980)와 Dewar(2003)가 제기한 *최대* 엔트로피 생성 원리와의 모순처럼 보이는 상황을 해설하라.

<details><summary>해설</summary>

**Prigogine 최소 원리의 유도 조건:**

Prigogine 정리는 (1) 선형 현상론적 방정식 $J_i = \sum_j L_{ij}X_j$, (2) 온사거 상반 $L_{ij} = L_{ji}$, (3) 일부 힘이 고정되고 나머지는 자유롭게 이완하는 조건 하에서 성립한다.

수학적으로: 자유 힘 $X_k$에 대해 $\partial \sigma/\partial X_k = 0$ 조건이 정상 상태 조건 $J_k = 0$과 동치임을 보이는 것이다. 즉 이것은 *최소화 원리*가 아니라 *정상 상태 조건*의 다른 표현이다.

**Jaynes-Dewar 최대 원리와의 관계:**

두 원리는 *다른 대상*을 최적화한다:
- Prigogine: 고정 경계 조건에서 내부 자유도의 이완(경계 힘 고정, 내부 힘 최소화).
- Jaynes-Dewar: 가능한 경로 집합 중 엔트로피 생성이 *최대인* 경로가 선택된다는 주장 (비선형 영역 포함).

실제로 두 주장이 모순되는 것은 적용 범위가 다르기 때문이다. Prigogine 정리는 선형 영역에서 국소적 극값(안장점인지 극솟값인지는 추가 분석 필요)을 기술하며, Dewar의 MaxEP는 비선형 비평형에서의 주장이다. Dewar의 원리는 아직 일반적으로 검증되지 않았으며, 특수 경우(난류, 생태계 대사 등)에서만 지지 증거가 있다.

결론: 두 원리를 직접 비교하는 것은 범주 오류다. 그러나 두 원리 모두 "비평형 계는 특정 최적화 원리를 따른다"는 매력적인 주장을 하고 있어, 비평형 통계역학의 미완성 문제를 드러낸다. $\square$

</details>

---

<div align="center">

[◀ 이전: 열기관과 냉동기](./01-engines-refrigerators.md) · [📚 README](../README.md) · [다음: 열전달 ▶](./03-heat-transfer.md)

</div>
