# 🔥 열용량과 비열: $C_V$와 $C_P$의 차이는 왜 존재하는가

*"같은 열을 넣어도 상황에 따라 온도 상승이 다르다 — 이것은 부주의가 아니라 물리다."*

---

## 🎯 핵심 질문

철 1 kg을 가열하면 물 1 kg을 가열하는 것보다 온도가 훨씬 빠르게 오른다. 더 나아가, 같은 기체라도 부피를 고정하고 가열할 때와 압력을 고정하고 가열할 때 "같은 온도 상승"에 필요한 열이 다르다.

> **핵심 질문: 정적 열용량 $C_V$와 정압 열용량 $C_P$는 왜 다른가? 그 차이 $C_P - C_V$는 어떤 물리적 의미를 갖는가?**

답의 핵심: 정압 과정에서는 가한 열의 일부가 기체 팽창 일($P\Delta V$)에 소비되어 내부에너지를 올리는 데 쓰이지 않는다. 이 "낭비되는" 에너지가 정확히 이상기체에서 $nR$에 해당하며, 이것이 마이어 관계 $C_P - C_V = nR$의 본질이다.

---

## 🌍 어디서 나타나나

**공학 설계**: 터빈과 압축기는 대기압 조건(등압)에서 작동하므로 $C_P$를 사용한다. 반면 밀폐 실린더에서 폭발하는 내연기관의 순간 연소는 근사적으로 등적이므로 $C_V$를 사용한다.

**기상학**: 상승하는 공기 덩어리는 등압 과정이 아니라 단열 과정이지만, 비열의 비 $\gamma = C_P/C_V$가 단열 지수를 결정한다. 건조 단열 감률 $\Gamma = g/C_P$에서 $C_P$가 직접 등장한다.

**소재 개발**: 신소재의 열 특성을 파악할 때 시차 주사 열량계(DSC)는 정압 조건에서 $C_P(T)$를 측정한다. 고온 세라믹, 배터리 소재, 상변이 재료의 설계에 핵심이다.

**우주 과학**: 별의 내부 구조를 모델링할 때 플라즈마의 $C_V$와 $C_P$, 이온화 에너지가 포함된 유효 비열을 사용한다. 대류 안정성 조건이 $\gamma$에 의존한다.

---

## 🔍 직관의 함정

**함정 1 — "$C_P > C_V$인 것은 당연하다"**: "정압에서 기체가 팽창하니 더 가열해야 한다"는 말은 정성적으로 옳지만, 왜 그 차이가 정확히 $nR$인지를 설명하지 못한다. 정량적 유도 없이 수식을 암기하는 것은 이해가 아니다.

**함정 2 — "고체와 액체는 $C_P \approx C_V$"**: 고체와 액체의 열팽창 계수가 매우 작으므로 $C_P \approx C_V$이지만, 완전히 같지는 않다. 그 차이는 열팽창 계수 $\alpha$와 등온 압축률 $\kappa_T$로 표현된다: $C_P - C_V = \frac{TV\alpha^2}{\kappa_T}$. 이것은 일반적 마이어 관계이다.

**함정 3 — "비열은 물질 고유의 상수"**: 비열은 온도, 압력, 심지어 상(phase)에 따라 변한다. 물의 비열은 0°C 근방에서 최솟값을 가지고, 철의 비열은 퀴리 온도 근방에서 이상 거동을 보인다. "상수"로 취급하는 것은 좁은 온도 범위에서의 근사이다.

---

## ⚙️ 제1원리 유도

### 1단계: 정적 열용량 $C_V$ 정의

시스템의 온도를 $dT$만큼 올리는 데 필요한 열을 $\delta Q$라 하면, **열용량**은 다음으로 정의한다:

$$C \equiv \lim_{\Delta T \to 0} \frac{\delta Q}{\Delta T}$$

그러나 $\delta Q$는 경로에 의존하므로 조건을 명시해야 한다. **정적 조건** ($dV = 0$)에서 일이 없으므로 ($\delta W = P\,dV = 0$):

$$dU = \delta Q_V \implies \delta Q_V = dU$$

따라서:

$$\boxed{C_V \equiv \left(\frac{\partial U}{\partial T}\right)_V}$$

$C_V$는 내부에너지의 온도 미분이므로, 순수하게 내부에너지의 온도 의존성을 반영한다. $\square$

### 2단계: 엔탈피 $H$ 도입과 정압 열용량 $C_P$ 정의

정압 조건 ($dP = 0$)에서 제1법칙:

$$dU = \delta Q_P - P\,dV$$

$$\delta Q_P = dU + P\,dV$$

정압에서 $P$가 상수이므로:

$$\delta Q_P = dU + d(PV) = d(U + PV)$$

**엔탈피** $H \equiv U + PV$를 정의하면:

$$\delta Q_P = dH$$

따라서:

$$\boxed{C_P \equiv \left(\frac{\partial H}{\partial T}\right)_P}$$

$C_P$는 엔탈피의 온도 미분이다. $\square$

### 3단계: 마이어 관계 $C_P - C_V = nR$ (이상기체)

$H = U + PV = U + nRT$ (이상기체 $PV = nRT$ 사용)

양변을 $T$로 편미분하되 $P$ 고정:

$$C_P = \left(\frac{\partial H}{\partial T}\right)_P = \left(\frac{\partial U}{\partial T}\right)_P + nR$$

이상기체에서 내부에너지 $U$는 온도만의 함수임을 줄 팽창 실험(→ ch2-03)에서 확인한다:

$$\left(\frac{\partial U}{\partial T}\right)_P = \left(\frac{\partial U}{\partial T}\right)_V = C_V$$

따라서:

$$\boxed{C_P - C_V = nR}$$

이 관계는 1842년 마이어(Julius Robert von Mayer)가 실험 데이터를 분석하여 발견했고, 이후 열의 일당량 결정에 기여했다. $\square$

### 4단계: 일반적 마이어 관계 (모든 물질)

이상기체가 아닌 일반 물질에 대해서는 내부에너지가 부피에도 의존하므로 추가 항이 생긴다:

$$C_P - C_V = \left[\left(\frac{\partial U}{\partial V}\right)_T + P\right]\left(\frac{\partial V}{\partial T}\right)_P$$

열팽창 계수 $\alpha = \frac{1}{V}\left(\frac{\partial V}{\partial T}\right)_P$와 등온 압축률 $\kappa_T = -\frac{1}{V}\left(\frac{\partial V}{\partial P}\right)_T$를 도입하면:

$$\boxed{C_P - C_V = \frac{TV\alpha^2}{\kappa_T}}$$

이상기체에서 $\alpha = 1/T$, $\kappa_T = 1/P$를 대입하면 $C_P - C_V = TV \cdot (1/T)^2 / (1/P) = PV/T = nR$로 환원된다. $\square$

### 5단계: 비열비 $\gamma$와 자유도

단원자 이상기체: $U = \frac{3}{2}nRT$ (병진 자유도 3개 × $\frac{1}{2}kT$ × $N_A$)

$$C_V = \frac{3}{2}nR, \quad C_P = \frac{5}{2}nR, \quad \gamma = \frac{C_P}{C_V} = \frac{5}{3} \approx 1.667$$

이원자 이상기체 (상온, 회전 포함): $U = \frac{5}{2}nRT$

$$C_V = \frac{5}{2}nR, \quad C_P = \frac{7}{2}nR, \quad \gamma = \frac{7}{5} = 1.4$$

다원자 비선형 분자: 자유도 $f = 6$ (병진 3 + 회전 3):

$$\gamma = \frac{f+2}{f} = \frac{8}{6} = \frac{4}{3} \approx 1.333$$

---

## 🧪 실험·관측 증거

### 실험 1 — 다양한 기체의 $C_P/C_V$ 측정과 마이어 관계 검증

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import linregress

R = 8.314  # J/(mol·K)

# 실험 데이터: 다양한 기체의 Cp, Cv (J/mol/K), 상온 1atm
# 출처: NIST Chemistry WebBook (근사값)
gases = {
    'He':   {'Cp': 20.79, 'Cv': 12.47, 'dof': 3, 'type': '단원자'},
    'Ar':   {'Cp': 20.79, 'Cv': 12.47, 'dof': 3, 'type': '단원자'},
    'N2':   {'Cp': 29.12, 'Cv': 20.80, 'dof': 5, 'type': '이원자'},
    'O2':   {'Cp': 29.38, 'Cv': 21.07, 'dof': 5, 'type': '이원자'},
    'H2':   {'Cp': 28.84, 'Cv': 20.52, 'dof': 5, 'type': '이원자'},
    'CO2':  {'Cp': 37.11, 'Cv': 28.82, 'dof': 7, 'type': '선형삼원자'},
    'H2O':  {'Cp': 33.59, 'Cv': 25.28, 'dof': 6, 'type': '비선형삼원자'},
    'CH4':  {'Cp': 35.31, 'Cv': 27.00, 'dof': 6, 'type': '다원자'},
}

print("기체\t\tCp\tCv\tCp-Cv\t오차(vs R)\t이론 γ\t실험 γ")
print("-" * 75)
for name, data in gases.items():
    diff = data['Cp'] - data['Cv']
    error_pct = abs(diff - R) / R * 100
    gamma_exp = data['Cp'] / data['Cv']
    f = data['dof']
    gamma_theory = (f + 2) / f
    print(f"{name:8s}\t{data['Cp']:.2f}\t{data['Cv']:.2f}\t{diff:.2f}\t"
          f"{error_pct:.1f}%\t\t{gamma_theory:.3f}\t{gamma_exp:.3f}")

print(f"\n기체 상수 R = {R:.3f} J/(mol·K)")
print("→ Cp - Cv ≈ R 성립 (1~4% 오차는 이상기체 근사 한계)")

# 마이어 관계 그래프
cp_vals = [g['Cp'] for g in gases.values()]
cv_vals = [g['Cv'] for g in gases.values()]
names = list(gases.keys())

slope, intercept, r_value, p_value, std_err = linregress(cv_vals, cp_vals)

fig, axes = plt.subplots(1, 2, figsize=(13, 5))

# Cp vs Cv
colors = ['#e74c3c', '#e74c3c', '#3498db', '#3498db', '#3498db',
          '#2ecc71', '#9b59b6', '#f39c12']
for i, (name, cp, cv) in enumerate(zip(names, cp_vals, cv_vals)):
    axes[0].scatter(cv, cp, color=colors[i], s=80, zorder=5)
    axes[0].annotate(name, (cv, cp), textcoords='offset points',
                     xytext=(5, 5), fontsize=9)

cv_fit = np.linspace(10, 30, 100)
axes[0].plot(cv_fit, cv_fit + R, 'k--', linewidth=2,
             label=f'$C_P = C_V + R$ (이론)')
axes[0].plot(cv_fit, slope * cv_fit + intercept, 'r-', alpha=0.6,
             label=f'선형 피팅 (기울기={slope:.3f}, $R^2$={r_value**2:.4f})')
axes[0].set_xlabel('$C_V$ (J/mol·K)')
axes[0].set_ylabel('$C_P$ (J/mol·K)')
axes[0].set_title('마이어 관계 검증: $C_P = C_V + R$')
axes[0].legend(fontsize=9)
axes[0].grid(True, alpha=0.3)

# γ 비교
dofs = [g['dof'] for g in gases.values()]
gamma_theory = [(f + 2) / f for f in dofs]
gamma_exp = [g['Cp'] / g['Cv'] for g in gases.values()]

x = np.arange(len(names))
width = 0.35
axes[1].bar(x - width/2, gamma_theory, width, label='이론 γ = (f+2)/f',
            color='steelblue', alpha=0.8)
axes[1].bar(x + width/2, gamma_exp, width, label='실험 γ = Cp/Cv',
            color='coral', alpha=0.8)
axes[1].set_xticks(x)
axes[1].set_xticklabels(names, rotation=30)
axes[1].set_ylabel('γ = $C_P/C_V$')
axes[1].set_title('비열비 γ: 이론 vs 실험')
axes[1].legend()
axes[1].grid(True, alpha=0.3, axis='y')

plt.tight_layout()
plt.savefig('heat_capacity.png', dpi=150, bbox_inches='tight')
plt.show()
```

**해석**: $C_P - C_V$가 모든 기체에서 $R = 8.314\,\mathrm{J/(mol\cdot K)}$에 1~4% 이내로 일치한다. 이탈은 분자 간 인력 등 실제 기체 효과에서 비롯된다. 비열비 $\gamma$는 분자의 자유도에 정확히 대응한다.

### 실험 2 — 온도에 따른 비열 변화 (쇼트키 이상과 등분배 정리 한계)

```python
import numpy as np
import matplotlib.pyplot as plt

R = 8.314

# 수소(H2)의 Cv/R 온도 의존성 (실험 데이터 근사)
# 저온: 병진만 활성 (3/2)
# 중온: 회전 활성화 (5/2)
# 고온: 진동 활성화 (7/2)
def cv_H2_approx(T):
    """H2의 Cv/R 근사 모델 (연속 활성화 근사)"""
    # 회전 특성 온도 θ_rot ≈ 85 K
    # 진동 특성 온도 θ_vib ≈ 6140 K
    theta_rot = 85.0
    theta_vib = 6140.0

    cv = 1.5  # 병진: 3/2

    # 회전 기여 (근사: sigmoid)
    rot_activation = 1 / (1 + np.exp(-(T - theta_rot * 2) / (theta_rot)))
    cv += 1.0 * rot_activation  # 선형분자 회전: 1R (2자유도 - 1/2R 각각이 아니라 합이 R)

    # 진동 기여 (아인슈타인 모델)
    x = theta_vib / T
    vib_contrib = np.where(T > 100, x**2 * np.exp(x) / (np.exp(x) - 1)**2, 0)
    cv += vib_contrib

    return cv

T_range = np.logspace(1.5, 4.5, 300)
cv_vals = cv_H2_approx(T_range)

fig, ax = plt.subplots(figsize=(10, 6))
ax.semilogx(T_range, cv_vals, 'b-', linewidth=2.5, label='H₂ $C_V/R$ (아인슈타인 모델)')
ax.axhline(y=1.5, color='gray', linestyle=':', alpha=0.7, label='병진만: 3/2')
ax.axhline(y=2.5, color='orange', linestyle=':', alpha=0.7, label='병진+회전: 5/2')
ax.axhline(y=3.5, color='red', linestyle=':', alpha=0.7, label='병진+회전+진동: 7/2')
ax.axvline(x=85, color='green', linestyle='--', alpha=0.5, label='θ_rot ≈ 85 K')
ax.axvline(x=6140, color='purple', linestyle='--', alpha=0.5, label='θ_vib ≈ 6140 K')

# 실험 데이터 점 (대략적 값)
T_exp = [20, 50, 100, 200, 300, 500, 1000, 2000, 5000]
cv_exp = [1.5, 1.5, 2.0, 2.45, 2.50, 2.52, 2.58, 2.80, 3.20]
ax.scatter(T_exp, cv_exp, color='red', s=60, zorder=5, label='실험값 (대략)')

ax.set_xlabel('온도 T (K)', fontsize=12)
ax.set_ylabel('$C_V / R$', fontsize=12)
ax.set_title('H₂의 비열비 온도 의존성\n(자유도의 단계적 활성화)', fontsize=13)
ax.set_ylim([1.0, 4.5])
ax.legend(loc='upper left', fontsize=9)
ax.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('cv_temperature_dependence.png', dpi=150, bbox_inches='tight')
plt.show()

print("H₂ 비열의 단계적 활성화:")
print(f"  상온(300K): Cv/R ≈ {cv_H2_approx(300):.2f} (≈ 5/2 회전 활성)")
print(f"  고온(5000K): Cv/R ≈ {cv_H2_approx(5000):.2f} (진동 부분 활성)")
print("→ 비열은 온도와 함께 변화함 — 등분배는 고전적 근사")
```

**해석**: 비열은 온도에 따라 계단식으로 증가한다. 저온에서는 회전·진동 자유도가 양자역학적으로 "동결"되어 기여하지 않는다. 이것이 등분배 정리의 한계이자 양자 통계역학이 필요한 이유이다.

---

## 🔬 경계

- **저온 한계**: 절대 영도 부근에서 비열은 $0$으로 수렴한다 (네른스트-플랑크 정리, 제3법칙의 귀결). 등분배 정리는 $kT \gg \hbar\omega$ 인 고전 극한에서만 성립한다.
- **상변이**: 상전이점에서 비열은 불연속이거나 발산한다 (예: 2차 상전이에서 $C_P \propto |T - T_c|^{-\alpha}$). 임계 현상에서 비열은 단순 열용량을 넘어선 임계 지수로 기술된다.
- **빠른 과정**: 음속보다 빠른 과정 (충격파)에서는 열역학 평형이 성립하지 않아 비열이 정의되지 않는다.
- **실제 기체**: 분자 간 인력·반발력, 분자 크기 효과 등으로 $C_P - C_V \neq nR$이 된다. 반데르발스 기체에서 교정항이 필요하다.

---

## 🧬 횡단 원리

**통계역학 (등분배 정리)**: 각 이차형 에너지 자유도에 평균 $\frac{1}{2}kT$의 에너지가 배분된다. $C_V$의 값이 자유도 수에 정확히 비례하는 것이 이 원리의 거시적 표현이다.

**양자역학**: 진동 자유도가 저온에서 동결되는 현상은 에너지 양자화 $E_n = (n+\frac{1}{2})\hbar\omega$의 직접 귀결이다. $kT \ll \hbar\omega$이면 기저 상태만 점유되어 자유도가 기여하지 못한다.

**고체물리 (듀롱-프티 법칙)**: 단순 고체에서 각 원자는 3D 조화 진동자이므로 $C_V = 3R$ (몰). 이것이 1819년 발견된 듀롱-프티 법칙이며, 등분배 정리의 귀결이다.

---

## 🪜 창발

정압 열용량 $C_P$가 정적 열용량 $C_V$보다 크다는 사실은 거시적 창발 현상이다. 미시적으로는 단지 분자가 충돌하여 운동 에너지를 교환할 뿐이지만, 거시적으로 "압력을 유지하기 위해 기체가 팽창한다"는 집단 행동이 추가적인 에너지 소모를 낳는다. $C_P - C_V = nR$은 이 집단적 팽창 행동의 에너지 대가를 정확히 정량화한다.

---

## 📐 예측·반증

**예측 1**: 단원자 이상기체($\gamma = 5/3$)와 이원자 이상기체($\gamma = 7/5$)를 혼합하면 혼합 기체의 $\gamma$는 몰 분율 가중 평균 $C_V, C_P$에서 계산되어야 한다.

**예측 2**: 마이어 관계 $C_P - C_V = nR$은 기체의 종류(단원자, 이원자, 다원자)와 무관하게 항상 $nR$이다. 기체 상수 $R$의 보편성이 열용량 차에 반영된다.

**반증 조건**: 이상기체 조건이 잘 만족되는 희박 기체에서 $C_P - C_V$가 $nR$에서 5% 이상 벗어나고 그 원인을 분자 간 상호작용으로 설명할 수 없다면, 마이어 관계는 수정되어야 한다.

---

## 🤔 다음 질문

$C_V$와 $C_P$를 알면 이상기체의 내부에너지를 온도의 함수로 쓸 수 있다. 그런데 이상기체는 정확히 어떤 상태방정식을 만족하며, 내부에너지가 부피에 의존하지 않는다는 것을 실험적으로 어떻게 확인하는가?

→ **[다음: 이상기체 ▶](./03-ideal-gas.md)**

---

🧩 **Principle** — 정적 조건에서 $C_V = (\partial U/\partial T)_V$, 정압 조건에서 $C_P = (\partial H/\partial T)_P$. 이상기체에서 마이어 관계 $C_P - C_V = nR$이 성립하며, 그 차이는 정압 팽창에서 기체가 하는 일 $P\Delta V = nR\Delta T$에 해당한다.

🔬 **Boundary** — 저온 양자 효과로 비열이 $0$에 수렴하고, 상전이 근방에서 비열이 발산한다. 등분배 정리는 $kT \gg \hbar\omega$ 인 고전 극한에서의 근사이다.

🪜 **Emergence** — $C_P > C_V$라는 거시 현상은 압력 유지를 위한 기체의 집단적 팽창 행동에서 창발한다. 비열비 $\gamma = C_P/C_V$는 분자의 자유도 구조를 거시 열역학 데이터에 새겨넣는다.

---

## 🤔 연습문제

### 문제 1 (기초)

이원자 이상기체($\gamma = 7/5$) 2 몰이 있다. (a) $C_V$와 $C_P$를 구하라. (b) 정압 조건에서 온도를 100 K 올리는 데 필요한 열과, 정적 조건에서 같은 온도 변화에 필요한 열을 구하라. (c) 두 경우의 내부에너지 변화를 비교하라.

<details><summary>해설</summary>

(a) 이원자 이상기체, 자유도 $f = 5$:

$$C_V = \frac{5}{2}nR = \frac{5}{2}(2)(8.314) = 41.57\,\mathrm{J/K}$$
$$C_P = \frac{7}{2}nR = \frac{7}{2}(2)(8.314) = 58.20\,\mathrm{J/K}$$

(b) 정압 과정, $\Delta T = 100\,\mathrm{K}$:

$$Q_P = C_P \Delta T = 58.20 \times 100 = 5820\,\mathrm{J}$$

정적 과정:

$$Q_V = C_V \Delta T = 41.57 \times 100 = 4157\,\mathrm{J}$$

(c) 두 경우 모두 이상기체이므로 $U = U(T)$. 따라서 $\Delta T = 100\,\mathrm{K}$이면:

$$\Delta U = C_V \Delta T = 4157\,\mathrm{J}$$

두 경로에서 **내부에너지 변화는 동일**하다. 정압 과정에서 추가로 들어간 열 $5820 - 4157 = 1663\,\mathrm{J} = nR\Delta T$는 팽창 일로 소모된다. $\square$

</details>

### 문제 2 (심화)

반데르발스 기체 $(P + a n^2/V^2)(V - nb) = nRT$에서 내부에너지가 부피에도 의존함을 보이고, 이 경우 마이어 관계를 일반화하라.

<details><summary>해설</summary>

반데르발스 기체에서 열역학 항등식:

$$\left(\frac{\partial U}{\partial V}\right)_T = T\left(\frac{\partial P}{\partial T}\right)_V - P$$

반데르발스 상태방정식에서 $P = \frac{nRT}{V - nb} - \frac{an^2}{V^2}$이므로:

$$\left(\frac{\partial P}{\partial T}\right)_V = \frac{nR}{V - nb}$$

따라서:

$$\left(\frac{\partial U}{\partial V}\right)_T = T \cdot \frac{nR}{V-nb} - \left(\frac{nRT}{V-nb} - \frac{an^2}{V^2}\right) = \frac{an^2}{V^2} > 0$$

분자 간 인력($a > 0$)으로 인해 부피가 증가할 때 내부에너지가 증가한다 (분자를 서로 멀리 떼어놓는 데 에너지 필요).

일반적 마이어 관계 $C_P - C_V = \frac{TV\alpha^2}{\kappa_T}$에서 반데르발스 기체의 $\alpha$와 $\kappa_T$를 구하면:

$$\alpha = \frac{1}{V}\left(\frac{\partial V}{\partial T}\right)_P \approx \frac{nR/P}{V} + O(a/V^2), \quad \kappa_T \approx \frac{1}{P} - O(a/V^2)$$

1차 보정:

$$C_P - C_V \approx nR\left(1 + \frac{2an}{RTV}\right)^{-1} \approx nR\left(1 - \frac{2an}{RTV}\right)$$

온도가 높거나 부피가 크면 $C_P - C_V \to nR$로 이상기체 극한이 회복된다. $\square$

</details>

### 문제 3 (논문 비평)

한 논문에서 "헬륨($\gamma = 5/3$)과 아르곤($\gamma = 5/3$)은 같은 비열비를 가지므로, 이들의 혼합 기체도 정확히 $\gamma = 5/3$이다"라고 주장한다. 이 주장이 항상 성립하는지 검토하고, 혼합 기체의 비열비 계산법을 제시하라.

<details><summary>해설</summary>

**주장 검토**: 헬륨과 아르곤은 모두 단원자 이상기체이므로 각각 $\gamma = 5/3$이다. 혼합 기체의 $C_V$와 $C_P$:

$$C_{V,\text{mix}} = x_{\text{He}} C_{V,\text{He}} + x_{\text{Ar}} C_{V,\text{Ar}} = x_{\text{He}} \cdot \frac{3}{2}R + x_{\text{Ar}} \cdot \frac{3}{2}R = \frac{3}{2}R$$

$$C_{P,\text{mix}} = x_{\text{He}} C_{P,\text{He}} + x_{\text{Ar}} C_{P,\text{Ar}} = \frac{5}{2}R$$

$$\gamma_{\text{mix}} = \frac{5/2\,R}{3/2\,R} = \frac{5}{3}$$

같은 자유도를 가진 단원자 기체끼리의 혼합이므로 논문의 주장은 이 경우에는 맞다. 그러나 **일반적으로는 틀리다**.

**반례**: 헬륨($f=3$, $\gamma=5/3$)과 질소($f=5$, $\gamma=7/5$)의 혼합 (등몰):

$$C_{V,\text{mix}} = 0.5 \cdot \frac{3}{2}R + 0.5 \cdot \frac{5}{2}R = 2R$$
$$C_{P,\text{mix}} = 0.5 \cdot \frac{5}{2}R + 0.5 \cdot \frac{7}{2}R = 3R$$
$$\gamma_{\text{mix}} = \frac{3R}{2R} = 1.5$$

이것은 헬륨의 $5/3 \approx 1.667$과 질소의 $7/5 = 1.4$ 중 어느 쪽도 아니다. 비열비는 단순 가중 평균이 아니라 $C_P/C_V$이며, 분자가 다른 자유도를 가질 때는 중간값이 나온다. $\square$

</details>

---

<div align="center">

[◀ 이전: 제1법칙](./01-first-law.md) · [📚 README](../README.md) · [다음: 이상기체 ▶](./03-ideal-gas.md)

</div>
