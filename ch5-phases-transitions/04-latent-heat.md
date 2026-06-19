# 🔥 잠열과 1차 전이: 상변화에 숨겨진 에너지

*"온도는 멈춰도 에너지는 흐른다 — 그 침묵 속에 상전이의 본질이 있다."*

---

## 🎯 핵심 질문

물을 가열하면 온도는 꾸준히 오른다. 그런데 100 °C에서 갑자기 온도 상승이 멈추고, 그 상태에서 에너지를 계속 공급해도 수증기가 될 때까지 온도는 변하지 않는다. 이 에너지는 어디로 사라지는가?

> **핵심 질문: 상전이가 일어나는 동안 공급된 열이 온도를 올리지 않는 이유는 무엇이며, 그 에너지는 열역학적으로 어떻게 정당화되는가?**

답은 깁스 자유에너지(Gibbs free energy)의 1계 미분 불연속에 있다. 1차 상전이(first-order phase transition)에서 엔트로피 $S = -(\partial G/\partial T)_P$와 부피 $V = (\partial G/\partial P)_T$는 전이점에서 불연속적으로 도약한다. 이 엔트로피 도약 $\Delta S$에 전이 온도 $T$를 곱한 것이 바로 잠열(latent heat) $L = T\Delta S$이다. 에너지는 사라지지 않았다 — 분자 간 결합을 끊고 부피 팽창에 사용된다. 이 장에서는 이 관계를 제1원리에서 유도하고, 잠열이 클라우지우스-클라페이롱 방정식과 어떻게 연결되는지, 그리고 키르히호프 법칙으로 온도에 따른 잠열 변화를 어떻게 추적하는지 보인다.

---

## 🌍 어디서 나타나나

잠열 현상은 자연과 공학 전반에 걸쳐 등장한다.

**기상과 기후:** 수증기의 증발·응결 잠열은 대기 에너지 수지의 핵심이다. 열대 해양에서 물 1 g이 증발하면 약 2260 J이 대기로 공급된다. 태풍의 에너지원은 기본적으로 해수면에서의 증발 잠열이다. 지구 복사 에너지 수지를 계산할 때 이 항을 누락하면 기후 모델이 수십 W/m² 단위로 틀린다.

**냉동·공조 공학:** 냉장고와 에어컨은 냉매의 증발 잠열을 이용해 열을 이동시킨다. 냉매 R-134a의 증발 잠열은 약 204 J/g이다. 압축기가 냉매를 압축하면 응결이 일어나 열을 방출하고, 팽창 밸브를 지나면 증발이 일어나 열을 흡수한다 — 이 사이클이 냉각 효과를 만든다.

**재료 공학과 야금:** 금속의 응고 잠열은 주조 공정의 냉각 속도를 결정한다. 알루미늄의 융해 잠열은 약 396 J/g으로, 이를 무시하면 주형 설계에서 심각한 수축 결함이 생긴다.

**생물학:** 체온 조절에서 땀의 증발은 피부 표면에서 약 2430 J/g (37 °C에서)의 잠열을 빼앗아 체온을 낮춘다. 마라톤 선수가 시간당 1 L의 땀을 흘리면 약 675 W의 열을 방출하는 셈이다.

**극저온 물리학:** 액체 헬륨-4의 λ 전이(2.17 K)는 2차 전이로 잠열이 없지만, 고압에서의 He-3 고체-액체 전이는 특이한 음(陰)의 잠열을 보인다 — 클라우지우스-클라페이롱 방정식의 음의 기울기 $dP/dT < 0$이 이를 설명한다.

---

## 🔍 직관의 함정

**함정 1 — "잠열은 에너지가 저장되는 것이다"**

"잠열"이라는 이름 자체가 오해를 부른다. 마치 에너지가 어딘가에 숨겨지거나 저장되는 것처럼 들린다. 실제로는 공급된 열이 내부 에너지 변화($\Delta U$)와 $P\Delta V$ 일로 전환된다. 물의 증발에서 내부 에너지 증가는 분자 간 수소결합을 끊는 데 사용되고, $P\Delta V$ 항은 대기를 밀어내는 데 쓰인다. 에너지는 숨은 것이 아니라 명시적으로 분배된다.

**함정 2 — "상변화 중에는 온도가 변하지 않으므로 엔트로피도 변하지 않는다"**

$dS = \delta Q / T$에서 $T$가 일정하다고 해서 $\Delta S = 0$이 되는 것이 아니다. 이 식을 적분하면 $\Delta S = Q/T$이고, 상변화 중에는 $Q = L$이므로 $\Delta S = L/T > 0$이다. 온도가 일정한 것은 두 상이 공존하기 위한 조건이지, 엔트로피가 변하지 않는 이유가 아니다. 오히려 엔트로피는 $T$가 일정한 상태에서 가장 크게 불연속적으로 도약한다.

**함정 3 — "얼음이 녹는 것은 단지 고체에서 액체로의 구조 변화다"**

이것은 현상 기술에 불과하다. 열역학적으로 더 정확한 설명은 다음과 같다: 두 상의 깁스 자유에너지가 같아지는 조건($G_\text{solid} = G_\text{liquid}$)에서, 더 낮은 온도에서 안정했던 고체의 엔트로피가 액체의 엔트로피보다 낮다. 전이는 이 엔트로피 차이를 채우기 위해 열이 공급될 때 일어난다. 구조 변화는 결과이지, 원인이 아니다.

---

## ⚙️ 제1원리 유도

### 1. 에렌페스트 분류: 1차 전이의 정의

에렌페스트(Ehrenfest) 분류는 상전이를 깁스 퍼텐셜의 미분 불연속 차수로 구분한다.

깁스 자유에너지 $G(T, P, N)$를 기준으로, 1몰 기준 몰 깁스 에너지(화학 퍼텐셜) $\mu = G/N$을 정의한다. 두 상 $\alpha$, $\beta$가 공존하는 전이점에서 반드시 성립하는 조건은:

$$\mu_\alpha(T, P) = \mu_\beta(T, P)$$

**1차 전이(first-order transition):** 깁스 에너지 자체는 연속이지만, 그 1계 편미분이 불연속이다:

$$S = -\left(\frac{\partial G}{\partial T}\right)_P, \quad V = \left(\frac{\partial G}{\partial P}\right)_T$$

전이점을 지날 때 $S$와 $V$가 유한한 도약을 보인다:

$$\Delta S = S_\beta - S_\alpha \neq 0, \quad \Delta V = V_\beta - V_\alpha \neq 0$$

**2차 전이(second-order transition):** $S$와 $V$는 연속이나, 열용량 $C_P = -T(\partial^2 G/\partial T^2)_P$와 압축률 같은 2계 미분이 불연속 또는 발산한다.

이 분류가 중요한 이유는 전이의 물리적 성질을 직접 결정하기 때문이다. 1차 전이에서는 잠열이 존재하고, 두 상이 공존하며, 잠재적 불안정 영역(과냉각·과열)이 나타날 수 있다. 2차 전이에서는 잠열이 없고 임계점 근방에서 보편적 지수 법칙이 지배한다. $\square$

---

### 2. 잠열 $L = T\Delta S$의 유도

전이가 일정 온도 $T$, 일정 압력 $P$에서 가역적으로 일어난다고 하자. 이것은 정의에 가깝다: 상변화는 두 상이 열역학적 평형을 이루는 조건에서 진행되므로 가역 과정이다.

열역학 제2법칙에서 가역 과정의 엔트로피 변화는:

$$dS = \frac{\delta Q_\text{rev}}{T}$$

전이 전체에 대해 적분하면:

$$\Delta S = S_\beta - S_\alpha = \frac{Q_\text{rev}}{T}$$

일정 압력에서의 가역 열은 엔탈피 변화와 같다:

$$Q_\text{rev} = \Delta H = H_\beta - H_\alpha \equiv L$$

따라서:

$$\boxed{L = T\,\Delta S}$$

여기서 $L$은 단위 질량(또는 몰)당 잠열, $\Delta S$는 전이에 따른 엔트로피 변화다. 부호 규약: $L > 0$이면 흡열(흡수 잠열, endothermic), $L < 0$이면 발열(방출 잠열, exothermic)이다. 용융(melting)과 기화(vaporization)는 $L > 0$, 응고(solidification)와 응결(condensation)은 $L < 0$이다.

이 관계는 단순하지만 심오하다: 잠열은 엔트로피 도약에 온도를 곱한 것이다. 엔트로피 증가(무질서도 증가)를 위해 필요한 에너지의 양이 잠열이다. $\square$

---

### 3. 에너지 수지: $L = \Delta U + P\Delta V$

잠열이 어디에 쓰이는지 명시적으로 분해하자. 열역학 제1법칙:

$$\delta Q = dU + P\,dV$$

일정 $T$, $P$에서 기화 과정을 예로 들면 ($\ell \to g$):

$$L = \Delta U + P\Delta V$$

각 항의 의미:
- $\Delta U = U_g - U_\ell$: 분자 간 인력(수소결합, 반데르발스 상호작용)을 끊는 데 필요한 내부 에너지 증가
- $P\Delta V$: 기체가 팽창하면서 대기에 하는 일

이상 기체 근사에서 기체 부피는 $V_g \approx RT/P$ (1몰 기준), 액체 부피는 $V_\ell \ll V_g$이므로:

$$P\Delta V \approx PV_g = RT$$

따라서:

$$\boxed{L \approx \Delta U + RT}$$

물의 증발(100 °C = 373 K)을 예로 들면:
- $L = 40.7\ \text{kJ/mol}$
- $RT = 8.314 \times 373 \approx 3.1\ \text{kJ/mol}$
- $\Delta U \approx 37.6\ \text{kJ/mol}$

즉, 잠열의 약 92 %는 분자 간 결합을 끊는 데, 약 8 %는 대기를 밀어내는 데 사용된다. $\square$

---

### 4. 클라우지우스-클라페이롱 방정식

상전이 곡선 $P(T)$의 기울기를 유도한다. 두 상이 공존하는 조건 $\mu_\alpha = \mu_\beta$가 전이 곡선 위의 인접한 두 점 $(T, P)$와 $(T+dT, P+dP)$에서 모두 성립해야 한다:

$$d\mu_\alpha = d\mu_\beta$$

깁스-뒤엠(Gibbs-Duhem) 관계 $d\mu = -s\,dT + v\,dP$ (소문자는 몰당 물리량)를 대입하면:

$$-s_\alpha\,dT + v_\alpha\,dP = -s_\beta\,dT + v_\beta\,dP$$

정리하면:

$$(s_\beta - s_\alpha)\,dT = (v_\beta - v_\alpha)\,dP$$

$$\frac{dP}{dT} = \frac{\Delta s}{\Delta v} = \frac{\Delta S}{\Delta V}$$

$L = T\Delta S$이므로 $\Delta S = L/T$, 따라서:

$$\boxed{\frac{dP}{dT} = \frac{L}{T\,\Delta v}}$$

이것이 클라우지우스-클라페이롱(Clausius-Clapeyron) 방정식이다. 이 방정식은 잠열과 상변화 곡선의 기울기를 직접 연결한다.

**증기압 근사:** 액체-기체 전이에서 $\Delta v \approx v_g = RT/P$라 하면:

$$\frac{dP}{dT} = \frac{LP}{RT^2}$$

변수 분리:

$$\frac{dP}{P} = \frac{L}{R}\frac{dT}{T^2}$$

$L$을 온도와 무관한 상수로 근사하면 적분:

$$\ln P = -\frac{L}{RT} + \text{const}$$

$$\boxed{P(T) = P_0 \exp\left(-\frac{L}{RT}\right)}$$

이것이 증기압의 온도 의존성이다. $\ln P$ 대 $1/T$ 그래프의 기울기가 $-L/R$을 준다 — 잠열을 실험적으로 측정하는 직접적인 방법이다.

**물리적 의미 점검:** 물의 경우 $dP/dT \approx 3600\ \text{Pa/K}$ (100 °C에서). 즉, 압력이 1 기압 낮아지면 끓는점이 약 $0.28\ \text{K}$ 낮아진다. 에베레스트 정상(약 0.33 기압)에서 물은 약 70 °C에서 끓는 것을 이 방정식으로 예측할 수 있다. $\square$

---

### 5. 키르히호프 법칙: 잠열의 온도 의존성

잠열 $L(T)$는 온도에 따라 변한다. 이를 엔탈피 관계로부터 유도한다.

$L = H_\beta - H_\alpha$이므로, 온도에 대한 미분:

$$\frac{dL}{dT} = \left(\frac{\partial H_\beta}{\partial T}\right)_P - \left(\frac{\partial H_\alpha}{\partial T}\right)_P = C_{P,\beta} - C_{P,\alpha}$$

$$\boxed{\frac{dL}{dT} = \Delta C_P}$$

이것이 키르히호프(Kirchhoff) 법칙이다. $\Delta C_P = C_{P,\text{product}} - C_{P,\text{reactant}}$는 두 상의 열용량 차이다.

**적용:** 물의 증발 잠열을 100 °C에서 25 °C로 외삽한다.

100 °C에서 $L_{100} = 2257\ \text{J/g}$, $C_{P,\text{steam}} = 2.01\ \text{J/(g·K)}$, $C_{P,\text{water}} = 4.18\ \text{J/(g·K)}$이므로:

$$\Delta C_P = C_{P,\text{steam}} - C_{P,\text{water}} = 2.01 - 4.18 = -2.17\ \text{J/(g·K)}$$

$$L_{25} \approx L_{100} + \Delta C_P \times (25 - 100) = 2257 + (-2.17)\times(-75) \approx 2420\ \text{J/g}$$

실험값: $L_{25} = 2442\ \text{J/g}$. 이 단순 근사가 놀랍도록 정확함을 알 수 있다.

$\Delta C_P < 0$이므로 온도가 낮아질수록 잠열이 커진다 — 낮은 온도에서 물 분자들이 더 강한 수소결합을 형성하기 때문에 이를 끊는 데 더 많은 에너지가 필요하다는 미시적 해석과 일치한다. $\square$

---

## 🧪 실험·관측 증거

### 실험 1 — 물의 잠열과 가열 곡선

```python
import numpy as np
import matplotlib.pyplot as plt

# -------------------------------------------------------
# 물의 가열 곡선 시뮬레이션
# 초기 상태: -20 °C 얼음, 일정 열 공급 속도 q [J/(g·s)]
# -------------------------------------------------------

# 열물리 상수 (단위: J/g, J/(g·K))
L_fusion   = 334.0   # 융해 잠열 (0 °C)
L_vap      = 2257.0  # 기화 잠열 (100 °C)
Cp_ice     = 2.09    # 얼음 열용량
Cp_water   = 4.18    # 물 열용량
Cp_steam   = 2.01    # 수증기 열용량

T_melt   = 0.0       # 융해점 [°C]
T_boil   = 100.0     # 비등점 [°C] (1 atm)
T_start  = -20.0     # 초기 온도 [°C]
T_end    = 120.0     # 최종 온도 [°C]

q = 1.0              # 열 공급 속도 [J/(g·s)]

# 각 구간에서 필요한 에너지 계산
def build_heating_curve():
    segments = [
        # (시작 온도, 끝 온도, 열용량 또는 None, 잠열 또는 None, 구간 이름)
        (T_start, T_melt,  Cp_ice,    None,      "얼음 가열"),
        (T_melt,  T_melt,  None,      L_fusion,  "얼음 융해 (0 °C)"),
        (T_melt,  T_boil,  Cp_water,  None,      "물 가열"),
        (T_boil,  T_boil,  None,      L_vap,     "물 기화 (100 °C)"),
        (T_boil,  T_end,   Cp_steam,  None,      "수증기 가열"),
    ]

    times = [0.0]
    temps = [T_start]

    t_current = 0.0
    T_current = T_start

    for T_from, T_to, Cp, L, name in segments:
        if L is not None:
            # 등온 구간: 잠열 소비
            dt = L / q
            # 매우 촘촘한 시간 배열로 수평선 표현
            n_pts = 200
            t_seg = np.linspace(t_current, t_current + dt, n_pts)
            T_seg = np.full(n_pts, T_current)
            times.extend(t_seg.tolist())
            temps.extend(T_seg.tolist())
            t_current += dt
        else:
            # 온도 상승 구간
            dQ = Cp * (T_to - T_from)
            dt = dQ / q
            n_pts = 200
            t_seg = np.linspace(t_current, t_current + dt, n_pts)
            T_seg = np.linspace(T_from, T_to, n_pts)
            times.extend(t_seg.tolist())
            temps.extend(T_seg.tolist())
            t_current += dt
            T_current = T_to

    return np.array(times), np.array(temps)

times, temps = build_heating_curve()

# 주요 전이점 시간 마킹
t_melt_start = Cp_ice * (T_melt - T_start) / q
t_melt_end   = t_melt_start + L_fusion / q
t_boil_start = t_melt_end + Cp_water * (T_boil - T_melt) / q
t_boil_end   = t_boil_start + L_vap / q

fig, ax = plt.subplots(figsize=(10, 6))

ax.plot(times, temps, color='royalblue', linewidth=2.0, label='온도 곡선')

# 잠열 구간 강조
ax.axvspan(t_melt_start, t_melt_end,
           alpha=0.15, color='skyblue', label=f'융해 잠열 L = {L_fusion} J/g')
ax.axvspan(t_boil_start, t_boil_end,
           alpha=0.15, color='tomato',  label=f'기화 잠열 L = {L_vap} J/g')

# 온도 기준선
ax.axhline(y=0,   color='skyblue', linestyle='--', linewidth=0.8, alpha=0.7)
ax.axhline(y=100, color='tomato',  linestyle='--', linewidth=0.8, alpha=0.7)

# 구간 에너지 주석
ax.annotate(f'$L_{{fus}}={L_fusion}$ J/g\n$\\Delta S={L_fusion/273.15:.2f}$ J/(g·K)',
            xy=((t_melt_start + t_melt_end)/2, 5),
            ha='center', fontsize=10, color='steelblue')
ax.annotate(f'$L_{{vap}}={L_vap}$ J/g\n$\\Delta S={L_vap/373.15:.2f}$ J/(g·K)',
            xy=((t_boil_start + t_boil_end)/2, 107),
            ha='center', fontsize=10, color='firebrick')

ax.set_xlabel('공급 열량 [J/g] (= 시간 × q)', fontsize=12)
ax.set_ylabel('온도 [°C]', fontsize=12)
ax.set_title('물의 가열 곡선: 잠열에 의한 온도 정체 ($q = 1$ J/(g·s))', fontsize=13)
ax.legend(loc='upper left', fontsize=10)
ax.set_xlim(times[0], times[-1])
ax.set_ylim(-30, 130)

# X축을 누적 열량으로 변환하여 표시
x_ticks = np.arange(0, times[-1]+100, 500)
ax.set_xticks(x_ticks)

plt.tight_layout()
plt.savefig('water_heating_curve.png', dpi=150, bbox_inches='tight')
plt.show()

# 수치 요약 출력
total_Q = Cp_ice*(0-(-20)) + L_fusion + Cp_water*(100-0) + L_vap + Cp_steam*(120-100)
print("=== 에너지 수지 (-20 → 120 °C, 1 g 기준) ===")
print(f"얼음 가열   (-20→0 °C):  {Cp_ice*20:.1f} J/g")
print(f"융해 잠열   (0 °C):       {L_fusion:.1f} J/g  (ΔS = {L_fusion/273.15:.3f} J/(g·K))")
print(f"물 가열     (0→100 °C):  {Cp_water*100:.1f} J/g")
print(f"기화 잠열   (100 °C):     {L_vap:.1f} J/g  (ΔS = {L_vap/373.15:.3f} J/(g·K))")
print(f"수증기 가열 (100→120 °C): {Cp_steam*20:.1f} J/g")
print(f"합계:                     {total_Q:.1f} J/g")
print(f"\n기화 잠열이 전체의 {L_vap/total_Q*100:.1f}%를 차지")
```

이 코드를 실행하면 가열 곡선에서 두 개의 뚜렷한 온도 정체 구간이 나타난다. 0 °C의 융해 구간에서는 334 J/g이 투입되는 동안 온도가 완전히 멈추고, 100 °C의 기화 구간에서는 무려 2257 J/g이 투입되는 동안 온도가 멈춘다. 이 두 구간에서 $\Delta S = L/T$를 계산하면 각각 $1.22\ \text{J/(g·K)}$와 $6.05\ \text{J/(g·K)}$로, 기화 시 엔트로피 도약이 융해의 약 5배임을 알 수 있다. 기화에서 더 큰 잠열이 필요한 것은 기체가 액체보다 훨씬 무질서한 상태이기 때문이다 — 기체에서는 분자 간 거리가 크게 증가해 포텐셜 에너지 우물에서 완전히 벗어난다.

전체 에너지 수지에서 기화 잠열이 차지하는 비율은 약 79 %이다. 즉, -20 °C 얼음을 120 °C 수증기로 만드는 데 필요한 에너지의 4/5가 기화 과정에 집중된다. 이것이 스팀 히팅이 온수 난방보다 훨씬 에너지 효율적인 이유다.

---

## 🔬 경계

**잠열이 정의되지 않는 경우 — 임계점 근방**

클라우지우스-클라페이롱 방정식 $dP/dT = L/(T\Delta v)$는 임계점 $(T_c, P_c)$에서 형식적으로 $L \to 0$, $\Delta v \to 0$이 되어 $0/0$ 부정형에 빠진다. 물의 임계점은 $T_c = 374\ \text{°C}$, $P_c = 220.6\ \text{bar}$이다. 임계점에서는 두 상이 구분되지 않으며, 상전이는 더 이상 1차 전이가 아니라 2차 전이(또는 연속 전이)로 바뀐다 — 잠열이 존재하지 않는다. 초임계 유체는 액체도 기체도 아닌 새로운 상태다.

**반데르발스 기체의 맥스웰 구성과 과냉각·과열**

실제 계에서 상전이는 이상적인 가역 과정이 아니다. 물을 아주 깨끗한 용기에서 가열하면 100 °C를 훨씬 넘어도 끓지 않는 과열(superheating) 상태가 될 수 있다. 이때 핵생성(nucleation)이 갑자기 일어나면 폭발적 기화(bumping)가 발생한다. 이 비가역성은 잠열 계산에서 가정한 "가역적 등온 과정"의 한계를 보여준다.

**키르히호프 법칙의 적용 범위**

$dL/dT = \Delta C_P$ 적분은 $\Delta C_P$가 온도에 따라 크게 변하지 않을 때만 믿을 수 있다. 예컨대 물의 열용량은 0-100 °C 범위에서 약 4.18 J/(g·K)로 비교적 안정적이지만, 빙점 근방에서 극솟값을 갖는 특이한 거동을 보인다. 넓은 온도 범위에서 정확한 $L(T)$를 원하면 $C_P(T)$의 다항식 피팅 데이터를 사용해야 한다.

**영의 법칙 유추 — $L$이 음수인 경우**

대부분의 물질에서 $dP/dT > 0$ (고체가 액체보다 조밀)이므로 $L > 0$, 즉 녹는 점에서 열이 흡수된다. 그러나 물은 예외다: 얼음이 물보다 밀도가 낮으므로 $\Delta v < 0$이고, 그럼에도 $L > 0$이므로 $dP/dT < 0$이다 (얼음-물 상경계의 음의 기울기). 헬륨-3의 경우 특정 조건에서 액체 He-3가 고체보다 엔트로피가 낮아 $L < 0$인 이상한 구간이 존재한다 — 이 계는 압력을 높이면 오히려 냉각되어 He-3 냉각기의 원리가 된다.

---

## 🧬 횡단 원리

**화학 반응과 헤스의 법칙의 유사성**

키르히호프 법칙 $dL/dT = \Delta C_P$는 화학에서 반응 엔탈피의 온도 의존성 $d(\Delta H_\text{rxn})/dT = \Delta C_P$와 동일한 구조를 갖는다. 이것은 우연이 아니다: 상전이는 두 "화학종"(두 상) 사이의 변환으로, 반응 열역학의 언어가 그대로 적용된다. 잠열은 상전이 엔탈피($\Delta H_\text{transition}$)이며, 헤스의 법칙처럼 경로에 무관하다.

**정보 이론과 엔트로피**

$L = T\Delta S$에서 $\Delta S$는 볼츠만 표현으로 $\Delta S = k_B \ln(\Omega_\beta/\Omega_\alpha)$이다. 기화에서 기체 상태의 미시 상태 수 $\Omega_g$가 액체의 $\Omega_\ell$보다 압도적으로 크다. 이 미시 상태 수의 비율이 잠열의 "정보론적" 의미다 — 더 많은 미시 상태를 탐색하기 위해 더 많은 에너지가 필요하다.

**전자기 유사체: 자성 전이**

강자성-상자성 전이(퀴리 온도)는 대부분 2차 전이로 잠열이 없다. 그러나 외부 자기장이 있을 때는 상도표 구조가 달라지며, 특정 조건에서 1차 전이로 바뀌고 잠열이 나타날 수 있다 — 이를 자기열량 효과(magnetocaloric effect)라 하며 자기 냉각 기술의 기반이다.

---

## 🪜 창발

**거시적 평평함에서 미시적 격변으로**

가열 곡선의 온도 정체는 거시적으로 단순해 보이지만, 미시적으로는 수십억 개의 분자가 동시에 결합 상태에서 자유 상태로 변환되는 집단 현상이다. 개별 분자의 무작위 열운동에서 어떻게 이런 날카로운 상전이가 창발하는가?

핵심은 열역학적 극한(thermodynamic limit)이다. 유한계에서는 전이가 번져 있지만($N$이 작을수록 전이가 더 완만), $N \to \infty$ 극한에서는 전이가 무한히 날카로워진다. $N = 10^{23}$인 실제 계에서 전이 폭은 $\sim 1/\sqrt{N} \approx 10^{-12}\ \text{K}$으로 측정 불가능할 만큼 좁다. 이 날카로움 자체가 창발 현상이다.

**핵생성과 성장의 동역학**

열역학적 평형 이론(클라우지우스-클라페이롱, 잠열)은 전이가 어디서 일어나는지를 말하지만, 얼마나 빠르게 일어나는지는 말하지 않는다. 기포나 결정핵의 형성에는 표면 에너지 장벽이 있어, 어느 이상의 크기(임계 핵 크기)가 되기 전까지는 새로운 상이 불안정하다. 이 핵생성 동역학(nucleation kinetics)은 균형 열역학의 상위에서 창발하는 별도의 이론 층위다.

---

## 📐 예측·반증

**예측 1:** 클라우지우스-클라페이롱 방정식은 고도에 따른 끓는점 강하를 정확하게 예측한다. 에베레스트 정상 기압 약 0.337 기압에서 물의 끓는점은 다음과 같이 계산된다:

$$T_\text{boil} = \left(\frac{1}{373.15} - \frac{R}{L}\ln\frac{0.337}{1}\right)^{-1} \approx 342\ \text{K} = 69\ \text{°C}$$

실제 측정값은 약 70 °C. 이 예측은 기상학적 압력 데이터와 직접 대조 가능하며, 방정식의 타당성을 검증한다.

**예측 2 (반증 가능):** 키르히호프 법칙 $dL/dT = \Delta C_P$는 선형 근사다. 물의 경우 0-100 °C 범위에서 이 근사는 오차 1 % 이내로 성립해야 한다. 만약 $C_P$의 비선형 변화가 크다면 잠열의 측정값과 예측값 사이에 체계적 편차가 생긴다. 정밀 열량계로 측정된 $L(T)$ 데이터와 $\int \Delta C_P \, dT$를 비교하면 이 예측을 검증할 수 있다.

**반증 가능한 주장:** "트루턴 법칙(Trouton's rule) $\Delta S_\text{vap} \approx 88\ \text{J/(mol·K)}$은 모든 비연합 액체에 성립한다." 이 규칙은 동일한 분자적 자유도를 가진 정규 액체에서만 성립하며, 수소결합 액체(물: $\Delta S_\text{vap} \approx 109\ \text{J/(mol·K)}$), 금속(대부분 $> 100\ \text{J/(mol·K)}$), 저분자 기체(수소, 헬륨)에서는 명확히 벗어난다. 이 이탈 자체가 분자 간 상호작용의 세기를 간접 측정하는 도구가 된다.

---

## 🤔 다음 질문

1차 전이의 깁스 에너지 불연속은 이해했다. 그렇다면 2차 전이에서는 무슨 일이 일어나는가? 잠열이 없고 연속적으로 변하는 전이에서 "전이점"의 특성은 무엇인가? 열용량이 발산하거나 불연속이 되는 조건은? 이것이 다음 장의 주제로 이어진다.

또한: 잠열이 압력에 따라 어떻게 변하는지 — 임계점에 다가갈수록 $L \to 0$이 되는 구체적인 함수 형태는 무엇인가? 스케일링 이론과 임계 지수가 여기에 등장한다.

---

🧩 **Principle** — 잠열은 깁스 자유에너지의 1계 미분(엔트로피)의 불연속에서 나온다: $L = T\Delta S$. 1차 전이의 본질은 에너지의 불연속적 재분배다.

🔬 **Boundary** — 임계점에서 $L \to 0$, $\Delta v \to 0$이 되어 1차 전이의 기술이 붕괴한다. 핵생성 동역학과 과냉각·과열은 가역 균형 이론의 경계를 보여준다.

🪜 **Emergence** — 날카로운 상전이(무한히 좁은 전이폭)는 열역학적 극한 $N \to \infty$에서 창발한다. 유한계에서는 전이가 번져 있으며, "상전이"라는 개념 자체가 거시적 극한에서의 창발이다.

---

## 🤔 연습문제

### 문제 1 (기초) — 잠열과 엔트로피 변화

에탄올(에틸알코올, $M = 46.07\ \text{g/mol}$)은 1 기압에서 78.37 °C에서 끓으며, 기화 잠열은 $L = 841\ \text{J/g}$이다.

(a) 몰당 기화 엔탈피 $\Delta H_\text{vap}$를 구하라.

(b) 기화에 따른 몰 엔트로피 변화 $\Delta S_\text{vap}$를 계산하라.

(c) 트루턴 법칙 $\Delta S_\text{vap} \approx 88\ \text{J/(mol·K)}$과 비교하라. 에탄올이 이 법칙에서 벗어나는 정도를 정량화하고, 이탈의 이유를 분자적으로 설명하라.

<details><summary>해설</summary>

**(a)** 몰당 기화 엔탈피:
$$\Delta H_\text{vap} = L \times M = 841\ \text{J/g} \times 46.07\ \text{g/mol} = 38,\!754\ \text{J/mol} \approx 38.8\ \text{kJ/mol}$$

**(b)** 끓는점 $T_b = 78.37 + 273.15 = 351.52\ \text{K}$에서:
$$\Delta S_\text{vap} = \frac{\Delta H_\text{vap}}{T_b} = \frac{38{,}754}{351.52} \approx 110.2\ \text{J/(mol·K)}$$

**(c)** 트루턴 법칙 예측값 88 J/(mol·K)에서 $\approx +25 \%$ 이탈한다. 에탄올에는 하이드록실기(-OH)가 있어 분자 간 수소결합을 형성한다. 액체 상태에서 이 수소결합이 분자들을 부분적으로 연합(associated) 상태로 묶어두므로, 기화 시 수소결합을 끊는 추가 에너지가 필요하고 그만큼 $\Delta S_\text{vap}$가 커진다. 물($\approx 109\ \text{J/(mol·K)}$)과 비슷한 이탈 방향을 보이는 것도 수소결합 연합 액체의 공통된 특성이다. $\square$

</details>

---

### 문제 2 (심화) — 클라우지우스-클라페이롱 적분과 등산

히말라야의 어떤 캠프에서 물의 끓는점이 85 °C로 측정되었다. 물의 기화 잠열 $L = 40.7\ \text{kJ/mol}$, 정상 끓는점 $T_0 = 373.15\ \text{K}$, $P_0 = 1\ \text{atm}$, $R = 8.314\ \text{J/(mol·K)}$으로 주어진다.

(a) 클라우지우스-클라페이롱 방정식을 적분하여 그 캠프의 기압을 구하라.

(b) 대기압과 고도의 관계 $P \approx P_0 \exp(-Mgh/RT_\text{atm})$ (평균 기온 $T_\text{atm} = 270\ \text{K}$, 공기 분자량 $M = 0.029\ \text{kg/mol}$, $g = 9.8\ \text{m/s}^2$)을 이용해 캠프의 고도를 추정하라.

<details><summary>해설</summary>

**(a)** 클라우지우스-클라페이롱 적분:
$$\ln\frac{P}{P_0} = -\frac{L}{R}\left(\frac{1}{T} - \frac{1}{T_0}\right)$$

$T = 85 + 273.15 = 358.15\ \text{K}$:
$$\ln\frac{P}{P_0} = -\frac{40700}{8.314}\left(\frac{1}{358.15} - \frac{1}{373.15}\right)$$
$$= -4892 \times \left(2.793 \times 10^{-3} - 2.680 \times 10^{-3}\right)$$
$$= -4892 \times 1.13 \times 10^{-4} = -0.553$$
$$\frac{P}{P_0} = e^{-0.553} \approx 0.575$$

따라서 $P \approx 0.575\ \text{atm} \approx 58.2\ \text{kPa}$

**(b)** 고도 $h$ 계산:
$$h = -\frac{RT_\text{atm}}{Mg}\ln\frac{P}{P_0} = -\frac{8.314 \times 270}{0.029 \times 9.8}\ln(0.575)$$
$$= \frac{2245}{0.2842} \times 0.553 = 7900 \times 0.553 \approx 4370\ \text{m}$$

에베레스트 베이스캠프(약 5364 m)보다 낮고 히말라야 캠프 1-2 사이에 해당한다. 실제 끓는점 강하 측정이 고도 측정의 간편한 도구가 될 수 있음을 보여준다. $\square$

</details>

---

### 문제 3 (논문 비평) — 트루턴 법칙의 예외와 엔트로피 기여

*논문 맥락:* 어떤 논문이 "액체 수소의 기화 잠열은 $L = 446\ \text{J/g}$, 끓는점은 $-252.9\ \text{°C}\ (20.25\ \text{K})$이며, 트루턴 법칙을 만족한다"고 주장한다. 수소의 분자량은 $M = 2.016\ \text{g/mol}$이다.

이 주장을 열역학적으로 검토하라. 특히 다음을 따져보라:

(a) $\Delta S_\text{vap}$를 계산하여 트루턴 법칙 준수 여부를 확인하라.

(b) 정상적 액체보다 훨씬 낮은 끓는점에서 기화하는 물질에 대해 트루턴 법칙을 단순 적용할 때의 문제점을 논하라. 특히 양자 효과(zero-point energy)와 핵스핀 이성질체(ortho/para-H₂)를 고려하라.

(c) 수소의 기화 잠열이 이상 기체 근사를 써서 분해될 때 $\Delta U$와 $P\Delta V$ 비율은 어떻게 되는가?

<details><summary>해설</summary>

**(a)** 몰당 기화 엔탈피: $\Delta H = 446 \times 2.016 = 899.1\ \text{J/mol}$

끓는점 $T_b = 20.25\ \text{K}$:
$$\Delta S_\text{vap} = \frac{899.1}{20.25} = 44.4\ \text{J/(mol·K)}$$

트루턴 법칙 예측 88 J/(mol·K)의 절반도 안 된다. **논문의 주장은 틀렸다.**

**(b)** 트루턴 법칙은 고전적 통계역학이 유효한 정규 액체를 가정한다. 수소는 끓는점 20.25 K가 극저온이라 다음 효과들이 중요해진다:

- **양자 효과:** 수소의 드브로이 파장이 분자 간 거리에 비해 무시할 수 없다. 영점 에너지(zero-point energy)가 크게 기여하여 계의 총 에너지와 엔트로피 구조가 고전적 예측과 달라진다.

- **ortho/para 이성질체:** $\text{H}_2$는 핵스핀에 따라 ortho(스핀 평행, 홀수 회전 양자수)와 para(스핀 반평행, 짝수 회전 양자수) 형태로 존재한다. 상온에서는 ortho:para = 3:1이지만, 극저온에서는 para-H₂가 열역학적으로 안정하다. 이 전환 과정에서 추가 엔탈피 변화가 생기며, 잠열 측정에 기여한다.

- $\Delta S_\text{vap} \approx 44\ \text{J/(mol·K)}$는 트루턴 규칙의 절반이다. 이는 수소가 비정상적으로 무질서한 기체 상태 또는 비정상적으로 무질서한 액체 상태임을 시사한다. 실제로는 두 가지 모두 해당: 기체 수소의 핵스핀 자유도와 액체 수소의 양자 유동성이 트루턴 법칙이 설명하지 못하는 엔트로피 기여를 만든다.

**(c)** 이상 기체 근사에서 $P\Delta V \approx RT_b = 8.314 \times 20.25 \approx 168\ \text{J/mol}$

$$\Delta U = \Delta H - P\Delta V = 899.1 - 168.3 = 730.8\ \text{J/mol}$$

비율: $P\Delta V/L = 168/899 \approx 18.7 \%$, $\Delta U/L \approx 81.3\ \%$

흥미롭게도 물(약 8 %)보다 $P\Delta V$ 비율이 훨씬 크다. 이것은 수소의 분자 간 인력이 약해($\Delta U$가 상대적으로 작아) $P\Delta V$의 기여가 상대적으로 커지기 때문이다. 반데르발스 상호작용이 약할수록 잠열 중 $PV$ 일의 비중이 커진다는 직관과 일치한다. $\square$

</details>

---

<div align="center">

[◀ 이전: 반데르발스 기체](./03-van-der-waals.md) · [📚 README](../README.md) · [다음: 제3법칙 ▶](./05-third-law.md)

</div>
