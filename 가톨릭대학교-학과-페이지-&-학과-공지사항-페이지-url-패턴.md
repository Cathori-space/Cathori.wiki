<html>
<body>
<!--StartFragment--><h1 data-section-id="15fdeva" data-start="86" data-end="105">1️⃣ 전체 구조 (핵심 요약)</h1>
<p data-start="107" data-end="128">각 학과는 다음 2단 구조로 되어 있음</p>
<pre class="overflow-visible! px-0!" data-start="130" data-end="161"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="w-full overflow-x-hidden overflow-y-auto pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>[메인 페이지] → [공지 게시판 페이지]</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="163" data-end="166">
<h1 data-section-id="gjr9ib" data-start="168" data-end="183">2️⃣ 메인 URL 패턴</h1>
<h2 data-section-id="1gbqqlm" data-start="185" data-end="196">✔️ 기본 패턴</h2>
<pre class="overflow-visible! px-0!" data-start="198" data-end="248"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="w-full overflow-x-hidden overflow-y-auto pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>https://www.catholic.ac.kr/{학과코드}/index.do</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-section-id="1hrqnwy" data-start="250" data-end="256">예시</h3>
<ul data-start="257" data-end="291">
<li data-section-id="tcb1ny" data-start="257" data-end="267">
business
</li>
<li data-section-id="1j3efqs" data-start="268" data-end="274">
csie
</li>
<li data-section-id="yhmsu8" data-start="275" data-end="279">
ai
</li>
<li data-section-id="1ml6mmm" data-start="280" data-end="291">
chemistry
</li>
</ul>
<hr data-start="293" data-end="296">
<h2 data-section-id="1uimuj6" data-start="298" data-end="306">✔️ 특징</h2>
<ul data-start="307" data-end="370">
<li data-section-id="1kkycmo" data-start="307" data-end="336">
<code data-start="309" data-end="329">www.catholic.ac.kr</code> 도메인 사용
</li>
<li data-section-id="1dg4h8y" data-start="337" data-end="356">
<code data-start="339" data-end="347">{학과코드}</code> = 학과 식별자
</li>
<li data-section-id="8zx06l" data-start="357" data-end="370">
거의 모든 학과 공통
</li>
</ul>
<hr data-start="372" data-end="375">
<h2 data-section-id="1uijvce" data-start="377" data-end="385">✔️ 예외</h2>
<pre class="overflow-visible! px-0!" data-start="386" data-end="574"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="w-full overflow-x-hidden overflow-y-auto pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>https://children.catholic.ac.kr/children/index.do</span><br><span>https://gamc.catholic.ac.kr/gamc/index.do</span><br><span>https://catholic-college.catholic.ac.kr/...</span><br><span>https://major-convergence.catholic.ac.kr/...</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="576" data-end="589">→ 서브도메인 별도 사용</p>
<hr data-start="591" data-end="594">
<h1 data-section-id="1hdj0zf" data-start="596" data-end="621">3️⃣ 공지사항 URL 패턴 (가장 중요)</h1>
<h2 data-section-id="1s7lq57" data-start="623" data-end="637">✔️ 핵심 공통 패턴</h2>
<pre class="overflow-visible! px-0!" data-start="639" data-end="703"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="w-full overflow-x-hidden overflow-y-auto pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>https://{학과코드}.catholic.ac.kr/{학과코드}/community/notice.do</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="705" data-end="708">
<h2 data-section-id="1uijumi" data-start="710" data-end="718">✔️ 예시</h2>
<pre class="overflow-visible! px-0!" data-start="720" data-end="890"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="w-full overflow-x-hidden overflow-y-auto pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>https://csie.catholic.ac.kr/csie/community/notice.do</span><br><span>https://ai.catholic.ac.kr/ai/community/notice.do</span><br><span>https://business.catholic.ac.kr/business/community/notice.do</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="892" data-end="895">
<h2 data-section-id="3nveiq" data-start="897" data-end="908">✔️ 규칙 정리</h2>
<ul data-start="910" data-end="973">
<li data-section-id="10yw5z4" data-start="910" data-end="924">
서브도메인 = 학과코드
</li>
<li data-section-id="at9ni9" data-start="925" data-end="945">
path에도 동일한 학과코드 포함
</li>
<li data-section-id="eooo7l" data-start="946" data-end="973">
<code data-start="948" data-end="970">/community/notice.do</code> 고정
</li>
</ul>
<hr data-start="975" data-end="978">
<h1 data-section-id="1x39vlx" data-start="980" data-end="1003">4️⃣ 공지 URL 변환 규칙 (핵심)</h1>
<h2 data-section-id="1ge7o17" data-start="1005" data-end="1024">🔥 메인 → 공지 변환 가능</h2>
<pre class="overflow-visible! px-0!" data-start="1026" data-end="1127"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="w-full overflow-x-hidden overflow-y-auto pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>www.catholic.ac.kr/{code}/index.do</span><br><span>        ↓</span><br><span>{code}.catholic.ac.kr/{code}/community/notice.do</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1129" data-end="1132">
<h2 data-section-id="1uijumi" data-start="1134" data-end="1142">✔️ 예시</h2>
<pre class="overflow-visible! px-0!" data-start="1144" data-end="1231"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="w-full overflow-x-hidden overflow-y-auto pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>www.catholic.ac.kr/csie/index.do</span><br><span>→ csie.catholic.ac.kr/csie/community/notice.do</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1233" data-end="1236">
<h2 data-section-id="1uij3um" data-start="1238" data-end="1246">✔️ 의미</h2>
<p data-start="1247" data-end="1281">→ 학과코드만 추출하면<br data-start="1259" data-end="1262">
<strong data-start="1262" data-end="1281">공지 URL 자동 생성 가능</strong></p>
<hr data-start="1283" data-end="1286">
<h1 data-section-id="12tcv7b" data-start="1288" data-end="1304">5️⃣ 예외 패턴 (중요)</h1>
<h2 data-section-id="ntdjrf" data-start="1306" data-end="1323">❌ 1. 다른 게시판 경로</h2>
<h3 data-section-id="1xor5py" data-start="1325" data-end="1332">일본어</h3>
<pre class="overflow-visible! px-0!" data-start="1333" data-end="1357"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="w-full overflow-x-hidden overflow-y-auto pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>/major/notice.do</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1359" data-end="1362">
<h2 data-section-id="s4yp04" data-start="1364" data-end="1378">❌ 2. 특수 사이트</h2>
<h3 data-section-id="o4zcti" data-start="1380" data-end="1388">학부대학</h3>
<pre class="overflow-visible! px-0!" data-start="1389" data-end="1420"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="w-full overflow-x-hidden overflow-y-auto pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>/notification/notice.do</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-section-id="qclsaz" data-start="1422" data-end="1430">융합전공</h3>
<pre class="overflow-visible! px-0!" data-start="1431" data-end="1456"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="w-full overflow-x-hidden overflow-y-auto pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>/notice/notice.do</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1458" data-end="1461">
<h2 data-section-id="1uig3k7" data-start="1463" data-end="1471">✔️ 정리</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
유형 | 경로
-- | --
기본 | /community/notice.do
일본어 | /major/notice.do
학부대학 | /notification/notice.do
융합전공 | /notice/notice.do

</div></div>
<hr data-start="1623" data-end="1626">
<h1 data-section-id="1nfruz0" data-start="1628" data-end="1646">6️⃣ 크롤링 전략 (실전용)</h1>
<h2 data-section-id="bk15ih" data-start="1648" data-end="1663">1. URL 생성 방식</h2>
<pre class="overflow-visible! px-0!" data-start="1665" data-end="1724"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="w-full overflow-x-hidden overflow-y-auto pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>1. 학과코드 추출</span><br><span>2. 기본 패턴으로 공지 URL 생성</span><br><span>3. 예외 테이블로 덮어쓰기</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1726" data-end="1729">
<h2 data-section-id="14dsxil" data-start="1731" data-end="1742">2. 추천 구조</h2>
<pre class="overflow-visible! px-0!" data-start="1744" data-end="1883"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="w-full overflow-x-hidden overflow-y-auto"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>[</span><br><span>  {</span><br><span>    "name": </span><span class="ͼc">"컴퓨터정보공학"</span><span>,</span><br><span>    "code": </span><span class="ͼc">"csie"</span><span>,</span><br><span>    "notice_url": </span><span class="ͼc">"https://csie.catholic.ac.kr/csie/community/notice.do"</span><br><span>  }</span><br><span>]</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1885" data-end="1888">
<h2 data-section-id="17ty4f0" data-start="1890" data-end="1901">3. 예외 처리</h2>
<pre class="overflow-visible! px-0!" data-start="1903" data-end="1976"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="w-full overflow-x-hidden overflow-y-auto"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>{</span><br><span>  "code": </span><span class="ͼc">"japanese"</span><span>,</span><br><span>  "notice_path": </span><span class="ͼc">"/major/notice.do"</span><br><span>}</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1978" data-end="1981">
<h1 data-section-id="17u71sk" data-start="1983" data-end="1994">7️⃣ 핵심 결론</h1>
<h2 data-section-id="9nit8d" data-start="1996" data-end="2008">1. 메인 URL</h2>
<ul data-start="2009" data-end="2029">
<li data-section-id="eyv6ei" data-start="2009" data-end="2029">
단순 링크용 (크롤링 필요 없음)
</li>
</ul>
<h2 data-section-id="zgaxvr" data-start="2031" data-end="2043">2. 공지 URL</h2>
<ul data-start="2044" data-end="2055">
<li data-section-id="12ekhko" data-start="2044" data-end="2055">
실제 크롤링 대상
</li>
</ul>
<hr data-start="2057" data-end="2060">
<h2 data-section-id="hj3d8h" data-start="2062" data-end="2077">3. 가장 중요한 규칙</h2>
<pre class="overflow-visible! px-0!" data-start="2079" data-end="2112"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="w-full overflow-x-hidden overflow-y-auto pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>학과코드만 알면 대부분 공지 URL 생성 가능</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2114" data-end="2117">
<h2 data-section-id="1581l0o" data-start="2119" data-end="2137">4. 반드시 고려해야 할 것</h2>
<ul data-start="2139" data-end="2184">
<li data-section-id="16vd0nx" data-start="2139" data-end="2152">
일부 경로 예외 존재
</li>
<li data-section-id="3ujvms" data-start="2153" data-end="2166">
서브도메인 기반 구조
</li>
<li data-section-id="19fdakf" data-start="2167" data-end="2184">
동일 URL 학과 중복 존재
</li>
</ul>
<hr data-start="2186" data-end="2189">
<h1 data-section-id="3zx6cz" data-start="2191" data-end="2203">8️⃣ 한 줄 정리</h1>
<p data-start="2205" data-end="2244">이 구조는<br data-start="2210" data-end="2213">
<strong data-start="2213" data-end="2244">“학과코드 기반 규칙 + 일부 예외 처리” 구조다</strong></p><!--EndFragment-->
</body>
</html>

<hr>
1. 경영대학

경영학과: https://www.catholic.ac.kr/business/index.do

https://business.catholic.ac.kr/business/community/notice.do

회계학과: https://www.catholic.ac.kr/accounting/index.do
https://accounting.catholic.ac.kr/accounting/community/notice.do

2. 글로벌경영학부

국제경영학과: https://www.catholic.ac.kr/gbs/index.do
https://gbs.catholic.ac.kr/gbs/community/notice.do

세계회계금융학과: https://www.catholic.ac.kr/accounting/index.do
https://accounting.catholic.ac.kr/accounting/community/notice.do

IT파이낸스학과: https://www.catholic.ac.kr/gbs/index.do
https://gbs.catholic.ac.kr/gbs/community/notice.do

3. 바이오헬스융합

생명공학: https://www.catholic.ac.kr/biotech/index.do
https://biotech.catholic.ac.kr/biotech/community/notice.do

바이오메디컬화학공학: https://www.catholic.ac.kr/bmce/index.do
https://bmce.catholic.ac.kr/bmce/community/notice.do

AI의공학: https://www.catholic.ac.kr/aibme/index.do
https://aibme.catholic.ac.kr/aibme/community/notice.do

의생명과학: https://www.catholic.ac.kr/mbs/index.do
https://mbs.catholic.ac.kr/mbs/community/notice.do

바이오메디컬소프트웨어: https://www.catholic.ac.kr/bmsw/index.do
https://bmsw.catholic.ac.kr/bmsw/community/notice.do

4. AI전자정보융합
컴퓨터정보공학: https://www.catholic.ac.kr/csie/index.do
https://csie.catholic.ac.kr/csie/community/notice.do

미디어기술컨텐츠: https://www.catholic.ac.kr/mtc/index.do
https://mtc.catholic.ac.kr/mtc/community/notice.do

정보통신전자공학: https://www.catholic.ac.kr/ice/index.do
https://ice.catholic.ac.kr/ice/community/notice.do

인공지능: https://www.catholic.ac.kr/ai/index.do
https://ai.catholic.ac.kr/ai/community/notice.do

데이터사이언스: https://www.catholic.ac.kr/datascience/index.do
https://datascience.catholic.ac.kr/datascience/community/notice.do

5. 약학대학

약학: https://www.catholic.ac.kr/pharmacy/index.do
https://pharmacy.catholic.ac.kr/pharmacy/community/notice.do

6.인문사회계열
국어국문: https://www.catholic.ac.kr/korean/index.do
https://korean.catholic.ac.kr/korean/community/notice.do

철학: https://www.catholic.ac.kr/philosophy/index.do
https://philosophy.catholic.ac.kr/philosophy/community/notice.do

국사: https://www.catholic.ac.kr/koreanhistory/index.do
https://koreanhistory.catholic.ac.kr/koreanhistory/community/notice.do

영어영문: https://www.catholic.ac.kr/english/index.do
https://english.catholic.ac.kr/english/community/notice.do

중국언어문화: https://www.catholic.ac.kr/cn/index.do
https://cn.catholic.ac.kr/cn/community/notice.do

일어일본문화: https://www.catholic.ac.kr/japanese/index.do
https://japanese.catholic.ac.kr/japanese/major/notice.do

프랑스어문화: https://www.catholic.ac.kr/french/index.do
https://french.catholic.ac.kr/french/community/notice.do

사회복지: https://www.catholic.ac.kr/socialwelfare/index.do
https://socialwelfare.catholic.ac.kr/socialwelfare/community/notice.do

심리: https://www.catholic.ac.kr/psychology/index.do
https://psychology.catholic.ac.kr/psychology/community/notice.do

사회: https://www.catholic.ac.kr/sociology/index.do
https://sociology.catholic.ac.kr/sociology/community/notice.do

아동: https://children.catholic.ac.kr/children/index.do
https://children.catholic.ac.kr/children/community/notice.do

특수교육: https://www.catholic.ac.kr/sped/index.do
https://sped.catholic.ac.kr/sped/community/notice.do

국제학부: https://www.catholic.ac.kr/is/index.do
https://is.catholic.ac.kr/is/community/notice.do

법학: https://www.catholic.ac.kr/law/index.do
https://law.catholic.ac.kr/law/community/notice.do

경제: https://www.catholic.ac.kr/economics/index.do
https://economics.catholic.ac.kr/economics/community/notice.do

행정: https://www.catholic.ac.kr/pa/index.do
https://pa.catholic.ac.kr/pa/community/notice.do

글로벌경영: https://www.catholic.ac.kr/globalbiz/index.do
https://globalbiz.catholic.ac.kr/globalbiz/community/notice.do

한국어문화: https://www.catholic.ac.kr/klc/index.do
https://klc.catholic.ac.kr/klc/community/notice.do

7. 자연공학계열
화학: https://www.catholic.ac.kr/chemistry/index.do
https://chemistry.catholic.ac.kr/chemistry/community/notice.do

수학: https://www.catholic.ac.kr/math/index.do
https://math.catholic.ac.kr/math/community/notice.do

물리: https://www.catholic.ac.kr/physics/index.do
https://physics.catholic.ac.kr/physics/community/notice.do

에너지환경공학: https://www.catholic.ac.kr/envi/index.do
https://envi.catholic.ac.kr/envi/community/notice.do

공간디자인소비자: https://www.catholic.ac.kr/design/index.do
https://design.catholic.ac.kr/design/community/notice.do

의류: https://www.catholic.ac.kr/clothing/index.do
https://clothing.catholic.ac.kr/clothing/community/notice.do

식품영양: https://www.catholic.ac.kr/fn/index.do
https://fn.catholic.ac.kr/fn/community/notice.do

8. 예체능계열
음악: https://www.catholic.ac.kr/music/index.do
https://music.catholic.ac.kr/music/community/notice.do

성악: https://www.catholic.ac.kr/voice/index.do
https://voice.catholic.ac.kr/voice/community/notice.do

예술미디어융합: https://gamc.catholic.ac.kr/gamc/index.do
https://gamc.catholic.ac.kr/gamc/community/notice.do

9. 교직과정
교직: https://www.catholic.ac.kr/teaching/index.do
https://teaching.catholic.ac.kr/teaching/community/notice.do

10. 자유전공
자유전공: https://www.catholic.ac.kr/liberal/index.do
https://liberal.catholic.ac.kr/liberal/community/notice.do

11. CUK 특화
학부대학: https://catholic-college.catholic.ac.kr/catholic_college/index.do
https://catholic-college.catholic.ac.kr/catholic_college/notification/notice.do

융합전공: https://major-convergence.catholic.ac.kr/major_convergence/index.do
https://major-convergence.catholic.ac.kr/major_convergence/notice/notice.do