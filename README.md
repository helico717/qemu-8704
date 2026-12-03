> **한국어 번역본** (원본 문서: [README.zh.md](README.zh.md))

# qemu-8704

현재 주력 경로는 Apple Silicon macOS + QEMU HVF이며, 실행 진입점은 `MEB-EMU.sh`로 유지됩니다.

## 8704 리소스 다운로드

- [8704 리소스 (바이두 넷디스크)](https://pan.baidu.com/s/1W6a6TEcS3oD1tUDozOScfw)
- 추출 코드(비밀번호): `8704`
- 로컬 패키징 버전: `qemu-8704-resources-20261125.zip`, 16,724,786,584 바이트 (약 15.6 GiB).
- 포함 내용: 8704 원본 리소스 및 실행 입력 파일, 전체 난징(南京) 1911 지도, 필수 qcow2 시드 및 backing 체인, HMI 컴파일 의존성 및 전용 터치 캐리어; 과거 세션 디스크/RAM 사본 및 개인 차량 어댑테이션 설정은 미포함.

다운로드 후 로컬 패키징 버전의 SHA256 해시를 반드시 확인하세요:

```text
829d843d950c89e3b0c5f29abdf34cfe199f5651d2b38e6d8eb46a01a9c25127
```

사용자는 순정 소프트웨어 및 지도의 합법적 사용 권한을 스스로 확인해야 합니다. 공유 자체가 라이선스 부여를 의미하지 않으며, 새 머신에서 모든 기능 검수가 통과되었음을 보장하지도 않습니다.

## 최초 실행

Git 저장소 자체에는 8704 업데이트 패키지, 순정 이미지, 순정 JAR, 개인 차량 코딩 또는 실행 스냅샷이 포함되어 있지 않습니다. 8704 실행 입력과 지도는 위 별도 넷디스크 공유에서 받거나 본인이 사용 권한을 가진 리소스를 직접 준비할 수 있습니다. 원본 업데이트 패키지는 아래 이미지로 바로 사용할 수 없습니다.

클론 후 프로젝트 루트 디렉터리에서 실행하세요:

```sh
./MEB-EMU.sh setup
```

넷디스크 ZIP을 사용할 때는 전체 압축을 바로 풀지 말고 먼저 복원 스크립트와 설명 파일만 꺼내세요. UFS 희소(sparse) 이미지의 논리적 크기는 약 115.6 GiB이므로 일반 압축 해제 시 디스크가 가득 찰 수 있습니다. **새로 클론하고 세션을 아직 시작하지 않은** 프로젝트 루트 디렉터리에서 실행하세요(`ZIP`을 다운로드 파일의 절대 경로로 치환):

```sh
ZIP="/absolute/path/qemu-8704-resources-20261125.zip"
shasum -a 256 "$ZIP"
HELPER_DIR="$(mktemp -d)"
unzip -j "$ZIP" restore_resources.py RESOURCE_README.txt -d "$HELPER_DIR"
python3 "$HELPER_DIR/restore_resources.py" "$ZIP" "$PWD"
```

복원 스크립트는 파일별로 SHA256을 검증하고 희소 전개(sparse expansion) 및 필수 qcow2 backing 경로 재지정을 수행하며, 기존 대상 파일 덮어쓰기를 거부합니다. 이미 입력 파일이 있거나 실행 중인 작업 디렉터리에는 바로 적용하지 마세요. 선택적 지도 설정 및 마이그레이션 경계는 패키지 내 `RESOURCE_README.txt`와 [macOS 실행 가이드](docs/Mac运行.md)를 참고하세요.

넷디스크 ZIP을 사용하지 않는 경우 직접 준비한 8704 파일을 아래 프로젝트 상대 경로에 배치하세요:

```text
var/inputs/analysis/cpu/ivi/icas3cn-gp-image-euto-v9.ext4
var/inputs/hmi/vw-restored/vw-hmi.ext4
var/inputs/support/vw-verity-native/overlay-verity/lg-custom.ext4
var/inputs/support/abox-dsp-native/virtual-lun0-dsp/ufs-lun0.raw
```

네 항목은 각각 Linux 루트 파일시스템, 순정 HMI, custom 파티션, Android 원본 파티션 읽기용으로 사용됩니다. 업데이트 패키지로 충분한지는 실제 포함된 파티션에 따라 다르며, 누락된 원본 입력은 스크립트로 위조 생성할 수 없습니다. 초기화 시 시뮬레이션으로 명시된 오프라인 차종 리소스 선택 값(기본 21자리 리소스 키, `--vehicle-type`으로 지정 가능)이 생성되며 원차 진단 기록이나 신원 정보는 포함되지 않습니다. 개인 차량 어댑테이션 설정이 필요한 경우 사용자가 직접 무시 목록에 포함된 `src/hvf_bench/local/`에 준비해야 하며 저장소로 배포되지 않습니다.

새로 클론하고 세션을 시작하지 않은 디렉터리에서 실행하세요:

```sh
.venv/bin/python -B tools/configure_macos.py
./MEB-EMU.sh doctor
./MEB-EMU.sh smoke
./MEB-EMU.sh start
.venv/bin/python -B tools/bench_power.py on
./MEB-EMU.sh serve
./MEB-EMU.sh status
```

초기화 스크립트는 로컬 경로 바인딩, 모듈 검증 및 빈 Android misc 실행 디스크 생성만 수행하며, 입력 파일이 부족하면 설정을 쓰지 않고 종료 코드 2로 종료하고 원본 입력을 다운로드·언팩·수정하지 않습니다. `bench_power.py on`은 게스트 내부에서 시뮬레이션된 주차 이그니션 및 전원 신호만 설정하므로 서비스가 아직 준비되지 않았으면 잠시 후 재시도해야 하며, 실차 제어가 아닙니다. 첫 HMI 실행 시 기본 스킨을 선택할 때까지 약 90초 대기할 수 있습니다. `doctor` 또는 경로 점검 성공이 전체 업무 기능 부팅 통과를 의미하지는 않으며, 페이지 주소는 `start` / `serve`의 실제 출력을 기준으로 확인하세요. 현재 인스턴스를 중지할 때는 `./MEB-EMU.sh stop`을 사용하고 이전 worker가 종료된 뒤 다시 시작하세요.

기존 로컬 검증에서는 순정 HMI 화면, 중국어 설정 및 Linux/Android 명령 채널까지 확인되었습니다. Android 전체 framework, QNX/IC/HUD, 장기 안정성 및 지속적인 동적 프레임 레이트는 모두 검수되지 않았습니다. “기존 머신의 이미지가 동작한다”는 것을 “아무 머신에서나 클론만 하면 동작한다”로 표현할 수 없으며, 새 머신에서는 여전히 입력 파일, macOS 의존성, 실제 콜드 부팅 검증이 필요합니다. 과거 문서의 로컬 절대 경로는 새 머신의 배포 경로가 아닙니다.

저장소에는 현재 실행에 필요한 캐리어, 커널 및 Mesa 런타임 아카이브가 포함되어 있으며, 재생성 가능한 언팩 캐시는 Git에 넣지 않습니다. QEMU를 다시 빌드할 때는 소스 준비 스크립트가 QEMU 공식 소스에서 고정 버전을 받아 잠긴 SHA256을 강제 검증합니다(이는 8704 리소스 다운로드가 아닙니다). Git 클론과 현재 프리빌드 캐리어 실행은 더 이상 Git LFS에 의존하지 않습니다.

macOS 일상 조작, 소스 코드 역할 및 검수 범위는 [macOS 실행 가이드](docs/Mac运行.md)를 참고하세요.

서드파티 라이선스는 [서드파티 고지](NOTICE.md), 기능 검수 범위는 [실행 경계](docs/运行边界.md)를 참고하세요.

공개 패키지에는 `src/`, `tools/`, `native/`, `runtime/`, `config/`, `tests/`, `licenses/` 및 필수 문서가 포함되며, 로컬 입력과 출력은 각각 `var/inputs/`, `var/sessions/`에 위치합니다. `var/`, `.local/`, `.venv/`는 배포 패키지에 포함되지 않습니다.

## 디렉터리 규칙

- 루트 디렉터리에는 진입점, 의존성 선언, README, 라이선스 및 프로젝트 설정만 둡니다. 실행, 개발, 배포 및 경계 설명은 `docs/`에 통합되어 있으며 [디렉터리 구조 및 정리 규칙](docs/目录结构.md)을 참고하세요.
- 개인 펌웨어와 실차 자료는 `var/inputs/`에 둡니다. 루트에 있던 실차 추출 패키지 및 설명은 `var/inputs/packages/car-export-20261124/`로 원본 바이트 그대로 아카이브되었으며 Git이나 배포 패키지에 들어가지 않습니다.
- 과거 스크린샷은 `var/screenshots/`에 보관되며 현재 실시간 화면이 아닙니다. 세션 산출물은 `var/hvf/`, `var/sessions/`에 저장되며 Git에 들어가지 않습니다.
- 로컬에 이미 존재하는 `8704/`는 개인 업데이트 패키지 추출 디렉터리이므로 경로를 옮기지 않고 유지합니다. 새 입력은 계속 최초 실행 규칙에 따라 `var/inputs/`에 배치합니다.

## 커뮤니티 그룹

위챗(WeChat) QR 코드 스캔으로 「ID 折腾俱乐部」 그룹에 참여할 수 있습니다. 이미지 내 QR 코드는 12월 3일까지 유효하며 만료 후 갱신이 필요합니다.

<img src="https://github.com/user-attachments/assets/cc0acdb7-dab7-4c20-95be-d6cfead08a4c" alt="ID 折腾俱乐部 위챗 그룹 QR 코드" width="400" />
