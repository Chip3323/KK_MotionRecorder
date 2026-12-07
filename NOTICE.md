# KK Motion Recorder 배포 공지

> [!IMPORTANT]
> **KK Motion Recorder 1.0.9~1.1.0에서는 씬 제작을 멈춰 주세요.** 이 범위에는 모든 1.0.9.x 버전이 포함됩니다. 새 씬을 제작하거나 기존 씬 편집을 이어갈 때는 [KK Motion Recorder 1.1.1](https://github.com/Chip3323/KK_MotionRecorder/releases/tag/v1.1.1)을 사용해 주세요.

공개 배포는 1.1.1 릴리스를 기준으로 합니다. 1.1.0에서 Dynamic Bone 녹화를 사용해 이미 만든 씬이 있다면 아래 변환기 안내를 확인해 주세요.

## KKMR Legacy Track Converter — FAQ

### 어떤 프로그램인가요?

1.1.0에서 Dynamic Bone 녹화 기능을 추가하면서 Motion Recorder 전용 Timeline 트랙이 생성됐습니다. 이 트랙이 남은 씬은 Motion Recorder가 없는 환경에서 해당 모션을 재생할 수 없습니다.

씬을 받아 감상하는 분에게까지 Motion Recorder 설치를 요구하지 않기 위해, 1.1.1에서는 지원되는 Dynamic Bone 녹화 결과를 KKPE 표준 Timeline 트랙으로 저장하도록 바꿨습니다. 이미 만든 1.1.0 씬을 위한 별도 Windows 도구가 [KKMR Legacy Track Converter](https://github.com/Chip3323/KKMR_LegacyTrackConverter)입니다.

변환기는 기존 전용 트랙을 KKPE 표준 트랙으로 바꾸고 결과를 새 CharaStudio 씬 PNG에 저장합니다. 성공적으로 변환된 트랙은 Timeline과 KKPE만으로 재생할 수 있습니다. 물리 솔버가 모션을 덮어쓰거나 매핑을 확인할 수 없는 본은 변환을 거부하며, 원본 씬 파일과 변환하지 못한 트랙을 보존합니다. 부분 변환으로 구형 트랙이 남은 씬에서는 해당 트랙의 재생에 Motion Recorder가 계속 필요합니다.

### 누가 사용하면 되나요?

주로 **Motion Recorder 1.1.0에서 Dynamic Bone을 녹화한 씬을 제작한 분**을 위한 도구입니다. 해당 씬을 계속 사용하거나 Motion Recorder가 없는 분에게 배포하려면 변환 결과를 새 PNG로 저장한 뒤 CharaStudio에서 재생을 확인해 주세요.

변환할 구형 씬이 없거나 1.1.0에서 Dynamic Bone 녹화를 사용하지 않았다면 변환기를 받을 필요가 없습니다. [Windows x64 실행 파일](https://github.com/Chip3323/KKMR_LegacyTrackConverter/releases/tag/v2.0.0)

### 실행 파일은 왜 큰가요?

Windows x64 실행 파일은 약 116 MB(111 MiB)입니다. 용량의 대부분은 EXE에 포함된 .NET 런타임과 관련 라이브러리입니다. 별도로 .NET을 설치하지 않고 EXE 하나로 실행할 수 있습니다.

### 실행 파일의 안전성은 어떻게 확인하나요?

저장소에서 소스 코드를 확인하거나 직접 빌드할 수 있습니다. 공개 소스만으로 실행 파일의 안전성이 보장되지는 않으므로, 필요하면 배포 해시를 대조하고 백신 검사를 거쳐 사용해 주세요. [소스 코드](https://github.com/Chip3323/KKMR_LegacyTrackConverter) · [빌드 정보 및 SHA-256](https://github.com/Chip3323/KKMR_LegacyTrackConverter/blob/main/BUILDINFO.txt)
