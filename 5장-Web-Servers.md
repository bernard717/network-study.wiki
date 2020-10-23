# 1. Web servers come in all shapes and sizes
웹 서버는 HTTP 요청을 처리하고 응답을 제공한다. '웹 서버'라는 용어는 웹 서버 소프트웨어와 웹 페이지 제공에 특화된 장비(컴퓨터와 같은) 양쪽 모두를 가리킨다.

웹 서버는 기능, 형태, 크기가 다양하다. 열 줄 짜리 조그마한 Perl script 웹 서버가 있는가 하면, 50MB짜리 안전한 상용 엔진이 있고, 아주 작은 기판 위의 서버도 있다. 그러나 기능을 달라도, 모든 웹 서버는 resource에 대한 HTTP 요청을 받아서 콘텐츠를 클라이언트에게 돌려준다. 

![HTTP transactions consist of request and response messages](https://user-images.githubusercontent.com/41356074/96999362-01769080-1570-11eb-965e-fa87b32a648b.jpg)

## 1.1 웹 서버 구현
웹 서버는 HTTP 및 그와 관련된 TCP 처리를 구현한 것이다. 웹 서버는 자신이 제공하는 resource를 관리하고 웹 서버를 설정, 통제, 확장하기 위한 관리 기능을 제공한다. 

웹 서버는 HTTP 프로토콜을 구현하고, 웹 resource를 관리하고, 웹 서버 관리 기능을 제공한다. 웹 서버는 TCP connection 관리에 대한 책임을 운영체제와 나눠 갖는다. 운영체제는 컴퓨터 시스템의 하드웨어를 관리하고 TCP/IP 네트워크 지원, 웹 resource를 유지하기 위한 파일 시스템, 현재 연산 활동을 제어하기 위한 프로세스 관리를 제공한다. 

웹 서버는 여러 가지 형태가 가능하다.
* 다목적 소프트웨어 웹 서버를 표준 컴퓨터 시스템에 설치하고 실행할 수 있다. 
* 마이크로프로세서의 기적으로, 어떤 회사들은 사용자에게 판매할 전자기기 안에 몇 개의 컴퓨터 칩으로 구현된 웹 서버를 내장 시켜서 완전한 관리 console로 제공한다.

# 2. 간단한 Perl 웹 서버
HTTP/1.1의 기능을 지원하려면, 풍부한 resource 지원, 가상 hosting, 접근 제어, logging, 설정, 모니터링, 그 외 성능을 위한 각종 기능들이 필요하다. 그러나 최소한으로 기능하는 HTTP 서버라면 30줄 이하의 Perl 코드로도 만들 수 있다. 

~~~Perl
#!/usr/bin/perl

use Socket;
use Carp;
use FileHandle;

# (1) use port 8080 by default, unless overridden on command
line 
$port = (@ARGV ? $ARGV[0] : 8080);

# (2) create local TCP socket and set it to listen for
connections
$proto = getprotobyname('tcp');
socket(S, PF_INET, SOCK_STREAM, $proto) || die;
setsockopt(S, SOL_SOCKET, SO_REUSEADDR, pack("l", 1)) || die;
bind(S, sockaddr_in($port, INADDR_ANY)) || die;
listen(S, SOMAXCONN) || die;

# (3) print a startup message
printf(" <<<Type-O-Serve Accepting on Port
%d>>>\n\n",$port);

while (1)
{
 # (4) wait for a connection C
 $cport_caddr = accept(C, S);
 ($cport,$caddr) = sockaddr_in($cport_caddr);
 C->autoflush(1);

 # (5) print who the connection is from
 $cname = gethostbyaddr($caddr,AF_INET);
 printf(" <<<Request From '%s'>>>\n",$cname);

 # (6) read request msg until blank line, and print on
screen
 while ($line = <C>)
 {
 print $line;
 if ($line =~ /^\r/) { last; }
 }

 # (7) prompt for response message, and input response
lines,
 # sending response lines to client, until solitary "."
 printf(" <<<Type Response Followed by '.'>>>\n");

 while ($line = <STDIN>)
 {
 $line =~ s/\r//;
 $line =~ s/\n//;
 if ($line =~ /^\./) { last; }
 print C $line . "\r\n";
 }
 close(C);
} 
~~~

위의 코드는 type-o-serve라고 이름 붙은 작은 Perl 프로그램을 보여준다. 이 프로그램은 클라이언트와 proxy 간의 상호작용 테스트에 유용한 진단 tool이다. 여느 웹 서버와 마찬가지로, type-o-serve는 HTTP connection을 기다린다. type-o-serve는 요청 메시지를 받자마자, 화면에 메시지를 출력한다. 그리고 클라이언트에게 답해줄 응답 메시지를 타이핑하기를 기다린다. type-o-serve가 웹 서버를 흉내 내는 이 방식은, HTTP 요청 메시지를 정확하게 기록하고 어떤 HTTP 응답 메시지라도 돌려보낼 수 있도록 해준다. 

그림 5-2는 joe's hardware의 관리자가 type-o-serve를 이용해 어떻게 HTTP 통신을 테스트하는지 보여준다. 
* 먼저, 관리자는 특정 port로 수신하는 type-o-serve 진단 서버를 시작한다. joe's hardware는 이미 80번 port로 수신하고 있는 웹 서버를 가지고 있기 때문에, 관리자는 다음과 같은 명령을 입력해 type-o-serve 서버를 8080번 port(사용하지 않는 아무 port나 선택)로 시작한다. 
~~~
% type-o-serve.pl 8080
~~~

* type-o-serve가 동작하기 시작하면, 이 웹 서버에 브라우저로 접근할 수 있다. 그림 5-2에서, 우리는 http://www.joes-hardware.com:8080/foo/bar/blah.txt에 접근한다.
* type-o-serve 프로그램은 브라우저로부터 HTTP 요청 메시지를 받아 그 내용을 화면에 출력한 뒤, 관리자가 마침표 하나 뿐인 줄로 끝나는 간단한 응답 메시지를 입력할 때까지 기다린다. 
* type-o-serve는 HTTP 응답 메시지를 브라우저에게 돌려주고, 브라우저는 응답 메시지의 본문을 출력한다. 

![The type-o-serve utility lets you type in server responses to send back to clients](https://user-images.githubusercontent.com/41356074/97003519-7f3d9a80-1576-11eb-87f3-03dd455d08dd.jpg)

# 3. 진짜 웹 서버가 하는 일
우리가 앞에서 본 Perl 서버는 예제용으로 만든 간단한 웹 서버다. 최신식 상용 웹 서버는 그보다 훨씬 복잡하지만, 그들은 공통적으로 그림 5-3에서 보이는 몇 가지 일들을 수행한다. 

1. connection을 맺는다 - 클라이언트의 접속을 받아들이거나, 원치 않는 클라이언트라면 닫는다.
2. 요청을 받는다 - HTTP 요청 메시지를 네트워크로부터 읽어 들인다.
3. 요청을 처리한다 - 요청 메시지를 해석하고 행동을 취한다. 
4. resource에 접근한다 - 메시지에서 지정한 resource에 접근한다.
5. 응답을 만든다 - 올바를 header를 포함한 HTTP 응답 메시지를 생성한다.
6. 응답을 보낸다 - 응답을 클라이언트에게 돌려준다.
7. transaction을 log로 남긴다 - log 파일에 transaction 완료에 대한 기록을 남긴다. 

![steps of a basic web server request](https://user-images.githubusercontent.com/41356074/97004251-beb8b680-1577-11eb-9802-3e6a8c422bae.jpg)

# 4. 단계 1: 클라이언트 connection 수락
클라이언트가 이미 서버에 대해 열려 있는 persistent connection을 갖고 있다면, 클라이언트는 요청을 보내기 위해 그 connection을 사용할 수 있다. 그렇지 않다면, 클라이언트는 서버에 대한 새 connection을 열 필요가 있다.

## 4.1 새 connection 다루기
클라이언트가 웹 서버에 TCP connection을 요청하면, 웹 서버는 그 connection을 맺고 TCP connection에서 IP 주소를 추출하여 connection 맞은편에 어떤 클라이언트가 있는지 확인한다. 일단 새 connection이 맺어지고 받아 들여지면, 새 connection을 connection 목록에 추가하고 connection에서 오가는 데이터를 지켜보기 위한 준비를 한다. 

웹 서버는 어떤 connection이든 마음대로 거절하거나 즉시 닫을 수 있다. 어떤 웹 서버들은 클라이언트의 IP 주소나 host명이 인가되지 않았거나 악의적이라고 알려진 것인 경우 connection을 닫는다. 

## 4.2 클라이언트 host명 식별
대부분의 웹 서버는 '역방향 DNS'를 사용해서 클라이언트의 IP 주소를 클라이언트의 host명으로 변환하도록 설정되어있다. 웹 서버는 클라이언트 host명을 구체적인 접근 제어와 logging을 위해 사용할 수 있다. host명 lookup은 꽤 시간이 많이 걸릴 수 있어 웹 transaction을 느려지게 할 수 있다. 많은 대용량 웹 서버는 host명 분석을 꺼두거나 특정 콘텐츠에 대해서만 켜놓는다.

Apache에서는 HostnameLookups 설정 지시자로 host명 lookup을 켤 수 있다. 예를 들어, 다음의 Apache 설정 지시자는 HTML과 CGI resource만을 위해 host명 분석을 한다.

~~~
HostnameLookups off
<Files ~ "\.(html|htm|cgi)$">
    HostnameLookups on
</Files>
~~~

## 4.3 ident를 통해 클라이언트 사용자 알아내기
몇몇 웹 서버는 또한 IETP ident 프로토콜을 지원한다. ident 프로토콜은 서버에게 어떤 사용자 이름이 HTTP connection을 초기화했는지 찾아낼 수 있게 해준다. 이 정보는 특히 웹 서버 logging에서 유용하기 때문에, 널리 쓰이는 일반 log format의 두 번째 필드는 각 HTTP 요청의 ident 사용자 이름을 담고 있다. 

만약 클라이언트가 ident 프로토콜을 지원한다면, 클라이언트는 ident 결과를 위해 TCP port 113번을 listen 한다. 그림 5-4는 어떻게 ident 프로토콜이 동작하는지 보여준다. 그림 5-4(a)에서 클라이언트는 HTTP connection을 연다. 서버는 그 후 자신의 connection을 클라이언트의 ident 서버 port(113)을 향해 열고, 새 connection(클라이언트와 서버 port 번호로 지정되는)에 대응하는 사용자 이름을 묻는 간단한 요청을 보낸다.

![using the ident protocol to determine HTTP client username](https://user-images.githubusercontent.com/41356074/97007081-cb3f0e00-157b-11eb-8e62-b5be4c599e98.jpg)

# 5. 단계 2: 요청 메시지 수신
connection에 데이터가 도착하면, 웹 서버는 네트워크 connection에서 그 데이터를 읽어 들이고 parsing하여 요청 메시지를 구성한다. 요청 메시지를 parsing 할 때, 웹 서버는 다음과 같은 일을 한다.

* 요청 줄을 parsing하여 요청 method, 지정된 resource의 식별자(URI), 버전 번호를 찾는다. 각 값은 space 하나로 분리되어 있으며, 요청 줄은 CRLF로 끝난다.
* 메시지 헤더들을 읽는다. 각 메시지 헤더는 CRLF로 끝난다.
* 헤더의 끝을 의미하는 CRLF로 끝나는 빈 줄을 찾아낸다.(존재한다면)
* 요청 본문이 있다면, 읽어 들인다.(길이는 content-length 헤더로 정의된다)

![reading a request message from a connection](https://user-images.githubusercontent.com/41356074/97008028-42c16d00-157d-11eb-8e38-9bbc2d6caa04.jpg)

요청 메시지를 parsing할 때, 웹 서버는 입력 데이터를 네트워크로부터 불규칙적으로 받는다. 네트워크 connection은 언제라도 무효화될 수 있다. 웹 서버는 parsing해서 이해하는 것이 가능한 수준의 분량을 확보할 때까지 데이터를 네트워크로부터 읽어서 메시지 일부분을 메모리에 임시로 저장해 둘 필요가 있다. 

## 5.1 메시지의 내부 표현
몇몇 웹 서버는 요청 메시지를 쉽게 다룰 수 있도록 내부의 자료구조에 저장한다. 예를 들어, 그 자료구조는 요청 메시지의 각 조각에 대한 포인터와 길이를 담을 수 있을 것이고, 헤더는 속도가 빠른 lookup table에 저장되어 각 필드에 신속하게 접근할 수 있을 것이다.

![parsing a request message into a convenient internal representation](https://user-images.githubusercontent.com/41356074/97009010-85377980-157e-11eb-95eb-0e70bf9b39e2.jpg)

## 5.2 connection I/O 처리 architecture
고성능 웹 서버는 수천 개의 connection을 동시에 열 수 있도록 지원한다. 이 connection들은 웹 서버가 전 세계의 클라이언트들과 각각 한 개 이상의 connection을 통해 통신할 수 있게 해준다. 어떤 connection들로부터는 요청이 느리게 혹은 드물게 흘러 들어오고, 어떤 것들은 나중에 일어날 활동을 위해 조용히 대기하고 있는데 비해, 일부 connection들은 웹 서버로 급속히 요청을 보내고 있을 것이다.

웹 서버들은 항상 새 요청을 주시하고 있다. 왜냐하면 요청은 어제라도 도착할 수 있기 때문이다. 그림 5-7에 그려진 것과 같이 웹 서버 architecture의 차이에 따라 요청을 처리하는 방식도 달라진다.

![web server io architectures](https://user-images.githubusercontent.com/41356074/97009469-1870af00-157f-11eb-8166-c1069caa6da0.jpg)

### single-threaded web server
single-threaded 웹 서버는 한 번에 하나씩 요청을 처리한다. transaction이 완료되면, 다음 connection이 처리된다. 이 architecture는 구현하기 간단하지만 처리 도중에 모든 다른 connection은 무시된다. 이것은 심각한 성능 문제를 만들어내므로 오직 load가 적은 서버나 type-o-serve와 같은 진단 도구에서만 적당하다.

### multiprocess and multi-threaded web server
multiprocess와 multi-threaded 웹 서버는 여러 요청을 동시에 처리하기 위해 여러 개의 process 혹은 고효율 thread를 할당한다. thread/process는 필요할 때마다 만들어질 수도 있고 미리 만들어질 수도 있다. 몇몇 서버는 매 connection마다 thread/process 하나를 할당하지만, 서버가 수백, 수천, 심지어 수만 개의 동시 connection을 처리할 때 그로 인해 만들어진 수많은 process/thread는 너무 많은 메모리나 시스템 resource를 소비한다. 그러므로 많은 multi-threaded 웹 서비스가 thread/process의 최대 개수에 제한을 건다.

### multiplexed I/O web server
대량의 connection을 지원하기 위해, 많은 웹 서버는 multiplexed I/O architecture를 선택했다. 여기서 모든 connection은 동시에 그 활동을 감시 받는다. connection의 상태가 바뀌면(예를 들어 데이터를 사용할 수 없게 되거나 에러가 발생), 그 conenction에 대해 작은 양의 처리가 수행된다. 그 처리가 완료되면, connection은 다음번 상태 변경을 위해 열린 connection 목록으로 돌아간다. 어떤 connection에 대해 작업을 수행하는 것은 그 connection에 실제로 해야 할 일이 있을 때 뿐이다. thread/process는 유휴 상태의 connection에 매여 기다리느라 resource를 낭비하지 않는다. 

### multiplexed multi-threaded web server
몇몇 시스템은 자신의 컴퓨터 플랫폼에 올라와 있는 CPU 여러 개의 이점을 살리기 위해 multithreading과 multiplexing을 결합한다. 여러 개의 thread가 각각 열려있는 connection을 감시하고 각 connection에 대해 조금씩 작업을 수행한다. 
 


