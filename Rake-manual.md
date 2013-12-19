# Rake란

* Rake는 앱이나 웹으로부터 직접 로그를 수집하는 수집 시스템이다.
* 앱이나 웹에 한 블럭의 코드를 넣는 것으로 쉽게 로그 수집이 가능하다.
* iOS, android, web, mobile web의 로그 수집을 지원한다.
* 내부적으로 클라이언트는 오픈 소스인 [mixpanel](https://github.com/mixpanel)을 이용하여 일부 기능을 수정, 추가하였으며, 서버는 자체 개발되었다.

![rake](http://www.fiskars.eu/var/fiskars_emea/storage/images/media/images/gardening-yardcare/lawn-care/rakes/135514-quikfit-gather-rake-alt2/2628434-1-eng-EU/135514-quikfit-gather-rake-alt2.jpg)

# 참고

skplanet 개발자라면 [위키 페이지](http://wiki.skplanet.co.kr/display/DIT/Rake+documentation)에서 더 상세한 내용을 참고할 수 있다. 

# 개발 환경과 실 환경

* Rake는 실 환경과 더불어 개발환경도 제공한다.
* 개발자가 개발환경에서 개발할 수 있도록 별개의 서버를 제공한다.
* 개발환경에서는 서버에 쌓이는 raw 데이터를 확인할 수 있다. 따라서 개발코드가 서버에 잘 도착하는 유효한 코드인지 확인이 가능하다. 
* 실서버에서는 개발자가 보안 관련 문제로 서버에 쌓인 raw 데이터를 확인할 수 없다.
* 개발 환경에서 개발하다가 실서버로의 전환할 때에는 다음의 사항을 수정함으로써 간단하게 전환할 수 있다.  
    * 프로그램상에서 flag를 수정 or 서버 url을 변경
    * 추가로 실 환경의 토큰을 새로 발급받아 적용해야 함
* 실환경에 쌓이는 데이터는 정식으로 통계처리를 위한 데이터로 간주되며, 개발환경 데이터는 버려진다.
  
# 서버 정보
* 개발 서버 : http://1.234.62.198:7100/log/ 
* 실 서버 : https://rake.skplanet.com:8443/log/

# Token 발급하기
### Token이란?
* Token이란 인증을 위해 발급되는 일련의 문자열이다.
* 앱, 웹 상에서는 문자열 그대로 복사해주면 된다.
* 개발 환경의 토큰과 실 환경의 토큰은 서로 구분되어 있다.
* 한 프로그램에서는 하나의 토큰만을 사용한다. 서로 다른 프로그램(앱)이라면 다른 토큰이 필요하다. 

### Token 발급
* 개발 환경 토큰은 다음의 url에서 발급 받을 수 있다. 
    * http://1.234.62.198:7100/log/ 
    * 개발 토큰은 3개까지 제한되어 있다. 
    * 관리자에 의해 id/password가 발급된 경우에만 사용이 가능하다. 
    * 로그인 id/password 발급은 **준비중**이다.
* 실 환경 토큰 발급 사이트는 **준비중**이다.
    * 실 토큰은 1개만 발급할 수 있다.

# 쉽게 따라하기
### [Anroid](Android)
### [iOS](iOS)
### [Javascript (web, mobile web)](javascript)
# 만든 사람

* [Jongmin Lee](https://github.com/lonslonz), SK Planet - server s/w engineer  
* [Junghyun Kim](https://github.com/izlley), SK Planet - client s/w engineer





  
  
ttt

> t
> 
> t
> t

* 1
* 2

1. 1
2. 3
3. 4


* my my.. my  
yyekjf
* test
test
* t

1.  This is a list item with two paragraphs. Lorem ipsum dolor  
    sit amet, consectetuer adipiscing elit. Aliquam hendrerit
    mi posuere lectus.
*   A list item with a code block:

        <code goes here>

This is [an example](http://example.com/ "Title") inline link.

[This link](http://example.net/) has no title attribute.

This is [an example][id] reference-style link.

[id]: http://example.com/  "Optional Title Here"

*single asterisks*

_single underscores_

**double asterisks**

__double underscores__

Use the `printf()` function.

``There is a literal backtick (`) here.``

![Alt text](/path/to/img.jpg)