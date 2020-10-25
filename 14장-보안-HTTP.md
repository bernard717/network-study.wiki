# 7. HTTPS의 세부 사항
HTTPS는 HTTP의 가장 유명한 보안 버전이다. 널리 구현되었으며 주류 상용 브라우저와 서버에 구현되어 있다. HTTPS는 HTTP 프로토콜에 대칭, 비대칭 인증서 기반 암호 기법의 강력한 집합을 결합한 것이다. 이 기법들의 집합은 무정부 상태의 분권화된 글로벌 인터넷 환경에서도 HTTPS를 매우 안전한 동시에 매우 유연하고 관리하기 쉽게 만들어준다. 

HTTPS는 인터넷 application의 성장을 가속한 동시에 웹 기반 전자상거래의 고속 성장을 이끄는 주력이다. HTTPS는 또한 분산된 웹 application의 광역 보안 관리에 있어 대단히 중요하다.

## 7.1 HTTPS 개요
HTTPS는 그냥 보안 전송 계층을 통해 전송되는 HTTP다. 암호화되지 않은 HTTP 메시지를 TCP를 통해 전 세계의 인터넷 곳곳으로 보내는 대신에 HTTPS는 HTTP 메시지를 TCP로 보내기 전에 먼저 그것들을 암호화하는 보안 계층으로 보낸다.

![http transport-level security](https://user-images.githubusercontent.com/41356074/97096243-3be14a00-16a4-11eb-9df7-4f1aca99db1c.jpg)

오늘날, HTTPS의 보안 계층은, SSL과 그것의 현대적 대체품인 TLS로 구현되었다. 우리는 SSL과 TLS 모두를 의미하는 단어로 'SSL'을 사용하는 관행을 따를 것이다.

## 7.2 HTTPS scheme
오늘날 보안 HTTP는 선택적이다. 따라서 웹 서버로의 요청을 만들 때, 우리는 웹 서버에게 HTTP의 보안 프로토콜 버전을 수행한다고 말해줄 방법이 필요하다. 이것은 URL의 scheme을 통해 이뤄진다. 보안이 없는 일반적인 HTTP의 URL의 scheme 접두사는 다음과 같이 http이다.

~~~
http://www.joes-hardware.com/index.html
~~~

보안이 되는 HTTPS 프로토콜에서 URL의 scheme 접두사는 다음과 같이 https이다.
~~~
https://www.joes-hardware.com/Merchant2/merchant.mv?Store_Code=AGCGS
~~~

(웹 브라우저 등의) 클라이언트는 웹 resource에 대한 transaction 수행을 요청 받으면 URL의 scheme을 검사한다. 
* 만약 URL이 http scheme을 갖고 있다면, 클라이언트는 서버에 80번 port로 연결하고 평범한 HTTP 명령을 전송한다.(그림 14-14a)
* 만약 URL이 https schemem을 갖고 있다면, 클라이언트는 서버에 443번 port로 연결하고 서버와 binary 포맷으로 된 몇몇 SSL 보안 매개변수를 교환하면서 'handshake'를 하고, 암호화된 HTTP 명령이 뒤를 잇는다.(그림 14-14b)

SSL traffic은 binary 프로토콜이기 때문에, HTTP와는 완전히 다르다. 그 traffic은 다른 port로 전달된다. 만약 SSL과 HTTP traffic 모두 80번 port로 도착한다면, 대부분의 웹 브라우저는 binary SSL traffic을 잘못된 HTTP로 해석하고 connection을 닫을 것이다. 

![HTTP and HTTPS port numbers](https://user-images.githubusercontent.com/41356074/97096290-fa9d6a00-16a4-11eb-940b-54f437b86ba4.jpg)

## 7.3 보안 전송 setup
암호화되지 않은 HTTP에서, 클라이언트는 웹 서버의 80번 port로 TCP connection을 열고, 요청 메시지를 보내고, 응답 메시지를 받고, connection을 닫는다. 이 절차의 개요는 다음 그림의 a에 그려져 있다.

HTTPS의 절차는 SSL 보안 계층 때문에 약간 더 복잡하다. HTTPS에서, 클라이언트는 먼저 웹 서버의 443번 port로 연결한다. 일단 TCP 연결이 되고 나면, 클라이언트와 서버는 암호법 매개변수와 교환 키를 협상하면서 SSL 계층을 초기화한다. handshake가 완료되면 SSL 초기화는 완료되며, 클라이언트는 요청 메시지를 보안 계층에 보낼 수 있다. 이 메시지는 TCP로 보내지기 전에 암호화된다. 이 절차는 다음 그림의 b에 있다. 

![HTTP and HTTPS transactions](https://user-images.githubusercontent.com/41356074/97096492-3259e100-16a8-11eb-9a77-819112f650c4.jpg)

## 7.4 SSL handshake
암호화된 HTTP 메시지를 보낼 수 있게 되기 전에, 클라이언트와 서버는 SSL handshake를 할 필요가 있다. handshake에서는 다음과 같은 일이 일어난다.
* 프로토콜 버전 번호 교환
* 양쪽이 알고 있는 암호 선택
* 양쪽의 신원 인증
* 채널을 암호화하기 위해 임시 session key 생성

암호화된 HTTP 데이터가 네트워크를 오가기도 전에, SSL은 통신을 시작하기 위해 상당한 양의 handshake 데이터를 주고받는다. SSL handshake의 핵심은 그림 14-16에 그려져 있다. 이것은 SSL handshake를 단순화한 버전이다. SSL이 어떻게 사용되는가에 따라 보다 복잡해질 수 있긴 하지만 여기서는 일반적인 개념을 보여주고 있다. 


![SSL handshake](https://user-images.githubusercontent.com/41356074/97096461-a47df600-16a7-11eb-9d64-b69455b6fd9b.jpg)


## 7.5 서버 인증서
SSL은 서버 인증서를 클라이언트로 나르고 다시 클라이언트 인증서를 서버로 날라주는 상호 인증을 지원한다. 그러나 오늘날, 클라이언트 인증서는 웹 브라우징에서 흔히 쓰이지 않는다. 대부분의 사용자는 개인 클라이언트 인증서를 갖고 있지도 않다. 웹 서버는 클라이언트 인증서를 요구할 수 있지만, 실제로는 좀처럼 일어나지 않는 일이다. 

한편, 보안 HTTPS transaction은 항상 서버 인증서를 요구한다. 누군가 웹 서버에 신용카드 정보를 보내는 것과 같은 보안 transaction을 수행할 때, 그는 대화 중인 조직이 그가 대화하고 있다고 생각한 그 조직이 맞는지 알고 싶을 것이다. 잘 알려진 인증 기관에 의해 서명된 서버 인증서는, 그가 서버에 그의 신용카드나 개인 정보를 보내기 전에 그 서버를 얼마나 신뢰할 수 있는지 평가하는 것을 도와줄 것이다. 

서버 인증서는 조직의 이름, 주소, 서버 DNS domain 이름, 그리고 그 외의 정보를 보여주는, X.509 v3에서 파생된 인증서이다. 사용자와 사용자의 클라이언트 소프트웨어는 모든 것이 믿을 만한 것인지 확인하기 위해 인증서를 검증할 수 있다.

![HTTPS certificates are X 509 certificates with site information](https://user-images.githubusercontent.com/41356074/97096547-0b4fdf00-16a9-11eb-9d3b-3c395e484f8f.jpg)



