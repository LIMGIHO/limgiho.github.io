---
layout: case-study
case_study: batch-monitoring
permalink: /portfolio/batch-monitoring/
---
<section id="why" class="case-section" data-case-section markdown="1">
<h2><span class="section-no">01</span>왜 만들었나</h2>

API·Worker 등 여러 컨테이너의 로그를 한곳에서 보기 위해 만들었습니다. 목적은 배치 작업 확인에 그치지 않고, 사용자가 화면을 어떻게 쓰는지, 알려지지 않은 채 반복되는 에러가 있는지, 응답이 느린 요청이 어디인지, 손봐야 할 기술 부채 후보가 무엇인지를 로그로 파악하는 것입니다.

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
    <text x="685" y="252" class="lf-t lf-b" text-anchor="middle">로그 모니터링</text>
    <text x="685" y="274" class="lf-t" text-anchor="middle">Next.js</text>
    </g>
  </svg>
  </div>
  <figcaption>각 노드의 Alloy가 Docker 로그 파일을 읽어 Loki로 보냅니다.<span class="log-flow-hint"> 좁은 화면에서는 좌우로 밀어 볼 수 있습니다.</span></figcaption>
</figure>
</section>

<section id="all-logs" class="case-section" data-case-section markdown="1">
<h2><span class="section-no">02</span>전체 로그 화면</h2>

앱·레벨·검색어·request_id·기간으로 컨테이너 로그를 조회합니다. API·Worker·프론트(KREAM_APP) 로그가 시각순으로 한 목록에 섞여 보이고, HTTP 요청은 메서드·응답 코드·처리 시간이 함께 보입니다. 같은 조회 범위의 시간대별 건수, 레벨 분포, 요청 경로별 건수·5xx·p95도 화면 오른쪽 패널에 보입니다.

<figure class="monitor-capture">
  <a href="{{ '/assets/portfolio/batch-monitoring/all-logs.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/portfolio/batch-monitoring/all-logs.png' | relative_url }}" alt="전체 로그 화면: 왼쪽에 앱·레벨·기간 필터와 시각순 로그 목록, 오른쪽에 시간대별 건수·레벨 분포·요청 경로별 집계 패널" width="2989" height="1471" loading="lazy"></a>
  <figcaption>전체 로그 화면 전체 캡처입니다. 클릭하면 원본 크기로 열립니다. 이름, 로그인 ID, 접속 주소, 운송장·문서 번호, 파일명만 가렸습니다.</figcaption>
</figure>
</section>

<section id="reading" class="case-section" data-case-section markdown="1">
<h2><span class="section-no">03</span>매일 로그 확인과 개선</h2>

매일 로그에서 반복되는 오류와 응답이 느린 요청을 찾아 개선할 부분을 정합니다. 요청 상세 화면에서는 같은 request_id의 로그가 기록 시각순으로 나열됩니다.

<figure class="monitor-capture">
  <a href="{{ '/assets/portfolio/batch-monitoring/request-detail.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/portfolio/batch-monitoring/request-detail.png' | relative_url }}" alt="요청 상세 화면: 선택한 로그 한 줄과 같은 request_id의 로그가 기록 시각순으로 나열된 패널" width="2991" height="1474" loading="lazy"></a>
  <figcaption>요청 상세 화면 전체 캡처입니다. 클릭하면 원본 크기로 열립니다.</figcaption>
</figure>
</section>
