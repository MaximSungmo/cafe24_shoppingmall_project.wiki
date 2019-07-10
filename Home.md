# 카페24 쇼핑몰 과제 
프로젝트 수행일 : **2019-07-01 ~ 2019-08-21** <br/>
담당자 : 김성모 <br/>
## 목차
[Usecase Diagram](https://github.com/MaximSungmo/cafe24_shoppingmall_project/wiki#usecase-diagram-1)<br/>
[Usecase 식별자 목록](https://github.com/MaximSungmo/cafe24_shoppingmall_project/wiki#usecase-%EC%8B%9D%EB%B3%84%EC%9E%90-%EB%AA%A9%EB%A1%9D-1)<br/>
[Usecase 시나리오](https://github.com/MaximSungmo/cafe24_shoppingmall_project/wiki#usecase-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-1)<br/>
[Usecase Sequence Diagram](https://github.com/MaximSungmo/cafe24_shoppingmall_project/wiki#usecase-sequence-diagram-1)<br/>
[ERD](https://github.com/MaximSungmo/cafe24_shoppingmall_project/wiki#ERD)<br/>


### Usecase Diagramuu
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



## 변경 관리(각 폴더별 README.md)
[Usecase Diagram](https://github.com/MaximSungmo/cafe24_shoppingmall_project/tree/master/Usecase#usecase-diagram) <br/>
[Usecase 식별자 목록](https://github.com/MaximSungmo/cafe24_shoppingmall_project/tree/master/Usecase#usecase-%EC%8B%9D%EB%B3%84%EC%9E%90-%EB%AA%A9%EB%A1%9D) <br/>
[Usecase 시나리오](https://github.com/MaximSungmo/cafe24_shoppingmall_project/tree/master/Usecase#usecase-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4) <br/>
[ERD 구성](https://github.com/MaximSungmo/cafe24_shoppingmall_project/blob/master/ERD/README.md)<br/>

