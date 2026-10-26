# 시작하기

## 준비

Rust(rustup 및 Cargo), Python 3가 필요합니다. Node.js는 실제 WASM ABI 검사와 성능 측정에 사용합니다. 현재 확인한 환경은 macOS이며 다른 OS의 전체 실행 조합은 미검증입니다.

zsh에서 `rustup`을 찾지 못하면 Rust 설치 후 새 터미널을 열거나 `source "$HOME/.cargo/env"`로 Cargo 환경을 불러오세요. 계속 실패하면 rustup 설치 여부와 PATH를 확인하세요.

```sh
git clone https://github.com/mson0129/sohjae.git
cd sohjae
rustup target add wasm32-unknown-unknown
sh scripts/build.sh
python3 scripts/serve.py --port 8080
```

빌드는 포맷·Rust 테스트·Clippy·WASM release·GFM 기존 통과 항목의 회귀 검사를 실행합니다. 기존 GFM 불일치 87개가 모두 해결되었다는 의미는 아닙니다. 생성되는 `web/sohjae_editor.wasm`은 Git 추적 대상이 아니므로 처음 실행할 때 빌드가 필요합니다.

## 실행 화면

서버를 실행한 컴퓨터의 브라우저에서 엽니다.

| 경로 | 내용 |
| --- | --- |
| `http://127.0.0.1:8080/` | 단일 사용자 편집기 |
| `/extended.html` | 확장 문법 예제 |
| `/collab/rich.html` | 리치·원본 협업 데모 |
| `/collab/index.html` | 협업 코어·연결 검증 |
| `/collab/ime.html` | 실제 OS 입력 이벤트 기록 |
| `/gfm-audit.html` | GFM 전체 예제 비교 |

표의 상대 경로는 모두 `http://127.0.0.1:8080` 뒤에 붙입니다. GitHub Wiki 자체에서 편집기가 실행되지는 않습니다.

협업 데모는 같은 페이지의 두 편집기를 실제 로컬 WebRTC 채널로 연결합니다. 다른 기기의 참가자 연결을 위한 방·로그인·시그널링 서버는 포함하지 않습니다. [협업 통합](https://github.com/mson0129/sohjae/wiki/Collaboration)을 참고하세요.

## 뷰어 전용 SDK

`sh scripts/package_renderer.sh`는 `dist/sohjae-renderer-0.1.0.tgz`를 만듭니다. `renderer.js`, `renderer.css`, `sohjae_render.wasm`을 배포하며 편집기 WASM을 요구하지 않습니다. [독립 렌더러 API](Renderer)를 참고하세요. 데모 경로는 `/renderer.html`입니다.

## 간편 생성자와 예제

[빠른 시작](Quick-Start)에서 `new Sohjae`, `plugins: ['collaboration']`, `new SeojaeRenderer` 사용법을 확인할 수 있습니다. `examples/sohjae_renderer`, `examples/sohjae_editor`, `examples/sohjae_collaborator`는 각각 실행 가능한 index.html과 WASM을 포함합니다.

## 설치 없이 실행

[공개 데모](https://mson0129.github.io/sohjae/)에서 렌더러, 단일 사용자 편집기, 협업 편집기를 실행할 수 있습니다. 협업 데모는 같은 페이지의 두 참가자를 연결하며, 다른 기기 간 연결에는 호스트의 시그널링·인증·ICE 설정이 필요합니다.
