---
layout: case-study
case_study: batch-monitoring
permalink: /portfolio/batch-monitoring/
---
<section id="why" class="case-section" data-case-section markdown="1">
<h2><span class="section-no">01</span>왜 만들었나</h2>

처음에는 Grafana로 로그를 봤습니다. 로그는 볼 수 있었지만, 사용자가 어느 화면의 어느 요소에서 막히는지와 클릭 하나가 어떤 서버 호출로 이어지는지는 보기 어려웠습니다. 로그 저장소인 Loki와 수집기인 Alloy는 그대로 두고, 브라우저에서 사용자 행동을 모으는 수집 모듈과 조회 화면을 직접 개발했습니다.

수집 모듈은 입력값과 검색어를 읽지 않습니다. 입력 요소를 누른 클릭은 기록하지 않고, 클릭한 요소는 태그, id, 버튼 글자로만 남깁니다. 버튼 글자도 숫자, 메일, 주소, 파일명이 들어 있으면 버립니다.
</section>

<section id="frustration" class="case-section" data-case-section markdown="1">
<h2><span class="section-no">02</span>불편 신호</h2>

사용자가 불편을 겪은 것으로 볼 수 있는 행동 세 가지를 모아, 어느 화면의 어느 요소에서 많이 나왔는지 순위로 보여 줍니다.

- 연타: 같은 요소 또는 반경 24px 안을 1초 안에 3번 이상 누름
- 무반응 클릭: 누를 수 있어 보이는 요소를 눌렀는데 1초 동안 화면 변화가 없음
- 바로 나가기: 화면을 열고 5초 안에 이전 화면으로 돌아감

비율은 세션 단위로 계산하고, 세션이 30개 미만이면 판정하지 않습니다.

<figure class="monitor-capture is-wide">
  <a href="{{ '/assets/portfolio/batch-monitoring/frustration.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/portfolio/batch-monitoring/frustration.png' | relative_url }}" alt="불편 신호 위치 표: 신호 종류, 화면 이름, 누른 요소, 횟수, 사용자 수, 마지막 발생 시점을 횟수가 많은 순으로 나열" width="1815" height="678" loading="lazy"></a>
  <figcaption>화면과 요소별 불편 신호를 횟수 순으로 보여 주는 표입니다. 화면 코드는 가렸습니다. 클릭하면 원본 크기로 열립니다.<span class="log-flow-hint"> 좁은 화면에서는 좌우로 밀어 볼 수 있습니다.</span></figcaption>
</figure>
</section>

<section id="timeline" class="case-section" data-case-section markdown="1">
<h2><span class="section-no">03</span>세션 타임라인</h2>

한 세션에서 연 화면, 누른 탭과 버튼, 그때 나간 서버 호출을 시간순으로 한 줄씩 보여 줍니다.

<figure class="monitor-capture is-panel">
  <a href="{{ '/assets/portfolio/batch-monitoring/session-timeline.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/portfolio/batch-monitoring/session-timeline.png' | relative_url }}" alt="세션 타임라인 패널: 누른 링크와 버튼 아래에 그때 나간 서버 호출과 응답 코드, 걸린 시간이 묶여 있고, 주황색으로 표시된 외부 시스템 문서 조회 줄은 11.8초" width="415" height="680" loading="lazy"></a>
  <figcaption>본인 세션의 타임라인입니다. 링크나 버튼을 누른 뒤 나간 서버 호출이 그 아래에 묶여 보입니다. 주황색 줄은 외부 시스템의 문서 조회로, 11.8초 걸렸습니다. 로그인 ID, 접속 주소, 세션 ID는 가렸습니다.</figcaption>
</figure>

누른 뒤 화면이 늦게 반응한 경우는 "느린 반응"으로 표시하고, 걸린 시간을 입력 대기, 처리, 그리기로 나눠 어느 단계가 오래 걸렸는지 보여 줍니다.

<figure class="monitor-capture is-snippet">
  <a href="{{ '/assets/portfolio/batch-monitoring/slow-interaction.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/portfolio/batch-monitoring/slow-interaction.png' | relative_url }}" alt="타임라인의 느린 반응 줄: 7일 버튼을 누른 조작이 296ms 걸렸고 입력 대기 1, 처리 252, 그리기 43으로 나뉘어 표시됨" width="390" height="96" loading="lazy"></a>
  <figcaption>누른 뒤 반응이 늦은 조작은 걸린 시간을 입력 대기, 처리, 그리기로 나눠 보여 줍니다.</figcaption>
</figure>
</section>

<section id="vitals" class="case-section" data-case-section markdown="1">
<h2><span class="section-no">04</span>화면 속도</h2>

2026년 12월부터 Web Vitals 세 가지를 수집합니다.

- LCP: 화면에서 가장 큰 요소가 그려질 때까지 걸린 시간
- CLS: 화면이 뜨는 동안 요소가 밀린 정도
- INP: 누른 뒤 화면이 반응할 때까지 걸린 시간

LCP와 CLS는 75번째 백분위(p75) 값과 기준을 넘은 화면 수로 봅니다. INP가 느렸던 조작은 세션 타임라인에 "느린 반응"으로 남습니다. 수집을 시작한 지 얼마 되지 않아 표본은 아직 적습니다.

<figure class="monitor-capture is-stack">
  <a href="{{ '/assets/portfolio/batch-monitoring/web-vitals.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/portfolio/batch-monitoring/web-vitals.png' | relative_url }}" alt="화면 속도 패널: LCP의 p75 0.34초와 4초 초과 비율, CLS의 p75 0.11과 0.25 초과 화면 수" width="920" height="228" loading="lazy"></a>
  <figcaption>LCP와 CLS의 p75, 기준을 넘은 화면 수입니다. 클릭하면 원본 크기로 열립니다.</figcaption>
</figure>
</section>

<section id="all-logs" class="case-section" data-case-section markdown="1">
<h2><span class="section-no">05</span>컨테이너 로그</h2>

Docker Swarm의 각 노드에서 Alloy가 해당 노드의 컨테이너별 로그 파일을 읽어 Loki로 전송합니다. 모니터링 화면에서는 서비스별 로그를 한곳에서 조회합니다.

<figure class="log-flow">
  <div class="log-flow-scroll">
  <svg viewBox="0 0 770 234" role="img" aria-labelledby="logflow-title logflow-desc" xmlns="http://www.w3.org/2000/svg">
    <title id="logflow-title">로그 수집과 조회 구조</title>
    <desc id="logflow-desc">각 Swarm 노드에서 컨테이너마다 별도의 json-file 로그 파일에 기록됩니다. 같은 노드의 Alloy가 이 파일들을 읽어 Loki로 전송하고, 모니터링 화면은 Loki에서 로그를 조회합니다.</desc>
    <defs>
      <marker id="lf-send" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 10 5 0 10z" fill="#0f766e"/></marker>
      <marker id="lf-query" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 10 5 0 10z" fill="#4b5563"/></marker>
      <marker id="lf-result" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 10 5 0 10z" fill="#1d4ed8"/></marker>
      <marker id="lf-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0 10 5 0 10z" fill="#6b7280"/></marker>
      <g id="lf-container"><rect width="32" height="26" rx="4" fill="#fff" stroke="#4b5563" stroke-width="1.6"/><path d="M5 9h22M5 17h22" stroke="#4b5563" stroke-width="1.6"/></g>
      <g id="lf-file"><path d="M0 4a4 4 0 0 1 4-4h16l10 10v22a4 4 0 0 1-4 4H4a4 4 0 0 1-4-4z" fill="#fff" stroke="#4b5563" stroke-width="1.6"/><path d="M20 0v10h10" fill="none" stroke="#4b5563" stroke-width="1.6"/><path d="M7 18h16M7 25h16" stroke="#9ca3af" stroke-width="2"/></g>
      <g id="lf-alloy"><rect width="44" height="38" rx="7" fill="#e7f4ef" stroke="#0f766e" stroke-width="1.8"/><path d="M11 10h22L25 21v9l-6-3v-6z" fill="#0f766e"/></g>
      <g id="lf-browser"><rect width="70" height="60" rx="6" fill="#fff" stroke="#4b5563" stroke-width="1.8"/><path d="M0 14h70" stroke="#4b5563" stroke-width="1.8"/><circle cx="9" cy="7" r="2.2" fill="#4b5563"/><circle cx="17" cy="7" r="2.2" fill="#4b5563"/><circle cx="25" cy="7" r="2.2" fill="#4b5563"/><path d="M10 28h50M10 38h36M10 48h44" stroke="#9ca3af" stroke-width="2.4"/></g>
    </defs>
    <rect x="8" y="8" width="552" height="212" rx="10" fill="#f6faf8" stroke="#6b8f84" stroke-width="1.6" stroke-dasharray="7 5"/>
    <text x="24" y="35" class="lf-t lf-b">Docker Swarm</text>
    <rect x="23" y="48" width="342" height="156" rx="8" fill="#fff" stroke="#b5c4be" stroke-width="1.4"/>
    <text x="40" y="75" class="lf-t lf-b">각 Swarm 노드</text>
    <g fill="none" stroke="#6b7280" stroke-width="2">
      <path d="M98 111H158 M196 111H230V136 M98 161H158 M196 161H230V136 M230 136H270" />
    </g>
    <use href="#lf-container" x="64" y="98"/>
    <use href="#lf-file" x="162" y="93"/>
    <use href="#lf-container" x="64" y="148"/>
    <use href="#lf-file" x="162" y="143"/>
    <use href="#lf-alloy" x="271" y="117"/>
    <text x="80" y="193" class="lf-t" text-anchor="middle">컨테이너</text>
    <text x="177" y="193" class="lf-t" text-anchor="middle">json-file</text>
    <text x="293" y="193" class="lf-t" text-anchor="middle">Alloy</text>
    <path d="M315 136H458" stroke="#0f766e" stroke-width="2.6" fill="none" marker-end="url(#lf-send)"/>
    <text x="410" y="123" class="lf-t" text-anchor="middle">전송</text>
    <g transform="translate(0 -58)">
    <path d="M462 176v36a25 7 0 0 0 50 0v-36" fill="#fff" stroke="#4b5563" stroke-width="1.8"/>
    <ellipse cx="487" cy="176" rx="25" ry="7" fill="#e5e7eb" stroke="#4b5563" stroke-width="1.8"/>
    <path d="M462 194a25 7 0 0 0 50 0" fill="none" stroke="#4b5563" stroke-width="1.8"/>
    <text x="487" y="246" class="lf-t lf-b" text-anchor="middle">Loki</text>
    <text x="487" y="268" class="lf-t" text-anchor="middle">로그 저장</text>
    <path d="M646 182H516" stroke="#4b5563" stroke-width="2.2" stroke-dasharray="6 4" fill="none" marker-end="url(#lf-query)"/>
    <text x="604" y="170" class="lf-t" text-anchor="middle" fill="#4b5563">조회 요청</text>
    <path d="M516 206H646" stroke="#1d4ed8" stroke-width="2.2" fill="none" marker-end="url(#lf-result)"/>
    <text x="604" y="230" class="lf-t" text-anchor="middle" fill="#1d4ed8">조회 결과</text>
    <use href="#lf-browser" x="650" y="164"/>
    <text x="685" y="252" class="lf-t lf-b" text-anchor="middle">운영 모니터링</text>
    <text x="685" y="274" class="lf-t" text-anchor="middle">Next.js</text>
    </g>
  </svg>
  </div>
  <figcaption>각 노드의 Alloy가 Docker 로그 파일을 읽어 Loki로 보냅니다.<span class="log-flow-hint"> 좁은 화면에서는 좌우로 밀어 볼 수 있습니다.</span></figcaption>
</figure>

앱·레벨·검색어·request_id·기간으로 컨테이너 로그를 조회합니다. API·Worker·프론트 로그가 시각순으로 한 목록에 섞여 보이고, HTTP 요청은 메서드·응답 코드·처리 시간이 함께 보입니다. 같은 조회 범위의 시간대별 건수, 레벨 분포, 요청 경로별 건수·5xx·p95도 화면 오른쪽 패널에 보입니다.

<figure class="monitor-capture">
  <a href="{{ '/assets/portfolio/batch-monitoring/all-logs.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/portfolio/batch-monitoring/all-logs.png' | relative_url }}" alt="전체 로그 화면: 왼쪽에 앱·레벨·기간 필터와 시각순 로그 목록, 오른쪽에 시간대별 건수·레벨 분포·요청 경로별 집계 패널" width="2989" height="1471" loading="lazy"></a>
  <figcaption>전체 로그 화면 전체 캡처입니다. 클릭하면 원본 크기로 열립니다. 이름, 로그인 ID, 접속 주소, 운송장·문서 번호, 파일명, 폴더 경로, 고객사명, 본사 시스템 이름은 가렸습니다.</figcaption>
</figure>

매일 로그에서 반복되는 오류와 응답이 느린 요청을 찾아 개선할 부분을 정합니다. 요청 상세 화면에서는 같은 request_id의 로그가 기록 시각순으로 나열됩니다.

<figure class="monitor-capture">
  <a href="{{ '/assets/portfolio/batch-monitoring/request-detail.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/portfolio/batch-monitoring/request-detail.png' | relative_url }}" alt="요청 상세 화면: 선택한 로그 한 줄과 같은 request_id의 로그가 기록 시각순으로 나열된 패널" width="2991" height="1474" loading="lazy"></a>
  <figcaption>요청 상세 화면 전체 캡처입니다. 클릭하면 원본 크기로 열립니다. 접속 주소, 서버 이름, 문서 번호, 파일명, 폴더 경로, 고객사명, 본사 시스템 이름은 가렸습니다.</figcaption>
</figure>
</section>
