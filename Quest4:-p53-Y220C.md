# Chapter 4: p53 Y220C MR Quest — 변이 단백질 안정화

## 챕터 개요

| 항목 | 내용 |
|---|---|
| 질환 | TP53 Y220C 변이를 가진 고형암 |
| 표적 | p53 DNA-binding domain |
| 변이 | Y220C — Tyr220→Cys220 |
| 학습 목표 | ① mutation-induced pocket ② 변이 단백질 안정화라는 신약개발 전략 ③ 구조 안정화와 기능 회복의 관계 ④ 임상 후보물질과 승인약의 차이 |
| **차별 메커닉** | **Thermal Stability Test** — Temperature Slider + Stabilizer 선택 |
| **차별 카메라** | Static molecular view + Zoom/Fade — Dynamics Scrub 제거 |
| 정답 구조 | **정답 1개 + 부분 정답 1개 + 오답 3개** |
| 핵심 인터랙션 | 서로 다른 p53 접근법을 비교하고 Rezatapopt-like Stabilizer 선택 후 37°C 안정성 재검증 |
| 상대 구현 난이도 | **약 1.1~1.2× Ch1** |
| 참고 PDB | [2J1X](https://www.rcsb.org/structure/2J1X), [2VUK](https://www.rcsb.org/structure/2VUK), [9S9O](https://www.rcsb.org/structure/9S9O) |

### 참고 PDB 용도

| PDB | 구조/상태 | 본 퀘스트에서의 용도 | 구현 우선순위 |
|---|---|---|---|
| **[2J1X](https://www.rcsb.org/structure/2J1X)** | p53 Y220C apo structure | **Stabilizer 결합 전(Before) 기준 구조.** Y220C 치환으로 형성된 mutation-induced surface crevice와 변이 단백질의 불안정성을 설명하는 Level 2의 기본 에셋입니다. | **필수** |
| **[2VUK](https://www.rcsb.org/structure/2VUK)** | p53 Y220C + PhiKan083 | **초기 fragment hit 설명용.** 작은 fragment가 Y220C pocket에 결합할 수 있지만 최적화된 후보보다 안정화 효과가 제한적이라는 `Fragment Hit → Optimization` 개념을 보여주는 보조 구조입니다. | **선택** |
| **[9S9O](https://www.rcsb.org/structure/9S9O)** | p53 Y220C + Rezatapopt | **최적화된 stabilizer 결합(After) 구조.** Rezatapopt-like compound가 Y220C pocket에 결합한 상태를 보여주며, 37°C 재검증과 기능 회복 연출의 핵심 에셋으로 사용합니다. | **필수** |

| 임상 상태 | Rezatapopt는 **investigational / clinical trial ongoing / not approved**로 표시 |

> **임상 상태 주의**
> Rezatapopt는 승인된 치료제가 아니라 임상 개발 중인 investigational drug로 표현합니다.

## 1. Step 0 ➔ Step 1: Macro Zoom (인체 ➔ DNA)

### 시작 화면 (Level 0)
- 인체 아바타의 여러 장기에서 종양 위치를 간단히 점멸합니다.
- TP53 Y220C가 여러 암종에서 나타날 수 있는 변이라는 점을 설명합니다.

### 카메라 전환 연출 (Transition)
- Chapter 1의 Macro Zoom을 재사용합니다.
- 복잡한 Multi-Origin Converge는 제거합니다.
- 대표 종양 하나 → 종양세포 → 핵 → TP53 gene으로 Zoom/Fade합니다.

### 도착 화면 (Level 1)
- TP53 코돈 220을 강조합니다.
- Tyr220 → Cys220 치환을 짧은 pre-baked animation으로 보여줍니다.

---

## 2. Step 1 ➔ Step 2: Structural Transition (Y220C ➔ Mutation-Induced Pocket)

### 시작 화면 (Level 1)
- Tyr220의 큰 aromatic side chain과 Cys220의 작은 side chain을 비교합니다.

### 카메라 전환 연출 (Transition)
- DNA 장면을 Fade-out하고 p53 Y220C DNA-binding domain을 Fade-in합니다.
- 참고 구조:
  - [2J1X — p53 Y220C apo](https://www.rcsb.org/structure/2J1X)  
    → **용도:** Rezatapopt-like stabilizer 결합 전 **Y220C Before 구조**. mutation-induced crevice와 변이 단백질의 불안정성을 보여주는 기본 에셋입니다.
  
### 도착 화면 (Level 2)
- Tyr220→Cys220 치환으로 생긴 **mutation-induced surface crevice**를 highlight합니다.
- 이 pocket을 “정적 X-ray 구조에서는 보이지 않는 cryptic pocket”으로 설명하지 않습니다.
- 단백질 전체에 작은 wobble animation을 적용합니다.
- HUD:
  - `Y220C creates a mutation-induced surface crevice.`
  - `The mutation destabilizes the DNA-binding domain.`

---

## 3. Step 2 ➔ Step 3 & 4: Thermal Stability ➔ Stabilizer 선택

### 시작 화면 (Level 2)
- 플레이어 앞에 20~60°C Temperature Slider를 표시합니다.

### 카메라 전환 연출 (Transition)
- 별도의 Dynamics Scrub이나 MD trajectory는 구현하지 않습니다.
- Slider 값에 따라 wobble, transparency, aggregate particle 정도만 변화시킵니다.

### Thermal Stability 인터랙션
- 온도가 증가할수록 Y220C wobble을 증가시킵니다.
- 37°C에서는 `unstable` 상태를 강조하되 “완전히 녹아 있다”라고 표현하지 않습니다.
- HUD:
  - `Y220C is substantially less stable than wild-type p53 at physiological temperature.`

### 후보물질 라이브러리 카드 구성 (총 5종)

> **구현 원칙:** 오답마다 새로운 물리 시스템을 만들지 않고, 동일한 Snap 판정에 **서로 다른 짧은 결과 VFX와 교육 HUD**만 연결합니다.

| 구분 | 물질명 | 분자 특징 | 도킹 시 MR 연출 및 결과 |
|---|---|---|---|
| **부분 정답** (Fragment Hit) | **PhiKan083-like Weak Fragment** | Y220C mutation-induced pocket에 들어가지만 안정화 효과가 제한적인 초기 fragment | Snap 후 stability bar가 소폭 증가. 잠시 후 ligand가 이탈하는 짧은 animation. HUD: `Useful fragment hit, but stabilization is insufficient.` |
| **정답** (Optimized Stabilizer) | **Rezatapopt-like Stabilizer** | Y220C pocket에 최적화된 mutant-selective stabilizer | Pocket에 Snap → wobble 감소 → stability bar 크게 상승. 37°C에서 안정화 유지. HUD: `Mutant-selective stabilization.` |
| **오답 1** (다른 p53 전략) | **Nutlin-like MDM2 Inhibitor** | p53–MDM2 상호작용을 차단하여 p53 분해 억제를 노리는 전략으로, Y220C의 구조적 불안정성을 직접 교정하지 않음 | p53 quantity icon은 증가하지만 stability bar와 DNA-binding indicator는 회복되지 않음. HUD: `More mutant p53 is not the same as functional p53.` |
| **오답 2** (Covalency만 의존) | **Generic Cys-reactive Warhead** | Cys220과 반응할 가능성만을 노리고 pocket complementarity와 안정화 상호작용이 부족한 가상의 electrophilic compound | Cys220 proximity effect는 나타나지만 wobble이 유지되며 안정성 개선 없음. HUD: `Covalency alone does not guarantee conformational rescue.` |
| **오답 3** (선택성 결여) | **Non-selective Surface Binder** | 변이 포켓에 특이적이지 않고 여러 단백질 표면에 비선택적으로 결합하는 가상 후보 | 주변 단백질에도 binding marker가 동시에 나타나고 toxicity warning 표시. HUD: `A stabilizer must also be selective for the intended target state.` |

참고 구조:
- [2VUK — Y220C + PhiKan083](https://www.rcsb.org/structure/2VUK)  
  → **용도:** 초기 **fragment hit**의 실제 결합 예시. PhiKan083-like 후보가 pocket에 들어가는 것은 가능하지만 최종 최적화 물질과 구분된다는 점을 보여주는 보조 구조입니다. 시간이 부족하면 별도 3D 에셋화하지 않고 설명용으로만 사용합니다.
- [9S9O — Y220C + Rezatapopt](https://www.rcsb.org/structure/9S9O)  
  → **용도:** Rezatapopt-like stabilizer가 Y220C pocket에 결합한 **After 구조**. stabilizer 결합 후 wobble 감소, 37°C 안정성 개선, DNA-binding competence 회복을 표현하는 핵심 에셋입니다.


### 37°C 재검증
- Drug 적용 전/후를 같은 37°C에서 비교합니다.

```text
Before
Y220C
Stability: LOW
Wobble: HIGH

After
Y220C + Rezatapopt-like stabilizer
Stability: IMPROVED
Wobble: LOW
```

### 도착 화면 (Level 3 & 4)
- p53 DNA-binding domain이 안정화된 후 DNA response element 장면으로 Fade합니다.
- functional p53 tetramer가 DNA에 결합하는 짧은 animation을 재생합니다.
- HUD:
  - `DBD stabilization → DNA-binding competence → p53 transcriptional program restoration`
- Rezatapopt가 tetramerization 자체를 새로 생성하는 것처럼 표현하지 않습니다.

---

## 4. Step 4 ➔ Step 5: Spatial Zoom-Out (분자 ➔ 연구실 HUD)

### 시작 화면 (Level 4)
- Rezatapopt-like stabilizer 결합 후 p53 기능 회복이 표시된 상태입니다.

### 카메라 전환 연출 (Transition)
- Chapter 1의 Spatial Zoom-Out을 그대로 재사용합니다.
- 복잡한 Retrospective Zoom-Out은 제거합니다.

### 도착 화면 (Level 5)
- Thermal Stability Before / After 비교
- Y220C pocket과 stabilizer 결합 구조
- DNA-binding function restoration
- 임상 개발 상태를 명확하게 구분하여 표시합니다.

HUD:
- `Investigational Drug`
- `Clinical Trial Ongoing`
- `Not Approved for Clinical Use`

최종 판정:
- `Protein Stabilization Completed`
- `Clinical Development Stage Understood`

### 카메라 설계 요약 표

| 단계 | 시점 레벨 | 카메라 모션 | 주요 시각 요소 |
|---|---|---|---|
| Step 0 ➔ 1 | Macro ➔ Micro | Zoom + Fade | 인체 ➔ 종양세포 ➔ TP53 코돈 220 |
| Step 1 ➔ 2 | Micro ➔ Molecular | Fade + Object Swap | Tyr220→Cys220 ➔ mutation-induced crevice |
| Step 2 ➔ 3&4 | Molecular ➔ Atomic | Static View + Slider | thermal instability ➔ fragment 비교 ➔ stabilizer 결합 |
| Step 4 ➔ 5 | Atomic ➔ Spatial | Spatial Zoom-Out | p53 기능 회복 ➔ 연구실 HUD ➔ 임상 개발 상태 |

---

# 참고 PDB 구현 우선순위 요약

| Chapter | 필수 구현 PDB | 보조 참고 PDB | 핵심 비교 |
|---|---|---|---|
| **Ch2 BCR::ABL1** | **1IEP, 3IK3** | 5MO4 | Imatinib-sensitive 상태 ↔ T315I/Ponatinib 내성 극복 |
| **Ch3 CFTR** | **8EJ1, 8EIQ** | 없음 | F508del Before ↔ Modulator-treated After |
| **Ch4 p53 Y220C** | **2J1X, 9S9O** | 2VUK | Y220C apo Before ↔ Rezatapopt-bound After |

> **개발 권장:** 현재 일정에서는 **필수 구현 PDB 6개(1IEP, 3IK3, 8EJ1, 8EIQ, 2J1X, 9S9O)**만 실제 MR용 3D 에셋으로 제작하고, 5MO4와 2VUK는 설명 또는 참고 자료로 처리하면 개발 부담을 줄일 수 있습니다.