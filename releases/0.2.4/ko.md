# aPaper 0.2.4

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/ko.md)

aPaper 0.2.4는 Windows 10/11 WebView2 및 macOS 14.6–15에서의 PDF 렌더링 오류를 긴급 수정하고, 대화 컨텍스트 압축 안정성을 전면 강화하며, 간결해진 글로벌 ino 플로팅 아일랜드와 권한 안내, 런타임 종속성 고속 미러 및 aPaper Cloud 폴백, 도서 라이브러리·워크벤치·설정 개선을 제공합니다.

## 새로운 기능

- **글로벌 ino 플로팅 아일랜드 및 권한 흐름**　설정을 단일 스위치로 간소화했으며, 글로벌 모드에서 macOS와 Windows의 활성 디스플레이 상단 중앙에 자연스럽게 배치됩니다. macOS 화면 기록 권한 안내와 Windows 1회 동의 절차를 추가했습니다.
- **웹 기반 도서 라이브러리 메타데이터 보강**　AI 모델이 설정된 경우 도서 앞부분과 웹 검색을 통해 정확한 소개와 메타데이터를 보강하며, 미설정 시 조용히 건너뜁니다.
- **설정 화면에 브라우저 확장「수동 설정」추가**　스토어 접속이 어려운 환경에서도 설정 › 구성 › 브라우저 사용에서 로컬 확장 프로그램을 바로 불러올 수 있습니다.

## 개선 사항

- **런타임 종속성 고속 미러 및 자동 폴백**　워크벤치 글꼴과 로컬 Sherpa-ONNX 음성 모델에 고속 미러를 우선 적용하고, 공식 URL과 LaTeX 준비 단계 프록시 전달을 유지하면서 aPaper Cloud 자동 폴백을 추가했습니다.
- **차분한 워크벤치 활동 및 명령 표시**　성공한 명령 실행을 자동 접기하고, 재시도로 복구된 오류를 숨기며, 접힌 활동 행의 빨간 실패 표시는 완전 실패 시에만 표시합니다.

## 버그 수정

- **PDF 렌더링 및 JBIG2/JPEG2000 디코딩 긴급 수정**　프로덕션 PDF.js와 워크벤치 워커를 레거시 polyfill 빌드로 전환하고 CSP에 `'wasm-unsafe-eval'`만 허용했습니다. Windows 10/11 WebView2 147 미만 및 macOS 14.6–15의 빈 페이지 오류와 JBIG2 스캔 페이지·JPEG2000 그림 누락을 해결합니다.
- **컨텍스트 압축 안정성 전면 개선**　추론 모델 출력 한도 초과, 대형 도구 결과 예산 초과, 엄격한 제목 검증, 일시적 프록시 오류 재시도 누락, 이미 소비된 도구 결과 잠금 등 6가지 실패 원인을 해결했습니다.

## 다운로드 및 설치

- **Windows 10 / 11 (x64)**: [Windows x64 설치 파일 다운로드](https://github.com/YociLam/aPaper/releases/download/v0.2.4-b1015/aPaper-0.2.4-b1015-windows-x64-setup.exe) 후 실행하세요.
- **Windows 11 (ARM64)**: [Windows ARM64 설치 파일 다운로드](https://github.com/YociLam/aPaper/releases/download/v0.2.4-b1015/aPaper-0.2.4-b1015-windows-arm64-setup.exe) 후 실행하세요.
- **macOS (Apple Silicon, macOS 14.6+)**: [macOS 설치 파일 다운로드](https://github.com/YociLam/aPaper/releases/download/v0.2.4-b1015/aPaper.dmg) 후 디스크 이미지를 열어 aPaper를 응용 프로그램 폴더로 드래그하세요.

기존 0.2.0–0.2.3 사용자는 앱 내에서 바로 업데이트할 수 있으며 기존 설치 경로와 데이터가 유지됩니다. 자세한 내용은 [설치 가이드](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)를 참고하세요.

## 전체 변경 기록

릴리스 기록은 [변경 로그](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)에서 확인할 수 있습니다.
