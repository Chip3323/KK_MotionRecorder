# KK Motion Recorder v1.0.0

Koikatu (코이카츠 본편) · CharaStudio 전용 실시간 모션 녹화 및 그룹 제어 플러그인

## 1. 소개

KK Motion Recorder는 Studio에서 마우스로 IK/FK 관절이나 오브젝트의 기즈모(Gizmo)를 조작한 움직임을 실시간으로 기록하고, Timeline에서 재생하고 편집할 수 있는 키프레임과 보간 곡선으로 변환하는 플러그인입니다.

- **Normal**: Timeline을 정지한 상태에서 새로운 움직임을 녹화합니다.
- **Overdub**: 기존 Timeline 애니메이션을 재생하면서 지정한 채널의 움직임을 새로 녹화합니다.
- **Group Controller**: 여러 관절을 하나의 가상 기즈모로 이동·회전하고, 관절별 가중치와 모션 감쇠를 적용합니다.
- **Presets**: 관절 그룹과 제어 설정을 저장해 다른 씬에서도 재사용합니다.
- **Mini Mode**: 작은 창에서 녹화 상태와 주요 조작을 제어합니다.
- **키프레임 최적화**: 미세한 움직임을 제거하고 주요 움직임 및 곡선을 유지하도록 기록 데이터를 단순화합니다.

### v1.0.0 — 제작과 재생의 분리

**Motion Recorder로 만든 신규 애니메이션은 Motion Recorder 없이도 재생할 수 있도록 설계되었습니다.** 모든 위치 및 회전 데이터는 Timeline에 이미 등록된 기본 GO Position (`Timeline/guideObjectPos`)과 GO Rotation (`Timeline/guideObjectRot`) 및 기본 Graph로 기록됩니다. Preserve Curved Paths를 켜도 자체 트랙은 생성하지 않습니다.

씬을 공유받는 사용자는 Motion Recorder를 설치할 필요가 없습니다. 다만 Timeline과 해당 씬 자체에 필요한 캐릭터·의상·맵·기타 모드 등은 여전히 필요합니다. 실제 플러그인 제거 환경의 씬 로드/재생 검증은 아직 완료되지 않았습니다.

## 2. 지원 환경 및 의존성

| 구성 요소 | 필요 여부 | 설명 |
| --- | --- | --- |
| Koikatu (KK) / CharaStudio.exe | 필수 | 코이카츠 본편 Studio용 빌드입니다. 본편 게임 모드 및 캐릭터 메이커에서는 실행되지 않습니다. |
| BepInEx 5 | 필수 | 플러그인 로더 및 설정 저장 기능을 사용합니다. |
| Harmony 2 (`0Harmony.dll`) | 필수 | BepInEx 5 환경의 기본 구성 요소를 사용합니다. 일반적으로 별도 설치하지 않습니다. |
| Timeline (`Timeline.dll`) | 필수 | 키프레임 생성·재생 및 Overdub 연동. 반드시 KK용을 설치해야 합니다. |
| KK HF Patch | 선택 / 권장 | 위 실행 환경을 갖추기 위한 편리한 방법입니다. 이미 필요한 구성 요소가 있다면 재설치할 필요가 없습니다. |

제작자와 씬 재생자의 필요 환경은 다음과 같습니다.

| 구성 요소 | 녹화·변환 / 그룹 조작 | v1.0.0 생성 트랙 재생 |
| --- | --- | --- |
| Koikatu CharaStudio | 필요 | 필요 |
| BepInEx 5 / Harmony | 필요 | Timeline 실행 환경에 따름 |
| KK용 Timeline | 필요 | 필요 |
| KK Motion Recorder | 필요 | 불필요 |
| 기타 모드 | 작업 환경에 따름 | 씬 자체의 의존성에 따름 |

다운로드 및 참고:

- [KK HF Patch — Releases](https://github.com/ManlyMarco/KK-HF_Patch/releases)
- [Timeline — IllusionMods/HSPlugins Releases](https://github.com/IllusionMods/HSPlugins/releases) (Koikatu용 패키지 선택)
- [KK HF Patch 구성 플러그인 목록](https://github.com/ManlyMarco/KK-HF_Patch/blob/master/Plugin%20Readme.md)

KKAPI, KKPE, ABMX, NodeConstraints, StudioNEO 관련 추가 모드 등은 Motion Recorder 자체의 직접 의존성으로 선언되거나 참조되지 않습니다. 단, Timeline 또는 다른 설치된 모드가 요구하는 자체 의존성은 해당 모드의 안내에 따라 설치해야 합니다. HF Patch 전체가 필수인 것은 아닙니다.

Timeline의 플러그인 ID는 `com.joan6694.illusionplugins.timeline`입니다. Motion Recorder는 Timeline 내부 API에도 접근하므로 모든 Timeline 버전 및 수정판과의 호환성을 보장하지 않습니다. 정확한 최소·검증 버전은 아직 확정되지 않았습니다.

Koikatsu Sunshine(KKS), Koikatsu Party 및 기타 게임은 이 릴리스의 검증 대상이 아닙니다. Sunshine용으로 사용하지 마십시오. 1.0.0에서 새롭게 추가된 외부 의존성은 없습니다.

## 3. 설치 방법

1. Koikatu에 BepInEx 5와 KK용 Timeline을 설치합니다. 이미 설치되어 있다면 이 단계는 건너뜁니다.
2. Studio를 완전히 종료합니다.
3. 배포 파일 `KK_MotionRecorder.dll`을 게임 폴더의 `BepInEx/plugins/`에 복사합니다. 이전 버전이 있으면 백업 후 교체하고, 같은 플러그인의 DLL을 여러 폴더에 중복 설치하지 마십시오.
4. `CharaStudio.exe`를 실행합니다.
5. `KK Motion Recorder 1.0.0` 창을 확인합니다. 창이 보이지 않으면 F8을 누릅니다.

설치 예시:

```text
Koikatu/
├── CharaStudio.exe
└── BepInEx/
    ├── core/
    │   ├── BepInEx.dll
    │   └── 0Harmony.dll
    └── plugins/
        ├── Timeline.dll
        └── KK_MotionRecorder.dll
```

위 구조는 예시이며 Timeline은 `plugins` 아래 하위 폴더에 설치되어 있을 수도 있습니다. 일반 사용자는 소스 ZIP, 별도 컴파일 또는 개발 도구가 필요하지 않습니다.

정상 로딩 시 BepInEx 로그에서 다음 메시지를 확인할 수 있습니다.

```text
Motion Recorder 1.0.0 loaded. F8 toggles window.
```

## 4. 빠른 시작 — 첫 모션 녹화

1. Studio에 캐릭터를 불러오고 녹화할 IK 또는 FK 부위를 활성화합니다.
2. Timeline을 열어 정지하고 녹화가 시작될 시점에 커서를 배치합니다. 예: 0초 또는 5초.
3. Motion Recorder의 **Recorder** 탭에서 **Normal**, **Auto**, **30 FPS**를 선택합니다.
4. Studio에서 원하는 관절의 가이드를 선택합니다. 여러 관절을 녹화할 경우 **Add Selected**로 대상을 추가합니다. 목록이 비어 있다면 현재 Studio 선택을 사용합니다.
5. **Arm Recording**을 누릅니다. `ARMED` 상태에서는 아직 시간이 흐르지 않습니다.
6. 녹화 대상의 이동 또는 회전 기즈모를 마우스 왼쪽 버튼으로 클릭하고 움직입니다. 유효한 입력에서 녹화가 시작됩니다.
7. 조작이 끝나면 **F9** 또는 **Stop Recording (F9)**을 눌러 정지합니다. 감쇠나 최종 샘플 처리가 끝나면 `TAKE READY`가 표시됩니다.
8. **Convert to Timeline**을 누릅니다. 기존 채널과 시간 범위가 겹치면 충돌 처리 방식을 선택합니다.
9. Timeline에서 결과를 재생해 확인하고 Studio 씬을 저장합니다.

**Arm Recording은 즉시 녹화 버튼이 아닙니다.** 최초의 유효한 이동/회전 기즈모 입력이 녹화 시작점입니다. Scale(크기 조절)은 지원하지 않습니다.

## 5. 단축키와 상태 표시

| 단축키 | 기능 |
| --- | --- |
| F8 | 플러그인 창 표시/숨기기. 변환 충돌 창이 열려 있다면 변환을 취소하고 Take를 보존합니다. |
| F9 | 녹화 정지 또는 녹화 대기 취소 |
| Esc | 녹화 대기 또는 변환 충돌 창 취소. 진행 중인 그룹 드래그 취소에도 사용됩니다. |

| 상태 | 의미 |
| --- | --- |
| READY | 대상을 선택하고 녹화를 준비할 수 있습니다. |
| ARMED | 최초 유효한 기즈모 입력을 기다립니다. |
| RECORDING | 모션을 기록 중입니다. |
| STOPPING | 감쇠 및 최종 샘플 처리를 진행 중입니다. |
| TAKE READY | 녹화 완료. Timeline 변환 또는 폐기가 가능합니다. |
| CONVERTING | 변환 중 또는 기존 Timeline과의 충돌 해결 대기 중입니다. |

Take는 아직 Timeline으로 변환되지 않은 한 번의 녹화 데이터를 뜻합니다. 녹화 대기부터 Take 변환 또는 폐기까지 일부 설정은 잠깁니다.

## 6. Recorder 탭

### Recording Mode

- **Normal**: Timeline을 정지하고 실제 경과 시간에 따라 움직임을 기록합니다. 결과 키는 기즈모 입력 시점의 Timeline 커서 위치부터 배치됩니다.
- **Overdub**: Timeline을 재생하면서 대상 채널의 기존 애니메이션 평가를 일시적으로 차단하고 새 입력을 녹화합니다. 나머지 지원되는 채널은 기존 애니메이션을 재생합니다. 자세한 조건은 8절을 참고하십시오.

### Recording Targets

- **Add Selected**: 현재 Studio에서 선택한 IK/FK 가이드 또는 캐릭터·오브젝트 루트 가이드를 녹화 목록에 추가합니다.
- **Clear All**: 녹화 대상 목록을 비웁니다. Group Controller의 목록은 변경하지 않습니다.

### Recording Channel

| 옵션 | 설명 |
| --- | --- |
| Auto (기본) | 최초 기즈모 입력에 따라 위치 또는 회전 채널을 자동 결정합니다. 그룹의 Orbit + Rotate는 위치와 회전을 함께 감지합니다. 비활성 채널과 가중치 제어 중 0%인 그룹 채널은 제외합니다. |
| Pos | 위치만 기록합니다. |
| Rot | 회전만 기록합니다. |
| Both | 위치와 회전을 기록합니다. |

Auto는 첫 입력에서 채널을 확정합니다. 녹화 도중 위치와 회전 입력을 자유롭게 번갈아 기록해야 한다면 시작 전에 Both를 선택하십시오. 각 가이드에서 실제 활성화된 채널만 기록할 수 있습니다.

### Sample FPS

30 / 60 / 120 프리셋 또는 Custom(1~120 FPS)을 선택할 수 있습니다. 기본값은 30 FPS입니다. Target FPS는 목표 샘플링 속도이며 Actual은 실제 기록 속도입니다. 게임이 느릴 때 가상의 샘플을 만들어 채우지 않습니다. Overdub의 Actual은 Timeline 시간 기준입니다. 대상이 많거나 프레임이 낮으면 30 FPS부터 사용해 보십시오.

### Advanced Settings

- **Follow IK Guides (기본 ON)**: IK 목표점이 아니라 솔버가 실제로 도달한 뼈 위치를 기준으로 가이드 표시 및 위치 기록을 보정합니다. 기즈모 드래그 동작에도 영향을 주며, 다른 IK 제어 모드와 문제가 있을 경우 OFF로 비교할 수 있습니다.
- **Preserve Curved Paths (기본 ON)**: 곡선 이동을 여러 개의 기본 GO Position 키프레임과 Graph로 근사합니다. 원형·호·폐쇄 경로 등에서 필요한 위치 키를 자동으로 추가하고, 구간별 Graph로 가속·감속·정지를 표현합니다. OFF일 때는 기존의 위치 단순화 방식을 사용합니다. ON/OFF 모두 동일한 기본 GO Position 트랙을 출력하므로, 씬 공유를 위해 이 옵션을 끌 필요가 없습니다. 회전은 두 경우 모두 기본 GO Rotation입니다.

### Conversion Settings

녹화를 종료한 후 Timeline 변환 전에 변경할 수 있습니다.

| 설정 | 기본값 | 설명 |
| --- | ---: | --- |
| Ignore Tiny Motion | 0.002 | 위치 변화의 허용 오차(위치 데이터 단위). 곡선 경로 모드에서는 전체 경로 근사의 최소 허용 오차이기도 합니다. |
| Ignore Tiny Rotation | 1 | 작은 회전 변화의 허용 오차(도). 낮추면 더 작은 회전을 반영합니다. |
| Turn Threshold (%) | 10 | 주요 방향 전환을 감지하는 기준. 1~50%. 낮추면 작은 방향 전환에도 더 민감해집니다. |
| Path Error (%) | 0.5 | 전체 XYZ 위치 범위의 경계상자 대각선 길이 대비 상대 허용 오차. 0 초과~10%. Preserve Curved Paths가 활성화된 Take에서 표시됩니다. |

곡선 경로 보존 시 실제 적용하는 위치 허용 오차는 `max(Ignore Tiny Motion, 전체 XYZ 경계상자 대각선 길이 × Path Error / 100)`입니다. 따라서 Path Error만 낮춰도 Ignore Tiny Motion 값보다 작은 오차까지 강제되지는 않습니다. 기록한 샘플 시각에서 보간 결과를 비교하고 허용 오차를 초과하면 키를 추가합니다. 샘플 사이의 관측되지 않은 움직임까지 재현한다는 의미는 아닙니다.

변환 설정에 표시되는 `Output: Native GO Position / Rotation`은 기본 Timeline 트랙만 생성한다는 뜻입니다. 생성된 키와 Graph는 일반 Timeline UI에서 직접 편집할 수 있습니다.

오차를 너무 낮추면 키와 곡선 데이터가 많아질 수 있습니다. 변환 결과는 원본 샘플을 그대로 복제하는 것이 아니라 근사한 결과입니다. 기본값으로 먼저 변환하고 결과를 확인하십시오. 유의미한 움직임이 없는 채널은 키프레임이 생성되지 않을 수 있습니다.

- **Convert to Timeline**: 녹화 데이터를 최적화하고 Timeline에 반영합니다.
- **Discard Take**: 이번 녹화 데이터를 폐기합니다. 녹화 대상 목록과 기존 Timeline 키는 유지됩니다. 이미 조작한 현재 자세를 자동 복구하는 기능은 아닙니다.

## 7. 동일 채널 재녹화 — Timeline Conflict

변환 시 동일 관절·동일 채널에 기존 애니메이션이 있고, 기존 트랙의 첫 키~마지막 키 범위와 새 녹화 시간 범위가 겹치면 충돌 창이 표시됩니다. 키가 정확히 같은 시각에 없어도 두 범위가 겹치면 충돌할 수 있습니다. 시간 범위가 겹치지 않으면 해당 채널에 대해 묻지 않습니다.

| 선택 | 동작 |
| --- | --- |
| Overwrite | 새 녹화 범위 안의 기존 키를 제거하고 새 키로 교체합니다. 범위 밖 키는 유지합니다. |
| Merge | 기존 키를 유지하며 새 키를 추가합니다. 동일 시각의 키는 새 키가 우선합니다. |
| Discard | 해당 관절의 충돌 채널에 대한 이번 녹화만 반영하지 않습니다. 기존 애니메이션 및 충돌하지 않는 변환 채널은 유지합니다. |
| Apply to All Joints | 현재 선택을 이번 Take의 나머지 충돌 관절에 일괄 적용합니다. 체크하지 않으면 관절별로 선택합니다. |
| Cancel Conversion - Keep Take | 변환을 취소하고 기존 Timeline과 녹화 데이터를 유지합니다. |

예: 기존 트랙이 0~3초이고 새 녹화가 4~6초라면 충돌하지 않습니다. 새 녹화가 2~5초라면 충돌합니다. Overwrite는 2~5초 범위의 기존 키를 교체하고 나머지 키를 유지합니다. 범위 경계의 보간은 결과를 확인하십시오.

모든 충돌 선택이 완료된 후 Timeline에 반영됩니다. 동일 채널을 제어하는 기존 트랙이 여러 개 있으면 먼저 하나로 정리해야 합니다. 움직임이 없는 채널은 Overwrite를 선택해도 기존 키를 지우지 않습니다.

## 8. Overdub — 기존 애니메이션 위에 추가 녹화

예를 들어 기존에 몸통 애니메이션을 만들어 두고, 재생되는 몸통 움직임을 보면서 팔의 움직임을 추가할 때 사용합니다.

1. 기존 Timeline 애니메이션이 있는 씬을 열고 백업합니다.
2. Timeline을 정지한 뒤 원하는 시작 시점에 커서를 배치합니다. 시작점은 Timeline 종료 시간보다 앞이어야 합니다.
3. Recorder에서 **Overdub**을 선택합니다.
4. 한 캐릭터에 속한 녹화 대상을 등록하고 Auto / Pos / Rot / Both를 설정합니다.
5. **Arm Recording**을 누른 다음 해당 기즈모를 클릭합니다. Timeline이 자동 재생되면서 녹화가 시작됩니다.
6. 기존의 다른 채널 애니메이션을 보면서 대상 관절을 조작합니다.
7. F9로 정지하거나 Timeline이 끝날 때까지 녹화합니다. 종료점에 도달하면 자동 정지합니다.
8. Convert to Timeline을 실행하고 충돌이 있다면 적절한 옵션을 선택합니다.

녹화 중 선택한 채널의 기존 키를 즉시 삭제하지 않습니다. 해당 채널의 기존 재생만 일시적으로 차단하며, 변환 시에만 키를 반영합니다.

제한:

- 현재 Overdub은 한 캐릭터에 속하는 대상만 지원합니다.
- Timeline 재생 속도는 양수여야 합니다. Timeline의 종료 시간, 트랙 구성, 씬 또는 대상의 활성 IK/FK 설정 등을 녹화 중에 변경하지 마십시오.
- 대상 캐릭터 및 관련 가이드에서 지원되는 위치·회전 재생 모델은 기본 GO Position과 GO Rotation입니다. 대상 캐릭터에 속한 지원되지 않는 활성 트랙, 전역 트랙 또는 GuideObject를 사용하는 다른 모델은 안전성 검증에서 거부될 수 있습니다. 전역 카메라 및 timeScale 등 일부 기본 트랙은 예외입니다.
- Overdub 중 기본 기즈모는 등록 대상 및 기록 채널로 제한됩니다. 제어 부모와 자식을 동시에 직접 조작하는 조합은 거부될 수 있습니다.
- 기존 재생이 중단되면 마지막 유효 샘플까지의 Take가 보존될 수 있습니다. 오류 메시지 및 상태를 확인하십시오.

## 9. Group Controller — 다중 관절 제어

Group Controller는 기본 Studio 가이드들을 하나의 가상 그룹 기즈모로 제어합니다. 녹화 없이도 사용할 수 있습니다.

1. Studio에서 그룹으로 제어할 IK/FK 또는 루트 가이드를 선택합니다.
2. **Group Controller** 탭에서 **Add**를 누릅니다. 필요하면 다른 관절을 선택해 반복합니다.
3. **Group Gizmo ON** 상태로 전환합니다.
4. 이동/회전 모드와 피벗, 좌표계를 선택한 뒤 씬에 나타나는 가상 그룹 기즈모를 드래그합니다.
5. 그룹 움직임을 녹화하려면 **Add Group to Recorder**를 눌러 그룹 대상을 녹화 목록에 추가한 후 Arm Recording을 누르고 그룹 기즈모를 조작합니다.

그룹 목록과 녹화 목록은 독립적입니다. 그룹을 수정하거나 프리셋을 불러온다고 Recorder 목록이 자동으로 바뀌지는 않습니다. 이전 녹화 대상이 필요 없다면 Recorder에서 Clear All을 먼저 사용하십시오.

### 그룹 설정

| 메뉴 | 옵션 및 기능 |
| --- | --- |
| Group Targets | Add: 현재 선택 추가 / Replace: 현재 선택으로 목록 교체 / Clear: 그룹 초기화 / Remove: 개별 대상 제거 |
| Transform Mode | Move: 위치 이동 / Rotate: 회전 |
| Pivot | Center: 대상 평균 위치 / Active: 목록에서 선택한 활성 대상 / Body: 단일 캐릭터 몸통 IK 뼈 위치(없으면 캐릭터 루트, 단일 캐릭터가 아니면 Center) |
| Coordinate Space | World: 월드 좌표계 / Character Local: 캐릭터 루트 기준 좌표계(단일 캐릭터 그룹만 가능) |
| Rotation Mode | Orbit + Rotate: 피벗을 중심으로 위치와 방향을 함께 회전 / Rotate Only: 각 대상의 방향만 회전 |
| Cancel Current Drag | 현재 그룹 드래그 시작 전 자세로 복구합니다. |

### Weighted Control

관절마다 위치와 회전의 영향을 0~100%로 조절합니다. 기본값은 100%입니다.

- **Weighted Control**을 켜고 **Show Weights**를 펼칩니다.
- **Pos % / Rot %** 슬라이더 또는 숫자 입력란으로 각 관절의 영향을 설정합니다.
- 100%는 전체 영향, 50%는 절반의 영향, 0%는 해당 채널의 그룹 제어 영향이 없음을 뜻합니다.
- **All 100% / All 50%**로 전체 가중치를 변경할 수 있습니다. 비활성 채널은 제어할 수 없습니다.
- Weighted Control을 끄면 저장된 가중치는 유지되지만 조작 시에는 모두 100%로 처리합니다.

### Motion Damping

그룹 기즈모의 움직임을 감쇠해 급격한 입력을 부드럽게 만듭니다. 기본 OFF, 강도 기본값 40%입니다.

- Responsive 쪽: 입력을 더 빠르게 따라갑니다.
- Smooth 쪽: 더 부드럽지만 입력에 대한 지연이 증가할 수 있습니다.
- Reset to 40%: 기본 강도로 복구합니다.

감쇠 중 F9를 누르면 최종 움직임이 처리되는 동안 STOPPING 상태가 나타날 수 있습니다. Take가 준비된 후 변환하십시오. Overdub은 Timeline 종료 시간에서 남은 감쇠가 잘릴 수 있습니다.

## 10. Presets — 그룹 설정 영구 저장

프리셋은 한 캐릭터의 IK/FK/Root 가이드로 구성된 그룹을 여러 씬에서 반복 사용할 수 있게 해 줍니다. 포즈 자체나 Timeline 애니메이션을 저장하는 기능은 아닙니다.

### 저장

1. Group Controller에서 한 캐릭터의 관절 그룹을 만듭니다.
2. 피벗, 좌표계, 이동/회전 방식, 가중치 및 감쇠를 설정합니다.
3. **Presets** 탭을 열고 **Preset Name**에 이름을 입력합니다(1~80자).
4. **Save as New Preset**을 누릅니다.

### 불러오기

1. Studio에서 적용할 한 캐릭터의 루트 또는 가이드를 선택합니다.
2. Presets 탭에서 저장된 프리셋을 선택합니다.
3. **Load Preset**을 누릅니다.
4. 모든 관절이 일치하면 현재 그룹과 그룹 설정이 교체됩니다. 불러온 직후 Group Gizmo는 OFF이며 필요한 경우 다시 켭니다.

관절 경로, IK/FK 종류, 필수 채널 등이 일치해야 합니다. 관절이 누락되거나 모호하거나 필수 채널을 사용할 수 없다면 적용을 거부하고 기존 그룹을 유지합니다. 여러 캐릭터나 일반 오브젝트가 섞인 그룹은 프리셋으로 저장할 수 없습니다.

**Overwrite**: 선택한 프리셋을 현재 그룹으로 교체(확인 필요). **Rename**: 이름 변경. **Delete**: 영구 삭제(확인 필요). 녹화 대기, 진행 중인 Take 또는 그룹 움직임이 남아 있으면 프리셋 편집이 제한됩니다.

## 11. Mini Mode

전체 창의 **Min**을 눌러 작은 창으로 전환합니다. **Expand**로 이전 전체 창으로 복귀합니다. 전환해도 녹화 데이터와 설정은 유지됩니다.

Mini Mode에서는 상태, 경과 시간, 녹화 대상 수, FPS, Arm/Stop 등의 주요 기능을 사용할 수 있습니다. Group Controller에서 Mini로 진입하면 그룹 기즈모 및 Move/Rotate 제어도 사용할 수 있습니다. 녹화 후 **Open Take**를 누르면 Recorder 전체 창의 변환 설정으로 이동합니다. 전체 창은 제목 표시줄로 이동하고 우측 하단을 드래그하여 크기를 조절할 수 있습니다.

## 12. 설정 저장·씬 공유·삭제

다음 파일은 사용자 환경에서 생성됩니다.

```text
BepInEx/config/local.koikatu.motionrecorder.cfg
BepInEx/config/KK_MotionRecorder/GroupPresets.xml
```

설정에는 창 위치/크기, 녹화 방식, 채널, FPS, 변환 옵션, 그룹 제어 옵션 등이 저장됩니다. 프리셋은 별도 XML 파일에 저장됩니다. 녹화 대상 목록과 미변환 Take가 다음 Studio 실행 시 자동 복원되는 것은 아닙니다. 프리셋을 다른 PC에 옮기려면 Studio를 종료한 뒤 XML을 백업·복사하십시오.

### 씬 공유

1. 녹화한 Take를 **Convert to Timeline**으로 변환합니다.
2. Timeline에서 기본 GO Position / GO Rotation 키와 Graph를 확인하고 재생합니다.
3. Studio 씬을 저장합니다. 미변환 Take는 씬의 애니메이션으로 저장되지 않습니다.
4. 씬을 배포할 때 필요한 Timeline과 기타 씬 의존 모드를 안내합니다. Motion Recorder는 신규 생성 트랙의 재생에 필요하지 않습니다.

곡선 경로 보존, 그룹 제어, 가중치, 모션 감쇠는 제작 과정의 기능입니다. 최종 출력 트랙에는 이 플러그인의 실행 코드가 필요하지 않습니다. 그룹 프리셋 자체를 공유하려면 별도로 XML을 공유해야 합니다.

### 업데이트 및 삭제

설정과 그룹 프리셋의 저장 경로 및 형식은 유지됩니다. 이전 DLL을 교체해도 설정 및 프리셋 파일을 삭제할 필요는 없습니다.

삭제하려면 Studio를 종료하고 `KK_MotionRecorder.dll`을 제거합니다. 설정 및 프리셋 파일은 필요에 따라 별도로 백업·삭제할 수 있습니다. Timeline과 그 실행 환경은 남겨 두십시오. 1.0.0에서 생성한 기본 트랙은 Motion Recorder가 없는 환경에서도 재생하도록 설계되었습니다.

개발 중인 이전 미공개 버전의 자체 Motion Path Position 모델에 대한 호환 및 자동 변환 기능은 제공하지 않습니다. 해당 트랙을 포함한 개발용 씬은 별도 백업을 유지하십시오.

## 13. 문제 해결

| 증상 | 확인 사항 |
| --- | --- |
| 창이 표시되지 않음 | CharaStudio.exe 실행 여부, F8, DLL 설치 위치, BepInEx와 Timeline의 정상 로딩 여부를 확인합니다. |
| ARMED 상태에서 녹화가 시작되지 않음 | 등록된 대상의 활성 Move/Rotate 기즈모를 왼쪽 클릭했는지 확인합니다. 수동 채널과 기즈모 유형, IK/FK 활성 상태, 그룹 가중치를 확인합니다. |
| FK/IK 대상 관련 오류 | 부위별 IK/FK 활성 상태 및 동일 캐릭터 내 솔버 충돌을 확인합니다. 녹화 중 활성 설정을 바꾸지 마십시오. |
| Convert to Timeline이 실패함 | Take에 최소 두 샘플이 있어야 합니다. Timeline 재생을 정지하고 그룹 드래그를 마친 후, 허용 오차 입력값과 동일 채널 중복 트랙을 확인합니다. |
| 키가 생성되지 않음 | 위치/회전 채널 선택 및 실제 움직임이 허용 오차를 넘는지 확인합니다. |
| Actual FPS가 목표보다 낮음 | 실제 관측값만 기록합니다. Sample FPS를 낮추거나 녹화 대상을 줄이고 Studio 성능을 확인합니다. |
| Overdub 시작 또는 재생 실패 | 한 캐릭터의 대상만 등록했는지, 시작 시간이 Timeline 종료점 이전인지, 지원되지 않는 활성 트랙이 있는지 확인합니다. |
| 곡선 경로가 원본과 다름 | Preserve Curved Paths를 켠 상태로 다시 녹화하고 Path Error 및 Ignore Tiny Motion을 확인합니다. 값이 작을수록 필요한 키가 늘어날 수 있습니다. |
| 플러그인 없는 환경에서 씬이 재생되지 않음 | KK용 Timeline과 씬의 기타 의존성이 설치되었는지, 녹화 데이터가 기본 GO Position/Rotation으로 변환 및 저장되었는지 확인합니다. |
| 프리셋 불러오기 실패 | 적용 대상 캐릭터 하나를 선택하고 동일한 관절 구조와 필수 채널을 확인합니다. |
| 다른 기즈모/IK 모드와 충돌 | Follow IK Guides를 OFF로 비교하고, 충돌 의심 모드를 잠시 비활성화해 재현 여부를 확인합니다. |

오류 제보 시 게임 종류, Motion Recorder 버전, BepInEx 버전, Timeline 버전, 재현 절차, 화면에 표시된 오류와 `BepInEx/LogOutput.log`(생성된 경우)를 함께 제공해 주십시오.

## 14. 제한 사항 및 v1.0.0 변경점

- 한 번의 녹화는 실제 경과 시간 기준 최대 600초(10분)입니다. Overdub은 Timeline 종료 시간에 더 일찍 정지할 수 있습니다.
- 위치와 회전만 지원하며 Scale, 표정, 음성, 모든 종류의 Timeline 채널을 녹화하는 범용 레코더가 아닙니다.
- 씬 변경, 대상 삭제, IK/FK 설정 변경은 녹화 취소 또는 변환 실패의 원인이 될 수 있습니다.
- 중요한 씬에는 백업을 만든 뒤 사용하십시오. 특히 다른 Timeline/IK/기즈모 확장 플러그인과의 모든 조합이 검증된 것은 아닙니다.
- v1.0.0은 자체 위치 모델을 제거하고 기본 Timeline 키 및 Graph를 출력합니다. 필요에 따라 곡선 경로를 분할하므로 복잡한 움직임 또는 엄격한 허용 오차에서 위치 키가 늘어날 수 있습니다.
- 0.9.9의 구조체 샘플 버퍼, 변환/폐기 후 버퍼 해제 등 메모리 최적화와 이후 반투명 UI 변경을 유지합니다. 초기 샘플 버퍼 예산 8 MiB는 전체 메모리 사용 한도가 아닙니다.
- 변환 취소 또는 실패 시 Take를 보존합니다. 표현 가능한 시간 및 위치 정밀도의 한계를 넘어서는 데이터는 변환을 거절할 수 있습니다.
- 정확한 메모리 절감률이나 처리 속도 향상률은 측정되지 않았습니다. 개발 자료에는 컴파일 및 관리형 테스트 대역을 이용한 검사 결과가 기록되어 있지만 실제 Unity/Studio 실행 테스트를 대체하지 않습니다. Motion Recorder 제거 후 씬 로드/재생, 대규모 실사용 시험 및 모든 환경의 호환성 검증은 완료되지 않았습니다.

## 15. 제작 알림
- ShalltyUtils 플러그인을 참조하여 개발되었습니다. https://github.com/ShalltyB/ShalltyUtils
- 이 플러그인은 ChatGPT 6.1 Sol을 이용하여 개발되었습니다.
