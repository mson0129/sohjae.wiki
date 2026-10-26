# 개발 및 기여

## 구성

- `src/`: Rust 파서·편집 코어·WASM ABI.
- `src/collab/`: 공유 문서 모델·SCV2 codec·Markdown 투영.
- `web/`: 브라우저 UI·스타일·클립보드와 데모.
- `web/collab/`: 복제본 API·공유 UI 어댑터·WebRTC 전송.
- `tests/`: Rust 회귀 검사 및 고정 GFM fixture.
- `docs/`: 세부 설계·계약·검증 기록.

외부 Rust crate·JavaScript 패키지 없이 구현하며 설정과 API 이름은 기존 snake_case 규칙을 따릅니다.

## 검사

```sh
sh scripts/build.sh
node scripts/check_wasm.mjs
node scripts/check_collab.mjs
python3 scripts/serve.py --port 8080
```

브라우저에서 `/tests.html`, `/collab/tests.html`, `/collab/rich-tests.html`을 실행합니다. 자동 검사와 실제 OS IME·실기기 검사는 구분해 기록합니다.

GFM baseline 갱신은 개선 결과를 검토한 뒤 `python3 scripts/audit_gfm.py --update-baseline`으로 수행합니다. 알려진 불일치를 숨기기 위해 비교 기준을 완화하지 않습니다.

## 패키징

```sh
sh scripts/package.sh
```

산출물은 `dist/sohjae-0.1.0.tgz`입니다. `dist`, `target`, 생성 WASM과 보존 아카이브는 Git에서 제외됩니다. 협업 임베딩에는 `collab/editor_core.js`와 관련 모듈도 제공해야 합니다.

소스는 MIT 라이선스이며 공식 GFM fixture의 별도 CC BY-SA 4.0 출처 표기는 `tests/fixtures/NOTICE.md`를 따릅니다.

## 변경 시 주의점

선택 좌표는 UTF-8 바이트이며 JavaScript 문자열의 UTF-16 인덱스와 다릅니다. 협업 본문·셀·투영 Markdown의 좌표도 서로 구분합니다. 공유 편집에서 상대 앵커·자기 연산 undo·IME 중 DOM 보존을 유지하세요. 큰 문서에 대한 성능 보장은 아직 없습니다.

## 독립 SDK와 회귀 검사

`sh scripts/package.sh`는 editor와 renderer SDK를 갱신합니다. `sh scripts/package_renderer.sh`는 뷰어 전용 SDK만 만듭니다. `cargo run --offline --release --example benchmark_incremental`은 네이티브 문단 캐시 미세 측정이며 WASM 전달과 브라우저 레이아웃은 포함하지 않습니다. 현재 검사 집계와 명령은 [검증](Validation)을 참고하세요.

## 데모 자동 배포

main 푸시 시 Pages 워크플로가 `node scripts/check_examples.mjs --packaged-only`로 저장소에 포함된 WASM·Base64 companion·ABI 경계를 검증한 뒤 examples/를 배포합니다. 로컬 전체 빌드에서는 기존 명령으로 web/의 새 빌드 결과와의 일치까지 검사합니다. 배포 CI는 로컬 빌드 산출물을 요구하지 않습니다.
