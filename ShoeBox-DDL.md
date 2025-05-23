
### 방문자누적  
CREATE TABLE VisitorCount (<br>
&nbsp;&nbsp;&nbsp;&nbsp;visit_date DATE NOT NULL   방문일자  
);

***

### 관리자  
CREATE TABLE Admins (<br>
&nbsp;&nbsp;&nbsp;&nbsp;admins_id NUMBER NOT NULL,   관리자id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;password VARCHAR2(200) NOT NULL   패스워드  
);  

ALTER TABLE Admins<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONSTRAINT PK_Admins<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;admins_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  

***

### 회원  
CREATE TABLE Members (<br>
&nbsp;&nbsp;&nbsp;&nbsp;members_id NUMBER NOT NULL,   회원id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;account_name VARCHAR2(100) NOT NULL,   계정명  <br>
&nbsp;&nbsp;&nbsp;&nbsp;password VARCHAR2(200) NOT NULL,   패스워드  <br>
&nbsp;&nbsp;&nbsp;&nbsp;nickname VARCHAR2(20) NOT NULL,   닉네임  <br>
&nbsp;&nbsp;&nbsp;&nbsp;name VARCHAR2(50) NOT NULL,   이름  <br>
&nbsp;&nbsp;&nbsp;&nbsp;email VARCHAR2(40) NOT NULL,   이메일  <br>
&nbsp;&nbsp;&nbsp;&nbsp;contact VARCHAR2(30) NOT NULL,   연락처  <br>
&nbsp;&nbsp;&nbsp;&nbsp;foot_size NUMBER,   발사이즈  <br>
&nbsp;&nbsp;&nbsp;&nbsp;join_datetime DATE NOT NULL,   가입일시  <br>
&nbsp;&nbsp;&nbsp;&nbsp;modified_datetime DATE,   수정일시  <br>
&nbsp;&nbsp;&nbsp;&nbsp;point NUMBER NOT NULL,   보유포인트  <br>
&nbsp;&nbsp;&nbsp;&nbsp;is_deleted NUMBER NOT NULL   탈퇴유무  
);  

ALTER TABLE Members<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONSTRAINT PK_Members<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;members_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  

***

### 회원등급  
CREATE TABLE MemberGrade (<br>
&nbsp;&nbsp;&nbsp;&nbsp;membergrade_id NUMBER NOT NULL,   회원등급id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;grade_name VARCHAR2(20) NOT NULL,   회원등급명  <br>
&nbsp;&nbsp;&nbsp;&nbsp;discount_rate NUMBER NOT NULL,   할인율  <br>
&nbsp;&nbsp;&nbsp;&nbsp;members_id NUMBER NOT NULL   회원id  
);  

ALTER TABLE MemberGrade<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONSTRAINT PK_MemberGrade<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;membergrade_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  

ALTER TABLE MemberGrade<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONSTRAINT FK_Members_TO_MemberGrade<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;members_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES Members (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;members_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  
***
### 쿠폰  
CREATE TABLE Coupon (<br>
&nbsp;&nbsp;&nbsp;&nbsp;coupon_id NUMBER NOT NULL,   쿠폰id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;coupon_name VARCHAR2(150) NOT NULL,   쿠폰이름  <br>
&nbsp;&nbsp;&nbsp;&nbsp;discount_rate NUMBER NOT NULL,   할인율  <br>
&nbsp;&nbsp;&nbsp;&nbsp;min_price NUMBER NOT NULL,   최소금액  <br>
&nbsp;&nbsp;&nbsp;&nbsp;max_discount_price NUMBER   최대할인금액  
);  

ALTER TABLE Coupon<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONSTRAINT PK_Coupon<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;coupon_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  
***
### 발급쿠폰  
CREATE TABLE IssuedCoupon (<br>
&nbsp;&nbsp;&nbsp;&nbsp;issuedcoupon_id NUMBER NOT NULL,   발급쿠폰id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;issue_datetime DATE NOT NULL,   발급일시  <br>
&nbsp;&nbsp;&nbsp;&nbsp;expire_datetime DATE NOT NULL,   만료일시  <br>
&nbsp;&nbsp;&nbsp;&nbsp;members_id NUMBER NOT NULL,   회원id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;coupon_id NUMBER NOT NULL   쿠폰id  
);  

ALTER TABLE IssuedCoupon<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONSTRAINT PK_IssuedCoupon<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;issuedcoupon_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  

ALTER TABLE IssuedCoupon<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONSTRAINT FK_Members_TO_IssuedCoupon<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;members_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES Members (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;members_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  

ALTER TABLE IssuedCoupon<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONSTRAINT FK_Coupon_TO_IssuedCoupon<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;coupon_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES Coupon (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;coupon_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  
***
### 브랜드  
CREATE TABLE Brand (<br>
&nbsp;&nbsp;&nbsp;&nbsp;brand_id NUMBER NOT NULL,   브랜드id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;brand_name VARCHAR2(200) NOT NULL   브랜드명  
);  

ALTER TABLE Brand<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONSTRAINT PK_Brand<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;brand_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  
***
### 관심브랜드  
CREATE TABLE FavoriteBrand (<br>
&nbsp;&nbsp;&nbsp;&nbsp;favoritebrand_id NUMBER NOT NULL,   관심브랜드id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;brand_id NUMBER NOT NULL,   브랜드id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;members_id NUMBER NOT NULL   회원id  
);  

ALTER TABLE FavoriteBrand<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONSTRAINT PK_FavoriteBrand<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;favoritebrand_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  

ALTER TABLE FavoriteBrand<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONSTRAINT FK_Brand_TO_FavoriteBrand<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;brand_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES Brand (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;brand_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  

ALTER TABLE FavoriteBrand<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONSTRAINT FK_Members_TO_FavoriteBrand<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;members_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES Members (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;members_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  
***
### 이벤트게시글  
CREATE TABLE EventPost (<br>
&nbsp;&nbsp;&nbsp;&nbsp;eventpost_id NUMBER NOT NULL,   이벤트게시글id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;title VARCHAR2(100) NOT NULL,   제목  <br>
&nbsp;&nbsp;&nbsp;&nbsp;content CLOB NOT NULL,   내용  <br>
&nbsp;&nbsp;&nbsp;&nbsp;write_date DATE NOT NULL   작성일  
);  

ALTER TABLE EventPost<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONSTRAINT PK_EventPost<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventpost_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  
***
### 팝업공지  
CREATE TABLE PopupNotice (<br>
&nbsp;&nbsp;&nbsp;&nbsp;popupnotice_id NUMBER NOT NULL,   팝업공지id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;file_name VARCHAR2(200) NOT NULL   첨부파일명  
);  

ALTER TABLE PopupNotice<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONSTRAINT PK_PopupNotice<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;popupnotice_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  
***
### 메인배너  
CREATE TABLE MainBanner (<br>
&nbsp;&nbsp;&nbsp;&nbsp;mainbanner_id NUMBER NOT NULL,   메인배너id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;file_name VARCHAR2(200) NOT NULL,   첨부파일명  <br>
&nbsp;&nbsp;&nbsp;&nbsp;sort_order NUMBER NOT NULL   배치순서  
);  

ALTER TABLE MainBanner<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONSTRAINT PK_MainBanner<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;mainbanner_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  
***
### 공지사항  
CREATE TABLE Notice (<br>
&nbsp;&nbsp;&nbsp;&nbsp;notice_id NUMBER NOT NULL,   공지사항id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;title VARCHAR2(100) NOT NULL,   제목  <br>
&nbsp;&nbsp;&nbsp;&nbsp;content CLOB NOT NULL,   내용  <br>
&nbsp;&nbsp;&nbsp;&nbsp;write_date DATE NOT NULL   작성일  
);  

ALTER TABLE Notice<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONSTRAINT PK_Notice<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;notice_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  
***
### 고객센터문의  
CREATE TABLE CustomerService (<br>
&nbsp;&nbsp;&nbsp;&nbsp;customerservice_id NUMBER NOT NULL,   고객센터문의id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;title VARCHAR2(100) NOT NULL,   제목  <br>
&nbsp;&nbsp;&nbsp;&nbsp;content CLOB NOT NULL,   내용  <br>
&nbsp;&nbsp;&nbsp;&nbsp;write_date DATE NOT NULL,   작성일  <br>
&nbsp;&nbsp;&nbsp;&nbsp;answer_content CLOB,   답변내용  <br>
&nbsp;&nbsp;&nbsp;&nbsp;answer_date DATE,   답변작성일  <br>
&nbsp;&nbsp;&nbsp;&nbsp;category VARCHAR2(100) NOT NULL,   카테고리  <br>
&nbsp;&nbsp;&nbsp;&nbsp;members_id NUMBER NOT NULL,   회원id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;parents_customerservice_id NUMBER NOT NULL   부모고객센터문의id  
);  

ALTER TABLE CustomerService<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT PK_CustomerService PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;customerservice_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;);  

ALTER TABLE CustomerService<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_Members_TO_CustomerService FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;members_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;) REFERENCES Members (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;members_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;);  

ALTER TABLE CustomerService<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_CstmrSrvc_TO_CstmrSrvc FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;parents_customerservice_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;) REFERENCES CustomerService (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;customerservice_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;);  
***
### 상담채팅방  
CREATE TABLE ChatRoom (<br>
&nbsp;&nbsp;&nbsp;&nbsp;chatroom_id NUMBER NOT NULL,   상담채팅방id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;members_id NUMBER NOT NULL   회원id  
);  

ALTER TABLE ChatRoom<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT PK_ChatRoom PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;chatroom_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;);  

ALTER TABLE ChatRoom<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_Members_TO_ChatRoom FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;members_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;) REFERENCES Members (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;members_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;);  
***
### 채팅내용  
CREATE TABLE ChatMessage (<br>
&nbsp;&nbsp;&nbsp;&nbsp;chatmessage_id NUMBER NOT NULL,   채팅내용id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;content CLOB NOT NULL,   내용  <br>
&nbsp;&nbsp;&nbsp;&nbsp;writer_classify NUMBER NOT NULL,   작성자구분  <br>
&nbsp;&nbsp;&nbsp;&nbsp;send_datetime DATE NOT NULL,   발신일시  <br>
&nbsp;&nbsp;&nbsp;&nbsp;chatroom_id NUMBER NOT NULL   상담채팅방id  
);  

ALTER TABLE ChatMessage<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT PK_ChatMessage PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;chatmessage_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;);  

ALTER TABLE ChatMessage<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_ChatRoom_TO_ChatMessage FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;chatroom_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;) REFERENCES ChatRoom (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;chatroom_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;);  
***
### 카테고리  
CREATE TABLE Categories (<br>
&nbsp;&nbsp;&nbsp;&nbsp;categories_id NUMBER NOT NULL,   카테고리id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;categories_name VARCHAR2(100) NOT NULL,   카테고리명  <br>
&nbsp;&nbsp;&nbsp;&nbsp;pic_name VARCHAR2(200)   사진파일명  
);  

ALTER TABLE Categories<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT PK_Categories PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;categories_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;);  
***
### 상품그룹  
CREATE TABLE ProductGroup (<br>
&nbsp;&nbsp;&nbsp;&nbsp;productgroup_id NUMBER NOT NULL,   상품그룹id  <br>
&nbsp;&nbsp;&nbsp;&nbsp;product_group_name VARCHAR2(200) NOT NULL   상품그룹명  
);  

ALTER TABLE ProductGroup<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT PK_ProductGroup PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;productgroup_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;);  
***
### 상품  <br>
CREATE TABLE Product (<br>
&nbsp;&nbsp;&nbsp;&nbsp;product_id NUMBER NOT NULL,   상품id<br>
&nbsp;&nbsp;&nbsp;&nbsp;product_name VARCHAR2(200) NOT NULL,   상품명<br>
&nbsp;&nbsp;&nbsp;&nbsp;product_price NUMBER NOT NULL,   상품가격<br>
&nbsp;&nbsp;&nbsp;&nbsp;discount_rate NUMBER NOT NULL,   할인율<br>
&nbsp;&nbsp;&nbsp;&nbsp;target_customer_type VARCHAR2(50) NOT NULL,   대상고객구분<br>
&nbsp;&nbsp;&nbsp;&nbsp;product_register_date DATE NOT NULL,   상품등록일<br>
&nbsp;&nbsp;&nbsp;&nbsp;brand_id NUMBER NOT NULL,   브랜드id<br>
&nbsp;&nbsp;&nbsp;&nbsp;categories_id NUMBER NOT NULL,   카테고리id<br>
&nbsp;&nbsp;&nbsp;&nbsp;productgroup_id NUMBER NOT NULL   상품그룹id<br>
);  <br><br>

ALTER TABLE Product<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT PK_Product<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;product_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>;  <br>

ALTER TABLE Product<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_Brand_TO_Product<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;brand_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES Brand (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;brand_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  <br>

ALTER TABLE Product<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_Categories_TO_Product<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;categories_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES Categories (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;categories_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  <br>

ALTER TABLE Product<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_ProductGroup_TO_Product<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;productgroup_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES ProductGroup (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;productgroup_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  <br>
***
### 상품사진  <br>
CREATE TABLE ProductImage (<br>
&nbsp;&nbsp;&nbsp;&nbsp;productimage_id NUMBER NOT NULL,   상품사진id<br>
&nbsp;&nbsp;&nbsp;&nbsp;file_name VARCHAR2(200) NOT NULL,   파일명<br>
&nbsp;&nbsp;&nbsp;&nbsp;sort_order NUMBER NOT NULL,   배치순서<br>
&nbsp;&nbsp;&nbsp;&nbsp;product_id NUMBER NOT NULL   상품id<br>
);  <br><br>

ALTER TABLE ProductImage<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT PK_ProductImage<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;productimage_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>;  <br>

ALTER TABLE ProductImage<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_Product_TO_ProductImage<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;product_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES Product (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;product_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  <br>
***
### 상품게시글Q&A  <br>
CREATE TABLE ProductPostQna (<br>
&nbsp;&nbsp;&nbsp;&nbsp;productpostqna_id NUMBER NOT NULL,   상품게시글Q&Aid<br>
&nbsp;&nbsp;&nbsp;&nbsp;title VARCHAR2(100) NOT NULL,   제목<br>
&nbsp;&nbsp;&nbsp;&nbsp;content CLOB NOT NULL,   내용<br>
&nbsp;&nbsp;&nbsp;&nbsp;write_date DATE NOT NULL,   작성일<br>
&nbsp;&nbsp;&nbsp;&nbsp;answer_title VARCHAR2(100),   답변제목<br>
&nbsp;&nbsp;&nbsp;&nbsp;answer_content CLOB,   답변내용<br>
&nbsp;&nbsp;&nbsp;&nbsp;answer_date DATE,   답변작성일<br>
&nbsp;&nbsp;&nbsp;&nbsp;productpost_id NUMBER NOT NULL,   상품게시글id<br>
&nbsp;&nbsp;&nbsp;&nbsp;members_id NUMBER NOT NULL   회원id<br>
);  <br><br>

ALTER TABLE ProductPostQna<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT PK_ProductPostQna<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;productpostqna_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>;  <br>

ALTER TABLE ProductPostQna<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_PrdctPst_TO_PrdctPstQn<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;productpost_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES ProductPost (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;productpost_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  <br>

ALTER TABLE ProductPostQna<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_Members_TO_ProductPostQna<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;members_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES Members (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;members_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  <br>
***
### 상품재고  <br>
CREATE TABLE ProductStock (<br>
&nbsp;&nbsp;&nbsp;&nbsp;productstock_id NUMBER NOT NULL,   상품재고id<br>
&nbsp;&nbsp;&nbsp;&nbsp;shoe_size VARCHAR2(20) NOT NULL,   사이즈<br>
&nbsp;&nbsp;&nbsp;&nbsp;stock_quantity NUMBER NOT NULL,   재고량<br>
&nbsp;&nbsp;&nbsp;&nbsp;product_id NUMBER NOT NULL   상품id<br>
);  <br><br>

ALTER TABLE ProductStock<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT PK_ProductStock<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;productstock_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>;  <br>

ALTER TABLE ProductStock<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_Product_TO_ProductStock<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;product_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES Product (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;product_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  <br>
***
### 장바구니목록  <br>
CREATE TABLE CartItem (<br>
&nbsp;&nbsp;&nbsp;&nbsp;cartitem_id NUMBER NOT NULL,   장바구니목록id<br>
&nbsp;&nbsp;&nbsp;&nbsp;quantity NUMBER NOT NULL,   수량<br>
&nbsp;&nbsp;&nbsp;&nbsp;productstock_id NUMBER NOT NULL,   상품재고id<br>
&nbsp;&nbsp;&nbsp;&nbsp;members_id NUMBER NOT NULL   회원id<br>
);  <br><br>

ALTER TABLE CartItem<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT PK_CartItem<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cartitem_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>;  <br>

ALTER TABLE CartItem<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_Members_TO_CartItem<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;members_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES Members (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;members_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  <br>

ALTER TABLE CartItem<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_ProductStock_TO_CartItem<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;productstock_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES ProductStock (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;productstock_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  <br>
***
### 주문  <br>
CREATE TABLE Orders (<br>
&nbsp;&nbsp;&nbsp;&nbsp;orders_id NUMBER NOT NULL,   주문id<br>
&nbsp;&nbsp;&nbsp;&nbsp;orders_status NUMBER NOT NULL,   주문상태<br>
&nbsp;&nbsp;&nbsp;&nbsp;payment_amount NUMBER NOT NULL,   결제금액<br>
&nbsp;&nbsp;&nbsp;&nbsp;payment_point NUMBER NOT NULL,   결제포인트<br>
&nbsp;&nbsp;&nbsp;&nbsp;shipping_fee NUMBER NOT NULL,   배송비<br>
&nbsp;&nbsp;&nbsp;&nbsp;receiver_name VARCHAR2(50) NOT NULL,   수령인명<br>
&nbsp;&nbsp;&nbsp;&nbsp;receiver_email VARCHAR2(40) NOT NULL,   수령인이메일<br>
&nbsp;&nbsp;&nbsp;&nbsp;receiver_contact VARCHAR2(30) NOT NULL,   수령인연락처<br>
&nbsp;&nbsp;&nbsp;&nbsp;payment_method VARCHAR2(30) NOT NULL,   결제방식<br>
&nbsp;&nbsp;&nbsp;&nbsp;payment_info VARCHAR2(100) NOT NULL,   결제정보<br>
&nbsp;&nbsp;&nbsp;&nbsp;destination_zip_code NUMBER(5) NOT NULL,   배송지우편번호<br>
&nbsp;&nbsp;&nbsp;&nbsp;destination_road_address VARCHAR2(255) NOT NULL,   배송지도로명주소<br>
&nbsp;&nbsp;&nbsp;&nbsp;destination_jibun_address VARCHAR2(255) NOT NULL,   배송지지번주소<br>
&nbsp;&nbsp;&nbsp;&nbsp;destination_detail_address VARCHAR2(255) NOT NULL,   배송지상세주소<br>
&nbsp;&nbsp;&nbsp;&nbsp;destination_reference VARCHAR2(255),   배송지참고항목<br>
&nbsp;&nbsp;&nbsp;&nbsp;orders_date DATE NOT NULL,   주문일<br>
&nbsp;&nbsp;&nbsp;&nbsp;issuedcoupon_id NUMBER NULL,   발급쿠폰id<br>
&nbsp;&nbsp;&nbsp;&nbsp;members_id NUMBER NOT NULL   회원id<br>
);  <br><br>

ALTER TABLE Orders<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT PK_Orders<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;orders_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>;  <br>

ALTER TABLE Orders<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_IssuedCoupon_TO_Orders<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;issuedcoupon_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES IssuedCoupon (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;issuedcoupon_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  <br>

ALTER TABLE Orders<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_Members_TO_Orders<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;member
***
### 배송진행  <br>
CREATE TABLE DeliveryProgress (<br>
&nbsp;&nbsp;&nbsp;&nbsp;deliveryprogress_id NUMBER NOT NULL,   배송진행id<br>
&nbsp;&nbsp;&nbsp;&nbsp;current_delivery_step VARCHAR2(30) NOT NULL,   현재배송단계<br>
&nbsp;&nbsp;&nbsp;&nbsp;current_step_datetime DATE NOT NULL,   현재단계일시<br>
&nbsp;&nbsp;&nbsp;&nbsp;next_step_datetime DATE NOT NULL,   다음단계시작일시<br>
&nbsp;&nbsp;&nbsp;&nbsp;orders_id NUMBER NOT NULL   주문id<br>
);  <br><br>

ALTER TABLE DeliveryProgress<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT PK_DeliveryProgress<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;deliveryprogress_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>;  <br>

ALTER TABLE DeliveryProgress<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_Orders_TO_DeliveryProgress<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;orders_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES Orders (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;orders_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  <br>
***
### 배송시나리오  <br>
CREATE TABLE DeliveryScenario (<br>
&nbsp;&nbsp;&nbsp;&nbsp;deliveryscenario_id NUMBER NOT NULL,   배송시나리오id<br>
&nbsp;&nbsp;&nbsp;&nbsp;step VARCHAR2(30) NOT NULL,   단계<br>
&nbsp;&nbsp;&nbsp;&nbsp;location VARCHAR2(30) NOT NULL,   장소<br>
&nbsp;&nbsp;&nbsp;&nbsp;status VARCHAR2(30) NOT NULL,   상태<br>
&nbsp;&nbsp;&nbsp;&nbsp;wait_time NUMBER NOT NULL   대기시간<br>
);  <br><br>

ALTER TABLE DeliveryScenario<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT PK_DeliveryScenario<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;deliveryscenario_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>;  <br>
***
### 상품재고_주문  <br>
CREATE TABLE ProductStockOrder (<br>
&nbsp;&nbsp;&nbsp;&nbsp;productstockorder_id NUMBER NOT NULL,   상품재고_주문id<br>
&nbsp;&nbsp;&nbsp;&nbsp;quantity NUMBER NOT NULL,   수량<br>
&nbsp;&nbsp;&nbsp;&nbsp;order_price NUMBER NOT NULL,   주문가격<br>
&nbsp;&nbsp;&nbsp;&nbsp;orders_id NUMBER NOT NULL,   주문id<br>
&nbsp;&nbsp;&nbsp;&nbsp;productstock_id NUMBER NOT NULL   상품재고id<br>
);  <br><br>

ALTER TABLE ProductStockOrder<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT PK_ProductStockOrder<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;productstockorder_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>;  <br>

ALTER TABLE ProductStockOrder<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_PrdctStck_PrdctStckrdr<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;productstock_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES ProductStock (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;productstock_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  <br>

ALTER TABLE ProductStockOrder<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_Orders_TO_ProductStockOrder<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;orders_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES Orders (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;orders_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  <br>
***
### 주문후기  <br>
CREATE TABLE OrderReview (<br>
&nbsp;&nbsp;&nbsp;&nbsp;orderreview_id NUMBER NOT NULL,   주문후기id<br>
&nbsp;&nbsp;&nbsp;&nbsp;content CLOB NOT NULL,   내용<br>
&nbsp;&nbsp;&nbsp;&nbsp;rating NUMBER(2,1) NOT NULL,   별점<br>
&nbsp;&nbsp;&nbsp;&nbsp;like_count NUMBER NOT NULL,   추천수<br>
&nbsp;&nbsp;&nbsp;&nbsp;write_date DATE NOT NULL,   작성일<br>
&nbsp;&nbsp;&nbsp;&nbsp;is_blind NUMBER,   블라인드여부<br>
&nbsp;&nbsp;&nbsp;&nbsp;productstockorder_id NUMBER NOT NULL   상품재고_주문id<br>
);  <br><br>

ALTER TABLE OrderReview<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT PK_OrderReview<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;orderreview_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>;  <br>

ALTER TABLE OrderReview<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_PrdctStckrdr_TO_OrdrRvw<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;productstockorder_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES ProductStockOrder (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;productstockorder_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  <br>
***
### 주문후기사진  <br>
CREATE TABLE OrderReviewImage (<br>
&nbsp;&nbsp;&nbsp;&nbsp;orderreviewimage_id NUMBER NOT NULL,   주문후기사진id<br>
&nbsp;&nbsp;&nbsp;&nbsp;file_name VARCHAR2(200) NOT NULL,   파일명<br>
&nbsp;&nbsp;&nbsp;&nbsp;orderreview_id NUMBER NOT NULL   주문후기id<br>
);  <br><br>

ALTER TABLE OrderReviewImage<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT PK_OrderReviewImage<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;orderreviewimage_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>;  <br>

ALTER TABLE OrderReviewImage<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_OrderReview_TO_OrdrRvwmg<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;orderreview_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES OrderReview (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;orderreview_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  <br>
***
### 주문후기신고  <br>
CREATE TABLE OrderReviewReport (<br>
&nbsp;&nbsp;&nbsp;&nbsp;orderreviewreport_id NUMBER NOT NULL,   주문후기신고id<br>
&nbsp;&nbsp;&nbsp;&nbsp;report_reason VARCHAR2(100) NOT NULL,   신고사유<br>
&nbsp;&nbsp;&nbsp;&nbsp;register_date DATE NOT NULL,   등록일<br>
&nbsp;&nbsp;&nbsp;&nbsp;orderreview_id NUMBER NOT NULL   주문후기id<br>
);  <br><br>

ALTER TABLE OrderReviewReport<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT PK_OrderReviewReport<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;orderreviewreport_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>;  <br>

ALTER TABLE OrderReviewReport<br>
&nbsp;&nbsp;&nbsp;&nbsp;ADD CONSTRAINT FK_OrdrRvw_TO_OrdrRvwRprt<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;orderreview_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES OrderReview (<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;orderreview_id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;);  <br>
