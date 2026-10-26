# 확장 또는 정책상의 차이로 인한 GFM 예제와의 불일치 결과

2026-10-23: 동일 비교에서 **585/672 일치, 87개 불일치**다. 아래는 자동 진단 분류와 별도로 원문·기대·실제 출력을 검토한 잔여 예제 목록이다. 합격 예제로 면제하거나 비교를 완화하지 않는다. 각 항목은 적어도 하나의 유지 중인 정책/확장 차이가 있다는 기록이며, 정책을 변경하면 자동으로 모두 통과한다거나 잠재적인 혼합 파싱 문제가 전혀 없다는 보장은 아니다.

| 유지하는 동작 | 건수 | 예제 ID | 근거 |
| --- | ---: | --- | --- |
| Front Matter 확장 우선순위 | 2 | [66](#example-66), [68](#example-68) | 문서 첫 --- 쌍을 Front Matter로 처리한다. |
| URL 허용 목록 | 11 | [171](#example-171), [316](#example-316), [317](#example-317), [508](#example-508), [510](#example-510), [604](#example-604), [606](#example-606), [607](#example-607), [609](#example-609), [611](#example-611), [628](#example-628) | 원문의 역슬래시, 허용하지 않는 scheme, 첫 경로의 colon을 차단한다. 628의 FTP도 이 정책에 포함된다. |
| 확장 자동 링크 활성화 | 4 | [610](#example-610), [616](#example-616), [619](#example-619), [620](#example-620) | 기본 CommonMark 자동 링크 예제도 GFM의 일반 URL·이메일 자동 링크가 켜진 상태에서 검사한다. |
| www 링크 HTTPS 기본값 | 7 | [621](#example-621), [622](#example-622), [623](#example-623), [624](#example-624), [625](#example-625), [626](#example-626), [627](#example-627) | GFM 기대값 http 대신 기존 https 기본값을 유지한다. 괄호·엔티티 접미사 경계는 수정했다. |
| 원본 a 속성 허용 목록 | 10 | [132](#example-132), [156](#example-156), [327](#example-327), [354](#example-354), [485](#example-485), [486](#example-486), [649](#example-649), [650](#example-650), [662](#example-662), [663](#example-663) | 원본 HTML의 a는 name 속성만 허용한다. Markdown 링크의 href 지원과 구분한다. |
| 주석 제거 | 2 | [146](#example-146), [645](#example-645) | 읽기 출력에서 HTML 주석을 제거한다. |
| 기타 원본 HTML 제한 | 51 | [118](#example-118), [119](#example-119), [120](#example-120), [121](#example-121), [122](#example-122), [123](#example-123), [124](#example-124), [125](#example-125), [126](#example-126), [127](#example-127), [128](#example-128), [129](#example-129), [130](#example-130), [131](#example-131), [133](#example-133), [134](#example-134), [136](#example-136), [137](#example-137), [138](#example-138), [139](#example-139), [140](#example-140), [141](#example-141), [142](#example-142), [143](#example-143), [144](#example-144), [145](#example-145), [147](#example-147), [149](#example-149), [150](#example-150), [151](#example-151), [153](#example-153), [154](#example-154), [155](#example-155), [157](#example-157), [158](#example-158), [159](#example-159), [160](#example-160), [170](#example-170), [500](#example-500), [503](#example-503), [532](#example-532), [544](#example-544), [632](#example-632), [633](#example-633), [634](#example-634), [636](#example-636), [642](#example-642), [646](#example-646), [647](#example-647), [648](#example-648), [652](#example-652) | 허용하지 않는 태그·선언·처리 명령을 실행 가능한 HTML로 출력하지 않고 원문으로 보존/표시한다. 관련 블록·인라인 구조 차이도 남는다. |

이번에 정책과 독립적으로 수정한 항목: 탭 열 계산과 원문 매핑, 여러 줄 setext, 들여쓰기/펜스 코드의 경계와 빈 줄, 인용문 lazy continuation, 중첩 목록의 loose 범위, 잘못된 인라인 링크의 참조 재해석, 목적지의 NBSP, 자동 링크 괄호·엔티티·메일 도메인, HTML 태그 문법 검증과 허용 HTML 블록의 문자 그대로 처리, 구조 주변 HTML 공백.

기존 정규화 테스트의 `<br />` 다음에는 빈 줄을 넣었다. GFM에서 독립된 HTML 태그 줄은 빈 줄 전까지 HTML 블록이므로, 뒤 문단의 hard break 변환을 검사하려면 블록을 먼저 끝내야 한다. 별도 회귀 검사는 HTML 블록 내부 Markdown이 정규화되지 않는 점과 문단 중간의 HTML 태그가 문단을 끊지 않는 점을 확인한다.

모든 예제의 원문과 출력: `web/gfm-results.json`. 출처·라이선스: `spec/NOTICE.md`.

## 87건의 실제 렌더링 결과 비교

87개는 렌더러의 확장 또는 정책상 차이로 전체 GFM과의 차이가 있다.

고정 GFM 0.29-gfm 예제의 기준 HTML과 `web/gfm-results.json`의 Sohjae HTML을 같은 브라우저·동일한 기본 스타일로 렌더링한 결과다. 이미지이므로 Wiki 자체의 HTML 정리 정책이 비교 결과를 바꾸지 않는다. 링크는 클릭하지 않았으며 스크립트 실행과 외부 리소스 로딩은 차단했다. 따라서 외부 이미지·리소스는 로드되지 않으며, 제품 테마의 시각 디자인 비교가 아니라 출력 내용과 구조의 비교다. 빈 결과도 그대로 표시한다. 각 항목에는 원문과 두 HTML 출력도 함께 기록한다.

출처: [cmark-gfm 공식 예제](https://github.com/github/cmark-gfm/blob/master/test/spec.txt), John MacFarlane 및 기여자. 예제와 이를 재현한 비교 결과는 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)을 따른다. 자세한 출처는 [NOTICE](https://github.com/mson0129/sohjae/blob/main/spec/NOTICE.md)를 참고한다.

<a id="example-66"></a>

### 예제 66 · Setext headings

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 66 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/66-gfm.jpg) | ![Sohjae 예제 66 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/66-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
---
Foo
---
Bar
---
Baz
```

GFM 기준 HTML

<pre><code>&lt;hr /&gt;
&lt;h2&gt;Foo&lt;/h2&gt;
&lt;h2&gt;Bar&lt;/h2&gt;
&lt;p&gt;Baz&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;12&quot; data-end=&quot;19&quot;&gt;&lt;h2 id=&quot;bar&quot; data-kind=&quot;heading&quot; data-start=&quot;12&quot; data-end=&quot;19&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;12&quot; data-end=&quot;15&quot;&gt;Bar&lt;/span&gt;&lt;/h2&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;20&quot; data-end=&quot;23&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;20&quot; data-end=&quot;23&quot;&gt;Baz&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-68"></a>

### 예제 68 · Setext headings

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 68 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/68-gfm.jpg) | ![Sohjae 예제 68 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/68-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
---
---
```

GFM 기준 HTML

<pre><code>&lt;hr /&gt;
&lt;hr /&gt;</code></pre>

Sohjae 출력 HTML

<pre><code></code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-118"></a>

### 예제 118 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 118 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/118-gfm.jpg) | ![Sohjae 예제 118 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/118-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<table><tr><td>
<pre>
**Hello**,

_world_.
</pre>
</td></tr></table>
```

GFM 기준 HTML

<pre><code>&lt;table&gt;&lt;tr&gt;&lt;td&gt;
&lt;pre&gt;
**Hello**,
&lt;p&gt;&lt;em&gt;world&lt;/em&gt;.
&lt;/pre&gt;&lt;/p&gt;
&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;68&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;68&quot;&gt;&amp;lt;table&amp;gt;&amp;lt;tr&amp;gt;&amp;lt;td&amp;gt;
&amp;lt;pre&amp;gt;
**Hello**,

_world_.
&amp;lt;/pre&amp;gt;
&amp;lt;/td&amp;gt;&amp;lt;/tr&amp;gt;&amp;lt;/table&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-119"></a>

### 예제 119 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 119 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/119-gfm.jpg) | ![Sohjae 예제 119 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/119-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<table>
  <tr>
    <td>
           hi
    </td>
  </tr>
</table>

okay.
```

GFM 기준 HTML

<pre><code>&lt;table&gt;
  &lt;tr&gt;
    &lt;td&gt;
           hi
    &lt;/td&gt;
  &lt;/tr&gt;
&lt;/table&gt;
&lt;p&gt;okay.&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;64&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;64&quot;&gt;&amp;lt;table&amp;gt;
  &amp;lt;tr&amp;gt;
    &amp;lt;td&amp;gt;
           hi
    &amp;lt;/td&amp;gt;
  &amp;lt;/tr&amp;gt;
&amp;lt;/table&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;66&quot; data-end=&quot;71&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;66&quot; data-end=&quot;71&quot;&gt;okay.&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-120"></a>

### 예제 120 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 120 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/120-gfm.jpg) | ![Sohjae 예제 120 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/120-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
 <div>
  *hello*
         <foo><a>
```

GFM 기준 HTML

<pre><code> &lt;div&gt;
  *hello*
         &lt;foo&gt;&lt;a&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;6&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;6&quot;&gt; &amp;lt;div&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;7&quot; data-end=&quot;34&quot;&gt;&lt;p&gt;&lt;em data-kind=&quot;italic&quot; data-start=&quot;9&quot; data-end=&quot;16&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;10&quot; data-end=&quot;15&quot;&gt;hello&lt;/span&gt;&lt;/em&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;16&quot; data-end=&quot;17&quot;&gt;
&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;26&quot; data-end=&quot;31&quot;&gt;&amp;lt;foo&amp;gt;&lt;/span&gt;&lt;a&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-121"></a>

### 예제 121 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 121 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/121-gfm.jpg) | ![Sohjae 예제 121 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/121-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
</div>
*foo*
```

GFM 기준 HTML

<pre><code>&lt;/div&gt;
*foo*</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;6&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;6&quot;&gt;&amp;lt;/div&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;7&quot; data-end=&quot;12&quot;&gt;&lt;p&gt;&lt;em data-kind=&quot;italic&quot; data-start=&quot;7&quot; data-end=&quot;12&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;8&quot; data-end=&quot;11&quot;&gt;foo&lt;/span&gt;&lt;/em&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-122"></a>

### 예제 122 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 122 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/122-gfm.jpg) | ![Sohjae 예제 122 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/122-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<DIV CLASS="foo">

*Markdown*

</DIV>
```

GFM 기준 HTML

<pre><code>&lt;DIV CLASS=&quot;foo&quot;&gt;
&lt;p&gt;&lt;em&gt;Markdown&lt;/em&gt;&lt;/p&gt;
&lt;/DIV&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;37&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;37&quot;&gt;&amp;lt;DIV CLASS=&amp;quot;foo&amp;quot;&amp;gt;

*Markdown*

&amp;lt;/DIV&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-123"></a>

### 예제 123 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 123 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/123-gfm.jpg) | ![Sohjae 예제 123 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/123-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<div id="foo"
  class="bar">
</div>
```

GFM 기준 HTML

<pre><code>&lt;div id=&quot;foo&quot;
  class=&quot;bar&quot;&gt;
&lt;/div&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;35&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;35&quot;&gt;&amp;lt;div id=&amp;quot;foo&amp;quot;
  class=&amp;quot;bar&amp;quot;&amp;gt;
&amp;lt;/div&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-124"></a>

### 예제 124 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 124 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/124-gfm.jpg) | ![Sohjae 예제 124 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/124-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<div id="foo" class="bar
  baz">
</div>
```

GFM 기준 HTML

<pre><code>&lt;div id=&quot;foo&quot; class=&quot;bar
  baz&quot;&gt;
&lt;/div&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;39&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;39&quot;&gt;&amp;lt;div id=&amp;quot;foo&amp;quot; class=&amp;quot;bar
  baz&amp;quot;&amp;gt;
&amp;lt;/div&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-125"></a>

### 예제 125 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 125 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/125-gfm.jpg) | ![Sohjae 예제 125 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/125-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<div>
*foo*

*bar*
```

GFM 기준 HTML

<pre><code>&lt;div&gt;
*foo*
&lt;p&gt;&lt;em&gt;bar&lt;/em&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;5&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;5&quot;&gt;&amp;lt;div&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;6&quot; data-end=&quot;11&quot;&gt;&lt;p&gt;&lt;em data-kind=&quot;italic&quot; data-start=&quot;6&quot; data-end=&quot;11&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;7&quot; data-end=&quot;10&quot;&gt;foo&lt;/span&gt;&lt;/em&gt;&lt;/p&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;13&quot; data-end=&quot;18&quot;&gt;&lt;p&gt;&lt;em data-kind=&quot;italic&quot; data-start=&quot;13&quot; data-end=&quot;18&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;14&quot; data-end=&quot;17&quot;&gt;bar&lt;/span&gt;&lt;/em&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-126"></a>

### 예제 126 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 126 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/126-gfm.jpg) | ![Sohjae 예제 126 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/126-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<div id="foo"
*hi*
```

GFM 기준 HTML

<pre><code>&lt;div id=&quot;foo&quot;
*hi*</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;18&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;4&quot;&gt;&amp;lt;div&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;4&quot; data-end=&quot;5&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;5&quot; data-end=&quot;7&quot;&gt;id&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;7&quot; data-end=&quot;13&quot;&gt;=&amp;quot;foo&amp;quot;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;13&quot; data-end=&quot;14&quot;&gt;
&lt;/span&gt;&lt;em data-kind=&quot;italic&quot; data-start=&quot;14&quot; data-end=&quot;18&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;15&quot; data-end=&quot;17&quot;&gt;hi&lt;/span&gt;&lt;/em&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-127"></a>

### 예제 127 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 127 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/127-gfm.jpg) | ![Sohjae 예제 127 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/127-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<div class
foo
```

GFM 기준 HTML

<pre><code>&lt;div class
foo</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;14&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;4&quot;&gt;&amp;lt;div&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;4&quot; data-end=&quot;5&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;5&quot; data-end=&quot;10&quot;&gt;class&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;10&quot; data-end=&quot;11&quot;&gt;
&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;11&quot; data-end=&quot;14&quot;&gt;foo&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-128"></a>

### 예제 128 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 128 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/128-gfm.jpg) | ![Sohjae 예제 128 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/128-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<div *???-&&&-<---
*foo*
```

GFM 기준 HTML

<pre><code>&lt;div *???-&amp;&amp;&amp;-&lt;---
*foo*</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;24&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;4&quot;&gt;&amp;lt;div&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;4&quot; data-end=&quot;5&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;5&quot; data-end=&quot;10&quot;&gt;*???-&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;10&quot; data-end=&quot;11&quot;&gt;&amp;amp;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;11&quot; data-end=&quot;12&quot;&gt;&amp;amp;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;12&quot; data-end=&quot;14&quot;&gt;&amp;amp;-&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;14&quot; data-end=&quot;18&quot;&gt;&amp;lt;---&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;18&quot; data-end=&quot;19&quot;&gt;
&lt;/span&gt;&lt;em data-kind=&quot;italic&quot; data-start=&quot;19&quot; data-end=&quot;24&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;20&quot; data-end=&quot;23&quot;&gt;foo&lt;/span&gt;&lt;/em&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-129"></a>

### 예제 129 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 129 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/129-gfm.jpg) | ![Sohjae 예제 129 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/129-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<div><a href="bar">*foo*</a></div>
```

GFM 기준 HTML

<pre><code>&lt;div&gt;&lt;a href=&quot;bar&quot;&gt;*foo*&lt;/a&gt;&lt;/div&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;34&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;34&quot;&gt;&amp;lt;div&amp;gt;&amp;lt;a href=&amp;quot;bar&amp;quot;&amp;gt;*foo*&amp;lt;/a&amp;gt;&amp;lt;/div&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-130"></a>

### 예제 130 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 130 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/130-gfm.jpg) | ![Sohjae 예제 130 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/130-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<table><tr><td>
foo
</td></tr></table>
```

GFM 기준 HTML

<pre><code>&lt;table&gt;&lt;tr&gt;&lt;td&gt;
foo
&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;38&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;38&quot;&gt;&amp;lt;table&amp;gt;&amp;lt;tr&amp;gt;&amp;lt;td&amp;gt;
foo
&amp;lt;/td&amp;gt;&amp;lt;/tr&amp;gt;&amp;lt;/table&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-131"></a>

### 예제 131 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 131 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/131-gfm.jpg) | ![Sohjae 예제 131 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/131-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

````markdown
<div></div>
``` c
int x = 33;
```
````

GFM 기준 HTML

`<pre><code>&lt;div&gt;&lt;/div&gt;</code></pre> c
int x = 33;
```
````

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;11&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;11&quot;&gt;&amp;lt;div&amp;gt;&amp;lt;/div&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;12&quot; data-end=&quot;33&quot;&gt;&lt;pre data-kind=&quot;code_block&quot; data-start=&quot;12&quot; data-end=&quot;33&quot;&gt;&lt;code data-language=&quot;c&quot;&gt;&lt;span class=&quot;code_line&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;18&quot; data-end=&quot;29&quot;&gt;int x = 33;&lt;/span&gt;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;29&quot; data-end=&quot;30&quot;&gt;
&lt;/span&gt;&lt;/code&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-132"></a>

### 예제 132 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 132 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/132-gfm.jpg) | ![Sohjae 예제 132 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/132-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<a href="foo">
*bar*
</a>
```

GFM 기준 HTML

<pre><code>&lt;a href=&quot;foo&quot;&gt;
*bar*
&lt;/a&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;25&quot;&gt;&lt;a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;14&quot; data-end=&quot;21&quot;&gt;
*bar*
&lt;/span&gt;&lt;/a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;25&quot; data-end=&quot;26&quot;&gt;
&lt;/span&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-133"></a>

### 예제 133 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 133 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/133-gfm.jpg) | ![Sohjae 예제 133 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/133-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<Warning>
*bar*
</Warning>
```

GFM 기준 HTML

<pre><code>&lt;Warning&gt;
*bar*
&lt;/Warning&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;26&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;26&quot;&gt;&amp;lt;Warning&amp;gt;
*bar*
&amp;lt;/Warning&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-134"></a>

### 예제 134 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 134 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/134-gfm.jpg) | ![Sohjae 예제 134 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/134-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<i class="foo">
*bar*
</i>
```

GFM 기준 HTML

<pre><code>&lt;i class=&quot;foo&quot;&gt;
*bar*
&lt;/i&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;26&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;26&quot;&gt;&amp;lt;i class=&amp;quot;foo&amp;quot;&amp;gt;
*bar*
&amp;lt;/i&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-136"></a>

### 예제 136 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 136 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/136-gfm.jpg) | ![Sohjae 예제 136 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/136-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<del>
*foo*
</del>
```

GFM 기준 HTML

<pre><code>&lt;del&gt;
*foo*
&lt;/del&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;18&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;18&quot;&gt;&amp;lt;del&amp;gt;
*foo*
&amp;lt;/del&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-137"></a>

### 예제 137 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 137 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/137-gfm.jpg) | ![Sohjae 예제 137 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/137-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<del>

*foo*

</del>
```

GFM 기준 HTML

<pre><code>&lt;del&gt;
&lt;p&gt;&lt;em&gt;foo&lt;/em&gt;&lt;/p&gt;
&lt;/del&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;20&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;20&quot;&gt;&amp;lt;del&amp;gt;

*foo*

&amp;lt;/del&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-138"></a>

### 예제 138 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 138 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/138-gfm.jpg) | ![Sohjae 예제 138 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/138-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<del>*foo*</del>
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;del&gt;&lt;em&gt;foo&lt;/em&gt;&lt;/del&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;16&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;16&quot;&gt;&amp;lt;del&amp;gt;*foo*&amp;lt;/del&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-139"></a>

### 예제 139 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 139 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/139-gfm.jpg) | ![Sohjae 예제 139 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/139-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<pre language="haskell"><code>
import Text.HTML.TagSoup

main :: IO ()
main = print $ parseTags tags
</code></pre>
okay
```

GFM 기준 HTML

<pre><code>&lt;pre language=&quot;haskell&quot;&gt;&lt;code&gt;
import Text.HTML.TagSoup

main :: IO ()
main = print $ parseTags tags
&lt;/code&gt;&lt;/pre&gt;
&lt;p&gt;okay&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;114&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;114&quot;&gt;&amp;lt;pre language=&amp;quot;haskell&amp;quot;&amp;gt;&amp;lt;code&amp;gt;
import Text.HTML.TagSoup

main :: IO ()
main = print $ parseTags tags
&amp;lt;/code&amp;gt;&amp;lt;/pre&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;115&quot; data-end=&quot;119&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;115&quot; data-end=&quot;119&quot;&gt;okay&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-140"></a>

### 예제 140 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 140 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/140-gfm.jpg) | ![Sohjae 예제 140 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/140-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<script type="text/javascript">
// JavaScript example

document.getElementById("demo").innerHTML = "Hello JavaScript!";
</script>
okay
```

GFM 기준 HTML

<pre><code>&lt;script type=&quot;text/javascript&quot;&gt;
// JavaScript example

document.getElementById(&quot;demo&quot;).innerHTML = &quot;Hello JavaScript!&quot;;
&lt;/script&gt;
&lt;p&gt;okay&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;129&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;129&quot;&gt;&amp;lt;script type=&amp;quot;text/javascript&amp;quot;&amp;gt;
// JavaScript example

document.getElementById(&amp;quot;demo&amp;quot;).innerHTML = &amp;quot;Hello JavaScript!&amp;quot;;
&amp;lt;/script&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;130&quot; data-end=&quot;134&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;130&quot; data-end=&quot;134&quot;&gt;okay&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-141"></a>

### 예제 141 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 141 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/141-gfm.jpg) | ![Sohjae 예제 141 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/141-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<style
  type="text/css">
h1 {color:red;}

p {color:blue;}
</style>
okay
```

GFM 기준 HTML

<pre><code>&lt;style
  type=&quot;text/css&quot;&gt;
h1 {color:red;}

p {color:blue;}
&lt;/style&gt;
&lt;p&gt;okay&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;41&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;6&quot;&gt;&amp;lt;style&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;6&quot; data-end=&quot;7&quot;&gt;
&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;9&quot; data-end=&quot;13&quot;&gt;type&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;13&quot; data-end=&quot;25&quot;&gt;=&amp;quot;text/css&amp;quot;&amp;gt;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;25&quot; data-end=&quot;26&quot;&gt;
&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;26&quot; data-end=&quot;28&quot;&gt;h1&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;28&quot; data-end=&quot;29&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;29&quot; data-end=&quot;35&quot;&gt;{color&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;35&quot; data-end=&quot;41&quot;&gt;:red;}&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;43&quot; data-end=&quot;58&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;43&quot; data-end=&quot;44&quot;&gt;p&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;44&quot; data-end=&quot;45&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;45&quot; data-end=&quot;51&quot;&gt;{color&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;51&quot; data-end=&quot;58&quot;&gt;:blue;}&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;59&quot; data-end=&quot;67&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;59&quot; data-end=&quot;67&quot;&gt;&amp;lt;/style&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;68&quot; data-end=&quot;72&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;68&quot; data-end=&quot;72&quot;&gt;okay&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-142"></a>

### 예제 142 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 142 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/142-gfm.jpg) | ![Sohjae 예제 142 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/142-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<style
  type="text/css">

foo
```

GFM 기준 HTML

<pre><code>&lt;style
  type=&quot;text/css&quot;&gt;

foo</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;25&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;6&quot;&gt;&amp;lt;style&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;6&quot; data-end=&quot;7&quot;&gt;
&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;9&quot; data-end=&quot;13&quot;&gt;type&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;13&quot; data-end=&quot;25&quot;&gt;=&amp;quot;text/css&amp;quot;&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;27&quot; data-end=&quot;30&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;27&quot; data-end=&quot;30&quot;&gt;foo&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-143"></a>

### 예제 143 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 143 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/143-gfm.jpg) | ![Sohjae 예제 143 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/143-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
> <div>
> foo

bar
```

GFM 기준 HTML

<pre><code>&lt;blockquote&gt;
&lt;div&gt;
foo
&lt;/blockquote&gt;
&lt;p&gt;bar&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;13&quot;&gt;&lt;blockquote data-kind=&quot;quote&quot; data-start=&quot;0&quot; data-end=&quot;13&quot;&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;2&quot; data-end=&quot;7&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;2&quot; data-end=&quot;7&quot;&gt;&amp;lt;div&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;10&quot; data-end=&quot;13&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;10&quot; data-end=&quot;13&quot;&gt;foo&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;&lt;/blockquote&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;15&quot; data-end=&quot;18&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;15&quot; data-end=&quot;18&quot;&gt;bar&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-144"></a>

### 예제 144 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 144 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/144-gfm.jpg) | ![Sohjae 예제 144 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/144-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
- <div>
- foo
```

GFM 기준 HTML

<pre><code>&lt;ul&gt;
&lt;li&gt;
&lt;div&gt;
&lt;/li&gt;
&lt;li&gt;foo&lt;/li&gt;
&lt;/ul&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;13&quot;&gt;&lt;ul&gt;&lt;li class=&quot;list_item&quot; data-depth=&quot;0&quot; data-kind=&quot;list&quot; data-start=&quot;0&quot; data-end=&quot;7&quot;&gt;
&lt;section data-block=&quot;1&quot; data-start=&quot;2&quot; data-end=&quot;7&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;2&quot; data-end=&quot;7&quot;&gt;&amp;lt;div&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;
&lt;/li&gt;&lt;li class=&quot;list_item&quot; data-depth=&quot;0&quot; data-kind=&quot;list&quot; data-start=&quot;8&quot; data-end=&quot;13&quot;&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;10&quot; data-end=&quot;13&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;10&quot; data-end=&quot;13&quot;&gt;foo&lt;/span&gt;&lt;/section&gt;&lt;/li&gt;&lt;/ul&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-145"></a>

### 예제 145 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 145 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/145-gfm.jpg) | ![Sohjae 예제 145 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/145-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<style>p{color:red;}</style>
*foo*
```

GFM 기준 HTML

<pre><code>&lt;style&gt;p{color:red;}&lt;/style&gt;
&lt;p&gt;&lt;em&gt;foo&lt;/em&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;28&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;28&quot;&gt;&amp;lt;style&amp;gt;p{color:red;}&amp;lt;/style&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;29&quot; data-end=&quot;34&quot;&gt;&lt;p&gt;&lt;em data-kind=&quot;italic&quot; data-start=&quot;29&quot; data-end=&quot;34&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;30&quot; data-end=&quot;33&quot;&gt;foo&lt;/span&gt;&lt;/em&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-146"></a>

### 예제 146 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 146 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/146-gfm.jpg) | ![Sohjae 예제 146 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/146-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<!-- foo -->*bar*
*baz*
```

GFM 기준 HTML

<pre><code>&lt;!-- foo --&gt;*bar*
&lt;p&gt;&lt;em&gt;baz&lt;/em&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;23&quot;&gt;&lt;p&gt;&lt;em data-kind=&quot;italic&quot; data-start=&quot;12&quot; data-end=&quot;17&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;13&quot; data-end=&quot;16&quot;&gt;bar&lt;/span&gt;&lt;/em&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;17&quot; data-end=&quot;18&quot;&gt;
&lt;/span&gt;&lt;em data-kind=&quot;italic&quot; data-start=&quot;18&quot; data-end=&quot;23&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;19&quot; data-end=&quot;22&quot;&gt;baz&lt;/span&gt;&lt;/em&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-147"></a>

### 예제 147 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 147 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/147-gfm.jpg) | ![Sohjae 예제 147 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/147-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<script>
foo
</script>1. *bar*
```

GFM 기준 HTML

<pre><code>&lt;script&gt;
foo
&lt;/script&gt;1. *bar*</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;30&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;30&quot;&gt;&amp;lt;script&amp;gt;
foo
&amp;lt;/script&amp;gt;1. *bar*&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-149"></a>

### 예제 149 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 149 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/149-gfm.jpg) | ![Sohjae 예제 149 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/149-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<?php

  echo '>';

?>
okay
```

GFM 기준 HTML

<pre><code>&lt;?php

  echo &#x27;&gt;&#x27;;

?&gt;
&lt;p&gt;okay&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;5&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;5&quot;&gt;&amp;lt;?php&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;7&quot; data-end=&quot;18&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;9&quot; data-end=&quot;13&quot;&gt;echo&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;13&quot; data-end=&quot;14&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;14&quot; data-end=&quot;18&quot;&gt;&amp;#39;&amp;gt;&amp;#39;;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;20&quot; data-end=&quot;27&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;20&quot; data-end=&quot;22&quot;&gt;?&amp;gt;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;22&quot; data-end=&quot;23&quot;&gt;
&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;23&quot; data-end=&quot;27&quot;&gt;okay&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-150"></a>

### 예제 150 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 150 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/150-gfm.jpg) | ![Sohjae 예제 150 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/150-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<!DOCTYPE html>
```

GFM 기준 HTML

<pre><code>&lt;!DOCTYPE html&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;15&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;1&quot;&gt;&amp;lt;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;1&quot; data-end=&quot;9&quot;&gt;!DOCTYPE&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;9&quot; data-end=&quot;10&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;10&quot; data-end=&quot;15&quot;&gt;html&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-151"></a>

### 예제 151 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 151 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/151-gfm.jpg) | ![Sohjae 예제 151 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/151-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<![CDATA[
function matchwo(a,b)
{
  if (a < b && a < 0) then {
    return 1;

  } else {

    return 0;
  }
}
]]>
okay
```

GFM 기준 HTML

<pre><code>&lt;![CDATA[
function matchwo(a,b)
{
  if (a &lt; b &amp;&amp; a &lt; 0) then {
    return 1;

  } else {

    return 0;
  }
}
]]&gt;
&lt;p&gt;okay&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;76&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;1&quot;&gt;&amp;lt;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;1&quot; data-end=&quot;2&quot;&gt;!&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;2&quot; data-end=&quot;8&quot;&gt;[CDATA&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;8&quot; data-end=&quot;9&quot;&gt;[&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;9&quot; data-end=&quot;10&quot;&gt;
&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;10&quot; data-end=&quot;18&quot;&gt;function&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;18&quot; data-end=&quot;19&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;19&quot; data-end=&quot;31&quot;&gt;matchwo(a,b)&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;31&quot; data-end=&quot;32&quot;&gt;
&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;32&quot; data-end=&quot;33&quot;&gt;{&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;33&quot; data-end=&quot;34&quot;&gt;
&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;36&quot; data-end=&quot;38&quot;&gt;if&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;38&quot; data-end=&quot;39&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;39&quot; data-end=&quot;41&quot;&gt;(a&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;41&quot; data-end=&quot;42&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;42&quot; data-end=&quot;43&quot;&gt;&amp;lt;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;43&quot; data-end=&quot;44&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;44&quot; data-end=&quot;45&quot;&gt;b&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;45&quot; data-end=&quot;46&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;46&quot; data-end=&quot;47&quot;&gt;&amp;amp;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;47&quot; data-end=&quot;48&quot;&gt;&amp;amp;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;48&quot; data-end=&quot;49&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;49&quot; data-end=&quot;50&quot;&gt;a&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;50&quot; data-end=&quot;51&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;51&quot; data-end=&quot;52&quot;&gt;&amp;lt;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;52&quot; data-end=&quot;53&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;53&quot; data-end=&quot;55&quot;&gt;0)&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;55&quot; data-end=&quot;56&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;56&quot; data-end=&quot;60&quot;&gt;then&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;60&quot; data-end=&quot;61&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;61&quot; data-end=&quot;62&quot;&gt;{&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;62&quot; data-end=&quot;63&quot;&gt;
&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;67&quot; data-end=&quot;73&quot;&gt;return&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;73&quot; data-end=&quot;74&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;74&quot; data-end=&quot;76&quot;&gt;1;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;78&quot; data-end=&quot;88&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;80&quot; data-end=&quot;81&quot;&gt;}&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;81&quot; data-end=&quot;82&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;82&quot; data-end=&quot;86&quot;&gt;else&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;86&quot; data-end=&quot;87&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;87&quot; data-end=&quot;88&quot;&gt;{&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;90&quot; data-end=&quot;103&quot;&gt;&lt;pre data-kind=&quot;code_block&quot; data-start=&quot;90&quot; data-end=&quot;103&quot;&gt;&lt;code data-language=&quot;&quot;&gt;&lt;span class=&quot;code_line&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;94&quot; data-end=&quot;103&quot;&gt;return 0;&lt;/span&gt;&lt;/span&gt;
&lt;/code&gt;&lt;/pre&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;104&quot; data-end=&quot;118&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;106&quot; data-end=&quot;107&quot;&gt;}&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;107&quot; data-end=&quot;108&quot;&gt;
&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;108&quot; data-end=&quot;109&quot;&gt;}&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;109&quot; data-end=&quot;110&quot;&gt;
&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;110&quot; data-end=&quot;113&quot;&gt;]]&amp;gt;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;113&quot; data-end=&quot;114&quot;&gt;
&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;114&quot; data-end=&quot;118&quot;&gt;okay&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-153"></a>

### 예제 153 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 153 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/153-gfm.jpg) | ![Sohjae 예제 153 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/153-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
  <div>

    <div>
```

GFM 기준 HTML

<pre><code>  &lt;div&gt;
&lt;pre&gt;&lt;code&gt;&amp;lt;div&amp;gt;
&lt;/code&gt;&lt;/pre&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;7&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;7&quot;&gt;  &amp;lt;div&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;9&quot; data-end=&quot;18&quot;&gt;&lt;pre data-kind=&quot;code_block&quot; data-start=&quot;9&quot; data-end=&quot;18&quot;&gt;&lt;code data-language=&quot;&quot;&gt;&lt;span class=&quot;code_line&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;13&quot; data-end=&quot;18&quot;&gt;&amp;lt;div&amp;gt;&lt;/span&gt;&lt;/span&gt;
&lt;/code&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-154"></a>

### 예제 154 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 154 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/154-gfm.jpg) | ![Sohjae 예제 154 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/154-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
Foo
<div>
bar
</div>
```

GFM 기준 HTML

<pre><code>&lt;p&gt;Foo&lt;/p&gt;
&lt;div&gt;
bar
&lt;/div&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;3&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;3&quot;&gt;Foo&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;4&quot; data-end=&quot;20&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;4&quot; data-end=&quot;20&quot;&gt;&amp;lt;div&amp;gt;
bar
&amp;lt;/div&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-155"></a>

### 예제 155 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 155 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/155-gfm.jpg) | ![Sohjae 예제 155 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/155-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<div>
bar
</div>
*foo*
```

GFM 기준 HTML

<pre><code>&lt;div&gt;
bar
&lt;/div&gt;
*foo*</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;16&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;16&quot;&gt;&amp;lt;div&amp;gt;
bar
&amp;lt;/div&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;17&quot; data-end=&quot;22&quot;&gt;&lt;p&gt;&lt;em data-kind=&quot;italic&quot; data-start=&quot;17&quot; data-end=&quot;22&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;18&quot; data-end=&quot;21&quot;&gt;foo&lt;/span&gt;&lt;/em&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-156"></a>

### 예제 156 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 156 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/156-gfm.jpg) | ![Sohjae 예제 156 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/156-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
Foo
<a href="bar">
baz
```

GFM 기준 HTML

<pre><code>&lt;p&gt;Foo
&lt;a href=&quot;bar&quot;&gt;
baz&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;22&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;3&quot;&gt;Foo&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;3&quot; data-end=&quot;4&quot;&gt;
&lt;/span&gt;&lt;a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;18&quot; data-end=&quot;19&quot;&gt;
&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;19&quot; data-end=&quot;22&quot;&gt;baz&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-157"></a>

### 예제 157 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 157 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/157-gfm.jpg) | ![Sohjae 예제 157 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/157-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<div>

*Emphasized* text.

</div>
```

GFM 기준 HTML

<pre><code>&lt;div&gt;
&lt;p&gt;&lt;em&gt;Emphasized&lt;/em&gt; text.&lt;/p&gt;
&lt;/div&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;33&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;33&quot;&gt;&amp;lt;div&amp;gt;

*Emphasized* text.

&amp;lt;/div&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-158"></a>

### 예제 158 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 158 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/158-gfm.jpg) | ![Sohjae 예제 158 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/158-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<div>
*Emphasized* text.
</div>
```

GFM 기준 HTML

<pre><code>&lt;div&gt;
*Emphasized* text.
&lt;/div&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;31&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;31&quot;&gt;&amp;lt;div&amp;gt;
*Emphasized* text.
&amp;lt;/div&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-159"></a>

### 예제 159 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 159 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/159-gfm.jpg) | ![Sohjae 예제 159 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/159-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<table>

<tr>

<td>
Hi
</td>

</tr>

</table>
```

GFM 기준 HTML

<pre><code>&lt;table&gt;
&lt;tr&gt;
&lt;td&gt;
Hi
&lt;/td&gt;
&lt;/tr&gt;
&lt;/table&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;45&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;45&quot;&gt;&amp;lt;table&amp;gt;

&amp;lt;tr&amp;gt;

&amp;lt;td&amp;gt;
Hi
&amp;lt;/td&amp;gt;

&amp;lt;/tr&amp;gt;

&amp;lt;/table&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-160"></a>

### 예제 160 · HTML blocks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 160 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/160-gfm.jpg) | ![Sohjae 예제 160 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/160-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<table>

  <tr>

    <td>
      Hi
    </td>

  </tr>

</table>
```

GFM 기준 HTML

<pre><code>&lt;table&gt;
  &lt;tr&gt;
&lt;pre&gt;&lt;code&gt;&amp;lt;td&amp;gt;
  Hi
&amp;lt;/td&amp;gt;
&lt;/code&gt;&lt;/pre&gt;
  &lt;/tr&gt;
&lt;/table&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;63&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;63&quot;&gt;&amp;lt;table&amp;gt;

  &amp;lt;tr&amp;gt;

    &amp;lt;td&amp;gt;
      Hi
    &amp;lt;/td&amp;gt;

  &amp;lt;/tr&amp;gt;

&amp;lt;/table&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-170"></a>

### 예제 170 · Link reference definitions

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 170 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/170-gfm.jpg) | ![Sohjae 예제 170 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/170-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
[foo]: <bar>(baz)

[foo]
```

GFM 기준 HTML

<pre><code>&lt;p&gt;[foo]: &lt;bar&gt;(baz)&lt;/p&gt;
&lt;p&gt;[foo]&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;17&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;5&quot;&gt;[foo]&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;5&quot; data-end=&quot;6&quot;&gt;:&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;6&quot; data-end=&quot;7&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;7&quot; data-end=&quot;12&quot;&gt;&amp;lt;bar&amp;gt;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;12&quot; data-end=&quot;17&quot;&gt;(baz)&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;19&quot; data-end=&quot;24&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;19&quot; data-end=&quot;24&quot;&gt;[foo]&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-171"></a>

### 예제 171 · Link reference definitions

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 171 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/171-gfm.jpg) | ![Sohjae 예제 171 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/171-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
[foo]: /url\bar\*baz "foo\"bar\baz"

[foo]
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a href=&quot;/url%5Cbar*baz&quot; title=&quot;foo&amp;quot;bar\baz&quot;&gt;foo&lt;/a&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;37&quot; data-end=&quot;42&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;37&quot; data-end=&quot;42&quot;&gt;[foo]&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-316"></a>

### 예제 316 · Backslash escapes

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 316 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/316-gfm.jpg) | ![Sohjae 예제 316 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/316-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<http://example.com?find=\*>
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a href=&quot;http://example.com?find=%5C*&quot;&gt;http://example.com?find=\*&lt;/a&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;28&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;1&quot;&gt;&amp;lt;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;1&quot; data-end=&quot;5&quot;&gt;http&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;5&quot; data-end=&quot;24&quot;&gt;://example.com?find&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;24&quot; data-end=&quot;25&quot;&gt;=&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;25&quot; data-end=&quot;27&quot;&gt;*&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;27&quot; data-end=&quot;28&quot;&gt;&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-317"></a>

### 예제 317 · Backslash escapes

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 317 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/317-gfm.jpg) | ![Sohjae 예제 317 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/317-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<a href="/bar\/)">
```

GFM 기준 HTML

<pre><code>&lt;a href=&quot;/bar\/)&quot;&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;18&quot;&gt;&lt;a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;18&quot; data-end=&quot;19&quot;&gt;
&lt;/span&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-327"></a>

### 예제 327 · Entity and numeric character references

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 327 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/327-gfm.jpg) | ![Sohjae 예제 327 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/327-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<a href="&ouml;&ouml;.html">
```

GFM 기준 HTML

<pre><code>&lt;a href=&quot;&amp;ouml;&amp;ouml;.html&quot;&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;28&quot;&gt;&lt;a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;28&quot; data-end=&quot;29&quot;&gt;
&lt;/span&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-354"></a>

### 예제 354 · Code spans

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 354 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/354-gfm.jpg) | ![Sohjae 예제 354 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/354-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<a href="`">`
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a href=&quot;`&quot;&gt;`&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;13&quot;&gt;&lt;p&gt;&lt;a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;12&quot; data-end=&quot;13&quot;&gt;`&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-485"></a>

### 예제 485 · Emphasis and strong emphasis

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 485 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/485-gfm.jpg) | ![Sohjae 예제 485 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/485-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
**<a href="**">
```

GFM 기준 HTML

<pre><code>&lt;p&gt;**&lt;a href=&quot;**&quot;&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;15&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;1&quot;&gt;*&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;1&quot; data-end=&quot;2&quot;&gt;*&lt;/span&gt;&lt;a&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-486"></a>

### 예제 486 · Emphasis and strong emphasis

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 486 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/486-gfm.jpg) | ![Sohjae 예제 486 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/486-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
__<a href="__">
```

GFM 기준 HTML

<pre><code>&lt;p&gt;__&lt;a href=&quot;__&quot;&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;15&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;1&quot;&gt;_&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;1&quot; data-end=&quot;2&quot;&gt;_&lt;/span&gt;&lt;a&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-500"></a>

### 예제 500 · Links

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 500 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/500-gfm.jpg) | ![Sohjae 예제 500 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/500-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
[link](<foo
bar>)
```

GFM 기준 HTML

<pre><code>&lt;p&gt;[link](&lt;foo
bar&gt;)&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;17&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;7&quot;&gt;[link](&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;7&quot; data-end=&quot;11&quot;&gt;&amp;lt;foo&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;11&quot; data-end=&quot;12&quot;&gt;
&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;12&quot; data-end=&quot;17&quot;&gt;bar&amp;gt;)&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-503"></a>

### 예제 503 · Links

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 503 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/503-gfm.jpg) | ![Sohjae 예제 503 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/503-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
[a](<b)c
[a](<b)c>
[a](<b>c)
```

GFM 기준 HTML

<pre><code>&lt;p&gt;[a](&amp;lt;b)c
[a](&amp;lt;b)c&amp;gt;
[a](&lt;b&gt;c)&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;28&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;4&quot;&gt;[a](&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;4&quot; data-end=&quot;8&quot;&gt;&amp;lt;b)c&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;8&quot; data-end=&quot;9&quot;&gt;
&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;9&quot; data-end=&quot;13&quot;&gt;[a](&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;13&quot; data-end=&quot;18&quot;&gt;&amp;lt;b)c&amp;gt;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;18&quot; data-end=&quot;19&quot;&gt;
&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;19&quot; data-end=&quot;23&quot;&gt;[a](&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;23&quot; data-end=&quot;26&quot;&gt;&amp;lt;b&amp;gt;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;26&quot; data-end=&quot;28&quot;&gt;c)&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-508"></a>

### 예제 508 · Links

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 508 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/508-gfm.jpg) | ![Sohjae 예제 508 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/508-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
[link](foo\)\:)
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a href=&quot;foo):&quot;&gt;link&lt;/a&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;15&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;10&quot;&gt;[link](foo&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;10&quot; data-end=&quot;12&quot;&gt;)&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;12&quot; data-end=&quot;14&quot;&gt;:&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;14&quot; data-end=&quot;15&quot;&gt;)&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-510"></a>

### 예제 510 · Links

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 510 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/510-gfm.jpg) | ![Sohjae 예제 510 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/510-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
[link](foo\bar)
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a href=&quot;foo%5Cbar&quot;&gt;link&lt;/a&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;15&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;10&quot;&gt;[link](foo&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;10&quot; data-end=&quot;15&quot;&gt;\bar)&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-532"></a>

### 예제 532 · Links

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 532 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/532-gfm.jpg) | ![Sohjae 예제 532 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/532-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
[foo <bar attr="](baz)">
```

GFM 기준 HTML

<pre><code>&lt;p&gt;[foo &lt;bar attr=&quot;](baz)&quot;&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;24&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;4&quot;&gt;[foo&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;4&quot; data-end=&quot;5&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;5&quot; data-end=&quot;24&quot;&gt;&amp;lt;bar attr=&amp;quot;](baz)&amp;quot;&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-544"></a>

### 예제 544 · Links

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 544 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/544-gfm.jpg) | ![Sohjae 예제 544 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/544-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
[foo <bar attr="][ref]">

[ref]: /uri
```

GFM 기준 HTML

<pre><code>&lt;p&gt;[foo &lt;bar attr=&quot;][ref]&quot;&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;24&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;4&quot;&gt;[foo&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;4&quot; data-end=&quot;5&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;5&quot; data-end=&quot;24&quot;&gt;&amp;lt;bar attr=&amp;quot;][ref]&amp;quot;&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-604"></a>

### 예제 604 · Autolinks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 604 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/604-gfm.jpg) | ![Sohjae 예제 604 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/604-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<irc://foo.bar:2233/baz>
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a href=&quot;irc://foo.bar:2233/baz&quot;&gt;irc://foo.bar:2233/baz&lt;/a&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;24&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;4&quot;&gt;&amp;lt;irc&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;4&quot; data-end=&quot;14&quot;&gt;://foo.bar&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;14&quot; data-end=&quot;24&quot;&gt;:2233/baz&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-606"></a>

### 예제 606 · Autolinks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 606 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/606-gfm.jpg) | ![Sohjae 예제 606 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/606-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<a+b+c:d>
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a href=&quot;a+b+c:d&quot;&gt;a+b+c:d&lt;/a&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;9&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;6&quot;&gt;&amp;lt;a+b+c&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;6&quot; data-end=&quot;9&quot;&gt;:d&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-607"></a>

### 예제 607 · Autolinks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 607 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/607-gfm.jpg) | ![Sohjae 예제 607 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/607-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<made-up-scheme://foo,bar>
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a href=&quot;made-up-scheme://foo,bar&quot;&gt;made-up-scheme://foo,bar&lt;/a&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;26&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;15&quot;&gt;&amp;lt;made-up-scheme&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;15&quot; data-end=&quot;26&quot;&gt;://foo,bar&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-609"></a>

### 예제 609 · Autolinks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 609 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/609-gfm.jpg) | ![Sohjae 예제 609 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/609-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<localhost:5001/foo>
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a href=&quot;localhost:5001/foo&quot;&gt;localhost:5001/foo&lt;/a&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;20&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;10&quot;&gt;&amp;lt;localhost&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;10&quot; data-end=&quot;20&quot;&gt;:5001/foo&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-610"></a>

### 예제 610 · Autolinks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 610 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/610-gfm.jpg) | ![Sohjae 예제 610 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/610-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<http://foo.bar/baz bim>
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&amp;lt;http://foo.bar/baz bim&amp;gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;24&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;1&quot;&gt;&amp;lt;&lt;/span&gt;&lt;a data-kind=&quot;link&quot; data-start=&quot;1&quot; data-end=&quot;19&quot; href=&quot;http://foo.bar/baz&quot; rel=&quot;noopener noreferrer&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;1&quot; data-end=&quot;19&quot;&gt;http://foo.bar/baz&lt;/span&gt;&lt;/a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;19&quot; data-end=&quot;20&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;20&quot; data-end=&quot;24&quot;&gt;bim&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-611"></a>

### 예제 611 · Autolinks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 611 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/611-gfm.jpg) | ![Sohjae 예제 611 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/611-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<http://example.com/\[\>
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a href=&quot;http://example.com/%5C%5B%5C&quot;&gt;http://example.com/\[\&lt;/a&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;24&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;1&quot;&gt;&amp;lt;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;1&quot; data-end=&quot;5&quot;&gt;http&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;5&quot; data-end=&quot;20&quot;&gt;://example.com/&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;20&quot; data-end=&quot;22&quot;&gt;[&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;22&quot; data-end=&quot;24&quot;&gt;&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-616"></a>

### 예제 616 · Autolinks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 616 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/616-gfm.jpg) | ![Sohjae 예제 616 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/616-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
< http://foo.bar >
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&amp;lt; http://foo.bar &amp;gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;18&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;1&quot;&gt;&amp;lt;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;1&quot; data-end=&quot;2&quot;&gt; &lt;/span&gt;&lt;a data-kind=&quot;link&quot; data-start=&quot;2&quot; data-end=&quot;16&quot; href=&quot;http://foo.bar&quot; rel=&quot;noopener noreferrer&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;2&quot; data-end=&quot;16&quot;&gt;http://foo.bar&lt;/span&gt;&lt;/a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;16&quot; data-end=&quot;17&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;17&quot; data-end=&quot;18&quot;&gt;&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-619"></a>

### 예제 619 · Autolinks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 619 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/619-gfm.jpg) | ![Sohjae 예제 619 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/619-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
http://example.com
```

GFM 기준 HTML

<pre><code>&lt;p&gt;http://example.com&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;18&quot;&gt;&lt;p&gt;&lt;a data-kind=&quot;link&quot; data-start=&quot;0&quot; data-end=&quot;18&quot; href=&quot;http://example.com&quot; rel=&quot;noopener noreferrer&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;18&quot;&gt;http://example.com&lt;/span&gt;&lt;/a&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-620"></a>

### 예제 620 · Autolinks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 620 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/620-gfm.jpg) | ![Sohjae 예제 620 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/620-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
foo@bar.example.com
```

GFM 기준 HTML

<pre><code>&lt;p&gt;foo@bar.example.com&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;19&quot;&gt;&lt;p&gt;&lt;a data-kind=&quot;link&quot; data-start=&quot;0&quot; data-end=&quot;19&quot; href=&quot;mailto:foo@bar.example.com&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;19&quot;&gt;foo@bar.example.com&lt;/span&gt;&lt;/a&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-621"></a>

### 예제 621 · Autolinks (extension)

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 621 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/621-gfm.jpg) | ![Sohjae 예제 621 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/621-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
www.commonmark.org
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a href=&quot;http://www.commonmark.org&quot;&gt;www.commonmark.org&lt;/a&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;18&quot;&gt;&lt;p&gt;&lt;a data-kind=&quot;link&quot; data-start=&quot;0&quot; data-end=&quot;18&quot; href=&quot;https://www.commonmark.org&quot; rel=&quot;noopener noreferrer&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;18&quot;&gt;www.commonmark.org&lt;/span&gt;&lt;/a&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-622"></a>

### 예제 622 · Autolinks (extension)

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 622 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/622-gfm.jpg) | ![Sohjae 예제 622 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/622-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
Visit www.commonmark.org/help for more information.
```

GFM 기준 HTML

<pre><code>&lt;p&gt;Visit &lt;a href=&quot;http://www.commonmark.org/help&quot;&gt;www.commonmark.org/help&lt;/a&gt; for more information.&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;51&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;5&quot;&gt;Visit&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;5&quot; data-end=&quot;6&quot;&gt; &lt;/span&gt;&lt;a data-kind=&quot;link&quot; data-start=&quot;6&quot; data-end=&quot;29&quot; href=&quot;https://www.commonmark.org/help&quot; rel=&quot;noopener noreferrer&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;6&quot; data-end=&quot;29&quot;&gt;www.commonmark.org/help&lt;/span&gt;&lt;/a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;29&quot; data-end=&quot;30&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;30&quot; data-end=&quot;33&quot;&gt;for&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;33&quot; data-end=&quot;34&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;34&quot; data-end=&quot;38&quot;&gt;more&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;38&quot; data-end=&quot;39&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;39&quot; data-end=&quot;51&quot;&gt;information.&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-623"></a>

### 예제 623 · Autolinks (extension)

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 623 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/623-gfm.jpg) | ![Sohjae 예제 623 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/623-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
Visit www.commonmark.org.

Visit www.commonmark.org/a.b.
```

GFM 기준 HTML

<pre><code>&lt;p&gt;Visit &lt;a href=&quot;http://www.commonmark.org&quot;&gt;www.commonmark.org&lt;/a&gt;.&lt;/p&gt;
&lt;p&gt;Visit &lt;a href=&quot;http://www.commonmark.org/a.b&quot;&gt;www.commonmark.org/a.b&lt;/a&gt;.&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;25&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;5&quot;&gt;Visit&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;5&quot; data-end=&quot;6&quot;&gt; &lt;/span&gt;&lt;a data-kind=&quot;link&quot; data-start=&quot;6&quot; data-end=&quot;24&quot; href=&quot;https://www.commonmark.org&quot; rel=&quot;noopener noreferrer&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;6&quot; data-end=&quot;24&quot;&gt;www.commonmark.org&lt;/span&gt;&lt;/a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;24&quot; data-end=&quot;25&quot;&gt;.&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;27&quot; data-end=&quot;56&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;27&quot; data-end=&quot;32&quot;&gt;Visit&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;32&quot; data-end=&quot;33&quot;&gt; &lt;/span&gt;&lt;a data-kind=&quot;link&quot; data-start=&quot;33&quot; data-end=&quot;55&quot; href=&quot;https://www.commonmark.org/a.b&quot; rel=&quot;noopener noreferrer&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;33&quot; data-end=&quot;55&quot;&gt;www.commonmark.org/a.b&lt;/span&gt;&lt;/a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;55&quot; data-end=&quot;56&quot;&gt;.&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-624"></a>

### 예제 624 · Autolinks (extension)

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 624 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/624-gfm.jpg) | ![Sohjae 예제 624 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/624-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
www.google.com/search?q=Markup+(business)

www.google.com/search?q=Markup+(business)))

(www.google.com/search?q=Markup+(business))

(www.google.com/search?q=Markup+(business)
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a href=&quot;http://www.google.com/search?q=Markup+(business)&quot;&gt;www.google.com/search?q=Markup+(business)&lt;/a&gt;&lt;/p&gt;
&lt;p&gt;&lt;a href=&quot;http://www.google.com/search?q=Markup+(business)&quot;&gt;www.google.com/search?q=Markup+(business)&lt;/a&gt;))&lt;/p&gt;
&lt;p&gt;(&lt;a href=&quot;http://www.google.com/search?q=Markup+(business)&quot;&gt;www.google.com/search?q=Markup+(business)&lt;/a&gt;)&lt;/p&gt;
&lt;p&gt;(&lt;a href=&quot;http://www.google.com/search?q=Markup+(business)&quot;&gt;www.google.com/search?q=Markup+(business)&lt;/a&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;41&quot;&gt;&lt;p&gt;&lt;a data-kind=&quot;link&quot; data-start=&quot;0&quot; data-end=&quot;41&quot; href=&quot;https://www.google.com/search?q=Markup+(business)&quot; rel=&quot;noopener noreferrer&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;41&quot;&gt;www.google.com/search?q=Markup+(business)&lt;/span&gt;&lt;/a&gt;&lt;/p&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;43&quot; data-end=&quot;86&quot;&gt;&lt;p&gt;&lt;a data-kind=&quot;link&quot; data-start=&quot;43&quot; data-end=&quot;84&quot; href=&quot;https://www.google.com/search?q=Markup+(business)&quot; rel=&quot;noopener noreferrer&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;43&quot; data-end=&quot;84&quot;&gt;www.google.com/search?q=Markup+(business)&lt;/span&gt;&lt;/a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;84&quot; data-end=&quot;86&quot;&gt;))&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;88&quot; data-end=&quot;131&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;88&quot; data-end=&quot;89&quot;&gt;(&lt;/span&gt;&lt;a data-kind=&quot;link&quot; data-start=&quot;89&quot; data-end=&quot;130&quot; href=&quot;https://www.google.com/search?q=Markup+(business)&quot; rel=&quot;noopener noreferrer&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;89&quot; data-end=&quot;130&quot;&gt;www.google.com/search?q=Markup+(business)&lt;/span&gt;&lt;/a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;130&quot; data-end=&quot;131&quot;&gt;)&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;133&quot; data-end=&quot;175&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;133&quot; data-end=&quot;134&quot;&gt;(&lt;/span&gt;&lt;a data-kind=&quot;link&quot; data-start=&quot;134&quot; data-end=&quot;175&quot; href=&quot;https://www.google.com/search?q=Markup+(business)&quot; rel=&quot;noopener noreferrer&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;134&quot; data-end=&quot;175&quot;&gt;www.google.com/search?q=Markup+(business)&lt;/span&gt;&lt;/a&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-625"></a>

### 예제 625 · Autolinks (extension)

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 625 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/625-gfm.jpg) | ![Sohjae 예제 625 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/625-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
www.google.com/search?q=(business))+ok
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a href=&quot;http://www.google.com/search?q=(business))+ok&quot;&gt;www.google.com/search?q=(business))+ok&lt;/a&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;38&quot;&gt;&lt;p&gt;&lt;a data-kind=&quot;link&quot; data-start=&quot;0&quot; data-end=&quot;38&quot; href=&quot;https://www.google.com/search?q=(business))+ok&quot; rel=&quot;noopener noreferrer&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;38&quot;&gt;www.google.com/search?q=(business))+ok&lt;/span&gt;&lt;/a&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-626"></a>

### 예제 626 · Autolinks (extension)

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 626 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/626-gfm.jpg) | ![Sohjae 예제 626 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/626-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
www.google.com/search?q=commonmark&hl=en

www.google.com/search?q=commonmark&hl;
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a href=&quot;http://www.google.com/search?q=commonmark&amp;amp;hl=en&quot;&gt;www.google.com/search?q=commonmark&amp;amp;hl=en&lt;/a&gt;&lt;/p&gt;
&lt;p&gt;&lt;a href=&quot;http://www.google.com/search?q=commonmark&quot;&gt;www.google.com/search?q=commonmark&lt;/a&gt;&amp;amp;hl;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;40&quot;&gt;&lt;p&gt;&lt;a data-kind=&quot;link&quot; data-start=&quot;0&quot; data-end=&quot;40&quot; href=&quot;https://www.google.com/search?q=commonmark&amp;amp;hl=en&quot; rel=&quot;noopener noreferrer&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;40&quot;&gt;www.google.com/search?q=commonmark&amp;amp;hl=en&lt;/span&gt;&lt;/a&gt;&lt;/p&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;42&quot; data-end=&quot;80&quot;&gt;&lt;p&gt;&lt;a data-kind=&quot;link&quot; data-start=&quot;42&quot; data-end=&quot;76&quot; href=&quot;https://www.google.com/search?q=commonmark&quot; rel=&quot;noopener noreferrer&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;42&quot; data-end=&quot;76&quot;&gt;www.google.com/search?q=commonmark&lt;/span&gt;&lt;/a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;76&quot; data-end=&quot;80&quot;&gt;&amp;amp;hl;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-627"></a>

### 예제 627 · Autolinks (extension)

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 627 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/627-gfm.jpg) | ![Sohjae 예제 627 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/627-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
www.commonmark.org/he<lp
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a href=&quot;http://www.commonmark.org/he&quot;&gt;www.commonmark.org/he&lt;/a&gt;&amp;lt;lp&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;24&quot;&gt;&lt;p&gt;&lt;a data-kind=&quot;link&quot; data-start=&quot;0&quot; data-end=&quot;21&quot; href=&quot;https://www.commonmark.org/he&quot; rel=&quot;noopener noreferrer&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;21&quot;&gt;www.commonmark.org/he&lt;/span&gt;&lt;/a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;21&quot; data-end=&quot;24&quot;&gt;&amp;lt;lp&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-628"></a>

### 예제 628 · Autolinks (extension)

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 628 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/628-gfm.jpg) | ![Sohjae 예제 628 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/628-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
http://commonmark.org

(Visit https://encrypted.google.com/search?q=Markup+(business))

Anonymous FTP is available at ftp://foo.bar.baz.
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a href=&quot;http://commonmark.org&quot;&gt;http://commonmark.org&lt;/a&gt;&lt;/p&gt;
&lt;p&gt;(Visit &lt;a href=&quot;https://encrypted.google.com/search?q=Markup+(business)&quot;&gt;https://encrypted.google.com/search?q=Markup+(business)&lt;/a&gt;)&lt;/p&gt;
&lt;p&gt;Anonymous FTP is available at &lt;a href=&quot;ftp://foo.bar.baz&quot;&gt;ftp://foo.bar.baz&lt;/a&gt;.&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;21&quot;&gt;&lt;p&gt;&lt;a data-kind=&quot;link&quot; data-start=&quot;0&quot; data-end=&quot;21&quot; href=&quot;http://commonmark.org&quot; rel=&quot;noopener noreferrer&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;21&quot;&gt;http://commonmark.org&lt;/span&gt;&lt;/a&gt;&lt;/p&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;23&quot; data-end=&quot;86&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;23&quot; data-end=&quot;29&quot;&gt;(Visit&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;29&quot; data-end=&quot;30&quot;&gt; &lt;/span&gt;&lt;a data-kind=&quot;link&quot; data-start=&quot;30&quot; data-end=&quot;85&quot; href=&quot;https://encrypted.google.com/search?q=Markup+(business)&quot; rel=&quot;noopener noreferrer&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;30&quot; data-end=&quot;85&quot;&gt;https://encrypted.google.com/search?q=Markup+(business)&lt;/span&gt;&lt;/a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;85&quot; data-end=&quot;86&quot;&gt;)&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;88&quot; data-end=&quot;136&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;88&quot; data-end=&quot;97&quot;&gt;Anonymous&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;97&quot; data-end=&quot;98&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;98&quot; data-end=&quot;101&quot;&gt;FTP&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;101&quot; data-end=&quot;102&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;102&quot; data-end=&quot;104&quot;&gt;is&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;104&quot; data-end=&quot;105&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;105&quot; data-end=&quot;114&quot;&gt;available&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;114&quot; data-end=&quot;115&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;115&quot; data-end=&quot;117&quot;&gt;at&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;117&quot; data-end=&quot;118&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;118&quot; data-end=&quot;121&quot;&gt;ftp&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;121&quot; data-end=&quot;136&quot;&gt;://foo.bar.baz.&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-632"></a>

### 예제 632 · Raw HTML

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 632 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/632-gfm.jpg) | ![Sohjae 예제 632 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/632-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<a><bab><c2c>
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a&gt;&lt;bab&gt;&lt;c2c&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;13&quot;&gt;&lt;p&gt;&lt;a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;3&quot; data-end=&quot;8&quot;&gt;&amp;lt;bab&amp;gt;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;8&quot; data-end=&quot;13&quot;&gt;&amp;lt;c2c&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-633"></a>

### 예제 633 · Raw HTML

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 633 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/633-gfm.jpg) | ![Sohjae 예제 633 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/633-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<a/><b2/>
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a/&gt;&lt;b2/&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;9&quot;&gt;&lt;p&gt;&lt;a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;4&quot; data-end=&quot;9&quot;&gt;&amp;lt;b2/&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-634"></a>

### 예제 634 · Raw HTML

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 634 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/634-gfm.jpg) | ![Sohjae 예제 634 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/634-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<a  /><b2
data="foo" >
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a  /&gt;&lt;b2
data=&quot;foo&quot; &gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;22&quot;&gt;&lt;p&gt;&lt;a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;6&quot; data-end=&quot;9&quot;&gt;&amp;lt;b2&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;9&quot; data-end=&quot;10&quot;&gt;
&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;10&quot; data-end=&quot;14&quot;&gt;data&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;14&quot; data-end=&quot;20&quot;&gt;=&amp;quot;foo&amp;quot;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;20&quot; data-end=&quot;21&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;21&quot; data-end=&quot;22&quot;&gt;&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-636"></a>

### 예제 636 · Raw HTML

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 636 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/636-gfm.jpg) | ![Sohjae 예제 636 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/636-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
Foo <responsive-image src="foo.jpg" />
```

GFM 기준 HTML

<pre><code>&lt;p&gt;Foo &lt;responsive-image src=&quot;foo.jpg&quot; /&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;38&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;3&quot;&gt;Foo&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;3&quot; data-end=&quot;4&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;4&quot; data-end=&quot;21&quot;&gt;&amp;lt;responsive-image&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;21&quot; data-end=&quot;22&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;22&quot; data-end=&quot;25&quot;&gt;src&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;25&quot; data-end=&quot;35&quot;&gt;=&amp;quot;foo.jpg&amp;quot;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;35&quot; data-end=&quot;36&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;36&quot; data-end=&quot;38&quot;&gt;/&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-642"></a>

### 예제 642 · Raw HTML

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 642 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/642-gfm.jpg) | ![Sohjae 예제 642 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/642-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
</a></foo >
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;/a&gt;&lt;/foo &gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;11&quot;&gt;&lt;p&gt;&lt;/a&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;4&quot; data-end=&quot;11&quot;&gt;&amp;lt;/foo &amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-645"></a>

### 예제 645 · Raw HTML

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 645 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/645-gfm.jpg) | ![Sohjae 예제 645 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/645-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
foo <!--> foo -->

foo <!---> foo -->
```

GFM 기준 HTML

<pre><code>&lt;p&gt;foo &lt;!--&gt; foo --&amp;gt;&lt;/p&gt;
&lt;p&gt;foo &lt;!---&gt; foo --&amp;gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;17&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;3&quot;&gt;foo&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;3&quot; data-end=&quot;4&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;9&quot; data-end=&quot;10&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;10&quot; data-end=&quot;13&quot;&gt;foo&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;13&quot; data-end=&quot;14&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;14&quot; data-end=&quot;17&quot;&gt;--&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;19&quot; data-end=&quot;37&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;19&quot; data-end=&quot;22&quot;&gt;foo&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;22&quot; data-end=&quot;23&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;29&quot; data-end=&quot;30&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;30&quot; data-end=&quot;33&quot;&gt;foo&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;33&quot; data-end=&quot;34&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;34&quot; data-end=&quot;37&quot;&gt;--&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-646"></a>

### 예제 646 · Raw HTML

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 646 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/646-gfm.jpg) | ![Sohjae 예제 646 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/646-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
foo <?php echo $a; ?>
```

GFM 기준 HTML

<pre><code>&lt;p&gt;foo &lt;?php echo $a; ?&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;21&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;3&quot;&gt;foo&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;3&quot; data-end=&quot;4&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;4&quot; data-end=&quot;9&quot;&gt;&amp;lt;?php&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;9&quot; data-end=&quot;10&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;10&quot; data-end=&quot;14&quot;&gt;echo&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;14&quot; data-end=&quot;15&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;15&quot; data-end=&quot;18&quot;&gt;$a;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;18&quot; data-end=&quot;19&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;19&quot; data-end=&quot;21&quot;&gt;?&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-647"></a>

### 예제 647 · Raw HTML

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 647 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/647-gfm.jpg) | ![Sohjae 예제 647 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/647-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
foo <!ELEMENT br EMPTY>
```

GFM 기준 HTML

<pre><code>&lt;p&gt;foo &lt;!ELEMENT br EMPTY&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;23&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;3&quot;&gt;foo&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;3&quot; data-end=&quot;4&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;4&quot; data-end=&quot;5&quot;&gt;&amp;lt;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;5&quot; data-end=&quot;13&quot;&gt;!ELEMENT&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;13&quot; data-end=&quot;14&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;14&quot; data-end=&quot;16&quot;&gt;br&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;16&quot; data-end=&quot;17&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;17&quot; data-end=&quot;23&quot;&gt;EMPTY&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-648"></a>

### 예제 648 · Raw HTML

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 648 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/648-gfm.jpg) | ![Sohjae 예제 648 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/648-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
foo <![CDATA[>&<]]>
```

GFM 기준 HTML

<pre><code>&lt;p&gt;foo &lt;![CDATA[&gt;&amp;&lt;]]&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;19&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;3&quot;&gt;foo&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;3&quot; data-end=&quot;4&quot;&gt; &lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;4&quot; data-end=&quot;5&quot;&gt;&amp;lt;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;5&quot; data-end=&quot;6&quot;&gt;!&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;6&quot; data-end=&quot;12&quot;&gt;[CDATA&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;12&quot; data-end=&quot;14&quot;&gt;[&amp;gt;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;14&quot; data-end=&quot;15&quot;&gt;&amp;amp;&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;15&quot; data-end=&quot;19&quot;&gt;&amp;lt;]]&amp;gt;&lt;/span&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-649"></a>

### 예제 649 · Raw HTML

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 649 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/649-gfm.jpg) | ![Sohjae 예제 649 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/649-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
foo <a href="&ouml;">
```

GFM 기준 HTML

<pre><code>&lt;p&gt;foo &lt;a href=&quot;&amp;ouml;&quot;&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;21&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;3&quot;&gt;foo&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;3&quot; data-end=&quot;4&quot;&gt; &lt;/span&gt;&lt;a&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-650"></a>

### 예제 650 · Raw HTML

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 650 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/650-gfm.jpg) | ![Sohjae 예제 650 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/650-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
foo <a href="\*">
```

GFM 기준 HTML

<pre><code>&lt;p&gt;foo &lt;a href=&quot;\*&quot;&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;17&quot;&gt;&lt;p&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;3&quot;&gt;foo&lt;/span&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;3&quot; data-end=&quot;4&quot;&gt; &lt;/span&gt;&lt;a&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-652"></a>

### 예제 652 · Disallowed Raw HTML (extension)

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 652 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/652-gfm.jpg) | ![Sohjae 예제 652 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/652-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<strong> <title> <style> <em>

<blockquote>
  <xmp> is disallowed.  <XMP> is also disallowed.
</blockquote>
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;strong&gt; &amp;lt;title&gt; &amp;lt;style&gt; &lt;em&gt;&lt;/p&gt;
&lt;blockquote&gt;
  &amp;lt;xmp&gt; is disallowed.  &amp;lt;XMP&gt; is also disallowed.
&lt;/blockquote&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;29&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;29&quot;&gt;&amp;lt;strong&amp;gt; &amp;lt;title&amp;gt; &amp;lt;style&amp;gt; &amp;lt;em&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;&lt;section data-block=&quot;1&quot; data-start=&quot;31&quot; data-end=&quot;107&quot;&gt;&lt;pre class=&quot;raw_block&quot;&gt;&lt;span data-text=&quot;1&quot; data-start=&quot;31&quot; data-end=&quot;107&quot;&gt;&amp;lt;blockquote&amp;gt;
  &amp;lt;xmp&amp;gt; is disallowed.  &amp;lt;XMP&amp;gt; is also disallowed.
&amp;lt;/blockquote&amp;gt;&lt;/span&gt;&lt;/pre&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-662"></a>

### 예제 662 · Hard line breaks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 662 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/662-gfm.jpg) | ![Sohjae 예제 662 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/662-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

<pre><code>&lt;a href=&quot;foo&#32;&#32;
bar&quot;&gt;</code></pre>

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a href=&quot;foo&#32;&#32;
bar&quot;&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;20&quot;&gt;&lt;p&gt;&lt;a&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)

<a id="example-663"></a>

### 예제 663 · Hard line breaks

| GFM 기준 렌더링 | Sohjae 렌더링 |
| --- | --- |
| ![GFM 예제 663 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/663-gfm.jpg) | ![Sohjae 예제 663 렌더링](https://raw.githubusercontent.com/wiki/mson0129/sohjae/assets/gfm-comparison/663-sohjae.jpg) |

<details>
<summary>Markdown 원문 및 HTML 출력</summary>

Markdown 원문

```markdown
<a href="foo\
bar">
```

GFM 기준 HTML

<pre><code>&lt;p&gt;&lt;a href=&quot;foo\
bar&quot;&gt;&lt;/p&gt;</code></pre>

Sohjae 출력 HTML

<pre><code>&lt;section data-block=&quot;1&quot; data-start=&quot;0&quot; data-end=&quot;19&quot;&gt;&lt;p&gt;&lt;a&gt;&lt;/p&gt;&lt;/section&gt;</code></pre>

</details>

[분류표로 돌아가기](#확장-또는-정책상의-차이로-인한-GFM-예제와의-불일치-결과)
