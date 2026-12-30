# aPaper 0.2.3

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/ko.md)

aPaper 0.2.3은 리서치 워크벤치와 리서치 어시스턴트의 교착 상태와 오류 격리를 전면 개편하고, Windows 전체 드라이브 및 폴더 권한 호환성을 대폭 강화하며, Dogzee 로그인/로그아웃 시 사용자 지정 모델 설정을 유지하고, inoDive 원클릭 채우기 힌트를 개선했으며, macOS Apple Silicon·Windows x64·Windows ARM64 전 플랫폼에서 컴팩트 바이너리 차분 업데이트를 지원합니다.

## 개선 사항

- **전 플랫폼 컴팩트 바이너리 차분 업데이트**　macOS Apple Silicon, Windows x64, Windows ARM64의 0.2.2 사용자는 이제 전체 설치 파일 대신 가벼운 바이너리 차분으로 앱 내에서 빠르게 업데이트할 수 있습니다.
- **가벼운 inoDive 원클릭 채우기 힌트**　플레이스홀더 끝에 자연스러운 반투명 오른쪽 화살표 힌트를 추가해 추천 프롬프트를 한 번에 채울 수 있습니다.

## 버그 수정

- **리서치 워크벤치 및 어시스턴트 교착 상태 전면 해소**　편집기, LaTeX 문법 또는 파일 시스템 오류가 발생해도 워크벤치가 멈추거나 메시지 전송이 차단되지 않습니다. 제한 시간 내 안전하게 정리하고 구조화된 진단 정보를 어시스턴트에 전달해 복구를 돕습니다. Windows 일시적 파일 잠금 재시도, 레코드별 복구 격리, 잠금 자동 복구, 외부 프로젝트 폴더 이름 변경 자동 재연결, 지식 노트 CRLF 유지, UI 컴포넌트 오류 경계를 함께 적용했습니다.
- **Windows 전체 드라이브 및 폴더 권한 호환성 전면 개선**　다른 드라이브, 제한된 상위 폴더, OneDrive 클라우드 자리 표시자, `.lnk` 바로 가기, 잠긴 파일 환경에서도 안정적인 가져오기와 라이브러리 열기를 지원하며 명확한 한국어 안내 및 위치 복구 가이드를 제공합니다.
- **Dogzee 로그인/로그아웃 시 사용자 지정 모델 유지**　Dogzee 외 사용자 지정 모델 구성과 추론 강도 설정이 초기화되지 않습니다.

## 다운로드 및 설치

- **macOS(Apple Silicon, macOS 14.6+)**: [macOS 설치 파일 다운로드](https://github.com/YociLam/aPaper/releases/download/v0.2.3-b1014/aPaper.dmg) 후 디스크 이미지를 열고 aPaper를 응용 프로그램 폴더로 드래그하세요.
- **Windows 10 / 11(x64)**: [Windows x64 설치 파일 다운로드](https://github.com/YociLam/aPaper/releases/download/v0.2.3-b1014/aPaper-0.2.3-b1014-windows-x64-setup.exe) 후 실행하세요.
- **Windows 11(ARM64)**: [Windows ARM64 설치 파일 다운로드](https://github.com/YociLam/aPaper/releases/download/v0.2.3-b1014/aPaper-0.2.3-b1014-windows-arm64-setup.exe) 후 실행하세요.

기존 0.2.0–0.2.2 사용자는 앱 내에서 바로 업데이트할 수 있습니다. 자세한 내용은 [설치 가이드](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)를 참고하세요.

## 전체 변경 기록

전체 릴리스 내역은 [변경 기록](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)에서 확인할 수 있습니다.
