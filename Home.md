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

2026-10-27 기준 개발 버전입니다. Rust 93개 테스트와 간편 생성자·플러그인 계약 브라우저 테스트 20개를 통과했습니다. GFM 672개 예제의 HTML 구조 비교는 **585개 일치·87개 불일치**이며 87개는 렌더러의 확장 또는 정책상 차이로 전체 GFM과의 차이가 있다.

macOS Firefox의 실제 두벌식 입력과 조합 중 원격 변경을 검증했습니다. 320~768px 반응형 검증은 수행했으나 모바일 실기기·가상 키보드와 실제 다중 기기 TURN relay 경로는 미검증입니다.

[소스 코드](https://github.com/mson0129/sohjae) · [기준 커밋](https://github.com/mson0129/sohjae/tree/1b553b1fc71693fef68c84237b92f617518b73a0)

Wiki는 사용 안내이며, 세부 구현 계약은 저장소의 코드·테스트·docs를 함께 확인하세요.

## 최근 보강

- [독립 렌더러 WASM](Renderer): 편집 기능 없이 임베딩하는 뷰어 SDK.
- [GFM 구현·검증](GFM-Conformance) 및 [확장 또는 정책상의 차이로 인한 GFM 예제와의 불일치 결과](확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과).
- [편집 보강](Editor-Hardening): 문단 캐시·DOM 좌표 패치, 연속 입력 undo, 의미 보존 정규화, 접근성·정의 목록·코드 색상.
- 표 핸들의 드래그/키보드 순서 이동과 공유 리치·원본 통합을 구현했습니다.

## SDK API와 간편 통합

- [빠른 시작](Quick-Start): 생성자, 선택적 협업 플러그인, div 렌더러.
- [API 안정성](API-Stability), [단일 사용자 API](Single-User-API), [협업 프로토콜](Collaboration-Protocol).
- 렌더러·편집기·협업 WASM을 별도 배포하며, 협업 플러그인을 선택한 경우에만 협업 런타임을 로드합니다.

## 온라인 데모

[GitHub Pages 데모](https://mson0129.github.io/sohjae/)에서 렌더러·편집기·같은 페이지 내 협업 예제를 실행할 수 있습니다. main 푸시 시 GitHub Actions가 examples/를 검증하고 자동 배포합니다.

## 2026-10-26 편집 및 렌더러 개선

- 리치·하이브리드의 문단 경계 이동·병합, BR 이동·삭제, 자동 완성 닫힘 기호 뒤 Shift+Enter를 개선했습니다.
- 체크박스 라벨 배치·커서·Enter 분할과 HTML 기준 줄/문단 표시를 정리하고 읽기 전용 HTML 보기를 추가했습니다.
- 독립 렌더러는 편집 좌표용 section/span 및 속성을 제거한 HTML을 반환합니다. [렌더러 출력 정책](Renderer)을 참고하세요.
- 일반 편집기 56개·공유 편집기 32개 브라우저 검사를 통과했습니다. [상세 검증 기록](Validation)에 재현 범위와 제한을 기록했습니다.

## 2026-10-27 문단 입력 및 Firefox 연결 개선

- 강조 텍스트 앞의 Enter·Shift+Enter가 여는 Markdown 기호를 분리하지 않도록 수정했습니다.
- 본문 문단 끝 Enter는 `&nbsp;` 새 문단을 삽입하고 커서를 해당 문단으로 이동합니다.
- BR 뒤 원문 개행의 중복 줄바꿈과 뒤의 강조가 HTML 블록에 포함되는 문제를 수정했습니다.
- 협업 데모에 공개 STUN 기본값·ICE 서버 설정란과 구체적인 연결 실패 안내를 추가했습니다. 실제 macOS Firefox에서 연결·편집 전파를 확인했습니다.
- 일반 브라우저 58개·공유 브라우저 34개·협업 계약 11개 검사를 통과했습니다. 자세한 범위는 [검증 기록](Validation)을 참고하세요.

## 서버 없는 협업 데모

[협업 데모](https://mson0129.github.io/sohjae/sohjae_collaborator/)는 기본적으로 같은 페이지의 두 편집기를 서버 없이 연결합니다. 기존 협업 WASM·핸드셰이크·메시지 프레임을 사용하며 WebRTC와 구분하여 표시합니다. 실제 RTCDataChannel 시험은 연결 방식에서 WebRTC를 선택하세요. 다른 기기 연결에는 호스트의 시그널링·인증과 환경에 따른 TURN이 필요합니다.

Firefox에서 양쪽 편집 동기화를 확인했으며 Node 협업 계약 12개와 배포 예제 검증을 통과했습니다. [연결 방식과 제한](Collaboration), [검증 기록](Validation)을 참고하세요.

## 커서 경계 및 순수 HTML 출력 개선

인라인 서식과 제목의 커서 경계를 파서 좌표 기준으로 계산합니다. 서식 시작 Backspace의 기호 손상과 제목 끝 Enter의 문단 삽입을 보강했습니다. [커서 경계 설계](Caret-Boundaries)에 동작과 보호 범위를 기록했습니다.

굵게 Markdown은 strong으로 출력합니다. HTML 보기는 커서 추적 section/span·속성과 table_scroll div를 제거하고, 외부 패키지 없이 블록 구조를 두 칸으로 들여쓰기합니다. 인라인 공백과 코드 내용은 보존합니다. 독립 렌더러도 표를 직접 출력합니다.

최종 검증은 일반 브라우저 64개·공유 브라우저 35개·Rust 93개·협업 계약 12개 및 포매터·API·배포 자산 검사 통과입니다. [검증 기록](Validation)을 참고하세요.

- [편집 안정성 · 원문 좌표 · 협업 초안](Editing-Stability)

- [생성자 옵션 체험](https://mson0129.github.io/sohjae/options.html): 툴바 표시·아이콘 순서 등 생성 옵션을 직접 실행하고 코드를 복사합니다.
