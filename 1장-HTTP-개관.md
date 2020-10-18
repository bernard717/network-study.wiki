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
HTTP는 application layer 프로토콜이다. HTTP는 네트워크 통신의 핵심적인 세부 사항에 대해 신경 쓰지 않는다. 대신 대중적이고 신뢰성 있는 인터넷 전송 프로토콜인 TCP/IP에게 맡긴다. TCP는 다음을 제공한다.
* 오류 없는 데이터 전송
* 순서에 맞는 전달(데이터는 언제나 보낸 순서대로 도착한다)
* 조각나지 않는 데이터 스트림(언제든 어떤 크기로든 보낼 수 있다)

인터넷 자체가 TCP/IP에 기초한다. TCP/IP는 TCP와 IP가 층을 이루는, 패킷 교환 네트워크 프로토콜의 집합이다. TCP/IP는 각 네트워크와 하드웨어의 특성을 숨기고, 어떤 종류의 컴퓨터나 네트워크든 서로 신뢰성 있는 의사소통을 하게 해준다. 

일단 TCP connection이 맺어지면, 클라이언트와 서버 컴퓨터 간에 교환되는 메시지가 없어지거나, 손상되거나, 순서가 뒤바뀌어 수신되는 일은 결코 없다. 네트워크 개념 상, HTTP 프로토콜은 TCP 위의 계층이다. HTTP는 자신의 메시지 데이터를 전송하기 위해 TCP를 사용한다. 이와 유사하게 TCP는 IP 위의 계층이다.

![HTTP network protocol stack](https://user-images.githubusercontent.com/41356074/96366334-1cb55a80-1182-11eb-8625-39ed45e4ebb7.jpg)

## 6.2 접속, IP 주소, 포트 번호
HTTP 클라이언트가 서버에 메시지를 전송할 수 있게 되기 전에, IP 주소와 port 번호를 통해 클라이언트와 서버 사이에 TCP/IP connection을 맺어야 한다. TCP에서는 서버 컴퓨터에 대한 IP 주소와 그 서버에서 실행 중인 프로그램이 사용 중인 port 번호가 필요하다. 

HTTP 서버의 IP 주소와 port 번호를 어떻게 알아낼 수 있을까? URL을 이용하면 된다. 앞에서 URL이란 리소스에 대한 주소라고 언급했었다. 따라서 URL은 그 리소스를 가지고 있는 장비에 대한 IP 주소를 알려줄 수 있다. 다음은 몇 가지 URL 예시이다.

| URL | 설명 |
|-----|------|
| http://207.200.83.29:80/index.html | IP 주소: 207.200.83.29, port 번호: 80 |
| http://www.netscape.com:80/index.html | host 이름("www.netscape.com")은 DNS(Domain Name Service)라 불리는 장치를 통해 쉽게 IP로 변환 가능 |
| http://www.netscape.com/index.html | port 번호가 없지만, HTTP URL에 port 번호가 빠진 경우에는 기본 값 80이라고 가정 가능 |

IP 주소와 port 번호를 이용해 클라이언트는 TCP/IP로 쉽게 통신할 수 있다. 그림 1-10은 웹 브라우저가 어떻게 HTTP를 이용해 멀리 떨어진 곳에 있는 서버의 단순한 HTML 리소스를 사용자에게 보여주는지 묘사하고 있다. 순서는 다음과 같다.
1. 웹 브라우저가 서버의 URL에서 호스트 이름 추출
2. 웹 브라우저가 서버의 호스트 이름을 IP로 변환
3. 웹 브라우저가 URL에서 port 번호를(있다면) 추출
4. 웹 브라우저가 웹 서버와 TCP connection을 맺음
5. 웹 브라우저가 웹 서버에 HTTP 요청 보냄
6. 서버가 웹 브라우저에 HTTP 응답을 돌려줌
7. connection이 닫히면, 웹 브라우저가 문서를 보여줌

![Basic browser connection process](https://user-images.githubusercontent.com/41356074/96366728-70c13e80-1184-11eb-9f84-1d395e039139.jpg)

# 8. 웹의 구성요소
이 장에서, 우리는 웹 application(웹 브라우저와 웹 서버)이 기본적인 transaction을 구현하기 위해 어떻게 메시지를 주고 받는 지에 중점을 두었다. 인터넷과 상호작용 할 수 있는 웹 application은 많다. 이 절에서 우리는 여러 application에 대해 설명할 것이다. 

## 8.1 proxy
웹 보안, application 통합, 성능 최적화를 위한 중요한 구성 요소인 HTTP proxy 서버에 대해 알아보자.

그림 1-11에서 보다시피, proxy는 클라이언트와 서버 사이에 위치하여, 클라이언트의 모든 HTTP 요청을 받아 서버에 전달한다(대개 요청을 수정한 뒤에). 이 application은 사용자를 위한 proxy로 동작하며 사용자를 대신해서 서버에 접근한다.

proxy는 주로 보안을 위해 사용된다. 즉, 모든 웹 트래픽 흐름 속에서 신뢰할 만한 중개자 역할을 한다. 또한 proxy는 요청과 응답을 필터링 한다. 예를 들어, 회사에서 무언가를 다운 받을 때 application 바이러스를 검출하거나 초등학교 학생들에게서 성인 콘텐츠를 차단한다. 

![proxies relay traffic between client and server](https://user-images.githubusercontent.com/41356074/96366911-9733a980-1185-11eb-918e-218071869eda.jpg)

## 8.2 cache
웹 cache와 cache proxy는 자신을 거쳐 가는 문서들 중 자주 찾는 것의 사본을 저장해 두는, 특별한 종류의 HTTP proxy 서버다. 다음번에 클라이언트가 같은 문서를 요청하면 그 cache가 갖고 있는 사본을 받을 수 있다. 

![caching proxies keep local copies of popular documents to improve performance](https://user-images.githubusercontent.com/41356074/96367011-35277400-1186-11eb-9ca3-6dc8289c3202.jpg)

클라이언트는 멀리 떨어진 웹 서버보다 근처의 cache에서 훨씬 더 빨리 문서를 다운 받을 수 있다. HTTP는 cache를 효율적으로 동작하게 하고 cache된 콘텐츠를 최신 버전으로 유지하면서 동시에 프라이버시도 보호하기 위한 많은 기능을 정의한다. 

## 8.3 gateway
gateway는 다른 서버들의 중개자로 동작하는 특별한 서버다. gateway는 주로 HTTP 트래픽을 다른 프로토콜로 변환하기 위해 사용된다. gateway는 언제나 스스로가 리소스를 가지고 있는 진짜 서버인 것처럼 요청을 다룬다. 클라이언트는 자신이 gateway와 통신하고 있음을 알아채지 못할 것이다.

HTTP/FTP gateway는 FTP URI에 대한 HTTP 요청을 받아들인 뒤, FTP 프로토콜을 이용해 문서를 가져온다. 받아온 문서는 HTTP 메시지에 담겨 클라이언트에게 보낸다. 

![HTTP FTP gateway](https://user-images.githubusercontent.com/41356074/96367134-e4644b00-1186-11eb-967c-3d4816e852c6.jpg)


## 8.4 Tunnel
Tunnel은 두 connection 사이에서 raw data를 열어보지 않고 그대로 전달해주는 HTTP application이다. HTTP tunnel은 주로 비 HTTP 데이터를 하나 이상의 HTTP 연결을 통해 그대로 전송해주기 위해 사용된다. 

HTTP Tunnel을 활용하는 대표적인 예로, 암호화된 SSL 트래픽을 HTTP connection으로 전송함으로써 웹 트래픽만 허용하는 사내 방화벽을 통과시키는 것이 있다. 그림 1-14에 묘사된 바와 같이, 우선 HTTP/SSL tunnel은 HTTP 요청을 받아들여 목적지의 주소와 port 번호로 connection을 맺는다. 이후부터는 암호화된 SSL 트래픽을 HTTP 채널을 통해 목적지 서버로 전송할 수 있게 된다.

![http tunnel](https://user-images.githubusercontent.com/41356074/96368733-89375600-1190-11eb-8c8d-1a2745f7f2c5.jpg)


## 8.5 Agent
사용자 agent는 사용자를 위해 HTTP 요청을 만들어주는 클라이언트 프로그램이다. 웹 요청을 만드는 application은 뭐든 HTTP agent이다. 지금까지 우리는 한 가지 종류의 HTTP agent, 즉 웹 브라우저에 대해서만 얘기했다. 그러나 사용자 agent에는 여러 가지 종류가 더 있다.

예를 들어, 사람의 통제 없이 스스로 웹을 돌아다니며 HTTP transaction을 일으키고 콘텐츠를 받아오는 자동화된 사용자 agent가 있다. 이들 자동화된 agent는 보통 '스파이더'나 '웹로봇'과 같이 다채로운 이름을 갖고 있다. 스파이더는 웹을 돌아다니며, 검색엔진의 데이터베이스나 가격 비교 로봇을 위한 제품 카탈로그와 같은 유용한 웹 콘텐츠 보관소를 만든다. 

![http agent](https://user-images.githubusercontent.com/41356074/96368813-25f9f380-1191-11eb-95f8-1d1bc988d00f.jpg)

