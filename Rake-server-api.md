# Server api란

* Rake 서버는 web ui 에서 가능한 기능의 일부를 api 형태로 제공한다.
* 이미 user id를 발급한 사용자만 사용가능하다. 
* SKP 내부 서버에 대해서만 제공된다. 
* jsonp는 보안 이슈로 제공하지 않는다. 

# 환경 

* 현재는 개발 서버에서만 제공된다.(개발용으로만 사용) 실환경은 준비 중이다. 
* Api는 서버 주소의 뒤에 각 api url을 붙여서 호출

* 개발 서버 주소
  * http://dev.rake.skplanet.com:8000/log/
* 실 서버 주소
  * 현재 일산 서버 준비 중

# 사용 방법

다음과 같은 순서로 api를 호출한다.
아래의 과정은 하나의 http session으로 이루어져야 한다. 예를 들어, Apache HttpClient를 사용한다면 session 기능을 활용해서 하나의 session으로 묶어야 한다. 

* 토큰 발급 
  * 로그인 (/user/login)
  * 토큰 생성 (/token/create)
  * 로그아웃 (/user/logout)

* 토큰 검색
  * 로그인 (/user/login)
  * 토큰 검색 (/token/show)
  * 로그아웃 (/user/logout)

# Api

### /token/show

Description
* 사용자의 token 을 검색
* 사용자가 login이 되어야 작동이 가능함.
* 사용자의 login과 token/show는 한 session으로 처리되어야 함. 
* login 후에는 반드시 logout 처리되어야 함
* login, logout은 호출하는 쪽과는 상관없이 rake로부터 정보를 얻어갈 때 필요한 사항임. (보안 이슈가 있음)

방식
* Http GET

Params
* userId

Returns (json)
* returnCode : 성공시 1, 실패시 -1
* results : token 정보가 list로 리턴

request 예제

        http://dev.rake.skplanet.com:8000/log/token/show?userId=test

return 예제

        {
            "returnCode": 1,
            "results": [
                {
                    "accessTokenId": 52,
                    "userId": "test",
                    "token": "2edb7048ef261d9251cd72d777b0d640988cf",
                    "appender": "mytoken"
                }
            ]
        }

### /token/create

Description
* 사용자의 token을 create
* 사용자 login이 필요하며, 작업 이후 logout이 필요
* token은 하나만 생성 가능하며, expire 되지 않음 (expire는 향후 upgrade)

방식
* Http POST

Params (json)
* userId : user id
* appender : 유저의 unique한 토큰 이름, 보통은 userId를 사용. 개발 서버일 경우 3개까지 가능하므로 이 경우에는 다른 이름을 부여해야 함. 

Returns (json)
* returnCode : 성공시 1, 실패시 -1
* results : token 정보 리턴

request 예제 

        http://dev.rake.skplanet.com:8000/log/token/create

        {
            "userId" : "test",
            "appender" : "mytoken"
        }

return 예제

        {
            "returnCode": 1,
            "results": {
                "accessTokenId": 52,
                "userId": "test",
                "token": "2edb7048ef261d9251cd72d777b0d640988cf",
                "appender": "mytoken"
            }
        }

### /user/login

Description
* 사용자 login

방식
* Http POST

Params (json)
* userId
* password

Returns (json)
* returnCode : 성공시 1, 실패시 -1

request 예제

        http://dev.rake.skplanet.com:8000/log/user/login

        {
            "userId" : "test",
            "password" : "******"
        }

return 예제

        {
            "returnCode": 1,
            "userId": "test",
            "time": "2014-03-24 18:35:17",
            "message": "login success."
        }

### /user/logout

Description
* 사용자 logout

방식
* Http POST

Params (json)
* userId

Returns (json)
* returnCode : 성공시 1, 실패시 -1

request 예제

        http://localhost:8000/log/user/logout

        {
            "userId" : "test"
        }

return 예제

        {
            "returnCode": 1,
            "userId": "test",
            "time": "2014-03-24 18:36:21",
            "message": "logout success."
        }

### /user/status

Description
* 사용자의 login, logout 상태 반환

방식
* Http GET

Params (json)
* userId

Returns (json)
* status : "live" 일때 login 상태, "dead"일때 logout 상태
* login : 사용자의 id를 리턴


request 예제

        http://dev.rake.skplanet.com:8000/log/user/status

return 예제

        {
            status: "dead"
            login: null
        }

        {
            status: "live"
            login: "test"
        }
