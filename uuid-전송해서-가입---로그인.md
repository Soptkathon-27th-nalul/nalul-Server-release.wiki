

|메소드|경로|뷰|요청 사항|
|------|---|---|---|
|POST|/user|로그인||


## ↗️ Request Header

```JSON
{
    "Content-Type":"application/json",
}
```
## ↗️ Request Body

```JSON
{
    "uuid":"39048634",
}
```

***


## ↘️ Response


### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "로그인 성공",
    "data": {
        "isMember": 1,
        "accessToken": "adgjyweotih",
        "refreshToken": "rhwhqawtasd"
    }
}
```
```JSON
{
    "status": 200,
    "success": true,
    "message": "회원가입 성공",
    "data": {
        "isMember": 0,
        "accessToken": "adgjyweotih",
        "refreshToken": "rhwhqawtasd"
    }
}
```
|데이터|타입|설명|
|------|---|---|
|isMember|INTEGER|1이면 로그인, 0이면 회원가입(약관 API 받기)|
|accessToken|STRING|이제 이 아이를 들고다니며 header jwt에 넣어서 request를 보내주세요|
|refreshToken|STRING||




### ❌ Fail
* 토큰 만료
```JSON
{
    "status": 401,
    "success": false,
    "message": "토큰 값이 만료되었습니다."
}
```

* 서버 에러

```JSON
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```


