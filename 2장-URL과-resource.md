# 1. 인터넷의 resource 탐색하기
URL은 브라우저가 정보를 찾는 데 필요한 resource의 위치를 가리키며, URL을 이용해 사람과 application이 인터넷 상의 수십 억 개의 resource를 찾고 사용하며 공유할 수 있다. 

URL은 Uniform Resource Identifier(URI)라고 불리는 더 일반화된 부류의 부분 집합이다. URI는 두 가지 주요 부분 집합인, URL과 URN으로 구성된 종합적인 개념이다. URN이 현재 그 resource가 어디에 존재하든 상관없이 그 이름만으로 resource를 식별하는 데 비해 URL은 resource가 어디 있는지 설명해서 resource를 식별한다. 

http://www.joes-hardware.com/seasonal/index-fall.html이라는 URL을 불러오고 싶다고 해보자.

* URL의 첫 부분인 http는 URL scheme이다. scheme은 웹 클라이언트가 resource에 어떻게 접근하는지 알려준다. 이 경우에, URL이 HTTP 프로토콜을 사용한다.
* URL의 두 번째 부분인 www.joes-hardware.com은 서버의 위치다. 이는 웹 클라이언트가 resource가 어디에 호스팅 되어 있는지 알려준다. 
* URL의 세 번째 부분인 /seasonal/index-fall.html은 resource의 경로다. 경로는 서버에 존재하는 local resource들 중에서 요청 받은 resource가 무엇인지 알려준다. 

그림 2-1을 보자.

![how urls relate to browser, machine, server and location on the server's filesystem](https://user-images.githubusercontent.com/41356074/96449804-58b6f100-1250-11eb-8bed-fc01ff175264.jpg)

URL을 사용하면 resource를 일관된 방식으로 지칭할 수 있다. 대부분의 URL은 동일하게 '스킴://서버 위치/경로'구조로 이루어져 있다. 따라서 인터넷 상의 모든 resource를 가리키고 가져오기 위해, 그리고 모든 사람이 같은 방식으로 이름을 써서 resource를 찾을 수 있도록, 단일 방식의 작명 규칙을 가진 것이다. 하지만 처음부터 일관된 명명 방식이 있었던 것은 아니다. 

URL은 application이 resource에 접근할 수 있는 방법을 제공한다. 사실 많은 사용자는 브라우저가 그들이 요청하는 resource를 가져오는 데 사용하는 프로토콜과 접근 방식이 무엇인지 모른다. 웹 브라우저를 사용하면, 인터넷 뉴스를 읽으려고 뉴스 reader를 사용할 필요가 없고, FTP 서버에 있는 파일에 접근하려고 FTP 클라이언트를 사용할 필요가 없다. URL은 웹 브라우저가 더 영리하게 resource에 접근하고 그것을 다루게 함으로써 온라인 세상을 단순하게 만든다. application은 URL을 사용하여 정보에 쉽게 접근할 수 있다. 

URL은 당신과 브라우저에게 정보를 찾는 데 필요한 모든 것을 제공하며, 당신이 원하는 resource가 어디에 위치하고 어떻게 가져오는지 정의한다.

# 2. URL 문법
URL로 인터넷 상의 모든 resource를 찾을 수 있지만, 그 resource들은 다른 scheme을 통해 접근할 수 있으며, URL 문법은 scheme에 따라서 달라진다. 그러나 서로 다른 URL scheme도 형태와 문법 면에서 매우 유사하다. 대부분의 URL scheme의 문법은 일반적으로 9개 부분으로 나뉜다. 

~~~
<스킴>://<사용자 이름>:<비밀번호>@<host>:<port>/<경로>;<parameter>?<질의>#<fragment>
~~~

이 모든 요소를 가지는 URL은 거의 없다. URL의 가장 중요한 3가지 요소는 scheme, host, 경로다. 다음 표는 URL 요소에 대한 설명이다.

| 요소 | 설명 | 기본 값 |
|------|------|---------|
| scheme | resource를 가져오려면 어떤 프로토콜을 사용하여 서버에 접근해야 하는지 가리킴 | 없음 |
| 사용자 이름 | 몇몇 scheme은 resource에 접근하기 위해 사용자 이름을 필요로 한다 | anonymous |
| 비밀번호 | 사용자의 비밀번호를 가리키며, 사용자 이름에 (:)으로 이어서 기술한다 | <이메일 주소> |
| host | resource를 hosting하는 서버의 host 명이나 IP 주소 | 없음 |
| port | resource를 hosting하는 서버가 열어 놓은 port 번호. 많은 scheme이 기본 port를 가지고 있다(HTTP의 기본 port는 80) | scheme에 따라 다름 |
| 경로 | 이전 요소와 /로 구분되어 있으며, 서버 내 resource가 서버 어디에 있는지 가리킴. 경로 요소의 문법은 서버와 scheme에 따라 다름 | 없음 |
| parameter | 특정 scheme들에서 입력 parameter를 기술하는 용도로 사용. parameter는 '이름/값'을 쌍으로 가진다. 여러 개를 가질 수 있음 | 없음 |
| query | scheme에서 application(db, 게시판, 검색 엔진 등 인터넷 gateway)에 parameter를 전달하는 데 쓰인다. 끝의 '?'로 구분한다 | 없음 |
| fragment | resource의 조각이나 일부를 가리키는 이름. URL이 특정 객체를 가리킬 경우에 fragment 필드는 서버에 전달되지 않는다. 이는 클라이언트에서만 사용한다. | 없음 |

## 2.1 scheme: 사용할 프로토콜
scheme은 주어진 resource에 어떻게 접근하는지 알려주는 중요한 정보다. 이는 URL을 해석하는 application이 어떤 프로토콜을 사용하여 resource를 요청해야 하는지 알려준다. 대소문자를 구분하지 않는다.

## 2.2 host, port
application이 인터넷에 있는 resource를 찾으려면, resource를 hosting 하고 있는 장비와 그 장비 내에서 resource에 접근할 수 있는 서버가 어디에 있는지 알아야 한다. URL의 host와 port 요소는 그 두 가지 정보를 제공해준다. 

host는 접근하려고 하는 resource를 가지고 있는 인터넷 상의 host 장비를 가리킨다. 해당 값은 위와 같이 'www.joes-hardware.com' host 명이나 IP 주소로 제공한다. 예를 들어, 아래 두 개의 URL은 같은 resource를 가리킨다.
~~~
http://www.joes-hardware.com:80/index.html
http://161.58.228.45:80/index.html
~~~
port 요소는 서버가 열어 놓은 네트워크 port를 가리킨다. 내부적으로 TCP 프로토콜을 사용하는 HTTP는 기본 port로 80을 사용한다.

## 2.3 사용자 이름과 비밀번호
많은 서버가 자신이 가지고 있는 데이터에 접근을 허용하기 전에 사용자 이름과 비밀번호를 요구한다. FTP 서버가 좋은 예다. 여기 몇 가지 예가 있다.
~~~
ftp://ftp.prep.ai.mit.edu/pub/gnu
ftp://anonymous@ftp.prep.ai.mit.edu/pub/gnu
ftp://anonymous:my_passwd@ftp.prep.ai.mit.edu/pub/gnu
~~~
첫 번째 예는 사용자 이름, 비밀번호 요소 없이 표준 scheme, host, path만 있다. application이 FTP와 같이 사용자 이름과 비밀번호를 요구하는 URL scheme을 사용한다면, 그 값들이 삽입되어 있지 않을 경우 기본 사용자 이름과 비밀번호 값을 넣어 놓을 것이다.

두 번째 예에서는 사용자 이름이 'anonymous'로 되어 있다.

세 번째 예에서는 사용자 이름('anonymous')과 비밀번호('my_passwd')를 ':' 문자로 분리하여 모두 기술했다.

## 2.4 경로
URL의 경로 요소는 resource가 서버의 어디에 있는지 알려준다. 해당 경로는 아래 예와 같이 계층적 파일 시스템 경로와 유사한 구조를 가진다. 
~~~
http://www.joes-hardware.com:80/seasonal/index-fall.html
~~~
이 URL의 경로는 'seasonal/index-fall.html'로 UNIX 파일 시스템의 파일 경로와 유사하다. 경로는 서버가 resource의 위치를 찾는 데 사용하는 정보다. HTTP URL에서 경로 요소는 '/' 문자를 기준으로 경로 조각으로 나뉜다. 각 경로 조각은 자체만의 parameter 요소를 가질 수 있다.

## 2.5 parameter
많은 scheme이 객체에 대한 host 및 경로 정보만으로는 resource를 찾지 못한다. 서버가 어떤 port를 열어 놓고 있는지, resource에 접근하기 위해 사용자 이름과 비밀번호를 명시했는지 여부 외에도 많은 프로토콜이 더 많은 정보를 요구한다.

URL을 사용하는 application이 resource에 접근하려면 프로토콜 parameter가 필요하다. 프로토콜 parameter가 없으면 서버는 그 요청을 잘못 처리하거나 처리하지 않을 것이다. binary와 text, 총 2개의 포맷을 지원하는 FTP를 예로 들어보자. 사용자는 binary 이미지가 text 형식으로 전송되는 것을 원하지 않는다. 이미지가 엉망이 될 것이기 때문이다.

URL의 params 요소는 application이 서버에 정확한 요청을 하기 위해 필요한 입력 parameter를 받는 데 사용한다. 이 요소는 '이름/값' 쌍의 리스트로 URL 나머지 부분들로부터 ';'문자로 구분하여 URL에 기술한다. 이를 통해 application이 resource에 접근하는 데 필요한 어떤 추가 정보든 전달할 수 있다. 예를 들면 다음과 같다.

~~~
ftp://prep.ai.mit.edu/pub/gnu;type=d
~~~

이 경우 이름은 'type'이고, 값은 'd'인 type=d라는 단 한 개의 param을 전달한다. 앞서 언급한 것처럼, HTTP URL에서 경로 요소는 경로 조각으로 나눌 수 있다. 각 조각은 자체 parameter를 가질 수 있다. 예를 들면 다음과 같다.
~~~
http://www.joes-hardware.com/hammers;sale=false/index.html;graphics=true
~~~

위 URL에는 hammers와 index.html이라는 두 개의 경로 조각이 있다. 각 경로 조각에 대해 param을 전달한 것이다.

## 2.6 query strings
데이터베이스 같은 서비스들은 요청 받을 resource 형식의 범위를 좁히기 위해서 질문이나 질의를 받을 수 있다. joe의 컴퓨터 가게가 판매되지 않은 상품의 재고 리스트가 있고, 어떤 상품들이 비축 되어 있는지 조회할 수 있다고 해보자. 다음 URL은 아이템 번호 12731의 재고가 있는지 확인해보기 위해서 웹 데이터베이스 gateway에 질의하는 데 사용된다.
~~~
http://www.joes-hardware.com/inventory-check.cgi?item=12731
~~~
이는 우리가 요청해오던 URL과 거의 유사하다. 다른 점은 물음표 우측에 있는 값들이다. 이를 query 요소라고 부른다. URL의 query 요소는 gateway를 가리키는 URL의 경로 요소와 함께 전달하고 있다. 보통 gateway는, 다른 application에 접근하려고 할 때 거치는 통로라고 할 수 있다. 

그림 2-2는 joe의 컴퓨터 가게에 재고 확인을 하기 위해 gateway 서버로 전달하는 query 요소의 예를 보여준다. 

![the url query component is sent along to the gateway application](https://user-images.githubusercontent.com/41356074/96455382-1db8bb80-1258-11eb-8b49-d427674a2c0a.jpg)

## 2.7 fragments
HTML 같은 resource 형식들은 본래의 수준보다 더 작게 나뉠 수 있다. 예를 들어 paragraph이 포함된 용량이 큰 한 개의 텍스트 문서의 경우, 그 resource에 대한 URL은 텍스트 문서 전체를 가리키겠지만, 이상적으로는 resource 안에 있는 특정 paragraph를 가리킬 수 있어야 한다. 

resource의 특정 부분을 가리킬 수 있도록, URL은 resource 내의 조각을 가리킬 수 있는 fragment 요소를 제공한다. 예를 들어 URL은 HTML 문서에 있는 특정 이미지나 일부분을 가리킬 수 있다. fragment는 URL의 오른쪽에 #문자에 이어서 온다. 예를 들면 다음과 같다.
~~~
http://www.joes-hardware.com/tools.html#drills
~~~

일반적으로 HTTP 서버는 객체 일부가 아닌 전체만 다루기 때문에, 클라이언트는 서버에 fragment를 전달하지 않는다. 브라우저가 서버로부터 전체 resource를 내려받은 후, fragment를 이용하여 보고자 하는 resource의 일부를 보여준다. 

![the url fragment is used by the client, because the server deals with entire objects](https://user-images.githubusercontent.com/41356074/96456172-1c3bc300-1259-11eb-991d-bbb27396666f.jpg)

# 3. 단축 URL
웹 클라이언트는 몇몇 단축 URL을 인식하고 사용한다. 상대 URL은 resource 안에 있는 resource를 간결하게 기술하는 데 사용할 수 있다. 많은 브라우저가 사용자가 기억하고 있는 URL의 일부를 입력하면 나머지 부분을 자동으로 입력해주는 URL '자동 확장'을 지원한다. 이에 대해서는 'URL 확장'에서 다룬다. 

## 3.1 상대 URL
URL은 상대 URL과 절대 URL로 나뉜다. 지금까지 우리가 본 것들은 절대 URL이었다. 절대 URL은 resource에 접근하는 데 필요한 모든 정보를 가지고 있다. 

그와 달리 상대 URL은 모든 정보를 담고 있지는 않다. 상대 URL로 resource에 접근하는 데 필요한 모든 정보를 얻기 위해서는, base라고 하는 다른 URL을 사용해야 한다. 상대 URL은 URL을 짧게 표시하는 방식이다. 다음 예에서는 상대 URL이 포함된 HTML 문서의 예를 보여준다.
~~~HTML
<HTML>
<HEAD><TITLE>Joe's Tools</TITLE></HEAD>
<BODY>
<H1> Tools Page </H1>
<H2> Hammers <H2>
<P> Joe's Hardware Online has the largest selection of <A href="./hammers.html">hammers
</BODY> 
</HTML>
~~~

위의 예시는 http://www.joes-hardware.com/tools.html가 가리키는 resource인 HTML 문서의 내용을 보여준다. 해당 HTML 문서에는 ./hammers.html URL을 가리키는 hyperlink가 있다. 이 URL은 미완성인 것처럼 보이지만, 올바른 문법의 상대 URL이다. 이븐 문서의 URL을 기준으로 상대 경로로 해석될 수 있다. 이 경우 joe의 컴퓨터 가게 웹 서버의 /tools.html resource를 기준으로 상대 경로로 명시되었다. 

상대 URL 문법에 따르면, HTML 작성자는 URL에 scheme과 host, 다른 요소들을 입력하지 않아도 된다. 그 정보는 요소가 포함된 resource의 base URL에서 알아낼 수 있다. 위 예시의 base URL은 다음과 같다.

~~~
http://www.joes-hardware.com/tools.html
~~~

이 URL을 base URL로 사용하여, 상대 URL에서는 기술하지 않은 정보를 추측할 수 있다. 필요한 resource가 ./hammers.html이라는 것을 알지만 scheme이나 host는 모른다. base URL을 사용하면 scheme은 http이고 host는 www.joes-hardware.com이라는 것을 추측할 수 있다. URL을 처리하는 브라우저 같은 application은 상대 URL과 절대 URL 간의 상호 변환을 할 수 있어야 한다.

# 4. 안전하지 않은 문자
URL은 잘 호환되도록 설계되었다. 그리고 URL은 인터넷에 있는 모든 resource가 여러 프로토콜을 통해서 전달될 수 있도록, 각 resource에 유일한 이름을 지을 수 있게 설계되었다. 모든 프로토콜이 데이터를 전송하기 위해서 서로 다른 장치를 가지고 있기 때문에, 어떤 인터넷 프로토콜을 통해서든 안전하게 전송될 수 있도록 URL을 설계하는 것은 중요했다.

안전한 전송이란, 정보가 유실될 위험 없이 URL을 전송할 수 있다는 것을 의미한다. 전자메일에서 사용되는 SMTP 같은 프로토콜은 특정 문자를 제거할 수도 있는 전송 방식을 사용한다. 문자가 제거되는 일을 피하고자 URL은 상대적으로 작고 일반적으로 안전한 알파벳 문자만 포함하도록 허락한다. 

URL 설계자들은, 모든 인터넷 프로토콜로 URL이 전송될 수 있기를 바랐고, 이와 함께 가독성도 있기를 바랐다. 따라서 출력이 되지 않거나 보이지 않는 문자를 이메일 프로그램에서 사용할 수 있다고 해서, 그리고 그 문자들이 변환될 수 있다고 하더라고, URL에서 그런 문자들을 사용하는 것은 금지되었다.

여기에 더하여 URL은 더 완벽해져야 했다. URL 설계자는 사람들이 URL에 이진 데이터나 일반적으로 안전한 알파벳 외의 문자도 포함하려고 할 때가 있다는 것을 알게 되었다. 그래서 ESCAPE라는 기능을 추가하여, 안전하지 않는 문자를 안전한 문자로 인코딩할 수 있게 했다.

# 5. 미래
URL은 강력한 도구다. URL은 세상에 존재하는 모든 객체에 이름을 지을 수 있고, 새로운 포맷을 쉽게 추가할 수 있게 설계됐다. URL은 인터넷 프로토콜 간에 공유할 수 있는 일관된 작명 규칙을 제공한다. 

하지만 URL이 완벽한 것은 아니다. 사실 URL은 주소이지 실제 이름은 아니다. 이는 URL이 특정 시점에 어떤 것이 위치한 곳을 알려준다는 것을 뜻한다. URL은 resource를 찾는 데 필요한 port와 서버 이름을 제공한다. 이런 scheme의 단점은 resource가 옮겨지면 URL을 더 이상 사용할 수 없다는 것이다. 그리고 그 시점에 기존 URL이 가리키고 잇던 객체를 찾을 방법이 없어진다.

이런 문제를 예방할 수 있는 이상적인 방법은, 객체의 위치와 상관 없이, 그 객체를 가리키는 실제 객체의 이름을 사용하는 것이다. 사람처럼 resource의 이름과 다른 몇 가지 정보만 있으면 그것의 위치가 바뀌더라도 resource의 위치를 찾을 수 있다. 

URN(Uniform Resource Names)은 객체가 옮겨지더라도(웹 서버 내에서나 웹 서버 간 모두) 항상 객체를 가리킬 수 있는 이름을 제공한다. 

PURL(Persistent uniform resource locators)을 사용하면 URL로 URN의 기능을 제공할 수 있다. PURL은 resource의 실제 URL 목록을 관리하고 추적하는 resource 위치 중개 서버를 두고, 해당 resource를 우회적으로 제공한다. 클라이언트는 위치 할당자에게 resource를 가져올 수 있는 영구적인 URL을 요청할 수 있으며, 영구적인 URL은 클라이언트를 resource의 실제 URL로 연결해준다. 

![PURLs use a resource locator server to name the current location of a resource](https://user-images.githubusercontent.com/41356074/96460099-d33a3d80-125d-11eb-9537-06ce05cc908a.jpg)

