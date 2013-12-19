
# Download

download : [rake-0.4.1.zip](https://github.com/lonslonz/mixpanel-iphone/archive/master.zip)

# 설치
* 다운받은 압축 파일을 푼다. 
* Mixpanel 폴더를 프로젝트에 drag & drop 한다. 그림과 같이 "Copy items into destination Group's folder"를 체크해서 복사한다.

![drop](https://raw.github.com/mixpanel/mixpanel-iphone/master/Docs/Images/copy.png)

* Targets > Build Phases > Link binary with libraries 에서 아래 framework를 추가한다.
  * Foundation.framework
  * UIKit.framework
  * SystemConfiguration.framework
  * CoreTelephony.framework
  * AdSupport.framework

# 코드 넣기
### 최초 초기화 하기 
* application launch가 끝난 이후 초기화를 수행한다.

#define MIXPANEL_TOKEN @"9e9b36b3ec8bdce6de5d4b591b7fb6ff731d04e" // 서비스에 할당 된 토큰을 사용한다.
#define MIXPANLE_USE_DEVSERVER true     // 테스트용 개발서버를 사용하기 위해선 true로 세팅한다. 배포시에는 반드시 false로 세팅한다.
  
        - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
        {
            self.window = [[[UIWindow alloc] initWithFrame:[[UIScreen mainScreen] bounds]] autorelease];
            self.mixpanel = [Mixpanel sharedInstanceWithToken:MIXPANEL_TOKEN andUseDevServer:MIXPANLE_USE_DEVSERVER];   // initialize
         
         
            self.viewController = [[[ViewController alloc] initWithNibName:@"ViewController" bundle:nil] autorelease];
            self.window.rootViewController = self.viewController;
            [self.window makeKeyAndVisible];
         
         
            [[UIApplication sharedApplication] registerForRemoteNotificationTypes:(UIRemoteNotificationTypeBadge | UIRemoteNotificationTypeSound | UIRemoteNotificationTypeAlert)];
        
        return YES;
        }

        @Override
	public void onCreate(Bundle savedInstanceState) {
            final static String token = "9e9b36b3ec8bdce6de5d4b591b7fb6ff731d04e";    // 서비스별로 할당 된 토큰을 사용한다.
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
