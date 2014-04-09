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


# 예제

보안 이슈로 jsonp를 통한 api 호출은 제공하지 않는다. 따라서 만약 javascript 단에서 사용하려면 먼저 로컬 서버의 api를 호출한 후, 서블릿에서 Rake 서버의 api를 호출하는 식으로 작업되어야 한다.

* 웹 ui(javascript) => 로컬 톰캣 서버의 api 호출 => 로컬 톰캣 서버의 서블릿에서 rake 서버의 api 호출

웹 ui에서 로컬 톰캣 서버의 api를 호출한 후 서블릿에서 rake 서버의 api를 호출하는 예제는 다음과 같다. 이 예제는 자바로 구현되며 apache HttpClient를 사용한다. 

### 예제 다운로드

* [AccessTokenApi.java](https://raw.githubusercontent.com/lonslonz/rakedocument/master/sample/api/AccessTokenApi.java)
* [UserApi.java](https://github.com/lonslonz/rakedocument/blob/master/sample/api/UserApi.java)
* [HttpSessionRequest.java] (https://github.com/lonslonz/rakedocument/blob/master/sample/api/HttpSessionRequest.java)

### 로그인  

본 예제에서는 user id, password, token을 저장하는 user 클래스를 만들었다. 이 클래스는 최종적으로 json 형태로 rake 서버에 전달되어야 한다. 여기는 클래스를 만들고 나중에 json으로 변환하는 방법을 사용하였다. 

         User user = new User();
         user.setUserId("test");
         user.setPassword("test");

UserApi 클래스의 login, logout 함수가 rake 서버에 login, logout을 수행한다. 

         UserApi check = new UserApi(user);
             check.status();
             check.login();
             check.status();
             check.logout();
             check.status();
             userApi.close();

UserApi 클래스는 실제 다음과 같이 구현해 볼 수 있다. 단순히 http request를 rake 서버에 날려 결과를 받는다. 각 http request는 한 session으로 연결되어야 한다. 아래 서버 주소는 rake의 서버 주소로 변경되어야 한다. 

         private HttpSessionRequest hsr;
         public void status() throws Exception {
             String result = hsr.executeGet("http://localhost:8000/log/user/status?userId=test");
             logger.info(result);
         }
    
         public void login() throws Exception {
             ObjectMapper mapper = new ObjectMapper();
             String content = mapper.writeValueAsString(user);
             String result = hsr.executePost("http://localhost:8000/log/user/login", content, "application/json");
             logger.info(result);
         }
        public void logout() throws Exception {
            ObjectMapper mapper = new ObjectMapper();
            String content = mapper.writeValueAsString(user);
            String result = hsr.executePost("http://localhost:8000/log/user/logout", content, "application/json");
            logger.info(result);
        }

위의 HttpSessionRequest 클래스는 apache HttpClient를 활용하여 세션을 유지하면서 http 요청을 rake 서버에 날린다. 

### 토큰 생성 및 검색

토큰을 생성, 검색하는 것은 login과 동일한 순서, 방법으로 진행하되 로그인 후 토큰을 생성하는 api를 호출하면 된다. 
본 예제에서는 다음과 같이 User, AccessToken 클래스를 만들었다. 나중에 이러한 클래스는 json으로 변환되어 서버에 전달되어야 한다. 

            User user = new User();
            user.setUserId("test");
            user.setPassword("test");
            
token을 얻기 위해서는 user id와 appender를 지정해야 하는데, appender는 user id와 동일하게 주면 무난하다.

            AccessToken at = new AccessToken();
            at.setUserId(user.getUserId());
            at.setAppender(user.getUserId());

AccessTokenApi 클래스는 토큰을 생성하기위해 http request를 날리는 클래스이다. 
다음과 같이 login, token create 혹은 token get, logout을 순차적으로 수행하여 생성 혹은 검색할 수 있다. 

            AccessTokenApi tokenApi = new AccessTokenApi(at);
            UserApi userApi = new UserApi(tokenApi.getHsr(), user);
            
            userApi.status();
            userApi.login();
            
            tokenApi.create();
            tokenApi.show("test");
            
            userApi.logout();
            userApi.status();
            tokenApi.close();

AccessTokenApi의 생성, 검색 함수는 다음과 같이 json 형태로 데이터를 만들어 rake 서버에 http로 request한다. 

        public void create() throws Exception {
            ObjectMapper mapper = new ObjectMapper();
            String content = mapper.writeValueAsString(token);
            String result = hsr.executePost("http://localhost:8000/log/token/create", content, "application/json");
            logger.info(result);
        }
        public void show(String userId) throws Exception {
            String result = hsr.executeGet("http://localhost:8000/log/token/show?userId=" + userId);
            logger.info(result);
        }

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
                    "token": "********",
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
                "token": "********",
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