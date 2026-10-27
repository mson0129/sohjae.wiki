# Markdown 문법 → HTML 태그 대응표

독립 렌더러 `sohjae_render.wasm`의 읽기용 HTML 출력을 기준으로 정리했습니다. 아래 결과는 현재 로컬 WASM을 직접 실행하여 생성한 값입니다. 편집기의 HTML 보기 역시 공통 렌더러를 사용합니다.

편집 좌표 추적용 `section`, 텍스트 `span`, `data-start` 등의 속성과 표 스크롤용 `div`는 출력하지 않습니다. 코드 색상·알림·각주 등 의미나 표시 기능에 필요한 `span`·`div`는 남을 수 있습니다. HTML 문자열의 정확한 구조·공백·속성 순서는 안정 API 계약에 포함되지 않습니다.

## 블록 요소

문단·제목·목록·표처럼 문서 구조를 구성하는 문법입니다. 목록의 `li`와 표의 행·셀 등 내부 구조도 함께 표시합니다.

| 문법 | 주요 HTML 요소 | 실제 예제 |
| --- | --- | --- |
| 제목 | `h1–h6` | [1번](#example-1) |
| 밑줄형 제목 | `h1, h2` | [2번](#example-2) |
| 문단과 빈 줄 | `p` | [3번](#example-3) |
| 코드 블록 | `pre > code` | [11번](#example-11) |
| 인용문 | `blockquote > p` | [12번](#example-12) |
| 순서 없는 목록 | `ul > li` | [13번](#example-13) |
| 순서 있는 목록 | `ol > li` | [14번](#example-14) |
| 중첩 목록 | `li > ul > li` | [15번](#example-15) |
| 작업 목록 | `ul > li > input` | [16번](#example-16) |
| 수평선 | `hr` | [21번](#example-21) |
| 표·정렬 | `table > thead/tbody > tr > th/td` | [22번](#example-22) |
| 명시적 제목 ID | `h2[id]` (예제의 이동 링크는 인라인 `a`) | [23번](#example-23) |
| 각주 정의 | `div.footnote` (번호 `span`, 복귀 링크 `a` 포함) | [24번](#example-24) |
| 정의 목록 | `dl > dt/dd` | [25번](#example-25) |
| 알림 | `blockquote, span` | [26번](#example-26) |
| 접기 | `div > details > summary` | [27번](#example-27) |

## 인라인 요소

문단이나 제목 안에서 텍스트·링크·이미지·줄 바꿈을 표현합니다. `code`는 인라인 코드일 때 이 분류에 속하며, 코드 블록은 위의 `pre > code` 구조를 사용합니다.

| 문법 | 주요 HTML 요소 | 실제 예제 |
| --- | --- | --- |
| 명시적 줄 바꿈 | `br` | [5번](#example-5) |
| 굵게 | `strong` | [6번](#example-6) |
| 기울임 | `em` | [7번](#example-7) |
| 취소선 | `del` | [8번](#example-8) |
| 하이라이트 | `mark` | [9번](#example-9) |
| 인라인 코드 | `code` | [10번](#example-10) |
| 링크 | `a` | [17번](#example-17) |
| 참조 링크 | `a` | [18번](#example-18) |
| 자동 링크 | `a` | [19번](#example-19) |
| 이미지 | `img` | [20번](#example-20) |
| 아래첨자 | `sub` | [31번](#example-31) |
| 위첨자 | `sup` | [32번](#example-32) |
| 각주 참조 | `sup > a` (각주 정의는 블록 요소) | [24번](#example-24) |

## 전용 요소를 생성하지 않는 문법

| 문법 | 주요 HTML 요소 | 실제 예제 |
| --- | --- | --- |
| 일반 개행 | `p` 내부의 개행 텍스트 | [4번](#example-4) |
| 문자 참조·이스케이프 | `텍스트` | [28번](#example-28) |
| 이모지 단축어 | `텍스트` | [29번](#example-29) |
| 주석 | `출력 없음` | [30번](#example-30) |

블록·인라인 구분은 문서 구조와 기본 표시 역할을 설명하기 위한 것입니다. CSS의 `display` 설정에 따라 실제 표시 방식은 달라질 수 있습니다. 작업 목록의 `input`, 알림의 `span`처럼 블록 구조 안에 포함되는 인라인 요소는 해당 블록 행에도 함께 기재했습니다.

## 실제 변환 결과

아래 HTML은 코드로 표시합니다. GitHub Wiki가 HTML을 재해석하거나 제거하는 것을 피하기 위해 렌더링 화면 대신 렌더러 반환 문자열을 그대로 비교합니다.

<a name="example-1"></a>

### 1. 제목

원문:

~~~~markdown
# 제목 1

## 제목 2

###### 제목 6
~~~~

HTML:

~~~~html
<h1>제목 1</h1>
<h2>제목 2</h2>
<h6>제목 6</h6>
~~~~

<a name="example-2"></a>

### 2. 밑줄형 제목

원문:

~~~~markdown
제목 1
===

제목 2
---
~~~~

HTML:

~~~~html
<h1>제목 1</h1>
<h2>제목 2</h2>
~~~~

<a name="example-3"></a>

### 3. 문단과 빈 줄

원문:

~~~~markdown
첫 문단



다음 문단
~~~~

HTML:

~~~~html
<p>첫 문단</p>
<p>다음 문단</p>
~~~~

<a name="example-4"></a>

### 4. 일반 개행

원문:

~~~~markdown
첫 줄
다음 줄
~~~~

HTML:

~~~~html
<p>첫 줄
다음 줄</p>
~~~~

<a name="example-5"></a>

### 5. 명시적 줄 바꿈

원문:

~~~~markdown
첫 줄  
다음 줄
셋째 줄\
넷째 줄<br>다섯째 줄
~~~~

HTML:

~~~~html
<p>첫 줄<br>
다음 줄
셋째 줄<br>
넷째 줄<br>다섯째 줄</p>
~~~~

<a name="example-6"></a>

### 6. 굵게

원문:

~~~~markdown
**굵게**와 __굵게__
~~~~

HTML:

~~~~html
<p><strong>굵게</strong>와 <strong>굵게</strong></p>
~~~~

<a name="example-7"></a>

### 7. 기울임

원문:

~~~~markdown
*기울임*과 _기울임_
~~~~

HTML:

~~~~html
<p><em>기울임</em>과 <em>기울임</em></p>
~~~~

<a name="example-8"></a>

### 8. 취소선

원문:

~~~~markdown
~~취소선~~
~~~~

HTML:

~~~~html
<p><del>취소선</del></p>
~~~~

<a name="example-9"></a>

### 9. 하이라이트

원문:

~~~~markdown
==하이라이트==
~~~~

HTML:

~~~~html
<p><mark>하이라이트</mark></p>
~~~~

<a name="example-10"></a>

### 10. 인라인 코드

원문:

~~~~markdown
`const x = 1;`
~~~~

HTML:

~~~~html
<p><code>const x = 1;</code></p>
~~~~

<a name="example-11"></a>

### 11. 코드 블록

원문:

~~~~markdown
```js
const x = 1;
```
~~~~

HTML:

~~~~html
<pre><code data-language="js"><span class="code_line"><span class="syntax_keyword">const</span> x = <span class="syntax_number">1</span>;</span>
</code></pre>
~~~~

<a name="example-12"></a>

### 12. 인용문

원문:

~~~~markdown
> 인용문
>
> 다음 문단
~~~~

HTML:

~~~~html
<blockquote>
    <p>인용문</p>
    <p>다음 문단</p>
</blockquote>
~~~~

<a name="example-13"></a>

### 13. 순서 없는 목록

원문:

~~~~markdown
- 항목 A
- 항목 B
~~~~

HTML:

~~~~html
<ul>
    <li class="list_item">항목 A</li>
    <li class="list_item">항목 B</li>
</ul>
~~~~

<a name="example-14"></a>

### 14. 순서 있는 목록

원문:

~~~~markdown
3. 항목 A
4. 항목 B
~~~~

HTML:

~~~~html
<ol start="3">
    <li class="list_item">항목 A</li>
    <li class="list_item">항목 B</li>
</ol>
~~~~

<a name="example-15"></a>

### 15. 중첩 목록

원문:

~~~~markdown
- 상위
    - 하위
~~~~

HTML:

~~~~html
<ul>
    <li class="list_item">상위
        <ul>
            <li class="list_item">하위</li>
        </ul>
    </li>
</ul>
~~~~

<a name="example-16"></a>

### 16. 작업 목록

원문:

~~~~markdown
- [ ] 미완료
- [x] 완료
~~~~

HTML:

~~~~html
<ul>
    <li class="list_item"><input type="checkbox" aria-label="작업 완료" disabled> 미완료</li>
    <li class="list_item"><input type="checkbox" aria-label="작업 완료" checked disabled> 완료</li>
</ul>
~~~~

<a name="example-17"></a>

### 17. 링크

원문:

~~~~markdown
[링크](https://example.com "제목")
~~~~

HTML:

~~~~html
<p><a href="https://example.com" title="제목" rel="noopener noreferrer">링크</a></p>
~~~~

<a name="example-18"></a>

### 18. 참조 링크

원문:

~~~~markdown
[링크][ref]

[ref]: https://example.com "제목"
~~~~

HTML:

~~~~html
<p><a href="https://example.com" title="제목" rel="noopener noreferrer">링크</a></p>
~~~~

<a name="example-19"></a>

### 19. 자동 링크

원문:

~~~~markdown
<https://example.com>

www.example.com
~~~~

HTML:

~~~~html
<p><a href="https://example.com" rel="noopener noreferrer">https://example.com</a></p>
<p><a href="https://www.example.com" rel="noopener noreferrer">www.example.com</a></p>
~~~~

<a name="example-20"></a>

### 20. 이미지

원문:

~~~~markdown
![대체 텍스트](image.png "제목")
~~~~

HTML:

~~~~html
<p><img src="image.png" alt="대체 텍스트" title="제목" loading="lazy"></p>
~~~~

<a name="example-21"></a>

### 21. 수평선

원문:

~~~~markdown
---
~~~~

HTML:

~~~~html
<hr>
~~~~

<a name="example-22"></a>

### 22. 표·정렬

원문:

~~~~markdown
| 왼쪽 | 가운데 | 오른쪽 |
| :--- | :---: | ---: |
| A | B | C |
~~~~

HTML:

~~~~html
<table aria-label="표">
    <thead>
        <tr>
            <th scope="col" class="align_left" aria-label="1행 1열 머리글">왼쪽</th>
            <th scope="col" class="align_center" aria-label="1행 2열 머리글">가운데</th>
            <th scope="col" class="align_right" aria-label="1행 3열 머리글">오른쪽</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td class="align_left" aria-label="2행 1열">A</td>
            <td class="align_center" aria-label="2행 2열">B</td>
            <td class="align_right" aria-label="2행 3열">C</td>
        </tr>
    </tbody>
</table>
~~~~

<a name="example-23"></a>

### 23. 명시적 제목 ID

원문:

~~~~markdown
## 제목 {#custom}

[이동](#custom)
~~~~

HTML:

~~~~html
<h2 id="custom">제목</h2>
<p><a href="#custom" rel="noopener noreferrer">이동</a></p>
~~~~

<a name="example-24"></a>

### 24. 각주

원문:

~~~~markdown
본문[^note]

[^note]: 각주 내용
~~~~

HTML:

~~~~html
<p>본문<sup><a id="ref-note" href="#fn-note">[1]</a></sup></p>
<div class="footnote" id="fn-note"><span>[1] </span>각주 내용<a href="#ref-note" aria-label="각주 참조로 돌아가기">↩</a></div>
~~~~

<a name="example-25"></a>

### 25. 정의 목록

원문:

~~~~markdown
용어
: 정의
~~~~

HTML:

~~~~html
<dl>
    <dt>용어</dt>
    <dd>정의</dd>
</dl>
~~~~

<a name="example-26"></a>

### 26. 알림

원문:

~~~~markdown
> [!NOTE]
> 알림 내용
~~~~

HTML:

~~~~html
<blockquote><span class="alert_label alert_note">NOTE</span>
    <p>알림 내용</p>
</blockquote>
~~~~

<a name="example-27"></a>

### 27. 접기

원문:

~~~~markdown
<details>
<summary>제목</summary>

내용

</details>
~~~~

HTML:

~~~~html
<div>
    <details>
        <summary>제목</summary>

내용
    </details>
</div>
~~~~

<a name="example-28"></a>

### 28. 문자 참조·이스케이프

원문:

~~~~markdown
&nbsp; &ensp; &emsp; &amp; \*별표\*
~~~~

HTML:

~~~~html
<p>      &amp; *별표*</p>
~~~~

<a name="example-29"></a>

### 29. 이모지 단축어

원문:

~~~~markdown
:smile:
~~~~

HTML:

~~~~html
<p>😄</p>
~~~~

<a name="example-30"></a>

### 30. 주석

원문:

~~~~markdown
<!-- 주석 -->
~~~~

HTML:

~~~~html
<!-- 빈 출력 -->
~~~~

<a name="example-31"></a>

### 31. 아래첨자

원문:

~~~~markdown
H~2~O
~~~~

HTML:

~~~~html
<p>H<sub>2</sub>O</p>
~~~~

<a name="example-32"></a>

### 32. 위첨자

원문:

~~~~markdown
X^2^
~~~~

HTML:

~~~~html
<p>X<sup>2</sup></p>
~~~~

## 해석 및 정책

- 블록 요소 사이에는 개행 문자 `\n`을 포함합니다. 예를 들어 연속 제목은 `</h1>\n<h2>`로 반환합니다. 인라인 요소 사이에 개행을 추가하지 않으며 `pre` 내부의 원문 공백·개행은 보존합니다.
- 중첩된 블록 요소는 깊이마다 공백 4칸으로 들여씁니다. 인라인 내용만 있는 블록은 같은 줄에 유지합니다. `pre` 안의 코드에는 들여쓰기를 추가하지 않습니다.

- 굵게는 `b` 대신 의미론적 태그 `strong`을 사용합니다.
- 여러 빈 줄은 문단 구분으로 처리하며 빈 줄 수만큼 `p`나 `br`을 추가하지 않습니다. 문단 안 일반 개행은 개행 텍스트로 유지하며 `br`을 추가하지 않습니다. 줄 끝 두 공백·역슬래시 또는 허용된 `<br>`를 사용하면 `br`로 출력합니다.
- 표 구분자 위는 `thead > tr > th`, 아래는 `tbody > tr > td`입니다. 데이터가 없어도 빈 `tbody`를 유지합니다. 정렬은 `align_left`, `align_center`, `align_right` 클래스로 표현하므로 스타일시트가 필요합니다.
- 작업 목록의 체크박스는 읽기용 출력에서 `disabled`입니다.
- 제목의 일반 자동 ID는 생략하며 명시한 ID와 문서 내부 링크가 참조하는 ID는 유지합니다.
- 링크 정의 자체와 주석은 읽기용 본문에 표시하지 않습니다.
- 문자 참조와 이모지는 텍스트로 처리되며 전용 HTML 태그가 생기지 않습니다.
- 아래첨자 `~내용~`는 `sub`, 위첨자 `^내용^`는 `sup`로 렌더링합니다. `~~내용~~`는 기존 취소선 `del`로 유지합니다. 첨자는 빈 내용·앞뒤 공백·개행을 허용하지 않으며 내부 공백은 허용합니다. 코드 안과 이스케이프한 구분자는 텍스트로 남습니다. 각주 `[^이름]`의 `sup > a`와는 별도 문법입니다.
- 편집기 도구 막대의 아래첨자·위첨자 버튼 또는 `execute_command('subscript')`, `execute_command('superscript')`로 선택 내용을 감쌀 수 있습니다. 리치 DOM 편집과 하이브리드 문법 표시에도 적용됩니다.
- 기준 문법: [Markdown Guide의 Subscript·Superscript](https://www.markdownguide.org/extended-syntax/#subscript). GFM 표준 자체에 포함된 문법이라는 의미는 아닙니다.
- 원본 HTML은 허용 태그·속성·URL 정책을 거칩니다. 임의 HTML이나 스크립트를 그대로 삽입하지 않습니다.
- 이 문서는 현재 출력 설명이며 전체 GFM과 동일하다는 선언은 아닙니다. 확장 및 정책 차이는 [GFM 예제 비교](확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)를 참고하세요.

검증 기준: 2026-10-27, [렌더러 소스](https://github.com/mson0129/sohjae/blob/main/src/markdown.rs) · [렌더러 사용법](Renderer)
