# 상품 검색 기능 개선
### like의 한계
LIKE 검색은 인덱스를 활용하지 못하기 때문에 대량의 데이터에서 성능 저하를 유발한다고 한다. <br>
검색 성능 테스트를 하면서, 실제로 데이터 수가 40 → 200만으로 증가했을 때, 검색 속도가 0.4초 → 4.5초로 느려짐을 확인할 수 있었다. <br><br>

### 검색 기능 개선방향: MySQL의 FullText N-gram, ElasticSearch
현재 구현한 방식인, LIKE '%검색어%' 구문은 문자열의 중간 검색을 수행하므로 B-tree 인덱스를 사용하지 못하고 Full Table Scan을 해야 한다. <br>
보통 like 키워드 검색 성능 최적화를 위해 MySQL의 FullText N-gram이나 ElasticSearch으로 해결한다고 한다. <br>
나의 경우는 Like에서 FullText으로 변경했고, 두 방식의 성능 비교를 정리하려고 한다.  <br>

> 개인 프로젝트 경우, 가장 널리 알려진 무료 검색엔진 elasticsearch 와 같은 ELK를 도입해서 사용한다면 제일 적합한거 같다. <br>
> Docker에 ELK 패키지를 설치해서 사용하는 방식도 좋을 것 같다.

# 📌 성능 테스트
LIKE 방식과 MySQL의 FullText N-gram 방식의 검색 시간과 검색 정확도를 비교해보자. <br>
성능 테스트를 작성할 때, 검색 정확도를 비교하기 위해서 테스트 데이터를 200만 item을 넣었다.

### 검색 정확도 비교: 연관성 높은 결과인지?
산리오 굿즈에서 "헬로키티 마켓 조각 스티커"를 검색어(상품명)로 입력했을 때, 검색 결과에 적절한 키워드가 포함되는지 확인하고 연관성을 비교하려 한다. <br>
검색어에서 `사용자가 원하는 키워드들의 적절한 결과`가 포함되었는지 테스트 해보려고 한다. <br>
검색어가 `헬로키티 마켓 조각 스티커"일 경우에는 "헬로키티" "마켓" "조각" "스티커" 키워드가 순서에 상관없이 연관성 있는 결과를 반환받는지 확인하려고 한다. <br>
적절한 예시는 다음과 같다. <br>
+ 후루카와 x 산리오 후르츠 마켓 시리즈 조각 스티커 : 헬로키티
+ 헬로키티 과일마켓 마스킹테이프
+ 산리오 미즈이로 헬로키티 조각 스티커


<br>

### 테스트 데이터 넣기
200만 개의 item 데이터를 삽입하여 성능 테스트를 진행했다. 아래와 같이 MySQL DB에 데이터를 추가했다. <br>
#### Item Table
Item 테이블은 위와 같으며, 테이블의 컬럼에 맞추어 데이터를 추가했다. <br>
![image](https://github.com/user-attachments/assets/ed216acf-5f9e-4332-a897-b4143092e304) <br><br>

#### sql
```
use sanrio_love;

DELIMITER $$

DROP PROCEDURE IF EXISTS INSERT_ITEM_TEST_DATA$$

CREATE PROCEDURE INSERT_ITEM_TEST_DATA()
BEGIN
    DECLARE V_START_CNT INT DEFAULT 1;
    DECLARE V_END_CNT INT DEFAULT 100000;
    DECLARE V_NAME_KOR VARCHAR(255);
    DECLARE V_DESCRIPTION VARCHAR(255);
    DECLARE V_PRICE INT;
    DECLARE V_MAIN_CATEGORY VARCHAR(255);
    DECLARE V_SUB_CATEGORY VARCHAR(255);
    DECLARE V_SANRIO_CHARACTER VARCHAR(255);
    DECLARE V_UPLOADER_ID BIGINT;

    WHILE V_START_CNT <= V_END_CNT DO
        -- 데이터 생성: 상품 이름, 설명, 가격, 카테고리 등
        SET V_NAME_KOR = CONCAT('상품', V_START_CNT);
        SET V_DESCRIPTION = CONCAT('상품 설명', V_START_CNT);
        SET V_PRICE = (V_START_CNT * 100);  -- 예시 가격 설정
        SET V_MAIN_CATEGORY = 'ACCESSORIES';  -- 예시로 고정
        SET V_SUB_CATEGORY = 'ACRYLIC_STAND';  -- 예시로 고정
        SET V_SANRIO_CHARACTER = 'HELLO_KITTY';  -- 예시로 고정
        SET V_UPLOADER_ID = 561;  -- 예시로 업로더 ID를 561로 고정

        -- item 테이블에 더미 데이터 삽입
        INSERT INTO item (name_kor, description, price, main_category, sub_category, sanrio_characters, uploader_id, create_at, like_count)
        VALUES (V_NAME_KOR, V_DESCRIPTION, V_PRICE, V_MAIN_CATEGORY, V_SUB_CATEGORY, V_SANRIO_CHARACTER, V_UPLOADER_ID, NOW(), 0);

        -- 카운터 증가
        SET V_START_CNT = V_START_CNT + 1;
    END WHILE;
END$$

DELIMITER ;


CALL INSERT_ITEM_TEST_DATA;
```

![image](https://github.com/user-attachments/assets/1a783629-6203-4d71-b130-4954c3937062) <br>
테스트 데이터에 item 상품명을 '상품1','상품2' ... '상품2000000' 이러한 식으로 넣었다.  <br><br>

그리고 산리오 검색비교를 위해서 아래처럼 헬로키티 굿즈 상품도 추가했다. <br>
![image](https://github.com/user-attachments/assets/d8ab891b-e481-4a08-a727-75f3e8f89c11) <br><br> <br><br>



## ☑️ Like 검색
기존 방식(Like 키워드 검색)에서는 '%검색어%'으로 처리했었다. <br>
QueryDSL로 쿼리를 작성했는데, where()절에 BooleanBuilder를 사용해 해당 검색 조건을 추가했다. <br>
![image](https://github.com/user-attachments/assets/9693356a-a175-410e-a880-82fcd8de1353) <br>
![image](https://github.com/user-attachments/assets/7d78f454-89ac-4ce3-9ed2-0ba609a2f707) <br><br>

입력한 상품명(검색어)에서 공백을 기준으로 키워드를 쪼개서 검색되도록 작성했다.
```
검색어("헬로키티 마켓 스티커") -> %헬로키티%, %마켓%, %스티커%
```

### 상품명(itemName, name_kor) 검색조건
+ 사용자가 입력한 검색어(itemName)를 공백을 기준으로 나누어 검색결과에 포함할 키워드를 만든다. <br> 예를 들어, "헬로키티 스티커"라면 "헬로키티"와 "스티커" 두 개의 키워드를 만든다.
+ 각 키워드마다 LIKE 조건을 추가하여, 상품 목록에서 상품명이 해당 키워드를 포함하는지 확인한다.
+ toLowerCase()를 사용하여 대소문자 구분 없이 검색을 처리. 

<br>

쿼리는 아래와 같이 실행된다. <br>
![image](https://github.com/user-attachments/assets/90827e3e-7f62-4710-97fb-ac15bec2d43e) <br><br><br>

<br><br>

### 테스트 코드
검색어가 "헬로키티"인 경우와 "헬로키티 마켓 스티커"인 경우로 나누어 검색 시간과 검색 정확도를 비교했다. <br>
아래 코드와 같이 실행 시간과 조회 건수를 로그로 출력해 확인했다. <br>
![image](https://github.com/user-attachments/assets/ed75aefd-5530-4cd1-8a09-562ad96b9d03) <br><br><br>

---
### ✔️ 1. 검색어 : "헬로키티"
검색어를 '헬로키티'로 설정했을 때 결과는 아래와 같다. <br>
![wiki_like 검색_헬로키티](https://github.com/user-attachments/assets/c477dc69-0bfa-46d4-a364-31071efb70b9) <br>
해당 검색어 "헬로키티"가 포함된 상품 10개가 조회되었다. <br>
+ 산리오 헬로키티 키링 + 마켓 에디션
+  헬로키티 마켓 한정판 스티커북
+ 헬로키티와 친구들 스티커팩
+ 조각 마켓 헬로키티 스티커
+ 헬로키티 마켓 한정판 스티커북
+ 산리오 헬로키티 키링 + 마켓 에디션
+ 헬로키티와 친구들 스티커팩
+ 후루카와 x 산리오 후르츠 마켓 시리즈 조각 스티커 : 헬로키티
+ 헬로키티 과일마켓 마스킹테이프
+ 산리오 미즈이로 헬로키티 조각 스티커
  
<br><br><br><br>

### ✔️ 2. 검색어 : "헬로키티 마켓 스티커"
검색어를 '헬로키티 마켓 스티커'로 설정했을 때 결과는 아래와 같다. <br>
![wiki_like 검색_헬로키티 마켓 스티커](https://github.com/user-attachments/assets/89858068-4c04-4a2d-bc01-309378a2b652) <br>
해당 검색어에는 "헬로키티" "마켓" "스티커"로 키워드가 있으니, 해당 키워드가 포함되는 상품 4개가 조회되었다. <br>
+ 조각 마켓 헬로키티 스티커
+ 헬로키티 마켓 한정판 스티커북
+ 후루카와 x 산리오 후르츠 마켓 시리즈 조각 스티커 : 헬로키티

<br><br><br><br>

##  ☑️ MySQL의 FullText N-gram 검색
### FullText 인덱스 설정
MySQL DB에서 item의 nameKor(상품명)을 FULLTEXT 인덱스로 설정했다. <br>
```
# f-t 인덱스 설정

use sanrio_love;

-- ngram 파서를 활용한 FULLTEXT 인덱스 생성
ALTER TABLE item ADD FULLTEXT INDEX FT_NAME_KOR (name_kor) WITH PARSER ngram;
````

<br>

JPA Repository에서 MATCH() 함수를 활용한 전체 텍스트 검색(Full-Text Search)을 작성하고, BOOLEAN MODE를 사용해 검색 조건을 설정했다. <br> 
![image](https://github.com/user-attachments/assets/2e17fa56-6b77-4ad8-8efa-c4b2530a4478) <br><br> 

### 테스트 코드
검색어가 "헬로키티"인 경우와 "헬로키티 마켓 스티커"인 경우로 나누어 검색 시간과 검색 정확도를 비교했다. <br>
아래 코드와 같이 실행 시간과 조회 건수를 로그로 출력해 확인했다. <br>
![image](https://github.com/user-attachments/assets/d280fa79-be74-4aac-b02b-0b6a6b1a4607) <br>

조회 쿼리가 아래와 같이 실행되는 것을 확인할 수 있다. <br>
![image](https://github.com/user-attachments/assets/ac35610b-5cfe-4be6-81bd-e9ad654c0b04)<br><br><br>

---
### ✔️ 1. 검색어 : "헬로키티"
검색어를 '헬로키티'로 설정했을 때 결과는 아래와 같다. <br>
![wiki_fulltext 검색_헬로키티](https://github.com/user-attachments/assets/2ee2d2fb-34d5-4d46-af0d-7699b058d370)  <br>
해당 검색어 "헬로키티"가 포함된 상품 10개가 조회되었다. <br>
+ 산리오 헬로키티 키링 + 마켓 에디션
+  헬로키티 마켓 한정판 스티커북
+ 헬로키티와 친구들 스티커팩
+ 조각 마켓 헬로키티 스티커
+ 헬로키티 마켓 한정판 스티커북
+ 산리오 헬로키티 키링 + 마켓 에디션
+ 헬로키티와 친구들 스티커팩
+ 후루카와 x 산리오 후르츠 마켓 시리즈 조각 스티커 : 헬로키티
+ 헬로키티 과일마켓 마스킹테이프
+ 산리오 미즈이로 헬로키티 조각 스티커

<br><br><br><br>

### ✔️ 2. 검색어 : "헬로키티 마켓 스티커"
검색어를 '헬로키티 마켓 스티커'로 설정했을 때 결과는 아래와 같다. <br>
![wiki_fulltext 검색_헬로키티 마켓 스티커](https://github.com/user-attachments/assets/861047a2-1b5d-40f9-8e89-16cb08c39643) <br>
상품 12개가 조회되었다. <br>
+ 산리오 헬로키티 키링 + 마켓 에디션
+ 헬로키티 마켓 한정판 스티커북
+ 헬로키티와 친구들 스티커팩
+ 조각 마켓 헬로키티 스티커
+ 헬로키티 마켓 한정판 스티커북
+ 산리오 헬로키티 키링 + 마켓 에디션
+ 헬로키티와 친구들 스티커팩
+ 후루카와 x 산리오 후르츠 마켓 시리즈 조각 스티커 : 헬로키티
+ 헬로키티 과일마켓 마스킹테이프
+ 산리오 미즈이로 헬로키티 조각 스티커
+ 산리오 포차코 마켓 스티커
+ 산리오 포차코 조각 스티커

<br>

```
MATCH(name_kor) AGAINST('헬로키티 마켓 스티커' IN BOOLEAN MODE)
```
 위 쿼리에서는 "헬로키티" "마켓" "스티커"가 각각 포함된 상품이 모두 조회된다. 이 쿼리는 OR 조건처럼 동작하므로, 세 단어 중 하나라도 포함되면 결과에 포함된다. 

<br><br><br><br>


## Like vs FullText
| 검색 조건      | LIKE (결과 수, 실행 시간)   | FULL-TEXT (결과 수, 실행 시간) |
|----------------|-----------------------------|---------------------------------|
| 헬로키티  | 10개, 3,762ms         | 10개, 107ms             |
| 헬로키티 마켓 스티커  | 4개, 3,718ms             | 12개, 12ms                   |


"헬로키티"를 포함한 데이터를 조회해본 결과 LIKE 검색보다 FULL-TEXT 검색이 35배 더 빠른 성능을 보였다. (실행 시간: 3,762ms → 107ms) <br>
"헬로키티 마켓 스티커" 검색어의 경우, FULL-TEXT 검색은 빠른 성능을 보였지만, 검색 정확도에서 LIKE 검색이 더 높은 연관성을 보였다. <br>  
`MATCH(name_kor) AGAINST('헬로키티 마켓 스티커' IN BOOLEAN MODE)` 쿼리에서는 "헬로키티" "마켓" "스티커"가 포함된 모든 상품을 반환하기 때문에, <br>
"헬로키티" "마켓" "스티커" 중 하나라도 포함된 상품이 결과로 나타난다.  <br>
그로 인해, 연관성이 낮은 상품들(예: "산리오 포차코 마켓 스티커", "산리오 포차코 조각 스티커")도 결과에 포함되었다.


# 📌 결론 : item 검색 시 full text search 적용
## 기존 검색 방식의 문제점 : LIKE '%키워드%' 구문
LIKE '%키워드%' 구문을 사용하여 검색 정확도를 높일 수 있지만, 데이터 양이 증가하면 검색 속도가 크게 느려진다. <br>
Full Scan 방식이기 때문에, 데이터 수가 40 → 200만으로 증가했을 때 검색 속도가 0.4초 → 4.5초로 느려짐을 확인할 수 있었다. <br><br>
### LIKE
MySQL의 LIKE는 와일드카드(%)를 사용할 때 항상 인덱스를 이용하는 것이 아니다. <br>
```
SELECT * FROM item WHERE name_kor Like '마켓%';
```
위와 같이 와일드카드가 키워드의 우측에만 있는 경우에는 인덱스를 이용할 수 있어서 Index Range Scan으로 검색한다. <br><br>
```
SELECT * FROM item WHERE name_kor Like '%마켓';
SELECT * FROM item WHERE name_kor Like '%마켓%';
```
반면에 위와 같이 와일드카드가 키워드의 좌측에 붙은 경우에는 어떤 문자로 시작하는지 알 수 없기 때문에 Full Table Scan으로 검색해야 한다.  <br>

## 개선방향 : item 검색 시 native query로 full text search 적용
MySQL에서 문자열 검색을 위해 LIKE 외에 FullText Search를 제공한다. <br>
검색하고자 하는 column에 FullText Index를 설정해주면, 문자열이 정해진 방법으로 분리되어 인덱스를 생성하고, 이를 빠르게 검색할 수 있다.  <br>
검색 키워드와 관령성이 높은 순으로 정렬할 수 있기 때문에 LIKE 대신 FullText Search를 이용해 검색 기능을 제공하기로 결정했다.


### FullText Search
검색 방식으로 IN Boolean MODE, IN NATURAL LANGUAGE MODE 2가지를 제공한다. <br>
나의 경우는 IN NATURAL LANGUAGE MODE을 사용하기로 결정했다. <br>
검색어 '과일마켓'을 입력하면 '과일', '마켓' 키워드로 조회되어 '마켓 스티커', '마켓 한정판'과 같은 유사한 결과도 반환되기 때문이다. <br>
#### Boolean Full-Text Searches
![image](https://github.com/user-attachments/assets/9ec0848f-71d2-4a46-9251-1feef089ec4a)  <br>
![image](https://github.com/user-attachments/assets/1db30ea9-5750-4987-9603-2840d745dfb6)  <br> <br> <br> 

#### Natural Language Full-Text Searches
![image](https://github.com/user-attachments/assets/d8b4a45c-1068-4d81-9ad1-d88a337a370f) <br>
![image](https://github.com/user-attachments/assets/c3ed39f0-2ddd-40ab-8b97-f06246b9f36a) <br> <br> <br>

# 회고
LIKE에서 Full-Text 방식으로 변경하면서 검색어가 짧거나 데이터가 적은 경우에는 Full-Text 방식이 35배 빠른 성능이 나왔다. <br>
검색어 길이가 길어질 수록 검색단어를 쪼개어 검색하는 성질이 있어서 연관성이 낮은 결과도 반환되는 단점도 있었다.
```
검색어> "1234"일 경우

AGAINST('1234' IN NATURAL LANGUAGE MODE)
   

== 

AGAINST('12 23 34' IN BOOLEAN MODE)
  
```

<br>

사용자 검색 상황을 고려해봤을 때, 사용자가 원하는 건 <br>
누락되는 편보다 연관 키워드 검색결과를 포함해서 받는 쪽이라고 생각했다. <br>
그래서, Full-Text의 IN NATURAL LANGUAGE MODE를 사용하기로 했다. <br>
```
IN NATURAL LANGUAGE MODE 했을 경우
검색어 : 과일마켓

연관 검색 > "과일" & "마켓" 검색도 포함시킨다.
```  
```
IN Boolean MODE 했을 경우

'과일마켓'이 포함된 상품만 찾는다.
```