# 🔥 거시에서 미시로: 2상태계에서 온도와 엔트로피의 탄생

*"온도는 온도계가 보여주는 수가 아니다. 온도는 계가 에너지를 어떻게 배분하는가, 즉 분포의 날카로움이다. 볼츠만이 $S = k\ln W$ 를 새긴 이유가 여기 있다."*

---

## 🎯 핵심 질문

**거시 온도 $T$는 분자의 어떤 성질로부터 출현하는가?**

거시 열역학에서 온도는 기본 개념으로 도입된다: 열평형의 지표, 열기관 효율의 분모. 그러나 이 정의는 **측정 조작적**이지 **설명적**이 아니다. 미시 통계역학에서는 답이 다르다:

$$\frac{1}{T} = \frac{\partial S}{\partial E}\bigg|_{N,V}$$

온도는 에너지에 대한 엔트로피의 변화율이다. 에너지가 증가할 때 엔트로피(미시상태 수의 로그)가 얼마나 빨리 증가하는가 — 이것이 온도의 미시적 정의다.

2상태계(스핀 $\pm 1/2$ N개)는 이 관계를 가장 단순하게 시연하는 모델이다. 모든 계산이 닫힌 형태로 가능하며, $S(E)$ 곡선에서 $T(E) = (\partial S/\partial E)^{-1}$ 를 직접 계산할 수 있다. 놀랍게도 이 단순한 계가 **음의 온도**를 예측한다 — 이것은 병리가 아니라 스핀계의 에너지 상한에서 비롯된 물리적 예측이며, 실험으로 확인됐다.

---

## 🌍 어디서 나타나나

- **핵자기공명(NMR)**: 스핀계의 열역학이 직접 적용됨. 역전 분포(population inversion)가 음의 온도에 해당
- **레이저**: 광자 분포의 반전 — 열역학 2법칙을 위반하지 않는 비평형 상태
- **상자성체**: $N$개의 스핀이 외부 자기장에서 배열, 자화율 $M \propto \tanh(\epsilon/k_BT)$
- **볼츠만 분포**: 에너지 준위 $\epsilon_i$에서 상태 찾을 확률 $p_i \propto e^{-\epsilon_i/k_BT}$ — 이것이 온도의 통계역학적 의미
- **검은 복사(흑체 복사)**: 플랑크 분포 $n(\omega) = 1/(e^{\hbar\omega/k_BT} - 1)$, 광자의 보즈-아인슈타인 통계

---

## 🔍 직관의 함정

**함정 1**: "더 뜨거운 것은 에너지가 높은 상태다"

항상 그렇지 않다. 에너지가 높은 상태에서 엔트로피가 **감소**하면 온도가 음수가 된다. 이것은 2상태계에서 에너지가 최댓값($N\epsilon$)에 가까울 때 일어난다 — 모든 스핀이 위를 향하면 미시상태 수 $\Omega = 1$이고 엔트로피 $S = 0$. 에너지를 높이면 오히려 엔트로피가 감소한다.

**함정 2**: "엔트로피는 무질서함이다"

이것은 도움이 되는 직관이지만 정밀하지 않다. 정확한 정의는 $S = k_B \ln \Omega(E)$: 주어진 에너지 $E$에서 가능한 미시상태의 수의 로그에 볼츠만 상수를 곱한 것. "무질서함"은 이것의 특정 경우에 대한 직관적 해석이다.

**함정 3**: "볼츠만 분포 $p_i \propto e^{-E_i/k_BT}$는 가정이다"

유도 가능하다. 엔트로피를 최대화하는 분포가 에너지 제약 조건하에서 볼츠만 분포임을 라그랑주 승수법으로 보일 수 있다. 이것은 실험 사실의 요약이 아니라 **정보 이론적 극대화 원리의 귀결**이다.

**함정 4**: "절대 영도($T=0$)에서 $S=0$이다"

3법칙의 내용이다. 그러나 이것은 항상 성립하지는 않는다 — 잔류 엔트로피(residual entropy)를 갖는 계(빙 Ih, 글래시, 희토류 자석 등)에서는 $T \to 0$에서도 $S > 0$.

---

## ⚙️ 제1원리 유도

### 2상태계의 미시상태 수

$N$개의 구별 가능한 스핀, 각 스핀은 $+\epsilon/2$ (위, $\uparrow$) 또는 $-\epsilon/2$ (아래, $\downarrow$) 에너지를 가진다. $\epsilon > 0$.

$N_+$: 위 스핀 수, $N_- = N - N_+$: 아래 스핀 수.

총 에너지:

$$E = N_+ \cdot \frac{\epsilon}{2} + N_- \cdot \left(-\frac{\epsilon}{2}\right) = \frac{\epsilon}{2}(N_+ - N_-) = \frac{\epsilon}{2}(2N_+ - N)$$

따라서:

$$N_+ = \frac{N}{2} + \frac{E}{\epsilon}, \quad N_- = \frac{N}{2} - \frac{E}{\epsilon}$$

에너지 $E$에서의 미시상태 수:

$$\Omega(E) = \binom{N}{N_+} = \frac{N!}{N_+!\, N_-!}$$

$$\boxed{\Omega(E) = \frac{N!}{\left(\frac{N}{2} + \frac{E}{\epsilon}\right)!\left(\frac{N}{2} - \frac{E}{\epsilon}\right)!}}$$

에너지 범위: $E \in [-N\epsilon/2, +N\epsilon/2]$.

### 볼츠만 엔트로피와 온도

$$S(E) = k_B \ln \Omega(E)$$

스털링 근사 $\ln n! \approx n\ln n - n$ (대수극한 $N \gg 1$):

$$S = k_B \left[N\ln N - N_+ \ln N_+ - N_- \ln N_-\right]$$

$N_\pm = (N/2) \pm (E/\epsilon)$로 쓰면 이를 정리하면:

$$S = -Nk_B \left[\frac{1+x}{2}\ln\frac{1+x}{2} + \frac{1-x}{2}\ln\frac{1-x}{2}\right]$$

여기서 $x \equiv 2E/(N\epsilon) \in [-1, +1]$은 에너지의 환산 변수. 이것은 **이진 엔트로피 함수**다:

$$\boxed{S = -Nk_B \sum_{\sigma=\pm} p_\sigma \ln p_\sigma}$$

여기서 $p_+ = (1+x)/2$, $p_- = (1-x)/2$는 각 스핀이 $+,-$ 방향일 확률이다.

### 온도 유도

$$\frac{1}{T} = \frac{\partial S}{\partial E}\bigg|_N = \frac{\partial S}{\partial x} \cdot \frac{\partial x}{\partial E} = \frac{\partial S}{\partial x} \cdot \frac{2}{N\epsilon}$$

$\partial S/\partial x$ 계산:

$$\frac{\partial S}{\partial x} = -Nk_B\left[\frac{1}{2}\ln\frac{1+x}{2} + \frac{1}{2} - \frac{1}{2}\ln\frac{1-x}{2} - \frac{1}{2}\right] = -\frac{Nk_B}{2}\ln\frac{1+x}{1-x}$$

따라서:

$$\frac{1}{T} = \frac{2}{N\epsilon} \cdot \left(-\frac{Nk_B}{2}\right)\ln\frac{1+x}{1-x} = -\frac{k_B}{\epsilon}\ln\frac{1+x}{1-x}$$

역수를 취하면:

$$\boxed{T = -\frac{\epsilon}{k_B \ln\left(\frac{1+x}{1-x}\right)} = -\frac{\epsilon}{k_B\ln\frac{N_+}{N_-}}}$$

이를 반전하면 볼츠만 분포를 얻는다:

$$\frac{N_+}{N_-} = e^{-\epsilon/k_BT}$$

$$\boxed{p_+ = \frac{e^{-\epsilon/2k_BT}}{e^{-\epsilon/2k_BT} + e^{+\epsilon/2k_BT}} = \frac{1}{1 + e^{\epsilon/k_BT}}}$$

$\square$

이것이 볼츠만 분포다: 에너지 $+\epsilon/2$와 $-\epsilon/2$ 상태의 확률비가 $e^{-\Delta E/k_BT}$.

**음의 온도**: $N_+ > N_-$이면 $x > 0$이므로 $(1+x)/(1-x) > 1$, $\ln > 0$, 따라서 $T < 0$. 위 스핀이 아래 스핀보다 많은 상태(에너지 상한에 가까울수록)에서 온도가 음수가 된다.

---

## 🧪 실험·관측 증거

### 실험 1: 2상태 스핀계의 $\Omega(E)$, $S(E)$, $T(E)$ 수치 계산

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import comb, gammaln
from scipy.misc import derivative

# ============================================================
# 2상태 스핀계: 미시상태 수, 엔트로피, 온도 계산
# N개의 구별 가능한 스핀, 각 ±ε/2 에너지
# ============================================================

# 파라미터 설정
N = 100           # 스핀 수
epsilon = 1.0e-21  # 에너지 단위 [J] (≈ 원자 에너지 스케일)
k_B = 1.38e-23    # 볼츠만 상수 [J/K]

# N_+ 의 가능한 값: 0 ~ N (정수)
N_plus_arr = np.arange(0, N + 1, dtype=float)
N_minus_arr = N - N_plus_arr

# 에너지 E = (ε/2)(N+ - N-)
E_arr = 0.5 * epsilon * (N_plus_arr - N_minus_arr)
x_arr = 2 * E_arr / (N * epsilon)  # 환산 에너지 x ∈ [-1, 1]

# ============================================================
# 미시상태 수 계산: Ω = C(N, N+)
# log_Omega = log C(N, N+) = log(N!) - log(N+!) - log(N-!)
# gammaln(n+1) = log(n!) 로그 감마 함수 사용 (오버플로 방지)
# ============================================================
log_Omega = gammaln(N + 1) - gammaln(N_plus_arr + 1) - gammaln(N_minus_arr + 1)

# 미시상태 수 (최대 근방에서만 직접 계산, 나머지는 로그 값 사용)
Omega_max = np.exp(log_Omega.max())  # 최댓값 (E=0 근방)
print(f"N={N} 스핀계:")
print(f"  총 미시상태 수 = 2^N = {2**N:.3e}")
print(f"  E=0 (N+=N-=N/2)에서 Ω_max = C({N},{N//2}) = {np.exp(log_Omega.max()):.3e}")
print(f"  E=최대 (N+=N)에서 Ω = C({N},{N}) = {np.exp(log_Omega.min()):.0f}")

# ============================================================
# 볼츠만 엔트로피: S = k_B * ln(Ω)
# ============================================================
S_arr = k_B * log_Omega  # [J/K]

# ============================================================
# 온도: 1/T = ∂S/∂E (수치 미분)
# ============================================================
# 수치 미분: 중앙 차분 (양 끝 제외)
dS_dE = np.gradient(S_arr, E_arr)  # ∂S/∂E

# T = (∂S/∂E)^(-1)
# 0으로 나누기 방지 (E = ±최대에서 ∂S/∂E → ±∞)
T_arr = np.where(np.abs(dS_dE) > 1e-50, 1.0 / dS_dE, np.sign(dS_dE) * 1e50)

# 해석적 온도 (스털링 근사)
x_a = x_arr.copy()
# x = ±1 근방에서 ln 발산 → 수치 처리
x_safe = np.clip(x_a, -0.9999, 0.9999)
T_analytic = -epsilon / (k_B * np.log((1 + x_safe) / (1 - x_safe)))

print(f"\n온도 계산:")
print(f"  E=0에서 T (수치): {T_arr[N//2]:.4f} K  →  T → +∞ 예상")
print(f"  E=-N*ε/2에서 T: {T_arr[0]:.1f} K  →  T → +0 예상 (절대 영도 근방)")
print(f"  E=+N*ε/4에서 T: {T_arr[3*N//4]:.4f} K  (음의 온도 구간 예상)")

# ============================================================
# 시각화: Ω(E), S(E), T(E)
# ============================================================
fig, axes = plt.subplots(2, 2, figsize=(14, 10))
fig.suptitle(f'2상태 스핀계의 열역학 (N={N}, ε={epsilon:.2e} J)',
             fontsize=13, fontweight='bold')

# E 단위 변환: Nε 기준으로 정규화
E_norm = E_arr / (N * epsilon / 2)   # E / (Nε/2) ∈ [-1, 1]

# (1,1) 로그 미시상태 수 ln(Ω)
ax1 = axes[0, 0]
ax1.plot(E_norm, log_Omega, 'b-', lw=2.5, label='$\\ln\\,\\Omega(E)$')
ax1.scatter([0], [log_Omega[N//2]], s=100, color='red', zorder=6,
            label=f'최댓값: ln Ω = {log_Omega[N//2]:.2f} at E=0')
ax1.set_xlabel('환산 에너지 $E/(N\\epsilon/2)$', fontsize=11)
ax1.set_ylabel('$\\ln\\,\\Omega(E)$', fontsize=11)
ax1.set_title('미시상태 수의 로그 $\\ln\\,\\Omega(E)$', fontsize=11)
ax1.legend(fontsize=9)
ax1.grid(True, alpha=0.3)
ax1.text(0.02, 0.1,
         f'E=0: Ω = C(N,N/2) = {np.exp(log_Omega[N//2]):.2e}\n'
         f'E=±최대: Ω = 1\n총 상태수 = 2^N = {2**N:.2e}',
         transform=ax1.transAxes, fontsize=9,
         bbox=dict(boxstyle='round', facecolor='lightyellow', alpha=0.8))

# (1,2) 엔트로피 S(E)
ax2 = axes[0, 1]
ax2.plot(E_norm, S_arr / k_B, 'g-', lw=2.5, label='$S(E)/k_B$')
# 이론적 최댓값: S_max = k_B * N * ln(2)
S_max_theory = N * np.log(2)
ax2.axhline(y=S_max_theory, color='red', lw=1.5, ls='--',
            label=f'최대 엔트로피 = N·ln2 = {S_max_theory:.2f} $k_B$')
ax2.scatter([0], [log_Omega[N//2]], s=100, color='red', zorder=6)
# 접선: ∂S/∂E 시각화 (두 점에서)
for E_pt_idx, col, T_label in [(N//4, 'blue', 'T_low'), (3*N//4, 'orange', 'T_neg')]:
    E_pt = E_norm[E_pt_idx]
    S_pt = S_arr[E_pt_idx] / k_B
    slope = dS_dE[E_pt_idx] / k_B * (N * epsilon / 2)  # dS/dE * dE_norm
    tangent_x = np.array([E_pt - 0.3, E_pt + 0.3])
    tangent_y = S_pt + slope * (tangent_x - E_pt)
    ax2.plot(tangent_x, tangent_y, color=col, lw=1.5, ls=':', alpha=0.8,
             label=f'기울기 ∝ 1/T ({T_label})')

ax2.set_xlabel('환산 에너지 $E/(N\\epsilon/2)$', fontsize=11)
ax2.set_ylabel('$S/k_B$', fontsize=11)
ax2.set_title('볼츠만 엔트로피 $S(E) = k_B\\ln\\Omega(E)$', fontsize=11)
ax2.legend(fontsize=8.5)
ax2.grid(True, alpha=0.3)

# (2,1) 온도 T(E) — 음의 온도 포함
ax3 = axes[1, 0]
# 극단 영역 제외 (T가 발산하는 곳)
valid = (np.abs(T_arr) < 5e4) & (np.abs(E_norm) < 0.95)
ax3.plot(E_norm[valid], T_arr[valid], 'r-', lw=2.5, label='T(E) = $(\\partial S/\\partial E)^{-1}$')
ax3.axhline(y=0, color='black', lw=1.0, alpha=0.6)
ax3.axvline(x=0, color='gray', lw=0.8, ls='--', alpha=0.5,
            label='E=0: T = ±∞ (발산)')

# 음의 온도 영역 강조
ax3.fill_between(E_norm[valid], T_arr[valid], 0,
                 where=(T_arr[valid] < 0), alpha=0.2, color='purple',
                 label='음의 온도 구간 (E > 0)')
ax3.fill_between(E_norm[valid], T_arr[valid], 0,
                 where=(T_arr[valid] > 0), alpha=0.15, color='orange',
                 label='양의 온도 구간 (E < 0)')

ax3.set_xlabel('환산 에너지 $E/(N\\epsilon/2)$', fontsize=11)
ax3.set_ylabel('온도 T [K]', fontsize=11)
ax3.set_title('온도 $T(E) = (\\partial S/\\partial E)^{-1}$', fontsize=11)
ax3.legend(fontsize=8.5, loc='upper right')
ax3.grid(True, alpha=0.3)
ax3.text(0.4, 0.7,
         '음의 온도 (T<0):\nN+ > N- (역전 분포)\n→ 고에너지가 더 많이 점유\n→ 레이저, NMR 포화 상태',
         transform=ax3.transAxes, fontsize=9, color='purple',
         bbox=dict(boxstyle='round', facecolor='lavender', alpha=0.8))

# (2,2) 스핀 점유 확률 vs 온도
ax4 = axes[1, 1]
T_range = np.linspace(-2e4, -100, 200).tolist() + np.linspace(100, 2e4, 200).tolist()
T_range = np.array(sorted(T_range))
p_plus = 1.0 / (1.0 + np.exp(epsilon / (k_B * T_range)))
p_minus = 1 - p_plus

ax4.plot(T_range, p_plus, 'r-', lw=2.5, label='$p_+ = 1/(1+e^{\\epsilon/k_BT})$ (위 스핀)')
ax4.plot(T_range, p_minus, 'b-', lw=2.5, label='$p_- = 1/(1+e^{-\\epsilon/k_BT})$ (아래 스핀)')
ax4.axhline(y=0.5, color='gray', lw=0.8, ls='--')
ax4.axvline(x=0, color='gray', lw=0.8, ls=':')

# 특이점 표시
ax4.annotate('T → +∞: 50/50', xy=(8000, 0.5),
             xytext=(5000, 0.6), fontsize=9,
             arrowprops=dict(arrowstyle='->', color='black'))
ax4.annotate('T → +0: 아래 스핀만', xy=(500, 0.05),
             xytext=(2000, 0.15), fontsize=9,
             arrowprops=dict(arrowstyle='->', color='blue'))
ax4.annotate('T → −0: 위 스핀만\n(음의 온도 극한)', xy=(-500, 0.95),
             xytext=(-8000, 0.7), fontsize=9, color='darkred',
             arrowprops=dict(arrowstyle='->', color='darkred'))

ax4.set_xlabel('온도 T [K]', fontsize=11)
ax4.set_ylabel('점유 확률', fontsize=11)
ax4.set_title('볼츠만 분포 $p_\\pm$ vs 온도', fontsize=11)
ax4.legend(fontsize=9)
ax4.grid(True, alpha=0.3)
ax4.set_ylim(-0.05, 1.05)

plt.tight_layout()
plt.savefig('spin_entropy_temperature.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장 완료: spin_entropy_temperature.png")
```

### 실험 2: 엔트로피 최대화로 볼츠만 분포 도출 — 수치 검증

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import minimize
from scipy.stats import entropy as scipy_entropy

# ============================================================
# 엔트로피 최대화 원리: 에너지 제약 하에서 엔트로피를 최대화하는
# 분포가 볼츠만 분포임을 수치적으로 검증
# 라그랑주 승수법으로 유도 후 수치 최적화로 확인
# ============================================================

k_B = 1.38e-23  # 볼츠만 상수 [J/K]

# ============================================================
# 1. 라그랑주 승수법으로 볼츠만 분포 유도
# ============================================================
# n개의 에너지 준위 {ε_i}, 확률 {p_i}
# 조건: Σ p_i = 1 (정규화)
#       Σ p_i ε_i = <E> (평균 에너지 고정)
# 목표: S = -k_B Σ p_i ln p_i 를 최대화

# 라그랑주 함수:
# L = -k_B Σ p_i ln p_i - λ(Σp_i - 1) - β(Σp_iε_i - <E>)
# ∂L/∂p_i = 0 → -k_B(ln p_i + 1) - λ - βε_i = 0
# → p_i = exp(-1 - λ/k_B) · exp(-βε_i/k_B)
# 정규화 조건 → p_i = exp(-βε_i) / Z  여기서 Z = Σ exp(-βε_i)
# β = 1/(k_B T) (라그랑주 승수가 역온도임을 보임)

print("라그랑주 승수법 유도:")
print("  목표: max S = -k_B Σ p_i ln p_i")
print("  조건: Σ p_i = 1, Σ p_i ε_i = <E>")
print("  해: p_i = exp(-ε_i/k_BT) / Z  (볼츠만 분포)")
print("  여기서 Z = Σ exp(-ε_i/k_BT) 는 분배함수")
print()

# ============================================================
# 2. 수치 최적화로 검증: 3준위계
# ============================================================
n_levels = 6    # 에너지 준위 수
epsilon_unit = 1.0e-21  # 에너지 단위 [J]

# 에너지 준위 설정 (등간격)
energies = np.arange(n_levels) * epsilon_unit  # ε_0=0, ε_1=ε, ..., ε_{n-1}=(n-1)ε

T_target = 5000.0   # 목표 온도 [K] (에너지 제약에 대응)
beta_target = 1.0 / (k_B * T_target)

# 해석적 볼츠만 분포
Z_target = np.sum(np.exp(-beta_target * energies))
p_boltzmann = np.exp(-beta_target * energies) / Z_target
E_mean_target = np.dot(p_boltzmann, energies)

print(f"검증 온도: T = {T_target:.0f} K")
print(f"에너지 준위: {energies/epsilon_unit} × ε  (ε = {epsilon_unit:.2e} J)")
print(f"볼츠만 분포 p_i = {np.round(p_boltzmann, 4)}")
print(f"목표 평균 에너지: <E> = {E_mean_target/epsilon_unit:.4f} ε")

# 수치 최적화: 엔트로피 최대화
def neg_entropy(p_log):
    """음의 섀넌 엔트로피 (최소화 목표)"""
    p = np.exp(p_log)   # log-space에서 최적화 (p>0 보장)
    p = p / p.sum()     # 정규화
    return np.sum(p * np.log(p + 1e-300))  # -S/k_B

def energy_constraint(p_log):
    """에너지 제약: <E> - E_target = 0"""
    p = np.exp(p_log)
    p = p / p.sum()
    return np.dot(p, energies) - E_mean_target

def norm_constraint(p_log):
    """정규화 제약: Σp_i = 1"""
    p = np.exp(p_log)
    return p.sum() - 1.0

# 초기 추측: 균일 분포
p0_log = np.log(np.ones(n_levels) / n_levels)

from scipy.optimize import minimize
result = minimize(
    neg_entropy, p0_log,
    method='SLSQP',
    constraints=[
        {'type': 'eq', 'fun': norm_constraint},
        {'type': 'eq', 'fun': energy_constraint}
    ],
    options={'ftol': 1e-14, 'maxiter': 1000}
)

p_optimal_raw = np.exp(result.x)
p_optimal = p_optimal_raw / p_optimal_raw.sum()

print(f"\n수치 최적화 결과 (엔트로피 최대화):")
print(f"최적 분포 p_i = {np.round(p_optimal, 4)}")
print(f"볼츠만 분포 p_i = {np.round(p_boltzmann, 4)}")
print(f"최대 엔트로피(수치): S/k_B = {-result.fun:.6f}")
print(f"볼츠만 엔트로피: S/k_B = {-np.sum(p_boltzmann * np.log(p_boltzmann)):.6f}")
print(f"분포 최대 오차: {np.max(np.abs(p_optimal - p_boltzmann)):.2e}")

# ============================================================
# 3. 여러 온도에서 분포 형태 비교
# ============================================================
T_values_dist = [500, 2000, 5000, 20000]
colors_dist = ['#1565C0', '#2E7D32', '#F57F17', '#B71C1C']

fig, axes = plt.subplots(2, 2, figsize=(14, 10))
fig.suptitle('볼츠만 분포: 엔트로피 최대화의 귀결', fontsize=13, fontweight='bold')

# (1,1) 온도별 확률 분포
ax1 = axes[0, 0]
x_levels = np.arange(n_levels)
width = 0.18
for i, (T, col) in enumerate(zip(T_values_dist, colors_dist)):
    beta = 1.0 / (k_B * T)
    Z = np.sum(np.exp(-beta * energies))
    p = np.exp(-beta * energies) / Z
    ax1.bar(x_levels + i * width, p, width, color=col, alpha=0.8,
            label=f'T={T:.0f}K')

ax1.set_xlabel('에너지 준위 인덱스', fontsize=11)
ax1.set_ylabel('점유 확률 $p_i$', fontsize=11)
ax1.set_title('온도별 볼츠만 분포 $p_i = e^{-\\varepsilon_i/k_BT}/Z$', fontsize=11)
ax1.legend(fontsize=9)
ax1.grid(True, alpha=0.3, axis='y')
ax1.set_xticks(x_levels + 1.5 * width)
ax1.set_xticklabels([f'ε_{i}' for i in range(n_levels)])

# (1,2) 로그 확률 vs 에너지 (직선이면 볼츠만)
ax2 = axes[0, 1]
for T, col in zip(T_values_dist, colors_dist):
    beta = 1.0 / (k_B * T)
    Z = np.sum(np.exp(-beta * energies))
    p = np.exp(-beta * energies) / Z
    log_p = np.log(p)
    ax2.plot(energies / epsilon_unit, log_p, 'o-', color=col, lw=2,
             label=f'T={T:.0f}K, 기울기=-1/(k_BT)={-beta/1e21:.2f} /ε')
    # 직선 피팅 (기울기 = -β)
    fit = np.polyfit(energies / epsilon_unit, log_p, 1)

ax2.set_xlabel('에너지 $\\varepsilon_i/\\epsilon$', fontsize=11)
ax2.set_ylabel('$\\ln\\,p_i$', fontsize=11)
ax2.set_title('$\\ln\\,p_i$ vs $\\varepsilon_i$: 직선 → 볼츠만 확인', fontsize=11)
ax2.legend(fontsize=8.5)
ax2.grid(True, alpha=0.3)
ax2.text(0.02, 0.08, '직선 기울기 = $-1/(k_BT)$\n이것이 볼츠만 분포의 지문',
         transform=ax2.transAxes, fontsize=9,
         bbox=dict(boxstyle='round', facecolor='lightyellow'))

# (2,1) 수치 최적화 vs 볼츠만 비교 (T=5000K)
ax3 = axes[1, 0]
T_cmp = 5000.0
beta_cmp = 1.0 / (k_B * T_cmp)
Z_cmp = np.sum(np.exp(-beta_cmp * energies))
p_bolt_cmp = np.exp(-beta_cmp * energies) / Z_cmp

# 수치 엔트로피 최대화
E_mean_cmp = np.dot(p_bolt_cmp, energies)

result_cmp = minimize(
    neg_entropy, np.log(np.ones(n_levels)/n_levels),
    method='SLSQP',
    constraints=[
        {'type': 'eq', 'fun': lambda pl: np.exp(pl).sum() - 1},
        {'type': 'eq', 'fun': lambda pl: np.dot(np.exp(pl)/np.exp(pl).sum(), energies) - E_mean_cmp}
    ],
    options={'ftol': 1e-14, 'maxiter': 2000}
)
p_opt_cmp = np.exp(result_cmp.x)
p_opt_cmp /= p_opt_cmp.sum()

xpos = np.arange(n_levels)
ax3.bar(xpos - 0.2, p_bolt_cmp, 0.35, label='볼츠만 분포 (해석)', color='blue', alpha=0.7)
ax3.bar(xpos + 0.2, p_opt_cmp, 0.35, label='엔트로피 최대화 (수치)', color='red', alpha=0.7)
ax3.set_xlabel('에너지 준위', fontsize=11)
ax3.set_ylabel('확률', fontsize=11)
ax3.set_title(f'T={T_cmp:.0f}K: 볼츠만 = 엔트로피 최대화 검증', fontsize=11)
ax3.legend(fontsize=9)
ax3.grid(True, alpha=0.3, axis='y')
ax3.set_xticks(xpos)
ax3.set_xticklabels([f'ε_{i}' for i in range(n_levels)])
max_err = np.max(np.abs(p_bolt_cmp - p_opt_cmp))
ax3.text(0.6, 0.8, f'최대 오차: {max_err:.2e}\n(수치 정밀도 한계)',
         transform=ax3.transAxes, fontsize=10,
         bbox=dict(boxstyle='round', facecolor='lightgreen', alpha=0.9))

# (2,2) 분배함수 Z와 자유에너지 F
ax4 = axes[1, 1]
T_range_Z = np.linspace(200, 20000, 500)
Z_arr = np.array([np.sum(np.exp(-1/(k_B*T) * energies)) for T in T_range_Z])
F_arr = -k_B * T_range_Z * np.log(Z_arr)   # F = -k_BT ln Z
S_from_Z = np.array([
    -np.sum(p * np.log(p + 1e-300))
    for T in T_range_Z
    for p in [np.exp(-energies/(k_B*T)) / np.sum(np.exp(-energies/(k_B*T)))]
])

ax4_twin = ax4.twinx()
ax4.plot(T_range_Z, Z_arr, 'b-', lw=2.5, label='분배함수 $Z(T)$')
ax4_twin.plot(T_range_Z, S_from_Z, 'r-', lw=2.5,
              label='엔트로피 $S = -k_B\\Sigma p\\ln p$')

ax4.set_xlabel('온도 T [K]', fontsize=11)
ax4.set_ylabel('분배함수 Z', fontsize=11, color='blue')
ax4_twin.set_ylabel('엔트로피 $S/k_B$', fontsize=11, color='red')
ax4.set_title('분배함수 $Z(T)$와 섀넌 엔트로피', fontsize=11)
ax4.tick_params(axis='y', labelcolor='blue')
ax4_twin.tick_params(axis='y', labelcolor='red')

lines1, labels1 = ax4.get_legend_handles_labels()
lines2, labels2 = ax4_twin.get_legend_handles_labels()
ax4.legend(lines1 + lines2, labels1 + labels2, fontsize=9)
ax4.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('boltzmann_distribution_verification.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장 완료: boltzmann_distribution_verification.png")

# 최종 검증 요약
print("\n" + "="*55)
print("볼츠만 분포 = 엔트로피 최대화 검증 요약")
print("="*55)
print(f"T = {T_target:.0f} K에서:")
print(f"  해석 p_i (볼츠만) = {np.round(p_boltzmann, 5)}")
print(f"  수치 p_i (max S)  = {np.round(p_optimal, 5)}")
print(f"  최대 절대 오차   = {np.max(np.abs(p_optimal - p_boltzmann)):.2e}")
print(f"\n결론: 에너지 제약 하에서 엔트로피를 최대화하면 볼츠만 분포가 나온다.")
print(f"      온도 T는 에너지 제약 조건의 라그랑주 승수 β = 1/(k_BT) 로 출현한다.")
```

---

## 🔬 경계

**2상태 모델의 한계:**
1. **에너지 상한의 존재**: 2상태계는 에너지 상한($E_{max} = N\epsilon/2$)을 갖기 때문에 음의 온도가 가능하다. 연속 에너지 스펙트럼(자유 입자)에서는 음의 온도가 불가능하다.
2. **상호작용 없음**: 스핀 간 상호작용을 무시했다. 상호작용이 있으면 이징 모델(Ising model)이 필요하며 상전이가 발생한다.
3. **열평형 가정**: 볼츠만 분포는 계가 열저장소와 열평형 상태에 있다고 가정한다. 비평형 계(레이저 활성 매질의 역전 분포)는 이 범주를 벗어난다.
4. **구별 가능성**: 스핀들이 구별 가능하다고 가정했다. 불가분한 동일 입자들에서는 페르미-디락 또는 보즈-아인슈타인 통계가 필요하다.

**스털링 근사의 한계**: $N \gg 1$ 에서만 유효. $N \sim O(1)$ 에서는 정확한 팩토리얼이 필요하다.

---

## 🧬 횡단 원리

**정보 이론**: 볼츠만 엔트로피 $S = -k_B \sum p_i \ln p_i$ 는 섀넌 엔트로피 $H = -\sum p_i \log_2 p_i$ 와 $S = k_B \ln 2 \cdot H$ 의 관계. 열역학적 엔트로피 = 섀넌의 정보 엔트로피에 볼츠만 상수를 곱한 것.

**최대 엔트로피 원리(MaxEnt)**: 제약 조건하에서 가장 많은 정보를 담는 분포는 볼츠만 분포다. 이것은 Jaynes (1957)가 열역학을 베이즈 추론의 특수 사례로 재해석한 관점이다.

**양자 통계**: 페르미온(반정수 스핀)의 분포는 페르미-디락: $p_i = 1/(e^{(E_i-\mu)/k_BT} + 1)$. 보존(정수 스핀)의 분포는 보즈-아인슈타인: $p_i = 1/(e^{(E_i-\mu)/k_BT} - 1)$. 두 경우 모두 고온 극한에서 볼츠만으로 수렴.

**신경망 이론**: 볼츠만 머신(Boltzmann Machine)은 볼츠만 분포를 학습 목적함수로 사용하는 확률적 신경망이다. 자유에너지 최소화가 학습에 해당한다.

---

## 🪜 창발

온도와 엔트로피라는 거시 개념이 미시에서 어떻게 출현하는가?

**미시 수준**: $N$개의 스핀, 각각 결정론적(또는 양자역학적 확률적) 상태. $10^{23}$개의 자유도.

**메조 수준**: 에너지 $E$가 고정될 때 이 에너지에 해당하는 미시상태 수 $\Omega(E)$가 존재. $\ln \Omega$ 가 거시 엔트로피.

**창발의 핵심**: 에너지 보존만 있으면 **자연히 볼츠만 분포로 이완**된다. 이것은 외부 메커니즘이 아니라 $\Omega(E)$가 가장 큰 상태로의 통계적 구동(statistical driving)이다. 이 구동의 기울기가 온도의 역수 $1/T = \partial(\ln\Omega)/\partial E$.

**창발 요약**:
- 미시: 스핀 ↑↓ + 에너지 보존
- 창발: $\Omega(E)$ → $S(E) = k_B\ln\Omega$ → $T = (\partial S/\partial E)^{-1}$
- 거시: 볼츠만 분포 $p_i = e^{-E_i/k_BT}/Z$, 자유에너지 $F = -k_BT\ln Z$

---

## 📐 예측·반증

**예측 1**: 2상태계에서 $E=0$은 온도 $T \to \pm\infty$ 에 해당한다.

$\partial S/\partial E|_{E=0} = 0$ (엔트로피 최댓값에서 기울기 0) → $T = 1/0 = \pm\infty$. 이것은 "무한 온도" 상태로, $T=+\infty$ 와 $T=-\infty$ 가 같은 물리 상태를 가리킨다.

**예측 2**: 열이 자발적으로 음의 온도 물체에서 양의 온도 물체로 흐른다.

엔트로피 증가 법칙에서: $\Delta S = \delta Q(1/T_{cold} - 1/T_{hot}) > 0$. $T_{neg} < 0$ 이면 $1/T_{neg} < 0 < 1/T_{pos}$이므로 열이 음의 온도 물체에서 빠져나가야 엔트로피가 증가한다. 즉 음의 온도 물체가 "더 뜨겁다". 이것은 Purcell & Pound (1951)의 핵 스핀 역전 분포 실험으로 확인됐다.

**예측 3**: 볼츠만 분포에서 $\ln p_i$ 는 $\varepsilon_i$의 선형 함수이고 기울기가 $-1/(k_BT)$ 이다. 이것은 수치 실험에서 직접 확인된다.

---

## 🤔 다음 질문

거시 온도가 미시 분포의 역기울기임을 알았다. 이제:

1. **분배함수 $Z = \sum e^{-\varepsilon_i/k_BT}$ 하나로 모든 열역학 함수를 유도할 수 있는가?** → [다음 문서](./05-synthesis.md)에서 $Z \to F \to S \to T$ 사슬 전체를 수치 검증
2. **상호작용하는 스핀계에서 상전이가 어떻게 나타나는가?** (이징 모델, 몬테카를로 시뮬레이션)
3. **음의 온도는 열역학 제2법칙을 위반하는가?** (결론: 위반하지 않음. 단, 열흐름 방향이 역전됨)
4. **페르미-디락, 보즈-아인슈타인 분포는 볼츠만 분포에서 어떻게 분기하는가?** (동일 입자의 불가분성)

---

🧩 **Principle** — 온도는 측정 조작적 개념이 아니라 $T \equiv (\partial S/\partial E)^{-1}$ 으로 정의되는 **분포의 성질**이다. 2상태 스핀계에서 이 정의는 볼츠만 분포를 낳고, 음의 온도라는 예측 가능한 결과를 준다.

🔬 **Boundary** — 2상태 모델은 에너지 상한을 가정한다. 연속 에너지 스펙트럼, 스핀 간 상호작용, 양자 통일 통계가 필요한 극저온·고밀도 영역에서 이 모델은 수정이 필요하다.

🪜 **Emergence** — 볼츠만 분포는 "가정"이 아니라 에너지 제약하에서 섀넌 엔트로피를 최대화하는 분포로 도출된다. 온도 $T$는 에너지 제약의 라그랑주 승수 $\beta = 1/(k_BT)$로서 미시 최적화 문제에서 창발한다.

---

## 🤔 연습문제

### 문제 1 (기초)
$N = 50$개 스핀계에서 $N_+ = 35$ 일 때: (a) $\Omega = \binom{50}{35}$를 직접 계산하라(로그 감마 함수 활용). (b) 엔트로피 $S = k_B \ln \Omega$를 구하라. (c) $N_+ = 36$일 때와 비교해 $T = (\Delta S/\Delta E)^{-1}$를 근사적으로 구하라. 이 온도는 양수인가 음수인가, 왜 그런가?

<details><summary>해설</summary>

**(a) 미시상태 수 계산**

로그 감마 함수를 이용하면 $\ln\Omega = \ln\binom{50}{35} = \ln(50!) - \ln(35!) - \ln(15!)$.

스털링 근사 $\ln n! \approx n\ln n - n$을 적용하면:

$$\ln\Omega \approx 50\ln50 - 50 - 35\ln35 + 35 - 15\ln15 + 15$$

각 항: $50\ln50 = 50\times3.912 = 195.60$, $35\ln35 = 35\times3.555 = 124.43$, $15\ln15 = 15\times2.708 = 40.62$.

$$\ln\Omega \approx 195.60 - 0 - 124.43 - 15\times(-1+1) - 40.62 = 195.60 - 124.43 - 40.62 = 30.55$$

보다 정확하게는: $\ln\binom{50}{35} = \ln\binom{50}{15}$이며 로그 감마 함수로 정확히 계산하면 $\ln\Omega \approx 30.49$, $\Omega \approx e^{30.49} \approx 1.78\times10^{13}$.

**(b) 엔트로피 계산**

$$S = k_B\ln\Omega \approx (1.38\times10^{-23})\times 30.49 \approx 4.21\times10^{-22}\,\text{J/K}$$

**(c) 온도 추정**

$N_+ = 36$ 일 때 $\ln\binom{50}{36} = \ln\binom{50}{14}$를 계산한다.

비율 공식: $\binom{50}{36}/\binom{50}{35} = (50-35)/(36) = 15/36$이므로:

$$\ln\Omega(N_+=36) = \ln\Omega(N_+=35) + \ln\frac{15}{36} = 30.49 + \ln(0.4167) = 30.49 - 0.875 = 29.61$$

$S(N_+=36) = k_B \times 29.61$. 에너지 변화 $\Delta E = \epsilon$ (위 스핀 하나 추가 시 에너지 $+\epsilon$ 증가). 엔트로피 변화 $\Delta S = k_B(29.61 - 30.49) = -0.875 k_B$.

$$T = \left(\frac{\Delta S}{\Delta E}\right)^{-1} = \frac{\epsilon}{-0.875 k_B} < 0$$

**온도가 음수이다.** 이 상태는 $N_+ = 35 > N_- = 15$이므로 위 스핀이 아래 스핀보다 많다 — 에너지가 $N\epsilon/2$의 절반($E=0$)을 넘은 상태다. 에너지를 더 높이면($N_+$ 증가) 오히려 $\Omega$가 감소($S$가 감소)하므로 $\partial S/\partial E < 0$, 즉 $T < 0$이 된다. 이것은 역전 분포(population inversion)의 열역학적 특성이다.

$\square$

</details>

### 문제 2 (심화)
열저장소($T$)와 접촉한 2상태계에서 자유에너지 $F = -k_BT\ln Z$를 분배함수로 계산하고, $S = -\partial F/\partial T$, $E = F + TS$, $C = \partial E/\partial T$ 를 해석적으로 유도하라. 비열 $C = k_B (\epsilon/2k_BT)^2 \text{sech}^2(\epsilon/2k_BT)$ 을 도출하고 이것이 슈트키 비열(Schottky anomaly)임을 논하라.

<details><summary>해설</summary>

**분배함수 계산**

에너지 준위를 $-\epsilon/2$ (아래, $\downarrow$)와 $+\epsilon/2$ (위, $\uparrow$)로 설정한다:

$$Z = e^{\epsilon/(2k_BT)} + e^{-\epsilon/(2k_BT)} = 2\cosh\!\left(\frac{\epsilon}{2k_BT}\right)$$

**헬름홀츠 자유에너지**:

$$F = -k_BT\ln Z = -k_BT\ln\!\left[2\cosh\!\left(\frac{\epsilon}{2k_BT}\right)\right]$$

**내부 에너지** $E = -\partial\ln Z/\partial\beta$ ($\beta = 1/k_BT$):

$$\ln Z = \ln 2 + \ln\cosh\!\left(\frac{\beta\epsilon}{2}\right)$$

$$E = -\frac{\partial}{\partial\beta}\ln Z = -\frac{\epsilon}{2}\tanh\!\left(\frac{\epsilon}{2k_BT}\right)$$

저온 $T\to0$에서 $E \to -\epsilon/2$ (바닥상태), 고온 $T\to\infty$에서 $E \to 0$ ($\tanh\to0$).

**엔트로피** $S = -\partial F/\partial T$:

$$S = k_B\ln\!\left[2\cosh\!\left(\frac{\epsilon}{2k_BT}\right)\right] - \frac{\epsilon}{2T}\tanh\!\left(\frac{\epsilon}{2k_BT}\right)$$

검증: $E = F + TS$에 대입하면 성립한다. 고온 한계에서 $S \to k_B\ln 2$ (두 상태 등확률), 저온에서 $S \to 0$ (3법칙).

**비열** $C = \partial E/\partial T$:

$$C = \frac{\partial}{\partial T}\!\left[-\frac{\epsilon}{2}\tanh\!\left(\frac{\epsilon}{2k_BT}\right)\right] = -\frac{\epsilon}{2}\cdot\text{sech}^2\!\left(\frac{\epsilon}{2k_BT}\right)\cdot\left(-\frac{\epsilon}{2k_BT^2}\right)$$

$$\boxed{C = k_B\left(\frac{\epsilon}{2k_BT}\right)^2 \text{sech}^2\!\left(\frac{\epsilon}{2k_BT}\right)}$$

**슈트키 이상(Schottky anomaly) 논의**

$u = \epsilon/(2k_BT)$로 정의하면 $C = k_B u^2 \text{sech}^2 u$.

- $T\to0$ ($u\to\infty$): $\text{sech}^2 u \approx 4e^{-2u} \to 0$, $C \to 0$ (상태들이 완전히 얼어붙음)
- $T\to\infty$ ($u\to0$): $u^2\text{sech}^2 u \approx u^2 \to 0$, $C \to 0$ (모든 상태 등확률, 에너지 변화 없음)
- 중간 온도 $k_BT \approx 0.42\,\epsilon$ ($u \approx 1.20$)에서 최대 $C_{max} \approx 0.44\,k_B$.

이 **비열의 봉우리(이상)**가 슈트키 이상이다. 고체 물리에서 두 에너지 준위가 가까운 시스템(자성 불순물, 핵 스핀, 일부 결정 결함)에서 특정 온도에서 비열이 비정상적으로 높아지는 현상을 설명한다. 봉우리 온도는 $k_BT \approx 0.42\,\epsilon$이므로 에너지 간격 $\epsilon$을 실험으로 측정하는 수단이 된다.

$\square$

</details>

### 문제 3 (논문 비평)
Purcell & Pound (1951, *Phys. Rev.* 81, 279)의 음의 절대 온도 관측 논문을 검토하라. 그들이 핵 스핀 역전 분포를 어떻게 준비했는지, 어떻게 음의 온도를 측정했는지 서술하라. 음의 온도 상태가 열역학 제2법칙에 모순되지 않음을 엔트로피 기준으로 설명하라. 현대의 극냉 원자 기체 실험에서의 음의 온도 관측(Braun et al. 2013)과 비교하라.

<details><summary>해설</summary>

**Purcell & Pound (1951)의 실험**

그들은 LiF 결정의 핵 스핀계($^7\text{Li}$ 핵)를 사용했다. 실험 절차:

1. **준비 단계**: 강한 외부 자기장 $B_0$에서 LiF를 충분히 평형화하여 스핀이 $+m_I$ 상태(낮은 에너지)에 더 많이 분포하는 정상 볼츠만 분포를 만든다.

2. **자기장 빠른 반전**: 자기장을 스핀 이완 시간($\sim$ 초 단위)보다 훨씬 빠르게($\sim$ 밀리초) 반전시킨다. 스핀 분포는 변하지 않지만 에너지 준위가 반전된다 — 이제 고에너지 상태에 더 많은 스핀이 있는 역전 분포가 된다.

3. **음의 온도 측정**: 핵 자기 공명(NMR) 신호의 흡수 대 방출 비를 측정해 분포를 결정했다. $N_+/N_- = e^{-\epsilon/k_BT}$ 관계에서 $N_+ > N_-$이면 $T < 0$임을 확인했다. 측정된 음의 온도는 약 $-350\,\mu\text{K}$ (절대값, 핵 스핀 에너지 척도 기준)였다.

**음의 온도가 제2법칙에 모순되지 않음**

클라우지우스의 제2법칙: 열은 자발적으로 뜨거운 곳에서 차가운 곳으로만 흐른다.

엔트로피 언어로: 열이 온도 $T_1$에서 $T_2$로 흐를 때 총 엔트로피 변화 $\Delta S_{total} = \delta Q (1/T_2 - 1/T_1) \geq 0$.

음의 온도에서 $1/T_{neg} < 0 < 1/T_{pos}$이다. 음의 온도 물체와 양의 온도 물체가 접촉하면, 열이 음의 온도 쪽에서 빠져나갈 때 $\delta Q < 0$ (음의 온도 물체에서 방출)이면 $\Delta S = |\delta Q|(1/T_{pos} - 1/|T_{neg}|)$... 더 직접적으로:

음의 온도 물체의 엔트로피는 에너지가 감소할 때 **증가**한다 ($\partial S/\partial E < 0$). 따라서 음의 온도 물체는 에너지를 방출하고 싶어하고 양의 온도 물체에 열을 줄 때 전체 엔트로피가 증가한다. 이것은 "음의 온도가 무한 양의 온도보다도 더 뜨겁다"는 개념과 일치하며 제2법칙을 위반하지 않는다.

**Braun et al. (2013)과의 비교**

Braun 등은 광격자 안의 초냉각 루비듐-87 원자($^{87}\text{Rb}$) 기체에서 음의 온도를 구현했다. Purcell-Pound 실험과 근본 원리는 같지만 두 가지 핵심 차이가 있다:

1. **운동 에너지 자유도 포함**: Purcell-Pound에서는 스핀 내부 자유도만 음의 온도를 가졌다. Braun 등은 원자의 **운동 에너지**까지 포함하는 계에서 음의 온도를 실현했다 — 에너지에 상한이 있는 격자 밴드 구조 덕분에 가능했다.

2. **규모와 기술**: Purcell-Pound의 핵 스핀 이완은 수십 초로 충분히 긴 관측 창을 주었다. Braun 등의 극냉 원자는 수십 밀리초의 짧은 수명이지만 $\sim 10^5$개 원자를 동시에 이미징할 수 있었다.

두 실험 모두 **에너지 상한이 있는 계**에서만 음의 온도가 가능하다는 핵심을 보여주며, 음의 온도가 순수히 열역학적으로 일관된 개념임을 확인했다.

$\square$

</details>

---

<div align="center">

[◀ 이전: 반데르발스 임계점](./03-van-der-waals-critical.md) · [📚 README](../README.md) · [다음: 종합 ▶](./05-synthesis.md)

</div>
