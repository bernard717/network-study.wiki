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

## 3. HTTP connection 관리
### 3.1 흔히 잘못 이해하는 connection 헤더
HTTP는 클라이언트와 서버 사이에 proxy 서버, cache 서버 등 중개 서버가 놓이는 것을 허락한다. HTTP 메시지는 클라이언트에서 서버까지 중개 서버들을 하나하나 거치면서 전달된다. 어떤 경우에는, 두 개의 인접한 HTTP application이 현재 맺고 있는 connection에만 적용될 옵션을 지정해야 할 때가 있다. HTTP connection 헤더 필드는 connection 토큰을 쉼표로 구분하여 갖고 있으며, 그 값들은 다른 connection에 전달되지 않는다. 예를 들어, 다음 메시지를 보낸 다음 끊어져야 할 connection은 Connection:close라고 명시할 수 있다. 

Connection 헤더에는 다음 세 가지 종류의 토큰이 전달될 수 있기 때문에 다소 혼란스러울 수 있다. 
* HTTP 헤더 필드 명은, 이 connection에만 해당되는 헤더들을 나열한다. 
* 임시적인 토큰 값은, connection에 대한 비 표준 옵션을 의미한다.
* close 값은, connection이 완료되면 종료되어야 함을 의미한다. 

Connection 토큰이 HTTP 헤더 필드 명을 가지고 있으면, 해당 필드들은 현재 connection만을 위한 정보이므로 다음 connection에 전달하면 안 된다. connection 헤더에 있는 모든 헤더 필드는 메시지를 다른 곳으로 전달하는 시점에 삭제되어야 한다. connection 헤더에는 hop별 헤더 명을 기술하는데, 이것을 '헤더 보호'라고 한다. connection 헤더에 명시된 헤더들이 전달되는 것을 방지하기 때문이다. 

![the connection header allows the sender to specify connection-specific options](https://user-images.githubusercontent.com/41356074/96865927-89439880-14a5-11eb-9286-d063cc85d23a.jpg)

HTTP app이 connection 헤더와 함께 메시지를 전달 받으면, 수신자는 송신자에게서 온 요청에 기술되어 있는 모든 옵션을 적용한다. 그리고 다음 hop에 메시지를 전달하기 전에 connection 헤더와 connection 헤더에 기술되어 있는 모든 헤더를 삭제한다. 또한 connection 헤더에 기술되어 있지는 않더라도 hop 별 헤더인 것들도 있다. 예를 들면 proxy-authenticate, proxy-connection, transfer-encoding, upgrade 같은 것이다. 

### 3.2 순차적인 transaction 처리에 대한 지연
connection 관리가 제대로 이루어지지 않으면 TCP 성능이 매우 안 좋아질 수 있다. 예를 들어, 3개의 이미지가 있는 웹 페이지가 있다고 해보자. 브라우저가 이 페이지를 보여주려면 네 개의 HTTP transaction을 만들어야 한다. 하나는 해당 HTML을 받기 위해, 나머지 세 개는 첨부된 이미지를 받기 위한 것이다. 각 transaction이 새로운 connection을 필요로 한다면, connection을 맺는 데 발생하는 delay와 함께 slow-start delay가 발생할 것이다. 

![four serial transactions](https://user-images.githubusercontent.com/41356074/96866781-c4929700-14a6-11eb-875c-5b0a9a369d4c.jpg)

순차적인 처리로 인한 delay에는 물리적인 delay 뿐만 아니라, 하나의 이미지를 내려 받고 있는 중에는 웹 페이지의 나머지 공간에 아무런 변화가 없어서 느껴지는 심리적인 delay도 있다. 사용자는 여러 개의 이미지가 동시에 load되는 것을 더 좋아한다. 

순차적으로 load하는 방식의 또 하나의 단점은, 특정 브라우저의 경우 객체를 화면에 배치하려면 객체의 크기를 알아야 하기 때문에, 모든 객체를 내려 받기 전까지는 텅 빈 화면을 보여준다는 것이다. 이 경우 브라우저는 객체들을 연속해서 하나씩 내려받는 것이 효율적이겠으나, 사용자는 어떻게 진행되고 있는지 모르는 상태로 흰색의 텅 빈 화면만 보게 된다. 

HTTP connection의 성능을 향상시킬 수 있는 여러 최신 기술이 있는데 이는 다음 네 가지이다. 
* parallel(병렬) connection : 여러 개의 TCP connection을 통한 동시 HTTP 요청
* persistent(지속) connection : connection을 맺고 끊는 데서 발생하는 delay를 제거하기 위한 TCP connection의 재활용
* pipelined(파이프라인) connection : 공유 TCP connection을 통한 병렬 HTTP 요청
* multiplexed(다중) connection : 요청과 응답들에 대한 중재(아직 실험적인 기술)

# 4. Parallel Connection
앞서 언급한 것처럼 브라우저는 HTML 페이지에 이어 첫 번째 첨부된 객체, 두 번째 첨부된 객체를 하나씩 내려받는 식으로 웹 페이지를 보여줄 수 있다. 하지만 이 방식은 너무 느리다.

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

## 3. HTTP connection 관리
### 3.1 흔히 잘못 이해하는 connection 헤더
HTTP는 클라이언트와 서버 사이에 proxy 서버, cache 서버 등 중개 서버가 놓이는 것을 허락한다. HTTP 메시지는 클라이언트에서 서버까지 중개 서버들을 하나하나 거치면서 전달된다. 어떤 경우에는, 두 개의 인접한 HTTP application이 현재 맺고 있는 connection에만 적용될 옵션을 지정해야 할 때가 있다. HTTP connection 헤더 필드는 connection 토큰을 쉼표로 구분하여 갖고 있으며, 그 값들은 다른 connection에 전달되지 않는다. 예를 들어, 다음 메시지를 보낸 다음 끊어져야 할 connection은 Connection:close라고 명시할 수 있다. 

Connection 헤더에는 다음 세 가지 종류의 토큰이 전달될 수 있기 때문에 다소 혼란스러울 수 있다. 
* HTTP 헤더 필드 명은, 이 connection에만 해당되는 헤더들을 나열한다. 
* 임시적인 토큰 값은, connection에 대한 비 표준 옵션을 의미한다.
* close 값은, connection이 완료되면 종료되어야 함을 의미한다. 

Connection 토큰이 HTTP 헤더 필드 명을 가지고 있으면, 해당 필드들은 현재 connection만을 위한 정보이므로 다음 connection에 전달하면 안 된다. connection 헤더에 있는 모든 헤더 필드는 메시지를 다른 곳으로 전달하는 시점에 삭제되어야 한다. connection 헤더에는 hop별 헤더 명을 기술하는데, 이것을 '헤더 보호'라고 한다. connection 헤더에 명시된 헤더들이 전달되는 것을 방지하기 때문이다. 

![the connection header allows the sender to specify connection-specific options](https://user-images.githubusercontent.com/41356074/96865927-89439880-14a5-11eb-9286-d063cc85d23a.jpg)

HTTP app이 connection 헤더와 함께 메시지를 전달 받으면, 수신자는 송신자에게서 온 요청에 기술되어 있는 모든 옵션을 적용한다. 그리고 다음 hop에 메시지를 전달하기 전에 connection 헤더와 connection 헤더에 기술되어 있는 모든 헤더를 삭제한다. 또한 connection 헤더에 기술되어 있지는 않더라도 hop 별 헤더인 것들도 있다. 예를 들면 proxy-authenticate, proxy-connection, transfer-encoding, upgrade 같은 것이다. 

### 3.2 순차적인 transaction 처리에 대한 지연
connection 관리가 제대로 이루어지지 않으면 TCP 성능이 매우 안 좋아질 수 있다. 예를 들어, 3개의 이미지가 있는 웹 페이지가 있다고 해보자. 브라우저가 이 페이지를 보여주려면 네 개의 HTTP transaction을 만들어야 한다. 하나는 해당 HTML을 받기 위해, 나머지 세 개는 첨부된 이미지를 받기 위한 것이다. 각 transaction이 새로운 connection을 필요로 한다면, connection을 맺는 데 발생하는 delay와 함께 slow-start delay가 발생할 것이다. 

![four serial transactions](https://user-images.githubusercontent.com/41356074/96866781-c4929700-14a6-11eb-875c-5b0a9a369d4c.jpg)

순차적인 처리로 인한 delay에는 물리적인 delay 뿐만 아니라, 하나의 이미지를 내려 받고 있는 중에는 웹 페이지의 나머지 공간에 아무런 변화가 없어서 느껴지는 심리적인 delay도 있다. 사용자는 여러 개의 이미지가 동시에 load되는 것을 더 좋아한다. 

순차적으로 load하는 방식의 또 하나의 단점은, 특정 브라우저의 경우 객체를 화면에 배치하려면 객체의 크기를 알아야 하기 때문에, 모든 객체를 내려 받기 전까지는 텅 빈 화면을 보여준다는 것이다. 이 경우 브라우저는 객체들을 연속해서 하나씩 내려받는 것이 효율적이겠으나, 사용자는 어떻게 진행되고 있는지 모르는 상태로 흰색의 텅 빈 화면만 보게 된다. 

HTTP connection의 성능을 향상시킬 수 있는 여러 최신 기술이 있는데 이는 다음 네 가지이다. 
* parallel(병렬) connection : 여러 개의 TCP connection을 통한 동시 HTTP 요청
* persistent(지속) connection : connection을 맺고 끊는 데서 발생하는 delay를 제거하기 위한 TCP connection의 재활용
* pipelined(파이프라인) connection : 공유 TCP connection을 통한 병렬 HTTP 요청
* multiplexed(다중) connection : 요청과 응답들에 대한 중재(아직 실험적인 기술)

# 4. Parallel Connection
앞서 언급한 것처럼 브라우저는 HTML 페이지에 이어 첫 번째 첨부된 객체, 두 번째 첨부된 객체를 하나씩 내려받는 식으로 웹 페이지를 보여줄 수 있다. 하지만 이 방식은 너무 느리다.

다음 그림과 같이, HTTP는 클라이언트가 여러 개의 connection을 맺음으로써 여러 개의 HTTP transaction을 병렬로 처리할 수 있게 한다. 이 예에서는 네 개의 이미지를, 할당 받은 각 TCP connection 상의 transaction을 통해 병렬로 내려받는다. 

![each component of a page involves a seperate HTTP transaction](https://user-images.githubusercontent.com/41356074/96867643-f0624c80-14a7-11eb-986e-4aa4e533e0b6.jpg)

## 4.1 병렬 connection은 페이지를 더 빠르게 내려받는다. 
단일 connection의 대역폭 제한과 connection이 동작하지 않고 있는 시간을 활용하면, 객체가 여러 개 있는 웹 페이지를 더 빠르게 내려받을 수 있을 것이다. 하나의 connection으로 객체들을 load할 때의 대역폭 제한과 대기 시간을 줄일 수 있다면 더 빠르게 load할 수 있을 것이다. 각 connection의 delay 시간을 겹치게 하면 총 delay 시간을 줄일 수 있고, 클라이언트의 인터넷 대역폭을 한 개의 connection이 다 써버리는 것이 아니라면 나머지 객체를 내려받는 데에 남은 대역폭을 사용할 수 있다. 

그림 4-12는 병렬 connection 방식을 개략적으로 보여주는데, 위의 그림에서 봤던 일반 connection보다 월등히 빠른 것을 볼 수 있다. HTML 페이지를 먼저 내려받고 남은 세 개의 transaction이 각각 별도의 connection에서 동시에 처리된다. 이미지들을 병렬로 받아 connection 지연이 겹쳐짐으로써 총 delay 시간이 줄어든다. 

![four parallel transactions](https://user-images.githubusercontent.com/41356074/96869200-26a0cb80-14aa-11eb-838b-3917ee973c85.jpg)

## 4.2 병렬 connection이 항상 더 빠르지는 않다. 
병렬 connection이 일반적으로 더 빠르기는 하지만, 항상 그렇지는 않다. 클라이언트의 네트워크 대역폭이 좁을 때는 대부분 시간을 데이터를 전송하는 데만 쓸 것이다. 여러 개의 객체를 병렬로 내려받는 경우, 이 제한된 대역폭 내에서 각 객체를 전송 받는 것은 느리기 때문에 성능 상의 장점은 거의 없어진다. 

또한 다수의 connection은 메모리를 많이 소모하고 자체적인 성능 문제를 발생시킨다. 복잡한 웹 페이지는 수십 개에서 수백 개의 객체를 포함한다. 클라이언트가 수백 개의 connection을 열 수도 있지만, 서버는 다른 여러 사용자의 요청도 함께 처리해야 하기 때문에 수백 개의 connection을 허용하는 경우는 드물다. 

백 명의 가상 사용자가 각각 100개의 connection을 맺고 있다면, 서버는 총 10,000개의 connection을 떠안게 되는 것이다. 이는 서버의 성능을 크게 떨어뜨린다. 이런 상황은 고부하 proxy에서도 동일하게 발생할 수 있다. 브라우저는 실제로 병렬 connection을 사용하긴 하지만 적은 수(대부분 4개)의 병렬 connection만을 허용한다. 서버는 특정 클라이언트로부터 과도한 수의 connection이 맺어졌을 경우, 그것을 임의로 끊어버릴 수 있다. 

## 5. Persistent connection
웹 클라이언트는 보통 같은 사이트에 여러 개의 connection을 맺는다. 예를 들어 웹 페이지에 첨부된 이미지들 대부분은 같은 웹 사이트에 있고, 상당수의 hyperlink도 같은 사이트를 가리킨다. 따라서 서버에 HTTP 요청을 하기 시작한 application은 웹 페이지 내의 이미지 등을 가져오기 위해서 그 서버에 또 요청을 하게 될 것이다. 이 속성을 사이트 지역성(site locality)라고 부른다. 

따라서 HTTP/1.1을 지원하는 기기는 처리가 완료된 후에도 TCP connection을 유지하여 앞으로 있을 HTTP 요청에 재사용할 수 있다. 처리가 완료된 후에도 계속 연결된 상태로 있는 TCP connection을 지속 connection이라고 부른다. 비지속 connection은 각 처리가 끝날 때마다 connection을 끊지만, 지속 connection은 클라이언트나 서버가 connection을 끊기 전까지는 transaction 간에도 connection을 유지한다. 

해당 서버에 이미 맺어져 있는 지속 connection을 재사용함으로써, connection을 맺기 위한 준비 작업에 따르는 시간을 절약할 수 있다. 게다가 이미 맺어져 있는 connection은 TCP의 slow-start로 인한 delay를 피함으로써 더 빠르게 데이터를 전송할 수 있다. 

## 5.1 지속 connection vs 병렬 connection
앞서 본 것처럼, 병렬 connection은 여러 객체가 있는 페이지를 더 빠르게 전송한다. 하지만 병렬 connection에는 다음과 같은 몇 가지 단점이 있다. 
* 각 transaction마다 새로운 connection을 맺고 끊기 때문에 시간과 대역폭이 소요된다. 
* 각각의 새로운 connection은 TCP slow-start 때문에 성능이 떨어진다.
* 실제로 연결할 수 있는 병렬 connection의 수에는 제한이 있다. 

지속 connection은 병렬 connection에 비해 몇 가지 장점이 있다. connection을 맺기 위한 사전 작업과 delay를 줄여주고, tuning된 connection(TCP slow-start에서, packet을 수차례 성공적으로 전송한 결과로 한 번에 다수의 packet을 전송할 수 있는 권한을 얻은 상태의 connection)을 유지하며, connection의 수를 줄여준다. 하지만 지속 connection을 잘못 관리할 경우, 계속 연결된 상태로 수많은 connection이 쌓이게 될 것이다. 이는 local의 resource 그리고 원격의 클라이언트와 서버의 resource에 불필요한 소모를 발생시킨다. 

지속 connection은 병렬 connection과 함께 사용될 때 가장 효과적이다. 오늘날 많은 application은 적은 수의 병렬 connection만을 맺고 그것을 유지한다. 두 자기 지속 connection 타입이 있는데, HTTP/1.0+에는 'keep-alive' connection이 있고, HTTP/1.1에는 '지속' connection이 있다. 

### 5.2 HTTP/1.0+와 keep-alive connection
많은 HTTP/1.0 브라우저와 서버들은 일찍부터 다소 실험적이었던 keep-alive connection이라는 지속 connection을 지원하기 위해 확장되었다. 이 초기의 지속 connection은 상호 운용과 관련된 설계에 문제가 있었지만, 아직 많은 클라이언트와 서버는 이 초기 keep-alive connection을 사용하고 있다. 그리고 그 설계 상의 문제는 HTTP/1.1에서 수정되었다. 

keep-alive connection의 성능 상의 장점은 다음 그림에서 볼 수 있다. 그림 4-13에서 같은 네 개의 HTTP transaction에 대해서, 연속적으로 네 개의 connection을 생성하여 처리하는 방식과 하나의 지속 connection으로만 처리하는 방식을 비교하였다. connection을 맺고 끊는 데 필요한 작업이 없어서 시간이 단축되었다. 

![four transactions(serial vs persistent)](https://user-images.githubusercontent.com/41356074/96871403-3372ee80-14ad-11eb-8b97-70dcd5fe45f8.jpg)

### 5.3 Keep-Alive 동작
keep-alive는 사용하지 않기로 결정되어 HTTP/1.1 명세에서 빠졌다. 하지만 아직도 브라우저와 서버 간에 keep-alive handshake가 널리 사용되고 있기 때문에, HTTP app은 그것을 처리할 수 있게 개발해야 한다. 이제 keep-alive가 동작하는 방식을 간단히 살펴보자.

HTTP/1.0 keep-alive connection을 구현한 클라이언트는 connection을 유지하기 위해서 요청에 Connection:keep-alive 헤더를 포함시킨다. 이 요청을 받은 서버는 그 다음 요청도 이 connection을 통해 받고자 한다면, 응답 메시지에 같은 헤더를 포함시켜 요청한다. 응답에 Connection:keep-alive 헤더가 없으면, 클라이언트는 서버가 keep-alive를 지원하지 않으며, 응답 메시지가 전송되고 나면 서버 connection을 끊을 것이라 추정한다. 

![HTTP1 0 keep-alive transaction header handshake](https://user-images.githubusercontent.com/41356074/96871872-cf9cf580-14ad-11eb-9ec9-2db74aedfa74.jpg)

### 5.4 Keep-Alive 옵션
keep-alive 헤더는 connection을 유지하기 바라는 요청일 뿐이다. 클라이언트나 서버가 keep-alive 요청을 받았다고 해서 무조건 그것을 따를 필요는 없다. 언제든지 현재의 keep-alive connection을 끊을 수 있으며 keep-alive connection에서 처리되는 transaction의 수를 제한할 수도 있다. keep-alive의 동작은 keep-alive 헤더의 쉼표로 구분된 옵션들로 제어할 수 있다. 

* timeout 파라미터는 keep-alive 응답 헤더를 통해 보낸다. 이는 connection이 얼마간 유지될 것인지를 의미한다. 하지만 이대로 동작한다는 보장은 없다. 
* max 파라미터는 keep-alive 응답 헤더를 통해 보낸다. 이는 connection이 몇 개의 HTTP transaction을 처리할 때까지 유지될 것인지를 의미한다. 하지만 이대로 동작한다는 보장은 없다. 
* keep-alive 헤더는 진단이나 디버깅을 주목적으로 하는, 처리되지는 않는 임의의 속성들을 지원하기도 한다. 

keep-alive 헤더 사용은 선택 사항이지만 Connection:Keep-Alive 헤더가 있을 때만 사용할 수 있다. 다음 예는 서버가 약 5개의 추가 transaction이 처리될 동안 connection을 유지하거나, 2분 동안 connection을 유지하라는 내용의 Keep-Alive 응답 헤더다.

~~~
Connection: Keep-Alive
Keep Alive: max=5, timeout=120
~~~

### 5.5 Keep-Alive connection 제한과 규칙
다음은 keep-alive connection에 대한 몇 가지 제한과 사용 방법에 대한 상세 내용이다.
* keep-alive는 HTTP/1.0에서 기본으로 사용되지는 않는다. 클라이언트는 keep-alive connection을 사용하기 위해 Connection: Keep-Alive 요청 헤더를 보내야 한다. 
* connection을 계속 유지하려면 모든 메시지에 Connection: Keep-Alive 헤더를 포함해 보내야 한다. 만약 클라이언트가 Connection: Keep-Alive 헤더를 보내지 않으면 서버는 요청을 처리한 후 connection을 끊을 것이다. 
* 클라이언트는 Connection: Keep-Alive 응답 헤더가 없는 것을 보고 서버가 응답 후에 connection을 끊을 것임을 알 수 있다. 
* connection이 끊어지기 전에 entity 본문의 길이는 알 수 있어야 connection을 유지할 수 있다. 이 말은 entity 본문이 정확한 content-length 값과 함께 multipart media type을 가지거나 chunked transfer encoding으로 인코드 되어야 함을 뜻한다. keep-alive connection에서 잘못된 content-length 값을 보내는 것은 좋지 않은데, transaction이 끝나는 시점에 기존 메시지의 끝과 새로운 메시지의 시작점을 정확히 알 수 없기 때문이다. 

### 5.6 ~5.7 생략

### 5.8 HTTP/1.1의 지속 connection
HTTP/1.1에서는 keep-alive connection을 지원하지 않는 대신, 설계가 더 개선된 지속 connection을 지원한다. 지속 connection의 목적은 keep-alive connection과 같지만 그에 비해 더 잘 동작한다. 

HTTP/1.0의 keep-alive connection과는 달리 HTTP/1.1의 지속 connection은 기본으로 활성화되어 있다. HTTP/1.1에서는 별도 설정하지 않는 한, 모든 connection을 지속 connection으로 취급한다. HTTP/1.1 app은 transaction이 끝난 다음 connection을 끊으려면 Connection: close 헤더를 명시해야 한다. 이는 keep-alive connection이 선택 사항이 아닐 뿐만 아니라 지원 자체를 하지 않는다는 점에서 이전 HTTP 프로토콜과는 크게 다르다. 

### 5.9 지속 connection의 제한과 규칙
다음은 지속 connection에 대한 몇 가지 제한과 사용 방법에 대한 상세 내용이다. 
* 클라이언트가 요청에 Connection: close 헤더를 포함해 보냈으면, 클라이언트는 그 connection으로 추가적인 요청을 보낼 수 없다. 
* 클라이언트가 해당 connection으로 추가적인 요청을 보내지 않을 것이라면, 마지막 요청에 Connection: close 헤더를 보내야 한다. 
* connection에 있는 모든 메시지가 자신의 길이 정보를 정확히 가지고 있을 때에만 connection을 지속시킬 수 있다. 예를 들어 entity 본문은 정확한 content-length값을 가지거나 chunked transfer encoding으로 인코드 되어 있어야 한다. 
* 서버는 메시지를 전송하는 중간에 connection을 끊지 않을 것이고 connection을 끊기 전에 적어도 한 개의 요청에 대해 응답을 할 것이긴 하지만, HTTP/1.1 기기는 Connection 헤더의 값과는 상관없이 언제든지 connection을 끊을 수 있다. 
* 클라이언트는 전체 응답을 받기 전에 connection이 끊어지면, 요청을 반복해서 보내도 문제가 없는 경우에는 요청을 다시 보낼 준비가 되어 있어야 한다. 

## 6. 파이프라인 connection
HTTP/1.1은 지속 connection을 통해서 요청을 pipelining 할 수 있다. 이는 keep-alive connection의 성능을 더 높여준다. 여러 개의 요청은 응답이 도착하기 전까지 queue에 쌓인다. 첫 번째 요청이 네트워크를 통해 서버로 전달되면, 거기에 이어 두 번째와 세 번째 요청이 전달될 수 있다. 이는 대기 시간이 긴 네트워크 상황에서 네트워크 상의 왕복으로 인한 시간을 줄여서 성능을 높여준다. 

pipeline에는 여러 가지 제약 사항이 있다. 
* HTTP 클라이언트는 connection이 지속 connection인지 확인하기 전까지는 pipeline을 이어서는 안 된다.
* HTTP 응답은 요청 순서와 같게 와야 한다. HTTP 메시지는 순번이 매겨져 있지 않아서 응답이 순서 없이 오면 순서에 맞게 정렬할 방법이 없다. 
* HTTP 클라이언트는 connection이 언제 끊어지더라도, 완료되지 않은 요청이 pipeline에 있으면 언제든 다시 요청을 보낼 준비가 되어 있어야 한다. 클라이언트가 지속 connection을 맺고 나서 바로 10개의 요청을 보낸다고 하더라도 서버는 5개의 요청만 처리하고 connection을 임의로 끊을 수 있다. 남은 5개의 요청은 실패할 것이고 클라이언트는 예상치 못하게 끊긴 connection을 다시 맺고 요청을 보낼 수 있어야 한다. 
* HTTP 클라이언트는 POST 요청 같이 반복해서 보낼 경우 문제가 생기는 요청은 pipeline을 통해 보내면 안 된다. 에러가 발생하면 pipeline을 통한 요청 중에 어떤 것들이 서버에서 처리되었는지 클라이언트가 알 방법이 없다. 

![four transactions(pipelined connections)](https://user-images.githubusercontent.com/41356074/96875443-2c9aaa80-14b2-11eb-937e-7f0133e35da3.jpg)

## 7. 생략