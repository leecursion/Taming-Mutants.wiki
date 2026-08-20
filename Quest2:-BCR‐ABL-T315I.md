# Chapter 2: BCR::ABL1 T315I MR Quest — 약물 내성 극복

## 챕터 개요

| 항목 | 내용 |
|---|---|
| 질환 | 만성골수성백혈병(CML) |
| 표적 | BCR::ABL1 융합 티로신 키나아제 |
| 변이 | T315I (gatekeeper mutation, Thr315→Ile315) |
| 학습 목표 | ① 효과적인 표적치료제도 내성이 발생할 수 있음 ② gatekeeper mutation이 약물 결합을 방해하는 구조적 이유 ③ 구조적 재설계를 통한 내성 극복 |
| **차별 메커닉** | **비교 도킹(Compare Docking)** — Imatinib 실패와 Ponatinib 성공을 직접 비교 |
| **차별 카메라** | Chapter 1의 Zoom/Fade 문법 재사용 — 별도 복잡한 카메라 시스템 없음 |
| 정답 구조 | **필수 정답 1개 + 오답 3개 + 보너스 대안 1개** |
| 핵심 인터랙션 | 여러 ATP-site inhibitor의 T315I 반응 비교 → Ponatinib-like 선택 및 도킹 |
| 참고 PDB | [1IEP](https://www.rcsb.org/structure/1IEP), [3IK3](https://www.rcsb.org/structure/3IK3), 보조 설명용 [5MO4](https://www.rcsb.org/structure/5MO4) |

### 참고 PDB 용도

| PDB | 구조/상태 | 본 퀘스트에서의 용도 | 구현 우선순위 |
|---|---|---|---|
| **[1IEP](https://www.rcsb.org/structure/1IEP)** | ABL1 kinase + Imatinib | **내성 발생 전 기준 구조.** Imatinib이 ATP-binding pocket에 정상적으로 결합하는 모습과 Thr315 주변의 기존 결합 환경을 보여주는 데 사용합니다. Step 1→2의 `Imatinib 성공` 장면의 기준 에셋입니다. | **필수** |
| **[3IK3](https://www.rcsb.org/structure/3IK3)** | ABL1 T315I + AP24534(Ponatinib 계열) | **T315I 내성 극복 구조.** Thr315→Ile315 gatekeeper mutation 이후 Ponatinib 계열이 gatekeeper 주변을 우회해 결합하는 구조적 근거를 보여주는 데 사용합니다. Step 2→3&4의 핵심 비교 에셋입니다. | **필수** |
| **[5MO4](https://www.rcsb.org/structure/5MO4)** | ABL1의 ATP-site / myristoyl-site 동시 결합 참고 구조 | **Asciminib 대안 경로 설명용.** ATP-binding pocket과 myristoyl pocket이 서로 다른 위치임을 시각적으로 보여주는 보조 자료입니다. 실제 플레이 가능한 두 번째 도킹 경로로 만들 필요는 없습니다. | **선택** |



## 1. Step 0 ➔ Step 1: Macro Zoom (인체 ➔ 염색체)

### 시작 화면 (Level 0)
- 실물 크기 3D 홀로그램 인체 아바타가 플레이어 전면에 부유합니다.
- 흉골·골반·대퇴골의 골수 영역이 밝게 점멸하며, 혈류에 백혈구 파티클이 과도하게 증가합니다.
- 좌측 HUD에 백혈구 수치가 정상 범위를 넘어 상승하는 그래프를 표시합니다.

### 카메라 전환 연출 (Transition)
- Chapter 1의 빠른 Dolly-In을 재사용합니다.
- 별도 Bloodstream Ride는 구현하지 않고, **Fade + Scale Transition**으로 골수 → 조혈세포 → 세포핵으로 이동합니다.
- 핵 내부에서 9번·22번 염색체가 강조됩니다.
- 두 염색체의 일부가 교환되며 Philadelphia chromosome이 형성되는 짧은 pre-baked animation을 재생합니다.
- BCR::ABL1 fusion이 형성된 뒤, 정상 ABL1의 N-terminal myristoylation 기반 자가억제 조절이 소실되는 점을 HUD로 설명합니다.

### 도착 화면 (Level 1)
- BCR::ABL1 fusion protein의 kinase domain을 플레이어 전면에 표시합니다.
- ATP-binding pocket이 점멸하며 비정상적인 kinase activity를 간단한 phosphorylation particle로 표현합니다.

---

## 2. Step 1 ➔ Step 2: Structural Transition (BCR::ABL1 ➔ Imatinib 결합)

### 시작 화면 (Level 1)
- BCR::ABL1 kinase domain을 3D ribbon 형태로 표시합니다.
- ATP-binding pocket과 Thr315 gatekeeper residue를 각각 강조합니다.
- 참고 구조:
  - [1IEP — ABL1 + Imatinib](https://www.rcsb.org/structure/1IEP)  
    → **용도:** 내성 발생 전 Imatinib 결합의 기준 구조. ATP-binding pocket과 Thr315 주변을 표시하고, `Imatinib이 정상적으로 결합하는 상태`의 MR 에셋으로 사용합니다.
  
### 카메라 전환 연출 (Transition)
- Chapter 1과 동일한 **Micro Zoom-In** 방식으로 ATP-binding pocket에 접근합니다.
- 복잡한 카메라 회전 없이 단백질 자체를 천천히 회전시켜 binding site를 정면에 배치합니다.

### 도착 화면 (Level 2)
- 플레이어 앞에 Imatinib-like 후보물질 카드가 나타납니다.
- 플레이어가 Imatinib을 ATP pocket에 드래그하면 지정된 pose로 Snap됩니다.
- Thr315의 -OH와 Imatinib 사이 상호작용을 점선으로 표시합니다.
- kinase activity particle이 정지합니다.
- HUD:
  - `Treatment response achieved`
  - `Thr315 contributes to inhibitor recognition`

---

## 3. Step 2 ➔ Step 3 & 4: 내성 출현 ➔ Ponatinib으로 극복

### 시작 화면 (Level 2)
- 화면이 짧게 Fade-out됩니다.
- 중앙 HUD에 `18 Months Later`를 표시합니다.
- Thr315 구조를 Ile315로 교체합니다.
- 참고 구조:
  - [3IK3 — ABL1 T315I + AP24534](https://www.rcsb.org/structure/3IK3)  
    → **용도:** T315I gatekeeper mutation 상태에서 Ponatinib 계열 결합을 보여주는 핵심 구조. Imatinib 실패와 Ponatinib 성공을 비교하는 Step 2→3&4의 기준 에셋으로 사용합니다.

### 카메라 전환 연출 (Transition)
- 복잡한 Time-lapse Pull & Re-dive는 제거합니다.
- 기존 ATP pocket 장면에서 **Fade + residue swap**만 사용합니다.
- Ile315 side chain이 커진 부분을 적색으로 강조합니다.
- 기존 Thr315과 Imatinib 사이 점선 상호작용은 사라집니다.


### 후보물질 라이브러리 카드 구성 (총 5종)


| 구분 | 물질명 | 분자 특징 | 도킹 시 MR 연출 및 결과 |
|---|---|---|---|
| **오답 1** (1세대) | **Imatinib-like** | 1세대 ATP 경쟁 저해제. Thr315 인식과 ATP pocket의 기존 형상에 의존 | T315I 구조에 드래그하면 Ile315 주변에 적색 steric clash 표시. 기존 상호작용 점선이 끊기며 Snap되지 않고 복귀. HUD: `T315I disrupts the original binding mode.` |
| **오답 2** (2세대) | **Nilotinib-like** | Imatinib보다 높은 결합력을 갖도록 최적화된 ATP-site inhibitor이나 T315I에는 취약 | pocket 접근 후 gatekeeper 부근에서 적색 collision marker. HUD: `Higher potency does not necessarily overcome a gatekeeper mutation.` |
| **오답 3** (2세대) | **Dasatinib-like** | 다른 binding mode를 사용하는 강력한 ATP-site inhibitor이지만 T315I에는 충분한 활성을 보이지 못함 | ligand가 pocket에 접근하지만 Ile315 인접 영역에서 결합 안정화 실패. HUD: `A different ATP-site inhibitor can still share the same resistance barrier.` |
| **정답** | **Ponatinib-like** | 직선형 ethynyl linker(C≡C)를 이용해 T315I gatekeeper 주변을 회피하도록 설계 | T315I pocket에 Snap. ethynyl linker를 청색으로 highlight. kinase activity particle 정지. HUD: `Structural redesign overcomes gatekeeper resistance.` |


### 도착 화면 (Level 3 & 4)
- Ponatinib-like compound가 T315I pocket에 안착한 상태를 크게 보여줍니다.
- Imatinib / Nilotinib / Dasatinib 실패 결과를 간단한 카드 로그로 누적하고, Ponatinib 성공 구조를 우측에 크게 표시합니다.
- 핵심 교육 문구:
  - `A small structural change in a drug can determine whether resistance is overcome.`

### 보너스 설명 — Asciminib 대안 경로 (생략 가능)
- [5MO4](https://www.rcsb.org/structure/5MO4)는 **ATP site와 myristoyl site의 공간적 차이를 보여주는 보조 참고 구조**로 사용합니다. Asciminib이 ATP pocket을 직접 경쟁하지 않고 다른 결합 부위를 이용한다는 개념을 설명하는 것이 목적입니다.
- Asciminib-like 카드를 구현하는 경우 단백질을 천천히 회전시키고 myristoyl pocket을 금색으로 강조합니다.
- 개발 시간이 부족하면 카드 선택 시 설명 HUD만 표시하고 실제 second-site docking은 생략합니다.
- 별도의 branch, scoring, 병용요법 미니게임은 구현하지 않습니다.

---

## 4. Step 4 ➔ Step 5: Spatial Zoom-Out (분자 ➔ 연구실 HUD)

### 시작 화면 (Level 4)
- T315I 구조에서 Ponatinib-like compound 결합이 완료된 상태입니다.

### 카메라 전환 연출 (Transition)
- Chapter 1의 Spatial Zoom-Out을 그대로 재사용합니다.
- 복잡한 Spiral Zoom-Out은 사용하지 않습니다.
- 분자 → 세포 → 인체 → 연구실 HUD로 단순 후퇴합니다.

### 도착 화면 (Level 5)
- HUD에 다음 비교를 표시합니다.
  - Imatinib: `Sensitive BCR::ABL1 — Effective`
  - Imatinib: `T315I — Resistant`
  - Ponatinib: `T315I — Activity restored`
- 최종 판정:
  - `Resistance Mechanism Understood`
  - `Structural Redesign Completed`