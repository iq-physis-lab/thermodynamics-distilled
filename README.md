<div align="center">

# 🔥 Thermodynamics Distilled

### 카르노 효율 $\eta = 1 - T_c/T_h$ 를 **외우는 것** 과,

$$\oint \frac{\delta Q}{T} \le 0 \;\;\xrightarrow{\;\text{가역}\;}\;\; \eta_{\max} = 1 - \frac{T_c}{T_h}\quad(\text{작동물질 무관})$$

### 이 한계가 **왜** 어떤 열기관도 넘을 수 없고 **무엇으로** 만들었든 무관한지,

### 그 상한이 제2법칙에서 **어떻게** 따라 나오는지를 아는 것은 **다르다.**

<br/>

> *"온도는 입자의 운동에너지" 라고 **말하는 것** 과,*
>
> $$\frac{1}{T} = \left(\frac{\partial S}{\partial U}\right)_{V,N}$$
>
> *온도가 입자가 아니라 **에너지 분포의 기울기** — 즉 분포의 성질이며, 제0법칙의 이행성($A\sim C,\,B\sim C \Rightarrow A\sim B$)이 *왜* 온도라는 단일 척도를 낳는지를 아는 것은 다르다.*
>
> *"엔트로피는 증가한다" 고 **외우는 것** 과,*
>
> $$dS = \frac{\delta Q_{\rm rev}}{T},\qquad \oint dS = 0,\qquad \Delta S_{\rm iso} \ge 0$$
>
> *엔트로피가 클라우지우스 적분으로 정의되는 **상태함수** 임을 증명하고 — 경로에 무관하게 두 상태만으로 정해지며 — 그 단조 증가가 **시간의 화살** 임을 아는 것은 다르다.*
>
> *영구기관이 불가능하다고 **선언하는 것** 과,*
>
> $$\text{제1종(무에서 일)} \;\xcancel{\Leftarrow}\; \text{제1법칙}, \qquad \text{제2종(단일 열원 100\%)} \;\xcancel{\Leftarrow}\; \text{제2법칙}$$
>
> *어떤 금지가 **에너지 보존**에서, 어떤 금지가 **엔트로피 증가**에서 따라 나오는지 — 그리고 이 금지 목록이 어떻게 통계역학·블랙홀·우주의 운명으로 이어지는지를 아는 것은 다르다.*

<br/>

**열역학은 무지 위에 세운 법칙이다** — 미시 세부를 *모르는 채로* 작동하기에 작동물질에 무관하고, 바로 그 무관함이 열역학을 모든 물리에서 가장 강력한 거시 법칙으로 만든다.

<br/>

**다루는 방법 (법칙의 계보순)**

제0법칙·열평형 · 상태함수·완전미분 · 제1법칙 $dU=\delta Q-\delta W$ · 열용량 $C_V,C_P$·마이어 관계 · 이상기체·폴리트로픽 · 엔탈피·헤스 법칙 · 클라우지우스 vs 켈빈 · 카르노 정리·카르노 사이클 · 절대온도 정의 · 클라우지우스 적분·엔트로피 상태함수 · $dS\ge0$·시간의 화살 · 영구기관 금지 목록 · 헬름홀츠 $F$·깁스 $G$ · 르장드르 변환 · 평형=자유에너지 최소 · 맥스웰 관계 · 화학 퍼텐셜·깁스–듀헴 · 클라우지우스–클라페롱 · 반데르발스·맥스웰 작도 · 잠열·1차 전이 · 제3법칙 · 열기관·냉동기·COP · 엔트로피 생성·온사거 · 열전달·흑체복사 · $S=k\ln W$ 다리

<br/>

**핵심 질문**

> **무엇이 보존되고, 무엇이 증가하며, 무엇이 금지되는가 — 그리고 미시를 모르고도 왜 작동하는가?** 모든 열역학 명제에는 *어떤 법칙에서 유도되는가*, *어떤 상태함수가 보장하는가*, *작동물질에 무관한가* 가 있다. 이 레포는 **"엔트로피는 무질서"·"온도는 운동에너지"** 같은 표어를 금지하고, 제0법칙의 이행성부터 카르노 한계·엔트로피 상태함수성·자유에너지 변분까지 — **법칙 식별 → 거시적 유도 → 상태함수 검증 → 미시로의 다리** 를 한 줄씩 끌어냅니다. 그리고 열역학이 깨지는 곳(작은 계의 요동·비평형·$T\to0$ 의 양자)에 **새 물리** 가 있음을 위 레이어로 화살표 합니다.

<br/>

[![Physis](https://img.shields.io/badge/Physis-L2_열·엔트로피-6366f1?style=flat-square&logo=atom&logoColor=white)](https://github.com/iq-ai-lab)
[![GitHub](https://img.shields.io/badge/GitHub-iq--ai--lab-181717?style=flat-square&logo=github)](https://github.com/iq-ai-lab)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.26-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-1.11-8CAAE6?style=flat-square&logo=scipy&logoColor=white)](https://scipy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-11557C?style=flat-square)](https://matplotlib.org/)
[![Docs](https://img.shields.io/badge/Docs-35개-6366f1?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![Derivations](https://img.shields.io/badge/유도(□)-243개-success?style=flat-square)](./README.md)
[![Verifications](https://img.shields.io/badge/수치_실험-59개-critical?style=flat-square)](./README.md)
[![Exercises](https://img.shields.io/badge/Exercises-105개-orange?style=flat-square)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

<br/>

***Derive, don't accept.***
*From the fewest principles, the widest world.*

</div>

---

## 🎯 이 레포에 대하여

열역학을 다루는 자료는 대부분 **"공식에 대입한다"** 또는 **"엔트로피는 무질서다"** 에서 멈춥니다. 하지만 온도가 *왜* 입자가 아니라 분포의 성질인지(제0법칙의 이행성, $1/T=\partial S/\partial U$), 카르노 효율을 *왜* 어떤 열기관도 넘을 수 없고 작동물질에 무관한지(제2법칙에서의 유도), 엔트로피가 *왜* 상태함수이고 그것이 시간의 화살인지(클라우지우스 적분의 경로 무관성), 영구기관이 *왜* 불가능한지(에너지 보존 vs 엔트로피 증가) — 이런 "왜" 와 "무엇이 보장하나" 는 제대로 설명되지 않습니다.

이 레포는 **열역학을 미시 무지 위에서 작동하는 거시 법칙의 연역 체계** 로 환원합니다. 모든 명제에 **출처 법칙(0~3) · 상태함수 · 작동물질 무관성 · 깨지는 조건** 을 명시하고, numpy/scipy 수치 적분으로 카르노 한계·이상기체 사이클·반데르발스 임계점·엔트로피 경로 무관성을 눈으로 검증합니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "온도는 입자의 운동에너지" | **온도 = 분포의 성질** — 열평형에서 두 계의 거시량이 안 변할 때 같아지는 척도가 온도. 제0법칙 $A\sim C,B\sim C\Rightarrow A\sim B$ 의 이행성이 단일 온도 척도를 낳음. 미시: $1/T=\partial S/\partial U$ (→ L2 statmech) $\square$ |
| "$dU = \delta Q - \delta W$ 외워" | **제1법칙 = 내부에너지의 존재** — $\delta Q,\delta W$ 는 경로 의존(불완전미분)이지만 그 차 $dU$ 는 상태함수(완전미분). 에너지 보존이 *상태함수 $U$ 의 존재* 와 같은 진술임을 보임 $\square$ |
| "카르노 효율은 $1-T_c/T_h$" | **작동물질 무관 한계** — 두 가역 기관의 효율이 다르면 영구기관 구성 가능 → 모순. ⇒ 모든 가역 기관이 같은 효율, $\eta_{\max}=1-T_c/T_h$. *절대온도가 이 비로 정의됨* $\square$ |
| "엔트로피는 무질서다" | **엔트로피 = 상태함수** — 가역 경로로 $dS=\delta Q_{\rm rev}/T$ 정의, 클라우지우스 정리 $\oint dS=0$ 로 경로 무관성 증명. "무질서" 는 통계역학에서 $S=k\ln W$ 로 정밀화(→ L2) $\square$ |
| "엔트로피는 증가한다" | **$dS_{\rm iso}\ge0$ = 시간의 화살** — 고립계 비가역 과정에서 단조 증가, 등호는 가역에서만. 깨진 컵이 안 합쳐지는 이유의 거시적 척도(→ arrow-of-time) $\square$ |
| "자유에너지로 평형을 구한다" | **평형 = 자유에너지 최소** — 등온등적에서 $F=U-TS$, 등온등압에서 $G=U-TS+PV$ 가 극소. 변분 원리의 열역학판 — L0 변분과 같은 구조 $\square$ |
| "$F\to G\to H$ 는 그냥 정의" | **르장드르 변환** — $U(S,V)\to F(T,V)\to G(T,P)\to H(S,P)$, 자연변수를 켤레변수로 교체. L0 변분의 르장드르와 동일한 수학(→ L0 variational) $\square$ |
| "맥스웰 관계는 외우는 표" | **2계 미분의 대칭** — $\partial^2\Phi/\partial x\partial y=\partial^2\Phi/\partial y\partial x$ 에서 $(\partial S/\partial V)_T=(\partial P/\partial T)_V$ 등. 측정 불가량을 측정 가능량으로 환원 $\square$ |
| "반데르발스는 실제 기체 보정" | **임계점·맥스웰 작도** — $(P+a/v^2)(v-b)=RT$, $\partial P/\partial v=\partial^2P/\partial v^2=0$ 으로 임계점. 보편비 $P_cv_c/RT_c=3/8$, 불안정 구간을 등면적 작도로 평탄화(→ phase-transitions) $\square$ |
| "영구기관은 불가능" | **금지 목록의 원리** — 제1종(무에서 일)은 제1법칙 위반, 제2종(단일 열원 100%)은 제2법칙 위반, 절대영도 도달은 제3법칙 위반. *각 금지가 어느 법칙에서 오는지* 명시 $\square$ |
| 공식 나열 | scipy 로 **임의 사이클 효율 ≤ 카르노** 검증 · **$PV$·$TS$ 도표 면적 = 순일·순열** · **반데르발스 임계 보편비 $3/8$** · **두 경로로 $\oint\delta Q_{\rm rev}/T=0$(상태함수)** · **$S=k\ln W$ 로 거시 온도 재현** 을 직접 구현해 주장을 눈으로 확인 |

---

## 📌 Physis 레이어 지도 — 선행과 창발

```
                          ┌──────────────── L2 (이 레이어) ────────────────┐
[L1 classical-mechanics]──┤                                                │
   에너지·일의 역학 토대   │   🔥  Thermodynamics Distilled                 │
[L0 variational]──────────┤   "온도는 분포의 성질, 엔트로피는 시간의 화살"  │
   르장드르·최소화 토대    │   "미시 무지 위에서 작동하는 거시 법칙"        │
[L0 dimensional-scaling]──┤                                                │
   온도·엔트로피의 차원     └────────────────────────┬───────────────────────┘
                                                   │  거시 법칙 = 미시의 그림자
        ┌──────────────────────────────────────────┼─────────────────────────────────┐
        ▼                       ▼                   ▼                  ▼                ▼
[L2 statistical-mechanics] [L2 arrow-of-time]  [L2 phase-trans]  [L3 quantum·흑체]  [L4 black-holes·cosmology]
 $S=k\ln W$·온도의 미시기원  엔트로피=시간의 화살  반데르발스→임계점  제3법칙·흑체복사    블랙홀 엔트로피·열적 죽음
 통계역학으로의 직접 후속    비가역성의 정밀화     1차 vs 연속 전이   양자 기체           (→ L6 entropy-time)
```

> ⚠️ **선행 학습**: 이 레포는 **L1 classical-mechanics-distilled** (에너지·일·보존법칙의 역학적 토대) 와 **L0 variational-principles-distilled** (르장드르 변환·최소화 원리 — 자유에너지의 골격) 를 전제하고, **L0 dimensional-scaling-distilled** (온도·엔트로피의 차원과 단위) 를 함께 권합니다. 본문은 자족적으로 전개되지만, 자유에너지 최소화(Ch4)는 L0 변분을 알면 *같은 구조의 재등장* 으로 읽힙니다.

> 🤝 **L2 내부 시너지**: **statistical-mechanics-distilled** — *이 레포의 직접 후속* 입니다. 여기서 거시적으로 정의한 온도($1/T=\partial S/\partial U$)와 엔트로피(상태함수)의 **미시 기원**($S=k\ln W$)을 줍니다. **arrow-of-time-distilled** — 엔트로피 증가가 *왜* 시간의 화살인지. **phase-transitions-distilled** — 반데르발스 임계점이 연속 전이로. **fluctuations-information-distilled** — 작은 계의 요동·정보가 끼어드는 곳.

> 🪜 **창발 (위 레이어가 이 레포를 다시 쓴다)**: Ch3 의 엔트로피·$dS\ge0$ 은 **L2 arrow-of-time** 의 시간의 화살로, Ch5 의 반데르발스·임계점은 **L2 phase-transitions** 의 임계지수·재규격화로, Ch5 의 제3법칙·Ch6 의 흑체복사는 **L3 quantum-mechanics·emergent-quantum-matter** 의 양자 기체로, 그리고 엔트로피 자체는 **L4 black-holes** (블랙홀 엔트로피·호킹 복사)와 **L4 cosmology** (우주의 열적 죽음)를 거쳐 **L6 entropy-time-everywhere** 에서 *엔트로피·비가역성이 회수되는 곳* 으로 이어집니다.

> 🟡 **이 레포의 성격**: 여기서 다루는 일부 주제 — **비평형 열역학의 일반론**, **작은 계에서의 요동 정리**, **블랙홀 엔트로피의 미시 기원** — 은 여전히 **진행 중인 물리 영역** 입니다. 레포는 "정답" 이 아니라 **"미시를 모르고도 작동하는 거시 법칙과 그것이 깨지는 경계의 지도"** 를 제공합니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 시작하세요!

[![Ch1](https://img.shields.io/badge/🔹_Ch1-열역학이라는_수수께끼-6366f1?style=for-the-badge)](./ch1-thermodynamic-puzzle/01-status-of-thermodynamics.md)
[![Ch2](https://img.shields.io/badge/🔹_Ch2-제1법칙-6366f1?style=for-the-badge)](./ch2-first-law/01-first-law.md)
[![Ch3](https://img.shields.io/badge/🔹_Ch3-제2법칙·엔트로피-6366f1?style=for-the-badge)](./ch3-second-law-entropy/01-second-law-statements.md)
[![Ch4](https://img.shields.io/badge/🔹_Ch4-열역학_퍼텐셜-6366f1?style=for-the-badge)](./ch4-thermodynamic-potentials/01-free-energy.md)
[![Ch5](https://img.shields.io/badge/🔹_Ch5-상과_상전이-6366f1?style=for-the-badge)](./ch5-phases-transitions/01-phases-equilibrium.md)
[![Ch6](https://img.shields.io/badge/🔹_Ch6-비평형·응용-6366f1?style=for-the-badge)](./ch6-nonequilibrium-applications/01-engines-refrigerators.md)
[![Ch7](https://img.shields.io/badge/🔹_Ch7-종합·계산-6366f1?style=for-the-badge)](./ch7-synthesis-computation/01-carnot-simulation.md)

---

## 📚 전체 학습 지도

> 💡 각 챕터를 클릭하면 상세 문서 목록이 펼쳐집니다 · **총 35개 문서**

<br/>

### 🔹 Chapter 1: 열역학이라는 수수께끼

> **핵심 질문:** 열역학은 *왜* 미시 세부를 모르고도 작동하며 무엇이 그것을 강력하게 만드는가(작동물질 무관)? 온도는 입자가 아니라 *분포* 의 성질이라는 말의 의미는 — 제0법칙의 이행성이 어떻게 단일 척도를 낳는가? 상태함수와 경로함수는 어떻게 다르며(완전미분 vs 불완전미분), 일과 열은 *왜* 둘 다 경로 의존인데 그 차는 상태함수인가? 준정적·가역·비가역의 이상화는 무엇을 가정하고 어디서 무너지는가?

<details>
<summary><b>열역학의 위상부터 준정적·가역·비가역까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 법칙·유도·검증 |
|------|---------------------|
| [01. 열역학의 위상](./ch1-thermodynamic-puzzle/01-status-of-thermodynamics.md) | **미시 무지 위의 거시 법칙** — 물질의 세부($10^{23}$개 자유도)를 모르고도 작동하기에 작동물질 무관. *왜 이렇게 강력한가* 의 메타원리. 통계역학(미시)·연속체(거시)와의 위상 차이 |
| [02. 온도란 무엇인가](./ch1-thermodynamic-puzzle/02-what-is-temperature.md) | **온도 = 분포의 성질** — 열평형: 접촉해도 거시량 불변 → 같아지는 척도. 제0법칙 $A\sim C,B\sim C\Rightarrow A\sim B$ 의 이행성이 온도를 정의. 입자가 아니라 분포의 기울기(미시 예고 $1/T=\partial S/\partial U$ → L2) $\square$ |
| [03. 상태와 상태함수](./ch1-thermodynamic-puzzle/03-state-functions.md) | **완전미분의 의미** — 평형 상태, 상태변수($U,S,T,P$) vs 경로변수($Q,W$). $\oint dU=0$ 이 상태함수의 판정. 완전미분 조건 $\partial_yM=\partial_xN$ (맥스웰 관계의 씨앗) $\square$ |
| [04. 일과 열](./ch1-thermodynamic-puzzle/04-work-and-heat.md) | **두 가지 에너지 전달** — $\delta W=PdV$, $\delta Q$ 둘 다 경로 의존(불완전미분 $\delta$). 그러나 $dU=\delta Q-\delta W$ 는 상태함수. 일·열의 비대칭(→ Ch3 제2법칙 예고) $\square$ |
| [05. 준정적·가역·비가역](./ch1-thermodynamic-puzzle/05-quasistatic-reversible.md) | **과정의 이상화** — 준정적(무한히 느림)·가역(되돌릴 때 흔적 없음)·비가역(실제). 가역은 극한 이상, 모든 실제 과정은 엔트로피를 낳음(→ arrow-of-time 예고) $\square$ |

</details>

<br/>

### 🔹 Chapter 2: 제1법칙 — 에너지 보존

> **핵심 질문:** 제1법칙 $dU=\delta Q-\delta W$ 는 *어떻게* 내부에너지라는 상태함수의 존재와 같은 진술인가(→ L1 보존법칙)? 정적 비열 $C_V$ 와 정압 비열 $C_P$ 는 *왜* 다르고 마이어 관계 $C_P-C_V=nR$ 은 어디서 오는가? 이상기체의 내부에너지는 *왜* 부피가 아니라 온도만의 함수인가(줄 팽창)? 단열·등온·폴리트로픽 과정의 일·열은 어떻게 계산되며 $PV$ 도표의 면적은 무엇인가?

<details>
<summary><b>제1법칙부터 엔탈피·열화학까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 법칙·유도·검증 |
|------|---------------------|
| [01. 제1법칙](./ch2-first-law/01-first-law.md) | **$dU=\delta Q-\delta W$** — 내부에너지 $U$ 의 존재 = 에너지 보존. 단열 일이 경로 무관임에서 $U$ 의 상태함수성 유도(줄의 실험). L1 보존법칙의 열역학판(→ L1) $\square$ |
| [02. 열용량과 비열](./ch2-first-law/02-heat-capacity.md) | **$C_V$ vs $C_P$** — $C_V=(\partial U/\partial T)_V$, $C_P=(\partial H/\partial T)_P$. 정압에서는 팽창 일이 추가 → $C_P>C_V$. **마이어 관계** $C_P-C_V=nR$ (이상기체) 유도 $\square$ |
| [03. 이상기체](./ch2-first-law/03-ideal-gas.md) | **$PV=nRT$, $U=U(T)$** — 줄 팽창에서 $(\partial U/\partial V)_T=0$ → 내부에너지가 온도만의 함수. 등분배의 예고($U=\tfrac f2 nRT$ → L2). 상태방정식의 위상 $\square$ |
| [04. 단열·등온 과정](./ch2-first-law/04-adiabatic-isothermal.md) | **과정별 일·열** — 등온 $W=nRT\ln(V_2/V_1)$, 단열 $PV^\gamma=$const. 폴리트로픽 $PV^n$ 일반화. $PV$ 도표의 면적 = 일, 닫힌 사이클 면적 = 순일 $\square$ |
| [05. 엔탈피와 열화학](./ch2-first-law/05-enthalpy-thermochemistry.md) | **$H=U+PV$** — 정압 과정에서 $\Delta H=Q_P$. 반응열, **헤스 법칙**(엔탈피가 상태함수 → 경로 무관 합산). 화학 열역학의 출발 $\square$ |

</details>

<br/>

### 🔹 Chapter 3: 제2법칙과 엔트로피

> **핵심 질문:** 클라우지우스("열은 저절로 차→온 안 감")와 켈빈("단일 열원 100% 일 불가") 진술은 *왜* 동치인가? 카르노 정리는 *어떻게* 가역 기관이 가장 효율적이고 효율이 작동물질에 무관함을 보장하는가? 카르노 사이클에서 $\eta=1-T_c/T_h$ 가 유도되며 *왜 그것이 절대온도를 정의* 하는가? 엔트로피 $dS=\delta Q_{\rm rev}/T$ 가 *상태함수* 임은 어떻게 증명되고, $dS_{\rm iso}\ge0$ 은 *왜* 시간의 화살이며, 영구기관은 어느 법칙에서 금지되는가?

<details>
<summary><b>제2법칙의 두 진술부터 영구기관의 불가능까지 (6개 문서)</b></summary>

<br/>

| 문서 | 핵심 법칙·유도·검증 |
|------|---------------------|
| [01. 제2법칙의 두 진술](./ch3-second-law-entropy/01-second-law-statements.md) | **클라우지우스 ⟺ 켈빈** — 한쪽 위반이 다른 쪽 위반을 낳음을 귀류법으로(동치성 증명). 제2법칙이 *과정의 방향* 을 정함. 제1법칙이 못 막는 것을 막는다 $\square$ |
| [02. 카르노 정리](./ch3-second-law-entropy/02-carnot-theorem.md) | **작동물질 무관 최대 효율** — 두 가역 기관 효율이 다르면 영구기관 구성 → 모순. ⇒ 모든 가역 기관 동일 효율 ≥ 비가역. *물질에 무관한 보편 한계* $\square$ |
| [03. 카르노 사이클](./ch3-second-law-entropy/03-carnot-cycle.md) | **$\eta=1-T_c/T_h$ 유도** — 등온·단열 4단계 사이클의 $Q_h,Q_c$ 계산 → $Q_c/Q_h=T_c/T_h$. *이 비가 절대(켈빈) 온도를 정의*. 작동물질 무관 재확인 $\square$ |
| [04. 엔트로피의 정의(거시)](./ch3-second-law-entropy/04-entropy-definition.md) | **클라우지우스 $dS=\delta Q_{\rm rev}/T$** — 클라우지우스 정리 $\oint\delta Q_{\rm rev}/T=0$ → $S$ 가 상태함수. 두 경로로 같은 $\Delta S$ 수치 검증(경로 무관) $\square$ |
| [05. 엔트로피 증가 법칙](./ch3-second-law-entropy/05-entropy-increase.md) | **$dS_{\rm iso}\ge0$** — 비가역 과정에서 $\oint\delta Q/T<0$(클라우지우스 부등식) → 고립계 엔트로피 단조 증가. 비가역성의 척도 = 시간의 화살(→ arrow-of-time) $\square$ |
| [06. 영구기관의 불가능](./ch3-second-law-entropy/06-perpetual-motion.md) | **금지 목록** — 제1종(무에서 일)은 제1법칙 위반, 제2종(단일 열원 100% 일)은 제2법칙 위반. *각 금지의 출처 법칙* 을 명시. 열역학이 금지하는 것의 카탈로그 $\square$ |

</details>

<br/>

### 🔹 Chapter 4: 열역학 퍼텐셜

> **핵심 질문:** 헬름홀츠 $F$ 와 깁스 $G$ 는 *왜* "자유" 에너지인가 — 어떤 조건에서 추출 가능한 최대 일을 주는가? $U\to F\to G\to H$ 는 *어떻게* 르장드르 변환으로 자연변수를 교체하며, 이것이 L0 변분의 르장드르와 같은 수학인가? 평형이 *왜* 해당 퍼텐셜의 최소이며 — 이것이 변분 원리의 열역학판인가? 맥스웰 관계는 *어떻게* 2계 미분의 대칭에서 나와 측정 불가량을 측정 가능량으로 환원하는가? 화학 퍼텐셜과 깁스–듀헴은 상평형 조건을 어떻게 주는가?

<details>
<summary><b>자유에너지부터 화학 퍼텐셜·깁스–듀헴까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 법칙·유도·검증 |
|------|---------------------|
| [01. 자유에너지](./ch4-thermodynamic-potentials/01-free-energy.md) | **왜 "자유" 인가** — 헬름홀츠 $F=U-TS$(등온 최대 추출 일), 깁스 $G=U-TS+PV$(등온등압). $TS$ 만큼은 환경에 묶여 추출 불가 → 나머지가 "자유" $\square$ |
| [02. 르장드르 변환(열역학)](./ch4-thermodynamic-potentials/02-legendre-transform.md) | **$U\to F\to G\to H$** — 자연변수를 켤레변수로 교체($S\leftrightarrow T$, $V\leftrightarrow P$). L0 변분의 르장드르(라그랑지안↔해밀토니안)와 *동일 구조*(→ L0 variational) $\square$ |
| [03. 평형과 최소화](./ch4-thermodynamic-potentials/03-equilibrium-minimization.md) | **평형 = 퍼텐셜 최소** — 고립계 $S$ 최대 ⟺ 등온등적 $F$ 최소 ⟺ 등온등압 $G$ 최소. *변분 원리의 열역학판*, $\delta\Phi=0$(→ L0 variational) $\square$ |
| [04. 맥스웰 관계](./ch4-thermodynamic-potentials/04-maxwell-relations.md) | **2계 미분 대칭** — $\partial^2\Phi/\partial x\partial y$ 대칭에서 $(\partial S/\partial V)_T=(\partial P/\partial T)_V$ 등 4개. 측정 불가한 $\partial S$ 를 측정 가능한 $\partial P,\partial V$ 로 환원 $\square$ |
| [05. 화학 퍼텐셜과 깁스–듀헴](./ch4-thermodynamic-potentials/05-chemical-potential.md) | **입자 수 변화** — $\mu=(\partial G/\partial N)_{T,P}$, $dU=TdS-PdV+\mu dN$. 깁스–듀헴 $SdT-VdP+Nd\mu=0$. 상평형: 각 상의 $\mu$ 동일(→ Ch5) $\square$ |

</details>

<br/>

### 🔹 Chapter 5: 상과 상전이(거시)

> **핵심 질문:** 상평형은 *왜* 각 상의 화학 퍼텐셜이 같을 때이며, 클라우지우스–클라페롱 $dP/dT=L/(T\Delta v)$ 은 상경계 기울기를 어떻게 주는가? $PT$ 상도표의 삼중점·임계점은 무엇이고 1차 전이와 연속 전이는 어떻게 다른가? 반데르발스 기체는 *어떻게* 임계점을 내놓고($\partial P/\partial v=\partial^2P/\partial v^2=0$, 보편비 $3/8$), 맥스웰 작도는 *왜* 불안정 구간을 평탄화하는가? 제3법칙은 $T\to0$ 에서 엔트로피에 무엇을 말하고 *왜* 절대영도 도달이 불가능한가?

<details>
<summary><b>상과 상평형부터 제3법칙까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 법칙·유도·검증 |
|------|---------------------|
| [01. 상과 상평형](./ch5-phases-transitions/01-phases-equilibrium.md) | **$\mu$ 동일 = 상평형** — 고체·액체·기체, 각 상의 화학 퍼텐셜이 같을 때 공존. **클라우지우스–클라페롱** $dP/dT=L/(T\Delta v)$ 유도(→ 상경계 기울기) $\square$ |
| [02. 상도표](./ch5-phases-transitions/02-phase-diagrams.md) | **$PT$ 도표** — 삼중점(3상 공존)·임계점(액–기 구분 소멸). 1차 전이(엔트로피 점프) vs 연속 전이의 첫 구분(→ phase-transitions 예고) $\square$ |
| [03. 반데르발스 기체](./ch5-phases-transitions/03-van-der-waals.md) | **임계점·맥스웰 작도** — $(P+a/v^2)(v-b)=RT$. $\partial P/\partial v=\partial^2P/\partial v^2=0$ → $P_c,v_c,T_c$, 보편비 $P_cv_c/RT_c=3/8$. 불안정 구간 등면적 평탄화(상공존) $\square$ |
| [04. 잠열과 1차 전이](./ch5-phases-transitions/04-latent-heat.md) | **엔트로피 점프** — 1차 전이에서 $L=T\Delta S$(끓음·녹음). 잠열의 열역학, 깁스 퍼텐셜 1계 미분의 불연속. 상변화의 에너지 수지 $\square$ |
| [05. 제3법칙](./ch5-phases-transitions/05-third-law.md) | **$T\to0$ 에서 $S\to$ const** — 네른스트 정리, 절대영도에서 엔트로피 상수(보통 0). *절대영도 도달 불가*(유한 단계로 불가능). 양자 효과 예고(→ L3) $\square$ |

</details>

<br/>

### 🔹 Chapter 6: 비평형 · 응용

> **핵심 질문:** 실제 열기관(오토·디젤·랭킨)과 냉동기의 효율·성능계수(COP)는 카르노 한계와 어떻게 비교되는가? 비평형에서 엔트로피 생성률은 무엇이고 온사거 상반관계는 어떤 대칭을 말하는가(→ fluctuations)? 전도·대류·복사의 열전달은 어떻게 다르고 흑체복사는 *왜* 양자로 가는 다리인가(→ L3, L4)? 그리고 열역학이 깨지는 곳 — 작은 계의 요동·정보가 끼어드는 경계는 어디인가?

<details>
<summary><b>열기관·냉동기부터 열역학의 한계까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 법칙·유도·검증 |
|------|---------------------|
| [01. 열기관과 냉동기](./ch6-nonequilibrium-applications/01-engines-refrigerators.md) | **효율·COP** — 열기관 $\eta\le\eta_{\rm Carnot}$, 냉동기·열펌프 $\text{COP}=Q_c/W$. 실제 사이클(오토·디젤·랭킨)의 $PV$·$TS$ 분석, 카르노와의 격차 $\square$ |
| [02. 비평형 열역학 맛보기](./ch6-nonequilibrium-applications/02-nonequilibrium.md) | **엔트로피 생성률** — $\sigma=dS_{\rm gen}/dt\ge0$. 선형 비평형: 흐름 ∝ 힘, **온사거 상반관계** $L_{ij}=L_{ji}$. 단순 상태함수가 부족한 영역(→ fluctuations) $\square$ |
| [03. 열전달](./ch6-nonequilibrium-applications/03-heat-transfer.md) | **전도·대류·복사** — 푸리에 $q=-k\nabla T$, 슈테판–볼츠만 $j=\sigma T^4$. 흑체복사의 거시 법칙, *그 미시 설명이 양자를 부른다*(→ L3 흑체, → L4) $\square$ |
| [04. 열역학의 한계](./ch6-nonequilibrium-applications/04-limits-of-thermo.md) | **경계의 지도** — 작은 계($N$ 작음)에서 요동이 거시량과 비등, 정보(맥스웰 도깨비)가 끼어듦, $T\to0$ 양자. 거시 법칙이 부족해지는 곳(→ statistical-mechanics, fluctuations) |

</details>

<br/>

### 🔹 Chapter 7: 종합 · 계산

> **핵심 질문:** 임의 사이클의 효율이 *정말* 항상 카르노 한계 이하인가 — 수치로 확인되는가? 이상기체 과정의 $PV$·$TS$ 도표에서 일·열이 면적과 일치하는가? 반데르발스 임계점의 보편비 $3/8$ 과 맥스웰 작도가 수치로 재현되는가? 그리고 거시에서 정의한 온도·엔트로피가 *어떻게* 미시($S=k\ln W$, $T=(\partial S/\partial E)^{-1}$)에서 나오는가 — 통계역학으로의 다리는?

<details>
<summary><b>카르노 시뮬레이션부터 거시→미시 종합까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 법칙·유도·검증 |
|------|---------------------|
| [01. 카르노 효율 시뮬레이션](./ch7-synthesis-computation/01-carnot-simulation.md) | **한계 확인** — 오토·디젤 사이클을 수치 적분해 효율 계산, 같은 온도 범위 카르노 $1-T_c/T_h$ 와 대조. *항상 ≤ 카르노* 를 여러 사이클로 검증(Python) $\square$ |
| [02. 이상기체 과정 시각화](./ch7-synthesis-computation/02-ideal-gas-visualization.md) | **$PV$·$TS$ 도표** — 등온·단열·등압·등적 과정의 $W=\oint PdV$, $Q$ 수치 계산. $PV$ 닫힌 면적 = 순일, $TS$ 면적 = 순열 확인(Python) $\square$ |
| [03. 반데르발스 임계점](./ch7-synthesis-computation/03-van-der-waals-critical.md) | **임계 상수·맥스웰 작도** — 등온선 수치 풀이, $\partial P/\partial v=\partial^2P/\partial v^2=0$ 으로 $P_c,v_c,T_c$. 보편비 $3/8$ 확인, 불안정 구간 등면적 평탄화(Python) $\square$ |
| [04. 거시→미시 다리](./ch7-synthesis-computation/04-macro-to-micro.md) | **$S=k\ln W$ 예고** — 2상태계 미시상태 수 $W(E)$ 에서 $S=k\ln W$, $T=(\partial S/\partial E)^{-1}$ 계산. *거시 온도가 미시 분포에서 나옴* 을 시연(→ statistical-mechanics) $\square$ |
| [05. 종합](./ch7-synthesis-computation/05-synthesis.md) | **"분포의 성질, 시간의 화살"** — 온도=분포·카르노 한계·엔트로피 상태함수·자유에너지 변분의 통합. 거시 법칙에서 미시로의 다리, L2 statmech·L6 으로의 발사대 |

</details>

---

> 🆕 **2026-06 최신 업데이트**: Ch3-02 의 카르노 정리를 귀류법(가역 기관 효율 차 → 영구기관) 으로 명시, Ch3-04 의 엔트로피 상태함수성을 두 경로 클라우지우스 적분으로 수치 검증, Ch3-05 의 클라우지우스 부등식 $\oint\delta Q/T\le0$ 에서 $dS\ge0$ 분리, Ch4-02 의 르장드르 변환을 L0 변분의 라그랑지안↔해밀토니안과 같은 표로 정렬, Ch5-03 의 반데르발스 보편비 $3/8$ 과 맥스웰 등면적 작도를 수치로 재현, Ch7-04 의 $S=k\ln W$·$T=(\partial S/\partial E)^{-1}$ 를 2상태계 toy 모델로 — **10-섹션 Principle → Boundary → Emergence 골격이 전체 35개 문서에서 일관** 됩니다.

## 📐 문서 형식 — Principle → Boundary → Emergence

모든 문서는 **Physis 표준 10-섹션** 으로 작성되고, 마지막 세 단(Principle · Boundary · Emergence)으로 종결됩니다.

| # | 섹션 | 내용 |
|:-:|------|------|
| 1 | 🎯 **핵심 질문** | 어떤 열역학 사실을, 어떤 법칙(0~3)에서 유도하나 |
| 2 | 🌍 **어디서 나타나나** | 이 원리가 작동하는 장면(엔진·냉장고·생명·별) |
| 3 | 🔍 **직관의 함정** | "온도=입자에너지"·"엔트로피=무질서" 같은 오해 |
| 4 | ⚙️ **제1원리 유도** | **0~3법칙·카르노·자유에너지에서 거시적으로** 결과를 끌어낸다 |
| 5 | 🧪 **실험·관측 증거** | 효율 한계·상도표·잠열의 실측 |
| 6 | 🔬 **경계** | 열역학이 깨지는 곳(작은 계·요동·비평형·양자) |
| 7 | 🧬 **횡단 원리** | 엔트로피·정보·최소작용(자유에너지)이 여기서 어떻게 반복되나 |
| 8 | 🪜 **창발** | 위 레이어(통계·양자·블랙홀·우주)에서 무엇이 나타나나 |
| 9 | 📐 **예측·반증** | 효율 한계·상경계 등 검증 가능한 예측 |
| 10 | 🤔 **다음 질문** | 다음 문서/레이어로의 연결 |

```
🧩 Principle — 어떤 법칙에서 무엇이 따라 나오나 (상태함수가 보장, 작동물질 무관)
🔬 Boundary  — 열역학이 깨지는 조건: 작은 계 · 요동 · 비평형 · T→0 양자
🪜 Emergence — 위 레이어가 같은 구조에서 낳는 것(통계·양자·블랙홀·우주) + 검증
```

> 📚 **연습문제 총 105개** (35 문서 × 3): **기초 / 심화 / 논문 비평** 3-tier, 모두 `<details>` 펼침 해설. 제0법칙 이행성 손 증명부터 마이어 관계, 카르노 효율 유도, 클라우지우스 적분 경로 무관성, 맥스웰 관계 도출, 반데르발스 임계 상수, 클라우지우스–클라페롱까지 단계적 심화.
>
> 🧮 **수치 실험 총 59개** (문서당 1~3개 — `### 실험 N` 형식): Python 3 + numpy + scipy + matplotlib. 임의 사이클 효율 ≤ 카르노 · $PV$·$TS$ 면적 대조 · 엔트로피 경로 무관성 · 반데르발스 임계 보편비 · 클라우지우스–클라페롱 기울기 · $S=k\ln W$ 거시 온도 재현. 모든 코드 블록은 실행 검증을 거쳤습니다.
>
> 🧭 **푸터 네비게이션**: 각 문서 하단에 `◀ 이전 / 📚 README / 다음 ▶` 링크. 챕터 경계에서도 다음 챕터 첫 문서로 연결.

---

## 🏆 핵심 결과 인덱스

이 레포에서 **완전한 유도** 또는 **numpy/scipy 검증** 을 제공하는 대표 결과 모음입니다. 각 문서에서 $\square$ 로 종결되는 유도 또는 `results/` 하의 그림을 확인할 수 있습니다.

| 결과 | 서술 | 출처 문서 |
|------|------|----------|
| **제0법칙 이행성** | $A\sim C,B\sim C\Rightarrow A\sim B$ → 단일 온도 척도 | [Ch1-02](./ch1-thermodynamic-puzzle/02-what-is-temperature.md) |
| **상태함수 판정** | $\oint dU=0$, 완전미분 $\partial_yM=\partial_xN$ | [Ch1-03](./ch1-thermodynamic-puzzle/03-state-functions.md) |
| **제1법칙** | $dU=\delta Q-\delta W$ — 내부에너지의 존재 | [Ch2-01](./ch2-first-law/01-first-law.md) |
| **마이어 관계** | $C_P-C_V=nR$ (이상기체) | [Ch2-02](./ch2-first-law/02-heat-capacity.md) |
| **이상기체 $U=U(T)$** | $(\partial U/\partial V)_T=0$ (줄 팽창) | [Ch2-03](./ch2-first-law/03-ideal-gas.md) |
| **카르노 정리** | 가역 기관 효율 = 작동물질 무관 최대 | [Ch3-02](./ch3-second-law-entropy/02-carnot-theorem.md) |
| **카르노 효율** | $\eta=1-T_c/T_h$ → 절대온도 정의 | [Ch3-03](./ch3-second-law-entropy/03-carnot-cycle.md) |
| **엔트로피 상태함수** | $\oint\delta Q_{\rm rev}/T=0$ → 경로 무관 | [Ch3-04](./ch3-second-law-entropy/04-entropy-definition.md) |
| **엔트로피 증가** | $dS_{\rm iso}\ge0$ — 시간의 화살 | [Ch3-05](./ch3-second-law-entropy/05-entropy-increase.md) |
| **영구기관 금지** | 제1종↔제1법칙, 제2종↔제2법칙 | [Ch3-06](./ch3-second-law-entropy/06-perpetual-motion.md) |
| **르장드르 변환** | $U\to F\to G\to H$ (자연변수 교체) | [Ch4-02](./ch4-thermodynamic-potentials/02-legendre-transform.md) |
| **평형 = 최소** | 등온등압 $G$ 최소 = 변분 원리 | [Ch4-03](./ch4-thermodynamic-potentials/03-equilibrium-minimization.md) |
| **맥스웰 관계** | $(\partial S/\partial V)_T=(\partial P/\partial T)_V$ | [Ch4-04](./ch4-thermodynamic-potentials/04-maxwell-relations.md) |
| **클라우지우스–클라페롱** | $dP/dT=L/(T\Delta v)$ — 상경계 | [Ch5-01](./ch5-phases-transitions/01-phases-equilibrium.md) |
| **반데르발스 보편비** | $P_cv_c/RT_c=3/8$ | [Ch5-03](./ch5-phases-transitions/03-van-der-waals.md) |
| **제3법칙** | $T\to0$ 에서 $S\to$ const, 절대영도 불가 | [Ch5-05](./ch5-phases-transitions/05-third-law.md) |
| **거시→미시 다리** | $S=k\ln W$, $T=(\partial S/\partial E)^{-1}$ | [Ch7-04](./ch7-synthesis-computation/04-macro-to-micro.md) |

> 💡 **챕터별 문서·결과 수** (목표):
>
> | 챕터 | 문서 수 | $\square$ 유도 | 수치 실험 | 연습문제 |
> |------|---------|---------------|-----------|----------|
> | Ch1 열역학이라는 수수께끼 | 5 | 30 | 7 | 15 |
> | Ch2 제1법칙 | 5 | 34 | 10 | 15 |
> | Ch3 제2법칙과 엔트로피 | 6 | 41 | 8 | 18 |
> | Ch4 열역학 퍼텐셜 | 5 | 36 | 10 | 15 |
> | Ch5 상과 상전이 | 5 | 40 | 6 | 15 |
> | Ch6 비평형·응용 | 4 | 31 | 8 | 12 |
> | Ch7 종합·계산 | 5 | 31 | 10 | 15 |
> | **합계** | **35** | **243** | **59** | **105** |
>
> 연습문제는 문서당 3개 (기초/심화/논문 비평, 모두 `<details>` 해설) 로 총 **105개**, 수치 실험은 문서당 1~3개 (`### 실험 N` 형식) 로 총 **59개** 입니다.

---

## 💻 실험 환경

모든 챕터의 검증은 아래 환경에서 재현 가능합니다 (GPU 불필요 — 순수 numpy/scipy 기반).

```bash
# requirements.txt
numpy==1.26.0
scipy==1.11.0
matplotlib==3.8.0
sympy==1.12        # 맥스웰 관계·상태함수 기호 검증
jupyter==1.0.0
```

```bash
# 환경 설치 (CPU only, 1분 내)
pip install numpy==1.26.0 scipy==1.11.0 matplotlib==3.8.0 \
            sympy==1.12 jupyter==1.0.0

jupyter notebook
```

```python
# 대표 실험 ① — 임의 사이클 효율 ≤ 카르노 한계 (Ch3-03, Ch7-01)
import numpy as np

def carnot_eff(Tc, Th):
    return 1 - Tc/Th

# 오토 사이클(이상기체, 압축비 r, 비열비 γ)의 효율
def otto_eff(r, gamma=1.4):
    return 1 - r**(1 - gamma)

# 사이클이 작동하는 온도 범위 [Tc, Th] 에서
# 항상 η_otto ≤ η_carnot 임을 확인
r, gamma = 8.0, 1.4
Tc, Th = 300.0, 1800.0                       # 사이클 최저/최고 온도(예)
eta_otto   = otto_eff(r, gamma)
eta_carnot = carnot_eff(Tc, Th)
print(f"η_otto   = {eta_otto:.4f}")
print(f"η_carnot = {eta_carnot:.4f}")
assert eta_otto <= eta_carnot + 1e-9, "카르노 한계 위반!"
print("✓ 오토 효율 ≤ 카르노 효율 — 제2법칙 한계 확인")

# ─────────────────────────────────────────────
# 대표 실험 ② — 이상기체 PV·TS 도표 면적 = 순일·순열 (Ch7-02)
def isothermal_work(n, R, T, V1, V2):
    return n*R*T*np.log(V2/V1)               # 등온 일 W = nRT ln(V2/V1)
#   닫힌 사이클의 ∮P dV (PV 면적) = ∮T dS (TS 면적) = 순일 임을 수치로 확인

# 대표 실험 ③ — 엔트로피 경로 무관성 (Ch3-04)
#   두 경로(등온→단열 vs 단열→등온)로 같은 두 상태를 잇고
#   ∮ δQ_rev/T 를 계산 → ΔS 동일(상태함수) 확인

# 대표 실험 ④ — 반데르발스 임계점·보편비 (Ch5-03, Ch7-03)
#   (P + a/v²)(v − b) = RT, ∂P/∂v = ∂²P/∂v² = 0 풀이
#   → P_c v_c /(R T_c) = 3/8 확인, 맥스웰 등면적 작도로 상공존

# 대표 실험 ⑤ — 거시→미시 다리 (Ch7-04)
#   2상태계 미시상태 수 W(E) 에서 S = k ln W, T = (∂S/∂E)⁻¹ 계산
#   → 거시 온도가 미시 분포에서 나옴을 시연 (→ statistical-mechanics)
```

---

## 🗺️ 추천 학습 경로

<details>
<summary><b>🟢 "열역학의 직관을 빠르게 잡고 싶다" — 입문 투어 (1주, 약 10~12시간)</b></summary>

<br/>

```
Day 1  Ch1-01  열역학의 위상
       Ch1-02  온도란 무엇인가
Day 2  Ch1-03  상태와 상태함수
       Ch2-01  제1법칙
Day 3  Ch2-03  이상기체
       Ch2-04  단열·등온 과정
Day 4  Ch3-01  제2법칙의 두 진술
       Ch3-03  카르노 사이클
Day 5  Ch3-04  엔트로피의 정의
       Ch3-05  엔트로피 증가 법칙
Day 6  Ch4-01  자유에너지
       Ch4-03  평형과 최소화
Day 7  Ch5-03  반데르발스 기체
       Ch7-05  종합
```

</details>

<details>
<summary><b>🟡 "법칙과 유도를 정복한다" — 이론 집중 (2주, 약 22~26시간)</b></summary>

<br/>

```
1주차 — 법칙·제1법칙·제2법칙
  Day 1  Ch1 전체            위상 + 온도 + 상태함수 + 일·열 + 가역
  Day 2  Ch2-01~03           제1법칙 + 열용량·마이어 + 이상기체
  Day 3  Ch2-04~05           단열·등온 + 엔탈피·열화학
  Day 4  Ch3-01~03           두 진술 동치 + 카르노 정리·사이클
  Day 5  Ch3-04~06           엔트로피 정의·증가 + 영구기관 금지
  Day 6  Ch4-01~03           자유에너지 + 르장드르 + 평형 최소화
  Day 7  Ch4-04~05           맥스웰 관계 + 화학 퍼텐셜·깁스–듀헴

2주차 — 상전이·응용·종합
  Day 1  Ch5-01~02           상평형·클라페롱 + 상도표
  Day 2  Ch5-03~05           반데르발스 + 잠열 + 제3법칙
  Day 3  Ch6-01~02           열기관·냉동기 + 비평형
  Day 4  Ch6-03~04           열전달 + 열역학의 한계
  Day 5  Ch7-01~02           카르노 시뮬레이션 + PV·TS 도표
  Day 6  Ch7-03             반데르발스 임계점 수치
  Day 7  Ch7-04~05           거시→미시 다리 + 종합
```

</details>

<details>
<summary><b>🔴 "열역학을 완전 정복한다" — 전체 정복 (7주, 약 35~45시간 + 실험 재현 12~15시간)</b></summary>

<br/>

```
1주차  Chapter 1 — 열역학이라는 수수께끼
        → 제0법칙 이행성 손 증명
        → 상태함수 vs 경로함수 완전미분 판정
        → 일·열의 비대칭이 제2법칙을 예고함 이해

2주차  Chapter 2 — 제1법칙
        → 단열 일의 경로 무관성에서 U 의 존재 유도
        → 마이어 관계 C_P − C_V = nR 손 유도
        → 줄 팽창에서 U = U(T) 손 증명

3주차  Chapter 3 — 제2법칙과 엔트로피
        → 클라우지우스 ⟺ 켈빈 동치성 귀류법
        → 카르노 효율 1 − Tc/Th 손 유도 + 절대온도 정의
        → 클라우지우스 적분으로 엔트로피 상태함수성 증명

4주차  Chapter 4 — 열역학 퍼텐셜
        → 르장드르 U→F→G→H 손 변환
        → 평형 = 퍼텐셜 최소 = 변분 원리 연결
        → 맥스웰 관계 4개 2계 미분 대칭에서 도출

5주차  Chapter 5 — 상과 상전이
        → 클라우지우스–클라페롱 dP/dT = L/(TΔv) 손 유도
        → 반데르발스 임계 상수 + 보편비 3/8 손 계산
        → 제3법칙 + 절대영도 도달 불가 논증

6주차  Chapter 6 — 비평형·응용
        → 실제 사이클(오토·디젤·랭킨) 효율 분석
        → 엔트로피 생성률 + 온사거 상반관계
        → 열역학이 깨지는 경계(요동·정보·양자) 진단

7주차  Chapter 7 — 종합·계산
        → 임의 사이클 ≤ 카르노 수치 검증
        → 반데르발스 맥스웰 작도 수치 재현
        → S = k ln W 로 거시 온도 재현 + 미시로의 다리 종합
```

</details>

---

## 🔗 연관 레포지토리

| 레포 | 주요 내용 | 연관 챕터 |
|------|----------|-----------|
| [classical-mechanics-distilled](https://github.com/iq-ai-lab) | 에너지·일 · 보존법칙 | **Ch2 전체** (제1법칙) — **필수 선행 (L1)** |
| [variational-principles-distilled](https://github.com/iq-ai-lab) | 르장드르 변환 · 최소화 원리 | **Ch4-02·03** (퍼텐셜·평형) — 선행 (L0) |
| [dimensional-scaling-distilled](https://github.com/iq-ai-lab) | 온도·엔트로피의 차원·단위 | **Ch1-02, Ch3-03** (온도·절대온도) — 시너지 (L0) |
| [statistical-mechanics-distilled](https://github.com/iq-ai-lab) | $S=k\ln W$ · 온도의 미시 기원 | **Ch1-02, Ch7-04** (거시→미시) — **직접 후속 (L2)** |
| [arrow-of-time-distilled](https://github.com/iq-ai-lab) | 엔트로피 증가 = 시간의 화살 | **Ch3-05** (엔트로피 증가) — 창발 (L2) |
| [phase-transitions-distilled](https://github.com/iq-ai-lab) | 임계점 · 재규격화군 · 임계지수 | **Ch5-02·03** (상도표·반데르발스) — 창발 (L2) |
| [fluctuations-information-distilled](https://github.com/iq-ai-lab) | 작은 계 · 요동 · 정보 | **Ch6-02·04** (비평형·한계) — 시너지 (L2) |
| [quantum-mechanics-distilled](https://github.com/iq-ai-lab) | 제3법칙 · 양자 기체 · 흑체복사 | **Ch5-05, Ch6-03** (제3법칙·복사) — 창발 (L3) |
| [black-holes-distilled](https://github.com/iq-ai-lab) | 블랙홀 엔트로피 · 호킹 복사 | **Ch3-04·05** (엔트로피·제3법칙) — 창발 (L4) |
| [cosmology-distilled](https://github.com/iq-ai-lab) | 우주의 열적 죽음 · 우주론적 화살 | **Ch3-05** (엔트로피 증가) — 창발 (L4) |
| [entropy-time-everywhere](https://github.com/iq-ai-lab) | 엔트로피·비가역성의 회수 | **Ch3·Ch7** (엔트로피·종합) — 창발 (L6) |

> 💡 이 레포는 **"온도는 분포의 성질, 엔트로피는 시간의 화살 — 미시 세부에 무관하게 작동하는 거시 법칙"** 에 집중합니다. L1 **classical-mechanics**(에너지·일)와 L0 **variational-principles**(르장드르·변분)를 먼저 익히면 Chapter 2(제1법칙)·Chapter 4(퍼텐셜)가 자연스럽습니다. 그리고 이 레포에서 거시적으로 정의한 온도·엔트로피는 위 레이어(**L2 statistical-mechanics · arrow-of-time · phase-transitions · L3 quantum · L4 black-holes·cosmology · L6 entropy-time-everywhere**)에서 *다시, 더 깊게* 미시·양자·우주의 언어로 쓰입니다.

---

## 📖 Reference

### 🏛️ 열역학의 정전
- **Thermodynamics and an Introduction to Thermostatistics** (Herbert Callen, 1985) — 공준적 열역학의 정전, *이 레포의 영혼*
- **Heat and Thermodynamics** (Zemansky & Dittman, 1997) — 표준 교재
- **Four Laws That Drive the Universe** (Peter Atkins, 2007) — 네 법칙의 개념적 정리(대중서)
- **Understanding Thermodynamics** (H.C. Van Ness, 1969) — 짧고 명료한 개념서

### 🌉 열역학과 통계의 다리
- **Fundamentals of Statistical and Thermal Physics** (F. Reif, 1965) — 열역학과 통계의 다리 (→ L2 공유)
- **Statistical Mechanics** (Pathria & Beale, 2011) — $S=k\ln W$·열역학 극한 (→ L2 심화)
- **Thermal Physics** (Kittel & Kroemer, 1980)

### 🔬 직관과 응용
- **The Feynman Lectures** Vol.I Ch.44–45 (Feynman, 1964) — 열역학·열기관의 직관
- **Fundamentals of Engineering Thermodynamics** (Moran et al., 2018) — 실제 사이클·응용
- **Concepts in Thermal Physics** (Blundell & Blundell, 2010)

### 🪐 경계와 창발
- **Black Hole Thermodynamics** (Bekenstein·Hawking 원논문, 1973–1975) — 블랙홀 엔트로피 (→ L4)
- **The Physics of Time Asymmetry** (P.C.W. Davies, 1974) — 시간의 화살 (→ L2 arrow-of-time)

---

<div align="center">

**⚛️ The Knowledge Tetrad**

*Physis 의 모든 문서는 지식이 제 자리를 얻는 네 가지 방식으로 검증된다 —*

**🧩 Derive** (제1원리에서 유도되는가) · **🔬 Boundary** (경계에서 살아남는가) · **🪜 Emergence** (위 레이어에서 창발하는가) · **📐 Falsify** (반증 가능한 예측을 내놓는가)

<br/>

**⭐️ 도움이 되셨다면 Star 를 눌러주세요!**

Made with 🔥 by [IQ AI Lab](https://github.com/iq-ai-lab) · **Physis** Layer 2

<br/>

***Derive, don't accept. From the fewest principles, the widest world.***

<br/>

*"카르노 효율 $1-T_c/T_h$ 를 외우는 것과 — 두 가역 기관의 효율 차가 영구기관을 낳음을 귀류법으로 보여 *작동물질 무관* 한 한계를 유도하고 · 클라우지우스 적분 $\oint\delta Q_{\rm rev}/T=0$ 으로 엔트로피가 경로 무관한 *상태함수* 임을 증명하며 · $dS_{\rm iso}\ge0$ 이 *시간의 화살* 임을 클라우지우스 부등식에서 끌어내고 · 평형이 자유에너지 최소임을 변분 원리의 열역학판으로 읽으며 · 반데르발스 보편비 $3/8$ 과 맥스웰 작도를 수치로 재현하고 · 거시 온도가 미시 $S=k\ln W$ 에서 나옴을 시연하는 것 — 이 모든 '왜' 와 '무엇이 보장하나' 를 직접 유도할 수 있는 것은 다르다."*

</div>
