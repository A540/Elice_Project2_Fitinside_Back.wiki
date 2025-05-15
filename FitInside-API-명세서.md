# API 명세서

## 회원

---

| MVP | Method | URI | Description | Request Body | Request Params | Response |
| --- | ------ | --- | ----------- | ------------ | --------------- | -------- |
| 사용자 정보 조회 | GET | /api/user/me | 토큰 기반 사용자 정보 조회 | - | - | `{ "username": "string", "email": "string", "phone": "string", "creatAt": "localDateTime"}` |
| 회원가입 | POST | /api/auth | 회원가입 | `{ "userName": "string", "email": "string", "password": "string", "phone" : "string" }` | - | `200 : { "id": "long", "userName": "string", "email": "string", "phone" : "string", "createdAt": "datetime" }`<br>`401 : { "error": "UNAUTHORIZED" }` |
| 로그인 | POST | /api/auth/login | 로그인 | `{ "email": "string", "password": "string" }` | - | `200 : { "token": "JWT_ACCESS_TOKEN" }`<br>`401 : { "error": "UNAUTHORIZED" }` |
| 회원 정보 수정 (이름) | PUT | /api/user/username | 회원 정보 수정 | `{ "userName" : "string" }` | - | `200 : { "id": "long", "userName": "string", "email": "string", "phone" : "string", "createdAt": "datetime" }`<br>`401 : { "error": "Not_found_Member" }` |
| 회원 정보 수정 (비밀번호) | PUT | /api/user/password | 회원 정보 수정 | `{ "password" : "string" }` | - | `200 : { "id": "long", "userName": "string", "email": "string", "phone" : "string", "createdAt": "datetime" }`<br>`401 : { "error": "Not_found_Member" }` |
| 회원 정보 수정 (전화번호) | PUT | /api/user/phone | 회원 정보 수정 | `{ "phone" : "string" }` | - | `200 : { "id": "long", "userName": "string", "email": "string", "phone" : "string", "createdAt": "datetime" }`<br>`401 : { "error": "Not_found_Member" }` |
| 회원 탈퇴 | DELETE | /api/users | 토큰 기반 회원 탈퇴 | - | - | `200 : { "id": "long", "userName": "string", "email": "string", "phone" : "string", "createdAt": "datetime" }`<br>`401 : { "error": "Not_found_Member" }` |

## 관리자 회원 API

---

| MVP | Method | URI | Description | Request Body | Request Params | Response |
| --- | ------ | --- | ----------- | ------------ | --------------- | -------- |
| 회원 목록 조회 | GET | /api/admin/member | 관리자 권한으로 회원 목록 조회 | - | - | `{ "memberList": [{ "id": "long", "userName": "string", "email": "string", "phone": "string", "createdAt": "datetime" }], "totalPage": "int" }` |
| 탈퇴 회원 목록 조회 | GET | /api/admin/member | 탈퇴 상태 회원 목록 조회 | - | - | `{ "memberList": [{ "id": "long", "userName": "string", "email": "string", "phone": "string", "createdAt": "datetime" }], "totalPage": "int" }` |
| 회원 탈퇴 | DELETE | /api/admin/member | 특정 회원 탈퇴 | - | memberId | `{ "message": "회원 정지 완료 : memberId" }` |

## 배너

---

| MVP | Method | URI | Description | Request Body | Request Params | Response |
| --- | ------ | --- | ----------- | ------------ | --------------- | -------- |
| 배너 목록 조회 | GET | /api/banners | 전체 배너 조회 | - | - | `[{"id":"Long","title":"string","imageUrl":"string","displayOrder":"int","targetUrl":"string"}] 200 OK` |
| 배너 상세 조회 | GET | /api/banners/{id} | 특정 배너 상세 | - | id | `{ "id":"Long","title":"string","imageUrl":"string","displayOrder":"int","targetUrl":"string"} 200 OK` |
| 배너 생성 | POST | /api/admin/banners | 배너 생성 | `{"title":"string", "displayOrder":"int", "image":"multipart file", "targetUrl":"string"}` | - | `{ "message": "Banner created" } 201 Created` |
| 배너 수정 | PUT | /api/admin/banners/{id} | 배너 수정 | `{"title":"string", "displayOrder":"int", "image":"multipart file", "targetUrl":"string"}` | id | `{ "message": "Banner updated" } 200 OK` |
| 배너 삭제 | DELETE | /api/admin/banners/{id} | 배너 삭제 | - | id | `{ "message": "Banner deleted" } 204 No Content` |

## 카테고리

---

| MVP | Method | URI | Description | Request Body | Request Params | Response |
| --- | ------ | --- | ----------- | ------------ | --------------- | -------- |
| 카테고리 목록 조회 | GET | /api/categories | 전체 카테고리 조회 | - | - | `[{"id":"Long","name":"string","displayOrder":"Long","mainDisplayOrder":"Long","isDeleted":"Boolean","parentId":"Long","imageUrl":"string"}] 200 OK` |
| 카테고리 생성 | POST | /api/admin/categories | 카테고리 생성 | `{"name":"string","displayOrder":"Long","mainDisplayOrder":"Long","isDeleted":"Boolean","parentId":"Long","imageUrl":"string"}` | - | `{ "message": "Category created" } 201 Created` |
| 카테고리 수정 | PUT | /api/admin/categories/{id} | 카테고리 수정 | `{"name":"string","displayOrder":"Long","mainDisplayOrder":"Long","isDeleted":"Boolean","parentId":"Long","imageUrl":"string"}` | id | `{ "message": "Category updated" } 200 OK` |
| 카테고리 삭제 | DELETE | /api/admin/categories/{id} | 카테고리 삭제 | - | id | `{ "message": "Category deleted" } 204 No Content` |
