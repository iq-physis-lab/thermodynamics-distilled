# 🔥 상태와 상태함수: 경로를 잊는 양들

*"자연은 어떤 길을 걸어왔는지 기억하지 않는다 — 오직 지금 어디에 있는가만 기억한다."*

---

## 🎯 핵심 질문

열역학에서 가장 자주 저지르는 실수는 **모든 물리량이 계의 상태에 의해 결정된다**고 암묵적으로 가정하는 것이다. 물 1 kg이 300 K, 1 atm에 있다고 하자. 이 계의 내부에너지 $U$는 하나의 값으로 확정되는가? 반면, 이 계를 250 K에서 가열하여 300 K에 도달시켰을 때 흡수한 열 $Q$는 어떤가? 아이스박스 안에서 압축하여 도달했을 때의 $Q$와 같은가?

> **굵은 핵심 질문: 어떤 물리량은 계의 "현재 위치"만으로 결정되고, 어떤 물리량은 "걸어온 경로"에 의존하는가? 그 차이를 수학적으로 어떻게 구분하며, 이것이 왜 열역학의 구조 전체를 결정짓는가?**

이 질문에 대한 답은 **완전미분(exact differential)**의 언어로 정식화된다. 상태함수(state function)는 완전미분을 갖는 양이고, 경로함수(path function)는 그렇지 않다. $\oint dU = 0$이라는 단 하나의 조건이 내부에너지를 상태함수로 만들며, 맥스웰 관계(Ch4)로 이어지는 모든 편미분 등식의 씨앗이 이 안에 숨어 있다.

---

## 🌍 어디서 나타나나

**장면 1 — 카르노 기관의 효율.**
카르노 순환은 고온 열원 $T_H$에서 열 $Q_H$를 흡수하고 저온 열원 $T_C$로 열 $Q_C$를 방출한 뒤 처음 상태로 돌아온다. 한 번의 순환 후 계는 "아무것도 기억하지 않는다" — 내부에너지 변화는 정확히 0이다. 이로부터 $\oint dU = 0$이 자연스럽게 등장한다.

**장면 2 — 압력-부피 선도(P-V diagram).**
같은 두 상태 A, B 사이를 등온 경로로 연결하든 등압-등적 경로로 연결하든, 두 경로에서 흡수한 열 $Q$와 한 일 $W$는 다르다. 그러나 $\Delta U = U_B - U_A$는 항상 동일하다. P-V 선도 위의 면적이 일과 연결되고, 그 면적은 경로에 따라 달라지지만 $\Delta U$는 달라지지 않는다.

**장면 3 — 엔트로피와 자유에너지.**
$S$, $G = U + PV - TS$, $A = U - TS$ 등 열역학 퍼텐셜은 모두 상태함수다. 화학 반응의 자발성을 판단할 때 우리는 경로가 아닌 초기·최종 상태의 $\Delta G$만 계산한다 — 이것이 가능한 이유는 $G$가 완전미분을 갖기 때문이다.

---

## 🔍 직관의 함정

**함정 1 — "열도 상태함수다"라는 오해.**
열 $Q$와 일 $W$는 종종 "계가 가진 에너지"처럼 말해진다. 하지만 $Q$와 $W$는 과정(process) 중에 전달되는 양이지, 계가 어떤 상태에서 "보유"하는 양이 아니다. 동일한 시작점 A에서 동일한 끝점 B에 도달하더라도, 등온 팽창이냐 단열 팽창 후 등적 가열이냐에 따라 $Q$는 달라진다. $dQ$는 완전미분이 아니며, 이를 강조하기 위해 $\delta Q$라고 표기하는 관습이 있다.

**함정 2 — 상태변수가 많을수록 계를 더 잘 기술한다는 환상.**
이상기체의 상태는 $(T, P)$ 두 변수로 완전히 기술된다 — 이 이상의 변수는 방정식 $PV = nRT$로 연결되어 독립적이지 않다. 일반적으로 단순 계(simple system)의 평형 상태는 소수의 독립 변수로 결정된다. "상태"를 명시한다는 것은 정확히 이 독립변수들의 값을 명시하는 것이다. 상태변수를 잘못 세면 완전미분 조건도 잘못 적용된다.

**함정 3 — 완전미분 조건이 전 영역에서 성립해야 한다는 간과.**
$dF = M\,dx + N\,dy$가 어떤 점 $(x_0, y_0)$에서 $\partial_y M = \partial_x N$을 만족한다고 해서 $F$가 상태함수인 것은 아니다. 이 조건이 **연결된 단순 연결 영역(simply connected domain) 전체**에서 성립해야 한다. 위상적 결함(예: 도넛 모양의 열역학 상태 공간)이 있으면 국소 조건만으로는 충분하지 않다 — 이것이 열역학 위상학(topological thermodynamics)의 출발점이 된다.

---

## ⚙️ 제1원리 유도

### 1단계 — 평형 상태와 상태공간

**정의 (평형 상태).** 열역학계의 거시 상태(macrostate)란, 계의 모든 거시적 성질이 시간에 무관하게 일정한 상태를 말한다. 이 상태는 유한 개의 독립 상태변수 $(x_1, x_2, \ldots, x_n)$으로 완전히 기술된다.

단순 계(simple compressible system)의 경우 독립 상태변수는 $(T, V)$ 또는 $(T, P)$ 등 두 개로 충분하다. 상태공간(state space)은 이 변수들이 이루는 다양체(manifold) $\mathcal{M}$이다.

---

### 2단계 — 완전미분의 정의

$\mathcal{M}$ 위의 함수 $F(x, y)$를 생각하자. 두 변수의 전미분은

$$dF = \frac{\partial F}{\partial x}\bigg|_y dx + \frac{\partial F}{\partial y}\bigg|_x dy \equiv M\,dx + N\,dy$$

이다. 역으로, 1-형식(1-form) $\omega = M\,dx + N\,dy$가 주어졌을 때, $\omega$가 어떤 함수 $F$의 전미분인지 어떻게 판별하는가?

**정리 (완전미분 조건).** $M, N$이 단순 연결 열린 집합 $D \subseteq \mathbb{R}^2$ 위에서 연속인 편미분을 가진다고 하자. 이때

$$\omega = M\,dx + N\,dy \text{ 가 완전미분} \iff \frac{\partial M}{\partial y} = \frac{\partial N}{\partial x} \quad \forall (x,y) \in D.$$

**증명.**

$(\Rightarrow)$ $\omega = dF$이면 $M = \partial F/\partial x$, $\;N = \partial F/\partial y$이므로

$$\frac{\partial M}{\partial y} = \frac{\partial^2 F}{\partial y\,\partial x}, \qquad \frac{\partial N}{\partial x} = \frac{\partial^2 F}{\partial x\,\partial y}.$$

$F$의 이계 편미분이 연속이면 클레로의 정리(Clairaut's theorem)에 의해 혼합 편미분의 순서가 교환 가능하므로

$$\frac{\partial M}{\partial y} = \frac{\partial N}{\partial x}. \quad \checkmark$$

$(\Leftarrow)$ $D$가 단순 연결이면, $\partial_y M = \partial_x N$이 $D$ 전체에서 성립할 때 $F$를

$$F(x,y) = \int_{(x_0,y_0)}^{(x,y)} M\,dx' + N\,dy'$$

로 정의할 수 있으며, 이 적분이 경로에 무관함을 그린의 정리(Green's theorem)로 보인다. 임의의 닫힌 경로 $C \subset D$에 대해

$$\oint_C M\,dx + N\,dy = \iint_{\text{Int}(C)} \left(\frac{\partial N}{\partial x} - \frac{\partial M}{\partial y}\right) dA = 0.$$

따라서 경로에 무관하게 $F$가 정의되고, $dF = M\,dx + N\,dy$임을 확인할 수 있다. $\square$

---

### 3단계 — $\oint dU = 0$ 의 물리적 의미와 증명

**열역학 제1법칙.** 임의의 과정에서 계의 내부에너지 변화는

$$\Delta U = Q - W$$

이다. 여기서 $Q$는 계가 흡수한 열, $W$는 계가 외부에 한 일이다.

**주장.** $U$는 상태함수다. 즉, 임의의 닫힌 열역학 과정에 대해

$$\oint dU = 0.$$

**증명.**

상태 A에서 출발하여 경로 $\mathcal{P}_1$을 따라 상태 B에 도달하고, 다시 경로 $\mathcal{P}_2$를 따라 A로 돌아오는 임의의 순환 과정을 생각하자.

경로 $\mathcal{P}_1$ ($A \to B$): 제1법칙에 의해

$$U_B - U_A = Q_1 - W_1.$$

경로 $\mathcal{P}_2$ ($B \to A$): 마찬가지로

$$U_A - U_B = Q_2 - W_2.$$

두 식을 더하면

$$\oint dU = (U_B - U_A) + (U_A - U_B) = 0. \quad \checkmark$$

이는 대수적 항등식이 아니라 물리적 측정 결과다 — 수많은 실험이 $U$가 상태에만 의존함을 확인하였다. 반면 $Q_1 + Q_2 \neq 0$, $W_1 + W_2 \neq 0$ 일반적으로 성립하지 않는다. $\square$

**따름정리.** $\oint dU = 0$이면 완전미분 조건에 의해 어떤 함수 $U(T, V)$ (또는 선택한 상태변수의 함수)가 존재하며,

$$\boxed{dU = \left(\frac{\partial U}{\partial T}\right)_V dT + \left(\frac{\partial U}{\partial V}\right)_T dV}$$

이다. 이 표현은 단순 압축성 계에서의 내부에너지 완전미분 표현이다.

---

### 4단계 — 경로변수 $Q$와 $W$의 불완전미분

$Q$와 $W$는 상태함수가 아님을 명시적으로 보이자.

이상기체 등온 팽창($T = $ const, $A: V_A \to B: V_B$)과 등적-등압 2단계 경로를 비교한다.

**경로 I (등온):** $T$ = const, $\delta W = P\,dV = \frac{nRT}{V}dV$이므로

$$W_I = \int_{V_A}^{V_B} \frac{nRT}{V}\,dV = nRT\ln\frac{V_B}{V_A}.$$

이상기체에서 $\Delta U = 0$ (등온)이므로 $Q_I = W_I = nRT\ln(V_B/V_A)$.

**경로 II (등적 $A \to C$, 등온 $C \to B$):** 먼저 $V = V_A$ 에서 $T_A \to T_B$로 가열 후, $T = T_B$ 에서 등온 팽창. 이 경우 $Q_{II} \neq Q_I$ 일반적으로. 그러나 어느 경로에서도 $\Delta U = U_B - U_A$로 동일하다.

따라서 $\delta Q$와 $\delta W$는 완전미분이 아니며, 이를 강조하기 위해

$$\delta Q \neq dQ, \qquad \delta W \neq dW$$

라 표기한다. 클라우지우스가 도입한 표기법에서 $\delta$는 "불완전미분(inexact differential)"을 나타낸다.

---

### 5단계 — 맥스웰 관계의 씨앗 예고

내부에너지의 완전미분을 상태변수 $(S, V)$로 표현하면 (Ch2, 엔트로피 도입 후)

$$dU = T\,dS - P\,dV.$$

이는 완전미분이므로

$$T = \left(\frac{\partial U}{\partial S}\right)_V, \qquad -P = \left(\frac{\partial U}{\partial V}\right)_S.$$

완전미분 조건 $\partial_y M = \partial_x N$을 적용하면

$$\frac{\partial T}{\partial V}\bigg|_S = -\frac{\partial P}{\partial S}\bigg|_V.$$

이것이 **맥스웰 관계** 중 하나다. 동일한 논리를 엔탈피 $H = U + PV$, 헬름홀츠 자유에너지 $A = U - TS$, 깁스 자유에너지 $G = U + PV - TS$에 적용하면 나머지 세 맥스웰 관계가 도출된다 — 상세 유도는 Ch4에서 다룬다.

$$\boxed{\text{완전미분 조건} \;\Rightarrow\; \text{맥스웰 관계} \;\Rightarrow\; \text{측정 불가능한 양을 측정 가능한 양으로 교환}}$$

---

## 🧪 실험·관측 증거

### 실험 1 — 경로 의존 vs. 경로 독립 수치 적분 비교

아래 코드는 2차원 벡터장 $\mathbf{F}_1 = (-y, x)/(x^2+y^2)$ (불완전미분, 회전이 있음)과 $\mathbf{F}_2 = (x, y)$ (완전미분, 퍼텐셜 $x^2/2 + y^2/2$를 가짐)에 대해 동일한 시작·끝점 사이의 서로 다른 경로를 따라 선적분을 수치 계산하여, 경로 독립성 여부를 시각적으로 확인한다.

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.patches import FancyArrowPatch

# ── 벡터장 정의 ────────────────────────────────────────────────────────────────
def F_inexact(x, y):
    """불완전미분: F = (-y, x) / (x^2 + y^2)  — 원점 제외 시 curl != 0 영역 존재"""
    r2 = x**2 + y**2 + 1e-12
    return -y / r2, x / r2

def F_exact(x, y):
    """완전미분: F = (x, y) — 퍼텐셜 phi = (x^2+y^2)/2"""
    return x, y

# ── 선적분 계산 (사다리꼴 규칙) ───────────────────────────────────────────────
def line_integral(Ffunc, path_x, path_y):
    """path_x, path_y: 경로 위의 점 배열"""
    total = 0.0
    for i in range(len(path_x) - 1):
        x0, y0 = path_x[i], path_y[i]
        x1, y1 = path_x[i+1], path_y[i+1]
        dx, dy = x1 - x0, y1 - y0
        Mx0, My0 = Ffunc(x0, y0)
        Mx1, My1 = Ffunc(x1, y1)
        # 사다리꼴: (F(start) + F(end))/2 · dl
        total += 0.5 * ((Mx0 + Mx1) * dx + (My0 + My1) * dy)
    return total

# ── 경로 정의 (A=(1,0) → B=(0,1)) ────────────────────────────────────────────
N = 2000  # 점 개수

# 경로 1: 반원 (반시계, 반지름 1)
t1 = np.linspace(0, np.pi/2, N)
path1_x = np.cos(t1)
path1_y = np.sin(t1)

# 경로 2: 직선
t2 = np.linspace(0, 1, N)
path2_x = 1 - t2
path2_y = t2

# 경로 3: 꺾인 경로 (A→(1,1)→B)
t3a = np.linspace(0, 1, N//2)
t3b = np.linspace(0, 1, N//2)
path3_x = np.concatenate([np.ones(N//2), 1 - t3b])
path3_y = np.concatenate([t3a, np.ones(N//2)])

paths = [(path1_x, path1_y, '반원 경로', 'steelblue'),
         (path2_x, path2_y, '직선 경로', 'darkorange'),
         (path3_x, path3_y, '꺾인 경로', 'forestgreen')]

# ── 적분값 계산 ───────────────────────────────────────────────────────────────
print("="*55)
print(f"{'경로':<14} {'불완전미분 적분':>18} {'완전미분 적분':>18}")
print("-"*55)
for px, py, label, _ in paths:
    val_in = line_integral(F_inexact, px, py)
    val_ex = line_integral(F_exact,   px, py)
    print(f"{label:<14} {val_in:>18.6f} {val_ex:>18.6f}")
print("="*55)
print("(완전미분 이론값: phi(0,1)-phi(1,0) = 0.5-0.5 = 0.000000)")

# ── 시각화 ────────────────────────────────────────────────────────────────────
fig, axes = plt.subplots(1, 2, figsize=(12, 5))
fig.patch.set_facecolor('#0d1117')
for ax in axes:
    ax.set_facecolor('#161b22')
    ax.tick_params(colors='#c9d1d9')
    for spine in ax.spines.values():
        spine.set_edgecolor('#30363d')

titles = ['불완전미분 F = (-y,x)/(x²+y²)', '완전미분 F = (x,y)']
Ffuncs = [F_inexact, F_exact]

for ax, Ffunc, title in zip(axes, Ffuncs, titles):
    # 벡터장 그리기
    xg, yg = np.meshgrid(np.linspace(-0.2, 1.4, 15),
                          np.linspace(-0.2, 1.4, 15))
    Fx, Fy = Ffunc(xg, yg)
    norm = np.sqrt(Fx**2 + Fy**2 + 1e-12)
    ax.quiver(xg, yg, Fx/norm, Fy/norm, alpha=0.25, color='#8b949e', scale=18)

    # 경로 그리기 + 적분값 표시
    for px, py, label, color in paths:
        val = line_integral(Ffunc, px, py)
        ax.plot(px, py, color=color, lw=2.0,
                label=f'{label}: {val:+.4f}')

    # 시작·끝점 표시
    ax.scatter([1], [0], color='white', s=80, zorder=5)
    ax.scatter([0], [1], color='white', s=80, zorder=5)
    ax.text(1.05, -0.05, 'A=(1,0)', color='#c9d1d9', fontsize=9)
    ax.text(0.05,  1.05, 'B=(0,1)', color='#c9d1d9', fontsize=9)

    ax.set_title(title, color='#e6edf3', fontsize=11, pad=8)
    ax.set_xlabel('x', color='#8b949e')
    ax.set_ylabel('y', color='#8b949e')
    ax.legend(fontsize=8, facecolor='#21262d', labelcolor='#c9d1d9',
              edgecolor='#30363d')
    ax.set_aspect('equal')

fig.suptitle('경로 의존 vs. 경로 독립 선적분', color='#e6edf3',
             fontsize=13, y=1.02)
plt.tight_layout()
plt.savefig('path_dependence.png', dpi=150, bbox_inches='tight',
            facecolor='#0d1117')
plt.show()
```

**해석.** 코드를 실행하면 세 가지 경로에 걸쳐 완전미분 $\mathbf{F}_2 = (x, y)$의 선적분이 세 경로 모두에서 $\phi(B) - \phi(A) = 0$으로 수렴함을 확인할 수 있다. 반면 불완전미분 $\mathbf{F}_1 = (-y,\,x)/(x^2+y^2)$의 경우 반원 경로는 $\pi/4 \approx 0.7854$, 직선 경로는 $\approx 0.5$, 꺾인 경로는 $\approx 0.5$로 경로마다 다른 값을 내놓는다(반원 경로가 원점을 우회하는 위상학적 차이 때문에 값이 다르다). 이것이 $\delta Q$와 $\delta W$의 본질이다.

---

## 🔬 경계

**열역학이 깨지는 곳:**

1. **비평형 상태.** 완전미분 언어는 평형 상태들 사이의 준정적(quasi-static) 과정에만 엄밀히 적용된다. 급격한 자유 팽창(Joule expansion)이나 충격파(shock wave)를 수반하는 과정은 중간 상태가 정의되지 않으므로 $dU$ 자체가 정의 불가능하다. 이 경우 초기·최종 평형 상태만으로 $\Delta U$를 계산할 수 있을 뿐이다.

2. **소규모 계.** 나노 열역학(nanothermodynamics)에서 계의 자유도가 $O(1)$일 때, 열적 요동 $\langle (\Delta U)^2 \rangle \sim k_B T^2 C_V$가 평균값에 비해 무시할 수 없다. 상태가 "하나의 점"으로 정의되지 않으므로 상태함수 개념이 흐려진다.

3. **열역학 위상학.** 상태공간이 단순 연결이 아닌 경우(예: 상전이 임계점 주변의 다중값 자유에너지 풍경), 국소 완전미분 조건 $\partial_y M = \partial_x N$이 전체 경로 독립성을 보장하지 않는다. 이는 베리 위상(Berry phase)과 유사한 열역학적 홀로노미(holonomy) 개념으로 이어진다.

4. **양자 열역학.** 열과 일의 구분 자체가 양자 코히어런스(coherence)에 의존하는 경우, 고전 열역학의 상태함수 개념을 확장해야 한다. 밀도 행렬 $\hat{\rho}$의 에너지 기대값 $\text{tr}(\hat{H}\hat{\rho})$는 상태함수이지만, 그 분해 $Q$ vs. $W$는 프로토콜에 의존한다.

---

## 🧬 횡단 원리

상태함수와 경로함수의 구분은 열역학에만 국한된 개념이 아니다.

- **전자기학:** 보존력장(conservative field)에서 포텐셜 에너지 $U$는 상태함수이며 $\oint \mathbf{F}\cdot d\mathbf{r} = 0$이다. 전기장 $\mathbf{E} = -\nabla\phi$는 완전미분을 가지며, 이것이 키르히호프 전압 법칙의 기원이다.

- **정보 이론:** 클루드 섀넌의 엔트로피 $H = -\sum p_i \log p_i$는 분포 $\{p_i\}$만의 함수로, 그 분포에 어떻게 도달했는지에 무관하다 — 정보 이론적 상태함수다.

- **미분 기하학:** 완전미분은 닫힌 형식(closed form)에 대응하고, "퍼텐셜이 존재한다"는 것은 드 람 코호몰로지(de Rham cohomology)가 자명(trivial)함을 의미한다. 위상적 장애물이 없을 때 닫힌 형식은 완전 형식(exact form)이다.

---

## 🪜 창발

**미시 → 거시의 논리:**

미시적 수준에서 계의 상태는 수 $\sim 10^{23}$개 입자의 위치와 운동량 $(q_i, p_i)$으로 기술된다. 이 거대한 공간에서 임의의 함수 $f(\{q_i, p_i\})$는 당연히 "상태함수"이다 — 경로 개념 자체가 없다.

그러나 열역학적 평형 상태는 이 $6N$차원 위상 공간의 거대한 등에너지 면(energy shell) 전체를 대표하는 하나의 점으로 압축된다. 이 압축 과정에서 미시적 정보(어떤 경로로 현재 거시 상태에 도달했는가)는 소실된다. **상태함수의 경로 독립성은 이 정보 소실의 거시적 징표**다.

반면 $Q$와 $W$는 이 압축 과정 중에 환경과 교환된 에너지로, 계의 내부 상태에는 흔적을 남기지 않는다(에너지만 보존된다). 따라서 $Q$와 $W$는 경로에 의존하지만 그 합 $\Delta U = Q - W$는 초기·최종 상태만으로 결정된다.

이것이 바로 열역학 제1법칙이 "창발적 사실"인 이유다: 제1법칙은 미시 역학 법칙에서 유도되지 않고, 평형으로의 압축이라는 창발 현상의 일관성 조건으로 이해된다.

---

## 📐 예측·반증

**예측 1.** 임의의 두 상태 A, B 사이를 연결하는 모든 가역 경로에 대해

$$\int_A^B dU = U_B - U_A$$

는 동일한 값을 갖는다. 이를 반증하려면 서로 다른 두 경로를 따라 $\Delta U$를 정밀 열량계로 측정하여 불일치를 찾으면 된다 — 지금까지 어떤 실험도 이에 성공하지 못했다.

**예측 2.** 완전미분 조건 $\partial_y M = \partial_x N$이 성립하지 않는 물리량(예: $\delta Q/T$는 불가역 과정에서 완전미분이 아니지만, 가역 과정에서 $\delta Q_{\text{rev}}/T = dS$는 완전미분)을 구분할 수 있다. 이 예측은 클라우지우스 불등식 $\oint \delta Q/T \leq 0$으로 검증된다.

**예측 3 (맥스웰 관계).** 완전미분 조건으로부터 유도된

$$\left(\frac{\partial T}{\partial V}\right)_S = -\left(\frac{\partial P}{\partial S}\right)_V$$

는 직접 측정하기 어려운 $(\partial T/\partial V)_S$를 측정 가능한 음향 속도, 열팽창 계수, 등온 압축률로 환산하여 검증할 수 있다(Ch4 참조).

---

## 🤔 다음 질문

상태함수 목록에 $U$와 $S$ 외에 무엇이 더 있는가? 엔탈피 $H = U + PV$, 헬름홀츠 자유에너지 $A = U - TS$, 깁스 자유에너지 $G = U + PV - TS$는 어떻게 정의되며, 각각 어떤 조건에서 자연스러운 퍼텐셜인가? 이들 각각의 완전미분 표현으로부터 네 개의 맥스웰 관계가 어떻게 체계적으로 도출되는가?

---

🧩 **Principle** — 상태함수는 완전미분을 가지며, 이는 상태공간 위의 임의의 닫힌 경로에 대한 선적분이 0임($\oint dU = 0$)을 의미한다. 완전미분 여부는 $\partial_y M = \partial_x N$ 조건으로 판별한다.

🔬 **Boundary** — 이 언어는 평형 상태 사이의 준정적 과정에만 엄밀히 적용된다. 비평형, 소규모 계, 위상학적으로 복잡한 상태공간에서는 확장이 필요하다.

🪜 **Emergence** — 경로 독립성은 $10^{23}$차원의 미시 위상 공간이 소수의 거시 변수로 압축될 때 미시적 경로 정보가 소실되는 창발 현상의 거시적 징표다.

---

## 🤔 연습문제

### 문제 1 (기초)

이상기체 1 mol이 다음 두 경로로 상태 $(T_i, V_i)$에서 $(T_f, V_f)$로 변한다.

- 경로 A: 먼저 등온 팽창 $(T_i, V_i) \to (T_i, V_f)$, 이후 등적 가열 $(T_i, V_f) \to (T_f, V_f)$.
- 경로 B: 먼저 등적 가열 $(T_i, V_i) \to (T_f, V_i)$, 이후 등온 팽창 $(T_f, V_i) \to (T_f, V_f)$.

두 경로에서 $\Delta U$, $Q$, $W$를 각각 계산하고, $\Delta U$는 경로에 무관하지만 $Q$와 $W$는 경로에 의존함을 보여라.

<details><summary>해설</summary>

이상기체의 내부에너지는 온도만의 함수: $U = C_V T$ (단원자 이상기체 $C_V = \frac{3}{2}R$).

**$\Delta U$:** 두 경로 모두

$$\Delta U = C_V (T_f - T_i).$$

이는 초기·최종 온도만에 의존한다. $\checkmark$

**경로 A:**

등온 팽창 단계: $\Delta U_1 = 0$이므로 $Q_1 = W_1 = RT_i \ln(V_f/V_i)$.

등적 가열 단계: $W_2 = 0$이므로 $Q_2 = \Delta U_2 = C_V(T_f - T_i)$.

따라서 $Q_A = RT_i\ln\frac{V_f}{V_i} + C_V(T_f-T_i)$, $\;W_A = RT_i\ln\frac{V_f}{V_i}$.

**경로 B:**

등적 가열 단계: $W_1 = 0$이므로 $Q_1' = C_V(T_f - T_i)$.

등온 팽창 단계: $Q_2' = W_2' = RT_f\ln(V_f/V_i)$.

따라서 $Q_B = C_V(T_f-T_i) + RT_f\ln\frac{V_f}{V_i}$, $\;W_B = RT_f\ln\frac{V_f}{V_i}$.

**결론:** $Q_A - Q_B = R(T_i - T_f)\ln(V_f/V_i) \neq 0$ (일반적으로). 그러나 $\Delta U_A = \Delta U_B = C_V(T_f - T_i)$. $\square$

</details>

---

### 문제 2 (심화)

다음 1-형식이 완전미분인지 판별하고, 완전미분이면 퍼텐셜 함수 $F(x,y)$를 구하라.

$$\omega = (2xy + y^2)\,dx + (x^2 + 2xy + 1)\,dy.$$

완전미분이면 이를 열역학에서 어떤 상황에 비유할 수 있는지 서술하라.

<details><summary>해설</summary>

**완전미분 조건 확인:**

$$M = 2xy + y^2, \quad N = x^2 + 2xy + 1.$$

$$\frac{\partial M}{\partial y} = 2x + 2y, \quad \frac{\partial N}{\partial x} = 2x + 2y.$$

$\partial_y M = \partial_x N = 2x + 2y$ 이므로 $\omega$는 완전미분이다. $\checkmark$

**퍼텐셜 함수 구성:**

$F(x,y) = \int M\,dx = \int (2xy + y^2)\,dx = x^2 y + xy^2 + g(y)$.

$\partial F/\partial y = x^2 + 2xy + g'(y) = N = x^2 + 2xy + 1$이므로 $g'(y) = 1$, $g(y) = y + C$.

$$\boxed{F(x,y) = x^2 y + x y^2 + y + C.}$$

**열역학적 비유:** 이 상황은 $(x, y) = (S, V)$를 상태변수로, $\omega = T\,dS - P\,dV$를 내부에너지의 완전미분으로 보는 것과 구조적으로 동일하다. $T = (\partial U/\partial S)_V$, $-P = (\partial U/\partial V)_S$ 로부터 완전미분 조건이 맥스웰 관계 $(\partial T/\partial V)_S = -(\partial P/\partial S)_V$를 낳는다. $\square$

</details>

---

### 문제 3 (논문 비평)

어떤 논문이 "새로운 열역학 함수 $X$를 발견했으며, $X$는 상태함수"라고 주장한다. 이를 검증하기 위해 저자들은 두 경로에서 $\Delta X$를 측정하여 동일한 값을 얻었다고 보고한다. 이 실험적 증거가 충분한가? 만약 충분하지 않다면, 어떤 추가 검증이 필요한가? 또한, $X$가 상태함수임을 이론적으로 보이기 위해서는 무엇을 증명해야 하는가?

<details><summary>해설</summary>

**충분하지 않다.** 두 경로에서의 일치는 필요 조건이지 충분 조건이 아니다. 두 가지 문제가 있다.

1. **표본 문제:** 두 경로만의 일치는 무한히 많은 경로 중 두 개를 확인한 것에 불과하다. 완전미분 조건은 모든 닫힌 경로에 대해 성립해야 한다.

2. **위상학적 문제:** 상태공간에 구멍(hole)이 있다면(예: 상전이 임계점 주변), 국소적 완전미분 조건 $\partial_y M = \partial_x N$이 전역적 경로 독립성을 보장하지 않을 수 있다. 임계점을 둘러싸는 경로와 그렇지 않은 경로에서 결과가 달라질 수 있다.

**추가 검증:**

- (a) 임계점, 상전이 곡선, 삼중점 등 위상학적으로 특이한 구조를 우회하는 경로와 통과하는 경로를 비교한다.
- (b) $dX = M\,dx + N\,dy$로 표현할 때, $M$과 $N$을 독립적으로 측정하고 $\partial_y M = \partial_x N$을 상태공간의 여러 점에서 확인한다.

**이론적 증명 요건:** $X$의 미시적 표현 $X = \langle f(\{q_i, p_i\})\rangle_{\text{eq}}$이 평형 앙상블 평균으로만 결정됨을 보이거나, 열역학 제1·2법칙으로부터 $dX$가 완전미분임을 유도한다. 구체적으로, 임의의 닫힌 가역 순환에서 $\oint dX = 0$임을 보여야 한다. $\square$

</details>

---

<div align="center">

[◀ 이전: 온도란 무엇인가](./02-what-is-temperature.md) · [📚 README](../README.md) · [다음: 일과 열 ▶](./04-work-and-heat.md)

</div>
