# AI와 함께 만든 3D 작업물

제작: 김보경

기계설계 경험을 바탕으로, AI와 협업해 만든 브라우저 3D 작업물입니다.

| 작업물 | 내용 |
|---|---|
| [1단 평기어 감속기](gearbox/) | 실제 설계 치수(인벌류트 m4, Z12/Z30, 중심거리 84 mm, 6204 베어링)로 모델링. 분해, 단면, 부품별 원리 설명 |
| [휴머노이드 작동 원리](humanoid/) | 실제 휴머노이드 CAD에 부위 클릭 투시, 관절 동작, 요약·구성 부품·작동 원리 설명 |
| [프레스 작동 시연](press/) | 4주식 유압 프레스 모델을 Blender Python 코드로 직접 만들고, 판재가 냄비로 성형되는 과정을 실시간 계산해 보여 줌 |
| [향수 광고 「새벽」](dawn/) | 스크롤하면 카메라가 움직이고 해가 뜨는 가상의 광고. 병·유리·빛을 Blender Python 코드로 만들어 480장으로 렌더링 |

## 사용한 공개 자료

- 로봇 모델: Booster T1 (MuJoCo Menagerie, Apache-2.0)
- 손 모델: Tetheria Aero Hand (MuJoCo Menagerie, Apache-2.0)
- 배터리·관절 부품 형상: Apptronik Apollo (MuJoCo Menagerie, Apache-2.0)
- 프레스 재질 텍스처·조명 환경: Poly Haven (blue_metal_plate, concrete_floor_02, studio_small_08 — CC0)
- 3D 라이브러리: three.js (MIT)

라이선스 원문은 [licenses](licenses/) 폴더에 있습니다. 내부 부품 일부, 감속기 모델, 프레스 모델은 설명을 위해 직접 작성했습니다.
