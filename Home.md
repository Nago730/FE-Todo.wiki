Welcome to the FE-Todo wiki!

- [모달](#모달)
- [이벤트 위임](#이벤트-위임)
- [스토어 계층 도입](#스토어)

# 모달


# 이벤트 위임


# 스토어

<html>
<body>
<!--StartFragment--><html><head></head><body><h3>📌 Kanban Store 설계 개요</h3>
<p>이 코드는 <strong>싱글톤 패턴(Singleton Pattern)</strong>, <strong>클로저(Closure)</strong>, 그리고 <strong>fetch API</strong>를 활용하여 Kanban 보드의 상태를 관리하고 데이터를 가져오는 방식을 구현했다.</p>
<hr>
<h2>1️⃣ 싱글톤 패턴 (Singleton Pattern)</h2>
<h3><strong>📌 왜 필요한가?</strong></h3>
<ul>
<li>Kanban 보드의 상태(<code inline="">kanbanNodes</code>)는 애플리케이션 전역에서 <strong>단 하나의 인스턴스</strong>만 유지해야 한다.</li>
<li>여러 개의 Store 인스턴스가 존재하면 상태 관리가 어렵고 데이터가 일관되지 않을 수 있다.</li>
<li>전역에서 동일한 Store를 공유함으로써 <strong>UI와 상태의 일관성을 유지할 수 있음</strong>.</li>
</ul>
<h3><strong>💡 적용 방식</strong></h3>
<ul>
<li>즉시 실행 함수(IIFE, Immediately Invoked Function Expression)를 사용하여 <strong>Store 객체를 한 번만 생성</strong>하고, 이를 <code inline="">export default</code>로 제공했다.</li>
<li>따라서 <code inline="">import Store from "./store.js";</code> 하면 <strong>항상 동일한 Store 인스턴스를 참조</strong>하게 된다.</li>
</ul>
<h3><strong>📌 코드에서 적용된 부분</strong></h3>
<pre><code class="language-js">const Store = (function () {
    let kanbanNodes = null;

    if (kanbanNodes === null) initStore();  // 최초 실행 시 데이터 로드

    const setData = ({ columns }) =&gt; {
        kanbanNodes = columns;
    };

    const getData = () =&gt; kanbanNodes;

    const render = () =&gt; renderKanban(kanbanNodes);

    return { setData, getData, render };
})();
</code></pre>
<ul>
<li>즉시 실행 함수로 Store를 한 번만 생성해 <strong>싱글톤 패턴을 적용</strong>.</li>
<li><code inline="">Store.setData()</code>, <code inline="">Store.getData()</code>, <code inline="">Store.render()</code> 같은 메서드를 통해 <strong>전역에서 동일한 상태를 조작</strong> 가능.</li>
</ul>
<hr>
<h2>2️⃣ 클로저 (Closure)</h2>
<h3><strong>📌 왜 필요한가?</strong></h3>
<ul>
<li><code inline="">kanbanNodes</code>를 <strong>외부에서 직접 수정하지 못하도록 보호</strong>하고, 오직 <code inline="">setData()</code>를 통해서만 변경할 수 있도록 하기 위해 클로저를 사용했다.</li>
<li>즉, <strong>데이터를 캡슐화</strong>하여 Store 내부에서만 관리되도록 만들었다.</li>
<li>클로저를 사용하면 <strong>불필요한 전역 변수 생성 없이 상태를 유지</strong>할 수 있다.</li>
</ul>
<h3><strong>💡 적용 방식</strong></h3>
<ul>
<li><code inline="">kanbanNodes</code>는 Store 내부에서 선언되며, <code inline="">setData()</code>와 <code inline="">getData()</code>를 통해서만 접근 가능하다.</li>
<li><code inline="">kanbanNodes</code>는 Store 내부에서 유지되며, <strong>외부에서는 직접 변경할 수 없음</strong>.</li>
</ul>
<h3><strong>📌 코드에서 적용된 부분</strong></h3>
<pre><code class="language-js">const Store = (function () {
    let kanbanNodes = null;  // 클로저를 활용한 상태 보호

    const setData = ({ columns }) =&gt; {
        kanbanNodes = columns;
    };

    const getData = () =&gt; kanbanNodes;
})();
</code></pre>
<ul>
<li><code inline="">kanbanNodes</code>는 Store 내부에 존재하므로 <strong>외부에서 직접 변경할 수 없음</strong>.</li>
<li><code inline="">setData()</code>를 통해서만 값을 변경할 수 있으며, 이로 인해 <strong>불변성이 유지</strong>된다.</li>
</ul>
<hr>
<h2>3️⃣ fetch API를 활용한 데이터 로드</h2>
<h3><strong>📌 왜 필요한가?</strong></h3>
<ul>
<li>Kanban 보드의 초기 데이터를 JSON 파일에서 비동기적으로 가져와야 한다.</li>
<li>데이터를 가져온 후 <strong>스토어에 저장하고</strong>, 이후 <code inline="">render()</code>를 호출하여 UI를 업데이트해야 한다.</li>
<li>비동기 처리를 위해 <code inline="">fetch()</code>를 사용하여 데이터를 요청하고, 성공적으로 가져오면 <code inline="">setData()</code>를 호출하는 방식으로 설계했다.</li>
</ul>
<h3><strong>💡 적용 방식</strong></h3>
<ul>
<li><code inline="">initStore()</code> 함수에서 <code inline="">fetch(".././data/mock.json")</code>을 호출하여 JSON 데이터를 가져온다.</li>
<li>데이터를 가져온 후 <code inline="">Store.setData(data)</code>를 호출하여 스토어를 업데이트하고, UI를 다시 렌더링한다.</li>
<li><code inline="">catch()</code>를 사용해 <strong>오류를 처리</strong>하고, 데이터를 가져오는 과정에서 문제가 생기면 로그를 출력하도록 했다.</li>
</ul>
<h3><strong>📌 코드에서 적용된 부분</strong></h3>
<pre><code class="language-js">function initStore() {
    fetch(".././data/mock.json")
        .then(response =&gt; response.json())
        .then(data =&gt; {
            Store.setData(data);
            Store.render();  // 데이터 로드 후 UI 갱신
        })
        .catch(error =&gt; console.error(`데이터 로드 오류: ${error})`));
}
</code></pre>
<ul>
<li><code inline="">fetch()</code>를 사용해 JSON 데이터를 가져온 후, <code inline="">Store.setData(data)</code>를 호출하여 상태를 업데이트함.</li>
<li>데이터를 다 가져온 후 UI를 업데이트하도록 <code inline="">Store.render()</code>를 호출함.</li>
<li><code inline="">catch()</code>를 사용해 <strong>네트워크 오류 등의 예외 처리</strong>를 수행.</li>
</ul>
<hr>
<h2><strong>🎯 결론</strong></h2>
<p>이 코드에서 <strong>싱글톤 패턴, 클로저, fetch API</strong>를 활용한 이유는 다음과 같다.</p>

개념 | 역할
-- | --
싱글톤 패턴 | Kanban 보드의 상태를 전역에서 하나의 Store로 관리
클로저 | kanbanNodes를 외부에서 직접 수정하지 못하도록 보호
fetch API | JSON 데이터를 가져와 스토어를 업데이트하고 UI를 렌더링


<p>💡 <strong>이러한 설계를 통해 Store가 Kanban 보드의 중심이 되고, UI는 항상 Store의 상태를 기반으로 렌더링되도록 만들었다!</strong> 🚀</p></body></html><!--EndFragment-->
</body>
</html>