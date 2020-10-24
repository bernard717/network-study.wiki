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
 
# 6. 단계 3: 요청 처리
웹 서버가 요청을 받으면, 서버는 요청으로부터 method, resource, 헤더, 본문을 얻어내어 처리한다. POST를 비롯한 몇몇 method는 요청 메시지에 entity 본문이 있을 것을 요구한다. 그 외 OPTIONS를 비롯한 다수의 method는 요청에 본문이 있는 것을 허용하되 요구하지는 않는다. 많지는 않지만 GET과 같이 요청 메시지에 entity 본문이 있는 것을 금지하는 method도 있다. 요청 처리에 대해서는 책의 나머지 장에서 다룰 것이다.

# 7. 단계 4: resource의 mapping과 접근
웹 서버는 resource 서버다. 그들은 HTML 페이지나 JPEG 이미지 같은 미리 만들어진 콘텐츠를 제공하며, 마찬가지로 서버 위에서 동작하는 resource 생성 app을 통해 만들어진 dynamic 콘텐츠도 제공한다. 

웹 서버가 클라이언트에 콘텐츠를 전달하려면, 그전에 요청 메시지의 URI에 대응하는 알맞은 콘텐츠가 콘텐츠 생성기를 웹 서버에서 찾아서 그 콘텐츠의 원천을 식별해야 한다.

## 7.1 Docroot
웹 서버는 여러 종류의 resource mapping을 지원한다. 하지만 resource mapping의 가장 단순한 형태는 요청 URI를 웹 서버의 파일 시스템 안에 있는 파일 이름으로 사용하는 것이다. 일반적으로 파일 시스템의 특별한 폴더를 웹 콘텐츠를 위해 예약해 둔다. 이 폴더는 문서 root 혹은 docroot로 불린다. 웹 서버는 요청 메시지에서 URI를 가져와서 문서 root 뒤에 붙인다. 

그림 5-8에서, /specials/saw-blade.gif에 대한 요청이 도착했다. 이 예에서 웹 서버는 docroot /usr/local/httpd/files를 갖고 있다. 웹 서버는 /usr/local/httpd/files/specials/saw-blade.gif 파일을 반환한다.

![mapping request URI to local web server resource](https://user-images.githubusercontent.com/41356074/97059784-6d86e200-15cc-11eb-9ba4-045d347743eb.jpg)

다음과 같이 httpd.conf 설정 파일에 DocumentRoot 줄을 추가하여 Apache 웹 서버의 문서 root를 설정할 수 있다.

~~~
DocumentRoot /usr/local/httpd/files
~~~

서버는 상대적인 url이 docroot를 벗어나서 파일 시스템의 docroot 이외 부분이 노출되는 일이 생기지 않도록 주의해야 한다. 예를 들어 대부분의 성숙한 웹 서버는 Joe's Hardware이 문서 root 위의 파일을 보려고 하는 이와 같은 URI를 허용하지 않는다.

~~~
http://www.joes-hardware.com/../
~~~

### 가상 hosting 된 docroot
가상 hosting 웹 서버는, 각 사이트에 그들만의 분리된 문서 root를 주는 방법으로 한 웹 서버에서 여러 개의 웹 사이트를 hosting 한다. 가상 hosting 웹 서버는 URI나 Host 헤더에서 얻은 IP 주소나 host명을 이용해 올바른 문서 root를 식별한다. 이 방법으로, 하나의 웹 서버 위에서 두 개의 사이트가 완전히 분리된 콘텐츠를 찾고 hosting 되도록 할 수 있다. 

그림 5-9에서, 서버는 두 사이트 www.joes-hardware.com와 www.marys-antiques.com을 hosting 한다. 서버는 두 웹 사이트를 HTTP Host 헤더나 서로 다른 IP 주소를 이용해 구분할 수 있다.

* 요청 A가 도착했을 때, 서버는 /docs/joe/index.html 파일을 가져온다.
* 요청 B가 도착했을 때, 서버는 /docs/mary/index.html 파일을 가져온다.

![different docroots for virtually hosted requests](https://user-images.githubusercontent.com/41356074/97060627-d707f000-15ce-11eb-932e-f85605dfd0a5.jpg)

가상으로 hosting 되는 docroot 설정은 대부분의 웹 서버에서 간단하다. 널리 쓰이는 Apache 웹 서버에서는, 다음 예와 같이 각 가상 웹 사이트의 VirtualHost 블록이 가상 서버에 대한 DocumentRoot 지시자를 포함하도록 설정해야 한다. 

~~~
<VirtualHost www.joes-hardware.com>
 ServerName www.joes-hardware.com
 DocumentRoot /docs/joe
 TransferLog /logs/joe.access_log
 ErrorLog /logs/joe.error_log
</VirtualHost>

<VirtualHost www.marys-antiques.com>
 ServerName www.marys-antiques.com
 DocumentRoot /docs/mary
 TransferLog /logs/mary.access_log
 ErrorLog /logs/mary.error_log
</VirtualHost> 
~~~

### 사용자 home directory docroots
docroot의 또 다른 대표적인 활용은, 사용자들이 한 대의 웹 서버에서 각자의 개인 웹 사이트를 만들 수 있게 해주는 것이다. 보통 /과 ~ 다음에 사용자 이름이 오는 것으로 시작하는 URI는 그 사용자의 개인 문서 root를 가리킨다. 개인 docroot는 주로 사용자 홈 directory 안에 있는 public_html로 불리는 directory지만, 설정에 따라 다르다.

![different docroots for different users](https://user-images.githubusercontent.com/41356074/97060816-9492e300-15cf-11eb-9d8e-a6f90abe031a.jpg)

## 7.2 directory 목록
웹 서버는, 경로가 파일이 아닌 directory를 가리키는, directory URL에 대한 요청을 받을 수 있다. 대부분의 웹 서버는 클라이언트가 directory URL을 요청했을 때 다음과 같이 몇 가지 다른 행동을 취하도록 설정할 수 있다. 

* 에러를 반환한다.
* directory 대신 특별한 index file을 반환한다.
* directory를 탐색해서 그 내용을 담은 HTML 페이지를 반환한다.

대부분의 웹 서버는 요청한 URL에 대응되는 directory 안에서 index.html 혹은 index.htm으로 이름 붙은 파일을 찾는다. 만약 사용자가 어떤 directory에 대한 URL을 요청했는데, 그 directory가 index.html(혹은 index.htm)이란 이름을 가진 파일을 갖고 있다면, 서버는 그 파일의 콘텐츠를 반환할 것이다. 

Apache 웹 서버에서, DirectoryIndex 설정 지시자를 사용해서 기본 directory 파일로 사용될 파일 이름의 집합을 설정할 수 있다. DirectoryIndex 지시자는 directory index 파일로 사용될 모든 파일의 이름을 우선순위로 나열한다. 다음의 설정은 Apache가 directory URL 요청에 대한 응답으로 나열된 파일 중 하나를 찾게 만든다.

~~~
DirectoryIndex index.html index.htm home.html home.htm index.cgi
~~~

사용자가 directory URI를 요청했을 때 기본 index 파일이 없고 directory index 기능이 꺼져 있지 않다면, 많은 웹 서버는 자동으로 그 directory의 파일들을 크기, 변경일 및 그 파일에 대한 링크와 함께 열거한 HTML 파일을 반환한다. 이 파일 열거는 편리하기는 하지만, 일반적으로는 발견할 수 없는 파일도 드러나게 된다는 단점이 있다.

## 7.3 dynamic 콘텐츠 resource mapping
웹 서버는 URI를 dynamic resource에 mapping 할 수도 있다. 즉, 요청에 맞게 콘텐츠를 생성하는 프로그램에 URI를 mapping하는 것이다. 사실, 웹 서버들 중에서 application server라고 불리는 것들은 웹 서버를 복잡한 back-end application과 연결하는 일을 한다. 어떤 resource가 dynamic resource라면, application 서버는 그에 대한 dynamic 콘텐츠 생성 프로그램이 어디에 있는지, 그리고 어떻게 그 프로그램을 실행하는지 알려줄 수 있어야 한다. 대부분의 웹 서버는 dynamic resource를 식별하고 mapping 할 수 있는 기본적인 매커니즘을 갖고 있다.

Apache는 URI의 경로명이 실행 가능한 프로그램이 위치한 directory로 mapping 되도록 설정하는 기능을 제공한다. 실행 가능한 경로 명을 포함한 URI로 요청을 받으면, 그 경로에 대응하는 directory에서 프로그램을 찾아 실행하려 시도한다. 예를 들어, 다음의 Apache 설정 지시자는 URI의 경로가 /cgi-bin/으로 시작한다면 /usr/local/etc/httpd/cgi-programs/에서 프로그램을 찾아 실행하라는 의미다.

~~~
ScriptAlias /cgi-bin/ /usr/local/etc/httpd/cgi-programs/
~~~

또한 Apache에서는 특정 확장자의 파일만 실행하도록 설정할 수도 있다. 이 방법은, 실행 가능한 스크립트를 아무 directory에나 위치시킬 수 있다. 다음 Apache 설정 지시자는 .cgi로 끝나는 모든 웹 resource는 실행되어야 함을 명시한다.

~~~
AddHandler cgi-script .cgi
~~~

웹 초창기에 널리 쓰였던 CGI는 server-side application을 실행하기 위한 간단한 interface이다. 오늘날의 application 서버는, Microsoft의 active server page와 java servlet 같은 한층 더 강력하고 효과적인 server-side dynamic 콘텐츠 지원 기능을 갖고 있다. 

## 7.4 server-side includes, SSI
많은 웹 서버가 server-side includes도 지원한다. 만약 어떤 resource가 SSI를 포함하고 있는 것으로 설정되어 있다면, 서버는 그 resource의 콘텐츠를 클라이언트에게 보내기 전에 처리된다.

서버는 콘텐츠에 변수 이름이나 내장된 스크립트가 될 수 있는 어떤 특별한 패턴이 있는지 검사를 받는다. 특별한 패턴은 변수 값이나 실행 가능한 스크립트의 출력 값으로 치환된다. 이것이 dynamic 콘텐츠를 만드는 쉬운 방법이다.

## 7.5 접근 제어
웹 서버는 또한 각각의 resource에 접근 제어를 할당할 수 있다. 접근 제어되는 resource에 대한 요청이 도착했을 때 웹 서버는 클라이언트의 IP 주소에 근거하여 접근을 제어할 수 있고 혹은 resource에 접근하기 위한 비밀번호를 물어볼 수도 있다.

# 8. 단계 5: 응답 만들기
한 번 서버가 resource를 식별하면, 서버는 요청 method로 서술되는 동작을 수행한 뒤 응답 메시지를 반환한다. 응답 메시지는 응답 상태 코드, 응답 헤더, 그리고 응답 본문(생성되었다면)을 포함한다. HTTP 응답 코드에 대해서는 3장에서 자세하게 다뤘다.

## 8.1 응답 entity
만약 transaction이 응답 본문을 생성한다면, 그 내용을 응답 메시지와 함께 돌려보낸다. 만약 본문이 있다면, 응답 메시지는 주로 다음을 포함한다.

* 응답 본문의 MIME 타입을 서술하는 Content-Type 헤더
* 응답 본문의 길이를 서술하는 Content-Length 헤더
* 실제 응답 본문의 내용

## 8.2 MIME 타입 결정하기
웹 서버에게는 응답 본문의 MIME 타입을 결정해야 하는 책임이 있다. 다음은 MIME 타입과 resource를 연결하는 여러 가지 방법이다. 

### mime.types
웹 서버는 MIME 타입을 나타내기 위해 파일 이름의 확장자를 사용할 수 있다. 웹 서버는 각 resource의 MIME 타입을 계산하기 위해 확장자 별 MIME 타입이 담겨 있는 파일을 탐색한다. 이러한 확장자 기반 타입 연계가 가장 흔한 방법이다. 이는 다음 그림에 묘사되어 있다.

![a web server uses MIME types file to set outgoing Content-Type of resource](https://user-images.githubusercontent.com/41356074/97062468-ffdfb380-15d5-11eb-856c-cddec46a9658.jpg)

### magic typing
Apache 웹 서버는 각 파일의 MIME 타입을 알아내기 위해 파일의 내용을 검사해서 알려진 패턴에 대한 테이블에 해당하는 패턴이 있는지 찾아볼 수 있다. 이 방법이 느리긴 하지만 파일이 표준 확장자 없이 이름 지어진 경우에는 특히 편리하다.

### 유형 명시
특정 파일이나 directory 안의 파일들이 파일 확장자나 내용에 상관없이 어떤 MIME 타입을 갖도록 웹 서버를 설정할 수 있다. 

### 유형 협상
어떤 웹 서버는 한 resource가 여러 종류의 문서 형식에 속하도록 설정할 수 있다. 이때 웹 서버가 사용자와의 협상 과정을 통해 사용하기 가장 좋은 형식(그리고 대응하는 MIME 타입)을 판별할 것인지 여부도 설정할 수 있다.

또한 웹 서버는 특정 파일이 특정 MIME 타입을 갖게 설정할 수도 있다.

## 8.3 redirection
웹 서버는 종종 성공 메시지 대신 redirection 응답을 반환한다. 웹 서버는 요청을 수행하기 위해 브라우저가 다른 곳으로 가도록 redirect 할 수 있다. redirection 응답은 3XX 상태 코드로 지칭된다. Location 응답 헤더는 콘텐츠의 새로운 혹은 선호하는 위치에 대한 URI를 포함한다. redirect는 다음의 경우에 유용하다.

### 영구히 resource가 없어진 경우
resource는 새 URL이 부여되어 새로운 위치로 옮겨졌거나 이름이 바뀌었을 수 있다. 웹 서버는 클라이언트에게 resource의 이름이 바뀌었으므로, 클라이언트는 북마크를 갱신하거나 할 수 있다고 말해줄 수 있다. 301 Moved Permanently 상태 코드는 이런 종류의 redirect를 위해 사용된다.

### 임시로 resource가 옮겨진 경우
만약 resource가 임시로 옮겨지거나 이름이 변경된 경우, 서버는 클라이언트를 새 위치로 redirect하길 원할 것이다. 그러나 이름 변경이 임시적이기 때문에, 서버는 클라이언트가 나중에는 원래 URL로 찾아오고 북마크도 갱신하지 않기를 원한다. 303 See Other와 307 Temporary Redirect 상태 코드는 이런 종류의 redirect를 위해 사용된다.

### URL 증강부터 생략


# 9. 단계 6: 응답 보내기
웹 서버는 받을 때와 마찬가지로 connection 너머로 데이터를 보낼 때도 비슷한 이슈에 직면한다. 서버는 여러 클라이언트에 대한 많은 connection을 가질 수 있다. 그들 중 일부는 아무것도 안하고 있는 상태이고, 일부는 서버로 데이터를 보내고 있으며, 또 다른 일부는 클라이언트로 돌려줄 응답 데이터를 실어 나르고 있을 것이다.

서버는 connection 상태를 추적해야 하며 지속적인 connection은 특별이 주의해서 다룰 필요가 있다. 비지속적인 connection이라면, 서버는 모든 메시지를 전송했을 대 자신 쪽의 connection을 닫을 것이다.

지속적인 conenction이라면, 서버가 Content-length 헤더를 바르게 계산하기 위해 특별한 주의를 필요로 하는 경우나, 클라이언트가 응답이 언제 끝나는지 알 수 없는 경우, connection은 열린 상태를 유지할 것이다.

# 10. 단계 7. Logging
마지막으로, transaction이 완료되었을 때, 웹 서버는 transaction이 어떻게 수행되었는 지에 대한 log를 log 파일에 기록한다. 대부분의 웹 서버는 logging에 대한 여러 가지 설정 양식을 제공한다. 더 자세한 것은 21장에 있다. 


