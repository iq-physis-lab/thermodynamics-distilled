# 🔥 자유에너지: 추출 가능한 일의 상한

*"엔트로피가 묶어 놓은 에너지만큼, 자연은 우리에게 청구서를 보낸다."*

---

## 🎯 핵심 질문

열역학 제1법칙은 에너지 보존을, 제2법칙은 엔트로피 증가를 말한다. 그렇다면 **유한한 온도에서 계(系)가 실제로 수행할 수 있는 유용한 일(useful work)의 최대량은 얼마인가?** 내부에너지 $U$ 전부를 일로 전환할 수 없다는 것은 직관적으로 알지만, 정확히 얼마가 '불가역성의 세금'으로 사라지는가?

이 질문에 답하는 개념이 **자유에너지(free energy)**이다. 헬름홀츠 자유에너지 $F$는 온도·부피 일정 조건에서, 깁스 자유에너지 $G$는 온도·압력 일정 조건에서 각각 추출 가능한 일의 엄밀한 상한을 제공한다. '자유(free)'라는 단어는 열적 잡음에 묶여 사용할 수 없는 에너지 $TS$를 차감한 나머지, 즉 **실제로 일로 바꾸는 것이 허용된(free to do work)** 에너지를 뜻한다.

---

## 🌍 어디서 나타나나

자유에너지는 물리학·화학·생물학을 가로지르며 나타난다.

**화학 반응**: 표준 깁스 자유에너지 변화 $\Delta G^\circ$는 반응의 자발성을 결정한다. 연소, 합성, 산화환원 반응 모두 $\Delta G < 0$일 때 자발적으로 진행된다.

**전기화학·배터리**: 리튬이온 전지의 개방 전압(open-circuit voltage) $\mathcal{E}$는 $\mathcal{E} = -\Delta G / (nF_\text{ar})$로 표현된다. 여기서 $n$은 이동 전자 수, $F_\text{ar}$은 패러데이 상수이다. 배터리에서 '저장된 화학 에너지'란 사실상 깁스 자유에너지이다.

**단백질 폴딩**: 단백질이 특정 3차 구조로 접히는 이유는 펼쳐진 상태보다 접힌 상태의 $G$가 낮기 때문이다. 엔탈피($\Delta H < 0$)와 엔트로피($\Delta S$ 기여) 모두 폴딩 방향을 결정하는 데 경쟁한다.

**통계역학의 분배함수**: 정준 앙상블(canonical ensemble)에서 헬름홀츠 자유에너지는 분배함수 $Z$와 $F = -kT \ln Z$로 연결된다. 이는 미시 상태의 정보(엔트로피)가 거시 열역학 퍼텐셜에 어떻게 인코딩되는지 보여 주는 다리이다.

**상전이(Phase transition)**: 고체-액체-기체 전이, 자성체의 퀴리점, 초전도 전이 모두 두 상(phase)의 자유에너지가 교차하는 지점에서 일어난다.

---

## 🔍 직관의 함정

> **함정 1**: "내부에너지 $U$가 클수록 더 많은 일을 할 수 있다."

틀렸다. 온도 $T$인 열저장체(heat reservoir)와 접촉한 계는 $U$ 전부를 일로 쓸 수 없다. 불가역 과정에서는 엔트로피 증가에 해당하는 에너지 $T \Delta S_\text{universe}$가 환경으로 흘러들어 가야 한다.

> **함정 2**: "자발적인 반응은 항상 에너지를 방출한다($\Delta U < 0$)."

틀렸다. 자발적인 반응의 진짜 기준은 $\Delta G \leq 0$이다. 흡열 반응($\Delta H > 0$)이라도 엔트로피 증가($T \Delta S > \Delta H$)가 충분히 크면 자발적으로 일어난다. 얼음이 실온에서 녹는 것($\Delta H > 0$이지만 자발적)이 좋은 예이다.

> **함정 3**: "$F$와 $G$는 그냥 편의상 정의한 양이다."

그렇지 않다. $F$와 $G$는 각각 특정 조건에서 계가 외부와 교환할 수 있는 일의 최대값을 열역학 제2법칙으로부터 직접 유도되는 물리량이다. 이 값들은 가역 과정에서만 등호로 실현된다.

---

## ⚙️ 제1원리 유도

### 유도 1: 헬름홀츠 자유에너지와 최대 일

**설정**: 계가 온도 $T$인 열저장체와 열접촉하며 등온 과정을 겪는다. 부피는 변할 수 있다(따라서 일을 할 수 있다).

**단계 1.** 열역학 제1법칙을 적분 형태로 쓴다:

$$\Delta U = Q + W$$

여기서 $Q$는 계가 열저장체에서 받은 열, $W$는 계가 받은 모든 일(부피 일 $-\int P\,dV$ 포함)이다. 계가 *외부에 하는* 일을 $W_\text{by}$로 정의하면 $W = -W_\text{by}$이므로:

$$W_\text{by} = Q - \Delta U \tag{1}$$

**단계 2.** 열역학 제2법칙을 우주(계 + 저장체) 전체에 적용한다:

$$\Delta S_\text{universe} = \Delta S_\text{sys} + \Delta S_\text{res} \geq 0 \tag{2}$$

저장체는 온도 $T$를 일정하게 유지하므로 계가 저장체로부터 열 $Q$를 받으면 저장체의 엔트로피 변화는:

$$\Delta S_\text{res} = -\frac{Q}{T} \tag{3}$$

**단계 3.** 식 (2)에 식 (3)을 대입한다:

$$\Delta S_\text{sys} - \frac{Q}{T} \geq 0 \implies Q \leq T \Delta S_\text{sys} \tag{4}$$

**단계 4.** 식 (4)를 식 (1)에 대입한다:

$$W_\text{by} \leq T \Delta S_\text{sys} - \Delta U = -({\Delta U - T \Delta S_\text{sys}}) \tag{5}$$

등온 과정이므로 $T$는 상수이다. 따라서:

$$\Delta U - T \Delta S_\text{sys} = \Delta(U - TS) \equiv \Delta F \tag{6}$$

**단계 5.** 결론:

$$\boxed{W_\text{by} \leq -\Delta F} \tag{7}$$

등호는 가역 과정일 때만 성립한다. 즉, **등온 과정에서 계가 외부에 할 수 있는 유용한 일의 최댓값은 $-\Delta F$이다.** $\square$

---

이로부터 헬름홀츠 자유에너지의 정의가 자연스럽게 도출된다:

$$\boxed{F = U - TS}$$

$F$의 변화 $\Delta F = \Delta U - T\Delta S$는 내부에너지 변화에서 '열적 잡음에 의무적으로 지불해야 하는 비용' $T\Delta S$를 차감한 것이다.

---

### 유도 2: 깁스 자유에너지와 등온·등압 조건

**설정**: 계가 온도 $T$, 압력 $P$ 모두 일정한 조건에 있다(예: 대기압에서의 화학 반응). 부피 일 $-P\Delta V$ 이외의 **유용한 일(non-PV work)** $W_\text{useful}$만 따로 분리한다.

**단계 1.** 열역학 제1법칙:

$$\Delta U = Q - P\Delta V + W_\text{useful,on} \tag{8}$$

여기서 $W_\text{useful,on}$은 외부가 계에 하는 비-$PV$ 일이다. 계가 외부에 하는 유용한 일 $W_\text{useful} = -W_\text{useful,on}$이므로:

$$W_\text{useful} = Q - \Delta U - P\Delta V = Q - \Delta(U + PV) = Q - \Delta H \tag{9}$$

여기서 엔탈피 $H \equiv U + PV$를 사용했다.

**단계 2.** 유도 1의 단계 2~3과 동일하게 제2법칙 부등식 $Q \leq T\Delta S$를 적용한다:

$$W_\text{useful} \leq T\Delta S - \Delta H = -(\Delta H - T\Delta S) = -\Delta(H - TS) \tag{10}$$

**단계 3.** 깁스 자유에너지를 정의한다:

$$\boxed{G = H - TS = U - TS + PV}$$

따라서:

$$W_\text{useful} \leq -\Delta G \tag{11}$$

등온·등압 과정에서 계가 외부에 할 수 있는 **유용한(비-$PV$) 일의 최댓값은 $-\Delta G$**이다. $\square$

---

### 유도 3: 자발성 판별 기준

$W_\text{useful} = 0$인 경우(외부에 유용한 일을 전혀 하지 않는 자발적 과정)를 생각하면 식 (11)로부터:

$$0 \leq -\Delta G \implies \Delta G \leq 0 \tag{12}$$

마찬가지로 등온·등적 조건에서 식 (7)에 $W_\text{by} = 0$을 대입하면:

$$\Delta F \leq 0 \tag{13}$$

**요약:**

| 조건 | 자발성 기준 |
|------|-------------|
| 고립계 | $\Delta S_\text{universe} \geq 0$ |
| 등온·등적 | $\Delta F \leq 0$ |
| 등온·등압 | $\Delta G \leq 0$ |

$\square$

---

### 유도 4: 통계역학과의 연결 (정준 앙상블)

정준 앙상블에서 미시 상태 $i$의 점유 확률은 볼츠만 분포를 따른다:

$$p_i = \frac{e^{-\beta E_i}}{Z}, \quad \beta = \frac{1}{kT}, \quad Z = \sum_i e^{-\beta E_i} \tag{14}$$

깁스 엔트로피 정의 $S = -k \sum_i p_i \ln p_i$에 식 (14)를 대입한다:

$$S = -k \sum_i p_i \left(-\beta E_i - \ln Z\right) = k\beta \langle E \rangle + k\ln Z \tag{15}$$

$\langle E \rangle = U$이므로:

$$TS = U + kT \ln Z \implies U - TS = -kT \ln Z \tag{16}$$

따라서:

$$\boxed{F = -kT \ln Z} \tag{17}$$

이 관계식은 미시적 분배함수 $Z$와 거시적 열역학 퍼텐셜 $F$를 잇는 핵심 다리이다. $\square$

---

## 🧪 실험·관측 증거

### 실험 1: 이상기체의 헬름홀츠 자유에너지 수치 계산

아래 파이썬 코드는 단원자 이상기체 1 mol의 $U$, $-TS$, $F = U - TS$를 온도 함수로 계산하고 시각화한다.

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.constants import R  # 기체 상수 8.314 J/(mol·K)

# 이상기체 (단원자, 1 mol) 파라미터
# 내부에너지: U = (3/2) n R T
# 엔트로피 (Sackur-Tetrode 근사에서 T 의존 부분):
#   S(T) = S_0 + n R (3/2) ln(T/T_ref)
# 여기서는 T_ref = 298 K, S_0 = 130.7 J/(mol·K) (수소 기준 근사)

T = np.linspace(100, 1000, 500)   # 온도 [K]
T_ref = 298.0                      # 기준 온도 [K]
S0 = 130.7                         # 기준 엔트로피 [J/(mol·K)]
n = 1.0                            # mol

U = 1.5 * n * R * T                # 내부에너지 [J/mol]
S = S0 + n * R * 1.5 * np.log(T / T_ref)  # 엔트로피 [J/(mol·K)]
TS = T * S                         # T*S [J/mol]
F = U - TS                         # 헬름홀츠 자유에너지 [J/mol]

# 플롯
fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# 왼쪽: 각 성분
ax = axes[0]
ax.plot(T, U / 1e3,  label=r'$U = \frac{3}{2}RT$',   color='tab:orange', lw=2)
ax.plot(T, -TS / 1e3, label=r'$-TS$',                 color='tab:blue',   lw=2, linestyle='--')
ax.plot(T, F / 1e3,  label=r'$F = U - TS$',           color='tab:red',    lw=2.5)
ax.axhline(0, color='gray', lw=0.8, linestyle=':')
ax.set_xlabel('온도 $T$ [K]', fontsize=12)
ax.set_ylabel('에너지 [kJ/mol]', fontsize=12)
ax.set_title('이상기체의 헬름홀츠 자유에너지 성분', fontsize=13)
ax.legend(fontsize=11)
ax.grid(alpha=0.3)

# 오른쪽: F vs T 와 T = 298 K 에서의 값 표시
ax2 = axes[1]
ax2.plot(T, F / 1e3, color='tab:red', lw=2.5, label=r'$F(T)$')
idx_ref = np.argmin(np.abs(T - 298))
ax2.scatter([T[idx_ref]], [F[idx_ref] / 1e3], color='black', zorder=5,
            label=f'$T=298$ K: $F={F[idx_ref]/1e3:.2f}$ kJ/mol')
ax2.axvline(298, color='black', linestyle=':', lw=1)
ax2.set_xlabel('온도 $T$ [K]', fontsize=12)
ax2.set_ylabel('$F$ [kJ/mol]', fontsize=12)
ax2.set_title(r'$F = U - TS$ vs 온도', fontsize=13)
ax2.legend(fontsize=11)
ax2.grid(alpha=0.3)

plt.tight_layout()
plt.savefig('helmholtz_free_energy.png', dpi=150, bbox_inches='tight')
plt.show()

# 핵심 값 출력
print(f"T = 298 K 에서:")
print(f"  U  = {U[idx_ref]/1e3:.3f} kJ/mol")
print(f"  TS = {TS[idx_ref]/1e3:.3f} kJ/mol  ← 환경에 '지불'하는 열적 비용")
print(f"  F  = {F[idx_ref]/1e3:.3f} kJ/mol  ← 실제로 일로 추출 가능한 최대량")
print(f"\n고온(T=800 K)에서:")
idx_800 = np.argmin(np.abs(T - 800))
print(f"  U  = {U[idx_800]/1e3:.3f} kJ/mol")
print(f"  TS = {TS[idx_800]/1e3:.3f} kJ/mol")
print(f"  F  = {F[idx_800]/1e3:.3f} kJ/mol")
```

**코드 해설**: 온도가 올라갈수록 $U$는 선형 증가하지만, $TS$는 더 빠르게 증가하므로 $F = U - TS$는 점점 더 음수가 된다. 고온에서는 열적 잡음에 묶이는 에너지가 내부에너지보다 훨씬 커져 '자유롭게 쓸 수 있는 에너지'가 감소한다는 뜻이다.

---

### 실험 2: 전기화학 전지 — 깁스 자유에너지에서 전압으로

다니엘 전지($\text{Zn} | \text{ZnSO}_4 \| \text{CuSO}_4 | \text{Cu}$)의 표준 전위를 계산한다.

$$\text{Zn}(s) + \text{Cu}^{2+}(aq) \to \text{Zn}^{2+}(aq) + \text{Cu}(s)$$

표준 깁스 자유에너지 변화:

$$\Delta G^\circ = -n F_\text{ar} \mathcal{E}^\circ$$

실험값: $\Delta G^\circ = -212.3 \,\text{kJ/mol}$, $n = 2$, $F_\text{ar} = 96485 \,\text{C/mol}$이므로:

$$\mathcal{E}^\circ = \frac{-\Delta G^\circ}{n F_\text{ar}} = \frac{212300}{2 \times 96485} \approx 1.10 \,\text{V}$$

실험 측정값 $1.10 \,\text{V}$와 정확히 일치한다. $\Delta G$가 음수일수록 전지는 더 높은 전압을 제공한다.

---

### 실험 3: 단백질 폴딩의 열역학

리보뉴클레이스 A (RNase A)의 열 변성(thermal denaturation) 실험에서:

- 접힌 상태 $\to$ 펼쳐진 상태: $\Delta H = +270 \,\text{kJ/mol}$, $\Delta S = +800 \,\text{J/(mol·K)}$
- 용융 온도(melting temperature) $T_m$: $\Delta G = 0$이 되는 온도

$$T_m = \frac{\Delta H}{\Delta S} = \frac{270000}{800} \approx 337.5 \,\text{K} \approx 64.5^\circ\text{C}$$

$T < T_m$에서는 $\Delta G > 0$ (폴딩이 자발적), $T > T_m$에서는 $\Delta G < 0$ (언폴딩이 자발적). 실험값 $T_m \approx 62$–$65^\circ\text{C}$와 잘 부합한다.

---

## 🔬 경계

**경계 1 — 준정적(quasi-static) 가정의 한계**: 식 (7)과 (11)의 등호는 가역 과정, 즉 무한히 느린 준정적 과정에서만 실현된다. 현실의 유한 속도 과정은 항상 $W_\text{by} < -\Delta F$이다. 최적 유한-시간 열역학(finite-time thermodynamics)은 카르노 효율보다 낮은 카훈-안드레센(Curzon-Ahlborn) 효율 $\eta_{CA} = 1 - \sqrt{T_L/T_H}$를 제시한다.

**경계 2 — 시스템 크기(열역학적 극한)**: $F = -kT\ln Z$는 분배함수 $Z$가 수렴할 때만 유효하다. 나노 규모 계나 장거리 상호작용이 있는 중력계(자기중력계)에서는 열역학적 극한(thermodynamic limit)이 성립하지 않아 $F$가 크기 비비례(non-extensive)해진다. 이런 계에는 Tsallis 엔트로피 같은 일반화가 필요하다.

**경계 3 — 개방계와 화학 퍼텐셜**: $F$와 $G$의 유도에서 입자 수 $N$은 고정되어 있다고 가정했다. 입자가 교환될 수 있는 개방계에서는 화학 퍼텐셜 $\mu = \left(\partial F/\partial N\right)_{T,V}$이 추가되어야 하며, 관련 열역학 퍼텐셜은 대정준 퍼텐셜(grand potential) $\Omega = F - \mu N$이 된다.

---

## 🧬 횡단 원리

**정보와 자유에너지**: 막스웰의 도깨비(Maxwell's Demon) 역설은 자유에너지와 정보의 동등성을 드러낸다. 도깨비가 분자의 속도 정보를 1비트 얻으면 $kT\ln 2$의 자유에너지를 이용해 일을 할 수 있다. 란다우어(Landauer)의 원리에 따르면 정보 1비트를 **지우는** 데 최소 $kT\ln 2$의 에너지가 필요하다. 정보와 열역학 자유에너지는 동전의 양면이다.

**생물물리학**: 세포의 ATP 가수분해($\text{ATP} \to \text{ADP} + P_i$)는 $\Delta G \approx -50 \,\text{kJ/mol}$(세포 내 조건)를 방출하며 이것이 근육 수축, 이온 펌프, 단백질 합성의 에너지원이다. 생명은 깁스 자유에너지의 흐름 위에 유지되는 비평형 정상 상태이다.

**블랙홀 열역학**: 베켄슈타인-호킹(Bekenstein-Hawking) 엔트로피 $S_{BH} = A / (4l_P^2)$ (여기서 $A$는 지평선 면적, $l_P$는 플랑크 길이)와 블랙홀의 온도(호킹 복사)를 결합하면 블랙홀에 대한 자유에너지 유사 개념이 정의된다. 자유에너지의 개념은 고전적 경계를 훨씬 넘어 중력·양자 영역으로 확장된다.

---

## 🪜 창발

**단계 1 — 미시에서 거시로**: 분배함수 $Z = \sum_i e^{-\beta E_i}$는 계의 모든 미시 상태를 하나의 숫자로 압축한다. 이 숫자로부터 $F = -kT\ln Z$, 그리고 $S = -(\partial F/\partial T)_V$, $P = -(\partial F/\partial V)_T$, $U = F + TS$ 등 모든 거시 열역학 함수가 창발(emerge)한다. 미시 세계의 복잡한 에너지 스펙트럼이 단 하나의 퍼텐셜로 요약되는 것은 통계역학의 가장 심오한 창발 현상이다.

**단계 2 — 상전이와 자유에너지의 비해석성**: 유한한 계에서 $F$는 온도에 대해 해석함수이다. 그러나 열역학적 극한($N \to \infty$)에서는 $F$가 특정 온도에서 비해석적이 될 수 있으며, 이것이 상전이이다. 이징 모형(Ising model)의 자발 자화, 초전도 전이, 보스-아인슈타인 응축 모두 자유에너지의 특이점(singularity)으로 기술된다.

**단계 3 — 란다우 이론**: 란다우(Landau)의 평균장 이론은 자유에너지를 질서 변수(order parameter) $\phi$의 함수로 전개한다:

$$G(\phi, T) = a(T)\phi^2 + b\phi^4 + \cdots$$

계수 $a(T) = a_0(T - T_c)$가 임계온도 $T_c$에서 부호가 바뀌면서 자유에너지의 최솟값 위치가 $\phi = 0$에서 $\phi \neq 0$으로 이동한다. 이것이 2차 상전이의 보편적 메커니즘이다.

---

## 📐 예측·반증

**예측 1**: 등온 가역 팽창하는 이상기체에서 $\Delta U = 0$이므로 $\Delta F = -T\Delta S$. 계가 외부에 하는 일은 $W = T\Delta S = \int P\,dV = nRT\ln(V_2/V_1)$이다. 이 결과는 직접 측정한 팽창 일과 일치한다. 만약 실험에서 이보다 더 많은 일이 관측된다면 열역학 제2법칙이 위반된 것이다.

**예측 2**: 평형 화학 반응 $A \rightleftharpoons B$에서 평형 상수 $K$는

$$\Delta G^\circ = -RT\ln K$$

로 결정된다. $\Delta G^\circ$를 독립적으로 측정하면 $K$를 예측할 수 있으며, 그 반대도 가능하다. 이 관계가 실험적으로 위반된다면 자유에너지 형식 전체가 붕괴한다.

**반증 조건**: 등온 과정에서 계가 $-\Delta F$보다 **더 많은** 일을 하는 것이 반복적으로 관측된다면 열역학 제2법칙이 위반된 것이므로 자유에너지 이론은 반증된다. 현재까지 거시적 스케일에서 그러한 관측은 보고된 바 없다. (단, 나노 스케일에서는 자발적 엔트로피 감소를 허용하는 플럭튜에이션 정리(fluctuation theorem)가 성립하며, 이는 제2법칙의 통계적 특성을 보완한다.)

---

## 🤔 다음 질문

1. $F$와 $G$는 각각 특정 조건에서 '자연스러운' 독립변수 쌍 $(T,V)$, $(T,P)$를 갖는다. 다른 조건(예: 엔트로피와 압력이 고정)에서는 어떤 열역학 퍼텐셜이 적합한가? **르장드르 변환**은 이 모든 퍼텐셜을 하나의 통일된 수학적 틀로 연결한다. → [다음 절: 르장드르 변환](./02-legendre-transform.md)

2. 비평형 상태에서 자유에너지를 어떻게 정의할 수 있는가? 최대 엔트로피 생성 원리(maximum entropy production principle)나 야르진스키(Jarzynski) 등식은 이 문제에 어떻게 접근하는가?

3. 양자 계에서 $F = -kT\ln Z$는 양자 분배함수 $Z = \text{Tr}(e^{-\beta \hat{H}})$로 일반화된다. 양자 얽힘(entanglement)은 자유에너지에 어떤 영향을 주는가?

---

🧩 **Principle** — 열역학 제1·2법칙으로부터, 등온 과정에서 계가 외부에 할 수 있는 유용한 일의 최대량은 내부에너지 전체가 아니라 자유에너지 $F = U - TS$ (등적) 또는 $G = H - TS$ (등압)의 감소량으로 결정된다.
🔬 **Boundary** — 자유에너지 등호(가역 한계)는 무한히 느린 준정적 과정에서만 실현되며, 나노 규모 계나 장거리 중력 상호작용이 지배하는 계에서는 $F = -kT\ln Z$의 열역학적 극한 자체가 성립하지 않는다.
🪜 **Emergence** — 분배함수 $Z = \sum_i e^{-\beta E_i}$라는 단 하나의 숫자에서 $F = -kT\ln Z$를 통해 압력·엔트로피·열용량·상전이의 특이점이 모두 미분으로 창발하며, 이것이 통계역학이 열역학을 포함하는 방식이다.

---

## 🤔 연습문제

### 문제 1 (기초) — 등온 팽창과 최대 일

이상기체 $n = 2 \,\text{mol}$이 온도 $T = 300 \,\text{K}$에서 부피 $V_1 = 10 \,\text{L}$에서 $V_2 = 40 \,\text{L}$로 등온 가역 팽창한다.

**(a)** $\Delta U$, $\Delta F$, $W_\text{max}$를 계산하라.
**(b)** 비가역 자유 팽창($W = 0$, $\Delta U = 0$)에서 $\Delta F$는 얼마인가? 이 경우 엔트로피 생성량은?

<details>
<summary>풀이 보기</summary>

**(a)** 이상기체 등온 과정에서 $\Delta U = 0$.

$$\Delta S = nR\ln\frac{V_2}{V_1} = 2 \times 8.314 \times \ln 4 = 2 \times 8.314 \times 1.386 = 23.05 \,\text{J/K}$$

$$\Delta F = \Delta U - T\Delta S = 0 - 300 \times 23.05 = -6915 \,\text{J}$$

$$W_\text{max} = -\Delta F = 6915 \,\text{J} \approx 6.92 \,\text{kJ}$$

**(b)** 자유 팽창에서도 이상기체의 경우 최종 상태가 같으므로 $\Delta F$는 상태 함수로서 동일하다:

$$\Delta F = -6915 \,\text{J}$$

그러나 이때 계가 한 일 $W = 0$이므로 $W < -\Delta F$. 제2법칙에 따라 엔트로피 생성량:

$$\sigma = \Delta S_\text{sys} + \Delta S_\text{res} = 23.05 + 0 = 23.05 \,\text{J/K}$$

(열저장체로 열이 이동하지 않으므로 $\Delta S_\text{res} = 0$, 모든 엔트로피 생성이 계 내부에서 일어난다.)

</details>

---

### 문제 2 (심화) — 연료전지의 최대 효율

수소 연료전지: $\text{H}_2(g) + \frac{1}{2}\text{O}_2(g) \to \text{H}_2\text{O}(l)$

표준 조건($298 \,\text{K}$, $1 \,\text{bar}$)에서 $\Delta H^\circ = -285.8 \,\text{kJ/mol}$, $\Delta S^\circ = -163.2 \,\text{J/(mol·K)}$이다.

**(a)** $\Delta G^\circ$를 계산하고, 이 반응에서 전기로 전환 가능한 최대 일을 구하라.
**(b)** 열기관이 같은 반응열을 $T_H = 298 \,\text{K}$, $T_L = 273 \,\text{K}$ 사이에서 사용한다면 카르노 효율은? 연료전지와 비교하라.

<details>
<summary>풀이 보기</summary>

**(a)**

$$\Delta G^\circ = \Delta H^\circ - T\Delta S^\circ = -285800 - 298 \times (-163.2)$$
$$= -285800 + 48634 = -237166 \,\text{J/mol} \approx -237.2 \,\text{kJ/mol}$$

최대 전기 일 $= |\Delta G^\circ| = 237.2 \,\text{kJ/mol}$.

효율:

$$\eta_\text{fuel cell} = \frac{|\Delta G^\circ|}{|\Delta H^\circ|} = \frac{237.2}{285.8} \approx 83.0\%$$

**(b)** 카르노 효율:

$$\eta_\text{Carnot} = 1 - \frac{T_L}{T_H} = 1 - \frac{273}{298} = \frac{25}{298} \approx 8.4\%$$

연료전지(83%)는 같은 온도 범위의 열기관(8.4%)을 압도적으로 능가한다. 이는 연료전지가 열을 거치지 않고 화학 자유에너지를 직접 전기로 전환하기 때문이다. 카르노 한계는 열기관에만 적용되며, 등온 전기화학 과정은 그것에 구속되지 않는다.

</details>

---

### 문제 3 (논문 비평) — 2준위 계와 분배함수

에너지 준위 $0$과 $\varepsilon > 0$을 갖는 2준위 계를 생각하자.

**(a)** 분배함수 $Z$를 구하고, $F = -kT\ln Z$를 계산하라.
**(b)** $U = -\partial(\ln Z)/\partial \beta$로부터 내부에너지를 구하고, $F = U - TS$ 관계가 성립하는지 직접 확인하라.
**(c)** $T \to 0$과 $T \to \infty$ 극한에서 $F$의 물리적 의미를 논하라.

<details>
<summary>풀이 보기</summary>

**(a)** 분배함수:

$$Z = e^{-\beta \cdot 0} + e^{-\beta \varepsilon} = 1 + e^{-\beta\varepsilon}$$

$$F = -kT\ln(1 + e^{-\varepsilon/kT})$$

**(b)** 내부에너지:

$$U = -\frac{\partial \ln Z}{\partial \beta} = \frac{\varepsilon e^{-\beta\varepsilon}}{1 + e^{-\beta\varepsilon}} = \frac{\varepsilon}{e^{\beta\varepsilon} + 1}$$

확률 $p_1 = 1/Z$, $p_2 = e^{-\beta\varepsilon}/Z$이므로 엔트로피:

$$S = -k(p_1\ln p_1 + p_2\ln p_2)$$

$p_2 = e^{-\beta\varepsilon}/Z$, $\ln p_2 = -\beta\varepsilon - \ln Z$, $p_1 = 1/Z$, $\ln p_1 = -\ln Z$를 대입하면:

$$S = k\ln Z + k\beta U$$

따라서 $TS = kT\ln Z + U$이고:

$$U - TS = U - kT\ln Z - U = -kT\ln Z = F \quad \checkmark$$

**(c)** $T \to 0$: $e^{-\varepsilon/kT} \to 0$이므로 $F \to -kT\ln 1 = 0$. 계는 바닥 상태에 있으며 엔트로피 $S \to 0$. 에너지도 $U \to 0$이므로 $F = U - TS = 0$.

$T \to \infty$: $e^{-\varepsilon/kT} \to 1$이므로 $Z \to 2$, $F \to -kT\ln 2$. 계는 두 상태에 동등하게 분포하며(최대 엔트로피 $S = k\ln 2$), $U \to \varepsilon/2$, $F = \varepsilon/2 - T \cdot k\ln 2 \approx -kT\ln 2$. 고온에서 $F$는 엔트로피 항(-$TS$)이 지배하여 급격히 음수가 된다.

</details>

---

<div align="center">

[◀ 이전: 영구기관의 불가능](../ch3-second-law-entropy/06-perpetual-motion.md) · [📚 README](../README.md) · [다음: 르장드르 변환 ▶](./02-legendre-transform.md)

</div>
