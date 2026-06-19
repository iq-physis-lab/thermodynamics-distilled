# 🔥 열기관과 냉동기

*"자연은 공짜 점심을 허락하지 않는다. 일을 얻으려면 반드시 엔트로피의 값을 치러야 한다."*

---

## 🎯 핵심 질문

증기기관이 발명된 지 200년이 지났다. 우리는 여전히 묻는다:

> **열기관은 얼마나 효율적일 수 있는가? 그 한계는 어디서 오는가?**

답의 예고: 효율의 천장은 $\eta_{\rm Carnot} = 1 - T_c/T_h$ 로 완전히 고온원·저온원의 온도비만으로 결정된다. 이것은 공학적 한계가 아니라 열역학 제2법칙 자체에서 파생되는 불평등이다. 실제 기관은 마찰·열누설·유한-속도 팽창 등의 비가역성으로 인해 이 천장 아래 머문다. 냉동기와 열펌프는 같은 부등식의 역방향 버전을 따른다.

---

## 🌍 어디서 나타나나

- **발전소**: 석탄·핵연료로 물을 끓여 증기터빈을 돌리는 랭킨(Rankine) 사이클이 세계 전기의 약 80%를 생산한다.
- **자동차 엔진**: 오토(Otto) 사이클(가솔린)과 디젤(Diesel) 사이클이 수송 에너지의 대부분을 담당한다.
- **냉장고·에어컨**: 역방향 증기압축 사이클로 열을 저온에서 고온으로 퍼 올린다.
- **열펌프 난방**: 바깥 공기(저온원)에서 열을 추출해 실내(고온원)로 공급 — 전기 저항 가열보다 COP > 1 달성 가능.
- **우주선 열관리**: 복사가 유일한 방열 수단인 환경에서 카르노 한계가 설계 제약으로 직접 작용한다.

---

## 🔍 직관의 함정

**함정 1 — "연료를 100% 일로 바꿀 수 있다"**
열역학 제1법칙만 보면 에너지 보존이므로, 열을 전부 일로 전환하면 안 되나? 된다 — 단발성으로는. 기체를 한 번 등온 팽창시키면 열을 모두 일로 바꾼다. 그러나 기관은 *순환* 과정이어야 한다. 순환이 끝나면 계는 초기 상태로 돌아와야 하므로 어딘가에 열을 버려야 하며, 제2법칙이 그 최솟값을 강제한다.

**함정 2 — "더 좋은 재료·윤활제로 카르노 효율에 도달할 수 있다"**
카르노 한계는 마찰과 무관하다. 완전히 가역적이고 마찰이 없는 이상 기체 사이클도 카르노 효율이 한계다. 실제 기관은 *추가로* 비가역성 때문에 더 낮을 뿐이다.

**함정 3 — "냉동기 COP는 1을 넘을 수 없다"**
히터의 효율은 1이 한계지만, 냉동기의 성능계수(COP)는 이론적으로 무한히 클 수 있다 — $T_c \to T_h$ 극한에서. 단지 열펌프가 그 열을 "공짜로" 이동시키는 것이 아닐 뿐이다.

---

## ⚙️ 제1원리 유도

### 1단계 — 카르노 효율의 유도

열기관은 고온원($T_h$)에서 열 $Q_h$를 흡수하고, 일 $W$를 하고, 저온원($T_c$)에 열 $Q_c$를 버리는 순환 장치다.

**제1법칙(순환 과정, $\Delta U = 0$):**
$$W = Q_h - Q_c$$

**효율의 정의:**
$$\eta \equiv \frac{W}{Q_h} = 1 - \frac{Q_c}{Q_h}$$

**제2법칙 적용(클라우지우스 부등식):** 순환 과정에서

$$\oint \frac{\delta Q}{T} \le 0$$

고온원에서 $Q_h$를 받는 과정과 저온원에 $Q_c$를 버리는 과정으로 나누면(부호: 계 기준, 받는 것 양수):

$$\frac{Q_h}{T_h} - \frac{Q_c}{T_c} \le 0 \quad \Rightarrow \quad \frac{Q_c}{Q_h} \ge \frac{T_c}{T_h}$$

따라서

$$\eta = 1 - \frac{Q_c}{Q_h} \le 1 - \frac{T_c}{T_h}$$

$$\boxed{\eta \le \eta_{\rm Carnot} = 1 - \frac{T_c}{T_h}}$$

등호는 완전 가역(카르노) 사이클에서만 성립한다. $\square$

---

### 2단계 — 카르노 사이클의 네 과정

이상 기체($n$몰, 비열비 $\gamma$)로 카르노 사이클을 명시적으로 구성한다.

| 과정 | 경로 | 열 교환 |
|------|------|---------|
| $1 \to 2$ | 등온 팽창 ($T_h$) | $Q_h = nRT_h \ln(V_2/V_1) > 0$ |
| $2 \to 3$ | 단열 팽창 | $Q = 0$ |
| $3 \to 4$ | 등온 압축 ($T_c$) | $Q_c = nRT_c \ln(V_4/V_3) > 0$ (방출) |
| $4 \to 1$ | 단열 압축 | $Q = 0$ |

단열 과정에서 $TV^{\gamma-1} = \text{const}$이므로:

$$T_h V_2^{\gamma-1} = T_c V_3^{\gamma-1}, \quad T_h V_1^{\gamma-1} = T_c V_4^{\gamma-1}$$

두 식을 나누면 $V_2/V_1 = V_3/V_4$, 따라서

$$\frac{Q_c}{Q_h} = \frac{T_c \ln(V_3/V_4)}{T_h \ln(V_2/V_1)} = \frac{T_c}{T_h}$$

즉 카르노 사이클에서 등호가 성립하여 $\eta_{\rm Carnot} = 1 - T_c/T_h$를 다시 확인한다. $\square$

---

### 3단계 — 오토 사이클

가솔린 엔진은 두 단열 과정과 두 등적(isochoric) 과정으로 근사된다.

압축비 $r = V_{\rm max}/V_{\rm min}$에 대해:

- $1\to2$: 단열 압축, $T_2 = T_1 r^{\gamma-1}$
- $2\to3$: 등적 가열, $Q_h = nC_v(T_3 - T_2)$
- $3\to4$: 단열 팽창, $T_4 = T_3 / r^{\gamma-1}$
- $4\to1$: 등적 방열, $Q_c = nC_v(T_4 - T_1)$

$$\eta_{\rm Otto} = 1 - \frac{Q_c}{Q_h} = 1 - \frac{T_4 - T_1}{T_3 - T_2} = 1 - \frac{T_1(r^{\gamma-1}-1)}{T_2(r^{\gamma-1}-1) \cdot (T_3/T_2 - 1)/(T_3/T_2 - 1)}$$

단열 관계 $T_2/T_1 = T_3/T_4 = r^{\gamma-1}$을 이용하면 간단히:

$$\boxed{\eta_{\rm Otto} = 1 - \frac{1}{r^{\gamma-1}}}$$

$r = 8$, $\gamma = 1.4$ (공기)이면 $\eta_{\rm Otto} \approx 56\%$. 실제 가솔린 엔진은 마찰·열누설·불완전 연소로 25–35% 수준이다. $\square$

---

### 4단계 — 냉동기와 열펌프의 COP

냉동기는 열기관의 역방향이다. 일 $W$를 투입하여 저온원에서 $Q_c$를 흡수하고 고온원에 $Q_h = Q_c + W$를 버린다.

**냉동기 COP:**
$$\text{COP}_{\rm ref} = \frac{Q_c}{W} = \frac{Q_c}{Q_h - Q_c}$$

제2법칙: $Q_c/T_c \le Q_h/T_h$ (같은 클라우지우스 부등식 적용)이므로

$$\text{COP}_{\rm ref} \le \frac{T_c}{T_h - T_c}$$

$$\boxed{\text{COP}_{\rm ref} \le \text{COP}_{\rm Carnot,ref} = \frac{T_c}{T_h - T_c}}$$

**열펌프 COP:**
$$\text{COP}_{\rm hp} = \frac{Q_h}{W} = \text{COP}_{\rm ref} + 1 \le \frac{T_h}{T_h - T_c}$$

$T_h = 293\,\text{K}$, $T_c = 273\,\text{K}$ (0°C 외기)이면 $\text{COP}_{\rm Carnot,hp} = 14.65$. 실제 공기열원 열펌프는 3–5 수준이다. $\square$

---

### 5단계 — TS 선도로 본 사이클 면적

$TS$ 선도에서 면적은 직접 에너지를 나타낸다.

$$W_{\rm net} = \oint T\,dS$$

카르노 사이클은 $TS$ 선도에서 완전한 직사각형이다:
- 가로 방향: $\Delta S = Q_h/T_h$
- 세로 방향: $T_h - T_c$
- 면적 = $(T_h - T_c)(Q_h/T_h) = Q_h \cdot \eta_{\rm Carnot}$ ✓

오토 사이클의 $TS$ 선도는 직사각형이 아니라 굴곡진 사변형이 되며, 면적이 더 작아 카르노보다 덜 효율적임을 시각적으로 보여준다.

---

## 🧪 실험·관측 증거

### 실험 1 — 오토 사이클 효율 대 압축비 시뮬레이션

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import quad

# 오토 사이클 효율 대 압축비
gamma = 1.4  # 공기 비열비
r_values = np.linspace(2, 20, 200)

eta_otto = 1 - 1 / r_values**(gamma - 1)

# 카르노 비교: T1=300K, T3=2500K (연소 온도)
T1, T3 = 300, 2500
T2 = T1 * r_values**(gamma - 1)
T4 = T3 / r_values**(gamma - 1)
# 카르노 효율 (고온원=T3, 저온원=T1 기준)
eta_carnot = 1 - T1 / T3

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# 왼쪽: 효율 vs 압축비
axes[0].plot(r_values, eta_otto * 100, 'b-', linewidth=2, label='오토 이론')
axes[0].axhline(eta_carnot * 100, color='r', linestyle='--', linewidth=2,
                label=f'카르노 한계 ({eta_carnot*100:.1f}%)')
axes[0].scatter([8, 10, 12], 
                [(1 - 1/r**(gamma-1))*100 for r in [8, 10, 12]],
                color='green', s=100, zorder=5, label='실제 압축비 범위')
axes[0].set_xlabel('압축비 r')
axes[0].set_ylabel('이론 효율 (%)')
axes[0].set_title('오토 사이클 효율 대 압축비')
axes[0].legend()
axes[0].grid(True, alpha=0.3)
axes[0].set_xlim(2, 20)
axes[0].set_ylim(0, 100)

# 오른쪽: PV 선도 (이상 오토 사이클)
r = 8
V1, T1_cyc = 1.0, 300  # 정규화

# 상태점 계산
T2_cyc = T1_cyc * r**(gamma - 1)
P1 = 1.0  # 정규화
V2_cyc = V1 / r
P2 = P1 * r**gamma

# 등적 가열: T3/T2 = 2.5 (연료-공기비로 결정)
T3_cyc = T2_cyc * 2.5
P3 = P2 * (T3_cyc / T2_cyc)

T4_cyc = T3_cyc / r**(gamma - 1)
V4_cyc = V1
P4 = P3 * (V2_cyc / V1)**gamma

# PV 선도 그리기
V_12 = np.linspace(V1, V2_cyc, 100)
P_12 = P1 * (V1 / V_12)**gamma  # 단열 압축

V_34 = np.linspace(V2_cyc, V1, 100)
P_34 = P3 * (V2_cyc / V_34)**gamma  # 단열 팽창

axes[1].plot(V_12, P_12, 'b-', linewidth=2, label='단열 압축')
axes[1].plot([V2_cyc, V2_cyc], [P2, P3], 'r-', linewidth=2, label='등적 가열 ($Q_h$)')
axes[1].plot(V_34, P_34, 'g-', linewidth=2, label='단열 팽창')
axes[1].plot([V1, V1], [P4, P1], 'm-', linewidth=2, label='등적 방열 ($Q_c$)')

# 상태점 표시
for label, V, P in [('1', V1, P1), ('2', V2_cyc, P2),
                     ('3', V2_cyc, P3), ('4', V1, P4)]:
    axes[1].scatter([V], [P], s=80, zorder=5)
    axes[1].annotate(label, (V, P), textcoords="offset points", xytext=(5, 5))

axes[1].set_xlabel('부피 V (정규화)')
axes[1].set_ylabel('압력 P (정규화)')
axes[1].set_title(f'오토 사이클 PV 선도 (r={r})')
axes[1].legend(fontsize=8)
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('otto_cycle_analysis.png', dpi=150, bbox_inches='tight')
plt.show()

# 수치 출력
eta_r8 = 1 - 1/8**(gamma-1)
print(f"r=8 오토 이론 효율: {eta_r8*100:.1f}%")
print(f"카르노 한계 (T1=300K, T3=2500K): {eta_carnot*100:.1f}%")
print(f"카르노 대비 비율: {eta_r8/eta_carnot*100:.1f}%")
```

**해석:** 압축비 $r=8$ (일반 가솔린 엔진)에서 오토 이론 효율은 약 56.5%이다. 그러나 카르노 한계(88%)에는 한참 못 미친다. 실제 엔진(25–35%)과의 차이는 유한-속도 팽창에 따른 비가역성, 냉각수 열손실, 마찰이 원인이다.

---

### 실험 2 — 랭킨 사이클과 TS 선도

```python
import numpy as np
import matplotlib.pyplot as plt

# 간단한 랭킨 사이클 TS 선도 (물/증기 근사)
# 실제 물성치 대신 정성적 그림을 그린다

fig, ax = plt.subplots(figsize=(8, 6))

# 물의 포화 곡선 (정성적)
# 엔트로피 [kJ/(kg·K)]: 포화 액체 s_f, 포화 증기 s_g
T_sat = np.array([40, 60, 80, 100, 120, 150, 180, 212, 250, 300, 374])  # °C
s_f   = np.array([0.572, 0.831, 1.075, 1.307, 1.527, 1.842, 2.139, 2.447, 2.794, 3.255, 4.410])
s_g   = np.array([8.257, 8.170, 8.015, 7.355, 7.129, 6.839, 6.586, 6.387, 6.073, 5.706, 4.410])

ax.plot(s_f, T_sat, 'b-', linewidth=2, label='포화 액체선')
ax.plot(s_g, T_sat, 'r-', linewidth=2, label='포화 증기선')
ax.fill_betweenx(T_sat, s_f, s_g, alpha=0.1, color='blue', label='습증기 영역')

# 랭킨 사이클 상태점 (대략적)
# 1: 복수기 출구 (펌프 입구) - 포화 액체, 40°C
# 2: 보일러 입구 (펌프 출구) - 압축 액체, ~40°C (등엔트로피 펌프)
# 3: 보일러 출구 (터빈 입구) - 과열 증기, 300°C
# 4: 터빈 출구 (복수기 입구) - 습증기, 40°C

s1 = 0.572; T1 = 40
s2 = 0.578; T2 = 41   # 펌프: 거의 등엔트로피, 온도 약간 상승
s3 = 6.5;   T3 = 280  # 과열 증기
s4 = 6.5;   T4 = 40   # 등엔트로피 팽창

# 보일러 경로: 2→3 (등압)
s_boiler = np.concatenate([
    np.linspace(s2, s_f[np.argmin(np.abs(T_sat - 200))], 50),  # 가열
    np.linspace(s_f[np.argmin(np.abs(T_sat - 200))],
                s_g[np.argmin(np.abs(T_sat - 200))], 20),        # 증발
    np.linspace(s_g[np.argmin(np.abs(T_sat - 200))], s3, 30)    # 과열
])
T_boiler = np.concatenate([
    np.linspace(T2, 200, 50),
    np.ones(20) * 200,
    np.linspace(200, T3, 30)
])

ax.plot(s_boiler, T_boiler, 'orange', linewidth=2.5, label='보일러 가열 (2→3)')
ax.plot([s3, s4], [T3, T4], 'g-', linewidth=2.5, label='터빈 팽창 (3→4, 등엔트로피)')
ax.plot([s4, s1], [T4, T1], 'purple', linewidth=2.5, label='복수기 방열 (4→1)')
ax.plot([s1, s2], [T1, T2], 'cyan', linewidth=2.5, label='펌프 압축 (1→2)')

for label, s, T in [('1', s1, T1), ('2', s2, T2), ('3', s3, T3), ('4', s4, T4)]:
    ax.scatter([s], [T], s=100, zorder=5, color='black')
    ax.annotate(label, (s, T), textcoords="offset points", xytext=(8, 5), fontsize=12)

ax.set_xlabel('엔트로피 s [kJ/(kg·K)]')
ax.set_ylabel('온도 T [°C]')
ax.set_title('랭킨 사이클 TS 선도')
ax.legend(fontsize=8, loc='upper left')
ax.grid(True, alpha=0.3)
ax.set_xlim(0, 9)
ax.set_ylim(0, 400)

plt.tight_layout()
plt.savefig('rankine_ts_diagram.png', dpi=150, bbox_inches='tight')
plt.show()

# 간단한 효율 추정
T_h_K = T3 + 273  # 553 K
T_c_K = T1 + 273  # 313 K
eta_carnot_rankine = 1 - T_c_K / T_h_K
print(f"랭킨 사이클 카르노 상한 (T_h={T_h_K}K, T_c={T_c_K}K): {eta_carnot_rankine*100:.1f}%")
print(f"실제 현대 석탄발전소 효율: 약 40–45%")
print(f"USC (초초임계) 발전소: 약 45–50%")
```

**해석:** $TS$ 선도에서 랭킨 사이클이 포화 곡선 안쪽의 불규칙한 모양을 갖는 이유는 등압 가열이 등온이 아니기 때문이다. 현대 초초임계(USC) 발전소가 700°C 이상의 증기 온도를 추구하는 것은 카르노 한계를 높이기 위한 직접적 대응이다.

---

## 🔬 경계

- **이상 기체 근사의 한계:** 오토·디젤 사이클 분석은 비열이 온도와 무관하다고 가정한다. 실제로 $C_v$는 온도와 함께 증가하므로 이론 효율을 약간 과대평가한다.
- **카르노 사이클은 준정적 과정을 요구한다:** 팽창과 압축이 무한히 천천히 진행되어야 하므로 단위 시간당 출력이 0이다. 최대 *효율*은 최대 *출력*과 공존하지 않는다.
- **유한 시간 열역학(Curzon-Ahlborn):** 최대 출력을 내는 내가역 카르노 기관의 효율은 $\eta_{CA} = 1 - \sqrt{T_c/T_h}$이며, 실제 발전소 효율과 잘 맞는다. 이는 효율과 출력의 트레이드오프를 보여주는 최초의 비평형 결과 중 하나다.
- **$T_c \to 0$ 극한:** 제3법칙에 의해 $T_c = 0$에 도달할 수 없으므로, $\eta_{\rm Carnot} = 1$은 공학적으로 달성 불가능하다.

---

## 🧬 횡단 원리

- **정보와 엔진:** 맥스웰 도깨비(Maxwell's Demon) 사고 실험은 정보 소거(Landauer 원리, $kT\ln 2$/비트)가 열역학적 비용을 치른다는 것을 보여준다 — 정보이론과 열역학의 연결 (→ `04-limits-of-thermo.md`).
- **화학 퍼텐셜과 연료전지:** 연료전지는 $\Delta G$를 직접 전기 일로 변환하므로 열기관 카르노 한계를 우회한다. 이 때 한계는 $\eta \le -\Delta G / \Delta H$로 표현된다.
- **생물 분자 모터:** ATP 합성효소는 화학 삼투 구동력($\Delta \mu_H$)을 회전 일로 변환하는 나노 스케일 열기관이다. 효율이 ~90%에 달하는 것으로 보고되지만, 측정 및 해석에 논란이 있다.

---

## 🪜 창발

거시적 열기관 효율의 한계는 분자 수준의 미시 물리에서 어떻게 *창발*하는가?

통계역학에서 엔트로피 $S = k_B \ln \Omega$는 미시상태 수의 로그다. 열이 고온원에서 저온원으로 흐르면 총 미시상태 수가 증가한다. 열기관이 100% 효율을 달성하려면 저온원의 엔트로피 증가 없이 고온원의 엔트로피만 줄여야 하는데, 이는 미시상태 수를 전체적으로 감소시키는 것을 의미하여 볼츠만 엔트로피와 모순된다.

따라서 카르노 한계는 "엔트로피는 시간의 화살"이라는 거시 원리가 미시 통계에서 솟아오른 결과다.

---

## 📐 예측·반증

**카르노 부등식의 반증 조건:** 어떤 기관이 같은 온도 경계 조건에서 $\eta_{\rm Carnot}$을 초과한다면 — 즉 $Q_c/T_c > Q_h/T_h$ 인 순환이 존재한다면 — 열역학 제2법칙(클라우지우스 부등식)이 깨진다. 이는 자발적으로 뜨거운 물체에서 차가운 물체로 열이 흐르는 역방향 과정이 없다는 압도적 실험 증거와 충돌한다.

**적용역:**
- 열기관 카르노 공식은 거시계($N \gg 1$), 준정적 과정, 두 개의 열원(열원이 온도 유지 가능한 등온원)에서 유효하다.
- $N$이 작거나 과정이 빠를 경우, 요동(fluctuation)이 순간적으로 카르노를 "초과"하는 것처럼 보일 수 있다 — 그러나 통계 평균은 항상 부등식을 만족한다.

---

## 🤔 다음 질문

- 유한-시간 제약(최대 출력 조건)하에서 최적 사이클은 무엇인가? (Curzon-Ahlborn 효율)
- 나노 스케일 기관에서 요동이 클 때 "효율"을 어떻게 정의해야 하는가?
- 연료전지처럼 $\Delta G$를 직접 사용하는 장치에서 카르노 한계는 어떻게 수정되는가?

---

🧩 **Principle** — 열기관 효율의 상한 $\eta_{\rm Carnot} = 1 - T_c/T_h$는 제2법칙(클라우지우스 부등식)에서 직접 유도된다. 공학적 개선이 아니라 열역학의 구조 자체가 설정한 한계다.

🔬 **Boundary** — 카르노 분석은 준정적·거시적 극한에서 유효하다. 유한 속도, 소규모 시스템, 비선형 비평형 영역에서는 확장이 필요하다.

🪜 **Emergence** — 효율 한계는 미시 레벨에서 통계적 엔트로피 증가(볼츠만 $S = k_B \ln \Omega$)로부터 거시 법칙으로 창발한다.

---

## 🤔 연습문제

### 문제 1 (기초)
이상 기체($\gamma = 5/3$, 단원자)로 작동하는 카르노 기관이 $T_h = 600\,\text{K}$, $T_c = 300\,\text{K}$에서 작동한다. 한 사이클에서 고온원으로부터 $Q_h = 1000\,\text{J}$를 흡수할 때, 저온원에 버리는 열 $Q_c$와 수행하는 일 $W$를 구하라.

<details><summary>해설</summary>

카르노 효율:

$$\eta_{\rm Carnot} = 1 - \frac{T_c}{T_h} = 1 - \frac{300}{600} = 0.5$$

수행한 일:

$$W = \eta \cdot Q_h = 0.5 \times 1000 = 500\,\text{J}$$

저온원에 버린 열:

$$Q_c = Q_h - W = 1000 - 500 = 500\,\text{J}$$

검증: $Q_c/T_c = 500/300 \approx 1.667\,\text{J/K}$, $Q_h/T_h = 1000/600 \approx 1.667\,\text{J/K}$ — 등호 성립(가역 사이클). $\square$

</details>

---

### 문제 2 (심화)
압축비 $r = 10$인 오토 사이클이 있다. 다음을 구하라.

(a) 이상 기체($\gamma = 1.4$)로 계산한 이론 효율 $\eta_{\rm Otto}$.

(b) 카르노 사이클이 오토 사이클과 동일한 최고·최저 온도($T_{\rm max} = 2500\,\text{K}$, $T_{\rm min} = 300\,\text{K}$)에서 작동할 때의 효율 $\eta_{\rm Carnot}$.

(c) 오토가 카르노에 못 미치는 이유를 $TS$ 선도를 이용해 물리적으로 설명하라.

<details><summary>해설</summary>

**(a)** 오토 효율:

$$\eta_{\rm Otto} = 1 - \frac{1}{r^{\gamma-1}} = 1 - \frac{1}{10^{0.4}} = 1 - \frac{1}{2.512} \approx 0.602 = 60.2\%$$

**(b)** 카르노 효율:

$$\eta_{\rm Carnot} = 1 - \frac{T_{\rm min}}{T_{\rm max}} = 1 - \frac{300}{2500} = 0.88 = 88\%$$

**(c)** $TS$ 선도에서 카르노 사이클은 $T = T_h$와 $T = T_c$ 두 등온선 사이의 완전한 직사각형이다. 오토 사이클의 등적 가열(2→3)은 $T_{\rm min}$에서 $T_{\rm max}$까지 온도가 상승하는 비등온 과정으로, 그 중 $T_{\rm min}$에 가까운 저온에서 열을 흡수하는 부분은 카르노 직사각형의 바깥쪽(면적이 더 작은 영역)에 있다. 마찬가지로 등적 방열(4→1)도 고온에서 시작하여 저온으로 내려온다.

결과적으로 오토 사이클의 $TS$ 면적(= 순일)은 같은 온도 범위의 카르노 직사각형보다 작고, 동일한 $Q_h$에 대해 더 적은 일을 생산한다. $\square$

</details>

---

### 문제 3 (논문 비평)
F. L. Curzon과 B. Ahlborn(1975)은 내가역(endoreversible) 카르노 기관의 최대 출력 효율이

$$\eta_{CA} = 1 - \sqrt{\frac{T_c}{T_h}}$$

임을 보였다. 이 모델의 핵심 가정을 서술하고, $T_h = 565\,\text{K}$, $T_c = 325\,\text{K}$인 웨스트 서리(West Thurrock) 발전소의 실제 효율 36%와 비교하라. 이 모델이 카르노 분석보다 실제 발전소를 더 잘 기술하는 이유는 무엇인가?

<details><summary>해설</summary>

**핵심 가정:** 내가역 모델은 기관 내부(작동유체)의 사이클은 완전 가역이지만, 열원→작동유체 및 작동유체→열침으로의 열 전달은 유한 온도차에 의한 비가역성을 포함한다고 가정한다. 즉 열전달이 열저항을 통해 이루어지며, 이 때 엔트로피가 생성된다.

**수치 계산:**

$$\eta_{CA} = 1 - \sqrt{\frac{325}{565}} = 1 - \sqrt{0.575} = 1 - 0.758 \approx 24.2\%$$

잠깐 — 이 값은 실제 36%보다 낮다. Curzon-Ahlborn 논문에서 이 발전소에 대해 $\eta_{CA} \approx 40\%$를 인용한 것은 $T_h = 838\,\text{K}$, $T_c = 298\,\text{K}$ (연소 가스 온도와 환경 온도)를 사용한 경우다.

이 불일치가 논문 비평의 핵심이다: 

1. $T_h$와 $T_c$의 선택이 결과를 크게 좌우한다 — "작동 온도"를 어느 경계에서 정의하느냐가 모호하다.
2. Curzon-Ahlborn 모델은 최대 출력 조건만 다루며, 실제 발전소는 경제성을 위해 최대 출력과 다른 조건에서 운전된다.

그럼에도 이 모델이 카르노보다 현실에 가까운 이유: 카르노 효율($\eta_{\rm Carnot} = 1 - 298/838 \approx 64\%$)은 실제 36%와 훨씬 동떨어져 있는 반면, Curzon-Ahlborn은 열전달 비가역성이라는 가장 지배적인 손실 메커니즘을 모델에 포함하기 때문이다. $\square$

</details>

---

<div align="center">

[◀ 이전: 제3법칙](../ch5-phases-transitions/05-third-law.md) · [📚 README](../README.md) · [다음: 비평형 열역학 맛보기 ▶](./02-nonequilibrium.md)

</div>
