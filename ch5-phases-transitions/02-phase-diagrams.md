# 🔥 상도표: 압력·온도 공간에서 물질의 지형도

*"물은 100°C에서 끓는다 — 하지만 에베레스트 정상에서는 70°C에서 끓는다. 상도표를 모르면 요리도 틀린다."*

---

## 🎯 핵심 질문

상도표(phase diagram)는 단순한 암기 그림이 아니다. 그것은 열역학 평형 조건의 **기하학적 귀결**이다. 압력 $P$와 온도 $T$라는 2차원 공간 위에서, 어떤 점이 어느 상(phase)에 속하는지, 어느 선 위에서 두 상이 공존하는지, 그리고 왜 특정 점들이 유일한 특이점이 되는지를 — 열역학 제1·2법칙만으로 **유도**할 수 있어야 한다.

> **왜 삼중점은 단 하나뿐이고, 임계점에서는 액체와 기체의 구분이 사라지는가? 그리고 1차 전이와 연속 전이는 열역학적으로 어떻게 다른가?**

답은 깁스 자유에너지 $G$의 분석적 성질, 자유도 개수(Gibbs 상규칙), 그리고 클라우지우스-클라페이롱 방정식에 있다. 이 절에서 우리는 이 세 도구를 처음 원리부터 도출하고, 그것들이 $P$-$T$ 도표의 모든 특징을 어떻게 설명하는지 보일 것이다.

---

## 🌍 어디서 나타나나

- **요리와 압력솥**: 고도가 높을수록 대기압이 낮아져 물의 끓는점이 내려간다. 압력솥은 반대로 압력을 높여 끓는점을 올린다 — 상도표의 액-기 경계선을 이용하는 것이다.
- **드라이아이스**: 이산화탄소는 1 atm에서 삼중점 압력(5.18 atm)보다 낮으므로, 대기압 하에서 승화(고체 → 기체)한다. 액체 $\text{CO}_2$는 일상 조건에서 존재하지 않는다.
- **철의 동소체**: 철은 온도에 따라 $\alpha$-철(BCC), $\gamma$-철(FCC), $\delta$-철(BCC) 등 여러 고체 상을 가진다. 제철 공정의 열처리는 이 고체-고체 상경계를 정밀하게 활용한다.
- **초임계 유체**: 커피 카페인 추출, 반도체 세정, 의약품 제조에서 초임계 $\text{CO}_2$(임계점 위)가 용매로 쓰인다 — 기체처럼 침투하면서 액체처럼 용해한다.
- **헬륨의 $\lambda$ 전이**: 헬륨-4는 2.17 K에서 초유동체(superfluid)로 전이하는 연속 전이를 보이며, 이 점이 $P$-$T$ 도표에 특이한 선으로 나타난다.
- **지구 내부**: 맨틀과 핵의 광물 상전이는 지진파 불연속면의 원인이다. 깊이에 따른 압력 증가가 고체 상경계를 넘기 때문이다.

---

## 🔍 직관의 함정

**함정 1 — "끓는점은 물질의 고유한 상수다"**
물의 끓는점 100°C는 1 atm이라는 압력 조건이 붙은 값이다. 실제로 끓는점은 압력의 함수이며, $P$-$T$ 도표에서 액-기 경계선 위의 모든 점이 "끓는점"이다. 압력이 달라지면 끓는점도 연속적으로 달라진다. 물질의 고유한 상수인 것처럼 외우는 것은 상도표의 선 위의 단 한 점을 암기하는 것과 같다.

**함정 2 — "임계점 너머에서는 기체도 액체도 없다 — 그러므로 아무것도 없다"**
임계점 너머의 초임계 상태는 허무한 것이 아니라 **새로운 상**이다. 밀도, 점성, 용해도 모두 연속적으로 변하며, 액체와 기체 사이를 경계 없이 오갈 수 있다. "없다"는 것이 아니라 "구분이 없다"는 것이다 — 이는 $G(T,P)$의 해석적 연결성 문제다.

**함정 3 — "1차 전이와 연속 전이는 빠름과 느림의 차이다"**
이것은 동역학(kinetics)적 개념의 혼동이다. 열역학적 분류 기준은 **깁스 자유에너지의 미분 가능성**이다. 1차 전이에서는 $G$의 1차 편미분($S = -\partial G/\partial T$, $V = \partial G/\partial P$)이 불연속이고, 연속 전이에서는 1차 미분은 연속이나 2차 이상의 미분이 발산한다. 전이의 속도와는 무관하다.

---

## ⚙️ 제1원리 유도

### 단계 1: 깁스 상규칙 (Gibbs Phase Rule)

계가 $C$종류의 화학 성분(component)과 $P$개의 상(phase)으로 이루어져 있다고 하자. 각 상은 독립적인 열역학 계로 볼 수 있으며, 각 상에서 화학 퍼텐셜 $\mu_i^{(\alpha)}$가 정의된다.

**변수 세기:** 각 상에서 $C$개의 몰 분율(mole fraction)을 지정해야 하나, $\sum_i x_i^{(\alpha)} = 1$이므로 독립적인 조성 변수는 상당 $(C-1)$개다. $P$개의 상이 있으므로 조성 변수는 $P(C-1)$개, 여기에 $T$와 $P$를 더하면 총 변수의 수는

$$
P(C-1) + 2
$$

**조건 세기:** 평형에서 각 성분 $i$의 화학 퍼텐셜은 모든 상에서 같아야 한다:

$$
\mu_i^{(1)} = \mu_i^{(2)} = \cdots = \mu_i^{(P)}
$$

각 성분에 대해 이는 $(P-1)$개의 독립적 방정식이고, $C$개의 성분에 대해 총 $C(P-1)$개의 조건이다.

**자유도:** 자유도 $F$ (독립적으로 변화시킬 수 있는 강도 변수의 수)는

$$
F = [P(C-1) + 2] - C(P-1) = PC - P + 2 - CP + C = C - P + 2
$$

$$
\boxed{F = C - P + 2}
$$

이것이 **깁스 상규칙**이다. $\square$

### 단계 2: 삼중점의 유일성

일성분계($C = 1$)에서 상규칙은 $F = 1 - P + 2 = 3 - P$가 된다.

- $P = 1$ (단일 상): $F = 2$. $T$와 $P$ 모두 자유롭게 변화시킬 수 있다 — $P$-$T$ 도표에서 **2차원 영역**.
- $P = 2$ (두 상 공존): $F = 1$. $T$나 $P$ 중 하나만 자유롭다 — $P$-$T$ 도표에서 **1차원 선**.
- $P = 3$ (세 상 공존): $F = 0$. 자유도가 없다 — $P$-$T$ 도표에서 **점 하나**.

세 상이 공존하는 조건은 $F = 0$, 즉 $T$와 $P$가 모두 고정된 **유일한 점**이다. 이것이 **삼중점(triple point)**이다.

물의 삼중점: $T_3 = 273.16\ \text{K}$, $P_3 = 611.66\ \text{Pa}$.

삼중점이 단 하나뿐인 이유는 순수하게 대수적이다: 일성분계에서 3개의 상평형 조건이 2개의 미지수($T$, $P$)에 대한 연립방정식을 형성하므로, 일반적으로 해는 단 하나다. $\square$

### 단계 3: 클라우지우스-클라페이롱 방정식과 상경계선

두 상 $\alpha$, $\beta$가 공존하는 선 위에서는 $G_\alpha(T,P) = G_\beta(T,P)$가 성립한다. 이 선을 따라 미분하면:

$$
dG_\alpha = dG_\beta
$$

열역학적 기본 관계 $dG = -S\,dT + V\,dP$를 사용하면:

$$
-S_\alpha\,dT + V_\alpha\,dP = -S_\beta\,dT + V_\beta\,dP
$$

정리하면:

$$
(V_\alpha - V_\beta)\,dP = (S_\alpha - S_\beta)\,dT
$$

$$
\frac{dP}{dT} = \frac{\Delta S}{\Delta V} = \frac{L}{T\,\Delta V}
$$

여기서 $L = T\,\Delta S$는 **잠열(latent heat)**이다. 이것이 **클라우지우스-클라페이롱 방정식**이다:

$$
\boxed{\frac{dP}{dT} = \frac{L}{T\,\Delta V}}
$$

이 방정식은 $P$-$T$ 도표에서 각 상경계선의 기울기를 결정한다. $\square$

**물의 얼음-물 경계선의 음의 기울기:** 물은 예외적으로 $\Delta V = V_\text{liquid} - V_\text{solid} < 0$ ($V_\text{ice} > V_\text{water}$). 따라서 $dP/dT < 0$ — 압력이 올라갈수록 녹는점이 내려간다. 이것이 스케이트 날 아래 얼음이 녹는다는 (다소 단순화된) 설명의 기원이다.

### 단계 4: 임계점 — 액-기 구분의 소멸

임계점은 클라우지우스-클라페이롱 방정식으로부터 자연스럽게 도출된다. 액-기 경계선을 따라 온도를 높이면 $\Delta V = V_\text{gas} - V_\text{liquid}$가 감소한다. 기체는 압력 증가에 따라 밀도가 높아지고, 액체는 열팽창으로 밀도가 낮아지기 때문이다.

임계점 $(T_c, P_c)$에서는:

$$
\Delta V \to 0, \quad \Delta S = \frac{L}{T} \to 0
$$

즉, 잠열 $L \to 0$이 된다. 두 상의 열역학적 차이가 모두 소멸한다.

더 정확하게는, 깁스 자유에너지 $G(T,P)$를 액체와 기체 두 함수로 볼 때, 임계점에서 이 두 함수가 해석적으로 연결(analytically connected)된다. $T > T_c$, $P > P_c$에서는 단일한 $G(T,P)$ 함수만 존재하며, 액체와 기체를 구분하는 위상학적 장벽이 없다.

반데르발스 기체 모델에서 임계점은 $\partial P/\partial V = 0$과 $\partial^2 P/\partial V^2 = 0$이 동시에 성립하는 점으로 명시적으로 계산할 수 있다 (다음 절에서 유도).

$$
\boxed{T > T_c,\ P > P_c\ \Rightarrow\ \text{초임계 유체: 액체-기체 구분 없음}}
$$

$\square$

### 단계 5: 1차 전이 vs 연속 전이의 열역학적 분류

**1차 전이(first-order transition):** 상경계선을 가로질러 $G(T,P)$는 연속이지만, 1차 편미분이 불연속이다:

$$
S = -\left(\frac{\partial G}{\partial T}\right)_P, \quad V = \left(\frac{\partial G}{\partial P}\right)_T
$$

엔트로피 $S$의 불연속은 잠열 $L = T_\text{transition} \cdot \Delta S \neq 0$을 의미한다. 고체-액체, 액체-기체 전이가 모두 (임계점 아래에서) 1차 전이다.

**연속 전이(continuous transition, 2차 이상):** $G$뿐 아니라 그 1차 편미분도 연속이다. 잠열이 없다. 그러나 2차 편미분 — 열용량 $C_P = -T(\partial^2 G/\partial T^2)_P$, 압축률 $\kappa_T = -(1/V)(\partial^2 G/\partial P^2)_T$ — 이 불연속이거나 발산한다.

Ehrenfest의 분류에 따르면 $n$차 전이는 $G$의 $n$차 편미분이 최초로 불연속인 전이다. 현대적으로는 1차 전이와 연속(2차) 전이로만 분류하며, 연속 전이는 임계 현상(critical phenomena) 및 보편성(universality)과 연결된다 (이후 절에서 상술).

$$
\boxed{\Delta S \neq 0 \Leftrightarrow \text{1차 전이}; \quad \Delta S = 0, \Delta C_P \neq 0\ \text{또는}\ \to \infty \Leftrightarrow \text{연속 전이}}
$$

$\square$

---

## 🧪 실험·관측 증거

### 실험 1 — 물의 $P$-$T$ 상도표 시각화

아래 Python 코드는 물의 상도표를 개략적으로 그린다. 실제 데이터가 아닌 열역학적 모델(클라우지우스-클라페이롱)을 기반으로 한 모식도이므로, 각 경계선의 **정성적 형태**와 특이점들의 상대적 위치를 확인하는 데 초점을 맞춘다.

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches
from matplotlib.lines import Line2D

# ── 물의 열역학적 상수 (SI 단위) ───────────────────────────
T_triple   = 273.16       # K,  삼중점 온도
P_triple   = 611.66       # Pa, 삼중점 압력
T_critical = 647.1        # K,  임계점 온도
P_critical = 22.064e6     # Pa, 임계점 압력
L_vap      = 2.257e6      # J/kg, 증발 잠열 (100°C 기준)
L_fus      = 334e3        # J/kg, 융해 잠열 (0°C 기준)
R_specific = 461.5        # J/(kg·K), 수증기 기체상수
rho_liq    = 1000.0       # kg/m³, 액체 밀도
rho_ice    = 917.0        # kg/m³, 얼음 밀도

# ── 1. 액-기 경계선 (클라우지우스-클라페이롱, 이상기체 근사) ──
# dP/dT = L*P / (R * T^2)  →  P = P_3 * exp[ -L/R * (1/T - 1/T_3) ]
T_vap = np.linspace(T_triple, T_critical, 500)
P_vap = P_triple * np.exp(-L_vap / R_specific * (1/T_vap - 1/T_triple))

# ── 2. 고-기(승화) 경계선 ──
T_sub = np.linspace(200, T_triple, 300)
L_sub = L_vap + L_fus            # 승화 잠열 ≈ 증발 + 융해
P_sub = P_triple * np.exp(-L_sub / R_specific * (1/T_sub - 1/T_triple))

# ── 3. 고-액(융해) 경계선 ──
# dP/dT = L_fus / (T * ΔV),  ΔV = 1/rho_liq - 1/rho_ice < 0  (물의 이상 거동)
delta_v_fus = 1/rho_liq - 1/rho_ice   # m³/kg, 음수
T_melt = np.linspace(T_triple, T_triple + 25, 100)
# 선형 근사: P ≈ P_3 + (L_fus / (T_3 * delta_v_fus)) * (T - T_3)
dP_dT_melt = L_fus / (T_triple * delta_v_fus)  # 음수 (물의 특성)
P_melt = P_triple + dP_dT_melt * (T_melt - T_triple)

# ── 플롯 ─────────────────────────────────────────────────────
fig, ax = plt.subplots(figsize=(9, 6.5))
ax.set_facecolor('#0d1117')
fig.patch.set_facecolor('#0d1117')

# 상경계선
ax.semilogy(T_vap,  P_vap,  color='#58a6ff', lw=2.2, label='액–기 경계 (증발/응결)')
ax.semilogy(T_sub,  P_sub,  color='#79c0ff', lw=2.2, linestyle='--', label='고–기 경계 (승화)')
ax.semilogy(T_melt, P_melt, color='#ff7b72', lw=2.2, label='고–액 경계 (융해/응고)')

# 상 영역 레이블
ax.text(230,  2e4,   '고체\n(얼음)',   color='#79c0ff', fontsize=11, ha='center',
        fontfamily='sans-serif', style='italic')
ax.text(380,  1e3,   '기체\n(수증기)', color='#58a6ff', fontsize=11, ha='center',
        fontfamily='sans-serif', style='italic')
ax.text(380,  1e7,   '액체\n(물)',     color='#ff7b72', fontsize=11, ha='center',
        fontfamily='sans-serif', style='italic')
ax.text(680,  1e7,   '초임계\n유체',   color='#ffa657', fontsize=10, ha='center',
        fontfamily='sans-serif', style='italic')

# 삼중점
ax.plot(T_triple, P_triple, 'o', color='#f0e68c', ms=9, zorder=5)
ax.annotate(f'삼중점\n({T_triple:.2f} K, {P_triple:.1f} Pa)',
            xy=(T_triple, P_triple),
            xytext=(T_triple - 40, P_triple * 80),
            color='#f0e68c', fontsize=9,
            arrowprops=dict(arrowstyle='->', color='#f0e68c', lw=1.2))

# 임계점
ax.plot(T_critical, P_critical, '*', color='#ffa657', ms=14, zorder=5)
ax.annotate(f'임계점\n({T_critical} K, {P_critical/1e6:.2f} MPa)',
            xy=(T_critical, P_critical),
            xytext=(T_critical - 80, P_critical * 2.5),
            color='#ffa657', fontsize=9,
            arrowprops=dict(arrowstyle='->', color='#ffa657', lw=1.2))

# 1 atm 기준선
P_atm = 101325
ax.axhline(P_atm, color='#8b949e', lw=1, linestyle=':', alpha=0.8)
ax.text(695, P_atm * 1.6, '1 atm', color='#8b949e', fontsize=8)

# 축 설정
ax.set_xlim(195, 710)
ax.set_ylim(1e2, 1e8)
ax.set_xlabel('온도 $T$ (K)', color='#c9d1d9', fontsize=12)
ax.set_ylabel('압력 $P$ (Pa)', color='#c9d1d9', fontsize=12)
ax.set_title('물 ($\\mathrm{H_2O}$)의 $P$-$T$ 상도표 (모식도)',
             color='#e6edf3', fontsize=13, pad=12)
ax.tick_params(colors='#8b949e')
for spine in ax.spines.values():
    spine.set_edgecolor('#30363d')

legend = ax.legend(loc='upper left', facecolor='#161b22',
                   edgecolor='#30363d', labelcolor='#c9d1d9', fontsize=9)

plt.tight_layout()
plt.savefig('water_phase_diagram.png', dpi=150, bbox_inches='tight',
            facecolor='#0d1117')
plt.show()
```

**해석:** 코드가 생성하는 도표에서 세 가지 구조적 특징을 확인할 수 있다.

1. **삼중점의 유일성**: 세 경계선이 정확히 한 점에서 만난다. 이는 상규칙 $F = 0$의 가시적 표현이다. 어떤 순수 물질도 일성분계이므로 삼중점은 단 하나다.

2. **고-액 경계선의 음의 기울기**: 물에서만 관찰되는 이 현상은 $\Delta V < 0$ (얼음의 비부피 > 물의 비부피)에서 기인한다. 대부분의 물질에서 이 선은 양의 기울기를 갖는다.

3. **임계점에서의 경계선 소멸**: 액-기 경계선은 임계점에서 끝난다. 그 너머에서는 단일한 초임계 유체 영역이 존재하며, 이 영역에 들어가는 방법은 경계선을 가로지르지 않고도 액체에서 기체로 (또는 역으로) 이동할 수 있음을 의미한다.

---

## 🔬 경계

**이 원리가 성립하는 조건과 한계:**

- **열역학적 평형 가정**: 상도표는 평형 상태를 기술한다. 과냉각(supercooling), 과가열(superheating)처럼 준안정(metastable) 상태는 상도표의 경계선을 넘어서도 상전이가 일어나지 않는 경우다. 핵생성(nucleation) 에너지 장벽이 전이를 동역학적으로 방해한다.

- **깁스 상규칙의 적용 범위**: 상규칙은 각 상이 균일(homogeneous)하고, 표면 효과와 중력 효과를 무시할 수 있으며, 모든 상 사이에 열적·역학적·화학적 평형이 완전히 성립한다고 가정한다. 나노 입자나 박막에서는 표면 에너지가 무시할 수 없으며, 상규칙이 수정되어야 한다.

- **임계점 근방의 발산**: 임계점 근방에서 상관 길이(correlation length) $\xi \to \infty$, 열용량 $C_P \to \infty$. 클라우지우스-클라페이롱 방정식은 이 영역에서 $\Delta V \to 0$, $L \to 0$으로 $0/0$ 형태가 되어 별도의 임계 현상 이론이 필요하다 (보편성 지수, 스케일링 법칙).

- **양자 상전이**: $T \to 0$ 에서는 열 요동 대신 양자 요동이 상전이를 구동할 수 있다. 이른바 양자 임계점(quantum critical point)은 고전적 $P$-$T$ 상도표가 포착하지 못하는 영역이다.

---

## 🧬 횡단 원리

상도표의 논리 구조는 물리학 전반에 나타나는 **매개변수 공간 위의 상(phase) 기하학**의 원형이다:

- **자성체**: 강자성체의 $T$-$H$ (온도-자기장) 상도표는 $P$-$T$ 상도표와 완전히 동형이다. 퀴리 온도($T_c$)는 자기 임계점에 해당하며, 외부 자기장이 없을 때 $T < T_c$에서 자발 자화가 나타난다. 잠열 없는 2차 전이다.

- **초전도체**: BCS 초전도체의 $T$-$H$ 상도표에는 제1종(1차 전이)과 제2종(연속 전이) 초전도체가 있으며, 두 가지를 구분하는 것이 $\kappa = \lambda_L / \xi$ (깅즈버그-란다우 매개변수)다.

- **우주론과 상전이**: 빅뱅 이후 우주가 냉각되면서 겪은 전기약 상전이(electroweak phase transition), QCD 상전이(쿼크-하드론 전이)는 우주의 진화를 결정한 상전이다. 인플레이션 이론에서는 거짓 진공에서 참 진공으로의 1차 전이가 핵심이다.

- **신경과학**: 신경 네트워크의 "활성화-불활성화" 전이, 뇌의 임계 상태(critical brain hypothesis)는 연속 전이의 언어로 기술된다 — 임계점 근방에서 정보 처리 능력이 최대화된다는 가설이다.

- **경제학**: 금융 시장의 버블 붕괴를 1차 전이(불연속적 점프)로, 경기 침체를 연속 전이로 모델링하는 시도가 있으며, 깁스 자유에너지에 해당하는 "시장 퍼텐셜" 함수를 구성하는 계량경제학 연구가 있다.

---

## 🪜 창발

상도표는 단순히 변수 공간을 분할하는 것이 아니라, 새로운 **창발적 현상**이 경계에서 발생함을 보여준다:

- **잠열의 창발**: 1차 전이에서 온도가 변하지 않는데도 열이 흡수된다 — 이 "숨은 열"은 원자 사이의 상호작용이 거시적 스케일에서 재편되는 과정에서 발생하는 창발적 에너지다.

- **보편성의 창발**: 연속 전이의 임계점에서 $\xi \to \infty$가 되면, 미시적 세부 사항(원자의 종류, 격자 구조)이 무관해지고 소수의 **보편성 지수(universality exponents)**만이 물리를 결정한다. 완전히 다른 물질들이 동일한 임계 지수를 공유한다 — 이것이 보편성(universality)이다.

- **위상학적 결함의 창발**: 상전이가 공간의 다른 영역에서 독립적으로 일어날 때, 결함(defect) — 소용돌이(vortex), 결함선(defect line) — 이 창발한다. 코스몰로지에서는 이것이 우주 끈(cosmic string)의 기원이다 (키블-주렉 메커니즘, Kibble-Zurek mechanism).

- **초임계 유체의 창발**: 임계점 너머의 초임계 상태는 기체와 액체 어느 쪽과도 다른 독자적 성질(높은 확산성 + 높은 용해도)을 가진다. 이것은 기체와 액체가 "섞인" 것이 아니라 완전히 새로운 상이다.

---

## 📐 예측·반증

**이 이론으로부터 나오는 구체적 예측:**

1. 순수 일성분계는 삼중점이 정확히 하나임을 예측한다. **반증 조건**: 하나의 순수 물질에서 세 상이 두 개 이상의 독립적 $(T,P)$ 점에서 공존한다면 반증된다 — 현재까지 발견된 바 없다.

2. 클라우지우스-클라페이롱 방정식은 경계선의 기울기를 $dP/dT = L/(T\Delta V)$로 예측한다. 잠열과 부피 변화를 독립적으로 측정하면 검증 가능하다.

3. 임계점에서 잠열 $L \to 0$임을 예측한다. 액-기 경계선을 따라 임계점으로 접근할 때 잠열의 연속적 감소가 관측되어야 한다 — 실험적으로 확인되었다.

**적용역의 한계:**
- 단순 유체 이상의 복잡계(폴리머, 생체 분자)에서는 $P$-$T$ 이외의 추가 변수(분자량, 농도)가 필요하며 상도표가 고차원이 된다.
- 양자 요동이 지배하는 저온 영역($T \to 0$)에서는 고전 열역학적 기술이 파탄나고 양자 임계 이론이 필요하다.

---

## 🤔 다음 질문

상도표가 평형 상태의 지도라면, **개별 분자들의 상호작용으로부터 이 지형도가 어떻게 나타나는가?** 다음 절에서는 반데르발스 기체를 통해 분자 간 인력과 유한 부피가 $P$-$V$-$T$ 관계식에 어떻게 들어오는지, 그리고 반데르발스 방정식이 임계점과 상전이를 어떻게 예측하는지 유도한다.

또한: 연속 전이에서 임계점 근방의 보편성은 왜 나타나는가? 이것은 재규격화군(renormalization group)이라는 전혀 다른 수학적 구조를 요구한다 — 이는 이 장의 마지막 절에서 예고된다.

---

🧩 **Principle** — 상도표는 깁스 자유에너지의 해석적 성질과 상규칙 $F = C - P + 2$로부터 완전히 도출된다. 삼중점($F=0$)과 임계점(잠열 소멸)은 이 수학의 필연적 귀결이다.

🔬 **Boundary** — 핵생성 장벽에 의한 준안정 상태, 나노 스케일의 표면 효과, 양자 임계점에서 고전 열역학의 기술이 한계에 도달한다.

🪜 **Emergence** — 잠열, 보편성 지수, 위상학적 결함, 초임계 유체의 독자적 성질이 상전이에서 창발한다. 이 창발의 언어는 우주론에서 신경과학까지 동형이다.

---

## 🤔 연습문제

### 문제 1 (기초) — 이산화탄소의 상도표

이산화탄소($\text{CO}_2$)의 삼중점은 $T_3 = 216.6\ \text{K}$, $P_3 = 5.18\ \text{atm}$이다. 1 atm의 대기압 하에서 드라이아이스($\text{CO}_2$ 고체)를 가열하면 어떤 일이 일어나는지 상규칙을 이용하여 설명하고, 물의 경우와 비교하라.

<details><summary>해설</summary>

1 atm $\approx$ 1.013 × 10⁵ Pa는 $\text{CO}_2$ 삼중점 압력 5.18 atm보다 **낮다**. 즉, 대기압은 삼중점 압력 아래에 있다.

$P$-$T$ 상도표에서 1 atm의 수평선은 고-기(승화) 경계선만을 교차하고, 액-기 및 고-액 경계선과 만나지 않는다. 따라서 1 atm에서 $\text{CO}_2$ 고체를 가열하면 고체 → 기체(승화)가 일어나며, 액체 상태를 전혀 거치지 않는다.

물의 경우: $P_3 = 611.66\ \text{Pa} \approx 0.006\ \text{atm}$으로 1 atm보다 훨씬 낮다. 따라서 1 atm의 수평선은 고-액 경계선과 액-기 경계선을 모두 교차한다 — 얼음 → 물 → 수증기의 순서로 전이한다.

상규칙 관점: 두 경우 모두 전이선 위에서 $F = 1$이다. 1 atm을 고정($P = \text{const}$)하면 자유도가 하나 더 줄어들어 전이가 고정된 온도에서 일어난다. $\text{CO}_2$의 경우 이 고정된 온도는 승화 경계선이 1 atm과 만나는 점, 즉 약 $-78.5°\text{C}$에서의 승화점이다. $\square$

</details>

### 문제 2 (심화) — 클라우지우스-클라페이롱 방정식의 적분

이상 기체 근사($V_\text{gas} \gg V_\text{liquid}$, $PV_\text{gas} = RT/M$, $M$은 몰질량)와 잠열 $L$이 온도에 무관하다는 가정 하에서 클라우지우스-클라페이롱 방정식을 적분하여 액-기 경계선의 방정식을 유도하라. 물의 증발 잠열 $L = 2257\ \text{J/g}$, 삼중점 $(T_3, P_3)$을 초기조건으로 사용하라. 이 결과로부터 에베레스트 정상(압력 약 $0.337 \times 10^5\ \text{Pa}$)에서의 물의 끓는점을 추정하라.

<details><summary>해설</summary>

클라우지우스-클라페이롱 방정식에 이상 기체 근사 $\Delta V \approx V_\text{gas} = RT/(PM)$을 대입하면:

$$
\frac{dP}{dT} = \frac{L \cdot P \cdot M}{R \cdot T^2}
$$

변수 분리:

$$
\frac{dP}{P} = \frac{L M}{R} \cdot \frac{dT}{T^2}
$$

$T_3$에서 $T$까지, $P_3$에서 $P$까지 적분하면:

$$
\ln\frac{P}{P_3} = -\frac{LM}{R}\left(\frac{1}{T} - \frac{1}{T_3}\right)
$$

$$
\boxed{P = P_3 \exp\!\left[-\frac{LM}{R}\left(\frac{1}{T} - \frac{1}{T_3}\right)\right]}
$$

이것이 **클라우지우스-클라페이롱 적분식**이다.

에베레스트 적용: $P = 0.337 \times 10^5\ \text{Pa}$, $P_3 = 611.66\ \text{Pa}$, $T_3 = 273.16\ \text{K}$, $L = 2257 \times 10^3\ \text{J/kg}$, $M = 0.018\ \text{kg/mol}$, $R = 8.314\ \text{J/(mol·K)}$.

$$
\ln\frac{P}{P_3} = \ln\frac{3.37\times10^4}{611.66} = \ln(55.1) \approx 4.009
$$

$$
4.009 = -\frac{2257\times10^3 \times 0.018}{8.314}\left(\frac{1}{T} - \frac{1}{273.16}\right)
$$

$$
4.009 = -4886.4\left(\frac{1}{T} - 0.003661\right)
$$

$$
\frac{1}{T} = 0.003661 - \frac{4.009}{4886.4} = 0.003661 - 0.000821 = 0.002840
$$

$$
T \approx 352\ \text{K} \approx 79°\text{C}
$$

실제 에베레스트 정상에서의 물의 끓는점은 약 70°C이다. 약 9°C의 오차는 잠열의 온도 의존성과 이상 기체 근사를 무시한 것에서 기인한다. 그러나 정성적 경향 — 고도가 높을수록 끓는점이 내려간다 — 은 올바르게 예측된다. $\square$

</details>

### 문제 3 (논문 비평) — 상전이의 열역학적 분류와 헬륨의 $\lambda$ 전이

Ehrenfest의 원래 분류 체계에서 $n$차 전이는 깁스 자유에너지의 $n$차 편미분이 최초로 불연속인 전이다. 헬륨-4의 초유동 전이($\lambda$ 전이, $T_\lambda = 2.172\ \text{K}$, $P = 1\ \text{atm}$)에서 열용량 $C_P$는 $\lambda$ 형태의 발산을 보인다($C_P \to \infty$ as $T \to T_\lambda$). Ehrenfest 분류에서 이 전이는 2차로 분류될 수 있는가? 현대적 분류는 어떻게 다른가? Ehrenfest 분류 체계가 갖는 논리적 한계를 논하라.

<details><summary>해설</summary>

**Ehrenfest 분류의 적용 시도:**

Ehrenfest의 정의에 따르면 2차 전이는 $G$의 1차 편미분($S$, $V$)은 연속이고 2차 편미분($C_P/T = -\partial^2 G/\partial T^2$, 압축률)이 최초로 불연속인 전이다.

헬륨 $\lambda$ 전이에서:
- $S$는 $T_\lambda$에서 연속이다 (잠열 없음, $\Delta S = 0$).
- $C_P$는 $T_\lambda$에서 **발산**한다 ($C_P \to \infty$).

$C_P$가 불연속인 것이 아니라 발산하므로, 엄밀한 의미에서 Ehrenfest의 2차 전이 정의 ("2차 편미분이 불연속")에 맞지 않는다. $\partial^2 G/\partial T^2 = -C_P/T$가 발산하면 그것은 "불연속"이 아니라 "비유한(divergent)"이다.

**Ehrenfest 분류의 논리적 한계:**

Ehrenfest 체계는 모든 전이를 유한한 불연속으로 가정하는 암묵적 전제를 가진다. 임계점 근방과 $\lambda$ 전이처럼 발산이 나타나는 경우를 체계 내에 수용할 수 없다. 이는 구조적 결함이다:

1. $n$차 전이라고 부르더라도, $n$번째 미분이 발산하는 경우($\alpha, \nu, \gamma$ 등의 임계 지수로 기술되는 경우)는 분류 체계 밖이다.
2. 현실의 연속 전이들은 거의 모두 발산을 보인다 — Ehrenfest 분류가 기술하는 "깔끔한" 불연속 전이는 이론적 특수 경우다.

**현대적 분류:**

현대 통계역학은 1차 전이(latent heat 존재, 상들의 공존)와 연속 전이(continuous transition, latent heat 없음, 임계점)의 이분법만을 사용한다. 연속 전이는 임계 지수(critical exponents)와 보편성 클래스(universality class)로 특성화된다. $\lambda$ 전이는 3D XY 보편성 클래스에 속하는 연속 전이다.

헬륨 $\lambda$ 전이에서의 $C_P$ 발산 형태:

$$
C_P \sim |T - T_\lambda|^{-\alpha}, \quad \alpha \approx -0.0127
$$

$\alpha < 0$이므로 발산은 매우 약하며(대수적 발산에 가까움), 이는 3D XY 모델의 예측과 일치한다. 이 지수는 Ehrenfest 분류로는 기술할 수 없으며, 재규격화군 이론의 성과다. $\square$

</details>

---

<div align="center">

[◀ 이전: 상과 상평형](./01-phases-equilibrium.md) · [📚 README](../README.md) · [다음: 반데르발스 기체 ▶](./03-van-der-waals.md)

</div>
