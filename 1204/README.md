# RUN - 3D Obstacle Run Game

Unity와 C#을 활용하여 제작한 3D 장애물 달리기 게임입니다.

플레이어는 스테이지의 장애물을 피하고 낙하하지 않도록 이동하여 최대한 빠른 시간 안에 목표 지점에 도달해야 합니다.

## 개발 환경

- Game Engine : Unity
- Language : C#
- UI : TextMeshPro (TMP)
- IDE : Visual Studio
- Platform : Windows
- Project Type : 3D Game

## 주요 기능

- 플레이어 이동 및 카메라 추적
- 3D 장애물 및 스테이지 구성
- Collider를 활용한 충돌 및 영역 판정
- 낙하 시 스테이지 재시작
- 목표 지점 도달 시 클리어 판정
- 실시간 플레이 시간 측정
- 클리어 시간 및 최고 기록 표시
- PlayerPrefs를 활용한 최고 기록 저장
- Retry 버튼을 통한 게임 재시작
- 금속 텍스처 및 조명을 활용한 스테이지 연출

## 게임 진행 방식

1. 플레이어가 시작 지점에서 출발합니다.
2. 장애물을 피하며 목표 지점까지 이동합니다.
3. 스테이지 밖으로 떨어지면 게임이 재시작됩니다.
4. 목표 지점에 도달하면 타이머가 정지합니다.
5. 결과 화면에 클리어 시간과 최고 기록이 표시됩니다.
6. Retry 버튼을 통해 다시 도전할 수 있습니다.

## 주요 스크립트

| 파일명 | 역할 |
|---|---|
| `GoalArea.cs` | 목표 지점 도달 및 게임 클리어 판정 |
| `Out.cs` | 플레이어 낙하 감지 및 씬 재시작 |
| `Timer.cs` | 플레이 시간 측정 및 UI 출력 |
| `GameResult.cs` | 결과 화면 관리, 최고 기록 저장 및 재시작 |

## 프로젝트 구조

- `Assets/`
    - `Scenes/` — 게임 씬
    - `Scripts/` — C# 스크립트
        - `GoalArea.cs`
        - `Out.cs`
        - `Timer.cs`
        - `GameResult.cs`
    - `StarterAssets/` — 플레이어 관련 에셋
    - `TextMesh Pro/` — 텍스트 UI 리소스
- `Packages/` — 프로젝트 패키지
- `ProjectSettings/` — 프로젝트 설정

## Troubleshooting

### 스크립트 컴파일 오류

- 문제 : Inspector에 스크립트 속성이 표시되지 않고 컴포넌트를 추가할 수 없는 현상
- 원인 : `Out.cs` 내부의 동일한 클래스 이름 중복 선언
- 해결 : 중복 클래스 제거 및 스크립트 구조 수정

### TextMeshPro 호환 문제

- 문제 : Inspector에서 텍스트 오브젝트를 할당할 수 없는 현상
- 원인 : 기존 `UnityEngine.UI.Text`와 TextMeshPro의 타입 불일치
- 해결 : `TMP_Text`를 사용하도록 기존 스크립트 변경

### 머티리얼 호환 문제

- 문제 : 외부 에셋의 머티리얼이 보라색으로 표시되는 현상
- 원인 : 렌더 파이프라인과 셰이더의 호환성 문제
- 대응 : 프로젝트의 렌더 파이프라인에 맞는 셰이더 적용

## 학습 내용

- Unity GameObject 및 Component 구조
- MonoBehaviour의 Start, Update 생명주기
- OnTriggerEnter를 활용한 이벤트 처리
- Time.deltaTime을 활용한 시간 측정
- SceneManager를 활용한 씬 관리
- PlayerPrefs를 활용한 데이터 저장
- Canvas 및 TextMeshPro UI 구성
- 외부 에셋 활용과 버전 호환성 대응

## Assets & References

- Unity Starter Assets
- Yughues Free Metal Materials
- 게임프로그래밍 강의 자료 — 장애물 런 게임

## About

대학교 게임프로그래밍 수업을 기반으로 제작한 학습용 프로젝트입니다. Unity의 기본적인 게임 제작 과정과 C# 스크립팅, 충돌 판정, UI 및 게임 상태 관리의 이해를 목적으로 제작하였습니다.
