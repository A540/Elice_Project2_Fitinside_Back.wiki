# 회원 API 명세

## 사용자 (User)

---

| MVP             | Method | URI                  | Description               | Request Body                                                                 | Request Params | Response                                                                                                                              |
|------------------|--------|----------------------|---------------------------|-------------------------------------------------------------------------------|----------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| 사용자 정보 조회    | GET    | /api/user/me         | 토큰 기반 사용자 정보 조회       | -                                                                             | -              | `{ "username": "string", "email": "string", "phone": "string", "createdAt": "datetime" }`                                               |
| 회원가입           | POST   | /api/auth            | 회원가입                    | `{ "userName": "string", "email": "string", "password": "string", "phone": "string" }` | -              | `200 OK: { "id": long, "userName": "string", "email": "string", "phone": "string", "createdAt": "datetime" }`<br>`401 UNAUTHORIZED: { "error": "UNAUTHORIZED" }` |
| 로그인            | POST   | /api/auth/login      | 로그인                     | `{ "email": "string", "password": "string" }`                                 | -              | `200 OK: { "token": "JWT_ACCESS_TOKEN" }`<br>`401 UNAUTHORIZED: { "error": "UNAUTHORIZED" }`                                           |
| 사용자 이름 수정    | PUT    | /api/user/username   | 사용자 이름 수정              | `{ "userName": "string" }`                                                   | -              | `200 OK: { "id": long, "userName": "string", "email": "string", "phone": "string", "createdAt": "datetime" }`<br>`401 ERROR: { "error": "Not_found_Member" }` |
| 비밀번호 수정       | PUT    | /api/user/password   | 비밀번호 수정                 | `{ "password": "string" }`                                                   | -              | 동일 위와 같음                                                                                                                      |
| 전화번호 수정       | PUT    | /api/user/phone      | 전화번호 수정                 | `{ "phone": "string" }`                                                      | -              | 동일 위와 같음                                                                                                                      |
| 회원 탈퇴         | DELETE | /api/users           | 토큰 기반 회원 탈퇴            | -                                                                             | -              | `200 OK: { "id": long, "userName": "string", "email": "string", "phone": "string", "createdAt": "datetime" }`<br>`401 ERROR: { "error": "Not_found_Member" }` |

---

## 관리자 (Admin) - 토큰 필요

---

| MVP                | Method | URI                     | Description                     | Request Body | Request Params | Response                                                                                                     |
|---------------------|--------|-------------------------|----------------------------------|--------------|----------------|--------------------------------------------------------------------------------------------------------------|
| 회원 목록 조회         | GET    | /api/admin/member       | 전체 회원 정보 조회 (관리자 권한)     | -            | -              | `{ "memberList": [{ "id": long, "userName": "string", "email": "string", "phone": "string", "createdAt": "datetime" }], "totalPage": int }` |
| 탈퇴 회원 목록 조회     | GET    | /api/admin/member       | 탈퇴 회원 정보 조회 (관리자 권한)     | -            | -              | 동일 위와 같음                                                                                             |
| 특정 회원 탈퇴        | DELETE | /api/admin/member       | 관리자 권한으로 특정 회원 탈퇴        | -            | `memberId`     | `{ "message": "회원 정지 완료 : memberId" }`                                                                |

---
# 배너 API 명세서

---

## 배너

| **MVP**       | **Method** | **URI**                         | **Description**         | **Request Body**                                                                                      | **Request Params** | **Response**                                                                                          |
|---------------|------------|----------------------------------|--------------------------|--------------------------------------------------------------------------------------------------------|--------------------|-------------------------------------------------------------------------------------------------------|
| 배너 목록 조회   | GET        | /api/banners                    | 전체 배너 조회              | -                                                                                                      | -                  | `200 OK`<br>`[{ "id": long, "title": "string", "imageUrl": "string", "displayOrder": int, "targetUrl": "string" }]` |
| 배너 상세 조회   | GET        | /api/banners/{id}              | 특정 배너 상세 정보 조회       | -                                                                                                      | `id`               | `200 OK`<br>`{ "id": long, "title": "string", "imageUrl": "string", "displayOrder": int, "targetUrl": "string" }` |
| 배너 생성      | POST       | /api/admin/banners             | 새로운 배너 생성             | `multipart/form-data`<br>`{ "title": "string", "displayOrder": int, "image": File, "targetUrl": "string" }` | -                  | `201 Created`<br>`{ "message": "Banner created" }`                                                     |
| 배너 수정      | PUT        | /api/admin/banners/{id}        | 배너 정보 수정              | `multipart/form-data`<br>`{ "title": "string", "displayOrder": int, "image": File, "targetUrl": "string" }` | `id`               | `200 OK`<br>`{ "message": "Banner updated" }`                                                          |
| 배너 삭제      | DELETE     | /api/admin/banners/{id}        | 배너 삭제                 | -                                                                                                      | `id`               | `204 No Content`<br>`{ "message": "Banner deleted" }`                                                  |

---

## 카테고리 API 명세서

---

| **MVP**        | **Method** | **URI**                            | **Description**        | **Request Body**                                                                                                         | **Request Params** | **Response**                                                                                                               |
|----------------|------------|-------------------------------------|-------------------------|-------------------------------------------------------------------------------------------------------------------------|--------------------|----------------------------------------------------------------------------------------------------------------------------|
| 카테고리 목록 조회 | GET        | /api/categories                   | 전체 카테고리 조회           | -                                                                                                                       | -                  | `200 OK`<br>`[{ "id": long, "name": "string", "displayOrder": long, "mainDisplayOrder": long, "isDeleted": boolean, "parentId": long, "imageUrl": "string" }]` |
| 카테고리 생성    | POST       | /api/admin/categories             | 새로운 카테고리 생성          | `{ "name": "string", "displayOrder": long, "mainDisplayOrder": long, "isDeleted": boolean, "parentId": long, "imageUrl": "string" }` | -                  | `201 Created`<br>`{ "message": "Category created" }`                                                                      |
| 카테고리 수정    | PUT        | /api/admin/categories/{id}        | 카테고리 정보 수정           | `{ "name": "string", "displayOrder": long, "mainDisplayOrder": long, "isDeleted": boolean, "parentId": long, "imageUrl": "string" }` | `id`               | `200 OK`<br>`{ "message": "Category updated" }`                                                                            |
| 카테고리 삭제    | DELETE     | /api/admin/categories/{id}        | 카테고리 삭제              | -                                                                                                                       | `id`               | `204 No Content`<br>`{ "message": "Category deleted" }`                                                                    |

---

