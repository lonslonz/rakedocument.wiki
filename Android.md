# Download

[download](Rake manual#wiki-download) : 
* [rake-0.5.0-client-0.1.2](https://github.com/lonslonz/mixpanel-android/raw/5c2694275557664fd20e9b89418641cdad7f6116/release/jar/MixpanelAPI17-3.3.0.1-rake-0.5.0-client-0.1.2.jar) (latest)
* [rake-0.4.1-client-0.1.0](https://github.com/lonslonz/mixpanel-android/blob/master/release/jar/MixpanelAPI17-3.3.0.1-rake-0.4.1-client-0.1.0.jar)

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
        
                MixpanelAPI mixpanel;
                MixpanelAPI.setDebug(true);  // debug 메시지를 출력함. default : false, 개발 기간에만 사용
                mixpanel = MixpanelAPI.getInstance(this, token, useDevServer);  // mixpanel 인스턴스를 만든다.
            }
* **useDevServer를 개발서버에서는 true로 쓰다가 실서버에서는 false로 바꿔줘야 한다.** 

### 페이지 전환이나 button 클릭 시에 로그를 쌓기 
* 로그를 쌓는 것은 `track()`함수를 호출하면 된다. 
* 예를 들어, 페이지 전환이라면 `onStart()` 정도의 event에서 track 함수를 호출하면 된다. 버튼 클릭에 로그를 쌓고 싶다면 `onClick()` event에서 `track()`함수를 호출한다. 
* 아래와 같이 간단히 호출하면 자동으로 정보를 수집해서 로그를 쌓는다. 

        @Override
        public void onStart() 
            super.onStart();
            mixpanel.track("firstPage",null);
        }

        public void onClick(View v) {
            mixpanel.track("myButtonClicked",null);
        }
* 만약 추가 정보를 로그에 남기고 싶다면 `track()`에 인자를 주면 된다. 인자는 json 형태로 구성된다. 

        JSONObject jsonObj = new JSONObject();
         
        jsonObj.put("userId", "junghyun");
        jsonObj.put("purchaseId", "a01jdksa904812df");
        jsonObj.put("price", 300000);
        
        mixpanel.track("[yourEventName]", jsonObj);

### 쌓인 로그를 서버에 보내기
* 로그를 쌓는 것과 로그를 서버에 보내는 것은 다르다. `track()`은 로그를 앱에 쌓고, `flush()`는 쌓은 로그를 서버에 보낸다.
* 쌓은 로그는 압축해서 전송된다. 따라서 여러 개의 로그를 한번에 서버에 보내는 것이 바람직하다. 이때 `flush()`를 호출하면 된다. 
* 디폴트로는 1분에 한번 쌓인 로그를 전송한다.
* 보통은 activity의 `onDestroy()`에서 `flush()`를 호출한다.

        @Override
        public void onDestroy() {
            mixpanel.flush();
            super.onDestroy();
        } 

# 예제

* mixpanel 예제이므로 init 하는 부분이 약간 바뀐 것을 감안해야 한다. 
[간단한 예제](https://github.com/lonslonz/mixpanel-android/blob/master/demo/Hello%20Mixpanel/src/com/mixpanel/android/hellomixpanel/HelloMixpanel.java)
