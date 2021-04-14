

|메소드|경로|뷰|요청 사항|
|------|---|---|---|
|POST|/user/signin|로그인||


## ↗️ Request Header

```JSON
{
    "Content-Type":"application/json"
}
```
## ↗️ Request Body

```JSON
{
    "uuid":"39048634"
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
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJVc2VySWR4IjoxMCwiaWF0IjoxNjE4MzkxMTE3LCJleHAiOjE2MTk2MDA3MTcsImlzcyI6Im5hbHVsIn0.NVIfCmmJiwkDbOynITpQM7j5ezgUEjkjI7srdJU0Bs8",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJVc2VySWR4IjoxMCwiaWF0IjoxNjE4MzkxMTE3LCJleHAiOjE2MTk2MDA3MTcsImlzcyI6Im5hbHVsIn0.NVIfCmmJiwkDbOynITpQM7j5ezgUEjkjI7srdJU0Bs8"
    }
}
```
|데이터|타입|설명|
|------|---|---|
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

* 회원이 아닐 경우 -> 회원가입 먼저 해주세요
```JSON
{
    "status": 400,
    "success": false,
    "message": "회원이 아닙니다."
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


