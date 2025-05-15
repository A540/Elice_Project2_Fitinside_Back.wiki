<html>
<body>
<!--StartFragment--><h2 data-start="79" data-end="100" class="">🔐 액세스 토큰 반환 방식 결정</h2>
<h3 data-start="102" data-end="110" class="">❓ 질문</h3>
<ul data-start="111" data-end="190">
<li data-start="111" data-end="190" class="">
<p data-start="113" data-end="190" class="">세션이나 외부 인증 서버를 사용하지 않는 현 아키텍처에서 <strong data-start="145" data-end="190">AccessToken을 클라이언트에 전달하는 가장 적절한 방식은 무엇인가?</strong></p>
</li>
</ul>
<hr data-start="192" data-end="195" class="">
<h3 data-start="197" data-end="209" class="">🔍 참고 자료</h3>
<ul data-start="210" data-end="514">
<li data-start="210" data-end="396" class="">
<p data-start="212" data-end="396" class=""><a data-start="212" data-end="396" rel="noopener" target="_new" class="" href="https://stackoverflow.com/questions/35510392/where-should-the-access-token-be-placed-at-successful-login">Stack Overflow: Where should the access token be placed at successful login?</a></p>
</li>
<li data-start="397" data-end="514" class="">
<p data-start="399" data-end="514" class=""><a data-start="399" data-end="514" rel="noopener" target="_new" class="" href="https://datatracker.ietf.org/doc/html/rfc6749#section-5">RFC 6749 - OAuth 2.0 Authorization Framework (Section 5)</a></p>
</li>
</ul>
<hr data-start="516" data-end="519" class="">
<h3 data-start="521" data-end="533" class="">📌 분석 내용</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
항목 | 내용
-- | --
표준 | 국제 인터넷 표준화 기구(IETF)에서 관리하는 RFC 6749에 따르면 AccessToken은 응답의 Body에 담아 반환하는 것이 표준 방식
쿠키 사용 여부 | 쿠키에 AccessToken을 저장하면 XSS 방어에 유리하지만, 보안을 강화하는 별도의 RefreshToken을 HttpOnly 쿠키에 저장하고, AccessToken은 JS에서 접근 가능한 방식으로 유지
프론트엔드 요구사항 | JavaScript로 AccessToken을 조작하거나 로컬 상태에 저장하는 흐름 유지가 필요함. 따라서 JS 조작의 유연성을 고려하여 Body 반환 방식 채택

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="912" data-end="915" class="">
<h3 data-start="917" data-end="928" class="">✅ 최종 결정</h3>
<ul data-start="930" data-end="1041">
<li data-start="930" data-end="989" class="">
<p data-start="932" data-end="989" class=""><strong data-start="932" data-end="947">AccessToken</strong>: 응답의 <strong data-start="953" data-end="961">Body</strong>에 담아 반환 (<code data-start="970" data-end="988">application/json</code>)</p>
</li>
<li data-start="990" data-end="1041" class="">
<p data-start="992" data-end="1041" class=""><strong data-start="992" data-end="1008">RefreshToken</strong>: <strong data-start="1010" data-end="1025">HttpOnly 쿠키</strong>에 저장하여 XSS 공격 방지</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="1043" data-end="1202"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">json</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="복사"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>복사</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>편집</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-comment">// 예시 응답</span></span><span>
HTTP/</span><span><span class="hljs-number">1.1</span></span><span> </span><span><span class="hljs-number">200</span></span><span> OK
Set-Cookie</span><span><span class="hljs-punctuation">:</span></span><span> refreshToken=...; HttpOnly; Secure; Path=/api/auth/refresh;

</span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"accessToken"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"eyJhbGciOiJIUzI1NiIsInR..."</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1204" data-end="1207" class="">
<h3 data-start="1209" data-end="1221" class="">🔒 보안 고려</h3>
<ul data-start="1222" data-end="1385">
<li data-start="1222" data-end="1269" class="">
<p data-start="1224" data-end="1269" class=""><code data-start="1224" data-end="1238">RefreshToken</code>: HttpOnly + Secure 속성으로 쿠키에 저장</p>
</li>
<li data-start="1270" data-end="1330" class="">
<p data-start="1272" data-end="1330" class=""><code data-start="1272" data-end="1285">AccessToken</code>: 클라이언트가 명시적으로 보관하며 필요 시 Authorization 헤더로 전송</p>
</li>
<li data-start="1331" data-end="1385" class="">
<p data-start="1333" data-end="1385" class="">서버는 RefreshToken을 검증하고 AccessToken 재발급만 수행 (재로그인 방지)</p></li></ul><!--EndFragment-->
</body>
</html>🔐 액세스 토큰 반환 방식 결정
❓ 질문
세션이나 외부 인증 서버를 사용하지 않는 현 아키텍처에서 AccessToken을 클라이언트에 전달하는 가장 적절한 방식은 무엇인가?

🔍 참고 자료
[Stack Overflow: Where should the access token be placed at successful login?](https://stackoverflow.com/questions/35510392/where-should-the-access-token-be-placed-at-successful-login)

[RFC 6749 - OAuth 2.0 Authorization Framework (Section 5)](https://datatracker.ietf.org/doc/html/rfc6749#section-5)

📌 분석 내용
항목	내용
표준	국제 인터넷 표준화 기구(IETF)에서 관리하는 RFC 6749에 따르면 AccessToken은 응답의 Body에 담아 반환하는 것이 표준 방식
쿠키 사용 여부	쿠키에 AccessToken을 저장하면 XSS 방어에 유리하지만,
보안을 강화하는 별도의 RefreshToken을 HttpOnly 쿠키에 저장하고, AccessToken은 JS에서 접근 가능한 방식으로 유지
프론트엔드 요구사항	JavaScript로 AccessToken을 조작하거나 로컬 상태에 저장하는 흐름 유지가 필요함. 따라서 JS 조작의 유연성을 고려하여 Body 반환 방식 채택

✅ 최종 결정
AccessToken: 응답의 Body에 담아 반환 (application/json)

RefreshToken: HttpOnly 쿠키에 저장하여 XSS 공격 방지

json
복사
편집
// 예시 응답
HTTP/1.1 200 OK
Set-Cookie: refreshToken=...; HttpOnly; Secure; Path=/api/auth/refresh;

{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR..."
}
🔒 보안 고려
RefreshToken: HttpOnly + Secure 속성으로 쿠키에 저장

AccessToken: 클라이언트가 명시적으로 보관하며 필요 시 Authorization 헤더로 전송

서버는 RefreshToken을 검증하고 AccessToken 재발급만 수행 (재로그인 방지)