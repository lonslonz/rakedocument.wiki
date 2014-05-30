# Tailer란

* Tailer는 서버에서 수집한 로그를 보여준다. 
* 개발자가 앱, 웹에 로그를 추가한 이후 로그가 서버에 잘 전달되었는지 확인할 수 있다. 
* 개발 환경에서만 제공된다. 
* 최근 7일의 데이터만 유지되며, 과거의 데이터는 저장되지 않는다. 

# 사용

* dev.rake.skplanet.com:8000/log 에 접속하여 로그인 한후, tailer 화면의 link를 클릭한다. 
* tailer를 사용할 때는 url 뒤에 token 정보를 붙여주어야 한다. 다음 url에서 YOUR_TOKEN 자리에 token을 붙여넣는다.

    http://dev.rake.skplanet.com:8000/log/tailer?token=YOUR_TOKEN

# Api

### /log/tailer 

* tailer는 기본적으로 최근 10분간의 데이터를 보여준다. 
* 추가 옵션을 주어 데이터의 범위와 조건을 정할 수 있다.

##### Method : GET
##### Parameters : 

* token(필수) : 발급받은 토큰
* deviceId(선택) : 기기의 id, deviceId에 해당하는 로그만 검색한다. 
* uniqueId(선택) : mdn, mbr, memberId 순으로 로그에 값이 있는 경우, 해당 로그만 검색한다. 
* ip(선택) : ip가 같은 로그만 결과에 포함된다.
* begin(선택) : 로그의 시작 시간(default : null) (format : 2014-01-01 13:13:13)
* end(선택) : 로그의 끝 시간(default : 현재) (format : 2014-01-01 14:13:13)
* duration(선택) : end 부터 몇분전의 데이터를 가져올 것인지를 결정한다. duration이 20이면 end부터 20분전 로그부터 검색한다. begin이 있으면 무시된다. (default : 10)
* limit(선택) : 결과 레코드 개수 (default : 1000)
* colsOrder(선택) : 화면에 표시되는 column의 순서를 정의. 여기에 기술된 column이 앞부분으로 이동함
* grep(선택) : 한 레코드에 대해 만약 string이 포함되어 있으면 레코드를 표시, 그렇지 않으면 표시하지 않음. 한 레코드의 모든 문자열에 대해 적용됨. 즉, 어떤 필드라도 해당 문자열이 있으면 grep에 적용됨. (eg.) grep=Chrome : 모든 Chorme 문자열이 들어간 레코드를 표시

##### Examples
내 기기의 로그만 검색한다.

    http://dev.rake.skplanet.com:8000/log/tailer?token=YOUR_TOKEN&deviceId=YOUR_DEVICE_ID
    
내 기기의 ip에서 남긴 로그만 검색한다. 

    http://dev.rake.skplanet.com:8000/log/tailer?token=YOUR_TOKEN&ip=YOUR_IP

30분전로그부터 현재까지 검색한다.

    http://dev.rake.skplanet.com:8000/log/tailer?token=YOUR_TOKEN&duration=30

base_time, ip를 앞부분으로 옮기고 싶다. 

    http://dev.rake.skplanet.com:8000/log/tailer?token=YOUR_TOKEN&duration=30&colsOrder=base_time,ip

특정 session id 만 filter하여 보고 싶다. 

    http://dev.rake.skplanet.com:8000/log/tailer?token=YOUR_TOKEN&grep=YOUR_SESSION_ID




