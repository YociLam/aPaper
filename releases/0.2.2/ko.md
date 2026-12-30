# aPaper 0.2.2

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/ko.md)

aPaper 0.2.2는 Windows 10 / Windows 11 21H2 환경의 PDF 가져오기 및 AI 읽기 실패(error 32)를 근본 수정하고, Windows 앱 내 업데이트 시 중복 설치되는 문제를 해결(원래 드라이브와 폴더 유지)하며, 리서치 워크벤치의 줄바꿈 동기화 오류와 Windows 시스템 트레이 사용성을 개선했습니다.

## 개선 사항

- **컴팩트 바이너리 차분 업데이트 엔진**　앱 내 업데이터를 컴팩트 바이너리 차분 형식으로 업그레이드하고, 드라이브 간 스테이징 및 롤백 안정성을 강화해 향후 업데이트 크기를 크게 줄였습니다.
- **aPaper 네이티브 스타일 Windows 트레이 우클릭 메뉴**　시스템 트레이 아이콘 우클릭 시 테마와 둥근 카드 디자인에 맞춘 깔끔한 빠른 작업 메뉴를 제공합니다.

## 버그 수정

- **Windows 10 / Win11 21H2 PDF 가져오기 및 AI 읽기 실패 근본 수정**　새로 생성한 첨부 및 스냅샷 폴더 핸들이 `DELETE` 권한을 보유해 Windows 10(1607–22H2) 및 Windows 11 21H2 커널에서 디렉터리 간 이름 변경 시 항상 공유 위반(`os error 32`)으로 약 0.6초 뒤 롤백되던 치명적인 호환성 결함을 해결했습니다.
- **원래 드라이브 및 폴더 제자리 업데이트**　0.2.0 및 0.2.1에서 앱 내 업데이트 시 `Program Files`에 복사본을 새로 만들지 않고 기존 설치 경로(`C:\`, `D:\aPaper`, `E:\aPaper` 또는 사용자 지정 경로)에 그대로 덮어쓰기 업데이트되며, 현재 사용자 설치에서는 불필요한 관리자 권한 요청이 뜨지 않습니다.
- **리서치 워크벤치 줄바꿈 보존 및 핸드오프 안정화**　Windows CRLF 및 혼합 줄바꿈을 그대로 유지해 편집기 스냅샷 불일치와 저장/어시스턴트 전송 오류를 해결하고, IME 조합과 복구 핸드오프를 강화했습니다.
- **포커스 인식 트레이 좌클릭**　트레이 아이콘 좌클릭 시 aPaper 창을 바로 전면으로 불러오며, 메인 창이 이미 전면에 있을 때만 빠른 패널을 표시합니다.

## 다운로드 및 설치

macOS 14.6 이상(Apple 실리콘)에서는 [`aPaper.dmg`](https://github.com/YociLam/aPaper/releases/download/v0.2.2-b1013/aPaper.dmg)를 내려받아 **aPaper**를 **응용 프로그램**으로 드래그하세요(기존 0.2.0 / 0.2.1 macOS 사용자는 경량 차분 패치로 앱 내 업데이트할 수 있습니다). Windows 10 / Windows 11에서는 [Windows x64 설치 파일](https://github.com/YociLam/aPaper/releases/download/v0.2.2-b1013/aPaper-0.2.2-b1013-windows-x64-setup.exe) 또는 [Windows ARM64 설치 파일](https://github.com/YociLam/aPaper/releases/download/v0.2.2-b1013/aPaper-0.2.2-b1013-windows-arm64-setup.exe)을 실행하세요(기존 0.2.0 / 0.2.1 Windows 사용자도 원래 폴더에서 바로 앱 내 업데이트가 가능합니다). 자세한 내용은 [설치 가이드](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)를 참고하세요.

## 전체 변경 기록

전체 릴리스 기록은 [CHANGELOG.md](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)에서 확인할 수 있습니다.
