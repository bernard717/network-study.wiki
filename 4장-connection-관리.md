# 1. TCP connection
모든 HTTP 통신은, 지구 상의 컴퓨터와 네트워크 장비에서 널리 쓰이고 있는 패킷 교환 네트워크 프로토콜들의 계층화된 집합인 TCP/IP를 통해 이뤄진다. 세계 어디서든 클라이언트 application은 서버 application으로 TCP/IP connection을 맺을 수 있다. 일단 connection이 맺어지면 클라이언트와 서버 컴퓨터 간에 주고 받는 메시지들은 손실 혹은 손상되거나 순서가 바뀌지 않고 안전하게 전달된다. 

죠의 컴퓨터 가게에서 전동 공구의 최신 가격 목록을 가져온다고 해보자. 

~~~
http://www.joes-hardware.com:80/power-tools.html
~~~

이 URL을 입력 받은 브라우저는 다음 그림과 같은 단계를 수행한다. 1~3단계에서 URL을 통해 서버의 IP주소와 port 번호를 가져온다. 4단계에서 웹 서버가 TCP connection을 맺고 5단계에서는 그 connection을 통해서 요청 메시지가 전달된다. 6단계에서 응답을 읽고 7단계에서 connection이 끊어진다.

![web browsers talk to web servers over TCP connections](https://user-images.githubusercontent.com/41356074/96720716-11faff80-13e6-11eb-8dbe-47a2b6dbe766.jpg)

## 1.1 신뢰할 수 있는 데이터 전송 통로인 TCP
HTTP connection은 몇몇 사용 규칙을 제외하고는 TCP connection에 불과하다. TCP connection은 인터넷을 안정적으로 연결해준다. 신속 정확하게 데이터를 보내고자 한다면 TCP의 기초적인 내용을 알아야 한다. 

TCP는 HTTP에게 신뢰할 만한 통신 방식을 제공한다. TCP connection의 한쪽에 있는 byte들은 반대쪽으로 순서에 맞게 정확히 전달된다.

![TCP carries HTTP data in order, and without corruption](https://user-images.githubusercontent.com/41356074/96721030-8897fd00-13e6-11eb-9c13-a7156e186747.jpg)

## 1.2 TCP stream은 segment로 나뉘어 IP packet을 통해 전송된다
TCP는 IP packet(IP datagram)이라고 불리는 작은 조각을 통해 데이터를 전송한다. HTTP는 그림 4-3(a)와 같이 'IP, TCP, HTTP'로 구성된 protocol stack에서 최상위 계층이다. HTTP에 보안 기능을 더한 HTTPS는 TLS 혹은 SSL이라고 불리기도 하며 HTTP와 TCP 사이에 있는 암호화 계층이 추가된 것이다. (그림 4-3(b))

![HTTP and HTTPS network protocol stacks](https://user-images.githubusercontent.com/41356074/96721401-0a882600-13e7-11eb-8709-be5cfde4cb90.jpg)

HTTP가 메시지를 전송하고자 할 경우, 현재 연결되어 있는 TCP connection을 통해서 메시지 데이터의 내용을 순서대로 보낸다. TCP는 segment라는 단위로 데이터 stream을 잘게 나누고, segment를 IP packet이라고 불리는 봉투에 담아서 인터넷을 통해 데이터를 전달한다. 이 모든 것은 TCP/IP 소프트웨어에 의해 처리되며, 그 과정은 HTTP 프로그래머에게 보이지 않는다. 

각 TCP segment는 하나의 IP 주소에서 다른 IP 주소로 IP packet에 담겨 전달된다. 이 IP packet들 각각은 다음을 포함한다. 
* IP packet 헤더(보통 20byte)
* TCP segment 헤더(보통 20byte)
* TCP 데이터 조각(0 혹은 그 이상의 byte)

IP 헤더는 발신지와 목적지 IP 주소, 크기, 기타 flag를 가진다. TCP segment 헤더는 TCP port 번호, TCP 제어 flag, 그리고 데이터의 순서와 무결성을 검사하기 위해 사용되는 숫자 값을 포함한다.

![IP packets carry TCP segments, which carry chunks of the TCP data stream](https://user-images.githubusercontent.com/41356074/96722461-630bf300-13e8-11eb-9d93-394b88dbc3b6.jpg)

## 1.3 TCP connection 유지하기
컴퓨터는 항상 TCP connection을 여러 개 가지고 있다. TCP는 port 번호를 통해서 이런 여러 개의 connection을 유지한다. 

port 번호는 회사 직원의 내선 전화와 같다. 회사의 대표 전화번호는 안내 데스크로 연결되고 내선 전화는 해당 직원으로 연결되듯이 IP 주소는 해당 컴퓨터에 연결되고 port 번호는 해당 app으로 연결된다. TCP connection은 네 가지 값으로 식별한다. 

~~~
<발신지 IP 주소, 발신지 port, 수신지 IP 주소, 수신지 port>
~~~

이 네 가지 값으로 유일한 connection을 생성한다. 서로 다른 두 개의 TCP connection은 네 가지 주소 구성 요소의 값이 모두 같을 수 없다. 하지만 주소 구성 요소의 일부가 같을 수는 있다. 그림 4-5에는 A, B, C, D 네 개의 connection이 있다. 다음의 표에는 각각의 port 정보가 적혀 있다. 

| connection | 발신지 IP 주소 | 발신지 port | 목적지 IP 주소 | 목적지 port |
|------------|----------------|------------|----------------|-------------|
| A | 209.1.32.34 | 2034 | 204.62.128.58 | 4133 |
| B | 209.1.32.35 | 3227 | 204.62.128.58 | 4140 |
| C | 209.1.32.35 | 3105 | 207.25.71.25 | 80 |
| D | 209.1.33.89 | 5100 | 207.25.71.25 | 80 |

![fout distinct TCP connections](https://user-images.githubusercontent.com/41356074/96723366-72d80700-13e9-11eb-874f-a67589270402.jpg)

어떤 connection들은 같은 목적지 port 번호를 가리킬 수 있다. C와 D 모두 목적지 port 80을 가리키고 있다. 같은 발신지 IP 주소를 가리키는 connection들(B, C)도 있고 같은 목적지 IP 주소를 가리키는 connection들도 있다. 하지만 네 가지 connection 구성 요소를 모두 똑같이 가리키고 있는 connection은 있을 수 없다. 

## 1.4 TCP socket programming
운영체제는 TCP connection의 생성과 관련된 여러 기능을 제공한다. 어떤 기능들이 있는지 TCP 프로그래밍 인터페이스를 간단히 살펴보자. 다음 표는 socket API의 주요 인터페이스를 보여준다. 이 소켓 API는 HTTP 프로그래머에게 TCP와 IP의 세부 사항들을 숨긴다. 소켓 API는 유닉스 운영체제용으로 먼저 개발되었지만, 지금은 소켓 API의 다양한 구현체들 덕분에 대부분의 운영체제와 프로그램 언어에서 이를 사용할 수 있게 되었다. 

| socket API 호출 | 설명 |
|-----------------|------|
| s = socket(<parameters>) | 연결이 되지 않은 익명의 새로운 소켓 생성 |
| bind(s, <local IP:port>) | 소켓에 local port 번호와 인터페이스 할당 |
| connect(s, <remote IP:port>) | local 소켓과 원격의 host 및 port 사이에 TCP connection 생성 |
| listen(s, ...) | connection을 받아들이기 위해 local 소켓에 허용함을 표시 |
| s2 = accept(s) | 누군가 local port에 connection을 맺기를 기다림 |
| n = read(s, buffer, n) | 소켓으로부터 buffer에 n byte 읽기 시도 |
| n = write(s, buffer, n) | 소켓으로부터 buffer에 n byte 쓰기 시도 |
| close(s) | TCP connection을 완전히 끊음 |

소켓 API를 사용하면, TCP endpoint 데이터 구조를 생성하고, 원격 서버의 TCP endpoint에 그 endpoint 데이터 구조를 연결하여 데이터 stream을 읽고 쓸 수 있다. TCP API는, 기본적인 네트워크 프로토콜의 handshaking, 그리고 TCP 데이터 stream과 IP packet 간의 분할 및 재조립에 대한 모든 세부 사항을 외부로부터 숨긴다. 

그림 4-1에서는 웹 브라우저가 HTTP를 이용하여 joe's hardware에서 power-tools.html을 내려 받는 방법을 보여준다. 그림 4-6에 나와있는 pseudocode는 클라이언트와 서버 간에 HTTP transaction을 수행하기 위한 소켓 API의 사용 방법을 보여준다. 

![how tcp clients and servers communicate using the TCP sockets interface](https://user-images.githubusercontent.com/41356074/96724925-4d4bfd00-13eb-11eb-83f7-1eb03ce60ee8.jpg)

# 2. TCP 성능에 대한 고려
## 1. HTTP transaction delays
HTTP 요청 과정에서 어떤 네트워크 지연이 발생하는지 살펴보면서 TCP 성능에 대한 이야기를 시작해보자. 그림 4-7에서는 HTTP의 주요 connection, 전송, 처리의 지연을 보여준다. 

![timeline of a serial HTTP transaction](https://user-images.githubusercontent.com/41356074/96728746-5f2f9f00-13ef-11eb-99cd-f455f09298ef.jpg)

transaction을 처리하는 시간은 TCP connection을 설정하고, 요청을 전송하고, 응답 메시지를 보내는 것에 비하면 상당히 짧다는 것을 알 수 있다. 클라이언트나 서버가 너무 많은 데이터를 내려받거나 복잡하고 동적인 자원들을 실행하지 않는 한, 대부분의 HTTP 지연은 TCP 네트워크 지연 때문에 발생한다. HTTP transaction을 지연 시키는 원인은 여러 가지가 있다. 
1. 클라이언트는 URI에서 웹 서버의 IP 주소와 port 번호를 알아내야 한다. 만약 URI에 기술되어 있는 host에 방문한 적이 최근에 없으면, DNS 이름 분석 인프라를 사용하여 URI에 있는 host 명을 IP 주소로 변환하는 데 시간이 꽤 걸릴 것이다. 단, 대부분의 HTTP 클라이언트는 최근 접속한 사이트에 대한 IP 주소의 DNS cache를 가지고 있다. IP 주소가 이미 local에 cache되었다면, IP 주소를 찾는 작업은 순간적으로 처리된다.
2. 다음으로, 클라이언트는 TCP connection 요청을 서버에게 보내고 서버가 connection 허가 응답을 회신하기를 기다린다. connection 설정 시간은 새로운 TCP connection에서 항상 발생한다. 이는 보통 1~2초의 시간이 소요되지만, 수백 개의 HTTP transaction이 만들어지면 소요 시간은 크게 증가할 것이다. 
3. connection이 맺어지면 클라이언트는 HTTP 요청을 새로 생성된 TCP pipe를 통해 전송한다. 웹 서버는 데이터가 도착하는 대로 TCP connection에서 요청 메시지를 읽고 처리한다. 요청 메시지가 인터넷을 통해 전달되고 서버에 의해서 처리되는 데까지는 시간이 소요된다. 
4. 웹 서버가 HTTP 응답을 보내는 것 역시 시간이 소요된다. 

이런 TCP 네트워크 지연은 하드웨어의 성능, 네트워크와 서버의 전송 속도, 요청과 응답 메시지의 크기, 클라이언트와 서버 간의 거리에 따라 크게 달라진다. 또한 TCP 프로토콜의 기술적인 복잡성도 지연에 큰 영향을 끼친다. 

## 2.2 성능 관련 중요 요소
여기부터는, 다음과 같은 요인과 그로 인한 성능 상의 문제를 포함해 HTTP 프로그래머에게 영향을 주는 가장 일반적인 TCP 관련 delay에 대해 다룰 것이다. 
* TCP connection의 handshake 설정
* 인터넷의 혼잡을 제어하기 위한 TCP의 slow-start
* 데이터를 한 데 모아 한 번에 전송하기 위한 nagle 알고리즘
* TCP의 piggyback acknowledgement을 위한 확인 응답 delay 알고리즘
* TIME_WAIT 지연과 port 고갈

## 2.3 TCP connection handshake delay
어떤 데이터를 전송하든 새로운 TCP connection을 열 때면, TCP 소프트웨어는 connection을 맺기 위한 조건을 맞추기 위해 연속으로 IP packet을 교환한다. (그림 4-8) 작은 크기의 데이터 전송에 connection이 사용된다면 이런 packet 교환은 HTTP 성능을 크게 저하시킬 수 있다. 다음은 TCP connection이 handshake를 하는 순서다. 
1. 클라이언트는 새로운 TCP connection을 생성하기 위해 작은 TCP packet(보통 40~60byte)을 서버에게 보낸다. 그 packet은 'SYN'이라는 특별한 flag를 가지는데, 이 요청이 connection 요청이라는 뜻이다. 
2. 서버가 그 connection을 받으면 몇 가지 connection 매개변수를 산출하고, connection 요청이 받아 들여졌음을 의미하는 'SYN'과 'ACK' flag를 포함한 TCP packet을 클라이언트에게 보낸다. 
3. 마지막으로 클라이언트는 connection이 잘 맺어졌음을 알리기 위해 서버에게 확인 응답 신호를 보낸다. 오늘날의 TCP는 클라이언트가 이 확인 응답 packet과 함께 데이터를 보낼 수 있다.

![TCP requires two packet transfers to set up the connection before it can send data](https://user-images.githubusercontent.com/41356074/96731813-a3706e80-13f2-11eb-9372-ca0f72f60b5d.jpg)

HTTP 프로그래머는 이 packet들을 보지 못한다. packet들은 보이지 않게 TCP 소프트웨어가 관리하기 때문이다. HTTP 프로그래머가 보는 것은 새로운 TCP connection이 생성될 때 발생하는 delay가 전부다. 

HTTP transaction이 아주 큰 데이터를 주고 받지 않는 평범한 경우에는, SYN/SYN+ACK handshake가 눈에 띄는 delay를 발생시킨다. TCP의 ACK packet은 HTTP 요청 메시지 전체를 전달할 수 있을 만큼 큰 경우가 많고, 많은 HTTP 서버 응답 메시지는 하나의 IP packet에도 담길 수 있다. 

결국, 크기가 작은 HTTP transaction은 50% 이상의 시간을 TCP를 구성하는 데 쓴다. 이후 절에서는 이러한 TCP 구성으로 인한 지연을 제거하기 위해서 HTTP가 이미 존재하는 connection을 어떻게 재활용하는지 알아볼 것이다. 

## 2.4 확인 응답 delay
인터넷 자체가 packet 전송을 완벽히 보장하지는 않기 때문에(인터넷 router는 과부하가 걸렸을 때 packet을 마음대로 파기할 수 있다), TCP는 성공적인 데이터 전송을 보장하기 위해 자체적인 확인 체계를 가진다. 

각 TCP segment는 순번과 데이터 무결성 checksum을 가진다. 각 segment의 수신자는 segment를 온전히 받으면 작은 확인 응답 packet을 송신자에게 반환한다. 만약 송신자가 특정 시간 안에 확인 응답 메시지를 받지 못하면 packet이 파기 되었거나 오류가 있는 것으로 판단하고 데이터를 다시 전송한다. 

확인 응답은 그 크기가 작기 때문에, TCP는 같은 방향으로 송출되는 데이터 packet에 확인 응답은 piggyback(편승)시킨다. TCP는 송출 데이터 packet과 확인 응답을 하나의 묶음으로써 네트워크를 좀 더 효율적으로 사용한다. 확인 응답이 같은 방향으로 가는 데이터 packet에 piggyback되는 경우를 늘리기 위해서, 많은 TCP stack은 '확인 응답 delay' 알고리즘을 구현한다. 확인 응답 delay는 송출할 확인 응답을 특정 시간 동안 buffer에 저장해두고, 확인 응답을 piggyback 시키기 위한 송출 데이터 packet을 찾는다. 만약 일정 시간 안에 송출 데이터 packet을 찾지 못하면 확인 응답은 별도 packet을 만들어 전송된다. 

안타깝게도 요청과 응답 두 가지 형식으로만 이루어지는 HTTP 동작 방식은, 확인 응답이 송출 데이터 packet에 piggyback할 기회를 감소시킨다. 막상 편승할 packet을 찾으려고 하면 해당 방향으로 송출될 packet이 많지 않기 때문에, 확인 응답 delay 알고리즘으로 인한 delay가 자주 발생한다. 운영체제에 따라 다르지만, delay의 원인이 되는 확인 응답 delay 관련 기능을 수정하거나 비활성화 할 수 있다.

## 2.5 TCP slow start
TCP의 데이터 전송 속도는 TCP connection이 만들어진 지 얼마나 지났는지에 따라 달라질 수 있다. TCP connection은 시간이 지나면서 자체적으로 튜닝되어서, 처음에는 connection의 최대 속도를 제한하고 데이터가 성공적으로 전송됨에 따라서 제한 속도를 높여나간다. 이렇게 조율하는 것을 TCP의 slow start라고 부르며, 이는 인터넷의 급작스러운 부하와 혼잡을 방지하는 데 쓰인다. 

TCP의 slow start는 TCP가 한 번에 전송할 수 있는 packet의 수를 제한한다. 간단히 말해서, packet이 성공적으로 전달되는 각 시점에 송신자는 추가로 2개의 packet을 더 전송할 수 있는 권한을 얻는다. HTTP transaction에서 전송할 데이터의 양이 많으면 모든 packet을 한 번에 전송할 수 없다. 그 대신 한 개의 packet만 전송하고 확인 응답을 기다려야 한다. 확인 응답을 받으면 2개의 packet을 보낼 수 있으며, 그 packet 각각에 대한 확인 응답을 받으면 총 4개의 packet을 보낼 수 있게 된다. 이를 'opening the congestion window'라고 한다. 

이 혼잡 제어 기능 때문에, 새로운 connection은 이미 어느 정도 데이터를 주고 받은 튜닝된 connection보다 느리다. 튜닝된 connection은 더 빠르기 때문에, HTTP에는 이미 존재하는 connection을 재사용하는 기능이 있다.

## 2.6 nagle 알고리즘과 TCP_NODELAY
application이 어떤 크기의 데이터든지 TCP stack으로 전송할 수 있도록, TCP는 데이터 stream 인터페이스를 제공한다. 하지만 각 TCP segment는 40byte 상당의 flag와 헤더를 포함하여 전송하기 때문에, TCP가 작은 크기의 데이터를 포함한 많은 수의 packet을 전송한다면 네트워크의 성능은 크게 떨어진다. 

nagle 알고리즘은 네트워크 효율을 위해서, packet을 전송하기 전에 많은 양의 TCP 데이터를 하나의 덩어리로 합친다. nagle 알고리즘은 segment가 최대 크기가 되지 않으면 전송을 하지 않는다. 다만 다른 모든 packet이 확인 응답을 받았을 경우에는 최대 크기보다 작은 packet의 전송을 허락한다. 다른 packet들이 아직 전송 중이라면 데이터는 buffer에 저장된다. 전송되고 나서 확인 응답을 기다리던 packet이 확인 응답을 받았거나 전송하기 충분할 만큼의 packet이 쌓였을 때 buffer에 저장되어 있던 데이터가 전송된다. 

nagle 알고리즘은 HTTP 성능 관련해 여러 문제를 발생시킨다. 첫 번째로, 크기가 작은 HTTP 메시지는 packet을 채우지 못하기 때문에, 앞으로 생길지 생기지 않을지 모르는 추가적인 데이터를 기다리며 지연될 것이다. 두 번째로 nagle 알고리즘은 확인 응답 지연과 함께 쓰일 경우 형편 없이 동작한다. nagle 알고리즘은 확인 응답이 도착할 때까지 데이터 전송을 멈추고 있는 반면, 확인 응답 지연 알고리즘은 확인 응답을 100~200ms 지연시킨다. 

HTTP app은 성능 향상을 위해 HTTP stack에 TCP_NODELAY parameter 값을 설정하여 nagle 알고리즘을 비활성화 하기도 한다. 이 설정을 했다면, 작은 크기의 packet이 너무 많이 생기지 않도록 큰 크기의 데이터 덩어리를 만들어야 한다. 

## 2.7 TIME_WAIT의 누적과 port 고갈
TIME_WAIT port 고갈은 성능 측정 시에 심각한 성능 저하를 발생시키지만, 보통 실제 상황에서는 문제를 발생시키지 않는다. 하지만 성능 측정을 하는 사람이라면, 결국에는 이 문제에 봉착하게 될 것이고 생각하지도 못한 성능 상의 문제가 생긴 것으로 오해할 수 있으니 주의해야 한다.

TCP connection의 endpoint에서 TCP connection을 끊으면, endpoint에서는 connection의 IP 주소와 port 번호를 메모리의 작은 control block에 기록해 놓는다. 이 정보는 같은 주소와 port 번호를 사용하는 새로운 TCP connection이 일정 시간 동안에는 생성되지 않게 하기 위한 것으로, 보통 segment의 최대 생명 주기의 2배 정도의 시간 동안만 유지된다. 이는 이전 connection과 관련된 packet이 그 connection과 같은 주소와 port 번호를 가지는 새로운 connection에 삽입되는 문제를 방지한다. 실제로 이 알고리즘은 특정 connection이 생성되고 닫힌 다음, 그와 같은 IP 주소와 port 번호를 가지는 connection이 2분 이내에 또 생성되는 것을 막아준다. 

현재의 빠른 router들 덕분에 connection이 닫힌 후에 중복되는 packet이 생기는 경우는 거의 없어졌다. 2MSL을 더 짧은 값으로 수정하는 OS도 있지만, 이 값 수정은 조심해야 한다. 만약 이전 connection의 packet이 그 connection과 같은 연결 값으로 생성된 connection에 삽입되면, packet은 중복되고 TCP 데이터는 충돌할 것이다. 

일반적으로 2MSL의 connection 종료 지연이 문제가 되지는 않지만, 성능 시험을 하는 상황에서는 문제가 될 수 있다. 성능 측정 대상 서버는 클라이언트가 접속할 수 있는 IP 주소의 개수를 제한하고, 그 서버에 접속하여 부하를 발생시킬 컴퓨터의 수는 적기 때문이다. 게다가 일반적으로 서버는 HTTP의 기본 TCP port인 80번을 사용한다. 이런 상황에서는 가능한 연결의 조합이 제한되며, TIME_WAIT로 인해서 순간 순간 port를 재활용하는 것이 불가능해진다. 

각각 한 개의 클라이언트와 웹 서버가 있고, TCP connection을 맺기 위한 네 개의 값이 있다고 해보자. 

~~~
<발신지 IP 주소, 발신지 port, 목적지 IP 주소, 목적지 port>
~~~
이 중에서 세 개는 고정되어 있고 발신지 port만 변경할 수 있다. 
~~~
<클라이언트 IP, 발신지 port, 서버 IP, 80>
~~~
클라이언트가 서버에 접속할 때마다, 유일한 connection을 생성하기 위해서 새로운 발신지 port를 쓴다. 하지만 사용할 수 있는 발신지 port의 수(60000개로 가정)는 제한되어 있고 2MSL초 동안 connection이 재사용될 수 없으므로, 초당 500개로 connection이 제한된다. 서버가 초당 500개 이상의 transaction을 처리할 만큼 빠르지 않다면 TIME_WAIT port 고갈은 일어나지 않는다. 이 문제를 해결하기 위해 부하를 생성하는 장비를 더 많이 사용하거나 클라이언트와 서버가 더 많은 connection을 맺을 수 있도록 여러 개의 가상 IP 주소를 쓸 수도 있다. 
