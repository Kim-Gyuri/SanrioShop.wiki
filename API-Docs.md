# ✅ 상품 등록
### 요청
```
'POST' /api/items' 
  -H 'accept: */*' \
  -H 'Authorization: eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMDk1NjY3NiwiZXhwIjoxNzMwOTU3Mjc2fQ.SOPJpGDdliOcQqJYSzh12gX8cifcX0Tx4lRiBN1GxDk' \
  -H 'Content-Type: multipart/form-data' \
  -F 'itemCreate={
  "nameKor": "포차코 홀더",
  "price": 26000,
  "description": "패딩을 입고 있는 윈터 시리즈",
  "sanrioCharacters": "POCHACCO",
  "mainCategory": "POPULAR_SEARCH",
  "subCategory": "DOLL",
  "userDefinedTagNames": [
    "마스코트 홀더", "겨울"
  ],
  "recommendedTagOptions": [
    "CLEAR_STICKER"
  ]
}' \
  -F 'productImage=@스크린샷 2024-10-17 173402.png;type=image/png'
```

|path|Type|Description|
|------|---|---|
|nameKor|String|상품명|
|price|int|가격|
|description|String|상품설명|
|sanrioCharacters|enum|산리오 캐릭터 구분|
|mainCategory|enum|상위 카테고리|
|subCategory|enum|상위 카테고리|
|userDefinedTagNames|List<String> (배열)|회원이 추가한 해시태그|
|userDefinedTagNames|List<String> (배열)|추천된 태그 중 회원이 선택한 태그|
|productImage|File (이미지 파일)|업로드할 상품 이미지 파일|

+ Headers
   + `Content-Type: multipart/form-data` <br> 파일 업로드를 포함하므로 form-data 형식으로 전송했다.
   + `Authorization: ...` <br> 인증된 사용자만 접근할 수 있도록 JWT 토큰을 확인하는데, 이때 커스텀 헤더로 토큰을 받는다.
+ Request Body
   + multipart/form-data 형식으로, 상품 정보와 이미지 파일을 포함하여 전송된다.

### 응답
```
HTTP 201 Created
```

# ✅ 상품 수정
등록된 상품의 정보를 수정할 수 있다. <br>
수정 시 `원하는 이미지를 추가로 업로드`하거나 `새로운 해시태그를 추가할 수 있다.` <br>
### 요청
```
'PATCH' /api/items/111' 
  -H 'accept: */*' \
  -H 'Authorization:  eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMDk1OTUwMCwiZXhwIjoxNzMwOTYwMTAwfQ.kUjfLnrFzuHGndvQHWeLvDmIFg8TdbF3jdpYdamEmT8' \
  -H 'Content-Type: multipart/form-data' \
  -F 'itemUpdate={
  "nameKor": "콜렉트 조각 스티커",
  "price": 4500,
  "description": "응원 시리즈",
  "sanrioCharacters": "POCHACCO",
  "mainCategory": "JOURNAL_STATIONERY",
  "subCategory": "STICKER",
  "userDefinedTagNames": [
    "귀여워"
  ],
  "recommendedTagOptions": [
    "CLEAR_STICKER"
  ]
}' \
  -F 'productImage=@스크린샷 2024-10-17 175938.png;type=image/png'
```

|path|Type|Description|
|------|---|---|
|id|Long|상품 ID로, '/api/items/111'에서 id=111|
|nameKor|String|상품명|
|price|int|가격|
|description|String|상품설명|
|sanrioCharacters|enum|산리오 캐릭터 구분|
|mainCategory|enum|상위 카테고리|
|subCategory|enum|상위 카테고리|
|userDefinedTagNames|List<String> (배열)|회원이 추가한 해시태그|
|userDefinedTagNames|List<String> (배열)|추천된 태그 중 회원이 선택한 태그|
|productImage|File (이미지 파일)|업로드할 상품 이미지 파일|
+ Parameter
   + id는 경로 변수로, 메서드 파라미터로 전달된다. 
+ Headers
   + `Content-Type: multipart/form-data` <br> 파일 업로드를 포함하므로 form-data 형식으로 전송했다.
   + `Authorization: ...` <br> 인증된 사용자만 접근할 수 있도록 JWT 토큰을 확인하는데, 이때 커스텀 헤더로 토큰을 받는다.
+ Request Body
   + multipart/form-data 형식으로, 상품 정보와 이미지 파일을 포함하여 전송된다.


### 응답
```
HTTP 200 OK
```

<br>

### 해시태그 수정
`등록한 상품 정보를 수정할 때, 기존 해시태그를 삭제할 수 있다.`

#### userDefinedTag 삭제요청
userDefinedTag는 사용자가 추가한 상품의 해시태그 정보다. 상품을 수정할 때 기존 해시태그를 삭제할 수 있다. <br>
/api/items/userTag/{id}에서 {id}는 해당 해시태그의 ID다. <br>
또한, 인증된 사용자임을 확인하기 위해 Authorization 헤더를 통해 토큰을 전달 받는다.
```
'DELETE' '/api/items/userTag/455' 
  -H 'accept: */*' \
  -H 'Authorization:  eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMDk2MDI5MywiZXhwIjoxNzMwOTYwODkzfQ.6nylyPuEvdyzu8skUngwU1I1kVBQ_wtr4Nivb9IQb84'
```
```
HTTP 200 OK
```

<br>

#### RecommendedTag 삭제요청
RecommendedTag는 추천된 태그 중 회원이 선택한 태그 정보다. 상품을 수정할 때 기존 해시태그를 삭제할 수 있다. <br>
/api/items/recommendedTag/{id}에서 {id}는 해당 해시태그의 ID다. <br>
또한, 인증된 사용자임을 확인하기 위해 Authorization 헤더를 통해 토큰을 전달 받는다.
```
'DELETE' '/api/items/recommendedTag/332'
  -H 'accept: */*' \
  -H 'Authorization: eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMDk2MTY0MiwiZXhwIjoxNzMwOTYyMjQyfQ.8nlJuYwOHbfcS9UzNo8RzsmY3uQ5aY7mOq9DVrCsVKM'
```
```
HTTP 200 OK
```

# ✅ 상품 삭제
### 요청
```
'DELETE' '/api/items/111' 
  -H 'accept: */*' \
  -H 'Authorization: eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMDk2MTY0MiwiZXhwIjoxNzMwOTYyMjQyfQ.8nlJuYwOHbfcS9UzNo8RzsmY3uQ5aY7mOq9DVrCsVKM'
```
+ Parameter
   + id는 상품 ID로, '/api/items/111'에서 id=111이다.
+ Headers
   + `Authorization: ...` <br> 인증된 사용자만 접근할 수 있도록 JWT 토큰을 확인하는데, 이때 커스텀 헤더로 토큰을 받는다.

### 응답
```
HTTP 200 OK
```

