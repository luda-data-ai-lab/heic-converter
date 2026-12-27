# HEIC Converter 보안 정책

HEIC Converter는 Windows에서 HEIC 계열 사진을 JPG/PNG로 변환하는 오프라인 도구입니다. 이 문서는 [사양](SPEC.md), [개발 계획](DEVIN.md), [설치·사용 안내](README.md)를 바탕으로 현재 코드의 동작과 사용자가 직접 지켜야 할 경계를 설명합니다.

## 위협 모델

- **신뢰할 수 없는 사진:** 확장자 검사만으로 파일의 안전성이 보장되지는 않습니다. 손상되거나 비정상적으로 큰 이미지나 메타데이터는 디코딩 오류 또는 메모리·CPU 고갈을 일으킬 수 있습니다. `--max-size`는 디코딩 후 출력 크기를 줄이는 옵션이며 입력을 디코딩할 때 쓰는 메모리를 제한하지 않습니다. 디코더를 별도 보안 샌드박스에서 실행하지 않으므로, 출처를 모르는 파일은 평소 작업 환경에서 열지 마세요.
- **로컬 경로와 덮어쓰기:** 하위 폴더 검색, 같은 이름의 출력, 공유 폴더나 다른 프로세스가 수정할 수 있는 폴더는 의도하지 않은 파일 읽기·쓰기로 이어질 수 있습니다. 중요한 사진은 복사본으로 변환하고, 다른 작업이 동시에 쓰지 않는 별도 출력 폴더를 사용하세요. 기본 충돌 정책인 번호 붙이기(`rename`)만으로 덮어쓰기를 막을 수는 없습니다.
- **개인정보 및 공급망:** 변환 파일, CSV, 로그, 설정에는 개인정보가 남을 수 있습니다. 변조된 배포 파일이나 의존성은 실행 계정의 권한으로 동작할 수 있으므로 출처를 확인하세요.

## 보안 경계

- [스캐너](src/heic_converter/batch/scan.py)는 선택한 파일과 폴더에서 `.heic`, `.heif`, `.hif`를 찾습니다. 하위 폴더 검색은 기본으로 켜져 있으며, 숨김·시스템 속성이 붙은 파일, 0바이트 파일과 Live Photo의 `.MOV`·`.AAE`는 변환 대상이 아닙니다. 다중 이미지 HEIC는 대표 이미지만 변환합니다.
- [출력 계획](src/heic_converter/batch/plan.py)은 기본적으로 원본 옆에 쓰고, 별도 폴더를 지정하면 입력 구조를 그 아래에 반영합니다. 충돌 시 번호 붙이기(`rename`), 건너뛰기(`skip`), 덮어쓰기(`overwrite`)를 선택할 수 있습니다. `rename`과 `skip`은 계획 시점에만 기존 파일을 확인합니다. 확인 후 대상 파일이 생기면 최종 `os.replace`가 덮어쓸 수 있습니다(TOCTOU). 충돌 정책은 경로 격리 수단이 아니므로 링크·정션, 네트워크 공유, 동기화 폴더의 실제 위치와 쓰기 권한을 확인하세요.
- [변환 엔진](src/heic_converter/core/convert.py)은 입력을 읽어 출력 디렉터리에 임시 파일을 쓴 뒤 `os.replace`로 최종 경로에 옮깁니다. 원본 삭제 기능은 없습니다. 프로세스를 강제로 종료하면 임시 파일이 남을 수 있고, 최종 파일로 옮긴 뒤 타임스탬프 보존에 실패하면 이미 생성된 출력이 남을 수 있습니다. 배치를 취소해도 이미 시작한 작업이 끝나거나 생성된 결과가 남을 수 있습니다.
- [배치 작업](src/heic_converter/batch/runner.py)은 스레드 풀에서 동작합니다. 최대 8개 제한은 자동 워커 설정에만 적용되며, [CLI](src/heic_converter/cli.py)의 `--workers`에는 상한이 없습니다. Pillow의 `DecompressionBombError`는 파일별 실패로 처리되는 `ConvertError`에 포함되지 않아 배치 실행 전체로 전파될 수 있습니다.

## 시크릿 및 환경변수 관리

변환에는 계정, API 키, 토큰, `.env` 파일이 필요하지 않습니다. 아래 변수는 시크릿이 아닌 동작 설정입니다. 테스트할 때만 신뢰할 수 있는 값으로 지정하고, 실제 사진을 처리하기 전에는 테스트용 재정의가 남아 있지 않은지 확인하세요.

| 변수 | 역할 |
| --- | --- |
| `HEICCONV_SETTINGS` | GUI가 읽고 쓰는 설정 JSON의 경로를 바꿉니다. 테스트에서는 다른 작업과 공유하지 않는 임시 경로를 사용하세요. |
| `HEICCONV_REG_ROOT` | 탐색기 메뉴가 사용하는 HKCU 하위 경로를 바꿉니다. 기본은 `Software\Classes`이며 레지스트리 테스트는 `Software\HEICConverterTest\Classes`를 사용합니다. |
| `HEICCONV_LANG` | 자동 언어 감지 시 `ko` 또는 `en`을 지정합니다. 인증이나 접근 제어와는 무관합니다. |
| `HEICCONV_SMOKE` | 값이 비어 있지 않으면 GUI가 스모크 검사 후 종료됩니다. `0`도 켜진 것으로 처리되므로 평소 실행에서는 변수를 설정하지 마세요. |
| `QT_QPA_PLATFORM` | CI는 `offscreen`으로 GUI 테스트를 실행합니다. 사진 접근을 제한하는 설정은 아닙니다. |

저장소에 토큰, 개인 사진, 실제 설정이나 미가공 로그를 커밋하지 마세요. GitHub에 쓰기 권한이 필요한 릴리스 자동화와 로컬 앱 실행 권한은 별개입니다.

## 로컬 테스트(모의 입력)와 실사용

서버, 모의 API, 실서비스 주소를 전환하는 모드는 없습니다. [테스트 픽스처](tests/conftest.py)는 `pillow-heif`로 임시 디렉터리에 합성 HEIC를 만들고 실제 변환 엔진을 실행합니다. [GUI 테스트](tests/test_gui.py)는 설정 경로를 임시 파일로 바꿉니다. `HEICCONV_SMOKE` 역시 드라이런이 아닙니다. 입력 경로를 넘기면 변환 결과를 실제로 쓰므로 스모크 검사에는 합성 파일과 임시 경로만 사용하세요.

실사용에서는 선택한 파일을 실제로 읽고 결과를 저장합니다. 특히 GUI 실행 파일 아이콘에 파일·폴더를 드롭하거나 탐색기 메뉴로 열면 저장된 옵션으로 변환이 바로 시작되므로, 사용 전에 출력 위치, 메타데이터와 충돌 정책을 확인하세요.

## 인증 및 권한

앱 자체에는 로그인, 사용자 역할이나 별도 권한 부여 기능이 없습니다. 읽기·쓰기는 실행 계정의 파일 시스템 권한을 따릅니다. 관리자 권한 없이 실행하고, 결과가 놓이는 폴더는 필요한 사용자만 읽고 쓸 수 있게 관리하세요.

[설치본](packaging/installer.iss)은 사용자 단위로 설치되며(`PrivilegesRequired=lowest`), 기본 설치 위치는 `%LOCALAPPDATA%\Programs\HEIC Converter`입니다. [탐색기 메뉴](src/heic_converter/shell.py)는 기본적으로 `HKCU\Software\Classes\Directory\shell\HEICConverter`, `HKCU\Software\Classes\Directory\Background\shell\HEICConverter`, `HKCU\Software\Classes\SystemFileAssociations\.<확장자>\shell\HEICConverter`(`heic`, `heif`, `hif`)의 `command` 하위 키로 GUI를 실행합니다. GUI 파일 메뉴의 탐색기 메뉴 토글은 패키징된 Windows EXE에서만 활성화됩니다. 메뉴가 필요 없으면 설치 시 해당 작업을 선택하지 않거나 이 토글로 끄세요.

## 데이터 저장과 마스킹

- **사진 및 메타데이터:** 기본값인 `strip_gps`는 EXIF GPS 항목만 제거합니다. 다른 EXIF(촬영 정보 등)는 남을 수 있고 `keep`은 GPS도 남깁니다. 공유용 파일은 `strip_all`로 EXIF를 제외하더라도 기본 ICC 색상 프로필, 원본 이름에서 파생된 파일명, 파일 수정 시각과 사진에 찍힌 내용은 별도로 확인하세요. 원본의 메타데이터는 지워지지 않습니다.
- **GUI 설정:** [설정 파일](src/heic_converter/gui/settings.py)은 기본적으로 `%APPDATA%\HEICConverter\settings.json`에 암호화되지 않은 JSON으로 저장되며 최근 폴더(`last_dir`), 출력 경로(`output_dir`)와 변환 옵션을 담을 수 있습니다. 업데이트/재설치는 설정을 유지합니다. ‘제거 후 새로 설치’는 기본 설정 디렉터리 삭제를 시도하지만 성공 여부를 확인하지 않으며, `HEICCONV_SETTINGS`로 지정한 별도 경로는 초기화하지 않습니다.
- **CSV·화면·콘솔:** GUI의 CSV 저장 또는 CLI의 `--report`는 경로, 상태, 오류 메시지와 처리 시간을 마스킹하지 않고 기록합니다. CSV 저장은 지정 경로의 기존 파일을 덮어쓰므로 원본과 다른 경로를 지정하세요. GUI 결과 및 CLI 로그에도 경로나 파일명이 나타날 수 있습니다. 공유 전 사본에서 사용자명, 개인 폴더, 사진 이름과 위치 정보 등을 가리고, 신뢰할 수 없는 파일명이 들어간 CSV는 스프레드시트에서 바로 열기보다 텍스트로 검토하세요.

## 외부 연동

변환 앱은 사진 업로드, 원격 변환, 텔레메트리, 자동 업데이트를 하지 않습니다. 도움말과 라이선스는 번들 파일에서 읽으며, 사용자가 매뉴얼의 외부 링크를 클릭하면 브라우저로 열릴 수 있습니다. 출력 폴더 열기는 OS에 경로를 전달합니다. 네트워크 공유나 동기화 폴더에 대한 OS·별도 앱의 동작까지 차단하지는 않습니다.

[의존성](pyproject.toml)은 `pi-heif`(libheif 기반 디코딩), Pillow(JPG/PNG 저장), PySide6 Essentials(GUI)입니다. `pillow-heif`는 테스트 입력 생성용이며 [배포 명세](packaging/HEICConverter.spec)에서 제외합니다. 개발 환경의 uv 의존성 설치와 GitHub Actions·Releases를 통한 빌드 및 배포는 앱의 오프라인 변환과 별개입니다.

## 배포 및 릴리스 보호

- [공식 GitHub Releases](https://github.com/luda-data-ai-lab/heic-converter/releases)에서 버전과 파일명을 확인한 뒤 받으세요. 현재 배포 파일에는 코드 서명이 없고, 저장소에서 검증용 체크섬 파일을 별도로 발행하지 않습니다. ZIP은 진위 검증 수단이 아니므로, 출처가 불명확한 파일에 대해 SmartScreen 경고를 우회하거나 보호 기능을 끄지 마세요.
- [CI](.github/workflows/ci.yml)는 Linux와 Windows에서 고정된 Python 의존성(`uv sync --locked`)으로 Ruff와 pytest를 실행합니다. [Build Windows exe](.github/workflows/build-exe.yml)는 PR, `main` 푸시, `v*` 태그 푸시, 수동 실행에서 Windows 패키지를 빌드하고 EXE·설치본을 스모크 테스트합니다. 사용한 GitHub Actions는 커밋 SHA 대신 버전 태그를 참조하고, Inno Setup 버전은 고정하지 않습니다.
- **자동화 범위:** PR 빌드는 Actions Artifact만 올리며 Release 첨부 단계는 `v*` 태그에서만 실행됩니다. 워크플로는 태그가 가리키는 커밋의 `main` 포함 여부, CI 통과 여부, 태그와 소스의 버전 일치를 자동으로 검사하지 않습니다. `contents: write`는 Release 첨부 단계에만 한정된 권한이 아니라 PR 빌드까지 포함하는 워크플로 수준의 권한 설정입니다.
- **운영 절차와 권고:** [README의 릴리스 절차](README.md#릴리스-관리자)에 따라 관리자는 검토와 CI를 통과한 `main` 커밋을 선택하고, `pyproject.toml` 및 `src/heic_converter/__init__.py`의 버전이 릴리스 태그와 일치하는지 확인한 뒤 태그를 푸시하세요. 태그·워크플로 수정 및 릴리스 권한은 담당자에게만 부여하세요. PR 빌드와 릴리스 게시를 분리하고, 빌드에는 읽기 권한만, 게시 작업에는 필요한 쓰기 권한만 부여하는 것을 권장합니다.

## 보안 검증 절차

저장소 루트에서 Windows PowerShell로 아래 순서대로 실행합니다. 설치나 릴리스 패키징은 필요하지 않습니다.

1. `uv sync --locked`로 개발 의존성을 준비하고 `uv run ruff check .`를 실행합니다.
2. `$env:QT_QPA_PLATFORM = "offscreen"; uv run pytest -q`로 전체 테스트를 실행하고, 끝나면 `Remove-Item Env:QT_QPA_PLATFORM`으로 이번 셸의 설정을 지웁니다.
3. [변환 테스트](tests/test_convert.py)는 원본 보존, GPS·EXIF 제거, ICC 유지를 확인합니다. 잘못된 입력 테스트는 디코딩 실패 시 임시 파일과 출력 파일이 생성되지 않는지만 확인하며, 임시 파일 생성 후 쓰기가 실패할 때의 정리는 검증하지 않습니다. [배치 테스트](tests/test_batch.py)와 [CLI 테스트](tests/test_cli.py)는 충돌 정책과 실패 처리를, [GUI 테스트](tests/test_gui.py)와 [셸 테스트](tests/test_shell.py)는 격리된 설정과 메뉴 등록·해제를 확인합니다. 실제 레지스트리 등록·해제 검사는 Windows에서만 실행됩니다.
4. 수동 확인이 필요하면 합성 사진을 복사한 임시 폴더에만 변환하고, 변환 전후 원본의 해시, 출력 JPG/PNG의 EXIF, CSV의 경로·메시지를 확인하세요. 실사용 사진이나 팀 공유 폴더를 테스트 데이터로 사용하지 마세요.

## 취약점 제보 절차

1. 보안 문제는 공개 이슈나 PR에 올리지 마세요. [저장소 Security 탭](https://github.com/luda-data-ai-lab/heic-converter/security)에서 GitHub 비공개 취약점 제보 기능이 활성화되어 있으면 **Report a vulnerability**를 이용하세요. 활성화되어 있지 않으면 저장소 관리자에게 비공개 연락처를 확인한 뒤, 관리자가 안내한 비공개 이메일로 제보해 주세요. 이메일 제목에는 `[heic-converter 보안 제보]`를 넣어 주세요.
2. 사용한 앱 버전 또는 커밋, Windows 버전, 실행 경로(GUI·CLI·설치본), 예상 동작과 실제 동작, 영향 범위를 적어 주세요. 가능하면 합성 입력과 민감정보를 가린 로그를 사용하고, 개인 사진·GPS 정보·토큰·계정 정보가 들어간 파일은 첨부하지 마세요. 민감한 자료가 꼭 필요하면 먼저 안전한 전달 방법을 문의해 주세요.
3. 수정 및 공개 시점은 관리자와 비공개로 조율해 주세요. 수정본이 나오면 공식 Releases에서 영향 버전과 업데이트 여부를 확인하세요.
