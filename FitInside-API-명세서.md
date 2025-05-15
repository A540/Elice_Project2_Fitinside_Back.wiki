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
