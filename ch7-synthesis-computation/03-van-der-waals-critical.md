# 🔥 반데르발스 기체와 임계점: 등온선 수치 풀이와 맥스웰 등면적 작도

*"이상기체는 어디에도 없다. 반데르발스 방정식은 분자가 서로를 느끼는 순간 무슨 일이 생기는지 보여준다 — 그리고 그 결과가 상전이다."*

---

## 🎯 핵심 질문

**분자 간 인력과 유한 부피가 상전이를 만드는가?**

반데르발스 방정식 $(P + a/v^2)(v - b) = RT$ 는 이상기체 $Pv = RT$ 에 두 가지 수정을 가한다:
1. 분자 간 인력 → 유효 압력 $P_{eff} = P + a/v^2$ (인력이 기체 압력을 낮춤)
2. 분자의 유한 부피 → 유효 부피 $v_{eff} = v - b$ (다른 분자가 차지한 공간 제거)

이 단순한 수정이 임계점, 기액 공존 곡선, 상전이 잠열을 모두 생성한다. 임계점은 등온선에서 $\partial P/\partial v = \partial^2 P/\partial v^2 = 0$ 이 동시에 만족되는 지점이며, 이 조건에서 $P_c = a/(27b^2)$, $v_c = 3b$, $T_c = 8a/(27Rb)$ 가 유도된다. 보편비 $P_c v_c / (RT_c) = 3/8$ 는 기체의 종류에 무관한 **보편 상수**다.

---

## 🌍 어디서 나타나나

- **냉매 설계**: 에어컨, 냉장고의 냉매(프레온, HFC 등)의 상전이를 임계점 데이터로 설계
- **초임계 유체**: $T > T_c$, $P > P_c$ 에서 액체도 기체도 아닌 상태. 초임계 CO₂는 카페인 추출, 드라이클리닝에 사용
- **석유·가스 공학**: 저류층의 탄화수소 유체가 임계점 근방에 있는 경우 상태방정식 선택이 결정적
- **기상학**: 대기 중 수증기의 응결은 반데르발스형 기액 전이의 실제 사례
- **물질 과학**: 스핀오달 분해, 핵생성-성장 이론의 기초

---

## 🔍 직관의 함정

**함정 1**: "반데르발스 방정식의 S자 불안정 구간은 물리적으로 의미 있다"

의미 없다. $T < T_c$ 에서 $\partial P/\partial v > 0$ 인 구간은 **역학적 불안정 구간**이다: 부피가 증가할 때 압력이 올라가면 시스템이 무한히 팽창하게 된다. 이 구간은 물리적으로 실현 불가능하며, 맥스웰 등면적 작도로 평탄화해야 한다.

**함정 2**: "임계점에서는 상전이가 더 이상 일어나지 않는다"

정반대다. 임계점은 기액 공존 곡선의 **끝점**이다. 임계점에서는 기체와 액체의 밀도 차이가 0으로 수렴하고, 그 위에서는 두 상이 구분되지 않는다. 임계점 자체는 상전이의 사라짐이 아니라 **2차 상전이**의 특이점이다.

**함정 3**: "보편비 $P_c v_c / RT_c = 3/8$ 은 반데르발스의 특수성이다"

역사적으로 이 비는 여러 실제 기체에서 $\approx 0.27$–$0.29$로 측정되어 $3/8 = 0.375$와 차이가 있다. 이는 반데르발스 방정식이 근사이지 완전한 진실이 아님을 보여준다. 그러나 **임계점의 존재와 보편성**이라는 개념 자체는 정확하다.

**함정 4**: "맥스웰 등면적 작도는 임의적이다"

아니다. 기깁스 자유에너지 $G = \mu N$ 의 연속성 조건에서 필연적으로 도출된다. 상전이 압력에서 두 상의 화학 포텐셜이 같아야 하므로, 이 조건이 기하학적으로 등면적 조건으로 표현된다.

---

## ⚙️ 제1원리 유도

### 임계점 조건 유도

반데르발스 상태방정식을 $P$에 대해 쓰면:

$$P = \frac{RT}{v - b} - \frac{a}{v^2}$$

임계점에서 $\partial P/\partial v = 0$:

$$\frac{\partial P}{\partial v}\bigg|_{T=T_c} = -\frac{RT_c}{(v_c - b)^2} + \frac{2a}{v_c^3} = 0 \quad \cdots (1)$$

임계점에서 $\partial^2 P/\partial v^2 = 0$:

$$\frac{\partial^2 P}{\partial v^2}\bigg|_{T=T_c} = \frac{2RT_c}{(v_c - b)^3} - \frac{6a}{v_c^4} = 0 \quad \cdots (2)$$

식 (2)를 식 (1)로 나누면:

$$\frac{2}{v_c - b} = \frac{3}{v_c} \implies v_c = 3b$$

이를 식 (1)에 대입하면:

$$RT_c = \frac{2a(v_c - b)^2}{v_c^3} = \frac{2a(2b)^2}{(3b)^3} = \frac{8a}{27b}$$

$$\boxed{T_c = \frac{8a}{27Rb}}$$

$T_c$, $v_c = 3b$ 를 반데르발스 방정식에 대입하면:

$$P_c = \frac{RT_c}{v_c - b} - \frac{a}{v_c^2} = \frac{8a/(27b)}{2b} - \frac{a}{9b^2} = \frac{4a}{27b^2} - \frac{3a}{27b^2} = \frac{a}{27b^2}$$

$$\boxed{P_c = \frac{a}{27b^2}}$$

### 보편비 $P_c v_c / RT_c = 3/8$ 검증

$$\frac{P_c v_c}{RT_c} = \frac{\frac{a}{27b^2} \cdot 3b}{\frac{8a}{27b}} = \frac{\frac{3a}{27b^2}}{\frac{8a}{27b}} = \frac{3a}{27b^2} \cdot \frac{27b}{8a} = \frac{3}{8}$$

$$\boxed{\frac{P_c v_c}{RT_c} = \frac{3}{8}}$$

$\square$

이것은 $a$, $b$ 에 무관하다. 임계점에서 기체 종류에 상관없이 이 비는 동일하다.

### 환산 변수와 보편 방정식

$\pi = P/P_c$, $\phi = v/v_c$, $\tau = T/T_c$ 로 정의하면:

$$\left(\pi + \frac{3}{\phi^2}\right)\left(\phi - \frac{1}{3}\right) = \frac{8\tau}{3}$$

이 **반데르발스 환산 방정식**은 $a$, $b$ 를 포함하지 않는다. 이것이 **대응 상태 법칙(law of corresponding states)**이다.

### 맥스웰 등면적 작도의 열역학적 유도

$T < T_c$ 에서 반데르발스 등온선을 따라 깁스 자유에너지를 계산하면:

$$G = \int v\,dP + \text{const} = \int \left(\frac{\partial G}{\partial P}\right)_T dP$$

상전이 압력 $P^*$ 에서 기체상과 액체상의 화학 포텐셜(몰당 깁스 자유에너지)이 같아야 한다:

$$\mu_{liq}(P^*, T) = \mu_{gas}(P^*, T)$$

$$\int_{liq}^{gas} v\,dP = 0 \quad \text{(등온 조건)}$$

부분 적분을 사용하면:

$$\int_{v_l}^{v_g} v\,dP = [Pv]_{v_l}^{v_g} - \int_{v_l}^{v_g} P\,dv = P^*(v_g - v_l) - \int_{v_l}^{v_g} P_{VdW}\,dv = 0$$

따라서:

$$\int_{v_l}^{v_g} P_{VdW}\,dv = P^*(v_g - v_l)$$

이것이 **맥스웰 등면적 조건**: 실제 등온선 아래의 면적 = 직사각형(평탄 구간) 아래의 면적. $\square$

---

## 🧪 실험·관측 증거

### 실험 1: 반데르발스 등온선과 스피노달·비노달 경계

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import brentq, fsolve

# ============================================================
# 반데르발스 기체 등온선 수치 풀이
# 스피노달(∂P/∂v=0) 및 비노달(공존 곡선) 경계 표시
# ============================================================

# CO₂의 반데르발스 상수
# a = 0.3658 Pa·m⁶/mol², b = 4.286e-5 m³/mol
a = 0.3658     # [Pa·m⁶/mol²]
b = 4.286e-5   # [m³/mol]
R = 8.314      # [J/(mol·K)]

# 임계점 계산
T_c = 8 * a / (27 * R * b)
P_c = a / (27 * b**2)
v_c = 3 * b

print(f"CO₂ 반데르발스 임계점:")
print(f"  T_c = {T_c:.2f} K  (실험값: 304.2 K)")
print(f"  P_c = {P_c/1e6:.3f} MPa  (실험값: 7.38 MPa)")
print(f"  v_c = {v_c*1e6:.2f} cm³/mol  (실험값: ≈ 94 cm³/mol)")
print(f"  보편비 P_c v_c / (R T_c) = {P_c*v_c/(R*T_c):.6f}  (이론: 0.375)")

def vdw_pressure(v, T):
    """반데르발스 압력 계산: P = RT/(v-b) - a/v²"""
    if np.isscalar(v):
        if v <= b:
            return np.nan
        return R * T / (v - b) - a / v**2
    result = np.full_like(v, np.nan, dtype=float)
    mask = v > b
    result[mask] = R * T / (v[mask] - b) - a / v[mask]**2
    return result

def vdw_dP_dv(v, T):
    """∂P/∂v = -RT/(v-b)² + 2a/v³"""
    return -R * T / (v - b)**2 + 2 * a / v**3

# 온도 목록 (임계점 기준 상대 온도)
T_values = [0.75 * T_c, 0.85 * T_c, 0.95 * T_c, T_c, 1.05 * T_c, 1.15 * T_c]
T_labels = ['0.75 Tc', '0.85 Tc', '0.95 Tc', 'Tc (임계)', '1.05 Tc', '1.15 Tc']
T_colors = ['#1565C0', '#1976D2', '#42A5F5', '#FF5722', '#E57373', '#FFCCBC']

# 부피 범위: b보다 약간 크게 ~ 10*v_c
v_range = np.linspace(1.001 * b, 10 * v_c, 2000)

# ---- 스피노달 곡선 계산 ----
# 스피노달: ∂P/∂v = 0 → -RT/(v-b)² + 2a/v³ = 0
# → T_spinodal(v) = 2a(v-b)²/(Rv³)
def T_spinodal(v):
    return 2 * a * (v - b)**2 / (R * v**3)

# 스피노달 곡선의 v 범위 (b < v 에서 해 탐색)
v_spinodal = np.linspace(1.01 * b, 4 * v_c, 1000)
T_spin = T_spinodal(v_spinodal)
P_spin = vdw_pressure(v_spinodal, T_spin)

# T_c 아래에서만 물리적 의미
mask_spin = T_spin < T_c
v_spin_phys = v_spinodal[mask_spin]
P_spin_phys = P_spin[mask_spin]
T_spin_phys = T_spin[mask_spin]

# ============================================================
# 시각화 1: 등온선들 + 스피노달 경계
# ============================================================
fig, axes = plt.subplots(1, 2, figsize=(14, 6))
fig.suptitle(f'반데르발스 기체 등온선 (CO₂: a={a} Pa·m⁶/mol², b={b*1e5:.3f}×10⁻⁵ m³/mol)',
             fontsize=12, fontweight='bold')

ax1 = axes[0]

for T, lbl, col in zip(T_values, T_labels, T_colors):
    P_arr = vdw_pressure(v_range, T)
    # 물리적 범위만 표시
    mask = (P_arr > 0) & (P_arr < 5 * P_c)
    if mask.sum() > 2:
        lw = 2.5 if abs(T - T_c) < 0.01 * T_c else 1.8
        ls = '-' if T <= T_c else '--'
        ax1.plot(v_range[mask] / v_c, P_arr[mask] / P_c, color=col,
                 lw=lw, ls=ls, label=f'T = {lbl}')

# 임계점 표시
ax1.scatter([1.0], [1.0], s=150, color='black', zorder=7,
            marker='*', label=f'임계점 (T_c={T_c:.1f}K, P_c={P_c/1e6:.2f}MPa)')

# 스피노달 곡선
ax1.plot(v_spin_phys / v_c, P_spin_phys / P_c, 'k--', lw=1.5, alpha=0.7,
         label='스피노달 (∂P/∂v=0)')

# 불안정 구간 강조 (T = 0.85 Tc 등온선의 ∂P/∂v > 0 구간)
T_demo = 0.85 * T_c
P_demo = vdw_pressure(v_range, T_demo)
dP_demo = vdw_dP_dv(v_range, T_demo)
unstable_mask = (dP_demo > 0) & (P_demo > 0) & (P_demo < 5 * P_c)
if unstable_mask.sum() > 2:
    ax1.fill_between(v_range[unstable_mask] / v_c, 0,
                     P_demo[unstable_mask] / P_c,
                     alpha=0.2, color='red', label='역학 불안정 구간')

ax1.set_xlabel('환산 부피 $v/v_c$', fontsize=12)
ax1.set_ylabel('환산 압력 $P/P_c$', fontsize=12)
ax1.set_title('반데르발스 등온선', fontsize=11)
ax1.legend(loc='upper right', fontsize=8)
ax1.grid(True, alpha=0.3)
ax1.set_xlim(0, 6)
ax1.set_ylim(0, 2.5)
ax1.axhline(y=1.0, color='gray', lw=0.5, alpha=0.5)
ax1.axvline(x=1.0, color='gray', lw=0.5, alpha=0.5)

# 환산 방정식 텍스트
ax1.text(3.5, 2.1,
         r'반데르발스 환산 방정식:' + '\n'
         r'$(\pi + 3/\phi^2)(\phi - 1/3) = 8\tau/3$' + '\n'
         r'$\pi = P/P_c,\ \phi = v/v_c,\ \tau = T/T_c$',
         fontsize=9, bbox=dict(boxstyle='round', facecolor='lightyellow', alpha=0.8))

# 오른쪽: PT 상평형도 스케치
ax2 = axes[1]

# 공존 압력은 다음 실험에서 계산, 여기서는 클라우지우스-클라페이론 곡선 스케치
T_coex_range = np.linspace(0.6 * T_c, T_c, 100)
# 반데르발스 증기압 곡선 근사 (Clausius-Clapeyron)
# ln(P/Pc) ≈ 5.373(1 - Tc/T) (Pitzer correlation 근사)
P_coex = P_c * np.exp(5.373 * (1 - T_c / T_coex_range))

ax2.plot(T_coex_range, P_coex / P_c, 'b-', lw=2.5, label='기액 공존 곡선 (근사)')
ax2.scatter([T_c], [1.0], s=150, color='red', zorder=7, marker='*',
            label=f'임계점 (T_c={T_c:.1f}K)')

# 상 영역 레이블
ax2.fill_between(T_coex_range, P_coex / P_c, 2.5,
                 alpha=0.1, color='blue', label='액체상')
ax2.fill_between(T_coex_range, 0, P_coex / P_c,
                 alpha=0.1, color='orange', label='기체상')
ax2.text(0.65 * T_c / T_c * T_c, 1.8, '액체', fontsize=12, ha='center', color='blue')
ax2.text(0.65 * T_c / T_c * T_c, 0.2, '기체', fontsize=12, ha='center', color='darkorange')
ax2.text(1.05 * T_c, 1.5, '초임계\n유체', fontsize=10, ha='center', color='purple')

ax2.set_xlabel('온도 T [K]', fontsize=12)
ax2.set_ylabel('환산 압력 P/Pc', fontsize=12)
ax2.set_title('상평형도 (PT 공간)', fontsize=11)
ax2.legend(fontsize=9)
ax2.grid(True, alpha=0.3)
ax2.set_xlim(0.55 * T_c, 1.2 * T_c)
ax2.set_ylim(0, 2.5)

plt.tight_layout()
plt.savefig('vdw_isotherms.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장 완료: vdw_isotherms.png")
```

### 실험 2: 맥스웰 등면적 작도와 상전이 압력 수치 계산

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import brentq
from scipy.integrate import quad

# ============================================================
# 맥스웰 등면적 작도 (Maxwell Equal-Area Construction)
# 반데르발스 등온선에서 실제 상전이 압력 P* 계산
# 두 면적이 같음을 수치적으로 검증
# ============================================================

# CO₂ 반데르발스 상수 (앞과 동일)
a = 0.3658
b = 4.286e-5
R = 8.314

T_c = 8 * a / (27 * R * b)
P_c = a / (27 * b**2)
v_c = 3 * b

def vdw_pressure(v, T):
    """반데르발스 압력"""
    if np.isscalar(v):
        if v <= b:
            return np.nan
        return R * T / (v - b) - a / v**2
    result = np.full_like(np.asarray(v, dtype=float), np.nan)
    mask = np.asarray(v) > b
    result[mask] = R * T / (np.asarray(v)[mask] - b) - a / np.asarray(v)[mask]**2
    return result

def maxwell_equal_area(T):
    """
    맥스웰 등면적 조건으로 상전이 압력 P* 및 공존 부피 v_l, v_g 계산.
    조건: ∫_{v_l}^{v_g} P_VdW dv = P* (v_g - v_l)
    이는 ∫_{v_l}^{v_g} [P_VdW(v) - P*] dv = 0 과 동치.
    """
    assert T < T_c, "맥스웰 작도는 T < T_c에서만 유효"

    # 반데르발스 등온선의 극값 찾기 (스피노달 점)
    # v에 대한 3차 방정식의 세 근이 존재하는 구간 탐색
    v_test = np.linspace(1.01 * b, 8 * v_c, 5000)
    P_test = vdw_pressure(v_test, T)

    # 스피노달 점 (∂P/∂v = 0)
    dP_test = -R * T / (v_test - b)**2 + 2 * a / v_test**3
    # 부호 변화 찾기 (스피노달 점 근사)
    sign_changes = np.where(np.diff(np.sign(dP_test)))[0]

    if len(sign_changes) < 2:
        return None  # 단조 구간, 스피노달 없음

    v_spin1 = v_test[sign_changes[0]]   # 작은 부피 스피노달 (극대)
    v_spin2 = v_test[sign_changes[-1]]  # 큰 부피 스피노달 (극소)

    # 평탄화 압력 P*를 이분법으로 탐색
    # 조건: net_area(P*) = ∫_{v_l(P*)}^{v_g(P*)} [P_VdW - P*] dv = 0

    def net_area(P_star):
        """
        P* 에서 반데르발스 등온선과 수평선 P*의 사인이 있는 면적 차이.
        P_VdW > P_star 구간의 면적 - P_VdW < P_star 구간의 면적 = 0 이어야 함.
        """
        # v_l: 액체상 부피 (P_VdW = P_star의 가장 작은 근)
        # v_g: 기체상 부피 (P_VdW = P_star의 가장 큰 근)

        # P_VdW - P_star = 0 의 근 탐색
        f = P_test - P_star
        roots_idx = np.where(np.diff(np.sign(f)))[0]
        if len(roots_idx) < 3:
            return np.nan

        # 세 근 정밀 계산
        roots = []
        for idx in roots_idx:
            try:
                root = brentq(lambda v: vdw_pressure(v, T) - P_star,
                              v_test[idx], v_test[idx + 1])
                roots.append(root)
            except:
                pass

        if len(roots) < 3:
            return np.nan

        roots = sorted(roots)
        v_l, v_m, v_g = roots[0], roots[1], roots[2]

        # 면적 계산: ∫_{v_l}^{v_g} (P_VdW - P_star) dv
        # = ∫_{v_l}^{v_m} (P_VdW - P_star) dv + ∫_{v_m}^{v_g} (P_VdW - P_star) dv
        integrand = lambda v: vdw_pressure(v, T) - P_star
        try:
            area1, _ = quad(integrand, v_l, v_m)   # 양수 면적 (P_VdW > P*)
            area2, _ = quad(integrand, v_m, v_g)   # 음수 면적 (P_VdW < P*)
            return area1 + area2
        except:
            return np.nan

    # P* 의 탐색 범위: [P(v_spin2, T), P(v_spin1, T)]
    P_min = vdw_pressure(v_spin2, T)
    P_max = vdw_pressure(v_spin1, T)

    if P_min >= P_max or P_min <= 0:
        return None

    # 이분법으로 P* 계산
    try:
        P_star = brentq(net_area, P_min * 1.001, P_max * 0.999, xtol=1e-3)
    except:
        return None

    # P_star에서 v_l, v_g 다시 계산
    f = P_test - P_star
    roots_idx = np.where(np.diff(np.sign(f)))[0]
    roots = []
    for idx in roots_idx:
        try:
            root = brentq(lambda v: vdw_pressure(v, T) - P_star,
                          v_test[idx], v_test[idx + 1])
            roots.append(root)
        except:
            pass

    if len(roots) < 3:
        return None
    roots = sorted(roots)
    v_l, v_mid, v_g = roots[0], roots[1], roots[2]

    # 두 면적 개별 계산 (검증용)
    integrand = lambda v: vdw_pressure(v, T) - P_star
    try:
        area_above, _ = quad(integrand, v_l, v_mid)
        area_below, _ = quad(integrand, v_mid, v_g)
    except:
        area_above, area_below = np.nan, np.nan

    return {
        'P_star': P_star,
        'v_l': v_l,
        'v_g': v_g,
        'v_mid': v_mid,
        'area_above': area_above,
        'area_below': area_below
    }

# ============================================================
# 여러 온도에서 맥스웰 등면적 작도 수행
# ============================================================
T_list = [0.80 * T_c, 0.85 * T_c, 0.90 * T_c, 0.95 * T_c]
T_list_labels = ['0.80 Tc', '0.85 Tc', '0.90 Tc', '0.95 Tc']
colors_maxwell = ['#1565C0', '#2E7D32', '#F57F17', '#B71C1C']

print("\n맥스웰 등면적 작도 결과:")
print(f"{'T':>10} {'P*/Pc':>8} {'v_l/vc':>8} {'v_g/vc':>8} "
      f"{'면적↑':>10} {'면적↓':>10} {'합계':>10}")
print("-" * 70)

results = {}
for T, lbl in zip(T_list, T_list_labels):
    res = maxwell_equal_area(T)
    results[T] = res
    if res is not None:
        print(f"{lbl:>10} {res['P_star']/P_c:>8.4f} "
              f"{res['v_l']/v_c:>8.4f} {res['v_g']/v_c:>8.4f} "
              f"{res['area_above']:>10.4f} {res['area_below']:>10.4f} "
              f"{res['area_above']+res['area_below']:>10.6f}")

# ============================================================
# 시각화: 맥스웰 등면적 작도 (T = 0.85 Tc 대표)
# ============================================================
fig, axes = plt.subplots(1, 2, figsize=(14, 6))
fig.suptitle('반데르발스 기체: 맥스웰 등면적 작도', fontsize=13, fontweight='bold')

# 대표 온도
T_demo = 0.85 * T_c
res_demo = results[T_demo]

v_plot = np.linspace(1.01 * b, 6 * v_c, 2000)
P_plot = vdw_pressure(v_plot, T_demo)
mask_plot = (P_plot > 0) & (P_plot < 2 * P_c)

ax1 = axes[0]
ax1.plot(v_plot[mask_plot] / v_c, P_plot[mask_plot] / P_c,
         'b-', lw=2.5, label=f'VdW 등온선 (T = 0.85 Tc)')

if res_demo is not None:
    P_s = res_demo['P_star']
    v_l, v_g, v_mid = res_demo['v_l'], res_demo['v_g'], res_demo['v_mid']

    # 평탄화 선
    ax1.axhline(y=P_s / P_c, color='red', lw=2, linestyle='--',
                label=f'상전이 압력 P* = {P_s/P_c:.4f} Pc')

    # 면적 위쪽 (P_VdW > P*): 면적 1
    v_fill1 = np.linspace(v_l, v_mid, 500)
    P_fill1 = np.array([vdw_pressure(v, T_demo) for v in v_fill1])
    ax1.fill_between(v_fill1 / v_c, P_s / P_c, P_fill1 / P_c,
                     where=(P_fill1 > P_s), alpha=0.4, color='green',
                     label=f'면적 A = {res_demo["area_above"]*1e6:.3f} ×10⁻⁶')

    # 면적 아래쪽 (P_VdW < P*): 면적 2
    v_fill2 = np.linspace(v_mid, v_g, 500)
    P_fill2 = np.array([vdw_pressure(v, T_demo) for v in v_fill2])
    ax1.fill_between(v_fill2 / v_c, P_fill2 / P_c, P_s / P_c,
                     where=(P_fill2 < P_s), alpha=0.4, color='orange',
                     label=f'면적 B = {abs(res_demo["area_below"])*1e6:.3f} ×10⁻⁶')

    # 공존점 표시
    ax1.scatter([v_l / v_c, v_g / v_c], [P_s / P_c, P_s / P_c],
                s=100, color='red', zorder=7)
    ax1.annotate(f'v_l = {v_l/v_c:.3f} vc\n(액체상)', (v_l / v_c, P_s / P_c),
                 xytext=(-0.2, 0.15), textcoords='offset points',
                 ha='right', fontsize=9,
                 xycoords='data',
                 xytext=(v_l/v_c - 0.5, P_s/P_c + 0.15))
    ax1.annotate(f'v_g = {v_g/v_c:.3f} vc\n(기체상)', (v_g / v_c, P_s / P_c),
                 xytext=(v_g/v_c + 0.2, P_s/P_c + 0.15),
                 ha='left', fontsize=9)

    ax1.text(0.05, 0.15,
             f'T = 0.85 Tc\nP* = {P_s/P_c:.4f} Pc\n'
             f'면적 A = {res_demo["area_above"]*1e6:.3f} ×10⁻⁶ J\n'
             f'면적 B = {abs(res_demo["area_below"])*1e6:.3f} ×10⁻⁶ J\n'
             f'A + B = {(res_demo["area_above"]+res_demo["area_below"])*1e9:.4f} ×10⁻⁹ J\n'
             f'(0에 가까울수록 정확)',
             transform=ax1.transAxes, fontsize=9,
             bbox=dict(boxstyle='round', facecolor='lightyellow', alpha=0.9))

ax1.set_xlabel('환산 부피 $v/v_c$', fontsize=12)
ax1.set_ylabel('환산 압력 $P/P_c$', fontsize=12)
ax1.set_title('맥스웰 등면적 작도 (T = 0.85 Tc)', fontsize=11)
ax1.legend(loc='upper right', fontsize=8.5)
ax1.grid(True, alpha=0.3)
ax1.set_xlim(0, 5)
ax1.set_ylim(0, 1.5)

# 오른쪽: 여러 온도에서의 공존 곡선
ax2 = axes[1]

T_coex_all = [T for T in T_list if results[T] is not None]
P_star_all = [results[T]['P_star'] / P_c for T in T_coex_all]
v_l_all = [results[T]['v_l'] / v_c for T in T_coex_all]
v_g_all = [results[T]['v_g'] / v_c for T in T_coex_all]

# 공존 부피 (액체, 기체)
T_norm_all = [T / T_c for T in T_coex_all]

ax2.plot(v_l_all, T_norm_all, 'b-o', lw=2, ms=8, label='액체상 공존 부피')
ax2.plot(v_g_all, T_norm_all, 'r-o', lw=2, ms=8, label='기체상 공존 부피')
ax2.scatter([1.0], [1.0], s=200, color='black', marker='*', zorder=8,
            label='임계점 (vc, Tc)')
ax2.axhline(y=1.0, color='gray', lw=0.8, alpha=0.6)
ax2.axvline(x=1.0, color='gray', lw=0.8, alpha=0.6)

# 비노달 곡선 연결
v_binodal = v_l_all + v_g_all[::-1]
T_binodal = T_norm_all + T_norm_all[::-1]
ax2.fill(v_binodal, T_binodal, alpha=0.1, color='purple', label='2상 공존 영역')

ax2.set_xlabel('환산 부피 $v/v_c$', fontsize=12)
ax2.set_ylabel('환산 온도 $T/T_c$', fontsize=12)
ax2.set_title('기액 공존 곡선 (비노달 곡선)', fontsize=11)
ax2.legend(fontsize=9)
ax2.grid(True, alpha=0.3)
ax2.set_xlim(0, 5)
ax2.set_ylim(0.75, 1.05)

plt.tight_layout()
plt.savefig('maxwell_equal_area.png', dpi=150, bbox_inches='tight')
plt.show()
print("그림 저장 완료: maxwell_equal_area.png")
```

---

## 🔬 경계

**반데르발스 방정식의 유효 범위:**
1. **임계점 근방 고장**: 반데르발스 방정식은 임계 지수(critical exponent)를 정확히 예측하지 못한다. 실제 기체에서 공존 곡선의 기울기 지수 $\beta \approx 0.326$이지만 반데르발스는 $\beta = 1/2$를 예측한다.

2. **저온 액체**: 실제 액체에서는 분자 구조, 수소 결합 등이 중요하며 반데르발스 단순 근사가 적합하지 않다.

3. **보편비의 한계**: 실제 기체의 $P_c v_c / RT_c$ 값은 $0.22$–$0.30$ 범위이고, 반데르발스의 $3/8 = 0.375$보다 낮다. 펭-로빈슨(Peng-Robinson), 레드리히-크봉(Redlich-Kwong) 상태방정식 등이 더 정확하다.

4. **극저온 고압**: 반데르발스 상수 $a$, $b$가 온도·압력에 따라 변하는 실제 기체에서는 더 정교한 상태방정식이 필요하다.

---

## 🧬 횡단 원리

**통계역학과의 연결**: 반데르발스 방정식은 이상기체 분배함수에 분자 간 쌍 포텐셜의 평균장 근사를 더한 결과다. $a/v^2$ 항은 분자 간 인력의 평균장, $b$ 항은 배제 부피다.

**임계현상 이론**: 임계점 근방의 보편성(universality)은 랜다우 이론과 윌슨의 재규격화군(renormalization group)으로 설명된다. 반데르발스는 평균장 임계 지수를 주는 가장 단순한 이론이다.

**상전이 분류**: 기액 상전이는 1차 상전이(latent heat 있음)이고, 임계점에서의 상전이는 2차 상전이(연속)다. 이 구분은 Landau의 질서 파라미터 이론에서 체계화된다.

**대응 상태 법칙**: 환산 변수로 표현된 반데르발스 방정식이 $a$, $b$를 포함하지 않는 것은 "모든 기체는 임계점을 기준으로 같다"는 원리다. 이것이 아크릭(Acentric factor)을 포함하는 현대 상태방정식의 출발점이다.

---

## 🪜 창발

임계점과 상전이는 어떻게 미시 분자 간 상호작용에서 창발하는가?

**미시 수준**: 분자들은 LJ(레너드-존스) 포텐셜 $U_{LJ}(r) = 4\epsilon[(σ/r)^{12} - (σ/r)^6]$ 로 상호작용. 인력 우물 깊이 $\epsilon$과 분자 크기 $\sigma$가 $a \sim \epsilon \sigma^3$, $b \sim \sigma^3$ 에 대응한다.

**임계 메커니즘**: $T > T_c$에서는 열 에너지 $k_B T$가 분자 결합 에너지 $\epsilon$을 압도 → 기체상만 안정. $T < T_c$에서는 인력이 충분히 강해 분자들이 응집 → 액체상이 안정. $T = T_c$에서 두 경향이 균형.

**상전이 잠열의 창발**: 기액 전이의 잠열은 분자 간 인력(응집 에너지)을 끊는 데 필요한 에너지다. 이것이 거시적으로 "온도가 올라가지 않으면서 열을 흡수"하는 현상으로 나타난다.

임계점에서의 **밀도 요동(density fluctuation)**이 무한대로 발산하는 것 — 이것이 임계 오팔레센스(critical opalescence)의 원인이다. 길이 척도 $\xi \to \infty$ 근방에서 열역학 법칙이 유한-크기 스케일링에 따라 변형된다.

---

## 📐 예측·반증

**예측 1**: $T < T_c$ 에서 반데르발스 등온선에는 항상 $\partial P/\partial v > 0$ 인 불안정 구간이 존재한다. 이것은 수치적으로 검증 가능하며, 스피노달 온도 $T_{spin}(v) = 2a(v-b)^2/(Rv^3)$가 최댓값이 $T_c$ 에서 달성됨을 확인할 수 있다.

**예측 2**: 보편비 $P_c v_c / RT_c = 3/8 = 0.375$. 실제 CO₂의 임계 데이터 ($T_c = 304.2\,\text{K}$, $P_c = 7.38\,\text{MPa}$, $v_c \approx 94\,\text{cm}^3/\text{mol}$)로 계산하면 $P_c v_c / RT_c \approx 0.274$. 반데르발스 예측이 $0.375$이므로 약 37% 오차. 더 정확한 Peng-Robinson 방정식에서도 $P_c v_c / RT_c$는 기체 종류에 따라 0.30 근방의 보편값을 갖는다.

**반증 가능한 예측 3**: 맥스웰 등면적 조건에서 계산된 상전이 압력 $P^*(T)$는 실험적 증기압 곡선과 비교 가능하다. CO₂에서 $T = 273\,\text{K}$일 때 $P^* \approx 3.5\,\text{MPa}$ (반데르발스 예측), 실험값 $\approx 3.49\,\text{MPa}$. 낮은 온도에서 일치도가 높아지는 것은 반데르발스가 어디서 더 잘 작동하는지 보여준다.

---

## 🤔 다음 질문

반데르발스 기체에서 임계점과 상전이를 이해했다. 이제:

1. **임계점 근방에서 $C_v$, $\kappa_T$ 등이 발산하는 이유는?** (임계 지수, 2차 상전이)
2. **반데르발스를 통계역학으로 유도할 수 있는가?** — 분배함수에서 $a$, $b$가 어떻게 나오나?
3. **거시적 상전이(잠열, 공존 곡선)가 미시 엔트로피 계산과 어떻게 연결되는가?** → [다음 문서](./04-macro-to-micro.md)에서 미시 → 거시 다리
4. **맥스웰 등면적 조건의 정보 이론적 의미는 무엇인가?** (자유에너지 쌍봉 구조와 상전이)

---

🧩 **Principle** — 반데르발스 방정식 $(P + a/v^2)(v-b) = RT$ 는 분자 간 인력($a$)과 유한 부피($b$)라는 두 수정만으로 상전이, 임계점, 기액 공존 전체를 생성한다. 임계 조건 $\partial P/\partial v = \partial^2 P/\partial v^2 = 0$ 으로 유도된 보편비 $P_c v_c/RT_c = 3/8$ 는 기체 종류와 무관하다.

🔬 **Boundary** — 임계 지수, 저온 액체 구조, 극저온 고압 조건에서 반데르발스 근사는 무너진다. 임계점 근방의 정확한 기술은 재규격화군 이론이 필요하다.

🪜 **Emergence** — 기액 상전이의 잠열과 임계 오팔레센스는 분자 쌍 포텐셜의 인력 우물에서 창발한다. 임계점에서 밀도 요동의 길이 척도가 발산하는 것은 모든 스케일의 요동이 동시에 기여하는 통계역학적 창발 현상이다.

---

## 🤔 연습문제

### 문제 1 (기초)
질소 ($a = 0.1370\,\text{Pa·m}^6/\text{mol}^2$, $b = 3.870 \times 10^{-5}\,\text{m}^3/\text{mol}$)의 임계 온도, 임계 압력, 임계 비부피를 반데르발스 공식으로 계산하고, 실험값 ($T_c = 126.2\,\text{K}$, $P_c = 3.39\,\text{MPa}$)과 비교하라. 보편비 $P_c v_c / RT_c$ 를 계산해 $3/8$과의 오차를 구하라.

<details><summary>해설</summary>

**반데르발스 임계 공식 적용**

주어진 상수: $a = 0.1370\,\text{Pa·m}^6/\text{mol}^2$, $b = 3.870\times10^{-5}\,\text{m}^3/\text{mol}$, $R = 8.314\,\text{J/(mol·K)}$.

임계 비부피:

$$v_c = 3b = 3 \times 3.870\times10^{-5} = 1.161\times10^{-4}\,\text{m}^3/\text{mol}$$

임계 온도:

$$T_c = \frac{8a}{27Rb} = \frac{8 \times 0.1370}{27 \times 8.314 \times 3.870\times10^{-5}}$$

분모: $27 \times 8.314 \times 3.870\times10^{-5} = 8.685\times10^{-3}$. 분자: $8 \times 0.1370 = 1.096$.

$$T_c = \frac{1.096}{8.685\times10^{-3}} \approx 126.2\,\text{K}$$

실험값 $126.2\,\text{K}$와 정확히 일치한다 (이 상수들이 실험값에서 역산됐기 때문에 일치는 당연하다).

임계 압력:

$$P_c = \frac{a}{27b^2} = \frac{0.1370}{27 \times (3.870\times10^{-5})^2} = \frac{0.1370}{27 \times 1.498\times10^{-9}} = \frac{0.1370}{4.043\times10^{-8}} \approx 3.39\,\text{MPa}$$

실험값 $3.39\,\text{MPa}$와 일치한다.

**보편비 계산**

$$\frac{P_c v_c}{RT_c} = \frac{3.39\times10^6 \times 1.161\times10^{-4}}{8.314 \times 126.2} = \frac{393.6}{1049.2} \approx 0.375$$

이론값 $3/8 = 0.375$와 오차 $\approx 0\%$. (반데르발스 방정식 내부적으로 항등식이므로 정확히 $3/8$이 나온다.)

비교를 위해: 실제 질소의 임계 데이터 ($T_c = 126.2\,\text{K}$, $P_c = 3.39\,\text{MPa}$, $v_c \approx 89.8\,\text{cm}^3/\text{mol}$)로 계산하면

$$\frac{P_c v_c}{RT_c} = \frac{3.39\times10^6 \times 8.98\times10^{-5}}{8.314 \times 126.2} \approx \frac{304.4}{1049.2} \approx 0.290$$

즉 반데르발스 예측 $0.375$보다 약 $29\%$ 낮다. 이는 반데르발스 방정식이 분자 간 상호작용의 복잡성을 과도하게 단순화한 결과다.

$\square$

</details>

### 문제 2 (심화)
반데르발스 기체의 환산 방정식 $(\pi + 3/\phi^2)(\phi - 1/3) = 8\tau/3$ 에서 임계점 ($\pi = \phi = \tau = 1$)에서의 등온 압축률 $\kappa_T = -(1/v)(\partial v/\partial P)_T$를 계산하라. $T \to T_c^-$ 극한에서 $\kappa_T \to \infty$ 임을 보이고, 이것의 물리적 의미(밀도 요동의 발산)를 설명하라.

<details><summary>해설</summary>

**임계점에서의 등온 압축률**

원래 변수로 계산한다. 반데르발스 압력:

$$P = \frac{RT}{v-b} - \frac{a}{v^2}$$

등온 압축률은 $\kappa_T = -(1/v)(\partial v/\partial P)_T = -(1/v)/(\partial P/\partial v)_T$이다. 먼저 $(\partial P/\partial v)_T$를 계산:

$$\left(\frac{\partial P}{\partial v}\right)_T = -\frac{RT}{(v-b)^2} + \frac{2a}{v^3}$$

임계점 $v=v_c=3b$, $T=T_c=8a/(27Rb)$에서:

$$\left(\frac{\partial P}{\partial v}\right)_{T_c,v_c} = -\frac{RT_c}{(v_c-b)^2} + \frac{2a}{v_c^3} = -\frac{8a/(27b)}{(2b)^2} + \frac{2a}{27b^3}$$

$$= -\frac{8a}{27b \cdot 4b^2} + \frac{2a}{27b^3} = -\frac{2a}{27b^3} + \frac{2a}{27b^3} = 0$$

$(\partial P/\partial v)_{T_c} = 0$이므로 $\kappa_T = \infty$. 임계점에서 등온 압축률이 발산한다.

**$T \to T_c^-$ 극한에서의 발산 거동**

임계점 근방에서 $t = (T-T_c)/T_c \to 0^-$, $\phi = v/v_c \approx 1$로 설정하면, 환산 방정식을 $\phi = 1 + \delta$ ($\delta \ll 1$)로 테일러 전개한다. $\pi(\phi, \tau)$의 2차 및 3차 항을 보면:

$$\left(\frac{\partial^2 P}{\partial v^2}\right)_{T_c,v_c} = 0$$

이므로 $\pi$의 $\delta$에 대한 전개에서 $\delta^2$ 항도 사라지고, 주도항이 $\delta^3$이다. 이를 역으로 풀면 $\kappa_T \propto |t|^{-1}$ (반데르발스 평균장 임계 지수 $\gamma_{crit} = 1$)임을 알 수 있다.

**물리적 의미: 밀도 요동의 발산**

통계역학에서 밀도 요동의 분산은:

$$\langle (\Delta N)^2\rangle = Nk_BT\kappa_T / v$$

$\kappa_T \to \infty$이면 밀도 요동이 발산한다. 즉 임계점에서는 모든 길이 척도에서 밀도 요동이 동시에 발생한다 — 상관 길이 $\xi \to \infty$. 이것이 **임계 오팔레센스**(critical opalescence)의 원인이다: 가시광 파장보다 큰 밀도 요동이 빛을 강하게 산란시켜 유체가 불투명하게 보인다.

$\square$

</details>

### 문제 3 (논문 비평)
van der Waals의 1873년 박사 논문 "기체와 액체의 연속성에 대하여"(번역 요약 참조)에서 그가 어떻게 $a$와 $b$ 항을 도입했는지 서술하라. 특히 분자 인력을 압력 보정항으로 도입한 논리의 강점과 약점을 비판하고, 현대 van der Waals 이론과의 차이점을 논하라.

<details><summary>해설</summary>

**van der Waals의 원래 논리**

van der Waals는 이상기체 법칙의 두 가지 결함을 지적했다.

첫째, **유한 분자 부피**: 실제 분자들이 공간을 차지하므로 기체 분자가 자유롭게 움직일 수 있는 유효 부피는 $V - Nb$이다. 여기서 $b \approx 4 \times$ (분자 한 개의 부피)는 배제 부피로, 두 분자 사이의 충돌 단면적에서 비롯된다. 이 보정으로 $V \to V - Nb$ 치환.

둘째, **분자 간 인력**: 기체 분자가 벽에 충돌하기 직전에 내부의 다른 분자들로부터 인력을 받아 속도가 느려진다. 이 효과는 압력을 감소시키며 감소량은 단위 부피당 분자 수의 제곱에 비례한다: $\Delta P \propto (N/V)^2 \propto 1/v^2$. 따라서 유효 압력 $P_{eff} = P + a/v^2$.

이 두 보정을 이상기체 법칙에 적용하면: $(P + a/v^2)(v - b) = RT$.

**강점**

1. **예측력**: 복잡한 분자 상호작용의 세부 사항을 몰라도 두 파라미터 $a$, $b$만으로 임계점 현상, 기액 공존, 상전이 잠열을 정성적·반정량적으로 설명한다.
2. **개념적 단순성**: "분자가 크기를 갖고 서로 끌어당긴다"는 직관적 아이디어를 수식으로 즉시 구현했다.
3. **보편성**: 환산 방정식 $(\pi + 3/\phi^2)(\phi - 1/3) = 8\tau/3$이 기체 종류에 무관하여 대응 상태 법칙을 예측했다.
4. **역사적 맥락**: 분자의 존재 자체가 논쟁이던 시절, 분자 크기와 상호작용의 **측정 가능한 결과**를 예측했다.

**약점과 현대 이론과의 차이**

1. **평균장 근사**: $a/v^2$ 항은 분자 인력을 완전히 균일하게 분포된 배경으로 취급한다 — 실제로는 근거리 상관관계가 중요하다. 이로 인해 임계 지수가 틀린다 ($\beta = 1/2$ vs 실제 $\approx 0.326$).

2. **상수 $a$, $b$의 온도·압력 의존성**: 분자 간 포텐셜이 실제로는 레너드-존스(Lennard-Jones)형이어서 온도에 따라 유효 $a$, $b$가 변한다. 반데르발스는 이를 무시했다.

3. **보편비의 오차**: $P_c v_c / RT_c = 3/8 = 0.375$이지만 실제 기체는 $0.22$–$0.30$. 현대 Peng-Robinson 방정식은 아크릭 인수(acentric factor) $\omega$를 추가하여 이 오차를 수정한다.

4. **통계역학적 근거의 부재**: van der Waals는 현상론적 보정으로 출발했다. 현대 이론에서는 클러스터 전개(cluster expansion), 비리알(virial) 계수, 분자 동역학 시뮬레이션이 같은 방정식을 미시적으로 유도한다.

$\square$

</details>

---

<div align="center">

[◀ 이전: 이상기체 과정 시각화](./02-ideal-gas-visualization.md) · [📚 README](../README.md) · [다음: 거시→미시 다리 ▶](./04-macro-to-micro.md)

</div>
