# 게임프로그래밍 Unity 실습

## 2026.11.27

이번 시간에는 Unity 개발 환경을 확인하고, 간단한 물리 예제와 캐릭터 이동 예제를 실습하였다.

전체적인 실습 순서는 다음과 같다.

```text
Unity 설치 및 프로젝트 생성
        ↓
Unity 기본 화면 구성 확인
        ↓
RollingBall 간단 예제
        ↓
Rigidbody / Physic Material 실습
        ↓
캐릭터 리소스 Import
        ↓
QueryChanController 스크립트 연결
        ↓
Terrain 제작
        ↓
캐릭터 이동 및 점프 확인
```

---

# 1. Unity 설치 및 기본 환경

Unity Hub를 설치하고 Unity Editor를 설치한 뒤 새로운 3D 프로젝트를 생성한다.

Unity 프로젝트 생성 후 기본 화면은 크게 다음 영역으로 구성된다.

- **Hierarchy** : 현재 Scene에 존재하는 GameObject 관리
- **Scene / Game** : 오브젝트 배치 및 실제 게임 화면 확인
- **Inspector** : 선택한 GameObject의 속성 확인 및 수정
- **Project** : 프로젝트의 Asset 관리
- **Console** : 오류와 로그 확인

강의 자료에서는 Unity Hub에서 `New Project`를 선택하고 3D 프로젝트를 생성하는 과정을 설명한다.

또한 Unity Editor의 기본 화면을 `Hierarchy`, `Scene & Game`, `Inspector`, `Project & Console` 영역으로 구분한다.

---

# 2. RollingBall 프로젝트

Unity의 기본 오브젝트와 물리 기능을 확인하기 위해 RollingBall 예제를 진행하였다.

## 바닥 및 벽 제작

`Cube`를 이용하여 바닥과 벽을 만들었다.

### Floor

```text
Position : 0, 0, 0
Scale    : 10, 0.5, 5
```

### Wall01

```text
Position : -5.3, 4.6, 0
Scale    : 1, 10, 5
```

### Wall02

```text
Position : 5.3, 4.6, 0
```

### Wall03

```text
Position : 0, 4.6, 2
Scale    : 10, 10, 1
```

Cube를 생성한 뒤 이름, Position, Scale 값을 변경하여 게임 공간을 구성하였다. 

---

# 3. Scene View 조작

Unity Scene 화면을 편하게 보기 위한 기본 조작도 확인하였다.

```text
Alt + 드래그
→ 시점 회전

마우스 휠
→ 확대 / 축소

Ctrl + Alt + 드래그
→ 시점 평행 이동

F
→ 선택한 Object에 시점 맞추기
```

Scene View를 조작하면서 오브젝트의 배치 상태를 여러 방향에서 확인할 수 있다.

---

# 4. 경사면 제작

Cube의 Position, Rotation, Scale을 조절하여 여러 개의 경사면을 만들었다.

예를 들어 `Slope01`은 다음과 같이 설정한다.

```text
Position : -1, 8.57, 1
Rotation : 0, 0, -10
Scale    : 8, 0.3, 2
```

이후 `Duplicate`를 이용하여 여러 개의 경사면을 복제하고 위치와 각도를 변경하였다.

이를 통해 공이 위에서 아래로 굴러갈 수 있는 구조를 만들었다.

---

# 5. Ball 생성 및 물리 적용

`Sphere`를 생성한 뒤 이름을 `Ball`로 변경하였다.

```text
Position : -4.4, 9.58, 0.7
Scale    : 0.4, 0.4, 0.4
```

공을 생성한 것만으로는 중력의 영향을 받지 않기 때문에 `Rigidbody` Component를 추가하였다.

```text
Ball
→ Component
→ Physics
→ Rigidbody
```

`Rigidbody`를 추가하면 `Use Gravity`를 통해 중력이 적용되어 공이 아래로 떨어진다.

---

# 6. Physic Material

공이 바닥이나 경사면에 충돌했을 때 튕기도록 `Physic Material`을 생성하였다.

```text
Project
→ Create
→ Physic Material
→ Bounce
```

설정값:

```text
Bounciness : 0.6
```

생성한 `Bounce` Material을 Ball의 `Sphere Collider`에 적용하였다.

이를 통해 단순히 떨어지는 공이 아니라 충돌했을 때 탄성을 가지는 공을 구현하였다.

---

# 7. Material을 이용한 색상 변경

Ball에 사용할 Material을 생성하고 색상을 변경하였다.

```text
Project
→ Create
→ Material
→ Ball
```

이후 Material의 Color를 설정하고 Ball 오브젝트에 적용하였다.

---

# 8. Character Move 프로젝트

다음 실습에서는 캐릭터를 직접 움직이는 예제를 진행하였다.

Unity Package로 제공된 리소스를 프로젝트에 Import하였다.

```text
Assets
→ Import Package
→ Custom Package
→ Chapter4 Terrain.unitypackage
```

이후 Package의 Asset 전체를 Import하였다.

---

# 9. PQchan Missing Script 문제 해결

리소스를 Import한 뒤 기존 PQchan Prefab에 연결되어 있던 Script가 현재 프로젝트에서 정상적으로 연결되지 않아 `Missing Script` 오류가 발생하였다.

강의 자료에서는 새로운 C# Script를 생성하여 이름을 다음과 같이 설정한다.

```text
QueryChanController
```

그리고 해당 Script를 PQchan Prefab에 연결한다.

오늘 실습에서도 다음 오류를 확인하였다.

```text
Error while saving Prefab:
You are trying to save a Prefab with a missing script.
```

해결 과정:

```text
1. PQchan Prefab 열기
2. Missing Script Component 확인
3. 기존 Missing Script 제거
4. QueryChanController Script 생성
5. PQchan에 새로운 Script 연결
6. Prefab 저장
```

이를 통해 오래된 Unity 리소스를 현재 프로젝트에서 사용할 때 발생하는 Script 연결 문제를 해결하였다.

---

# 10. QueryChanController

캐릭터의 이동을 처리하기 위해 `QueryChanController` Script를 사용하였다.

주요 입력:

```csharp
float inputX = Input.GetAxis("Horizontal");
float inputY = Input.GetAxis("Vertical");
```

입력값으로 이동 방향을 생성한다.

```csharp
Vector3 inputDirection =
    new Vector3(inputX, 0, inputY);
```

캐릭터가 움직이는 방향을 바라보도록 한다.

```csharp
transform.LookAt(
    transform.position + inputDirection
);
```

그리고 `CharacterController.Move()`를 이용하여 실제 캐릭터를 이동시킨다.

```csharp
controller.Move(
    direction * Time.deltaTime
);
```

강의 자료에서는 이동 속도 `speed`, 점프 힘 `jumpPower`, `CharacterController`, `Animator` 등을 함께 사용하여 이동과 점프를 구현한다.

---

# 11. Terrain 제작

캐릭터가 이동할 Stage를 만들기 위해 Terrain을 생성하였다.

```text
Hierarchy
→ 3D Object
→ Terrain
```

Terrain 크기:

```text
Width  : 100
Length : 100
```

그리고 Main Camera의 위치와 각도를 변경하여 Terrain 전체를 확인할 수 있도록 설정하였다.

---

# 12. Terrain Texture

Terrain에 Grass Texture를 적용하고 추가로 Sand Texture를 생성하였다.

```text
Terrain
→ Paint Terrain
→ Paint Texture
→ Edit Terrain Layers
→ Create Layer
```

Grass와 Sand를 각각 Terrain Layer로 추가하여 지형에 직접 칠하였다.

Sand를 칠할 때 사용한 예제 설정:

```text
Brush Size : 20
Opacity    : 20
```

`[`와 `]` 키를 이용하여 Brush 크기를 변경할 수도 있다.

---

# 13. Terrain 높이 변경

`Raise or Lower Terrain` 기능을 이용하여 평평한 Terrain에 높낮이를 만들었다.

```text
Terrain
→ Paint Terrain
→ Raise or Lower Terrain
```

Brush Size와 Opacity를 설정한 뒤 Scene을 클릭하여 산이나 언덕 형태의 지형을 만들 수 있다.

---

# 14. 캐릭터 배치 및 이동

완성한 Terrain 위에 PQchan 캐릭터를 배치하였다.

강의 자료의 예시는 다음 위치를 사용한다.

```text
PQchan
Position : 50, 0.2, 50

Main Camera
Position : 50, 2.5, 46
```

Play 실행 후

```text
방향키 → 이동
Space  → 점프
```

를 이용하여 캐릭터가 Terrain 위를 이동하는 것을 확인하였다.

---

# 오늘 배운 핵심

이번 실습을 통해 Unity에서 게임을 구성하는 기본적인 요소를 확인하였다.

### GameObject

Unity Scene에 존재하는 기본 단위이다.

```text
Cube
Sphere
Camera
Light
Character
Terrain
```

등이 모두 GameObject에 해당한다.

### Transform

GameObject의 공간 정보를 관리한다.

```text
Position → 위치
Rotation → 회전
Scale    → 크기
```

### Component

GameObject에 기능을 추가한다.

예:

```text
Rigidbody
→ 물리 및 중력

Collider
→ 충돌

CharacterController
→ 캐릭터 이동

Animator
→ 애니메이션
```

### Material

오브젝트의 색상이나 외형을 설정한다.

### Rigidbody

GameObject가 Unity의 물리 시스템 영향을 받도록 한다.

### Terrain

넓은 게임 지형을 제작하는 기능이다.

Texture를 칠하거나 높낮이를 조절하여 지형을 만들 수 있다.

---

# 오늘 실습 결과

오늘 실습에서는 다음 과정을 진행하였다.

```text
Unity 기본 환경 확인
        ↓
Cube로 게임 공간 제작
        ↓
Sphere + Rigidbody로 물리 실습
        ↓
Physic Material을 이용한 탄성 적용
        ↓
캐릭터 Asset Import
        ↓
Missing Script 오류 해결
        ↓
QueryChanController 연결
        ↓
Terrain 제작 및 Texture 적용
        ↓
캐릭터 배치
        ↓
방향키 이동 및 Space 점프 확인
```

이번 실습을 통해 Unity에서 **오브젝트 배치 → Component 추가 → 물리 적용 → Script 연결 → 캐릭터 조작**으로 이어지는 기본적인 게임 제작 흐름을 학습하였다.

---

## 참고 자료

- 게임프로그래밍01 - Unity 설치하기
- 게임프로그래밍02 - 간단한 예제
- 게임프로그래밍03 - 캐릭터
