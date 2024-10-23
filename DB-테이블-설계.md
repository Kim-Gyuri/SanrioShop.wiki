# DB 테이블 설계
Mysql DB로 테이블을 설계할 때, 각 테이블 간의 관계, 주요 필드를 어떻게 작성했는지 정리해보자. <br>
ERD는 다음과 같다. <br>
![image](https://github.com/user-attachments/assets/3441af37-f92d-4c4f-9b93-41c7073a5643)

## user_base와 user
`기본 정보(로그인에 필요한 이메일, 비밀번호 등)에서 회원과 관리자를 분리하여 관리`하기 위해, 1:1 관계로 별도의 테이블을 설계했다.  <br>
현재는 관리자를 위한 테이블을 아직 만들지 않았지만, 향후 관리자 테이블을 생성할 계획이 있다. <br>
user_base, users, admin으로 설계하면 관리자와 일반 회원의 정보를 별도로 관리할 수 있기 때문에, 테이블 관리하기에 효율적이라고 생각했다.

### user_base
user_base 테이블에 사용자의 기본 정보를 저장해두고, users 테이블에 회원의 프로필 정보를 저장했다. <br>
user_base에 user_id (PK)를 두고, 사용자의 이메일(email, 로그인 아이디), 비밀번호(password), 사용자 등급(user_level) 정보를 넣었다.

### users
users는 user_base 테이블의 user_id와 연결했고, 회원 프로필 정보로 닉네임(nickname), 프로필(profile_img), 사용자 권한(roles, 밴 여부), 찜 가방(wish_list_id, FK)와 연결되어 있다.

## users, wish_list
가입된 회원은 하나의 찜 가방를 소유하므로 1:1 관계다.  <br>
찜 가방에는 찜 상품(wish_item)을 추가할 수 있다. 

## wish_list, wish_item, item 
회원은 원하는 상품(item)을 찜 상품(wish_item)으로 등록하여 찜 가방(wish_list)에 추가할 수 있다. <br>
### wish_list, wish_item
+ 여러 개의 wish_item을 wish_list에 담을 수 있으므로 wish_item은 wish_list와 `N:1` 관계다.
+ 특정 item이 여러 회원의 wish_item이 될 수 있으므로 wish_item과 item은 `N:1' 관계다.
+ wish_item은 2개의 외래 키(FK)를 가지고 있다. item과 wish_list 테이블의 기본 키를 참조한다. <br> 
