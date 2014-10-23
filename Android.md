# Download

[download 페이지](Rake manual#wiki-download)

# 설치
* 프로젝트에 다운받은 jar 파일을 link 한다. 
* http 가능하도록 AndroidManifest.xml에 인터넷 권한을 추가한다.  
    
        <uses-permission android:name="android.permission.INTERNET" />
        
        //WiFi여부를 체크하고 싶으면 "ACCESS_NETWORK_STATE" 퍼미션도 추가
        <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>

# 코드 넣기
### 최초 초기화 하기 
* 다음의 코드와 같이 Activity의 onCreate에서 instance를 초기화 한다.

            @Override
            public void onCreate(Bundle savedInstanceState) {
                final static String token = "YOUR_TOKEN";    // 서비스별로 할당 된 토큰을 사용한다.
                final static Boolean useDevServer = true;   //  테스트용 개발 서버를 사용할 경우 true로 설정한다. 실 배포시에는 반드시 false로 설정.
        
                RakeAPI rake;
                RakeAPI.setDebug(true);  // debug 메시지를 출력함. default : false, 개발 기간에만 사용
                rake = RakeAPI.getInstance(this, token, useDevServer);  // mixpanel 인스턴스를 만든다.
            }
* **useDevServer를 개발서버에서는 true로 쓰다가 실서버에서는 false로 바꿔줘야 한다.** 

### 페이지 전환이나 button 클릭 시에 로그를 쌓기 
* 로그를 쌓는 것은 `track()`함수를 호출하면 된다. 
* 예를 들어, 페이지 전환이라면 `onStart()` 정도의 event에서 track 함수를 호출하면 된다. 버튼 클릭에 로그를 쌓고 싶다면 `onClick()` event에서 `track()`함수를 호출한다. 
* 아래와 같이 간단히 호출하면 자동으로 정보를 수집해서 로그를 쌓는다. 

        @Override
        public void onStart() 
            super.onStart();
            JSONObject obj = new JSONObject();
            obj.put("currentPage", "My Page");
            rake.track(obj);
        }

        public void onClick(View v) {
            JSONObject obj = new JSONObject();
            obj.put("action", "ClickButton");
            rake.track(obj);
        }
* SKP 로그 포맷이 정의될 경우 포맷의 모든 key는 json object의 key, value로 정의되어 `track()`의 인자로 전달되어야 한다. 

        JSONObject jsonObj = new JSONObject();
         
        jsonObj.put("userId", "junghyun");
        jsonObj.put("purchaseId", "a01jdksa904812df");
        jsonObj.put("currentPage", "My Page");
        
        rake.track(jsonObj);

### 쌓인 로그를 서버에 보내기
* 로그를 쌓는 것과 로그를 서버에 보내는 것은 다르다. `track()`은 로그를 앱 내부(SQLite)에 쌓고, `flush()`는 쌓은 로그를 서버에 보낸다.
* 쌓은 로그는 압축해서 전송된다. 따라서 여러 개의 로그를 한번에 서버에 보내는 것이 바람직하다. 이때 `flush()`를 호출하면 된다. 
* 디폴트로는 1분에 한번 쌓인 로그를 전송한다. (setFlushInterval() 함수를 통해 설정 가능하다.)
* 보통은 activity의 `onDestroy()`에서 `flush()`를 호출한다.
* flush() 함수는 반드시 코드에 포함되어야 하며, 보통은 앱 종료시 혹은 activity가 stop 될 때 들어갈 수 있으며, 만약 타겟팅 등 실시간 이슈여부에 따라서 track() 바로 뒤에 호출되는 경우도 있을 수 있다. 

        @Override
        public void onDestroy() {
            rake.flush();
            super.onDestroy();
        } 

### 반복되는 필드를 한번만 등록하기

        JSONObject jsonObj = new JSONObject();
        jsonObj.put("userId", "junghyun");
        
        rake.registerSuperProperties(jsonObj); // 항상 모든 로그에 자동으로 추가된다. 

        JSONObject jsonObj2 = new JSONObject();
        jsonObj2.put("purchaseId", "a01jdksa904812df");
        jsonObj2.put("currentPage", "My Page");
        rake.track(jsonObj2);  // track()함수 호출시 jsonObj1과 jsonObj2가 로그에 남는다. 

### 자체 서버 사용을 위해 Rake서버 주소 변경하기
   * Rake 서버 기본 값은 [https://pg.rake.skplanet.com:8443/log(개발)](http://www.google.com), [https://rake.skplanet.com:8443/log(라이브)](http://www.google.com)

        RakeAPI rake = RakeAPI.getInstance(this, token, useDevServer);
        rake.setRakeServer(getApplicationContext(), "https://RAKE_SERVER_URL:PORT/log");

# Sentinel과 함께 사용하기

* 본 내용 중 로그를 json으로 작성하는 부분에서 sentinel library가 사용된다.
  * [Sentinel wiki](http://wiki.skplanet.co.kr/display/DIT/Sentinel-Shuttle)

# 예제

* mixpanel 예제이므로 init 하는 부분이 약간 바뀐 것을 감안해야 한다. 
[간단한 예제](https://github.com/lonslonz/mixpanel-android/blob/master/demo/Hello%20Mixpanel/src/com/mixpanel/android/hellomixpanel/HelloMixpanel.java)

# API
* `RakeAPI::track(JSONObject properties)`
  * properties : 데이터를 json 형태로 입력한다. SKP의 경우 로그 포맷에 정의된 key와 value를 넣어주면 된다. 

* `RakeAPI::registerSuperProperties(JSONObject properties)`
  * properties : 데이터를 json 형태로 입력한다. super properties 로 입력된 데이터는 모든 로그에 유지된다.

* `RakeAPI::registerSuperPropertiesOnce(JSONObject properties)`
  * properties : 데이터를 json 형태로 입력한다. super properties 로 입력된 데이터는 모든 로그에 유지된다. 같은 키로 설정된 값이 이미 존재한다면, 새로 입력한 키는 무시되고 이전 값이 유지된다.

* `RakeAPI::unregisterSuperProperties(String propertyName)`
  * propertyName : propertyName에 해당하는 super property를 삭제 한다.

* `RakeAPI::flush()`
  * 로그를 서버에 전송 한다.

* `RakeAPI::setFlushInterval(Context context, long milliseconds)`
  * milli-seconds 단위로 flush 주기를 설정한다.

* `RakeAPI::setRakeServer(Context context, String server)`
  * rake 서버 주소를 설정한다. 