> **한국어 번역본** (원본 문서: [Mac运行.zh.md](Mac运行.zh.md))

# macOS 실행 가이드

주력 경로: Apple Silicon macOS + QEMU HVF; 통합 진입점은 `MEB-EMU.sh`입니다. 이 저장소는 순정 3개 도메인 및 전체 기능이 모두 검수 완료되었음을 의미하지 않습니다.

## 준비 및 실행

먼저 루트 디렉터리 README에 따라 의존성을 설치하고, 본인이 사용 권한을 가진 8704 원본 입력을 준비하세요. 최초 실행 시 순서대로 실행합니다:

```sh
./MEB-EMU.sh setup
.venv/bin/python -B tools/configure_macos.py
./MEB-EMU.sh doctor
./MEB-EMU.sh smoke
./MEB-EMU.sh start
.venv/bin/python -B tools/bench_power.py on
./MEB-EMU.sh serve
./MEB-EMU.sh status
```

실제 명령이 출력한 URL을 기준으로 접속하며 연구 기록에 있던 포트나 PID를 재사용하지 마세요. `bench_power.py on`은 로컬에서 시뮬레이션하는 주차 이그니션 신호이며 실차 제어가 아닙니다. 중지할 때는 `./MEB-EMU.sh stop`을 실행하고 이전 worker가 종료된 뒤 다시 시작하세요.

## 입력 및 지도

기본 입력, 라이선스 경계 및 가져오기 위치는 README를 따릅니다. 현재 내비게이션 설정은 `config/hvf-8704.json`에 지정되어 있습니다:

- `firmware_navigation`: `var/inputs/seeds/linux/ufs-vh1-data-session.qcow2` — 읽기 전용 내비게이션 시스템 파티션 소스.
- `navigation_map`: `var/inputs/derived/navigation/nanjing-1911-complete.ext4` — `WORLD/1100` 의존성을 보완한 전체 난징(南京) 1911 지도.
- `navigation_data`: `var/hvf/navigation-data.ext4` — 세션 쓰기 가능 캐시(읽기 전용 지도와 혼용 금지).

`configure_macos.py`는 기본 입력 경로만 바인딩하며 선택적 내비게이션 설정이나 업무 콜드 부팅 검수를 자동으로 보장하지 않습니다. 다른 머신으로 옮긴 뒤에는 해당 필드와 실제 입력 파일 존재 여부를 확인해야 합니다.

## qcow2 보존 규칙

확장자만 보고 `qcow2` 파일을 일괄 삭제하면 안 됩니다. 아래 backing 체인은 여전히 부팅 의존성입니다:

```text
seeds/linux/ufs-vh1-data-session.qcow2
  -> hmi/install-overlay/vm3-vw-install-lun0.qcow2
  -> support/vw-verity-native/overlay-verity/vm3-vw-lun0.qcow2
  -> support/abox-dsp-native/virtual-lun0-dsp/ufs-lun0.raw
```

이 경로들은 모두 `var/inputs/` 기준 상대 경로입니다. QNX 시드와 순정 Android 시드도 원본 UFS에 의존합니다. 실행 중인 프로세스, 현재 포인터, 시드 메타데이터 또는 backing 체인에서 참조 중인 디스크는 반드시 보존해야 합니다. 과거 세션 사본과 원본 입력은 분리 관리하며 자세한 내용은 [디렉터리 구조 및 정리 규칙](目录结构.md)을 참고하세요.

## 검증 범위

`doctor`, 경로 점검, QEMU 생존 확인 또는 도메인 `RUN` 상태는 실제 업무 화면과 인터랙션 검증을 대체하지 못합니다. 순정 HMI, 내비게이션 지도 및 독립 네이티브 화면 증거가 확인된 바 있으나, 이를 근거로 Android 전체 framework, 전체 IC/HUD, 모든 내비게이션 상호작용 또는 장기 안정성이 통과되었다고 주장하지는 않습니다. 상세 내용은 [실행 경계](运行边界.md)를 참고하세요.

차수별 연구 과정, 이전 PID, 임시 프로브, 원본 출력 및 복구 자료는 사용자 조작 가이드로 제공되지 않으며, 로컬 증거는 무시 목록의 `.local/mac-port/` 및 프로젝트 외부 정리 기록에 보관됩니다.
