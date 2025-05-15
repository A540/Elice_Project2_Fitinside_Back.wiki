<html>
<body>
<!--StartFragment--><h2>회원</h2>
<hr>

MVP | Method | URI | Description | Request Body | Request Params | Response
-- | -- | -- | -- | -- | -- | --
사용자 정보 조회 | GET | /api/user/me | 토큰 기반 사용자 정보 조회 | - | - | `{ "username": "string", "email": "string",
"phone": "string", |   |   |   |   |   |  
"creatAt": "localDateTime"}` |   |   |   |   |   |  
회원가입 | POST | /api/auth | 회원가입 | `{ "userName": "string", "email": "string", "password": "string", |   |  
"phone" : "string" }` | - | 200 : |   |   |   |  
{ "id": "long", "userName": "string", "email": "string", "phone" : "string", "createdAt": "datetime" } |   |   |   |   |   |  
`401 : |   |   |   |   |   |  
{ "error": "UNAUTHORIZED" }` |   |   |   |   |   |  
로그인 | POST | /api/auth/login | 로그인 | { "email": "string", "password": "string" } | - | `200 :
{ "token": "JWT_ACCESS_TOKEN" }` |   |   |   |   |   |  
`401 : |   |   |   |   |   |  
{ "error": "UNAUTHORIZED" }` |   |   |   |   |   |  
회원 정보 수정 | PUT | /api/user/username | 회원 정보 수정 | { "userName" : "string" } | - | `200 :
{ "id": "long", "userName": "string", "email": "string", "phone" : "string", "createdAt": "datetime" }` |   |   |   |   |   |  
401 : |   |   |   |   |   |  
{ “error”: “Not_found_Memeber” } |   |   |   |   |   |  
회원 정보 수정 | PUT | /api/user/password | 회원 정보 수정 | { "password" : "string" } | - | `200 :
{ "id": "long", "userName": "string", "email": "string", "phone" : "string", "createdAt": "datetime" }` |   |   |   |   |   |  
401 : |   |   |   |   |   |  
{ “error”: “Not_found_Memeber” } |   |   |   |   |   |  
회원 정보 수정 | PUT | /api/user/phone | 회원 정보 수정 | { "phone" : "string" } | - | `200 :
{ "id": "long", "userName": "string", "email": "string", "phone" : "string", "createdAt": "datetime" }` |   |   |   |   |   |  
401 : |   |   |   |   |   |  
{ “error”: “Not_found_Memeber” } |   |   |   |   |   |  
회원 탈퇴 | DELETE | /api/users | 토큰 기반 회원 탈퇴 | - | - | `200 :
{ "id": "long", "userName": "string", "email": "string", "phone" : "string", "createdAt": "datetime" }` |   |   |   |   |   |  
401 : |   |   |   |   |   |  
{ “error”: “Not_found_Memeber” } |   |   |   |   |   |  


<ul>
<li>
<p>403 Forbidden : “권한이 없습니다.”</p>
</li>
<li>
<p>500 Internal Server Error : “서버 에러” |
| 배송지 조회 | GET | /api/addresses/{address_id} | 상세 배송지 조회 |  | <code>address_id</code> | - 200 OK :
<code>{ &quot;addressId&quot;:&quot;int&quot;, &quot;deliveryReceiver&quot;:&quot;string&quot;, &quot;deliveryPhone&quot;:&quot;int&quot;, &quot;postalCode&quot;:&quot;string&quot;, &quot;deliveryAddress&quot;:&quot;string&quot;, &quot;detailedAddress&quot;:&quot;string&quot;, &quot;deliveryMemo&quot;:&quot;string&quot;, &quot;defaultAddress&quot;:&quot;string&quot; }</code></p>
</li>
<li>
<p>403 Forbidden : “권한이 없습니다.”</p>
</li>
<li>
<p>500 Internal Server Error : “서버 에러” |
| 기본 배송지 조회 | GET | /api/addresses/default | 기본 배송지 조회 |  |  | - 200 OK :
<code>{ &quot;addressId&quot;:&quot;int&quot;, &quot;deliveryReceiver&quot;:&quot;string&quot;, &quot;deliveryPhone&quot;:&quot;int&quot;, &quot;postalCode&quot;:&quot;string&quot;, &quot;deliveryAddress&quot;:&quot;string&quot;, &quot;detailedAddress&quot;:&quot;string&quot;, &quot;deliveryMemo&quot;:&quot;string&quot;, &quot;defaultAddress&quot;:&quot;string&quot; }</code></p>
</li>
<li>
<p>403 Forbidden : “권한이 없습니다.”</p>
</li>
<li>
<p>500 Internal Server Error : “서버 에러” |
| 배송지 생성 | POST | /api/addresses | 새 배송지 정보를 입력하면 무조건 추가 생성 | <code>{ &quot;deliveryReceiver&quot;:&quot;string&quot;, &quot;deliveryPhone&quot;:&quot;string&quot;, &quot;postalCode&quot;:&quot;string&quot;, &quot;deliveryAddress&quot;:&quot;string&quot;, &quot;detailedAddress&quot;:&quot;string&quot;, &quot;deliveryMemo&quot;:&quot;string&quot;, &quot;defaultAddress&quot;:&quot;string&quot; }</code> |  | - 201 Created :
<code>{ &quot;addressId&quot;:&quot;int&quot;, &quot;deliveryReceiver&quot;:&quot;string&quot;, &quot;deliveryPhone&quot;:&quot;string&quot;, &quot;postalCode&quot;:&quot;string&quot;, &quot;deliveryAddress&quot;:&quot;string&quot;, &quot;detailedAddress&quot;:&quot;string&quot;, &quot;deliveryMemo&quot;:&quot;string&quot;, &quot;defaultAddress&quot;:&quot;string&quot; }</code></p>
</li>
<li>
<p>403 Forbidden : “권한이 없습니다.”</p>
</li>
<li>
<p>500 Internal Server Error : “서버 에러” |
| 배송지 수정 | PATCH | /api/addresses/{address_id} | 배송지 수정 | <code>{ &quot;deliveryReceiver&quot;:&quot;string&quot;, &quot;deliveryPhone&quot;:&quot;string&quot;, &quot;postalCode&quot;:&quot;string&quot;, &quot;deliveryAddress&quot;:&quot;string&quot;, &quot;detailedAddress&quot;:&quot;string&quot;, &quot;deliveryMemo&quot;:&quot;string&quot;, &quot;defaultAddress&quot;:&quot;string&quot; }</code> | <code>address_id</code> | - 200 OK :
<code>{ &quot;addressId&quot;:&quot;int&quot;, &quot;deliveryReceiver&quot;:&quot;string&quot;, &quot;deliveryPhone&quot;:&quot;string&quot;, &quot;postalCode&quot;:&quot;string&quot;, &quot;deliveryAddress&quot;:&quot;string&quot;, &quot;detailedAddress&quot;:&quot;string&quot;, &quot;deliveryMemo&quot;:&quot;string&quot;, &quot;defaultAddress&quot;:&quot;string&quot; }</code></p>
</li>
<li>
<p>403 Forbidden : “권한이 없습니다.”</p>
</li>
<li>
<p>404 Not Found : “ 존재하지 않는 배송지”</p>
</li>
<li>
<p>500 Internal Server Error : “서버 에러” |
| 배송지 삭제 | DELETE | /api/addresses/{address_id} | 배송지 삭제 |  | <code>address_id</code> | - 200 OK :<br>
<code>{&quot;message&quot;:&quot;배송지 삭제 완료&quot;}</code></p>
</li>
<li>
<p>403 Forbidden : “권한이 없습니다.”</p>
</li>
<li>
<p>404 Not Found : “ 존재하지 않는 배송지”</p>
</li>
<li>
<p>500 Internal Server Error : “서버 에러” |
| 기본 배송지 설정/해제 | PATCH | /api/addresses/{address_id}/default | 기본 배송지로 설정/해제 |  | <code>{ &quot;address_id&quot;:&quot;int&quot;, &quot;isDefault&quot;:&quot;string&quot; }</code> | - 200 OK :
<code>{&quot;message&quot;:&quot;기본 배송지 설정 완료&quot;}</code></p>
</li>
<li>
<p>403 Forbidden : “권한이 없습니다.”</p>
</li>
<li>
<p>500 Internal Server Error : “서버 에러” |</p>
</li>
</ul>
<!-- notionvc: a2b7fbfc-9c08-4b4a-8bd2-6b36413abe3c --><!--EndFragment-->
</body>
</html>