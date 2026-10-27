# 문제 해결

## zsh에서 rustup을 찾지 못해요

Rust 설치가 끝났다면 새 터미널을 열거나 다음 명령을 실행합니다.

```sh
source "$HOME/.cargo/env"
rustup target list --installed
```

목록에 `wasm32-unknown-unknown`이 없다면 `rustup target add wasm32-unknown-unknown`을 실행하세요.

## WASM 로드가 실패해요

`sh scripts/build.sh`를 실행해 `web/sohjae_core.wasm`을 생성하세요. 파일을 직접 여는 대신 Python 서버로 접속합니다. 호스트 서버에서는 WASM을 `application/wasm`, JS를 JavaScript MIME으로 제공해야 합니다.

## STUN/TURN만 설정하면 다른 사람이 접속하나요?

STUN/TURN은 연결 경로 구성입니다. 방과 참가자 인증, 문서 접근 권한, SDP/ICE 시그널링, 같은 document_id와 연산 로그 배포는 호스트 앱이 제공해야 합니다. 현재 데모는 같은 페이지의 두 복제본을 연결합니다.

## 참가자가 들어오면 문서 내용이 두 번 생겨요

여러 참가자가 같은 초기 Markdown을 각자 삽입하지 않았는지 확인하세요. 최초 생성자가 한 번만 seed하고 다른 참가자는 그 연산 로그를 병합해야 합니다. 각 참가자의 actor_id는 달라야 합니다.

## 원본 표 수정이 다른 화면에 반영되지 않아요

불완전한 표는 로컬 초안으로 남을 수 있습니다. 상태 표시와 `get_pending_draft()`를 확인하세요. 원격 변경과 충돌했다면 초안을 보관하고 `discard_pending_draft()`로 최신 공유 문서에 돌아옵니다. 헤더보다 셀이 많은 원본 표는 내용 보존을 위해 구조 도구가 비활성일 수 있습니다.

## 표 핸들로 행이나 열이 이동하지 않아요

현재 핸들은 클릭·드래그 선택용입니다. 순서 이동 기능은 아직 없습니다.

## 위첨자·아래첨자 Markdown을 지원하나요?

`H~2~O`는 `H<sub>2</sub>O`, `X^2^`는 `X<sup>2</sup>`로 변환합니다. 리치·하이브리드 편집과 도구 막대의 아래첨자·위첨자 버튼도 지원합니다. 코드 내부·이스케이프·각주·이중 tilde 취소선은 구분합니다.

## GFM 검사가 성공했는데 모든 예제가 맞지 않아요

build의 검사는 기존 일치 예제의 회귀를 막는 검사입니다. 현재 전체 672개 중 585개 일치·87개 불일치이며 완전한 GFM 적합성 통과를 의미하지 않습니다.
