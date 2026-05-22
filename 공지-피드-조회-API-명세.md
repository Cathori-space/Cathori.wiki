<html>
<body>
<!--StartFragment--><h2>3. 공지 피드조회</h2>
<h4>HTTP 메서드 &amp; URL</h4>
<pre><code class="language-java">GET /api/notices?category=장학&amp;tags=국가장학,등록금&amp;page=0&amp;size=20
</code></pre>
<ul>
<li><strong>Query Parameters</strong></li>
</ul>

파라미터 | 타입 | 필수 | 설명
-- | -- | -- | --
category | String | 선택 | 일반/학사/장학/취창업
tags | String | 선택 | 커스텀 태그명, 콤마로 구분
page | int | 선택 | 기본값 0
size | int | 선택 | 기본값 20


<h4>RequestBody</h4>
<ul>
<li>없음</li>
</ul>
<h4>Response Body</h4>
<blockquote>
<p>공지 조회 성공</p>
</blockquote>
<pre><code class="language-json">{
  &quot;content&quot;: [
    {
      &quot;noticeId&quot;: 6,
      &quot;category&quot;: &quot;취창업&quot;,
      &quot;title&quot;: &quot;[대학일자리플러스센터] 경기도일자리재단 2026년 「경기청년 해외진출(일본)」 사업 모집 안내&quot;,
      &quot;department&quot;: &quot;대학일자리플러스센터&quot;,
      &quot;publishedAt&quot;: &quot;2026-05-21&quot;,
      &quot;aiSummary&quot;: &quot;[\\&quot;2026년 경기청년 해외진출(일본) 사업 3기 참여자 모집\\&quot;,\\&quot;모집 대상: 경기도 거주 만 19~39세 또는 경기도 소재 4년제 대학 졸업(예정)자로 JLPT 2급 이상 또는 JPT 525점 이상 성적 보유자\\&quot;,\\&quot;주요 내용: 1:1 이력서 첨삭 및 컨설팅, 일본 취업 특강, 해외취업박람회 참여 지원, 모의 면접 및 면접회 참가 기회 제공\\&quot;]&quot;,
      &quot;url&quot;: &quot;&lt;https://www.catholic.ac.kr/ko/campuslife/notice.do?mode=view&amp;articleNo=271893&amp;article.offset=0&amp;articleLimit=10&gt;&quot;,
      &quot;dDay&quot;: 40,
      &quot;isBookmarked&quot;: false
    },
    {
      &quot;noticeId&quot;: 1,
      &quot;category&quot;: &quot;장학&quot;,
      &quot;title&quot;: &quot;[학생지원팀][한국장학재단]2026년 2학기 1차 국가근로장학금 학생 신청기간 안내&quot;,
      &quot;department&quot;: &quot;학생지원팀&quot;,
      &quot;publishedAt&quot;: &quot;2026-05-21&quot;,
      &quot;aiSummary&quot;: &quot;[\\&quot;2026학년도 2학기 국가근로장학금 1차 신청 안내\\&quot;,\\&quot;대한민국 국적으로 국내 대학 재학생 대상, 직전학기 성적 70점/100점 이상, 학자금 지원 구간 9구간 이하 신청 가능\\&quot;,\\&quot;신청 기간: 학생신청 2026.05.22(금) 9시 ~ 26.06.22(월) 18시, 서류제출 및 가구원 동의 2026.05.22(금) 9시 ~ 26.06.29(월) 18시\\&quot;]&quot;,
      &quot;url&quot;: &quot;&lt;https://www.catholic.ac.kr/ko/campuslife/notice.do?mode=view&amp;articleNo=271860&amp;article.offset=0&amp;articleLimit=10&gt;&quot;,
      &quot;dDay&quot;: 32,
      &quot;isBookmarked&quot;: false
    }
  ],
  &quot;page&quot;: 0,
  &quot;size&quot;: 2,
  &quot;hasNext&quot;: true
}
</code></pre>
<h4>Response Body</h4>
<blockquote>
<p>조회되는 공지가 없을 경우</p>
</blockquote>
<pre><code class="language-java">{
  &quot;content&quot;: [],
  &quot;page&quot;: 0,
  &quot;size&quot;: 2,
  &quot;hasNext&quot;: false
}
</code></pre>
<!-- notionvc: d4e4e890-9af8-426c-9103-9eb3ef4bbb92 --><!--EndFragment-->
</body>
</html>