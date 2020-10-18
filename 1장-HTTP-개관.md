## 1. HTTP: 인터넷의 멀티미디어 배달부
HTTP는 전 세계의 웹 서버로부터 수십 억 개의 JPEG 이미지, HTML 페이지, 텍스트 파일, 동영상 등을 빠르고, 간편하고, 정확하게 사람들의 PC에 설치된 웹 브라우저로 옮겨준다. HTTP는 신뢰성 있는 데이터 전송 프로토콜을 사용하기 때문에, 데이터가 지구 반대편에서 오더라도 전송 중 손상되거나 꼬이지 않음을 보장한다. 이 덕분에 사용자는 인터넷에서 얻은 정보가 손상된 게 아닌지 염려하지 않아도 된다.

## 2. 웹 클라이언트와 서버
웹 콘텐츠는 웹 서버에 존재한다. 웹 서버는 HTTP 프로토콜로 의사소통하기 때문에 보통 HTTP 서버라고 불린다. 이들 웹 서버는 인터넷의 데이터를 저장하고, HTTP 클라이언트가 요청한 데이터를 제공한다. 그림 1-1에 그려진 대로, 클라이언트는 서버에게 HTTP 요청을 보내고 서버는 요청된 데이터를 HTTP 응답으로 돌려준다. HTTP 클라이언트와 HTTP 서버는 월드 와이드 웹의 기본 요소다.

![web clients and servers](https://user-images.githubusercontent.com/41356074/96327434-7596cd00-1074-11eb-8ec1-bd99559bb39e.jpg)

가장 흔한 클라이언트는 microsoft internet explorer나 google chrome 같은 웹 브라우저다. 웹 브라우저는 서버에게 HTTP 객체를 요청하고 사용자의 화면에 보여준다.

예를 들어 "http://www.oreilly.com/index.html" 페이지를 열어볼 때, 웹 브라우저는 HTTP 요청을 www.oreilly.com 서버로 보낸다. 서버는 요청 받은 객체(이 경우 "/index.html")를 찾고, 성공했다면 그것의 타입, 길이 등의 정보와 함께 HTTP 응답에 실어서 클라이언트에게 보낸다. 

## 3. 리소스
웹 서버는 웹 리소스를 관리하고 제공한다. 웹 리소스는 웹 콘텐츠의 원천이다. 가장 단순한 웹 리소스는 웹 서버 파일 시스템의 static file이다. static file은 텍스트 파일, HTML 파일, microsoft word 파일, JPEG 이미지 파일 등 모든 종류의 파일을 포함한다. 

그러나 리소스는 반드시 static file이어야 할 필요는 없다. 리소스는 요청에 따라 콘텐츠를 생성하는 프로그램이 될 수도 있다. 이들 dynamic 콘텐츠 리소스는 사용자가 누구인지, 어떤 정보를 요청했는지, 몇 시인 지에 따라 다른 콘텐츠를 생성한다. 또 카메라에서 라이브 영상을 가져와 보여주거나, 주식 거래, 부동산 데이터베이스 검색, 온라인 쇼핑몰에서 선물 구입을 할 수 있게 해줄 수도 있다.

![a web resource is anything that provides web content](https://user-images.githubusercontent.com/41356074/96327807-f905ed80-1077-11eb-8a59-2c805b6480ed.jpg)

요약하자면, 어떤 종류의 콘텐츠 소스도 리소스가 될 수 있다. 예컨대 기업 판매 예측 스프레드시트 파일도, 지역 공공 도서관의 서가를 탐색하는 웹 게이트웨이도, 인터넷 검색엔진도 리소스이다.

### 3.1 미디어 타입
인터넷은 수천 가지 데이터 타입을 다루기 때문에, HTTP는 웹에서 전송되는 객체 각각에 신중하게 MIME 타입이라는 데이터 format label을 붙인다. MIME(Multipurpose Internet Mail Extensions)은 원래 각기 다른 전자메일 시스템 사이에서 메시지가 오갈 때 겪는 문제점을 해결하기 위해 설계되었다. MIME은 이메일에서 워낙 잘 동작했기 때문에, HTTP에서도 멀티미디어 콘텐츠를 기술하고 label을 붙이기 위해 채택되었다.

웹 서버는 모든 HTTP 객체 데이터에 MIME 타입을 붙인다. 웹 브라우저는 서버로부터 객체를 돌려받을 때, 다룰 수 있는 객체인지 MIME 타입을 통해 확인한다. 대부분의 웹 브라우저는 잘 알려진 객체 타입 수백 가지를 다룰 수 있다. 이미지 파일을 보여주고, HTML 파일을 분석하거나 formatting하고, 오디오 파일을 컴퓨터의 스피커를 통해 재생하고, 특별한 format의 파일을 다루기 위해 외부 플러그인 소프트웨어를 실행한다.

![MIME types are sent back with the data content](https://user-images.githubusercontent.com/41356074/96356171-e0eca780-1125-11eb-90c7-31f4c75def00.jpg)

MIME 타입은 '/'로 구분된 primary object 타입과 specific subtype으로 이루어진 문자열 label이다. 예를 들면 다음과 같다.

* HTML으로 작성된 텍스트 문서 - text/html
* plain ASCII로 작성된 텍스트 문서 - text/plain
* JPEG 이미지 - image/jpeg
* GIF 이미지 - image/gif

### 3.2 URI
웹 서버 리소스는 각자 이름을 갖고 있기 때문에, 클라이언트는 관심 있는 리소스를 지목할 수 있다. 서버 리소스 이름은 URI(uniform resource identifier)라고 불린다. URI는 인터넷의 우편물 주소 같은 것으로, 정보 리소스를 고유하게 식별하고 위치를 지정할 수 있다. 

그림 1-4는 ## 1. HTTP: 인터넷의 멀티미디어 배달부
HTTP는 전 세계의 웹 서버로부터 수십 억 개의 JPEG 이미지, HTML 페이지, 텍스트 파일, 동영상 등을 빠르고, 간편하고, 정확하게 사람들의 PC에 설치된 웹 브라우저로 옮겨준다. HTTP는 신뢰성 있는 데이터 전송 프로토콜을 사용하기 때문에, 데이터가 지구 반대편에서 오더라도 전송 중 손상되거나 꼬이지 않음을 보장한다. 이 덕분에 사용자는 인터넷에서 얻은 정보가 손상된 게 아닌지 염려하지 않아도 된다.

## 2. 웹 클라이언트와 서버
웹 콘텐츠는 웹 서버에 존재한다. 웹 서버는 HTTP 프로토콜로 의사소통하기 때문에 보통 HTTP 서버라고 불린다. 이들 웹 서버는 인터넷의 데이터를 저장하고, HTTP 클라이언트가 요청한 데이터를 제공한다. 그림 1-1에 그려진 대로, 클라이언트는 서버에게 HTTP 요청을 보내고 서버는 요청된 데이터를 HTTP 응답으로 돌려준다. HTTP 클라이언트와 HTTP 서버는 월드 와이드 웹의 기본 요소다.

![web clients and servers](https://user-images.githubusercontent.com/41356074/96327434-7596cd00-1074-11eb-8ec1-bd99559bb39e.jpg)

가장 흔한 클라이언트는 microsoft internet explorer나 google chrome 같은 웹 브라우저다. 웹 브라우저는 서버에게 HTTP 객체를 요청하고 사용자의 화면에 보여준다.

예를 들어 "http://www.oreilly.com/index.html" 페이지를 열어볼 때, 웹 브라우저는 HTTP 요청을 www.oreilly.com 서버로 보낸다. 서버는 요청 받은 객체(이 경우 "/index.html")를 찾고, 성공했다면 그것의 타입, 길이 등의 정보와 함께 HTTP 응답에 실어서 클라이언트에게 보낸다. 

## 3. 리소스
웹 서버는 웹 리소스를 관리하고 제공한다. 웹 리소스는 웹 콘텐츠의 원천이다. 가장 단순한 웹 리소스는 웹 서버 파일 시스템의 static file이다. static file은 텍스트 파일, HTML 파일, microsoft word 파일, JPEG 이미지 파일 등 모든 종류의 파일을 포함한다. 

그러나 리소스는 반드시 static file이어야 할 필요는 없다. 리소스는 요청에 따라 콘텐츠를 생성하는 프로그램이 될 수도 있다. 이들 dynamic 콘텐츠 리소스는 사용자가 누구인지, 어떤 정보를 요청했는지, 몇 시인 지에 따라 다른 콘텐츠를 생성한다. 또 카메라에서 라이브 영상을 가져와 보여주거나, 주식 거래, 부동산 데이터베이스 검색, 온라인 쇼핑몰에서 선물 구입을 할 수 있게 해줄 수도 있다.

![a web resource is anything that provides web content](https://user-images.githubusercontent.com/41356074/96327807-f905ed80-1077-11eb-8a59-2c805b6480ed.jpg)

요약하자면, 어떤 종류의 콘텐츠 소스도 리소스가 될 수 있다. 예컨대 기업 판매 예측 스프레드시트 파일도, 지역 공공 도서관의 서가를 탐색하는 웹 게이트웨이도, 인터넷 검색엔진도 리소스이다.

### 3.1 미디어 타입
인터넷은 수천 가지 데이터 타입을 다루기 때문에, HTTP는 웹에서 전송되는 객체 각각에 신중하게 MIME 타입이라는 데이터 format label을 붙인다. MIME(Multipurpose Internet Mail Extensions)은 원래 각기 다른 전자메일 시스템 사이에서 메시지가 오갈 때 겪는 문제점을 해결하기 위해 설계되었다. MIME은 이메일에서 워낙 잘 동작했기 때문에, HTTP에서도 멀티미디어 콘텐츠를 기술하고 label을 붙이기 위해 채택되었다.

웹 서버는 모든 HTTP 객체 데이터에 MIME 타입을 붙인다. 웹 브라우저는 서버로부터 객체를 돌려받을 때, 다룰 수 있는 객체인지 MIME 타입을 통해 확인한다. 대부분의 웹 브라우저는 잘 알려진 객체 타입 수백 가지를 다룰 수 있다. 이미지 파일을 보여주고, HTML 파일을 분석하거나 formatting하고, 오디오 파일을 컴퓨터의 스피커를 통해 재생하고, 특별한 format의 파일을 다루기 위해 외부 플러그인 소프트웨어를 실행한다.

![MIME types are sent back with the data content](https://user-images.githubusercontent.com/41356074/96356171-e0eca780-1125-11eb-90c7-31f4c75def00.jpg)

MIME 타입은 '/'로 구분된 primary object 타입과 specific subtype으로 이루어진 문자열 label이다. 예를 들면 다음과 같다.

* HTML으로 작성된 텍스트 문서 - text/html
* plain ASCII로 작성된 텍스트 문서 - text/plain
* JPEG 이미지 - image/jpeg
* GIF 이미지 - image/gif

### 3.2 URI
웹 서버 리소스는 각자 이름을 갖고 있기 때문에, 클라이언트는 관심 있는 리소스를 지목할 수 있다. 서버 리소스 이름은 URI(uniform resource identifier)라고 불린다. URI는 인터넷의 우편물 주소 같은 것으로, 정보 리소스를 고유하게 식별하고 위치를 지정할 수 있다. 

그림 1-4는 '죠의 컴퓨터 가게' 웹 서버에 있는 GIF 형식의 그림 리소스에 대한 URI가 HTTP 프로토콜에서 어떻게 해석되는지 보여준다. HTTP는 주어진 URI로 객체를 찾아온다. URI에는 두 가지가 있는데, URL과 URN이라는 것이다.

![URLs specify protocol, server, and local resource](https://user-images.githubusercontent.com/41356074/96356264-029a5e80-1127-11eb-84db-c25f78196a72.jpg)

### 3.3 URL
URL(uniform resource locator)은 리소스 identifier의 가장 흔한 형태다. URL은 특정 서버의 한 리소스에 대한 구체적인 위치를 서술한다. URL은 리소스가 정확히 어디에 있고 어떻게 접근할 수 있는지 분명히 알려준다. 그림 1-4는 어떻게 URL로 리소스의 정확한 위치와 접근 방법을 표현하는지 보여준다. 다음 표는 URL의 몇 가지 예다. 오늘날 대부분의 URI는 URL이다.

| URL | 설명 |
|------|-----------|
| http://www.oreilly.com/index.html | oreilly 출판사 홈페이지의 URL |
| http://www.yahoo.com/images/logo.gif | yahoo 웹 사이트 로고의 URL |
| http://www.joes-hardware.com/inventory-check.cgi?item=12345 | 물품 #12345의 재고가 있는지 확인하는 프로그램에 대한 URL |
| ftp://joe:tools4u@ftp.joes-hardware.com/locking-pliers.gif | 비밀번호로 보호되는 FTP를 통해 locking-pliers.gif 이미지 파일에 접근하는 URL |

### 3.4 URN
URI의 두 번째 종류는 URN(uniform resource name)이다. URN은 콘텐츠를 이루는 한 리소스에 대해, 그 리소스의 위치에 영향 받지 않는 유일한 이름 역할을 한다. 따라서 위치에 독립적인 URN은 리소스를 여기저기로 옮기더라도 문제 없이 동작한다. 리소스가 그 이름을 변하지 않게 유지하는 한, 여러 종류의 네트워크 접속 프로토콜로 접근해도 문제 없다. 

예를 들어, 다음의 URN은 인터넷 표준 문서 'RFC 2141'가 어디에 있거나 상관없이(심지어 여러 군데에 복사되었어도) 그것을 지칭하기 위해 사용할 수 있다. 

URN은 여전히 실험 중인 상태고 아직 널리 채택되지 않았다. 효율적인 동작을 위해 URN은 리소스 위치를 분석하기 위한 인프라 자원이 필요한데, 그러한 인프라가 부재하기에 URN 채택이 더 늦춰지고 있다. 

## 4. transaction
HTTP transaction은 클라이언트에서 서버로 보내는 요청 명령과 서버가 클라이언트에게 돌려주는 응답 결과로 구성되어 있다. 이 상호작용은 그림 1-5에서 묘사된 것과 같이 HTTP 메시지라고 불리는 정형화된 데이터 덩어리를 이용해 이뤄진다.

![HTTP transactions consist of request and response messages](https://user-images.githubusercontent.com/41356074/96356618-0c729080-112c-11eb-9c2f-ba1be4ae8e1e.jpg)

### 4.1 method
HTTP는 HTTP method라고 불리는 여러 가지 종류의 요청 명령을 지원한다. 모든 HTTP 요청 메시지는 한 개의 method를 갖는다. method는 서버에게 어떤 동작이 취해져야 하는지 말해준다.(웹페이지 가져오기, 게이트웨이 프로그램 실행하기, 파일 삭제하기 등) 다음의 표는 흔히 쓰이는 HTTP method 5개이다.

| HTTP method | 설명 |
|-------------|------|
| GET | 서버에서 클라이언트로 지정한 리소스를 보내라 |
| PUT | 클라이언트에서 서버로 보낸 데이터를 지정한 이름의 리소스로 저장하라 |
| DELETE | 지정한 리소스를 서버에서 삭제하라 |
| POST | 클라이언트 데이터를 서버 게이트웨이 어플리케이션으로 보내라 |
| HEAD | 지정한 리소스에 대한 응답에서, HTTP 헤더 부분만 보내라 |

### 4.2 상태 코드
모든 HTTP 응답 메시지는 상태 코드와 함께 반환된다. 상태 코드는 클라이언트에게 요청이 성공했는지 아니면 추가 조치가 필요한지 알려주는 세 자리 숫자다. 흔히 쓰이는 상태 코드는 다음과 같다.
| HTTP 상태 코드 | 설명 |
|----------------|------|
| 200 | 좋다. 문서가 바르게 반환되었다. |
| 302 | 다시 보내라. 다른 곳에 가서 리소스를 가져가라. |
| 404 | 없음. 리소스를 찾을 수 없다. |

HTTP는 각 숫자 상태 코드에 텍스트로 된 'reason phrase'도 함께 보낸다. 이 구문은 단지 설명 만을 위해서 포함된 것일 뿐 실제 응답 처리에는 숫자로 된 코드가 사용된다. HTTP 소프트웨어는 아래 열거된 상태 코드와 사유 구절을 모두 같은 것으로 취급한다.

* 200 OK
* 200 Document attached
* 200 Success
* 200 All's cool, dude

### 4.3 웹페이지는 여러 객체로 이루어질 수 있다.
어플리케이션은 보통 하나의 작업을 수행하기 위해 여러 HTTP transaction을 수행한다. 예를 들어, 웹 브라우저는 시각적으로 풍부한 웹페이지를 가져올 때 대량의 HTTP transaction을 수행한다. 페이지 layout을 서술하는 HTML 뼈대를 한 번의 transaction으로 가져온 뒤, 첨부된 이미지, 그래픽 조각, java applet 등을 가져오기 위해 추가로 HTTP transaction을 수행한다. 이 리소스들은 그림 1-6에 묘사된 것과 같이 다른 서버에 위치할 수도 있다. 이와 같이 '웹페이지'는 보통 하나의 리소스가 아닌 리소스의 모음이다.

![Composite web pages require seperate HTTP transactions for each embedded resource](https://user-images.githubusercontent.com/41356074/96356714-9cfda080-112d-11eb-9135-c849ed478faa.jpg)

## 5. Message
HTTP 메시지는 단순한 줄 단위의 문자열이다. 이진 형식이 아닌 일반 텍스트이기 때문에 사람이 읽고 쓰기 쉽다. 그림 1-7은 간단한 transaction에 대한 HTTP 메시지를 보여주고 있다.

![HTTP messages have a simple, line-oriented text structure](https://user-images.githubusercontent.com/41356074/96356773-4a70b400-112e-11eb-9a82-c250ba4a7c62.jpg)

웹 클라이언트에서 웹 서버로 보낸 HTTP 메시지를 요청 메시지라고 한다. 서버에서 클라이언트로 가는 메시지는 응답 메시지라고 부른다. 그 외에 다른 종류의 HTTP 메시지는 없다. HTTP 요청과 응답 메시지의 형식은 굉장히 비슷하다. HTTP 메시지는 다음의 세 부분으로 이뤄진다.

1. 시작 줄: 메시지의 첫 줄은 시작 줄로, 요청이라면 무엇을 해야 하는지, 응답이라면 무슨 일이 일어났는지 나타낸다.
2. 헤더: 시작 줄 다음에는 0개 이상의 헤더 field가 이어진다. 각 헤더 field는 쉬운 구문 분석을 위해 ':'으로 구분되어 있는 하나의 이름과 하나의 값으로 구성된다. 헤더 field를 추가하려면 한 줄을 더하기만 하면 된다. 헤더는 빈 줄로 끝난다.
3. 본문: 빈 줄 다음에는 어떤 종류의 데이터든 들어갈 수 있는 메시지 본문이 필요에 따라 올 수 있다. 요청의 본문은 웹 서버로 데이터를 실어 보내며, 응답의 본문은 클라이언트로 데이터를 반환한다. 문자열이면서 구조적인 시작 줄이나 헤더와 달리, 본문은 임의의 이진 데이터를 포함할 수 있다.(이미지, 비디오, 오디오 트랙, 응용 소프트웨어 등) 물론 본문은 텍스트도 포함할 수 있다.

### 5.1 간단한 메시지의 예
그림 1-8은 간단한 HTTP 메시지를 주고 받는 transaction을 보여주고 있다. 웹 브라우저는 리소스 http://www.joes-hardware.com/tools.html을 요청한다. 

그림 1-8에서, 웹 브라우저는 HTTP 요청 메시지를 보낸다. 요청 시작 줄에 GET method가 있고, 로컬 리소스는 /tools.html이다. HTTP 프로토콜 1.0 버전으로 요청을 보내고 있음도 표시되어 있다. 본문은 없는데, 서버에서 간단한 문서를 가져오는 데는 요청 데이터가 필요 없기 때문이다.

서버는 HTTP 응답 메시지를 돌려준다. 응답에는 HTTP 버전 번호(HTTP/1.0), 성공 상태 코드(200), reason phrase(OK), 응답 헤더 필드 영역, 마지막으로 요청한 문서가 담겨 있는 응답 본문이 들어있다. 응답 본문 길이는 Content-length 헤더에, 문서의 MIME 타입은 Content-Type 헤더에 적혀있다. 

![Example GET transaction](https://user-images.githubusercontent.com/41356074/96356923-fd8ddd00-112f-11eb-85c7-f333d0cf03f1.jpg)


# 6. TCP connection
여기에서는 어떻게 메시지가 TCP(Transmission Control Protocol) connection을 통해 한 곳에서 다른 곳으로 옮겨가는지 다룬다.

## 6.1 TCP/IP
 


