# Sohjae

Sohjae는 다른 웹 프로젝트에 임베딩하는 Rust/WebAssembly Markdown 편집기입니다. 외부 Rust crate·JavaScript 패키지·편집기 프레임워크 없이 Rust 표준 라이브러리와 브라우저 기본 API로 구현합니다. MIT 라이선스를 사용합니다.

리치·하이브리드·Markdown 모드와 전체 원본 화면을 제공하며, 같은 UI를 공유 문서 코어에 연결할 수 있습니다.

## 문서 안내

| 페이지 | 내용 |
| --- | --- |
| [시작하기](https://github.com/mson0129/sohjae/wiki/Getting-Started) | 설치, 빌드, 실행, 데모 경로 |
| [편집기 사용법](https://github.com/mson0129/sohjae/wiki/Editor-Guide) | 모드, 표 선택, 저장, 한글 입력 |
| [지원 문법](https://github.com/mson0129/sohjae/wiki/Markdown-Support) | 기본·확장 문법과 지원 경계 |
| [임베딩 API](https://github.com/mson0129/sohjae/wiki/Embedding-API) | 생성, 이벤트, 선택 좌표, 라이프사이클 |
| [설정](https://github.com/mson0129/sohjae/wiki/Configuration) | 모드, 문법 노출, 첨부, 레이아웃 |
| [협업 통합](https://github.com/mson0129/sohjae/wiki/Collaboration) | 복제본, 표 ID, WebRTC, 초안 충돌 |
| [아키텍처](https://github.com/mson0129/sohjae/wiki/Architecture) | Rust/WASM과 브라우저 계층 |
| [검증 결과](https://github.com/mson0129/sohjae/wiki/Validation) | GFM 전체 예제, 실제 두벌식, 모바일 범위 |
| [개발 및 기여](https://github.com/mson0129/sohjae/wiki/Development) | 테스트, 패키징, 변경 원칙 |
| [문제 해결](https://github.com/mson0129/sohjae/wiki/Troubleshooting) | 설치·실행·협업 관련 질문 |
| [남은 작업](https://github.com/mson0129/sohjae/wiki/Roadmap) | 미완료 기능과 검증 범위 |

## 현재 상태

2026-10-23 기준 개발 버전입니다. Rust 65개, 브라우저 56개 테스트를 통과했습니다. GFM 672개 예제의 HTML 구조 비교는 **262개 일치·410개 불일치**이며 전체 GFM 적합성 완료 상태가 아닙니다.

macOS Firefox의 실제 두벌식 입력과 조합 중 원격 변경을 검증했습니다. 320~768px 반응형 검증은 수행했으나 모바일 실기기·가상 키보드와 실제 다중 기기 TURN relay 경로는 미검증입니다.

[소스 코드](https://github.com/mson0129/sohjae) · [기준 커밋](https://github.com/mson0129/sohjae/tree/b78078fcbf7559fa112d1bfcfea48d133f7970a9)

Wiki는 사용 안내이며, 세부 구현 계약은 저장소의 코드·테스트·docs를 함께 확인하세요.
