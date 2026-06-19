# 🔥 준정적·가역·비가역: 시간의 화살이 꺾이는 자리

*"자연은 결코 서두르지 않는다. 그러나 그것이 돌아오지 않는다는 뜻은 아니다 — 단지 실제로는 결코 돌아오지 않을 뿐이다."*

---

## 🎯 핵심 질문

열역학을 처음 배울 때 교과서는 "가역 과정(reversible process)"을 당연한 듯 소개한다. 피스톤을 무한히 천천히 밀면 가역이라고 한다. 그런데 "무한히 천천히"가 실제로 무슨 뜻인가? 그리고 가역이 가능하다면 왜 우리는 깨진 달걀이 저절로 복원되는 것을 보지 못하는가?

> **가역 과정은 수학적으로 왜 극한(limit)인가? 그리고 모든 실제 과정이 비가역일 수밖에 없다면, 그것이 엔트로피와 시간의 방향에 대해 무엇을 알려주는가?**

이 절의 답은 간결하다. 가역은 평형 다양체(equilibrium manifold) 위에서만 정의되는 이상적 경로이고, 실제 과정은 항상 그 다양체 밖을 지나며, 그 이탈이 바로 엔트로피 생성(entropy production)을 낳는다. 엔트로피 생성은 시간이 한 방향으로만 흐른다는 사실의 열역학적 언어이다.

---

## 🌍 어디서 나타나나

준정적·가역·비가역의 구분은 열역학의 거의 모든 응용에서 나타난다.

- **열기관 효율**: 카르노 정리(Carnot theorem)는 동일한 두 열원 사이에서 작동하는 모든 열기관 중 가역 기관의 효율이 최대임을 보인다. 실제 증기 터빈과 냉장고 설계에서 비가역 손실을 정량화하는 기준이 된다.
- **화학 반응**: 전기화학 전지에서 가역 전압(open-circuit voltage)은 깁스 자유에너지 변화 $\Delta G$로부터 직접 나오고, 실제 방전 전압은 항상 그보다 낮다. 그 차이가 비가역 손실이다.
- **생명 과정**: 세포 내 ATP 합성효소는 양성자 농도 기울기를 이용해 ATP를 합성한다. 이 과정은 가역에 가깝도록 진화적으로 최적화되어 있으나 완전 가역은 아니며, 그 비가역 엔트로피 생성이 생물이 "일을 하기 위해 지불하는 대가"이다.
- **우주론**: 빅뱅 이후 우주의 엔트로피는 단조 증가한다. 이것이 시간의 화살(arrow of time)이 존재하는 이유에 대한 가장 심층적인 열역학적 서술이다.

---

## 🔍 직관의 함정

**함정 1 — "천천히 하면 가역이다"**

"준정적(quasistatic)"과 "가역(reversible)"을 동의어로 혼동하는 것은 교과서에서도 흔한 실수이다. 준정적은 과정의 *속도*에 관한 조건이고, 가역은 *마찰·비평형 이완 손실*까지 포함하는 더 강한 조건이다. 점성 유체를 무한히 천천히 저으면 준정적이지만 마찰열이 발생하므로 비가역이다. 준정적은 가역의 필요조건이지 충분조건이 아니다.

**함정 2 — "엔트로피는 열을 받아야만 증가한다"**

줄 자유팽창(Joule free expansion)에서 이상 기체는 열도 일도 교환하지 않는다($Q = 0$, $W = 0$). 그런데 엔트로피는 증가한다. 이것은 엔트로피가 "받은 열의 누적"이 아니라 계의 *내부 상태*에 관한 양임을 보여준다. 클라우지우스의 $dS = \delta Q_{\text{rev}}/T$는 가역 경로에서의 정의이지 일반적인 엔트로피 변화 공식이 아니다.

**함정 3 — "가역 과정이 최선이면 그냥 다 가역으로 하면 되지 않나"**

가역 과정은 무한히 오랜 시간이 걸린다. 단위 시간당 출력(power)은 가역에서 0이 된다. 실용 열기관은 효율과 출력 사이의 트레이드오프를 다룬다 — 이것이 유한-시간 열역학(finite-time thermodynamics)의 출발점이다.

---

## ⚙️ 제1원리 유도

### 1. 평형 상태와 상태 공간

열역학적 평형 상태는 소수의 거시 변수 $(U, V, N, \ldots)$로 완전히 기술된다. 이 변수들의 공간을 **상태 공간(state space)** 또는 **평형 다양체(equilibrium manifold)** $\mathcal{E}$라 하자.

단순 순수 물질의 경우 $\mathcal{E}$는 $(U, V)$ 공간에서 상태 방정식 $f(P,V,T)=0$이 만족되는 2차원 곡면이다. 예컨대 이상 기체에서는 $PV = nRT$가 $\mathcal{E}$를 정의한다.

### 2. 준정적 과정의 정의

**정의 (준정적 과정):** 계의 상태 경로 $\gamma: [0,1] \to \mathcal{E}$가 모든 $t \in [0,1]$에서 평형 다양체 위에 있을 때, 즉

$$\gamma(t) \in \mathcal{E} \quad \forall t,$$

이 과정을 준정적이라 한다.

이것이 "무한히 느린" 과정의 수학적 의미이다. 현실에서는 이완 시간(relaxation time) $\tau_{\text{eq}}$에 비해 과정의 특성 시간 $\tau_{\text{proc}}$이 매우 길어야 한다:

$$\boxed{\tau_{\text{proc}} \gg \tau_{\text{eq}}}$$

이 조건이 만족될 때, 계는 매 순간 평형에 "거의" 있으며 $P$, $T$ 같은 세기 변수(intensive variable)가 계 전체에 걸쳐 균일하게 정의된다.

준정적 과정에서 부피 일(PdV work)은 적분으로 잘 정의된다:

$$W_{\text{qs}} = \int_\gamma P \, dV.$$

비준정적 과정에서는 $P$가 균일하게 정의되지 않으므로 이 적분 자체가 성립하지 않는다.

### 3. 가역 과정의 조건

**정의 (가역 과정):** 계와 환경 전체(우주 전체)가 과정을 반대로 거쳤을 때 어떠한 흔적도 남지 않는 과정이다. 수학적으로는:

$$\Delta S_{\text{universe}} = \Delta S_{\text{system}} + \Delta S_{\text{surroundings}} = 0.$$

가역 과정이 되려면 두 조건이 동시에 필요하다:

1. **준정적**: 계가 항상 평형 다양체 위에 있을 것.
2. **마찰 없음(frictionless)**: 기계적·열적 비평형 이완에 의한 에너지 소산이 없을 것.

준정적이지만 비가역인 예: 고온 저장체 $T_H$와 직접 접촉한 계가 $T_H \gg T$인 상태에서 천천히 열을 받는 경우. 과정은 준정적일 수 있으나 유한한 온도 차이에 의한 열전도는 비가역 엔트로피를 생성한다.

### 4. 클라우지우스 부등식의 유도

클라우지우스 부등식은 열역학 제2법칙의 가장 정밀한 적분 형태이다.

**보조 정리**: 카르노 기관의 효율은 작동 물질에 무관하며 열원 온도만의 함수이다.

$$\eta_{\text{Carnot}} = 1 - \frac{T_C}{T_H}.$$

이를 이용한다. 임의의 순환 과정을 고려하자. 계가 각 단계에서 온도 $T_i$의 열원으로부터 열 $\delta Q_i$를 받는다고 하자.

각 열교환 단계를 카르노 기관으로 보조하여 단일 열원(온도 $T_0$의 기준 열원)과만 열을 교환하도록 변환할 수 있다. 이 보조 카르노 기관이 기준 열원에서 받아야 하는 열은 $\delta Q_{0,i} = T_0 \, \delta Q_i / T_i$이다.

전체 순환에 걸쳐 계가 한 순 일은 $W_{\text{net}} = \oint \delta Q$이고, 보조 카르노 기관을 포함한 결합 계가 기준 열원에서 받은 총 열은

$$Q_0 = T_0 \oint \frac{\delta Q}{T}.$$

이 결합 계는 순환 후 원래 상태로 돌아오므로 내부에너지 변화는 0이다. 열역학 제2법칙(켈빈-플랑크 서술)에 의하면 단일 열원에서 열을 받아 전부 일로 변환하는 것은 불가능하므로:

$$Q_0 \leq 0 \implies T_0 \oint \frac{\delta Q}{T} \leq 0.$$

$T_0 > 0$이므로:

$$\boxed{\oint \frac{\delta Q}{T} \leq 0}$$

등호는 순환 과정이 가역일 때, 부등호는 비가역일 때 성립한다. $\square$

### 5. 엔트로피 함수의 존재와 엔트로피 생성

클라우지우스 부등식의 가역 등호 조건에서:

$$\oint_{\text{rev}} \frac{\delta Q}{T} = 0.$$

이는 $\delta Q_{\text{rev}}/T$가 완전 미분(exact differential)임을 의미한다. 따라서 상태함수 $S$가 존재하여:

$$dS = \frac{\delta Q_{\text{rev}}}{T}.$$

임의의 과정(가역이든 비가역이든)에서 상태 $A \to B$로의 엔트로피 변화는:

$$\Delta S = S_B - S_A = \int_{A \to B,\, \text{rev}} \frac{\delta Q}{T}.$$

이 값은 경로에 무관하게 정해진다(상태함수이므로). 그러나 실제 비가역 과정에서:

$$\int_{A \to B,\, \text{irrev}} \frac{\delta Q}{T} < \Delta S.$$

이를 **엔트로피 생성(entropy production)** $\sigma$로 쓴다:

$$\boxed{\sigma = \Delta S - \int \frac{\delta Q}{T} \geq 0}$$

$\sigma = 0$은 가역 과정, $\sigma > 0$은 비가역 과정이다. 고립계($\delta Q = 0$)에서는:

$$\Delta S_{\text{isolated}} \geq 0.$$

이것이 제2법칙의 미시·거시를 막론한 핵심 결과이며, **시간의 화살**의 열역학적 언어이다. $\square$

### 6. 줄 자유팽창의 분석

이상 기체 $n$몰이 부피 $V_i$에 갇혀 있고, 옆에 진공 용기(부피 $V_f - V_i$)가 있다. 차단벽을 제거하면 기체는 진공 속으로 팽창한다.

**에너지 분석**: 외부 압력이 없으므로 $W = 0$. 단열 용기이므로 $Q = 0$. 따라서 $\Delta U = 0$.

이상 기체에서 $U$는 온도만의 함수이므로 $\Delta T = 0$. 초기 온도와 최종 온도가 같다.

**엔트로피 변화 계산**: 엔트로피는 상태함수이므로, 동일한 초기·최종 상태를 잇는 *가역 등온팽창* 경로를 이용해 계산한다.

$$\Delta S = \int_{T,\,\text{rev}} \frac{\delta Q}{T} = \frac{Q_{\text{rev}}}{T}.$$

가역 등온팽창에서 $\Delta U = 0$이므로 $Q_{\text{rev}} = W_{\text{rev}} = nRT \ln(V_f/V_i)$. 따라서:

$$\boxed{\Delta S = nR \ln\frac{V_f}{V_i} > 0.}$$

그런데 실제 자유팽창에서 계는 $Q = 0$을 외부로부터 받았다. 따라서 엔트로피 생성은:

$$\sigma = \Delta S - \frac{Q}{T} = nR \ln\frac{V_f}{V_i} - 0 = nR \ln\frac{V_f}{V_i} > 0.$$

자유팽창은 비가역 과정의 극단적 예이다. 일도 열도 교환되지 않지만 엔트로피는 생성된다. 이는 엔트로피가 "열의 부산물"이 아니라 계의 내부 배위(microstate distribution)에 관한 고유한 상태량임을 확증한다. $\square$

---

## 🧪 실험·관측 증거

### 실험 1 — 준정적 등온팽창 vs 자유팽창: 엔트로피 변화 수치 비교

아래 코드는 이상 기체 1몰이 $V_i \to V_f = 2V_i$로 팽창할 때 두 극단적 과정(준정적 등온팽창, 줄 자유팽창)에서의 $P$-$V$ 경로와 엔트로피 변화를 시각화한다.

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.gridspec as gridspec

# 상수
R = 8.314  # J/(mol·K)
n = 1.0    # mol
T = 300.0  # K (등온)

# 부피 범위
V_i = 1.0e-3   # m³ (1 L)
V_f = 2.0e-3   # m³ (2 L)

# ── 1. 준정적 등온팽창 ─────────────────────────────────────────────
V_qs = np.linspace(V_i, V_f, 500)
P_qs = n * R * T / V_qs  # 이상 기체 상태 방정식

# 일: W = ∫P dV
W_qs = np.trapz(P_qs, V_qs)

# 등온팽창에서 ΔU = 0 → Q = W
Q_qs = W_qs

# 엔트로피 변화: dS = δQ_rev/T 를 수치 적분
dS_qs = np.cumsum(np.diff(P_qs * V_qs / T + np.zeros(len(V_qs) - 1)) * 0)  # placeholder
# 정확한 계산: ΔS = ∫(δQ_rev/T) = ∫(P/T)dV (등온에서 P/T = nR/V)
integrand_qs = n * R / V_qs  # = P/T = nR/V
delta_S_qs = np.cumsum(np.concatenate(([0], np.diff(V_qs) * integrand_qs[:-1])))
# 해석적 검증
delta_S_analytical = n * R * np.log(V_qs / V_i)

# ── 2. 줄 자유팽창 ────────────────────────────────────────────────
# 중간 상태가 없음 (비평형) — 초기·최종 상태만 존재
# 엔트로피 변화는 상태함수이므로 동일: ΔS = nR ln(V_f/V_i)
delta_S_free_final = n * R * np.log(V_f / V_i)
# 과정 중 계는 비평형 상태 → P, T가 정의되지 않음 (점선으로 표시)

# ── 3. 엔트로피 생성 비교 ─────────────────────────────────────────
# 준정적 등온팽창: σ = ΔS - Q/T = 0 (가역)
sigma_qs = delta_S_analytical[-1] - Q_qs / T
# 자유팽창: σ = ΔS - 0/T = ΔS
sigma_free = delta_S_free_final - 0.0

# ── 4. 시각화 ─────────────────────────────────────────────────────
fig = plt.figure(figsize=(14, 10))
gs = gridspec.GridSpec(2, 2, hspace=0.4, wspace=0.35)

# (a) P-V 선도
ax1 = fig.add_subplot(gs[0, 0])
ax1.plot(V_qs * 1e3, P_qs / 1e3, 'b-', lw=2.5, label='준정적 등온 ($PV=nRT$)')
ax1.plot([V_i * 1e3, V_f * 1e3], [n * R * T / V_i / 1e3, n * R * T / V_f / 1e3],
         'r--', lw=2, alpha=0.7, label='자유팽창 (비평형, 경로 미정의)')
ax1.scatter([V_i * 1e3, V_f * 1e3],
            [n * R * T / V_i / 1e3, n * R * T / V_f / 1e3],
            color='red', zorder=5, s=80)
ax1.annotate('초기 상태', (V_i * 1e3, n * R * T / V_i / 1e3),
             textcoords="offset points", xytext=(5, 5), fontsize=9)
ax1.annotate('최종 상태', (V_f * 1e3, n * R * T / V_f / 1e3),
             textcoords="offset points", xytext=(5, -15), fontsize=9)
ax1.set_xlabel('부피 $V$ (L)', fontsize=11)
ax1.set_ylabel('압력 $P$ (kPa)', fontsize=11)
ax1.set_title('(a) P-V 선도', fontsize=12, fontweight='bold')
ax1.legend(fontsize=9)
ax1.grid(True, alpha=0.3)

# (b) 엔트로피 변화 누적
ax2 = fig.add_subplot(gs[0, 1])
ax2.plot(V_qs * 1e3, delta_S_analytical, 'b-', lw=2.5, label='준정적 등온')
ax2.plot(V_qs * 1e3, delta_S_analytical, 'b--', lw=1, alpha=0.3)
ax2.axhline(y=delta_S_free_final, color='r', lw=2.5, ls='-.',
            label=f'자유팽창 (최종값: {delta_S_free_final:.4f} J/K)')
ax2.scatter([V_f * 1e3], [delta_S_free_final], color='red', zorder=5, s=80)
ax2.set_xlabel('부피 $V$ (L)', fontsize=11)
ax2.set_ylabel('$\\Delta S$ (J/K)', fontsize=11)
ax2.set_title('(b) 엔트로피 변화 $\\Delta S$', fontsize=12, fontweight='bold')
ax2.legend(fontsize=9)
ax2.grid(True, alpha=0.3)

# (c) 엔트로피 생성 σ
ax3 = fig.add_subplot(gs[1, 0])
# 준정적 등온에서 누적 σ = ΔS - ∫δQ/T = 0 (수치 오차 수준)
sigma_cumulative_qs = delta_S_analytical - np.cumsum(
    np.concatenate(([0], np.diff(V_qs) * integrand_qs[:-1])))
ax3.plot(V_qs * 1e3, np.abs(sigma_cumulative_qs), 'b-', lw=2.5,
         label=f'준정적 등온: σ ≈ {sigma_qs:.2e} J/K (≈0)')
ax3.axhline(y=sigma_free, color='r', lw=2.5, ls='-.',
            label=f'자유팽창: σ = {sigma_free:.4f} J/K')
ax3.set_xlabel('부피 $V$ (L)', fontsize=11)
ax3.set_ylabel('엔트로피 생성 $\\sigma$ (J/K)', fontsize=11)
ax3.set_title('(c) 엔트로피 생성 $\\sigma$', fontsize=12, fontweight='bold')
ax3.legend(fontsize=9)
ax3.grid(True, alpha=0.3)
ax3.set_yscale('symlog', linthresh=1e-10)

# (d) 비교 막대 그래프
ax4 = fig.add_subplot(gs[1, 1])
labels = ['준정적\n등온팽창', '자유팽창']
delta_S_vals = [delta_S_analytical[-1], delta_S_free_final]
sigma_vals = [abs(sigma_qs), sigma_free]
Q_over_T_vals = [Q_qs / T, 0.0]

x = np.arange(len(labels))
width = 0.28
bars1 = ax4.bar(x - width, delta_S_vals, width, label='$\\Delta S$', color='steelblue', alpha=0.85)
bars2 = ax4.bar(x, Q_over_T_vals, width, label='$Q/T$', color='seagreen', alpha=0.85)
bars3 = ax4.bar(x + width, sigma_vals, width, label='$\\sigma = \\Delta S - Q/T$',
                color='tomato', alpha=0.85)

ax4.set_xticks(x)
ax4.set_xticklabels(labels, fontsize=10)
ax4.set_ylabel('J/K', fontsize=11)
ax4.set_title('(d) $\\Delta S$, $Q/T$, $\\sigma$ 비교', fontsize=12, fontweight='bold')
ax4.legend(fontsize=9)
ax4.grid(True, alpha=0.3, axis='y')

# 수치 레이블
for bar in [*bars1, *bars2, *bars3]:
    h = bar.get_height()
    if h > 1e-8:
        ax4.text(bar.get_x() + bar.get_width() / 2, h + 0.002,
                 f'{h:.4f}', ha='center', va='bottom', fontsize=8)

fig.suptitle('이상 기체 팽창: 준정적 등온 vs 줄 자유팽창\n'
             f'$n={n}$ mol, $T={T}$ K, $V_i={V_i*1e3:.0f}$ L → $V_f={V_f*1e3:.0f}$ L',
             fontsize=13, fontweight='bold')

plt.savefig('quasistatic_vs_free_expansion.png', dpi=150, bbox_inches='tight')
plt.show()

# 수치 요약 출력
print("=" * 55)
print("        준정적 등온팽창   |   줄 자유팽창")
print("=" * 55)
print(f"  ΔS    {delta_S_analytical[-1]:>10.4f} J/K   |   {delta_S_free_final:.4f} J/K")
print(f"  Q/T   {Q_qs/T:>10.4f} J/K   |   {0.0:.4f} J/K")
print(f"  σ     {abs(sigma_qs):>10.2e} J/K   |   {sigma_free:.4f} J/K")
print("=" * 55)
print(f"\n해석적 검증: nR ln(2) = {n*R*np.log(2):.6f} J/K")
```

두 과정의 초기·최종 상태가 완전히 동일하므로 $\Delta S$는 같다($nR\ln 2 \approx 5.76$ J/K). 그러나 준정적 등온팽창에서는 환경으로 동일한 엔트로피가 빠져나가($Q/T = nR\ln 2$) 총 엔트로피 생성 $\sigma = 0$인 반면, 자유팽창에서는 환경과의 교환이 전혀 없으므로 $\sigma = \Delta S = nR\ln 2 > 0$이다. 이것이 자유팽창이 비가역인 이유이다: 계의 엔트로피 증가가 환경에 의해 "보상"되지 않는다.

---

## 🔬 경계

준정적·가역 구분이 적용되지 않거나 수정이 필요한 상황을 명확히 하자.

**이완 시간이 불분명한 계**: 유리(glass), 스핀 글래스, 폴리머 겔과 같은 계에서는 이완 시간이 관측 시간보다 극도로 길 수 있다. 이런 계는 "평형 다양체"가 잘 정의되지 않으며, 준정적의 개념 자체가 흐릿해진다.

**양자 계와 단열 정리**: 양자역학에서 "충분히 느린" 변화는 단열 정리(adiabatic theorem)로 기술된다 — 해밀토니안이 천천히 변할 때 계는 순간 에너지 고유상태에 머문다. 이것이 열역학적 준정적과 대응되나 완전히 동일하지는 않다. 빠른 변화는 비단열적(non-adiabatic) 전이를 일으키며, 이는 열역학적 비가역에 대응된다.

**나노·메소 스케일**: 열역학적 요동이 무시할 수 없는 작은 계에서는 가역·비가역의 구분이 확률적이 된다. 야르진스키 등식(Jarzynski equality) $\langle e^{-\beta W} \rangle = e^{-\beta \Delta F}$과 크룩스 변동 정리(Crooks fluctuation theorem)는 이 영역에서 클라우지우스 부등식을 일반화한다.

**상전이 근방**: 임계점 근방에서 이완 시간이 발산(critical slowing down)하기 때문에, 유한한 시간 규모에서 준정적 과정을 수행하는 것이 원칙적으로 불가능해진다.

---

## 🧬 횡단 원리

준정적·가역·비가역의 구조는 열역학을 넘어 다양한 분야에서 동형적으로 나타난다.

**정보 이론**: 샤논 엔트로피 $H = -\sum p_i \log p_i$와 열역학 엔트로피는 깊이 연결되어 있다. 란다우어 원리(Landauer's principle)에 따르면 비트 1개를 지우는 것은 최소 $k_B T \ln 2$의 열을 방출하는 비가역 과정이다. 이상적인 가역 컴퓨팅에서는 이 비용이 0이지만, 물리적으로는 실현 불가능하다.

**통계역학**: 볼츠만 H-정리(H-theorem)는 분포함수 $f(\mathbf{r}, \mathbf{v}, t)$의 범함수 $H = \int f \ln f \, d^3r \, d^3v$가 단조 감소함을 보인다. 이것이 열역학적 엔트로피 증가의 통계적 기원이다. 그러나 H-정리의 가정(분자 혼돈 가설)이 이미 시간 비대칭성을 도입한다는 볼츠만의 딜레마가 여전히 심층적 문제로 남는다.

**비평형 열역학**: 온사거(Onsager)의 상반 관계(reciprocal relations)는 선형 비평형 과정에서 엔트로피 생성률 $\dot{\sigma} = \sum_i J_i X_i \geq 0$이 "열역학적 흐름"과 "열역학적 힘"의 쌍선형 형태임을 보여준다. 이것이 열, 전기, 확산 현상의 통일적 기술 틀이다.

---

## 🪜 창발

가역·비가역의 구분과 엔트로피 생성은 미시 법칙(뉴턴 역학 또는 슈뢰딩거 방정식)에서 어떻게 창발하는가?

미시 역학은 시간 역전 대칭(time-reversal symmetric)이다. 그런데 거시 열역학은 비대칭적이다. 이 역설의 해소는 두 단계를 거친다.

첫째, **초기 조건의 비대칭성**: 빅뱅 이후 우주는 극도로 낮은 엔트로피 상태에서 출발했다. 우리가 "과거"라고 부르는 방향이 낮은 엔트로피 방향과 일치하는 것은 이 초기 조건 때문이다.

둘째, **거칠게 보기(coarse-graining)**: 볼츠만의 $S = k_B \ln W$에서 $W$는 거시 상태를 실현하는 미시 상태의 수이다. 거칠게 보기는 미시 정보를 버리고, 이 정보 손실이 엔트로피 증가로 나타난다. 준정적 과정에서는 거칠게 보기의 손실이 최소화되고, 자유팽창 같은 극단적 비가역에서는 최대화된다.

셋째, **포앙카레 재귀(Poincaré recurrence)**: 유한한 위상 공간을 가진 계는 임의로 초기 상태에 가까이 돌아온다 — 원칙적으로. 그러나 재귀 시간이 우주 나이보다 압도적으로 길기 때문에 관측 가능한 시간 규모에서 제2법칙은 위반되지 않는다.

---

## 📐 예측·반증

**예측 1**: 카르노 효율보다 높은 효율의 열기관은 존재하지 않는다. 이것은 무수히 많은 실험과 공학적 시도로 검증되었으며, 단 하나의 반례도 보고된 바 없다.

**예측 2**: 고립계에서 자발적인 엔트로피 감소는 일어나지 않는다. 분자 수준에서는 요동이 있으나, 거시적 규모에서는 관측된 적 없다. 맥스웰 도깨비(Maxwell's demon)가 이를 위반하는 듯 보이지만, 란다우어 원리에 의해 도깨비가 기억을 지우는 과정에서 엔트로피를 생성하므로 제2법칙은 보존된다.

**반증 가능성**: 만약 나노 스케일에서 야르진스키 등식이 위반된다면 이 틀은 수정되어야 한다. 현재까지 야르진스키 등식은 RNA 분자 신장 실험, 콜로이드 입자 조작 실험 등에서 정밀하게 검증되었다.

---

## 🤔 다음 질문

준정적·가역의 개념을 확립했으므로 다음 자연스러운 질문은: "내부에너지가 실제로 얼마나 변하는가?" — 이것이 열역학 제1법칙의 정밀한 내용이다. 가역 과정에서 일과 열의 경계가 명확할 때 제1법칙이 가장 깔끔하게 표현되며, 비가역 과정에서는 추가적인 세심함이 필요하다.

또한: 엔트로피 생성 $\sigma \geq 0$이 시간의 화살을 *설명*하는가, 아니면 단지 *기술*하는가? 볼츠만의 H-정리와 포앙카레 재귀 역설은 아직 완전히 해소되지 않은 심층 문제이다.

---

🧩 **Principle** — 준정적 과정은 계가 항상 평형 다양체 위에 있음을 요구하며($\tau_{\text{proc}} \gg \tau_{\text{eq}}$), 가역 과정은 여기에 마찰 없음을 추가한 이상적 극한이다. 클라우지우스 부등식 $\oint \delta Q/T \leq 0$이 이를 정량화하며, 엔트로피 생성 $\sigma = \Delta S - \int \delta Q/T \geq 0$은 모든 실제 과정의 비가역성을 측정한다.

🔬 **Boundary** — 이 틀은 이완 시간이 명확히 정의되는 거시 계에서만 깔끔하게 성립한다. 유리 전이 근방, 나노 계, 임계점 근방에서는 수정된 확률론적 서술(야르진스키 등식, 크룩스 정리)이 필요하다.

🪜 **Emergence** — 엔트로피 생성과 시간의 화살은 미시적으로 시간 역전 대칭인 뉴턴 역학에서, 초기 조건의 비대칭성과 거칠게 보기(coarse-graining)를 통해 창발한다. 이것은 물리학에서 가장 심오한 창발 현상 중 하나이다.

---

## 🤔 연습문제

### 문제 1 (기초)

이상 기체 2몰이 300 K에서 준정적 등온팽창을 통해 부피가 $V$에서 $3V$로 늘었다. 이 과정에서 (a) 기체가 한 일 $W$, (b) 기체가 흡수한 열 $Q$, (c) 엔트로피 변화 $\Delta S$, (d) 엔트로피 생성 $\sigma$를 각각 구하라.

<details><summary>해설</summary>

**(a) 일:**

준정적 등온팽창에서:
$$W = \int_{V}^{3V} P \, dV' = \int_{V}^{3V} \frac{nRT}{V'} dV' = nRT \ln\frac{3V}{V} = nRT \ln 3.$$

$$W = 2 \times 8.314 \times 300 \times \ln 3 \approx 5482 \text{ J}.$$

**(b) 열:**

등온 과정에서 이상 기체의 $\Delta U = 0$이므로:
$$Q = \Delta U + W = 0 + W = nRT \ln 3 \approx 5482 \text{ J}.$$

**(c) 엔트로피 변화:**

$$\Delta S = \frac{Q_{\text{rev}}}{T} = \frac{nRT \ln 3}{T} = nR \ln 3 = 2 \times 8.314 \times \ln 3 \approx 18.27 \text{ J/K}.$$

혹은 $dS = \delta Q_{\text{rev}}/T = P \, dV/T = nR \, dV/V$를 적분해도 동일하다.

**(d) 엔트로피 생성:**

준정적 등온팽창은 가역 과정이므로:
$$\sigma = \Delta S - \frac{Q}{T} = nR\ln 3 - \frac{nRT\ln 3}{T} = 0.$$

$\square$

</details>

### 문제 2 (심화)

이상 기체 $n$몰이 온도 $T_H$의 열원과 접촉하여 부피 $V_i \to V_f$로 준정적 등온팽창을 한 뒤, 계를 온도 $T_C$의 냉원에 접촉시키고 준정적 등온압축으로 $V_f \to V_m$까지 줄였다. 전체 순환을 완성하기 위한 두 단계(단열 과정)의 조건과, 이 카르노 순환(Carnot cycle)의 효율 $\eta$를 유도하라. 클라우지우스 부등식을 이용해 $\eta \leq 1 - T_C/T_H$가 등호임을 확인하라.

<details><summary>해설</summary>

**카르노 순환의 4단계:**

1. $A \to B$: 온도 $T_H$에서 준정적 등온팽창, $Q_H = nRT_H \ln(V_B/V_A) > 0$.
2. $B \to C$: 준정적 단열팽창, $Q = 0$. 온도가 $T_H \to T_C$로 내려간다.
3. $C \to D$: 온도 $T_C$에서 준정적 등온압축, $Q_C = nRT_C \ln(V_D/V_C) < 0$ (열 방출).
4. $D \to A$: 준정적 단열압축, $Q = 0$. 온도가 $T_C \to T_H$로 올라간다.

**단열 과정의 조건:**

이상 기체 준정적 단열 과정에서 $TV^{\gamma-1} = \text{const}$이므로:
$$T_H V_B^{\gamma-1} = T_C V_C^{\gamma-1}, \quad T_C V_D^{\gamma-1} = T_H V_A^{\gamma-1}.$$

이 두 식을 나누면:

$$\frac{V_B}{V_A} = \frac{V_C}{V_D}.$$

**효율 계산:**

순환에서 한 순 일 $W = Q_H + Q_C = Q_H - |Q_C|$.

$$\eta = \frac{W}{Q_H} = 1 - \frac{|Q_C|}{Q_H} = 1 - \frac{nRT_C \ln(V_C/V_D)}{nRT_H \ln(V_B/V_A)}.$$

$V_B/V_A = V_C/V_D$를 이용하면:

$$\boxed{\eta_{\text{Carnot}} = 1 - \frac{T_C}{T_H}.}$$

**클라우지우스 부등식 검증:**

가역 순환이므로 $\oint \delta Q/T = Q_H/T_H + Q_C/T_C = 0$이어야 한다:

$$\frac{Q_H}{T_H} + \frac{Q_C}{T_C} = \frac{nRT_H \ln r}{T_H} + \frac{nRT_C (-\ln r)}{T_C} = nR\ln r - nR\ln r = 0. \quad \checkmark$$

($r = V_B/V_A = V_C/V_D$) 모든 가역 카르노 순환에서 클라우지우스 부등식이 등호로 성립함을 확인했다. $\square$

</details>

### 문제 3 (논문 비평)

다음 주장을 비판하라: *"줄 자유팽창에서 이상 기체의 엔트로피는 증가하지 않는다. 왜냐하면 이 과정에서 $Q = 0$이고, 엔트로피 변화는 $\delta Q/T$를 적분한 것이기 때문이다."*

이 주장의 오류를 정확히 지적하고, 올바른 계산 과정을 제시하라. 또한 이 오류가 함의하는 개념적 함정을 서술하라.

<details><summary>해설</summary>

**오류의 핵심**: 이 주장은 $dS = \delta Q/T$를 *모든* 과정에 적용할 수 있다고 잘못 이해한 것이다. 이 관계식은 **가역 과정에서만** 성립하는 정의이다:

$$dS = \frac{\delta Q_{\text{rev}}}{T} \quad \text{(가역 과정에 한함)}.$$

줄 자유팽창은 극단적으로 비가역인 과정이다. 따라서 $\delta Q_{\text{irrev}} = 0$이더라도 $dS = 0$이라고 결론 내릴 수 없다.

**올바른 계산**: 엔트로피는 상태함수이므로, 초기 상태 $(T, V_i)$와 최종 상태 $(T, V_f)$를 잇는 *임의의 가역 경로*로 $\Delta S$를 계산할 수 있다. 가장 편리한 경로는 온도 $T$의 등온선을 따른 가역 등온팽창이다:

$$\Delta S = \int_{V_i}^{V_f} \frac{P}{T} dV = \int_{V_i}^{V_f} \frac{nR}{V} dV = nR \ln\frac{V_f}{V_i} > 0.$$

**개념적 함정**: $dS = \delta Q / T$를 경로에 무관한 공식으로 암기하면 이런 오류가 발생한다. 올바른 이해는 다음과 같다:

- $S$는 **상태함수**: 경로에 무관하게 초기·최종 상태만으로 결정된다.
- $\delta Q$는 **경로함수**: 어떤 과정을 거치느냐에 따라 달라진다.
- 두 양의 연결 $dS = \delta Q/T$는 **가역 경로에서만** 유효한 등식이다.
- 비가역 과정에서는 $dS > \delta Q/T$ (클라우지우스 부등식의 미분 형태).

자유팽창은 엔트로피가 "열 없이도" 증가할 수 있음을 보여주는 가장 명확한 예이다. 이는 엔트로피가 근본적으로 **미시 상태의 수(무질서도)**에 관한 양임을 상기시켜 준다: 기체가 더 큰 부피를 차지할 수 있게 되면 가능한 미시 상태의 수 $W$가 증가하고, $S = k_B \ln W$에 의해 엔트로피가 증가한다 — 열 교환과 무관하게. $\square$

</details>

---

<div align="center">

[◀ 이전: 일과 열](./04-work-and-heat.md) · [📚 README](../README.md) · [다음: 제1법칙 ▶](../ch2-first-law/01-first-law.md)

</div>
