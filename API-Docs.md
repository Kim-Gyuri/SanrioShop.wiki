# ✅ 회원가입
## 중복된 이메일 검증
이미 가입된 이메일로 다시 가입할 수 없는 규칙을 설정했다. <br> 
@PathVariable로 이메일을 받아 해당 이메일이 중복되는지 확인한다.
#### 요청
```
'GET' '/user-email/dudu12@gmail.com/exists'
  -H 'accept: */*' \
```
#### 응답
이미 가입된 이메일인 경우 true, 가입되지 않은 이메일인 경우 false를 응답한다.
```
HTTP 200 OK
False (중복되지 않은 이메일)
```
## 중복된 닉네임 검증
가입된 기존 회원의 닉네임으로 가입할 수 없는 규칙을 설정했다. <br>
@PathVariable로 닉네임을 받아 해당 이메일이 중복되는지 확인한다.
#### 요청
```
'GET' '/user-nickname/keria/exists'
  -H 'accept: */*' \
```

#### 응답
이미 가입된 회원의 닉네임인 경우 true, 사용 중이지 않는 닉네임인 경우 false를 응답한다.
```
HTTP 200 OK
False (중복되지 않은 닉네임)
```

## 회원가입
회원가입 정보로 이메일/비밀번호/닉네임을 받는다.
#### 요청
```
'POST' '/user/signUp'
Content-Type: application/json
Accept: */*

{
    "email" : "keria12@gmail.com",
    "password" : "1234",
    "nickname" : "keria"
}
```

|path|Type|Description|
|------|---|---|
|email|String|이메일(아이디 역할)|
|password|String|비밀번호|
|nickname|String|닉네임|

#### 응답
```
HTTP 201 Created
```

# ✅ 로그인
### 요청
```
'POST' '/login'
Content-Type: application/json
Accept: */*
{
    "email" : "haribo12@gmail.com",
    "password" : "1234"
}
```
|path|Type|Description|
|------|---|---|
|email|String|이메일(아이디 역할)|
|password|String|비밀번호|
### 응답
로그인 성공하면 Access, Refresh 토큰을 헤더로 받도록 구현했다. <br>
각각의 토큰은 생명주기와 사용처가 다르다.
> Access : 헤더에 발급 후 프론트에서 로컬 스토리지에 저장하여 사용합니다. <br>
> Refresh : 쿠키에 발급 받습니다.

```
HTTP 200 OK

*Response Headers
Authorization: eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMTAwNTQ3NSwiZXhwIjoxNzMxMDA2MDc1fQ.eYAz7-Q7WHRc9Dv-A7H93R1lUkQSb8Wm-FjxVq6yUXc
Set-Cookie: refresh=eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoicmVmcmVzaCIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMTAwNTQ3NSwiZXhwIjoxNzMxMDkxODc1fQ.DO7CeM8ahfKPrn1O1v7ziWbco5ow4aOwv19FQcYsr6I; Max-Age=86400; Expires=Fri, 08 Nov 2024 18:51:15 GMT; HttpOnly
```

# ✅ 로그아웃
### 요청
```
'POST' '/api/user/logout'
Accept: */*
Cookie: refresh=eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoicmVmcmVzaCIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMTAwNTQ3NSwiZXhwIjoxNzMxMDkxODc1fQ.DO7CeM8ahfKPrn1O1v7ziWbco5ow4aOwv19FQcYsr6I
```
### 응답
로그아웃 시, 쿠키에 저장된 토큰을 만료시킨다.
```
*Response Headers
Set-Cookie: refresh=; Max-Age=0; Expires=Thu, 01 Jan 1970 00:00:10 GMT; Path=/
```
# ✅ 토큰 재발급 요청
보안적 차원에서 Access 토큰의 생명주기를 짧게 설정하고, 만료된 Access 토큰은 Refresh 토큰을 사용해 재발급하는 방식으로 관리하도록 구현했다.
### 요청
```
'POST' '/reissue'
Accept: */*
Cookie: refresh=eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoicmVmcmVzaCIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMTAwNjE4OCwiZXhwIjoxNzMxMDkyNTg4fQ.5e7ZA5cu4Ys-VTKudZ8-TUznsxLOlDc_HlbvO4T-5HI
```

### 응답
새로 발급한 Access 토큰은 HTTP 헤더에, 그리고 Refresh 토큰은 쿠키에 담아 응답한다.
```
HTTP 200

*Response Headers
Authorization: eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMTAwNjE5OSwiZXhwIjoxNzMxMDA2Nzk5fQ.6ahS7ZYcNCW5UJmE89y09n4EkAmsQuPQk9kEhLl8b6g
Set-Cookie: refresh=eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoicmVmcmVzaCIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMTAwNjE5OSwiZXhwIjoxNzMxMDkyNTk5fQ.WtdU2Vr2-SkUsqp7E8iv4C_PPdd204_OwkcjXqAwL8s; Max-Age=86400; Expires=Fri, 08 Nov 2024 19:03:19 GMT; HttpOnly
```
# ✅ 프로필 수정
회원 프로필 사진을 바꿀 수 있다. 
### 요청
바꾸고 싶은 프로필 이미지 파일을 업로드하므로 form-data 형식으로 전송했다. <br>
또한, 인증된 사용자임을 확인하기 위해 Authorization 헤더를 통해 토큰을 전달 받는다.
```
'PATCH' '/user/profile'
*Request Headers
Authorization: eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMTAwNjYzOSwiZXhwIjoxNzMxMDA3MjM5fQ.lHCg1SgiUCk6nq0V-eH9eZvyBTuc6_TO2Nntd6FPpyQ
Cookie: refresh=eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoicmVmcmVzaCIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMTAwNjYzOSwiZXhwIjoxNzMxMDkzMDM5fQ.VVe6kmyk5E7THUuM4PlunKjJFOCpFaMihnPO2se5gKs

*Request Body
-F 'file=@스크린샷 2024-10-17 173402.png;type=image/png'
```
|path|Type|Description|
|------|---|---|
|file|File (이미지 파일)|바꾸고 싶은 프로필 이미지 파일|
### 응답
```
HTTP 200
```
# ✅ 닉네임 수정
### 요청
바꾸고 싶은 닉네임을 요청 본문에 nickname 값으로 전송한다. <br>
또한, 인증된 사용자임을 확인하기 위해 Authorization 헤더를 통해 토큰을 전달 받는다.
```
'PATCH' '/user/nickname'
*Request Headers
Authorization: eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMTAwNjYzOSwiZXhwIjoxNzMxMDA3MjM5fQ.lHCg1SgiUCk6nq0V-eH9eZvyBTuc6_TO2Nntd6FPpyQ
Content-Type: application/json
Accept: */*
Cookie: refresh=eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoicmVmcmVzaCIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMTAwNjYzOSwiZXhwIjoxNzMxMDkzMDM5fQ.VVe6kmyk5E7THUuM4PlunKjJFOCpFaMihnPO2se5gKs
```
|path|Type|Description|
|------|---|---|
|nickname|String|바꾸고 싶은 닉네임|

### 응답
```
HTTP 200
```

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

### 해시태그 삭제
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
|path|Type|Description|
|------|---|---|
|id|Long|해시태그 ID로, '/api/items/userTag/455'에서 id=455|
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
|path|Type|Description|
|------|---|---|
|id|Long|해시태그 ID로, '/api/items/recommendedTag/332'에서 id=332|
```
HTTP 200 OK
```

<br>

### 상품 이미지 삭제 요청
등록한 상품을 수정할 때, 기존 이미지를 삭제할 수 있다.  <br>
삭제하려는 이미지의 경로 img값을 요청 파라미터로 받는다. <br>
또한, 인증된 사용자임을 확인하기 위해 Authorization 헤더를 통해 토큰을 전달 받는다.
```
'DELETE' 'http://localhost:8080/api/items/img?img=https%3A%2F%2Fstorage.googleapis.com%2Fjava-board-bucket%2F2481c5bd-adc4-4eca-8945-56f955da5344' 
  -H 'accept: */*' \
  -H 'Authorization:  eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMDk2NDIxMSwiZXhwIjoxNzMwOTY0ODExfQ.VAkJ_zhiwYqhRt4M5DS7w255YYuFBaee__n8UMRav3o'
```
|path|Type|Description|
|------|---|---|
|img|String|상품 이미지 경로, '/api/items/img?img=https%3A%...'에서 img=https%3A%...|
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

# ✅ 메인페이지에서 상품 조회
메인페이지에 검색기능을 추가했는데, `해시태그` `상품명` `산리오 캐릭터` 검색조건을 넣어 원하는 상품을 조회할 수 있다. <br>
|path|Type|Description|Optional|
|------|---|---|---|
|tag|String|상품 해시태그|False|
|sanrio|String|산리오 캐릭터|False|
|itemName|String|상품명|False|

### 해시태그 검색
상품에 대한 해시태그는 tag 파라미터로 검색할 수 있다. <br>
또한, 인증된 사용자임을 확인하기 위해 Authorization 헤더를 통해 토큰을 전달 받는다.
#### 요청
```
'GET' '/api/items/search?page=0&size=1&sort=string&tag=겨울' 
  -H 'accept: */*' \
  -H 'Authorization: eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMDk2NDg5MCwiZXhwIjoxNzMwOTY1NDkwfQ.VGTcfWC3rCY1_FTIWm-Lxkuqs_q1aTCttXA2bZRLrts'
```

#### 요청
```
'GET' '/api/items/search?page=0&size=1&sort=string&tag=클리어 스티커' 
  -H 'accept: */*' \
  -H 'Authorization: eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMDk2NDg5MCwiZXhwIjoxNzMwOTY1NDkwfQ.VGTcfWC3rCY1_FTIWm-Lxkuqs_q1aTCttXA2bZRLrts'
```

### 상품명 검색
상품명으로 검색하려면 itemName 파라미터를 사용하여 검색할 수 있다. <br>
또한, 인증된 사용자임을 확인하기 위해 Authorization 헤더를 통해 토큰을 전달 받는다.
#### 요청
```
'GET' '/api/items/search?page=0&size=1&sort=string&itemName=포차코 홀더'
  -H 'accept: */*' \
  -H 'Authorization: eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMDk2NDg5MCwiZXhwIjoxNzMwOTY1NDkwfQ.VGTcfWC3rCY1_FTIWm-Lxkuqs_q1aTCttXA2bZRLrts'
```

### 산리오 검색
산리오 캐릭터로 검색하려면 sanrio 파라미터를 사용하여 검색할 수 있다. <br>
또한, 인증된 사용자임을 확인하기 위해 Authorization 헤더를 통해 토큰을 전달 받는다.
```
'GET' '/api/items/search?page=0&size=1&sort=string&sanrio=POCHACCO' 
  -H 'accept: */*' \
  -H 'Authorization:  eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMDk4NDI0NSwiZXhwIjoxNzMwOTg0ODQ1fQ.G_GKN_Hl5xwHFtwybbRBHb_r5y1KaDes6x-hORAXL7A'
```

### 산리오&상품명 검색
특정 산리오 캐릭터 상품을 찾으려면 itemName과 sanrio 파라미터를 사용하여 검색할 수 있다. <br>
또한, 인증된 사용자임을 확인하기 위해 Authorization 헤더를 통해 토큰을 전달 받는다.
> 산리오&상품명 검색조건 뿐만 아니라 산리오&해시태그를 조합한 검색 조건도 구현했다.

#### 요청
```
'GET' '/api/items/search?page=0&size=1&sort=string&sanrio=POCHACCO&itemName=포차코 홀더'
  -H 'accept: */*' \
  -H 'Authorization: eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMDk2NDg5MCwiZXhwIjoxNzMwOTY1NDkwfQ.VGTcfWC3rCY1_FTIWm-Lxkuqs_q1aTCttXA2bZRLrts'
```

<br>

#### 응답
```
{
  "_embedded": {
    "thumbnailItemDtoList": [
      {
        "id": 112,
        "nameKor": "포차코 홀더",
        "price": 26000,
        "description": "패딩을 입고 있는 윈터 시리즈",
        "createAt": "2024-11-07T16:23:51.868387",
        "likeCount": 0,
        "sanrioCharacter": "포차코",
        "mainCategory": "인기 검색어",
        "subCategory": "인형",
        "thumbnail": "https://storage.googleapis.com/java-board-bucket/2541fc9c-4596-4932-8cc7-d3cc3406690d",
        "userDefinedTags": [
          "겨울",
          "마스코트 홀더"
        ],
        "recommendedTags": [
          "클리어 스티커"
        ],
        "likers": [],
        "likedByUser": false
      }
    ]
  },
  "_links": {
    "first": {
      "href": "http://localhost:8080/api/items/search?tag=%EA%B2%A8%EC%9A%B8&page=0&size=1&sort=string,asc"
    },
    "self": {
      "href": "http://localhost:8080/api/items/search?tag=%EA%B2%A8%EC%9A%B8&page=0&size=1&sort=string,asc"
    },
    "next": {
      "href": "http://localhost:8080/api/items/search?tag=%EA%B2%A8%EC%9A%B8&page=1&size=1&sort=string,asc"
    },
    "last": {
      "href": "http://localhost:8080/api/items/search?tag=%EA%B2%A8%EC%9A%B8&page=16&size=1&sort=string,asc"
    }
  },
  "page": {
    "size": 1,
    "totalElements": 17,
    "totalPages": 17,
    "number": 0
  }
}
```

|path|Type|Description|
|------|---|---|
|id|Long|상품 ID|
|nameKor|String|상품명|
|price|int|가격|
|description|String|상품설명|
|createAt|LocalDateTime|업로드했던 날짜&시간|
|likeCount|int|해당 상품의 찜 등록 총 수|
|sanrioCharacters|String|산리오 캐릭터 구분|
|mainCategory|String|상위 카테고리|
|subCategory|String|상위 카테고리|
|thumbnail|String|상품 대표이미지(썸네일)|
|userDefinedTags|List<String> (배열)|회원이 추가한 해시태그|
|recommendedTags|List<String> (배열)|추천된 태그 중 회원이 선택한 태그|


# ✅ 카테고리 메뉴로 상품 조회
테마 검색을 구현했는데, `산리오 캐릭터` `상위 카테고리` `하위 카테고리` `해시태그` 검색조건을 넣어 원하는 상품을 조회할 수 있다. <br>
테마는 '인기검색어', '포카 꾸미기', '책상 꾸미기', '다꾸/문구', '필기류', '소품'으로 구성되어 있다. <br>
회원은 이러한 테마를 통해 원하는 상품을 쉽게 찾을 수 있으며, 상품에 표시된 해시태그를 클릭하여 선택한 테마에 맞는 해시태그로 검색 조건을 설정해 검색할 수 있다.  <br>
또한 선택한 테마 조건에서 산리오캐릭터별로 검색할 수 있습니다.

### 요청
'포차코' 산리오 캐릭터이면서 '인기검색어-인형' 테마를 가진 상품을 검색 조건에 넣어 원하는 상품을 조회할 수 있다.
```
'GET' '/api/items/category?page=0&size=1&sort=string&sanrio=POCHACCO&mainCategory=POPULAR_SEARCH&subCategory=DOLL'
  -H 'accept: */*' \
  -H 'Authorization:  eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMDk4NjE0OSwiZXhwIjoxNzMwOTg2NzQ5fQ._0EQPR0jCbG168ybob_84YbWSbaKkjApLACGjalGyfg'
```

#### 응답
응답 데이터 형식은 '메인 페이지' 검색 구현과 동일하다.
```
{
  "_embedded": {
    "thumbnailItemDtoList": [
      {
        "id": 112,
        "nameKor": "포차코 홀더",
        "price": 26000,
        "description": "패딩을 입고 있는 윈터 시리즈",
        "createAt": "2024-11-07T16:23:51.868387",
        "likeCount": 0,
        "sanrioCharacter": "포차코",
        "mainCategory": "인기 검색어",
        "subCategory": "인형",
        "thumbnail": "https://storage.googleapis.com/java-board-bucket/2541fc9c-4596-4932-8cc7-d3cc3406690d",
        "userDefinedTags": [
          "겨울",
          "마스코트 홀더"
        ],
        "recommendedTags": [
          "클리어 스티커"
        ],
        "likers": [],
        "likedByUser": false
      }
    ]
  },
  "_links": {
    "first": {
      "href": "http://localhost:8080/api/items/search?tag=%EA%B2%A8%EC%9A%B8&page=0&size=1&sort=string,asc"
    },
    "self": {
      "href": "http://localhost:8080/api/items/search?tag=%EA%B2%A8%EC%9A%B8&page=0&size=1&sort=string,asc"
    },
    "next": {
      "href": "http://localhost:8080/api/items/search?tag=%EA%B2%A8%EC%9A%B8&page=1&size=1&sort=string,asc"
    },
    "last": {
      "href": "http://localhost:8080/api/items/search?tag=%EA%B2%A8%EC%9A%B8&page=16&size=1&sort=string,asc"
    }
  },
  "page": {
    "size": 1,
    "totalElements": 17,
    "totalPages": 17,
    "number": 0
  }
}
```

|path|Type|Description|
|------|---|---|
|id|Long|상품 ID|
|nameKor|String|상품명|
|price|int|가격|
|description|String|상품설명|
|createAt|LocalDateTime|업로드했던 날짜&시간|
|likeCount|int|해당 상품의 찜 등록 총 수|
|sanrioCharacters|String|산리오 캐릭터 구분|
|mainCategory|String|상위 카테고리|
|subCategory|String|상위 카테고리|
|thumbnail|String|상품 대표이미지(썸네일)|
|userDefinedTags|List<String> (배열)|회원이 추가한 해시태그|
|recommendedTags|List<String> (배열)|추천된 태그 중 회원이 선택한 태그|


# ✅ 찜 등록
관심있는 상품을 찜목록에 추가할 수 있다.
### 요청
관심있는 상품의 ID 정보를 받아서 찜 등록 요청을 처리한다.
```
'POST' '/api/wish' 
  -H 'accept: */*' \
  -H 'Authorization: eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMTM5NjQxMywiZXhwIjoxNzMxMzk3MDEzfQ.TAPVq2fegXhGXBJnL78tgWdhrS0YiI2kQF2BJVuWFk4' \
  -H 'Content-Type: application/json' \
  -d '{
  "id": 112
}'
```
|path|Type|Description|
|------|---|---|
|id|Long|상품 ID|
+ Headers
   + `Authorization: ...` <br> 인증된 사용자만 접근할 수 있도록 JWT 토큰을 확인하는데, 이때 커스텀 헤더로 토큰을 받는다.

### 응답
```
{
  "wishItemId": 26,
  "likeCount": 1
}
```
|path|Type|Description|
|------|---|---|
|wishItemId|Long|찜 상품 ID|
|likeCount|int|해당 상품의 찜 등록 총 수|

# ✅ 찜 취소
찜 등록한 상품을 취소할 수 있다.

### 요청
/api/wish/wishItem/{itemId}에서 {itemId}는 해당 상품의 ID다. <br>
또한, 인증된 사용자임을 확인하기 위해 Authorization 헤더를 통해 토큰을 전달 받는다.
```
'DELETE' '/api/wish/wishItem/112' 
  -H 'accept: */*' \
  -H 'Authorization: eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMTM5NzEzNCwiZXhwIjoxNzMxMzk3NzM0fQ.zfJyHW0GiN7XE_jY_zYQjW9IpbQduDSRp5kNwWcSFb8'
```
|path|Type|Description|
|------|---|---|
|itemId|Long|상품 ID|
+ Headers
   + `Authorization: ...` <br> 인증된 사용자만 접근할 수 있도록 JWT 토큰을 확인하는데, 이때 커스텀 헤더로 토큰을 받는다.




# ✅ 찜 조회
### 요청
```
'GET' '/api/wish?page=0&size=1&sort=string' 
  -H 'accept: */*' \
  -H 'Authorization: eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMTM5NjQxMywiZXhwIjoxNzMxMzk3MDEzfQ.TAPVq2fegXhGXBJnL78tgWdhrS0YiI2kQF2BJVuWFk4'
```
+ Headers
   + `Authorization: ...` <br> 인증된 사용자만 접근할 수 있도록 JWT 토큰을 확인하는데, 이때 커스텀 헤더로 토큰을 받는다.


### 응답
```
{
  "_embedded": {
    "wishlistItemDtoList": [
      {
        "id": 112,
        "wishItemId": 26,
        "nameKor": "포차코 홀더",
        "price": 26000,
        "thumbnail": "https://storage.googleapis.com/java-board-bucket/2541fc9c-4596-4932-8cc7-d3cc3406690d"
      }
    ]
  },
  "_links": {
    "self": {
      "href": "http://localhost:8080/api/wish?page=0&size=1&sort=string,asc"
    }
  },
  "page": {
    "size": 1,
    "totalElements": 1,
    "totalPages": 1,
    "number": 0
  }
}
```
|path|Type|Description|
|------|---|---|
|id|Long|상품 ID|
|wishItemId|Long|찜 상품 ID|
|likeCount|int|해당 상품의 찜 등록 총 수|
|nameKor|String|상품명|
|price|int|가격|
|thumbnail|String|상품 대표이미지(썸네일)|

# ✅ 주문 요청
### 요청
```
'POST' '/api/orders' 
  -H 'accept: */*' \
  -H 'Authorization:  eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMTM5Nzg1OCwiZXhwIjoxNzMxMzk4NDU4fQ.Wgs8_Jieyg5TAxPWhDwEg3QkoxjuVfbdWaPHHTbDwyA' \
  -H 'Content-Type: application/json' \
  -d '{
  "id": 112
}'
```
|path|Type|Description|
|------|---|---|
|id|Long|상품 ID|

### 응답
```
HTTP 201 Created
```

# ✅ 판매 상품 조회
회원이 등록한 모든 상품에 대한 정보를 조회한다.
### 요청
```
'GET' '/api/sellers/sales?page=0&size=1&sort=string' 
  -H 'accept: */*' \
  -H 'Authorization:  eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMTM5Nzg1OCwiZXhwIjoxNzMxMzk4NDU4fQ.Wgs8_Jieyg5TAxPWhDwEg3QkoxjuVfbdWaPHHTbDwyA'
```

### 응답
```
{
  "_embedded": {
    "sellerItemDtoList": [
      {
        "id": 112,
        "saleItemId": 53,
        "nameKor": "포차코 홀더",
        "price": 26000,
        "createAt": "2024-11-07T16:23:51.868387",
        "likeCount": 0,
        "thumbnail": "https://storage.googleapis.com/java-board-bucket/2541fc9c-4596-4932-8cc7-d3cc3406690d",
        "buyerEmail": "haribo12@gmail.com",
        "status": "CONTACT_PENDING"
      }
    ]
  },
  "_links": {
    "first": {
      "href": "http://localhost:8080/api/sellers/sales?page=0&size=1&sort=string,asc"
    },
    "self": {
      "href": "http://localhost:8080/api/sellers/sales?page=0&size=1&sort=string,asc"
    },
    "next": {
      "href": "http://localhost:8080/api/sellers/sales?page=1&size=1&sort=string,asc"
    },
    "last": {
      "href": "http://localhost:8080/api/sellers/sales?page=16&size=1&sort=string,asc"
    }
  },
  "page": {
    "size": 1,
    "totalElements": 17,
    "totalPages": 17,
    "number": 0
  }
}
```
|path|Type|Description|
|------|---|---|
|id|Long|상품 ID|
|saleItemId|Long|주문 ID|
|nameKor|String|상품명|
|price|int|가격|
|thumbnail|String|상품 대표이미지(썸네일)|

# ✅ 주문 요청 조회
### 요청
```
'GET' '/api/orders?page=0&size=1&sort=string' 
  -H 'accept: */*' \
  -H 'Authorization:  eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMTM5Nzg1OCwiZXhwIjoxNzMxMzk4NDU4fQ.Wgs8_Jieyg5TAxPWhDwEg3QkoxjuVfbdWaPHHTbDwyA'
```

### 응답
```
{
  "_embedded": {
    "customerOrderDtoList": [
      {
        "id": 112,
        "saleItemId": 53,
        "nameKor": "포차코 홀더",
        "price": 26000,
        "thumbnail": "https://storage.googleapis.com/java-board-bucket/2541fc9c-4596-4932-8cc7-d3cc3406690d"
      }
    ]
  },
  "_links": {
    "self": {
      "href": "http://localhost:8080/api/orders?page=0&size=1&sort=string,asc"
    }
  },
  "page": {
    "size": 1,
    "totalElements": 1,
    "totalPages": 1,
    "number": 0
  }
}
```
|path|Type|Description|
|------|---|---|
|id|Long|상품 ID|
|saleItemId|Long|주문 ID|
|nameKor|String|상품명|
|price|int|가격|
|thumbnail|String|상품 대표이미지(썸네일)|


# ✅ 메시지 조회
### 요청
```
'GET' '/api/message' 
  -H 'accept: */*' \
  -H 'Authorization:  eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMTM5Nzg1OCwiZXhwIjoxNzMxMzk4NDU4fQ.Wgs8_Jieyg5TAxPWhDwEg3QkoxjuVfbdWaPHHTbDwyA'
```
## 응답: 구매자가 받는 메시지
구매 요청을 보낸 후, 주문 요청에 대한 응답 메시지를 확인할 수 있다.
```
[
  {
    "id": 67,
    "itemImg": "https://storage.googleapis.com/java-board-bucket/2541fc9c-4596-4932-8cc7-d3cc3406690d",
    "itemName": "포차코 홀더",
    "buyerNick": "haribo12",
    "message": "haribo12님, 포차코 홀더의 주문이 완료되었습니다. 감사합니다!",
    "userEmail": "haribo12@gmail.com"
  }
  ...
]
```
|path|Type|Description|
|------|---|---|
|id|Long|상품 ID|
|itemImg|String|상품 대표이미지(썸네일)|
|itemName|String|상품명|
|buyerNick|String|구매자 닉네임|
|message|String|메시지 본문|
|userEmail|String|현재 로그인한 회원의 이메일|

## 응답: 판매자가 받는 메시지
판매자가 주문요청을 받았을 때, 받은 주문 메시지를 조회할 수 있다.
```
[
  {
    "id": 68,
    "itemImg": "https://storage.googleapis.com/java-board-bucket/2541fc9c-4596-4932-8cc7-d3cc3406690d",
    "itemName": "포차코 홀더",
    "buyerNick": "new-keria",
    "message": "new-keria님이 포차코 홀더 상품을 주문하였습니다.",
    "userEmail": "haribo12@gmail.com"
  },
  {
    "id": 70,
    "itemImg": "https://storage.googleapis.com/java-board-bucket/9a462866-cc45-4811-bff9-d98e22eae554",
    "itemName": "포차코 홀더",
    "buyerNick": "haruki",
    "message": "haruki님이 포차코 홀더 상품을 주문하였습니다.",
    "userEmail": "haribo12@gmail.com"
  }
]
```
|path|Type|Description|
|------|---|---|
|id|Long|상품 ID|
|itemImg|String|상품 대표이미지(썸네일)|
|itemName|String|상품명|
|buyerNick|String|구매자 닉네임|
|message|String|메시지 본문|
|userEmail|String|현재 로그인한 회원의 이메일|

# ✅ 메시지 삭제
### 요청
```
'DELETE' '/api/message/70' 
  -H 'accept: */*' \
  -H 'Authorization:  eyJhbGciOiJIUzI1NiJ9.eyJ0eXBlIjoiQXV0aG9yaXphdGlvbiIsInVzZXJuYW1lIjoiaGFyaWJvMTJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTczMTM5OTUxMiwiZXhwIjoxNzMxNDAwMTEyfQ.Dy2qAk-vSdxEB_AYs9oEO_EYhyLkhXX8Tm3lxbjp0Ro'
```
+ Parameter
   + id는 메시지 ID로, '/api/message/70'에서 id=70이다.
+ Headers
   + `Authorization: ...` <br> 인증된 사용자만 접근할 수 있도록 JWT 토큰을 확인하는데, 이때 커스텀 헤더로 토큰을 받는다.

### 응답
```
HTTP 200 OK
```
