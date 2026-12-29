# aPaper 0.2.1

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/ko.md)

aPaper 0.2.1은 Windows에서의 모든 폴더/드라이브 문헌 가져오기 안정화, 모델 추론 호환성, Windows 10/11 데스크톱 사용성 개선에 집중한 업데이트입니다.

## 개선 사항

- **Windows 설치 프로그램 권한 상승 및 시스템 언어 자동 일치**　NSIS 설치 시 현재 사용자 또는 모든 사용자 설치(`D:\` 등 관리자 권한이 필요한 경로 지원)를 선택할 수 있으며 시스템 언어를 자동으로 따릅니다.
- **작업 및 모델 실패 원인 명확화**　연구 인사이트나 번역이 완료되지 않은 경우 활동 및 알림에서 원인(HTTP 429 할당량 소진 포함)을 명확히 안내하고 모델 설정으로 바로 이동할 수 있습니다.
- **이메일 인증 코드 애니메이션 개선**　인증 통과 시 6개 입력 칸이 더 자연스럽게 하나의 밝은 녹색 바 형태로 합쳐집니다.

## 버그 수정

- **모든 위치에서 PDF 및 도서 복사 가져오기**　OneDrive/클라우드 동기화 폴더, `.lnk` 바로 가기, 심볼릭 링크, 정션, 네트워크 UNC 공유, 매핑 드라이브, 외장 저장소에서 바로 복사하여 가져올 수 있으며, 출판사 권한 제한 PDF 및 복구 가능한 XRef PDF와 Windows Defender 일시 잠금 재시도를 지원합니다.
- **Windows 다운로드 안정화**　데일리 리딩, 온라인 미리보기, 딥 리서치 저장 시 Windows Defender 파일 잠금 충돌을 자동 재시도합니다.
- **모델 추론 호환성 및 리더 탭 안정화**　Zhipu, Claude, Gemini 모델에서 추론 강도 사용 시 발생하던 `capability_mismatch` 오류를 수정했고, 두 번째 문헌을 열 때 이전 탭으로 돌아가던 문제를 해결했습니다.
- **리서치 워크벤치 가이드 연속성 개선**　inoDive가 첫 단계 전에 샘플 프로젝트를 자동 생성하거나 재사용해 안내가 끊기지 않습니다.
- **Windows 10/11 데스크톱 개선**　Windows 10 둥근 모서리 복원, 드래그 버벅임을 유발하던 아크릴 폴백 제거, 트레이 왼쪽 클릭 시 메인 창 바로 열기(오른쪽 클릭 메뉴에 퀵 패널 유지), WebView2 비밀번호 입력란 중복 아이콘 숨김을 적용했습니다.

## 다운로드 및 설치

Windows 10 또는 Windows 11(x64)에서는 [Windows x64 설치 파일](https://github.com/YociLam/aPaper/releases/download/v0.2.1-b1012/aPaper-0.2.1-b1012-windows-x64-setup.exe)([MSI](https://github.com/YociLam/aPaper/releases/download/v0.2.1-b1012/aPaper-0.2.1-b1012-windows-x64.msi))을 다운로드해 실행하세요. 기존 0.2.0 Windows x64 사용자는 앱 내 업데이트로 바로 업그레이드할 수 있습니다. Windows ARM64 및 macOS 0.2.1 패키지는 빌드가 완료되는 대로 동일한 릴리스에 추가됩니다. 자세한 내용은 [설치 가이드](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)를 참고하세요.

## 전체 변경 이력

릴리스 내역은 [전체 변경 이력](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)에서 확인할 수 있습니다.
