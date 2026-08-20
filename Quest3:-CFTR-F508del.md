# Chapter 3: CFTR F508del MR Quest — 단백질 기능 회복


## 챕터 개요

| 항목 | 내용 |
|---|---|
| 질환 | 낭성섬유증(Cystic Fibrosis) |
| 표적 | CFTR chloride channel |
| 변이 | F508del — Phe508 결실 |
| 학습 목표 | ① 모든 약물이 단백질을 억제하는 것은 아님 ② F508del은 folding/trafficking을 저해함 ③ Corrector와 Potentiator가 서로 다른 문제를 해결함 |
| **차별 메커닉** | **2단계 기능 회복(Rescue Sequence)** — Corrector → Potentiator |
| **차별 카메라** | Zoom/Fade 기반 Station 전환 — 실제 Escort 제거 |
| 정답 구조 | **정답 2단계 조합 + 부분 정답 1개 + 오답 2개** |
| 핵심 인터랙션 | 여러 후보 중 Corrector 계열을 구분하고, 최종적으로 Corrector Pair → Ivacaftor-like Potentiator 순서를 완성 |
| 상대 구현 난이도 | **약 1.2~1.3× Ch1** |
| 참고 PDB | [8EJ1](https://www.rcsb.org/structure/8EJ1) → [8EIQ](https://www.rcsb.org/structure/8EIQ) |

### 참고 PDB 용도

| PDB | 구조/상태 | 본 퀘스트에서의 용도 | 구현 우선순위 |
|---|---|---|---|
| **[8EJ1](https://www.rcsb.org/structure/8EJ1)** | F508del CFTR, 치료 전 기준 구조 | **Before 구조.** F508del로 인해 folding/domain assembly와 세포막 도달이 저하된 상태를 보여주는 출발점입니다. NBD1의 F508 주변 및 ICL4/TMD2 계면을 강조하는 Level 2의 기준 에셋으로 사용합니다. | **필수** |
| **[8EIQ](https://www.rcsb.org/structure/8EIQ)** | F508del CFTR + Elexacaftor/Tezacaftor/Ivacaftor | **After/treated 구조.** Corrector와 potentiator가 결합된 치료 상태를 보여주는 구조로, 복잡한 folding/trafficking simulation 대신 `8EJ1 → 8EIQ object swap`을 통해 기능 회복을 시각화합니다. | **필수** |


## 1. Step 0 ➔ Step 1: Macro Zoom (인체 ➔ DNA)

### 시작 화면 (Level 0)
- 인체 아바타의 폐와 땀샘 영역을 점멸합니다.
- 폐 기도에는 점성이 높은 점액을 간단한 shader/VFX로 표시합니다.
- 땀샘 HUD:
  - `CFTR dysfunction → Cl⁻ reabsorption ↓ → Sweat chloride ↑`

### 카메라 전환 연출 (Transition)
- Chapter 1의 Macro Zoom 방식을 재사용합니다.
- 복잡한 Mucus Tunnel Traverse는 제거합니다.
- 폐 → 기도 상피세포 → 핵으로 Zoom/Fade 전환합니다.

### 도착 화면 (Level 1)
- CFTR 유전자와 F508del 위치를 강조합니다.
- `3-base deletion → reading frame preserved → Phe508 loss`를 짧게 표시합니다.

---

## 2. Step 1 ➔ Step 2: Structural Transition (F508del ➔ Folding/Trafficking Failure)

### 시작 화면 (Level 1)
- F508del mutation을 짧은 pre-baked deletion animation으로 표현합니다.
- 실제 co-translational folding simulation은 구현하지 않습니다.

### 카메라 전환 연출 (Transition)
- DNA를 Fade-out하고 F508del CFTR 구조를 Fade-in합니다.
- 참고 구조:
  - [8EJ1 — F508del CFTR](https://www.rcsb.org/structure/8EJ1)  
    → **용도:** F508del CFTR의 **치료 전(Before)** 기준 구조. 불안정한 domain assembly와 낮은 surface trafficking을 설명하는 Level 2의 기본 단백질 에셋으로 사용합니다.


### 도착 화면 (Level 2)
- NBD1의 F508 주변 영역을 강조합니다.
- TMD2의 ICL4 interface를 보조적으로 표시합니다.
- 단백질 전체에 작은 wobble animation을 적용합니다.
- quality-control / ubiquitin icon particle을 주변에 표시합니다.
- HUD:
  - `F508del destabilizes domain assembly.`
  - `Surface CFTR: VERY LOW`
- 실제 ER→proteasome 이동은 구현하지 않습니다.

---

## 3. Step 2 ➔ Step 3 & 4: Corrector ➔ Potentiator

### 시작 화면 (Level 2)
- F508del CFTR 구조가 불안정한 상태로 표시됩니다.

### 카메라 전환 연출 (Transition)
- 기존 Rewind & Escort는 제거합니다.
- Chapter 1의 candidate card + Snap 시스템을 그대로 재사용합니다.

### 후보물질 라이브러리 카드 구성 (총 5종)


| 구분 | 물질명 | 기능 | 도킹 시 MR 연출 및 결과 |
|---|---|---|---|
| **정답 Ⅰ** (주요 Corrector) | **Corrector Pair — Elexacaftor + Tezacaftor-like** | 상보적인 corrector 작용을 통해 F508del CFTR의 folding/domain assembly와 세포막 도달량을 개선 | Card를 CFTR에 드래그하면 Snap → Flash → 8EJ1을 Fade-out하고 8EIQ 기반 treated state를 Fade-in. HUD: `Surface CFTR ↑` |
| **정답 Ⅱ** (Potentiator) | **Ivacaftor-like** | 세포막에 도달한 CFTR의 channel opening을 증가 | Corrector 단계 완료 후 세포막의 CFTR에 Snap하면 gate opening animation + Cl⁻ particle flow 활성화. HUD: `Channel activity ↑` |
| **부분 정답** (초기 Corrector) | **Lumacaftor-like** | F508del CFTR을 rescue하는 corrector 계열이지만 최신 조합 대비 제한적인 회복을 교육적으로 표현 | 구조 wobble이 일부 감소하고 `Surface CFTR: LOW → PARTIAL`로 상승. 다음 단계에서 더 효과적인 corrector 조합이 필요하다는 안내 표시 |
| **오답 1** (경로 차단) | **Proteasome Inhibitor-like** | misfolded protein의 분해 자체를 막으려는 접근 | ubiquitin/degradation icon은 감소하지만 불안정한 CFTR 상태는 유지. ER stress warning particle 표시. HUD: `Blocking disposal does not correct folding.` |
| **오답 2** (표적 불일치) | **KRAS G12C Inhibitor-like** | Chapter 1에서 사용한 mutant KRAS 표적 저해제 계열 | CFTR 주변에서 target match가 발생하지 않고 카드가 원위치로 복귀. HUD: `Right drug class, wrong molecular target.` |

참고 구조:
- [8EIQ — F508del CFTR + Elexacaftor/Tezacaftor/Ivacaftor](https://www.rcsb.org/structure/8EIQ)  
  → **용도:** F508del CFTR의 **modulator 처리 후(After)** 구조. 실제 folding simulation 대신 8EJ1에서 이 구조로 Fade/Object Swap하여 corrector에 의한 구조적 rescue와 potentiator가 작용할 수 있는 치료 상태를 표현합니다.

### 후보 선택 및 순서 오류 처리
- **Ivacaftor-like를 Corrector보다 먼저 선택**하면 별도 후보물질 오답으로 처리하지 않고, 동일 카드의 **순서 오류 상태**를 사용합니다.
- HUD:
  - `Potentiation alone provides insufficient rescue because surface CFTR remains very low.`
- 작은 부분 반응 VFX만 나타낸 후 Corrector 단계로 안내합니다.
- Lumacaftor-like를 선택하면 부분 회복을 보여주되, 최종 클리어에는 Elexacaftor + Tezacaftor-like 조합을 요구합니다.

### 중요 교육 문구
- `Mechanistic learning sequence ≠ clinical dosing sequence`
- 게임의 Corrector → Potentiator 순서는 약리 기전을 이해하기 위한 교육 순서입니다.

### 도착 화면 (Level 3 & 4)
- 세포막에 위치한 CFTR channel이 열리고 Cl⁻ particle이 이동합니다.
- airway surface liquid가 증가하고 점액 material이 묽어집니다.
- cilia animation을 활성화합니다.
- 별도의 ER→Golgi→vesicle escort는 구현하지 않습니다.