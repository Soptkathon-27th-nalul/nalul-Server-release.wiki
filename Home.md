
<br>

### BaseURL: http://3.36.215.151:3000
<br>

***
< 1차 배포 목록 >
<br>
uuid 전송해서 가입 / 로그인
<br>
약관 동의


**채팅**
| 뷰 | Method | 기능 | URL |
| ----- | ---- | ---- | ---- |
| Splash | POST | [uuid 전송해서 가입 / 로그인](https://github.com/Soptkathon-27th-nalul/nalul-Server-release/wiki/uuid-%EC%A0%84%EC%86%A1%ED%95%B4%EC%84%9C-%EA%B0%80%EC%9E%85---%EB%A1%9C%EA%B7%B8%EC%9D%B8) | /user| 
| Splash | PUT | [약관 동의](https://github.com/Soptkathon-27th-nalul/nalul-Server-release/wiki/%EC%95%BD%EA%B4%80-%EB%8F%99%EC%9D%98) | /agreement| 
| Main | GET | [9개 셔플 사진 받기](https://github.com/Soptkathon-27th-nalul/nalul-Server-release/wiki/9%EA%B0%9C-%EC%85%94%ED%94%8C-%EC%82%AC%EC%A7%84-%EB%B0%9B%EA%B8%B0) | /main| 
| Album | GET | [부위 전체 게시물 받기](https://github.com/Soptkathon-27th-nalul/nalul-Server-release/wiki/%EB%B6%80%EC%9C%84-%EC%A0%84%EC%B2%B4-%EA%B2%8C%EC%8B%9C%EB%AC%BC-%EB%B0%9B%EA%B8%B0) | /album/:category| 
| Post | GET | [새 게시글 질문 받기](https://github.com/Soptkathon-27th-nalul/nalul-Server-release/wiki/%EC%83%88-%EA%B2%8C%EC%8B%9C%EA%B8%80-%EC%A7%88%EB%AC%B8-%EB%B0%9B%EA%B8%B0) | /post/:category | 
| Post | POST | [새 게시글 작성하기](https://github.com/Soptkathon-27th-nalul/nalul-Server-release/wiki/%EC%83%88-%EA%B2%8C%EC%8B%9C%EA%B8%80-%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0) | /post/:QuestionIdx | 
| Album | DELETE | [해당 게시글 삭제하기](https://github.com/Soptkathon-27th-nalul/nalul-Server-release/wiki/%ED%95%B4%EB%8B%B9-%EA%B2%8C%EC%8B%9C%EA%B8%80-%EC%82%AD%EC%A0%9C%ED%95%98%EA%B8%B0) | /album/:PostIdx| 

