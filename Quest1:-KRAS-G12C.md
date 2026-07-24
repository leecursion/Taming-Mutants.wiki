# KRAS G12C MR Quest: 카메라 스케일 & 화면 전환 프로세스 상세 설계

인체 아바타 시점에서 시작하여 세포, DNA, 단백질, 원자 결합을 거쳐 최종 연구실 대시보드로 돌아오는 연속형 줌 카메라 트랜지션 연출 프로세스

<figure align="center">
  <img src="https://github.com/leecursion/Taming-Mutants/blob/main/figures/KRAS%20G12C%20MR%20Quest%20%EC%B9%B4%EB%A9%94%EB%9D%BC%20%EC%8A%A4%EC%BC%80%EC%9D%BC%20%26%20%ED%99%94%EB%A9%B4%20%EC%A0%84%ED%99%98%20%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4%20%EC%83%81%EC%84%B8%20%EC%84%A4%EA%B3%84.png" alt="Overview" width="80%" style="display: block; margin: 0 auto;">
  <figcaption><i><sub style="font-size: 14px;">[그림 1] KRAS G12C Scenario Overview</sub></i></figcaption>
</figure>


---

## 1. Step 0 ➔ Step 1: Macro Zoom (인체 ➔ DNA)

* **시작 화면 (Level 0):**
  * 플레이어 전면 공중에 실물 크기의 3D 홀로그램 인체 아바타가 부유합니다.
  * 폐(Lung) 영역의 종양 조직이 붉은색 파티클로 점멸합니다.

* **카메라 전환 연출 (Transition):**
  * **속도감 있는 Dolly-In (연속 줌인):** 플레이어 시점이 흉부 암 조직 ➔ 폐세포 ➔ 세포막(Cell Membrane Pass-through) ➔ 세포핵 내부로 수직 강하하듯 거침없이 들어갑니다.
  * **시각 효과 (VFX):** 속도감을 극대화하는 시공간 파티클 워프(Particle Warp) 효과와 함께, 세포막 통과 시 순간적인 화면 블러(Motion Blur) 발생.
  * **SFX (음향):** 공간감 있는 저주파 울림음에서 미시 세계로 진입함에 따라 하이피치(High-pitch) 전자음으로 변환.

* **도착 화면 (Level 1):**
  * 3D DNA 이중나선 사슬이 플레이어의 눈앞을 가득 채우며 전개됩니다 (12번 코돈 위치 점멸).

---

## 2. Step 1 ➔ Step 2: Structural Transition (DNA ➔ 단백질 구조)

* **시작 화면 (Level 1):**
  * DNA 12번 코돈의 염기 교체($GGT \rightarrow TGT$) 및 아미노산 변환($Gly12 \rightarrow Cys12$) 편집 완결.

* **카메라 전환 연출 (Transition):**
  * **Pan & Focus Shift (초점 이동):** 카메라가 DNA 사슬을 따라 위로 스크롤되다가 새로 합성되는 리보솜 단백질 사슬로 초점을 전환합니다.
  * **시각 효과 (VFX):** 아미노산 체인이 실시간으로 입체적으로 꼬이고 접히는 3D Protein Folding(단백질 접힘) 애니메이션이 전개됩니다.
  * 변이가 완료되는 순간, 단백질의 B-factor(유연성) 히트맵이 활성화되며 Switch-II Pocket 루프 영역이 붉은 불꽃처럼 유기적으로 요동칩니다.

* **도착 화면 (Level 2):**
  * 완성된 KRAS G12C 변이 단백질 3D 리본 구조가 공중에 펼쳐지며, 야생형(WT)과 변이형 비교 분석 UI가 측면에 생성됩니다.

---

## 3. Step 2 ➔ Step 3 & 4: Micro Docking Entry (단백질 ➔ 포켓 내부 원자 결합)

* **시작 화면 (Level 2):**
  * 플레이어가 Switch-II Pocket 및 12번 시스테인(Cys12) 잔기 탐색 및 고정(Pin) 완료.

* **카메라 전환 연출 (Transition):**
  * **Micro Zoom-In (단백질 내부 침투):** 카메라가 단백질 외부 리본 표면을 뚫고, Switch-II Pocket 내부의 Cys12 황(S) 원자 전방 $5\text{\AA}$ (옹스트롬) 거리까지 초근접 진입합니다.
  * **시각 효과 (VFX):** 시점이 포켓 내부로 들어오면서 주변 단백질 잔기들이 반투명한 글래스/서리 형태로 바뀌어 답답함을 줄이고 내부 정밀 공간감을 형성합니다.
  * **SFX (음향):** 주변 단백질 유연 진동 소음과 함께 약물을 드래그할 때 자기장 당김 효과음 발생.

### 후보물질 라이브러리 카드 구성 (총 4종)

| 구분 | 물질명 (가칭) | 분자 특징 | 도킹 시도 시 MR 연출 및 결과 |
| :--- | :--- | :--- | :--- |
| **정답 (Correct)** | Compound A<br>*(AMG 510 / Sotorasib 유사체)* | • Switch-II Pocket 최적 피팅 구조<br>• Acrylamide Warhead (반응기) 보유 | • **성공:** Cys12의 황(S) 원자와 섬광 반응 및 공유결합 형성<br>• **친화도:** $-8.3\text{ kcal/mol}$ (녹색)<br>• KRAS OFF 락인(Lock-in) 연출 |
| **오답 1 (Warhead 결여)** | Compound B<br>*(Non-covalent Analog)* | • Compound A와 외형은 비슷함<br>• 공유결합 반응기(Warhead) 없음 | • **실패:** 포켓에는 들어가나 결합이 고정되지 않고 튕겨 나옴<br>• **친화도:** $3.5\text{ kcal/mol}$ (주황색)<br>• *"Cys12 잔기와 공유결합을 형성할 Warhead가 없습니다!"* 경고 |
| **오답 2 (입체 장애)** | Compound C<br>*(Bulky Macrocycle)* | • 분자 크기가 매우 크고 복잡한 형태 | • **실패:** Switch-II Pocket 입구에서 걸려 들어가지 않음<br>• 빨간색 공간 충돌(Steric Clash) 이펙트 발생<br>• *"포켓의 3D 공간 대비 분자 구조가 너무 큽니다!"* |
| **오답 3 (Off-Target)** | Compound D<br>*(EGFR Inhibitor 타깃)* | • 전혀 다른 3D 바인딩 셰이프 | • **실패:** 포켓 부위에 접근 시 자석 반발력처럼 밀려남<br>• **친화도:** $+1.2\text{ kcal/mol}$ (적색)<br>• *"KRAS G12C 결합 부위와 구조적 상충 관계입니다!"* |

* **도착 화면 (Level 3 & 4):**
  * 후보물질(AMG 510)을 Cys12 위치에 도킹시킬 때, 섬광과 함께 공유결합(Covalent Bond)이 형성되며 결합 에너지 Score($-8.3\text{ kcal/mol}$)와 함께 KRAS OFF 불활성화 연출이 나타납니다.

---

## 4. Step 4 ➔ Step 5: Spatial Zoom-Out (분자 내부 ➔ 연구실 HUD 대시보드)

* **시작 화면 (Level 4):**
  * 공유결합 형성 및 단백질 비활성화 완료.

* **카메라 전환 연출 (Transition):**
  * **Spatial Zoom-Out:** 미시 원자 공간에서 거대 분자 ➔ 세포 ➔ 인체를 뚫고 빠른 속도로 후퇴하여 플레이어가 서 있는 실제 MR 연구실 공간으로 회귀합니다.
  * **시각 효과 (VFX):** 시점이 후퇴함과 동시에 실제 방 전체의 벽면과 공중에 대형 3D 커브드 HUD 대시보드 판넬이 펼쳐집니다.

* **도착 화면 (Level 5):**
  * 벽면 HUD 패널에 종양 감소율(Efficacy), 정상세포 생존율(Toxicity), 내성 예측(Resistance) 그래프 및 데이터가 정렬되며 최종 임상 승인 단계로 진입합니다.

---

## 카메라 설계 요약

| 단계 | 시점 레벨 | 카메라 모션 | 주요 시각 요소 |
| :---: | :---: | :---: | :--- |
| **Step 0 ➔ 1** | Macro ➔ Micro | Rapid Dolly-In (강하) | 인체 홀로그램 ➔ 세포막 통과 ➔ DNA 이중나선 |
| **Step 1 ➔ 2** | Micro ➔ Molecular | Pan & Focus Shift | DNA 편집 ➔ 단백질 폴딩(Folding) ➔ B-factor 히트맵 |
| **Step 2 ➔ 3&4** | Molecular ➔ Atomic | Micro Zoom-In (침투) | 포켓 내부 진입 ➔ 공유결합(Covalent Bond) 섬광 |
| **Step 4 ➔ 5** | Atomic ➔ Spatial | Spatial Zoom-Out (후퇴) | 분자 내부 ➔ 공간 회귀 ➔ 3D 커브드 HUD 대시보드 |