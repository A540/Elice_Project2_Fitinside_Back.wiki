<html>
<body>
<!--StartFragment--><h3 data-start="165" data-end="176" class="">✅ 문제 상황</h3>
<ul data-start="177" data-end="345">
<li data-start="177" data-end="282" class="">
<p data-start="179" data-end="282" class=""><code data-start="179" data-end="245">SecurityContextHolder.getContext().getAuthentication().getName()</code> 호출 시 <code data-start="251" data-end="277">IllegalArgumentException</code> 발생</p>
</li>
<li data-start="283" data-end="345" class="">
<p data-start="285" data-end="345" class=""><strong data-start="285" data-end="320">OAuth2 로그인 유저가 마이페이지 접근 시 오류 발생</strong>, 일반 로그인(Security) 유저는 정상</p>
</li>
</ul>
<hr data-start="347" data-end="350" class="">
<h3 data-start="352" data-end="367" class="">🧪 문제 발생 조건</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
조건 | 결과
-- | --
일반 로그인(Security) | authentication.getName() → 사용자 ID("1" 등 숫자) → 정상 처리
OAuth2 로그인 | authentication.getName() → 사용자 이름("둘루" 등 문자열) → Long.parseLong() 실패 → 예외 발생

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="579" data-end="582" class="">
<h3 data-start="584" data-end="600" class="">🛠️ 문제 원인 분석</h3>
<ul data-start="601" data-end="836">
<li data-start="601" data-end="658" class="">
<p data-start="603" data-end="658" class="">로그인 방식에 따라 <code data-start="614" data-end="640">Authentication.getName()</code>의 값이 <strong data-start="645" data-end="655">다르게 반환</strong>됨</p>
</li>
<li data-start="659" data-end="765" class="">
<p data-start="661" data-end="689" class="">기존 코드에서 아래와 같이 ID를 파싱하고 있었음:</p>
<pre class="overflow-visible!" data-start="692" data-end="765"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">java</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="복사"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>복사</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>편집</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span><span class="hljs-type">Long</span></span><span> </span><span><span class="hljs-variable">memberId</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> Long.parseLong(authentication.getName());
</span></span></code></div></div></pre>
</li>
<li data-start="766" data-end="836" class="">
<p data-start="768" data-end="836" class="">OAuth2 유저의 경우 <code data-start="782" data-end="788">"둘루"</code>와 같이 <strong data-start="793" data-end="809">문자열 이름이 반환되며</strong> <code data-start="810" data-end="833">NumberFormatException</code> 발생</p>
</li>
</ul>
<hr data-start="838" data-end="841" class="">
<h3 data-start="843" data-end="855" class="">🎯 해결 방법</h3>
<ul data-start="856" data-end="906">
<li data-start="856" data-end="906" class="">
<p data-start="858" data-end="906" class=""><strong data-start="858" data-end="869">예외 발생 시</strong> <code data-start="870" data-end="880">userName</code>을 통해 <code data-start="885" data-end="893">Member</code>를 조회하도록 로직 수정</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="908" data-end="1258"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">java</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="복사"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>복사</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>편집</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span><span class="hljs-keyword">try</span></span><span> {
    </span><span><span class="hljs-comment">// 인증된 이름을 ID로 변환하여 반환</span></span><span>
    </span><span><span class="hljs-keyword">return</span></span><span> Long.parseLong(authentication.getName());
} </span><span><span class="hljs-keyword">catch</span></span><span> (NumberFormatException e) {
    </span><span><span class="hljs-comment">// 파싱 실패 시 userName 기준으로 멤버 조회</span></span><span>
    </span><span><span class="hljs-type">Member</span></span><span> </span><span><span class="hljs-variable">member</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> memberRepository.findByUserName(authentication.getName())
        .orElseThrow(() -&gt; </span><span><span class="hljs-keyword">new</span></span><span> </span><span><span class="hljs-title class_">CustomException</span></span><span>(ErrorCode.USER_NOT_FOUND));
    </span><span><span class="hljs-keyword">return</span></span><span> member.getId();
}
</span></span></code></div></div></pre>
<hr data-start="1260" data-end="1263" class="">
<h3 data-start="1265" data-end="1273" class="">✅ 결과</h3>
<ul data-start="1274" data-end="1384">
<li data-start="1274" data-end="1327" class="">
<p data-start="1276" data-end="1327" class="">Security 로그인 / OAuth2 로그인 <strong data-start="1302" data-end="1327">모두 정상적으로 사용자 정보 조회 가능</strong></p>
</li>
<li data-start="1328" data-end="1384" class="">
<p data-start="1330" data-end="1384" class="">로그인 방식에 따른 <code data-start="1341" data-end="1367">authentication.getName()</code> 반환값 차이로 인한 오류 해결</p></li></ul><!--EndFragment-->
</body>
</html>