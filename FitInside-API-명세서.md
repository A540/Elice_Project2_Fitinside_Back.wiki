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

## 회원 관리자 (Admin)

---

| MVP                | Method | URI                     | Description                     | Request Body | Request Params | Response                                                                                                     |
|---------------------|--------|-------------------------|----------------------------------|--------------|----------------|--------------------------------------------------------------------------------------------------------------|
| 회원 목록 조회         | GET    | /api/admin/member       | 전체 회원 정보 조회 (관리자 권한)     | -            | -              | `{ "memberList": [{ "id": long, "userName": "string", "email": "string", "phone": "string", "createdAt": "datetime" }], "totalPage": int }` |
| 탈퇴 회원 목록 조회     | GET    | /api/admin/member       | 탈퇴 회원 정보 조회 (관리자 권한)     | -            | -              | 동일 위와 같음                                                                                             |
| 특정 회원 탈퇴        | DELETE | /api/admin/member       | 관리자 권한으로 특정 회원 탈퇴        | -            | `memberId`     | `{ "message": "회원 정지 완료 : memberId" }`                                                                |

---

---

## 배너 (Banner)

| **MVP**       | **Method** | **URI**                         | **Description**         | **Request Body**                                                                                      | **Request Params** | **Response**                                                                                          |
|---------------|------------|----------------------------------|--------------------------|--------------------------------------------------------------------------------------------------------|--------------------|-------------------------------------------------------------------------------------------------------|
| 배너 목록 조회   | GET        | /api/banners                    | 전체 배너 조회              | -                                                                                                      | -                  | `200 OK`<br>`[{ "id": long, "title": "string", "imageUrl": "string", "displayOrder": int, "targetUrl": "string" }]` |
| 배너 상세 조회   | GET        | /api/banners/{id}              | 특정 배너 상세 정보 조회       | -                                                                                                      | `id`               | `200 OK`<br>`{ "id": long, "title": "string", "imageUrl": "string", "displayOrder": int, "targetUrl": "string" }` |
| 배너 생성      | POST       | /api/admin/banners             | 새로운 배너 생성             | `multipart/form-data`<br>`{ "title": "string", "displayOrder": int, "image": File, "targetUrl": "string" }` | -                  | `201 Created`<br>`{ "message": "Banner created" }`                                                     |
| 배너 수정      | PUT        | /api/admin/banners/{id}        | 배너 정보 수정              | `multipart/form-data`<br>`{ "title": "string", "displayOrder": int, "image": File, "targetUrl": "string" }` | `id`               | `200 OK`<br>`{ "message": "Banner updated" }`                                                          |
| 배너 삭제      | DELETE     | /api/admin/banners/{id}        | 배너 삭제                 | -                                                                                                      | `id`               | `204 No Content`<br>`{ "message": "Banner deleted" }`                                                  |

---

## 카테고리 (Category)

---

| **MVP**        | **Method** | **URI**                            | **Description**        | **Request Body**                                                                                                         | **Request Params** | **Response**                                                                                                               |
|----------------|------------|-------------------------------------|-------------------------|-------------------------------------------------------------------------------------------------------------------------|--------------------|----------------------------------------------------------------------------------------------------------------------------|
| 카테고리 목록 조회 | GET        | /api/categories                   | 전체 카테고리 조회           | -                                                                                                                       | -                  | `200 OK`<br>`[{ "id": long, "name": "string", "displayOrder": long, "mainDisplayOrder": long, "isDeleted": boolean, "parentId": long, "imageUrl": "string" }]` |
| 카테고리 생성    | POST       | /api/admin/categories             | 새로운 카테고리 생성          | `{ "name": "string", "displayOrder": long, "mainDisplayOrder": long, "isDeleted": boolean, "parentId": long, "imageUrl": "string" }` | -                  | `201 Created`<br>`{ "message": "Category created" }`                                                                      |
| 카테고리 수정    | PUT        | /api/admin/categories/{id}        | 카테고리 정보 수정           | `{ "name": "string", "displayOrder": long, "mainDisplayOrder": long, "isDeleted": boolean, "parentId": long, "imageUrl": "string" }` | `id`               | `200 OK`<br>`{ "message": "Category updated" }`                                                                            |
| 카테고리 삭제    | DELETE     | /api/admin/categories/{id}        | 카테고리 삭제              | -                                                                                                                       | `id`               | `204 No Content`<br>`{ "message": "Category deleted" }`                                                                    |

---

## 🎁 상품

---

### Product API 명세서 (기타에 price 가격 제한)

| MVP | Method | URI | Description | Request Body | Request Params | Response |
| --- | --- | --- | --- | --- | --- | --- |
| 상품 목록 조회 | GET | /api/products | 전체 상품 목록 조회 (페이지네이션, 정렬, 검색 적용) | - | page (int), size (int), sortField (string), sortDir (string), keyword (string) | **200 OK** : 상품 목록 조회 성공<br>`{ "id": Long, "categoryId": Long, "categoryName": "string", "productName": "string", "price": int, "createdAt": "datetime", "soldOut": boolean }`<br>**400 Bad Request** : 잘못된 요청 |
| 카테고리별 상품 목록 조회 | GET | /api/products/category/{categoryId} | 특정 카테고리 상품 목록 조회 (페이지네이션, 정렬, 검색 적용) | - | categoryId (Long), page (int), size (int), sortField (string), sortDir (string), keyword (string) | **200 OK** : 카테고리별 상품 목록 조회 성공<br>`{ "id": Long, "categoryId": Long, "categoryName": "string", "productName": "string", "price": int, "createdAt": "datetime", "soldOut": boolean }`<br>**400 Bad Request** : 잘못된 요청 |
| 상품 상세 조회 | GET | /api/products/{id} | 특정 상품 상세 조회 | - | id (Long) | **200 OK** : 상품 상세 조회 성공<br>`{ "id": Long, "categoryId": Long, "categoryName": "string", "productName": "string", "price": int, "info": "string", "manufacturer": "string", "productImgUrls": ["url1", "url2"], "createdAt": "datetime", "updatedAt": "datetime", "soldOut": boolean }`<br>**400 Bad Request** : 잘못된 요청<br>**404 Not Found** : 상품을 찾을 수 없음 |
| 카테고리 이름별 상품 목록 조회 | GET | /api/products/byCategory | 카테고리 이름을 기반으로 상품 목록 조회 | - | page (int), size (int), sortField (string), sortDir (string), keyword (string) | **200 OK** : 카테고리 이름별 상품 목록 조회 성공<br>`{ "id": Long, "categoryId": Long, "categoryName": "string", "productName": "string", "price": int, "createdAt": "datetime", "soldOut": boolean }`<br>**400 Bad Request** : 잘못된 요청 |

---

### ProductAdmin API 명세서

| MVP | Method | URI | Description | Request Body | Request Params | Response |
| --- | --- | --- | --- | --- | --- | --- |
| 상품 등록 | POST | /api/admin/products | 새로운 상품을 등록하며 이미지를 함께 업로드합니다. | - categoryName (String)<br>- productName (String)<br>- price (Integer)<br>- info (String)<br>- stock (Integer)<br>- manufacturer (String)<br>- productImgUrls (Array)<br>- productDescImgUrls (Array) | - | **201 Created** : 상품 등록 성공<br>`{ "id": Long, "categoryId": Long, "categoryName": "String", "productName": "String", "price": Integer, "info": "String", "stock": Integer, "productImgUrls": ["url1", "url2"], "productDescImgUrls": ["url1", "url2"], "createdAt": "datetime", "soldOut": boolean }`<br>**400 Bad Request** : 잘못된 요청<br>**401 Unauthorized** : 인증되지 않은 사용자<br>**404 Not Found** : 카테고리가 존재하지 않음 |
| 상품 수정 | PUT | /api/admin/products/{id} | 기존 상품의 정보를 수정합니다. 이미지를 함께 수정할 수 있습니다. | - categoryName (String)<br>- productName (String)<br>- price (Integer)<br>- info (String)<br>- stock (Integer)<br>- manufacturer (String)<br>- productImgUrls (Array)<br>- productDescImgUrls (Array) | id (Long) | **200 OK** : 상품 수정 성공<br>`{ "id": Long, "categoryId": Long, "categoryName": "String", "productName": "String", "price": Integer, "info": "String", "stock": Integer, "productImgUrls": ["url1", "url2"], "productDescImgUrls": ["url1", "url2"], "createdAt": "datetime", "soldOut": boolean }`<br>**400 Bad Request** : 잘못된 요청<br>**401 Unauthorized** : 인증되지 않은 사용자<br>**404 Not Found** : 상품을 찾을 수 없음 |
| 상품 삭제 | DELETE | /api/admin/products/{id} | 상품을 삭제합니다. (soft delete) | - | id (Long) | **200 OK** : 상품 삭제 성공<br>`{ "id": Long, "categoryId": Long, "categoryName": "String", "productName": "String", "price": Integer, "info": "String", "stock": Integer, "productImgUrls": ["url1", "url2"], "productDescImgUrls": ["url1", "url2"], "createdAt": "datetime", "deleted": true, "soldOut": boolean }`<br>**400 Bad Request** : 잘못된 요청<br>**401 Unauthorized** : 인증되지 않은 사용자<br>**404 Not Found** : 상품을 찾을 수 없음 |
| 상품 이미지 삭제 | DELETE | /api/admin/products/{id}/images | 특정 상품의 이미지를 삭제합니다. | - | id (Long), imageUrlsToDelete (Array) | **200 OK** : 이미지 삭제 성공<br>`{ "message": "이미지가 성공적으로 삭제되었습니다." }`<br>**400 Bad Request** : 잘못된 요청<br>**401 Unauthorized** : 인증되지 않은 사용자<br>**404 Not Found** : 상품을 찾을 수 없음 |
| 상품 설명 이미지 삭제 | DELETE | /api/admin/products/{id}/description-images | 특정 상품의 설명 이미지를 삭제합니다. | - | id (Long), descImageUrlsToDelete (Array) | **200 OK** : 설명 이미지 삭제 성공<br>`{ "message": "설명 이미지가 성공적으로 삭제되었습니다." }`<br>**400 Bad Request** : 잘못된 요청<br>**401 Unauthorized** : 인증되지 않은 사용자<br>**404 Not Found** : 상품을 찾을 수 없음 |

### 🖼️ Image API 명세서

---

| MVP | Method | URI                  | Description                        | Request Body             | Request Params            | Response |
|-----|--------|----------------------|------------------------------------|---------------------------|----------------------------|----------|
| 이미지 업로드 | POST   | /api/images/upload     | S3 버킷에 이미지를 업로드합니다.         | `MultipartFile` (image 파일) | -                          | **200 OK** : 이미지 업로드 성공<br>`{ "imageUrl": "string" }`<br>**400 Bad Request** |
| 이미지 삭제   | DELETE | /api/images/delete     | S3 버킷에서 이미지를 삭제합니다.         | -                         | imageAddress (String)     | **200 OK** : 이미지 삭제 성공<br>`{ "message": "이미지가 성공적으로 삭제되었습니다." }`<br>**400 Bad Request** |

---

### 🛒 장바구니 (Cart) API 명세서

---

**공통 응답**
- **403 Forbidden** : `"권한이 없는 사용자입니다."`
- **500 Internal Server Error** : `"서버 에러"`

| 확인 | MVP   | Method | URI                     | Description                        | Headers                           | Request Body | Response |
|------|--------|--------|--------------------------|-------------------------------------|------------------------------------|--------------|----------|
| ✅   | 조회   | GET    | /api/carts               | 로그인 한 회원의 장바구니 목록 조회         | `Authorization: Bearer JWT_TOKEN` | -            | **200 OK** :<br>```json\n{\n  "message": "장바구니 조회 완료했습니다!",\n  "carts": [\n    {\n      "productId": Long,\n      "quantity": int\n    }\n  ]\n}``` |
| ✅   | 추가   | POST   | /api/carts               | 로그인 한 회원의 장바구니 추가             | `Authorization: Bearer JWT_TOKEN` | ```json\n{\n  "productId": Long,\n  "quantity": int\n}``` | **201 Created** : `"장바구니가 추가되었습니다! cartId: " + cartId`<br>**400 Bad Request** : `"상품 수량은 1개 이상 20개 이하여야 합니다."`<br>**404 Not Found** : `"해당 상품을 찾을 수 없습니다."`, `"해당하는 정보의 사용자를 찾을 수 없습니다."` |
| ✅   | 수정   | PUT    | /api/carts               | 로그인 한 회원의 장바구니 정보 수정         | `Authorization: Bearer JWT_TOKEN` | ```json\n{\n  "productId": Long,\n  "quantity": int\n}``` | **200 OK** : `"장바구니가 수정되었습니다! cartId: " + cartId`<br>**400 Bad Request** : `"상품 수량은 1개 이상 20개 이하여야 합니다."`<br>**404 Not Found** : `"해당 상품을 찾을 수 없습니다."`, `"해당하는 정보의 사용자를 찾을 수 없습니다."`, `"해당 장바구니를 찾을 수 없습니다."` |
| ✅   | 단일 삭제 | DELETE | /api/carts/{productId}   | 로그인 한 회원의 장바구니 단일 삭제         | `Authorization: Bearer JWT_TOKEN` | -            | **200 OK** : `"장바구니가 삭제되었습니다! cartId: " + cartId`<br>**404 Not Found** : `"해당 장바구니를 찾을 수 없습니다."` |
| ✅   | 전체 삭제 | DELETE | /api/carts               | 로그인 한 회원의 장바구니 초기화           | `Authorization: Bearer JWT_TOKEN` | -            | **200 OK** : `"장바구니가 초기화되었습니다!"` |

## 주문(`Order`)

---

**사용자**

| MVP | Method | URI | Description | Request Body | Request Params | Response |
| --- | --- | --- | --- | --- | --- | --- |
| 전체 주문 조회 | GET | /api/orders | 전체 주문 조회 |  | `page: int, productName: string` | - **200 OK** : `{ "orders":[{ "orderId": int, "orderStatus": "string", "totalPrice": int, "discountedTotalPrice": int, "deliveryAddress": "string", "productNames":["string"], "productImgUrl": "string", "createdAt": "localDateTime" }], "totalPages": int }`<br>- **403 Forbidden** : "권한이 없습니다."<br>- **500 Internal Server Error** : "서버 에러" |
| 주문 상세 조회 | GET | /api/orders/{order_id} | 특정 주문 조회 |  | `order_id` | - **200 OK** : "주문 조회 완료"<br>`{ "order_id": Long, "order_status": "string", "total_price": int, "discounted_total_price": int, "delivery_fee": int, "postal_code": "string", "delivery_address": "string", "detailed_address": "string", "delivery_receiver": "string", "delivery_phone": "string", "order_products":[{ "order_product_name": "string", "order_product_price": int, "count": int }], "created_at": "datetime" }`<br>- **404 Not Found** : "주문 ID가 존재하지 않습니다." |
| 주문 생성 | POST | /api/order | 사용자 주문 생성 | `{ "postalCode": "string", "deliveryAddress": "string", "detailedAddress": "string", "deliveryReceiver": "string", "deliveryPhone": "string", "deliveryMemo": "string", "deliveryFee": int, "orderItems":[{ "productId": int, "productName": "string", "quantity": int, "itemPrice": int, "originalTotalPrice": int, "discountedTotalPrice": int, "couponName": "string", "couponMemberId": int }] }` |  | - **201 Created** : `{ "orderId": int, "orderStatus": "string", "totalPrice": int, "discountedTotalPrice": int, "deliveryFee": int, "postalCode": "string", "deliveryAddress": "string", "detailedAddress": "string", "deliveryReceiver": "string", "deliveryPhone": "string", "deliveryMemo": "string", "createdAt": "localDateTime", "orderProducts":[{ "productId": int, "orderProductName": "string", "orderProductPrice": int, "count": int, "discountedPrice": int, "couponName": "string", "productImgUrl": "string" }] }`<br>- **400 Bad Request** : "품절된 상품"<br>- **403 Forbidden** : "권한이 없습니다."<br>- **404 Not Found** : "비어있는 장바구니"<br>- **500 Internal Server Error** : "서버 에러" |
| 주문 수정 | PATCH | /api/orders/{order_id} | 사용자 주문 수정 (배송 전이면 배송지 수정 가능) | `{ "delivery_address": "string", "delivery_receiver": "string", "delivery_phone": "string" }` | `order_id` | - **200 OK** : "주문 배송지 수정 완료"<br>`{ "order_id": Long, "order_status": "string", "total_price": int, "delivery_fee": int, "delivery_address": "string", "delivery_receiver": "string", "delivery_phone": "string", "order_product_ids": [int], "created_at": "datetime" }`<br>- **404 Not Found** : "주문 ID가 존재하지 않습니다." |
| 주문 삭제 | DELETE | /api/orders/{order_id} | 주문 취소 (배송 전이면 주문 삭제 가능, 주문 상태 변경) |  | `order_id` | - **200 OK** : "주문 취소 완료" + order_id<br>- **403 Forbidden** : "권한이 없습니다."<br>- **404 Not Found** : "주문 ID가 존재하지 않습니다." |

## 관리자 주문 API 명세서

---

| MVP | Method | URI | Description | Request Body | Request Params | Response |
| --- | --- | --- | --- | --- | --- | --- |
| 전체 주문 조회 | GET | /api/admin/orders | 모든 회원의 전체 주문 조회 | - | `page: int, orderStatus: string, startDate: localDateTime, endDate: localDateTime` | - **200 OK** : `{ "orders": [{ "orderId": int, "orderStatus": "string", "totalPrice": int, "discountedTotalPrice": int, "email": "string", "createdAt": "localDateTime", "coupons": [{ "couponId": int, "name": "string", "discountPrice": int }] }], "totalPages": int }`<br>- **403 Forbidden** : "권한이 없습니다."<br>- **500 Internal Server Error** : "서버 에러" |
| 주문 수정 | PATCH | /api/admin/orders/{order_id}/status | 주문 상태 수정 | `{ "status": "string" }` | `order_id` | - **200 OK** : "주문 상태 변경 완료"<br>`{ "order_id": Long, "order_status": "string", "total_price": int, "delivery_address": "string", "created_at": "datetime" }`<br>- **403 Forbidden** : "권한이 없습니다."<br>- **404 Not Found** : "주문 ID가 존재하지 않습니다." |
| 주문 삭제 | DELETE | /api/admin/orders/{order_id} | 특정 주문 삭제 (재고 이슈 등으로 인한) | - | `order_id` | - **200 OK** : "주문 삭제 완료" + order_id<br>- **403 Forbidden** : "권한이 없습니다."<br>- **404 Not Found** : "주문 ID가 존재하지 않습니다."<br>`{ "order_id": Long, "is_deleted": "string" }` |

### 쿠폰(`Coupon`)

---

### 관리자

**공통 응답**
- 403 Forbidden : “권한이 없는 사용자입니다.”
- 404 Not Found : “해당하는 정보의 사용자를 찾을 수 없습니다.”
- 500 Internal Server Error : “서버 에러”

| 확인 | MVP | Method | URI | Description | Headers | Request Body | Request Param | Response |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ✅✅ | 쿠폰 목록 조회 | GET | /api/admin/coupons | 존재하는 쿠폰 전체 조회 (유효한 쿠폰만 / 전체 쿠폰 조회) | Authorization: Bearer JWT_TOKEN | - | `page: int, includeInActiveCoupons: boolean` | - **200 OK** : `{ "message": "쿠폰 목록 조회 완료했습니다!", "coupons": [{ "id": Long, "name": "String", "code": "String", "type": "CouponType", "value": int, "percentage": int, "minValue": int, "active": boolean, "expiredAt": "LocalDate", "categoryName": "String", "used": boolean }], "totalPages": int }` |
| ✅ | 특정 쿠폰 보유 회원 목록 조회 | GET | /api/admin/coupons/{couponId} | couponId에 해당하는 쿠폰을 보유한 회원 목록 조회 | Authorization: Bearer JWT_TOKEN | - | `page: int` | - **200 OK** : `{ "message": "쿠폰 보유 회원 목록 조회 완료했습니다!", "members": [{ "email": "String", "userName": "String" }], "totalPages": int }` |
| ✅✅ | 쿠폰 생성 | POST | /api/admin/coupons | 새로운 쿠폰 생성 | Authorization: Bearer JWT_TOKEN | `{ "name": "String", "type": "CouponType", "value": int, "percentage": int, "minValue": int, "expiredAt": "LocalDate", "categoryId": Long }` | - | - **201 Created** : "쿠폰이 생성되었습니다! couponId: {id}"<br>- **400 Bad Request** : "쿠폰 생성 정보가 유효하지 않습니다."<br>- **404 Not Found** : "해당 카테고리를 찾을 수 없습니다." |
| ✅✅ | 쿠폰 비활성화 | DELETE | /api/admin/coupons/{couponId} | 쿠폰 비활성화 | Authorization: Bearer JWT_TOKEN | - | - | - **200 OK** : "쿠폰이 비활성화 되었습니다! couponId: {id}"<br>- **404 Not Found** : "해당 쿠폰을 찾을 수 없습니다." |
| ✅ | 쿠폰 이메일 전송 | POST | /api/admin/coupons/email | 쿠폰 미보유 회원에게 쿠폰 이메일 전송 | Authorization: Bearer JWT_TOKEN | `{ "couponId": Long, "address": "String", "template": "String" }` | - | - **200 OK** : "쿠폰 이메일 전송을 완료했습니다! email: {email}"<br>- **400 Bad Request** : "쿠폰 정보가 유효하지 않습니다."<br>- **400 Bad Request** : "이메일 정보가 유효하지 않습니다."<br>- **404 Not Found** : "해당 쿠폰을 찾을 수 없습니다." |
| ✅ | 쿠폰 미보유 회원 조회 | GET | /api/admin/coupons/{couponId}/members | couponId 에 해당하는 쿠폰을 미보유한 회원 목록 조회 | Authorization: Bearer JWT_TOKEN | - | - | - **200 OK** : `{ "message": "쿠폰 미보유 회원 목록을 조회했습니다!", "members": [{ "email": "String", "userName": "String" }], "totalPages": int }`<br>- **404 Not Found** : "해당 쿠폰을 찾을 수 없습니다." |

### 회원 (쿠폰)

---

**공통 응답**
- 403 Forbidden : "권한이 없는 사용자입니다."
- 500 Internal Server Error : "서버 에러"

| 확인 | MVP | Method | URI | Description | Headers | Request Body | RequestParam | Response |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ✅ | 보유 쿠폰 전체 조회 | GET | /api/coupons | 로그인 한 회원의 보유 쿠폰 전체 조회 (유효한 쿠폰만 / 전체 쿠폰 조회) | Authorization: Bearer JWT_TOKEN | - | `page: int, includeInActiveCoupons: boolean` | - **200 OK** : `{ "message": "쿠폰 목록 조회 완료했습니다!", "coupons": [{ "id": Long, "name": "String", "code": "String", "type": "CouponType", "value": int, "percentage": int, "minValue": int, "active": true, "expiredAt": "LocalDate", "categoryName": "String", "used": false }], "totalPages": int }` |
| ✅ | 적용 가능 쿠폰 전체 조회 | GET | /api/coupons/{productId} | productId에 해당하는 상품에 적용 가능한 쿠폰 목록 조회 | Authorization: Bearer JWT_TOKEN | - | - | - **200 OK** : `{ "message": "쿠폰 목록 조회 완료했습니다!", "coupons": [{ "name": "String", "couponMemberId": Long, "type": "CouponType", "value": int, "percentage": int, "minValue": int, "expiredAt": "LocalDate" }] }`<br>- **404 Not Found** : "해당 상품을 찾을 수 없습니다." |
| ✅ | 쿠폰 검색 | GET | /api/coupons/code/{couponCode} | 쿠폰 다운로드를 위해 쿠폰 코드로 단일 검색 | Authorization: Bearer JWT_TOKEN | - | - | - **200 OK** : `{ "id": Long, "name": "String", "code": "String", "type": "CouponType", "value": int, "percentage": int, "minValue": int, "active": true, "expiredAt": "LocalDate", "categoryName": "String", "used": false }`<br>- **400 Bad Request** : "쿠폰 정보가 유효하지 않습니다." |
| ✅ | 웰컴 쿠폰 목록 조회 | GET | /api/coupons/welcome | 이름에 "웰컴" 포함된 쿠폰 목록 조회 | Authorization: Bearer JWT_TOKEN | - | - | - **200 OK** : `{ "message": "쿠폰 목록 조회 완료했습니다!", "coupons": [{ "id": Long, "name": "String", "code": "String", "type": "CouponType", "value": int, "percentage": int, "minValue": int, "active": true, "expiredAt": "LocalDate", "categoryName": "String", "used": false }], "totalPages": int }` |
| ✅ | 보유한 웰컴 쿠폰 목록 조회 | GET | /api/coupons/my-welcome | 보유한 웰컴 쿠폰 목록 조회 | Authorization: Bearer JWT_TOKEN | - | - | - **200 OK** : `{ "message": "쿠폰 목록 조회 완료했습니다!", "couponIds": [Long] }` |
| ✅ | 쿠폰 다운로드 | POST | /api/coupons | 쿠폰 코드를 입력하여 쿠폰 다운로드 | Authorization: Bearer JWT_TOKEN | `code: String` | - | - **201 Created** : "쿠폰이 다운로드되었습니다! couponMemberId: {id}"<br>- **400 Bad Request** : "쿠폰 정보가 유효하지 않습니다."<br>- **404 Not Found** : "해당하는 정보의 사용자를 찾을 수 없습니다."<br>- **409 Conflict** : "쿠폰 등록 이력이 존재합니다." |
| ✅ | 쿠폰 사용 | POST | /api/coupons/{couponMemberId} | 상품에 쿠폰 사용 | Authorization: Bearer JWT_TOKEN | - | - | - **200 OK** : "쿠폰이 사용되었습니다! couponMemberId: {id}"<br>- **400 Bad Request** : "쿠폰 정보가 유효하지 않습니다." |
| ✅ | 쿠폰 적용 주문 조회 | GET | /api/coupons/{couponId}/order | couponId에 해당하는 쿠폰을 사용한 주문 내역 조회 | Authorization: Bearer JWT_TOKEN | - | - | - **200 OK** : "String" (주문 번호 문자열 반환)<br>- **404 Not Found** : "해당 쿠폰을 찾을 수 없습니다."<br>- **404 Not Found** : "주문을 찾을 수 없습니다." |

### 배송지(`Address`)

---

| MVP | Method | URI | Description | Request Body | Request Params | Response |
| --- | --- | --- | --- | --- | --- | --- |
| 전체 배송지 조회 | GET | /api/addresses | 각 회원의 전체 배송지 조회 | - | - | - **200 OK** : `[ { "addressId": int, "deliveryReceiver": "string", "deliveryPhone": int, "postalCode": "string", "deliveryAddress": "string", "detailedAddress": "string", "deliveryMemo": "string", "defaultAddress": "string" } ]`<br>- **403 Forbidden** : "권한이 없습니다."<br>- **500 Internal Server Error** : "서버 에러" |
| 배송지 조회 | GET | /api/addresses/{address_id} | 상세 배송지 조회 | - | `address_id` | - **200 OK** : `{ "addressId": int, "deliveryReceiver": "string", "deliveryPhone": int, "postalCode": "string", "deliveryAddress": "string", "detailedAddress": "string", "deliveryMemo": "string", "defaultAddress": "string" }`<br>- **403 Forbidden** : "권한이 없습니다."<br>- **500 Internal Server Error** : "서버 에러" |
| 기본 배송지 조회 | GET | /api/addresses/default | 기본 배송지 조회 | - | - | - **200 OK** : `{ "addressId": int, "deliveryReceiver": "string", "deliveryPhone": int, "postalCode": "string", "deliveryAddress": "string", "detailedAddress": "string", "deliveryMemo": "string", "defaultAddress": "string" }`<br>- **403 Forbidden** : "권한이 없습니다."<br>- **500 Internal Server Error** : "서버 에러" |
| 배송지 생성 | POST | /api/addresses | 새 배송지 정보를 입력하면 무조건 추가 생성 | `{ "deliveryReceiver": "string", "deliveryPhone": "string", "postalCode": "string", "deliveryAddress": "string", "detailedAddress": "string", "deliveryMemo": "string", "defaultAddress": "string" }` | - | - **201 Created** : `{ "addressId": int, "deliveryReceiver": "string", "deliveryPhone": "string", "postalCode": "string", "deliveryAddress": "string", "detailedAddress": "string", "deliveryMemo": "string", "defaultAddress": "string" }`<br>- **403 Forbidden** : "권한이 없습니다."<br>- **500 Internal Server Error** : "서버 에러" |
| 배송지 수정 | PATCH | /api/addresses/{address_id} | 배송지 수정 | `{ "deliveryReceiver": "string", "deliveryPhone": "string", "postalCode": "string", "deliveryAddress": "string", "detailedAddress": "string", "deliveryMemo": "string", "defaultAddress": "string" }` | `address_id` | - **200 OK** : `{ "addressId": int, "deliveryReceiver": "string", "deliveryPhone": "string", "postalCode": "string", "deliveryAddress": "string", "detailedAddress": "string", "deliveryMemo": "string", "defaultAddress": "string" }`<br>- **403 Forbidden** : "권한이 없습니다."<br>- **404 Not Found** : "존재하지 않는 배송지"<br>- **500 Internal Server Error** : "서버 에러" |
| 배송지 삭제 | DELETE | /api/addresses/{address_id} | 배송지 삭제 | - | `address_id` | - **200 OK** : `{ "message": "배송지 삭제 완료" }`<br>- **403 Forbidden** : "권한이 없습니다."<br>- **404 Not Found** : "존재하지 않는 배송지"<br>- **500 Internal Server Error** : "서버 에러" |
| 기본 배송지 설정/해제 | PATCH | /api/addresses/{address_id}/default | 기본 배송지로 설정/해제 | - | `{ "address_id": int, "isDefault": "string" }` | - **200 OK** : `{ "message": "기본 배송지 설정 완료" }`<br>- **403 Forbidden** : "권한이 없습니다."<br>- **500 Internal Server Error** : "서버 에러" |

