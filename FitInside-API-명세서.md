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

## 상품

---

| MVP | Method | URI | Description | Request Body | Request Params | Response |
| --- | ------ | --- | ----------- | ------------ | --------------- | -------- |
| 상품 목록 조회 | GET | /api/products | 전체 상품 목록 조회 | - | page, size, sortField, sortDir, keyword | `200 OK: [{...}]` |
| 카테고리별 상품 목록 조회 | GET | /api/products/category/{categoryId} | 카테고리 상품 목록 조회 | - | categoryId, page, size, sortField, sortDir, keyword | `200 OK: [{...}]` |
| 상품 상세 조회 | GET | /api/products/{id} | 상품 상세 정보 조회 | - | id | `200 OK: {...}` |

## 상품 관리자

| MVP | Method | URI | Description | Request Body | Request Params | Response |
| --- | ------ | --- | ----------- | ------------ | --------------- | -------- |
| 상품 등록 | POST | /api/admin/products | 상품 등록 (이미지 포함) | categoryName, productName, price, info, stock, manufacturer, productImgUrls[], productDescImgUrls[] | - | `201 Created: {...}` |
| 상품 수정 | PUT | /api/admin/products/{id} | 상품 정보 수정 | 상품 정보 필드들 | id | `200 OK: {...}` |
| 상품 삭제 | DELETE | /api/admin/products/{id} | 상품 삭제 (Soft delete) | - | id | `200 OK: {...}` |
| 상품 이미지 삭제 | DELETE | /api/admin/products/{id}/images | 상품 이미지 삭제 | - | id, imageUrlsToDelete | `200 OK: { "message": "삭제 성공" }` |
| 설명 이미지 삭제 | DELETE | /api/admin/products/{id}/description-images | 설명 이미지 삭제 | - | id, descImageUrlsToDelete | `200 OK: { "message": "삭제 성공" }` |

## 이미지 업로드/삭제

| MVP | Method | URI | Description | Request Body | Request Params | Response |
| --- | ------ | --- | ----------- | ------------ | --------------- | -------- |
| 이미지 업로드 | POST | /api/images/upload | S3 업로드 | MultipartFile | - | `200 OK: { "imageUrl": "string" }` |
| 이미지 삭제 | DELETE | /api/images/delete | S3 삭제 | - | imageAddress | `200 OK: { "message": "삭제 완료" }` |

## 장바구니

---

| MVP | Method | URI | Description | Headers | Request Body | Response |
| --- | ------ | --- | ----------- | ------- | ------------ | -------- |
| 조회 | GET | /api/carts | 장바구니 목록 조회 | Authorization | - | `200 OK: { "message": "...", "carts": [...] }` |
| 추가 | POST | /api/carts | 장바구니 추가 | Authorization | productId, quantity | `201 Created: "추가 완료"` |
| 수정 | PUT | /api/carts | 장바구니 수정 | Authorization | productId, quantity | `200 OK: "수정 완료"` |
| 단일 삭제 | DELETE | /api/carts/{productId} | 단일 상품 삭제 | Authorization | - | `200 OK: "삭제 완료"` |
| 전체 삭제 | DELETE | /api/carts | 장바구니 초기화 | Authorization | - | `200 OK: "초기화 완료"` |

## 주문

---

| MVP | Method | URI | Description | Request Body | Request Params | Response |
| --- | ------ | --- | ----------- | ------------ | --------------- | -------- |
| 전체 주문 조회 | GET | /api/orders | 전체 주문 조회 | - | page, productName | `200 OK: {...}` |
| 주문 상세 조회 | GET | /api/orders/{order_id} | 주문 상세 조회 | - | order_id | `200 OK: {...}` |
| 주문 생성 | POST | /api/order | 주문 생성 | 배송 정보, 주문 항목 | - | `201 Created: {...}` |
| 주문 수정 | PATCH | /api/orders/{order_id} | 배송 정보 수정 | 배송지 정보 | order_id | `200 OK: {...}` |
| 주문 삭제 | DELETE | /api/orders/{order_id} | 주문 취소 | - | order_id | `200 OK: "주문 취소 완료"` |

## 쿠폰

---

| MVP | Method | URI | Description | Headers | Request Body | Response |
| --- | ------ | --- | ----------- | ------- | ------------ | -------- |
| 쿠폰 전체 조회 | GET | /api/coupons | 보유 쿠폰 전체 조회 | Authorization | - | `200 OK: {...}` |
| 적용 가능 쿠폰 조회 | GET | /api/coupons/{productId} | 특정 상품 적용 가능 쿠폰 | Authorization | - | `200 OK: {...}` |
| 쿠폰 코드 검색 | GET | /api/coupons/code/{couponCode} | 쿠폰 검색 | Authorization | - | `200 OK: {...}` |
| 웰컴 쿠폰 목록 조회 | GET | /api/coupons/welcome | 웰컴 쿠폰 조회 | Authorization | - | `200 OK: {...}` |
| 보유 웰컴 쿠폰 조회 | GET | /api/coupons/my-welcome | 보유 웰컴 쿠폰 조회 | Authorization | - | `200 OK: {...}` |
| 쿠폰 다운로드 | POST | /api/coupons | 쿠폰 다운로드 | Authorization | code | `201 Created: "다운로드 완료"` |
| 쿠폰 사용 | POST | /api/coupons/{couponMemberId} | 쿠폰 사용 | Authorization | - | `200 OK: "사용 완료"` |
| 쿠폰 사용 주문 조회 | GET | /api/coupons/{couponId}/order | 쿠폰 사용 주문 조회 | Authorization | - | `200 OK: 주문 번호` |

## 배송지

---

| MVP | Method | URI | Description | Request Body | Request Params | Response |
| --- | ------ | --- | ----------- | ------------ | --------------- | -------- |
| 전체 배송지 조회 | GET | /api/addresses | 전체 배송지 목록 | - | - | `200 OK: [{...}]` |
| 배송지 상세 조회 | GET | /api/addresses/{address_id} | 상세 배송지 조회 | - | address_id | `200 OK: {...}` |
| 기본 배송지 조회 | GET | /api/addresses/default | 기본 배송지 조회 | - | - | `200 OK: {...}` |
| 배송지 생성 | POST | /api/addresses | 새 배송지 생성 | 배송지 정보 | - | `201 Created: {...}` |
| 배송지 수정 | PATCH | /api/addresses/{address_id} | 배송지 수정 | 배송지 정보 | address_id | `200 OK: {...}` |
| 배송지 삭제 | DELETE | /api/addresses/{address_id} | 배송지 삭제 | - | address_id | `200 OK: "삭제 완료"` |
| 기본 배송지 설정/해제 | PATCH | /api/addresses/{address_id}/default | 기본 배송지 설정 | isDefault | - | `200 OK: "기본 배송지 설정 완료"` |
