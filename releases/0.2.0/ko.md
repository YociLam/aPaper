# aPaper 0.2.0

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/ko.md)

aPaper 0.2.0은 네이티브 데스크톱 워크스페이스를 전면 개편하여 문헌 읽기, 검색, 지식 구축, 논문 작성이 하나의 흐름으로 이어지도록 합니다.

## 새로운 기능

- **inoDive 가이드 읽기.** PDF 원문 페이지에 핵심 구간을 표시하며 단계적으로 해설하고 음성 읽기 및 사용자 지정 전사 API 설정을 지원합니다.
- **오프라인 네이티브 번역 및 인용 투영.** 새로운 네이티브 번역 엔진으로 원문과 번역문을 나란히 읽을 수 있으며, 답변의 인용을 번역된 문단으로 바로 연결합니다.
- **지식 베이스 2.0 및 인터랙티브 타임라인.** 연구 영역별로 노트와 발견을 정리하고 영역 간 양방향 연결과 전역 지식 그래프로 관계를 탐색할 수 있습니다. 하나의 영역에 여러 타임라인을 만들고 전환하며 연도·시기·트랙별 포커스와 대화 내용의 직접 지식화를 지원합니다.
- **논문 인사이트.** 선택한 언어로 핵심 질문, 방법론, 주요 근거, 적용 경계, 핵심 수치 및 권장 읽기 경로를 구조화해 요약합니다.
- **학술 라운드테이블.** 진행 에이전트가 여러 전문가 역할의 다중 라운드 토론을 조율하고, 필요에 따라 심층 문헌 검색과 연동해 외부 근거를 보강합니다.
- **심층 문헌 검색.** 질문, 라운드테이블, 지식 베이스에서 바로 다중 학술 소스를 검색해 로컬 라이브러리 밖의 관련 연구를 찾을 수 있습니다.
- **LaTeX 컴파일 내장 연구 워크벤치.** 별도 LaTeX 환경 설치 없이 편집기, 실시간 PDF 미리보기, 변경 사항 검토와 내장 컴파일을 한곳에서 사용할 수 있습니다.
- **Windows 10/11 (x64 및 ARM64) 네이티브 지원.** macOS와 함께 일반 Intel/AMD x64 PC 및 ARM64 PC용 네이티브 Windows 설치 프로그램을 제공합니다.
- **macOS 기존 라이브러리 일회성 자동 마이그레이션.** macOS용 0.2.0을 처음 실행할 때 `~/Documents/aPaper`에 기존 라이브러리가 있으면 논문, 폴더, 태그 및 PDF 첨부 파일을 백그라운드에서 한 번 자동으로 가져오며 원본 폴더는 수정하거나 삭제하지 않습니다.

## 개선 사항

- **설치 파일 대폭 경량화.** 구 번역 런타임을 제거하고 내장 리소스를 정리해 macOS 설치 파일 크기를 절반 가까이 줄였으며 실행과 논문 전환 속도를 높였습니다.
- **가져오기 및 마이그레이션 개선.** PDF, 폴더 및 Zotero 라이브러리 가져오기에서 더 빠른 미리보기와 즉각적인 취소를 지원합니다.
- **새로운 공지 센터 및 앱 내 업데이트.** 카테고리별 공지 열람을 지원하며 새 데스크톱 코어에서 서명 검증 기반 앱 내 업데이트를 제공합니다.

## 업그레이드 안내

- **전체 패키지 업그레이드.** 0.2.0은 새로운 데스크톱 아키텍처로의 전환이므로 0.1.x에서의 차등 패치는 제공되지 않습니다. 앱 내 전체 업데이트 패키지 또는 아래 DMG를 통해 업그레이드하세요.
- **다시 로그인.** 0.1.x에서 업그레이드한 후 계정 기능을 사용하는 경우 한 번 다시 로그인해 주세요.

## 다운로드 및 설치

macOS 14.6 이상을 사용하는 Apple Silicon Mac에서 [macOS용 DMG를 다운로드](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper.dmg)하고 열어 aPaper를 응용 프로그램 폴더로 드래그하세요. 이전 버전에서 수동으로 업데이트하려면 aPaper를 종료한 뒤 기존 앱을 교체하세요. `~/Documents/aPaper`에 기존 라이브러리가 있으면 0.2.0 최초 실행 시 한 번 자동으로 가져옵니다.

Windows 10/11에서는 일반 Intel/AMD PC용 [Windows x64 설치 프로그램](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-x64-setup.exe)([MSI](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-x64.msi)) 또는 ARM64 PC용 [Windows ARM64 설치 프로그램](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-arm64-setup.exe)([MSI](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-arm64.msi))을 다운로드해 실행하세요. [설치 안내](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)를 참고하세요.

## 전체 변경 기록

[버전별 변경 기록](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)을 확인하세요.
