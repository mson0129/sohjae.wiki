# 검증 결과

2026-10-24 기준 현재 결과입니다. 이전 단계의 검사 수와 현재 미완료 항목을 혼동하지 않도록 최신 결과를 요약합니다.

| 검사 | 결과 |
| --- | --- |
| Rust | 92개 통과 |
| 기존 편집기 브라우저 | 40개 통과 |
| 공유 리치·원본 브라우저 | 22개 통과 |
| 로컬 실제 WebRTC 전송 | 8개 통과 |
| GFM 구조 비교 | 585/672 일치, 87개 불일치 |
| 정규화 | 공식 672개 의미 보존·멱등성 검사 |
| 문단 캐시 | 공식 672개 원문 좌표 포함 전체 출력 동등성 검사 |
| 배포 | editor/renderer WASM, Node ABI·독립 렌더러 검사, 두 SDK 패키지 확인 |

[편집 보강과 측정 범위](Editor-Hardening), [GFM 구현](GFM-Conformance), [잔여 정책 근거](GFM-Policy-Review)를 확인하세요. GFM 불일치를 면제하거나 비교를 완화하지 않았습니다. 전체 적합성 인증은 아닙니다.

macOS Firefox 실제 두벌식과 조합 중 원격 변경은 이전 단계에서 검증했습니다. 현재의 브라우저 회귀 검사는 in-app 브라우저 기반이며 모바일 viewport는 실기기 키보드·터치 검증이 아닙니다. 실제 TURN 다중 기기, 다른 OS/브라우저 입력기, 스크린 리더 음성 출력은 별도 범위입니다. VoiceOver 음성 출력은 사용자 요청에 따라 이번 검사에서 제외했습니다.

```sh
sh scripts/package.sh
node scripts/check_wasm.mjs
node scripts/check_collab.mjs
cargo run --offline --release --example benchmark_incremental
python3 scripts/serve.py --port 8080
```

브라우저 경로: `/tests.html`, `/collab/rich-tests.html`, `/collab/tests.html`, `/gfm-audit.html`.
