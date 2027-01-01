# aPaper 0.2.5

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/ko.md)

aPaper 0.2.5는 에이전트 도구 및 질의 안정성을 강화하고, 실시간 프록시 장애 조치와 이어받기 업데이트를 도입하며, 40개 이상 신규 다학제 오픈 액세스 출판사의 앱 내 PDF 직접 다운로드, 데일리 리딩 통합 글로벌 검색, 워크벤치·지식 축적 카드·컨텍스트 메뉴 개선을 제공합니다.

## 새로운 기능

- **글로벌 검색에 '데일리 리딩' 통합 및 PDF 우선 웹 검색**　검색창의 웹 앞에 '데일리 리딩' 범위를 추가('전체'에 포함되며 데일리 리딩 화면에서 자동 우선 표시)하고, 공백이 포함된 arXiv ID(예: `arXiv 2612.14667`) 검색 오류를 수정했으며, 캐시된 문헌 팩을 포함한 PDF 우선 통합 웹 검색으로 업그레이드했습니다.
- **다학제 오픈 액세스 PDF 직접 다운로드 및 대규모 카탈로그 필터**　최신 클라우드 전 학문 카탈로그에 맞춰 40개 이상 오픈 액세스 출판사 호스트의 앱 내 PDF 직접 다운로드·캐시와 대규모 소스 필터링을 지원합니다.
- **설정 › 네트워크 및 프록시**　실시간 시스템 프록시 및 macOS PAC 추적, OS 루트 인증서 신뢰, 업데이트·논문·의존성 다운로드 시 프록시/직결 자동 장애 조치, `Range` 이어받기 업데이트를 지원합니다.
- **지식 축적 카드 '추가 요구사항' 및 반복 조정 루프**　지식 축적 카드 하단에 선택형 추가 요구사항 입력란을 추가해, 시작 전까지 카드 수정 요청·입력창·대기열 안내로 원하는 만큼 카드를 재조정할 수 있습니다.

## 개선 사항

- **워크벤치 빌드 완료 후 최신 PDF 즉시 표시**　수동 또는 어시스턴트 빌드로 생성된 최신 PDF를 미리보기 창에 바로 표시합니다.
- **워크벤치 리소스 다운로드 진행률 표시**　LaTeX(Tectonic) 패키지나 글꼴을 내려받을 때 좌측 상단 '작업 및 알림'에 실시간 진행률과 안내 문구를 표시합니다.
- **앱 전역 및 워크벤치 우클릭 메뉴 아이콘 통일**　문헌 라이브러리와 동일한 시맨틱 아이콘을 적용하고 불필요한 포털 래퍼를 정리했습니다.
- **내장 모델 그룹 기본 정책 동기화**　기본 모델 그룹 구성을 최신 클라우드 정책과 동기화했습니다.

## 버그 수정

- **에이전트 반복 호출 실패 및 빈 응답 대기 멈춤 수정**　동일 세션 내 도구/토론 반복 호출 실패와 질의 연속 실패로 인한 빈 '답변 대기 중' 멈춤 문제를 해결했습니다.
- **첨부 파일 포함 실행 중 안내의 잘못된 사용 중 오류 수정**　파일, Skill 또는 긴 텍스트가 포함된 실행 중 안내가 다음 안전 단계에서 매끄럽게 이어집니다.
- **프록시/VPN 환경 업데이트 및 리소스 다운로드 실패 수정**　브라우저에서는 정상인데 앱 내부 업데이트나 리소스 다운로드만 실패하던 문제를 개선했습니다.

## 다운로드 및 설치

- **Windows 10 / 11 (x64)**: [Windows x64 설치 파일 다운로드](https://github.com/YociLam/aPaper/releases/download/v0.2.5-b1016/aPaper-0.2.5-b1016-windows-x64-setup.exe) 후 실행하세요.
- **Windows 11 (ARM64)**: [Windows ARM64 설치 파일 다운로드](https://github.com/YociLam/aPaper/releases/download/v0.2.5-b1016/aPaper-0.2.5-b1016-windows-arm64-setup.exe) 후 실행하세요.
- **macOS (Apple Silicon, macOS 14.6+)**: [macOS 설치 파일 다운로드](https://github.com/YociLam/aPaper/releases/download/v0.2.5-b1016/aPaper.dmg) 후 디스크 이미지를 열어 aPaper를 응용 프로그램 폴더로 드래그하세요.

기존 0.2.0–0.2.4 macOS 및 Windows 사용자는 앱 내에서 바로 업데이트할 수 있습니다(기존 폴더와 데이터 유지). 자세한 내용은 [설치 가이드](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)를 참고하세요.

## 전체 변경 기록

릴리스 내역은 [변경 기록](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)에서 확인할 수 있습니다.
