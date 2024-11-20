# v1.0.0
 > please, Caution or Notion
 - What is v1.0.0
# Tags
[#TechSkill](), [#dir](), [#design](), [#lib](), [#fetch](), [#API](), [#Hook](), [#ContextAPI](), [#Ref]()

# Tech

# List
- 구조
- lib
- custom Hook
---
# ⚙ 우리는 CSR인가 SSR 인가?
-

# ⚙ 비동기와 같은 작업들은 어떻게 처리했는가?
- auth : 4Bee
<html>
<body>
<!--StartFragment--><h2>📝스레드</h2>
<h3>📌<strong>멀티 스레드</strong></h3>
<p>멀티 스레드는 <strong>하나의 프로그램에서 둘 이상의 작업을 동시에 실행하는 기술</strong>로, CPU의 활용도를 극대화하기 위한 방법이다. <strong>멀티 스레드가 항상 더 좋은 선택처럼 보이지만</strong>, 실제로는 장단점과 함께 각 기술에 따른 <strong>기회비용</strong>이 존재한다. 상황에 따라 <strong>싱글 스레드</strong>가 더 적합한 경우도 있다.</p>
<p>멀티 스레드의 작동은 Context Switching(문맥 교환)을 통해 이루어진다. 이는 하나의 스레드에서 다른 스레드로 전환되는 과정으로 <strong>전환 속도가 매우 빨라 사용자에게는 실시간으로 동시에 실행되는 것처럼 보이게 한다</strong>.</p>
<p><strong>장점</strong>:</p>
<ol>
<li><strong>응답성 향상</strong>: 여러 작업이 동시에 실행되므로, 하나의 작업에서 오류가 발생하더라도 다른 스레드로 빠르게 전환되어 사용자 경험(UX)에 미치는 영향을 최소화할 수 있다.</li>
<li><strong>병렬 처리</strong>: CPU 코어를 최대한 활용하여 대규모 작업을 병렬로 처리할 수 있다.</li>
</ol>
<p><strong>단점</strong>:</p>
<ol>
<li><strong>스레드 생성의 오버헤드</strong>:
<ul>
<li>새로운 스레드를 생성하고 관리하는 데 드는 비용이 높다.</li>
<li>작업이 간단하다면, 멀티 스레드가 싱글 스레드보다 느릴 수 있다.</li>
</ul>
</li>
<li><strong>동기화 문제</strong>:
<ul>
<li>스레드는 <strong>데이터와 힙 메모리 영역을 공유</strong>하기 때문에, 동시에 동일한 자원에 접근할 경우 데이터의 무결성이 손상될 수 있다.</li>
<li>이를 방지하려면 <strong>동기화 처리</strong>가 필요하며, 이는 추가적인 복잡성과 비용을 발생시킨다.</li>
</ul>
</li>
<li><strong>낭비되는 리소스</strong>:
<ul>
<li>작업이 간단하거나 병렬 처리가 필요 없는 경우, 멀티 스레드는 불필요하게 많은 리소스를 사용하게 된다.</li>
</ul>
</li>
</ol>
<hr>
<h3>📌<strong>싱글 스레드</strong></h3>
<p>싱글 스레드는 하나의 프로세스에서 오직 <strong>하나의 스레드로 작업을 실행</strong>한다. 이는 <strong>Context Switching이 필요 없으므로</strong> 멀티 스레드보다 단순하고 효율적일 수 있다.</p>
<p><strong>장점</strong>:</p>
<ol>
<li><strong>낮은 오버헤드</strong>:
<ul>
<li>Context Switching이 없으므로 추가적인 CPU 작업이 발생하지 않는다.</li>
<li>자원의 낭비가 적고, 필요한 작업만 효율적으로 처리한다.</li>
</ul>
</li>
<li><strong>동기화 작업 불필요</strong>:
<ul>
<li>스레드 간의 자원을 공유하지 않으므로 <strong>동기화 문제</strong>를 걱정할 필요가 없다.</li>
<li>구현이 간단하고 유지보수가 용이하다.</li>
</ul>
</li>
</ol>
<p><strong>단점</strong>:</p>
<ol>
<li><strong>응답성 문제</strong>:
<ul>
<li>하나의 작업이 오래 걸릴 경우, 다른 작업이 대기 상태에 놓여 프로그램이 멈춘 것처럼 느껴질 수 있다(예: <strong>블로킹 I/O</strong> 문제).</li>
</ul>
</li>
<li><strong>병렬 처리 불가</strong>:
<ul>
<li>CPU의 멀티코어 환경을 제대로 활용하지 못한다.</li>
<li>고성능이 요구되는 작업(예: 데이터 분석, 대규모 계산)에서는 비효율적이다.</li>
</ul>
</li>
</ol>
<hr>
<h2>📝JS 환경</h2>
<ul>
<li><strong>Runtime</strong>
<ul>
<li>Runtime이란 특정 언어를 실행할 수 있는 환경을 말하며 <strong>js 엔진을 포함해 Web API와 Task Queue, Event Loop 등의 요소</strong>들이 있다.  따라서, js runtime은 브라우저와 Node.js를 기반으로한 환경에서 동작하고 있다.(수정 필요)</li>
</ul>
</li>
<li><strong>Compiler</strong>
<ul>
<li>자바스크립트는 <strong>컴파일이 없는 언어</strong>라고 종종 오해되고는 한다. 실제로는 자바스크립트도 <strong>컴파일 과정</strong>을 거치며 전통적인 언어(Java, C++ 등)의 <strong>명시적 컴파일</strong> 방식과는 다르다. 자바스크립트의 컴파일은 런타임 환경(예: 브라우저, Node.js)에서 이루어지며, 이를 <strong>JIT(Just-In-Time) 컴파일</strong>이라고 한다. JIT는 V8엔진 (또는 SpiderMonkey)에서 수행된다. 따라서 전체적인 js의 동작하는 순서는 다음과 같다.
<ol>
<li>코드 작성 및 로딩</li>
<li>파싱(Parsing)</li>
<li>바이트코드(Bytecode) 생성</li>
<li>JIT(Just-In-Time) 컴파일</li>
</ol>
</li>
</ul>
</li>
</ul>
<hr>
<h2>📝JS와 Web 동작 방식(전체 흐름)</h2>
<h3>📌<strong>Call Stack (LIFO)</strong></h3>
<ul>
<li>코드가 실행이 될 때 마다 쌓이는 공간을 의미한다. 따라서 작업, 명령을 한번에 하나의 작업만 수행 할 수 있다. 즉, 하나의 작업이 끝나야 하기 때문에 중간에 다른 작업이 끼어들 수 없다. Call Stack은 LIFO의 구조로 마지막에 들어온 것 부터 나가는 구조이다.</li>
</ul>
<pre><code class="language-jsx">let first = () =&gt;{
	console.log(&quot;First&quot;);
}

let last = () =&gt; {
	first();
	console.log(&quot;Last&quot;);
}

last();
</code></pre>
<p>호출 하는 Stack의 구조를 표로 구현하면 다음과 같다.</p>

<table style="border-collapse: collapse; width: 100%; text-align: center; border: 1px solid #ddd;">
  <thead>
    <tr>
      <th style="border: 1px solid #ddd; padding: 8px;">Call 1</th>
      <th style="border: 1px solid #ddd; padding: 8px;">Call 2</th>
      <th style="border: 1px solid #ddd; padding: 8px;">Call 2'</th>
      <th style="border: 1px solid #ddd; padding: 8px;">Call 2''</th>
      <th style="border: 1px solid #ddd; padding: 8px;">Call 3</th>
      <th style="border: 1px solid #ddd; padding: 8px;">Call 3'</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #ddd; padding: 8px;">last();</td>
      <td style="border: 1px solid #ddd; padding: 8px;">
        <p>*first() ⇒ console.log("First");</p>
        <p>first();</p>
        <p>last();</p>
      </td>
      <td style="border: 1px solid #ddd; padding: 8px;">
        <p>*first() ⇒ console.log("First"); POP</p>
        <p>first();</p>
        <p>last();</p>
      </td>
      <td style="border: 1px solid #ddd; padding: 8px;">
        <p>first(); POP</p>
        <p>last();</p>
      </td>
      <td style="border: 1px solid #ddd; padding: 8px;">
        <p>*last() ⇒ console.log("Last");</p>
        <p>last();</p>
      </td>
      <td style="border: 1px solid #ddd; padding: 8px;">
        <p>*last() ⇒ console.log("Last"); POP</p>
        <p>last();</p>
      </td>
    </tr>
  </tbody>
</table>

<p>될 수 있으면 Stack의 동작을 이해하고 있으면 좋다. 이렇게 우리가 작성한 모든 코드가 이렇게 위에서 아래로 Parsing을 하면서 Call Stack의 구조로 동작을 하고 있다.</p>
<h3>📌<strong>Call Queue (FIFO)</strong></h3>
<ul>
<li>그렇다면 Call Queue는 무엇인가? Queue는 수업때도 배웠지만 보통 원형 그래프처럼 표현하고 반복적으로 동작을 한다. 즉, 순회성을 가지고 있는 것이다. 아래 표는 우리가 보통 이해하고 있는 모습의 Queue다.</li>
</ul>
<table>
  <tr>
    <!-- 첫 번째 열 -->
    <td style="text-align: center; vertical-align: top; padding: 10px;">
      <p><img src="https://github.com/user-attachments/assets/7dca60f1-7c64-46e9-aa58-aef642a0a067" alt="우리가 일반적으로 이해한 Queue" width="200"></p>
    </td>
    <!-- 두 번째 열 -->
    <td style="text-align: center; vertical-align: top; padding: 10px;">
      <p><img src="https://github.com/user-attachments/assets/f366377e-bd25-4f5c-aa0c-f9a984072e89" alt="또다른 모습의 Queue" width="400"></p>
    </td>
<tr>
 <td>
   <p>우리가 일반적으로 이해한 Queue</p>
 </td>
 <td>
   <p>또다른 모습의 Queue</p>
 </td>
</tr>
  </tr>
</table>

<ul>
<li>
<p>Call Queue의 동작을 정의하면 다음과 같다. <code>이벤트 발생 후 호출되어야 할 콜백 함수들이 기다리는 공간</code> 여기서 말하는 Event란 무엇인가. 여기 JavaScript에서 말하는 <strong>Event</strong>(이벤트)는 특정 상황이나 동작이 발생했음을 나타내는 신호를 의미하며 우리가 흔히 사용하는 <code>onClick(e)</code> 의 Event와도 연결 지을 수 있다. 하지만 코드에서의 Event가 아닌 전체적인 흐름으로 보아, Event는 조금 더 폭 넓은 개념이며 이를 이해해야 한다.</p>
</li>
<li>
<p>따라 큰 흐름에서 발생하는 Event는 이렇게 나누어 볼 수 있다.</p>
<ul>
<li>사용자 행동에 의해 발생하는 이벤트</li>
<li>브라우저 동작에 의해 발생하는 이벤트</li>
<li>비동기 작업의 완료로 발생하는 이벤트</li>
<li>커스텀 이벤트 (Custom Events)</li>
</ul>
</li>
<li>
<p>앞서 말했던 <code>onClick</code> 과 같은 Event는 ‘사용자 행동에 의해 발생하는 이벤트’ 이다. 여기서 모든 내용들을 담아 낼 수 없으니 ‘비동기’와 연관이 되어 있는 부분만 짚어서 보자면 다음과 같다.</p>
</li>
<li>
<p>브라우저 동작에 의해 발생하는 이벤트</p>
<ul>
<li>브라우저 동작에 의해 발생하는 이벤트는 DOM이 로드되었거나, 창 크기가 변경되었을 때를 의미한다. DOM이 로드되었다는 것은 웹 페이지의 구조와 내용을 브라우저가 이해할 수 있도록 만든 트리 형태의 지도가 완성 되었다는 것이다. 즉, HTML이 모두 로드되었다는 것인데 여기서 오해하지 말아야하는 것은 단순 HTML 로드 뿐만 아니라 script 태그로 연결되어 있는 js또한 모두 로드 되었음을 의미한다. 쉽게 말해 HTML은 지도와 같은 역할이고 js는 동작할 수 있는 Controller로 이해하면 된다.</li>
</ul>
</li>
<li>
<p>비동기 작업의 완료로 발생하는 이벤트</p>
<ul>
<li>해당 이벤트는 네트워크 요청이 완료되거나, 타이머가 만료되었을 때를 의미하며 일반적으로 Web API에서 제공해주는 js에 정의되어 있지 않는 AJAX나 setTimeout과도 같은 요청의 완료를 말한다.</li>
</ul>
</li>
<li>
<p>지금까지 Call Queue와 Event 동작에 대해서 설명했다. 현재까지는 js의 전체적인 흐름을 이해하고자 Call Stack과 Call Queue를 설명했다. 이 둘의 역할은 엄연히 별개이지만 상관관계를 가지고 있으며 서로 영향을 주고 받는다. 예를 들어 Call Stack에 <code>onClick</code> 과 같은 Event가 발생하면 그 때 Call Queue가 Web에서 동작을 하거나 React에서 css나 js와 같은 문법을 수정했을 때 blink 현상이 되면서 다시 <code>새로고침</code> 되는 것 또한 Event이다. 역시나 사용자가 직접 <code>새로고침</code> 버튼을 눌러서 발생하는 것 또한 이벤트인 것이다.</p>

<p>🧪여기서 잠깐! 로드(Load)와 리렌더링(Re-Rendering)은 같은 것인가?</p>
<ul>
<li>로드(Load)는 웹 페이지의 <strong>최초 로드</strong>를 의미한다. 브라우저가 HTML 파일을 받아서 DOM을 생성하고, JavaScript와 CSS를 로드하고 적용하는 과정을 포함합니다. 이는 **<code>우리는 CSR인가 SSR 인가?**</code>과 깊은 연관이 있다.</li>
<li>리렌더링(Re-rendering)은 웹 페이지의 일부 또는 전체가 <strong>다시 그려지는 과정</strong>을 말한다. DOM 구조는 유지되지만, 특정 요소나 데이터가 변경되면서 화면에 반영되는 것을 말한다. 이것이 바로 React에서 말하는 useState와 useMemo, porpos와 깊게 연관되어 있다. 또한 이러한 과정을 최적화 하기 위해서 React에선 Virtul DOM을 사용해서 효율적으로 렌더링을 계산한다.</li>
<li>따라서 Event를 기준으로 놓고 보면 로드(Load)는 Event인것이고 리렌더링(Re-rendering)은 Event 트리거로 발생한 결과인 것이다. 즉, 리렌더링(Re-rendering)은 Virtul DOM에 영향을 주고 일부 DOM에 반영이 되는 것일뿐 Event라 여기기는 어렵다 하지만, 여기서 onClick과 같은 Event가 발생하면 Re-rendering 된다. 즉, <code>onClick</code>은 Event 트리거의 역할로 수행한다. Virtual DOM은 Re-rendering 과정에서 Real DOM의 불필요한 Re-loading을 방지하여 효율적인 업데이트를 돕는 방파제와 같은 역할인 것이다. 다시 말하자면 Virtual DOM은 과거 Web에서 데이터를 받아오면서 발생하는 Blink현상(원인: Re-loading)을 해결하고자 등장했다 봐도 무방하다.</li>
</ul>

</li>
</ul>
<hr>
<h2>📝<strong>Enevt-Loop</strong></h2>
<ul>
<li>
<p>그렇다면 우리는 여기서 전반적인 Event는 어떻게 관리가 되는 것이며 무엇으로 부터 동작을 하는 것인지에 대한 의문을 가질 수 있다.</p>
</li>
<li>
<p>js에서는 Memory 할당에서 발생하는 쓰레기들을 처리하는 GC가 동작하는 것처럼 Event 또한  Event의 작업들을 관리하는 Event-Loop가 존재한다. Event-Loop는 <strong>Callback Queue에  수행하고 있는 작업이 있는지</strong>를 반복적으로 확인하여, 현재 실행중인 작업이 없을 때(Call Stack이 비워졌을 때) Callback Queue의 Task를 Call Stack으로 이동시킨 후 함수를 실행시킨다. 즉, 비동기라는 것은 Queue에서 Stack으로 넘어가면서 발생할 충돌을 방지하기 위한 교통정리와 같은 것이다. 왜냐하면 앞서 말했 듯 Call Stack은 순차적인 작업의 수행의 순서를 마구잡이로 끼어들 수 없다 말했다. 다시 정리하자면 Js는 싱글 스레드 기반 언어이기 때문에, 한 번에 하나의 작업만 실행시킬 수 있고 이런 상황에서 Js는 Promise, async/await, setTimeout과 같은 비동기 함수를 runtime의 <strong>Callback Queue와 Event Loop</strong>를 통해 처리하는 것이다.</p>

<table style="width: 100%; border-collapse: collapse; border: 1px solid #ddd;">
  <tr>
    <td style="text-align: center; padding: 10px; border: 1px solid #ddd;">
      <p>
        <img src="https://github.com/user-attachments/assets/7d708131-32a0-461c-94e0-f05a2fd369dd" 
             alt="지금 우리는 Event가 동작 과정을 보고 있다. 다시 말해 Event가 Event-loop로 처리되는 과정을 보고 있는 것이다." 
             width="700">
      </p>
    </td>
  </tr>
  <tr>
   <td>
    <p>지금 우리는 Event가 동작 과정을 보고 있다. 다시 말해 Event가 Event-loop로 처리되는 과정을 보고 있는 것이다.</p>
   </td>
  </tr>
</table>


</li>
<li>
<p>결론은 Event란 지금까지 우리가 다룬 모든 것들이 Event이다. 정확히 말하자면 Event가 발생하고 Call Queue에 등록 된상태까지를 말한다. 이후 Call Queue의 Evnet가 Call Stack으로 넘어가서 Event를 처리하는 것이다. 이때 Queue에서 Stack으로 넘어가는 동작을 Event-Loop가 수행하는 것이다. 따라서 Call Stack을 동작하게 하고 Call Queue로 부터 작업을 Stack으로 받아 수행할 수 있게 하는 환경을 runtime이라하고 이 환경이 구동 될 수 있는 기반이 바로 Node.js인것이다. 그리고 Call Queue는 브라우저로 부터 동작하며 이를 연결하는 것 또한 runtime환경에서 제공하며 이 역시 구동 될 수 있는 기반이 바로 Node.js인 것이다.</p>
</li>
<li>
<p>Evnet를 등록하는 Call Queue 파해쳐보기</p>
<ul>
<li>앞서 Call Queue의 역할을 알아보았다. 하지만 Event의 동작 과정을 알아보기 위해 첨부한 GIF에서는 두개의 Queue가 존재한다. MicroTask Queue와 MacroTask Queue이다. 이것들은 누구이며 무엇인가?</li>
</ul>
</li>
</ul>
<hr>

<h2>📝MicroTask Queue(<strong>Job Queue</strong>)</h2>
<p><strong>MicroTask Queue는 Job Queue라고 불리기도 한다. Promise</strong>, <strong>async/await</strong>와 같은 비동기 호출의 콜백 함수가 담겨있다. MicroStack Queue에 등록 된 <strong>모든 콜백 함수가 처리될 때까지</strong> 계속 수행하는것이 특징이다. 물론 then절 또한 연달아 연쇄적으로 수행되며 모든 작업이 완료되어야 MicroTask Queue가 끝난다.</p>
<h2>📝Animation Frames(Animation Queue)</h2>
<p>사용자가 스크롤을 이동하거나, 요소를 클릭하는 등 화면을 갱신해야 될 때,(requestAnimationFrames api를 사용했을 때)와 같이 <strong>브라우저 렌더링과 관련된 Task</strong>를 받는 Queue이다.</p>
<h2>📝MacroTask Queue</h2>
<p><strong>setTimeout</strong>, <strong>setInterval, onClick</strong>과 같은 비동기 호출의 콜백 함수가 담겨있다. MicroStack Queue와 다르게 <strong>콜백 함수를 하나씩 실행</strong>한다. 즉, 콜백 함수 하나를 실행하면 이벤트 루프를 놓아주어 다른 동작을 수행할 수 있도록 한다.</p>
<h2>📝Task 우선 순위</h2>
<p>만약 코드에서 Promise, requestAnimationFrame, setTimeout을 모두 실행시키면, 이벤트 루프가 각 Queue에 있는 Task들은 다음과 같은 순서로 처리하도록 할 것이다.</p>
<ol>
<li><strong>처음에 Call Stack에 쌓여있는 Task를 모두 처리.</strong></li>
<li><strong>MicroStack Queue에 쌓여있는 Task를 모두 처리.</strong></li>
<li><strong>Animation Frames에 쌓여있는 Task를 처리.</strong></li>
<li><strong>MacroStack Queue에 쌓여있는 Task를 하나씩 처리.</strong></li>
</ol>
<p><strong>MicroStack Queue → Animation Frames → MacroStack Queue</strong></p>
<hr>
<h2>📝비동기와 멀티 스레드의 차이</h2>
<ul>
<li>
<p>동기와 비동기는 작업의 순서를 정하는 시스템이다. 즉, 작업 처리를 직렬로 처리하는지 병렬로 처리하는지의 차이인 것이다.</p>
</li>
<li>
<p>스레드와 멀티 스레드는 작업의 작업의 환경이며 동시에 작업을 처리하는지 아니면 하나씩 작업을 처리하는 환경인지의 차이이다. 따라서 js는 싱글스레이드이기 때문에 작업 환경상 하나씩 작업을 처리하는 것이다.</p>
</li>
<li>
<p>따라서 동기와 스레드의 개념과 크기는 애초부터 다른 것이며 혼동되서는 안된다.</p>
</li>
<hr>
<h2>📝비동기와 같은 작업들은 어떻게 처리했는가</h2>
<p>비동기와 같은 작업들은 useEffect를 적극 활용하고 비동기와 관련된 코드들은 모두 trigger와 같은 버튼들로 처리하려 노력했다. 그 예로 가장 대표적인 것은 useFetchAPI와 Button.Component에서 prop로 event함수 또는 일반 함수들을 넘겨 받아 동작하게 했다.</p>
<ul>
  <li>
    🔗ShortCut.component - 
    <a href="https://github.com/HSU-Likelion12-yourSide/YourSide-Front/blob/legacy/feature/35/src/Page/Main/components/MainShortCut.component.jsx" title="PR-43">
      ShortCut.component PR
    </a>
  </li>
  <li>
    🔗useFetchAPI - 
    <a href="https://github.com/HSU-Likelion12-yourSide/YourSide-Front/pull/43" title="PR-43">
      useFetchAPI PR
    </a>
  </li>
</ul>


<li>
<p>하지만 useFetchAPI를 보면 Promise로 구성 되어 있지만 만약 useFetchAPI가 동기에 2개가 동작해야한다면 이또한 작업의 우선순위를 정하는 것이 중요해진다.</p>
</li>
</ul>
<!-- notionvc: 1c9d2f57-f04a-4aa3-8ab3-ed4499a01ba0 --><!--EndFragment-->
</body>
</html>

# ⚙ ContextAPI로 전역 상태 변수를 관리하자
-

# ⚙ Axios instance로 우리들만의 Custom Hook을 만들자
-

# ⚙ Js와 Jsx를 구별한 이유는 무엇인가?
-

# ⚙ Modal의 숨겨진 동작 원리
-

# ⚙ 프로젝트를 위한 디렉토리 구조 그리고 앞으로의 구조
-

# ⚙ 사용자의 ID를 어떻게 관리하는가?
-

# ⚙ 트러블슈팅
-

# ⚙ 아쉬웠던 순간들
-

# ⚙ 앞으로의 Your-Side는?
-

# ⚙ Reference List
- 🔗[Reference-Link]()