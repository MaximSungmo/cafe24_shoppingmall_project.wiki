# 카페24 쇼핑몰 과제 
프로젝트 수행일 : **2019-07-01 ~ 2019-08-21** <br/>
담당자 : 김성모 <br/>
## 목차
[개발일정관리표](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/%EA%B0%9C%EB%B0%9C%20%EC%9D%BC%EC%A0%95%20%EA%B4%80%EB%A6%AC%ED%91%9C.md)<br/>
[Usecase Diagram](https://github.com/MaximSungmo/cafe24_shoppingmall_project/wiki#usecase-diagram)<br/>
[Usecase 식별자 목록](https://github.com/MaximSungmo/cafe24_shoppingmall_project/wiki#usecase-%EC%8B%9D%EB%B3%84%EC%9E%90-%EB%AA%A9%EB%A1%9D)<br/>
[Usecase 시나리오](https://github.com/MaximSungmo/cafe24_shoppingmall_project/wiki#usecase-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4)<br/>
[Usecase Sequence Diagram](https://github.com/MaximSungmo/cafe24_shoppingmall_project/wiki#usecase-sequence-diagram)<br/>
[ERD](https://github.com/MaximSungmo/cafe24_shoppingmall_project/wiki#ERD)<br/>
[API LIST]

### Usecase Diagram
![Usecase Diagram](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/Usecase/2%EC%B0%A8/cafe24_shoppingmall_usecase_diagram_20190705.PNG)
<br/>
### Usecase 식별자 목록

| 식별자 |    행위자    |     설명      |
| :----: | :----------: | :-----------: |
| UC-A01 | 관리자, 회원 |  사용자 인증  |
| UC-A02 |    관리자    | 카테고리 등록 |
| UC-A03 |    관리자    | 카테고리 수정 |
| UC-A04 |    관리자    | 카테고리 삭제 |
| UC-A05 |    관리자    |   상품 등록   |
| UC-A06 |    관리자    |   상품 수정   |
| UC-A07 |    관리자    |   상품 삭제   |
| UC-A08 |    관리자    |   회원 조회   |
| UC-A09 |    관리자    |   회원 삭제   |

| 식별자 | 행위자 |        설명        |
| :----: | :----: | :----------------: |
| UC-C01 |  고객  |   상품 목록 조회   |
| UC-C02 |  고객  |     상품 검색      |
| UC-C03 |  고객  |     상품 주문      |
| UC-C04 |  고객  | 장바구니 상품 등록 |
| UC-C05 |  고객  | 장바구니 상품 삭제 |
| UC-C06 |  회원  |   관심 상품 등록   |
| UC-C07 |  회원  |     상품 주문      |
| UC-C08 |  회원  |      리뷰작성      |

### Usecase 시나리오
#### 관리자 시나리오
![관리자시나리오](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/Usecase/2%EC%B0%A8/admin_%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4_20190705_1.PNG)<br/>
![관리자시나리오](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/Usecase/2%EC%B0%A8/admin_%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4_20190705_2.PNG)<br/>
![관리자시나리오](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/Usecase/2%EC%B0%A8/admin_%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4_20190705_3.PNG)<br/>
![관리자시나리오](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/Usecase/2%EC%B0%A8/admin_%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4_20190705_4.PNG)<br/>
![관리자시나리오](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/Usecase/2%EC%B0%A8/admin_%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4_20190705_5.PNG)<br/>


#### 고객 시나리오
![고객시나리오](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/Usecase/2%EC%B0%A8/c_%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4_20190705_1.PNG)<br/>
![고객시나리오](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/Usecase/2%EC%B0%A8/c_%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4_20190705_2.PNG)<br/>
![고객시나리오](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/Usecase/2%EC%B0%A8/c_%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4_20190705_3.PNG)<br/>
![고객시나리오](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/Usecase/2%EC%B0%A8/c_%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4_20190705_4.PNG)<br/>

### Usecase Sequence Diagram 
1) 회원가입<br/>
![1) 회원가입](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/Usecase/Sequence/join_form.png)
2) 사용자인증  
![2) 사용자인증](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/Usecase/Sequence/auth_user.png)
3) 관리자-카테고리 관리
![3) 관리자-카테고리 관리](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/Usecase/Sequence/Admin_Category_management.png)

### ERD
![3차 ERD 사진(1)](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/ERD/3차/ERD_20190705(1).PNG)
![3차 ERD 사진(2)](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/ERD/3차/ERD_20190705(2).PNG)

### 개발일정관리표
|        API목록         |         URL          | 예상일정 | 예상소요시간 | 개발일정 | 개발시간 | 작업결과서 |
| :--------------------: | :------------------: | :------: | ------------ | :------: | -------- | ---------- |
|       로그인API        |        login         |  07:15   |  3h(3시간)   |  07.16   | 4h       | 링크       |
|  중복 이메일 확인 API  | /customer/checkemail |  07.12   |      1h      |  07.12   | 1h       |            |
|      회원가입 API      |      /customer       |  07.12   |      1h      |  07.12   | 1h       |            |
|  회원정보업데이트 API  |    /customer/{no}    |  07.13   |      1h      |  07.13   | 1h       |            |
|    회원정보삭제 API    |    /customer/{no}    | 07.13 | 1h | 07.13 | 1h |            |
|    로그인 요청 API     |   /customer/login    | 07.13 | 0.5h | 07.13 | 0.5h |            |
|    카테고리조회 API    |      /category       | 07.16 | 0.5h | 07.16 | 0.5h |            |
|    카테고리추가 API    |      /category       |  07.16   | 0.5h         |  07.16   | 0.5h |            |
|  카테고리업데이트 API  |    /category/{no}    |  |              |          |          |            |
|    카테고리삭제 API    |    /category/{no}    |          |              |          |          |            |
|   약관동의서생성 API   |        /terms        |  07.16   | 0.5h         | 07.16 | 0.5h |            |
|   약관동의서조회 API   |        /terms        | 07.16 | 0.5h | 07.16 | 0.5h |            |
| 약관동의서업데이트 API |        /terms        | 07.16 | 0.5h | 07.16 | 0.5h |            |
|   약관동의서삭제 API   |     /terms/{no}      | 07.16 | 0.5h | 07.16 | 0.5h |            |
|상품조회 API|/product, /product/{no}|07.16|0.5h|07.16|0.5h||
|상품생성 API|/product|07.16|0.5h|07.16|0.5h||
|상품업데이트 API|/product|07.16|0.5h|07.16|0.5h||
|상품삭제 API|/product/{no}|07.16|0.5h|07.16|0.5h||
|상품상세정보생성 API|/product/{product_no}/detail|07.17|0.5h|  07.17   | 0.5h     ||
|상품상세정보조회 API|/product/{product_no}/detail|  07.17   |0.5h|07.17|0.5h||
|상품상세정보업데이트 API|/product/{product_no}/detail/{product_detail_no}|07.17|0.5h|07.17|0.5h||
|상품상세정보삭제 API|/{product_no}/detail/{product_detail_no}|07.17|0.5h|07.17|0.5h||
|장바구니생성 및 추가 API|/cart/{customer_no}/{product_detail_no}|07.18|0.5h||||
|장바구니조회 API|/cart/{customer_no}|07.18|0.5h||||
|장바구니업데이트 API|/cart/{customer_no}|07.18|0.5h||||
|장바구니 상품삭제 API|/cart/{customer_no}/{product_detail_no}|07.18|0.5h||||
|브랜드생성 API||07.18|0.5h||||
|브랜드조회 API||07.18|0.5h||||
|브랜드업데이트 API||07.18|0.5h||||
|브랜드삭제 API||07.18|0.5h||||
|주문 API||07.19|1h||||
|주문 조회 API||07.19|1h||||
||||||||
||||||||
||||||||
||||||||
||||||||
||||||||
||||||||
||||||||

### API LIST

### Customer-Controller API LIST

![Customer-Controller API LIST](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/API_Swagger/customer-controller.PNG)
<br/>

### Terms_of_use-Controller API LIST
![Terms_of_use-Controller API LIST](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/API_Swagger/terms_of_use-controller.PNG)
<br/>

### Category-Controller API LIST
![Category-Controller API LIST](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/API_Swagger/category-controller.PNG)
<br/>

### Product-Controller API LIST
![Product-Controller API LIST](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/API_Swagger/product-controller.PNG)
<br/>

### Cart-Controller API LIST
![Cart-Controller API LIST](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/API_Swagger/cart-controller.PNG)
<br/>


## 변경 관리(각 폴더별 README.md)
[Usecase Diagram](https://github.com/MaximSungmo/cafe24_shoppingmall_project/tree/master/Usecase#usecase-diagram) <br/>
[Usecase 식별자 목록](https://github.com/MaximSungmo/cafe24_shoppingmall_project/tree/master/Usecase#usecase-%EC%8B%9D%EB%B3%84%EC%9E%90-%EB%AA%A9%EB%A1%9D) <br/>
[Usecase 시나리오](https://github.com/MaximSungmo/cafe24_shoppingmall_project/tree/master/Usecase#usecase-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4) <br/>
[ERD 구성](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/ERD/README.md)<br/>

