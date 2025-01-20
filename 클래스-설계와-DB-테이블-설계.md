# DB 테이블 설계
Mysql DB로 테이블을 설계할 때, 각 테이블 간의 관계, 주요 필드를 어떻게 작성했는지 정리해보자. <br>
ERD는 다음과 같다. <br>
![image](https://github.com/user-attachments/assets/3441af37-f92d-4c4f-9b93-41c7073a5643)

## ✅ user_base와 user
`기본 정보(로그인에 필요한 이메일, 비밀번호 등)에서 회원과 관리자를 분리하여 관리`하기 위해, 1:1 관계로 별도의 테이블을 설계했다.  <br>
현재는 관리자를 위한 테이블을 아직 만들지 않았지만, 향후 관리자 테이블을 생성할 계획이 있다. <br>
user_base, users, admin으로 설계하면 관리자와 일반 회원의 정보를 별도로 관리할 수 있기 때문에, 테이블 관리하기에 효율적이라고 생각했다.

### user_base
user_base 테이블에 회원의 기본 정보를 저장해두고, users 테이블에 회원의 프로필 정보를 저장했다. <br>
user_base에 user_id (PK)를 두고, 사용자의 이메일(email, 로그인 아이디), 비밀번호(password), 사용자 등급(user_level) 정보를 넣었다.

### users
users는 user_base 테이블의 user_id와 연결했고, 회원 프로필 정보로 닉네임(nickname), 프로필(profile_img), 사용자 권한(roles, 밴 여부), 찜 가방(wish_list_id, FK)와 연결되어 있다.


## ✅ refresh_token
회원 인증을 위한 JWT Refresh Token을 담는 테이블이다. <br>
주요 필드는 다음과 같다. <br>
+ id (PK): 토큰 고유 ID (PK).
+ expiration: 토큰 만료 시간.
+ refresh: 리프레시 토큰 값.
+ username: 토큰을 발급받은 회원의 이메일.

## ✅ users, wish_list
가입된 회원은 하나의 찜 가방를 소유하므로 1:1 관계다.  <br>
찜 가방에는 찜 상품(wish_item)을 추가할 수 있다. 

## ✅ wish_list, wish_item, item 
회원은 원하는 상품(item)을 찜 상품(wish_item)으로 등록하여 찜 가방(wish_list)에 추가할 수 있다. <br>
wish_item은 2개의 외래 키(FK)를 가지고 있다. item과 wish_list 테이블의 기본 키를 참조한다. <br> 
### wish_list, wish_item
여러 개의 wish_item을 wish_list에 담을 수 있으므로 wish_item은 wish_list와 `N:1` 양방향 관계다.
### wish_item, item
특정 item이 여러 회원의 wish_item이 될 수 있으므로 wish_item과 item은 `N:1` 단방향 관계다.

## ✅ item
item은 판매 중인 상품정보를 저장하는 테이블이다. <br>
주요 필드는 다음과 같다.
+ item_id (PK): 상품 고유 ID.
+ create_at: 상품 등록 일자.
+ price: 상품 가격.
+ like_count: 좋아요 수.
+ main_category, sub_category: 카테고리 
+ sanrioCharacters : 상품 산리오 캐릭터 구
+ uploader_id (FK): 상품을 업로드한 판매자 ID와 연결.

### users, item
uploader_id는 user_base와 연결되어 item을 등록한 회원을 찾는 용도다. <br>
회원은 여러 개의 상품을 등록할 수 있으므로 users와 item은 N:1 관계다. <br>
> 각각의 상품이 어떤 회원의 판매상품인지 확인하기 위해 다대일 양방향 관계로 설정했다.

### item, item_img
상품에 대한 여러 개의 이미지를 업로드할 수 있으므로, 상품과 상품 이미지는 다대일 관계다. <br>
item_img에는 item_id라는 FK가 있다, 각 이미지가 어떤 상품에 속하는지를 나타낸다. <br>
item_img의 isMainImg 정보를 통해 대표 이미지를 구분했다.
> 각각의 이미지가 어떤 상품에 속하는지 확인하기 위해 다대일 양방향관계로 설정했다.

## ✅ item, recommended_tag, userDefined_tag
하나의 상품에 여러 개의 태그를 붙일 수 있으므로, 상품과 태그는 다대일 관계다.
+ recommended_tag는 회원에게 추천된 상품 태그 테이블이다. <br>
+ userDefined_tag는 회원이 직접 입력한 상품 태그 테이블이다. 
+ 태그의 tagFrequency 정보는 이후 인기 태그 검색어 조회를 하기 위해서 추가했었다.
> 각각의 태그가 어떤 상품에 속하는지 확인하기 위해 다대일 양방향 관계로 설정했다. 

## ✅ sale_item
sale_item은 실제 거래 과정 중인 상품에 대한 정보를 가진 테이블이다. <br>
구매자와 판매자에 대한 상세한 정보를 포함하여, 거래가 어떻게 진행되는지를 나타낸다.
### sale_item, users
구매자(buyer)는 여러 개의 상품을 구매할 수 있으므로 sale_item과 users는 N:1 관계다.  <br>
판매자(seller)는 여러 개의 상품을 판매할 수 있으므로 sale_item과 users는 N:1 관계다. <br>
sale_item에는 buyer_id, seller_id라는 FK가 있다, 상품에 대한 구매자와 판매자 정보를 나타낸다.

## ✅ notification
주문요청과 품절에 대한 알림 메시지를 나타내는 테이블이다. <br>
상품, 주문 엔티티와의 연관관계가 필요없는 단순한 알림 메시지를 위한 경우이기 때문에 매핑관계 없이 설계했다.