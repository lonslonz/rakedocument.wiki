# 대상 

web, mobile web에 적용된다.

# 최종 버전

* 자바스크립트 버전을 반드시 아래 스크립트의 var rakeJSVersion=""; 부분에 기술해 주어야 함. 
* 현재 최종버전 : <B>1.2</B>

# 코드넣기

### 모든 페이지에 한블럭 넣기

* 페이지의 아래쪽에 아래 스크립트를 추가한다.
* 이 스크립트를 모든 페이지에 넣는 것으로 각 페이지의 정보가 페이지 로드시에 자동으로 수집, 전달된다. 
* YOUR_TOKEN 부근에 발급한 토큰을 넣어주면 된다. 
* 아래와 같이 스크립트를 넣으면 페이지 로드시에 한번 로그가 서버에 전달된다. 
* SKP의 경우 `track` 함수에는 로그포맷에 정의된 키 항목들을 입력하면 된다. 
* Rake javascript의 버전을 반드시 입력해 주어야 함. 

        <!-- start Mixpanel -->
        <script type="text/javascript">
        var isDev = true; // 개발 시 사용, 실 환경 배포시 false로 변경
        var token = "YOUR_TOKEN";   // 토큰 입력
        var rakeJSVersion = "1.2";  // rake version을 반드시 입력
        (function(e,b){var versionConnector=rakeJSVersion==""?"":"-"; if(!b.__SV){var a,f,i,g;window.mixpanel=b;a=e.createElement("script");a.type="text/javascript";a.async=!0;if(isDev){a.src='https://pg.rake.skplanet.com:8443/log/resources/js/rake-skp.test'+versionConnector+rakeJSVersion+'.min.js';}else{a.src='https://rake.skplanet.com:8443/log/resources/js/rake-skp'+versionConnector+rakeJSVersion+'.min.js';};f=e.getElementsByTagName("script")[0];f.parentNode.insertBefore(a,f);b._i=[];b.init=function(a,e,d){function f(b,h){var a=h.split(".");2==a.length&&(b=b[a[0]],h=a[1]);b[h]=function(){b.push([h].concat(Array.prototype.slice.call(arguments,0)))}}var c=b;"undefined"!==typeof d?c=b[d]=[]:d="mixpanel";c.people=c.people||[];c.toString=function(b){var a="mixpanel";"mixpanel"!==d&&(a+="."+d);b||(a+=" (stub)");return a};c.people.toString=function(){return c.toString(1)+".people (stub)"};i="disable track track_pageview track_links track_forms register register_once alias unregister identify name_tag set_config people.set people.set_once people.increment people.append people.track_charge people.clear_charges people.delete_user".split(" ");for(g=0;g<i.length;g++)f(c,i[g]);b._i.push([a,e,d])};b.__SV=1.2}})(document,window.mixpanel||[]);mixpanel.init(token);
        mixpanel.track("",{ 'currentPage': 'My Page', 'sessionId' : 'aaaaaaaa' }); // 로그 정의에 맞게 입력
        </script><!-- end Mixpanel -->

### `track()`을 사용하여 특정 이벤트에 로그 남기기 

* 페이지 view 마다 하나의 로그를 보내는 것은 위의 코드로 충분하나 추가적으로 버튼 클릭시, 배너 클릭시 로그를 남기고자 할 수 있다. 
* 이 때에는 해당 이벤트 발생시 아래와 같이 track을 호출한다.
* 데이터는 json 형식으로 남길 수 있다. SKP 로그 포맷대로 로그를 남길 경우, 인자에 미리 정의된 key, value를 json 형태로 남겨야 한다. 2개의 인자가 있는데 첫번째 인자는 사용되지 않으므로 ""으로 넘기면 된다. 2번째 인자에 json을 넣으면 된다.

        $("#buttonClick").click(function() {
            mixpanel.track(
                "",
                { 'currentPage': 'My Page',
                  'action' : 'buttonClick' }
            );
         });

### `track()`후에 페이지 리다이렉션을 해야할 때,

 * track() 후 페이지 리다이렉션이 바로 호출되면, 로그 전송을 마무리 짓기 전에 페이지가 바뀌기 때문에 로그 전송이 정상적으로 되지 않는다.
 * <strike>이를 피하기 위해 아래와 같이 track() 의 인자로 페이지 리다이렉션을 콜백함수로 넣어주어야 한다.</strike>
 * 이를 피하기 위해 track에 500ms 정도의 timeout을 건다.

        $('#test a').click(function(){
            setTimeout(function(){
                window.location.href = "http://stackoverflow.com";
            }, 500);
            mixpanel.track("",{
                "current_page":"current page name",
                "action_id":"click button ",
            });
        });


### track api

* `mixpanel.track(eventName, dataJson)`
  * eventName : 현재 사용되지 않음. ""을 입력. 
  * dataJson : 데이터를 json 형태로 입력한다. SKP의 경우 로그 포맷에 정의된 key와 value를 넣어주면 된다. 

# Sentinel과 함께 사용하기

* 본 내용 중 로그를 json으로 작성하는 부분에서 sentinel library가 사용된다.
  * [Sentinel wiki](http://wiki.skplanet.co.kr/display/DIT/Sentinel-Shuttle)