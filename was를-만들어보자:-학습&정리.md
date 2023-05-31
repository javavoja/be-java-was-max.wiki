<was 개념> <br>
- 웹서버와 was의 구분: 다른 개념이다. was(web application server) -> 웹 컨테이너로 구분
- 웹서버는 static contents, was는 dinamic contents. 웹서버에는 아파치, nginx, was , was는 톰캣 등이 있다. 
- was는 DB 조회 등 로직 처리를 담당. 미들웨어. '웹 컨테이너' 또는 '서블릿 컨테이너'. ('컨테이너'는 JSP/서블릿 구동 환경)
- was 는 웹서버 / 웹컨테이너 역할을 둘 다 할 수도 있는데 분리하는 것이 바람직.
- 구조상 여러개의 was를 둬서 '트랜잭션'을 분산하는 쪽이 바람직할 수 있다?
- was를 분리해서 쓰는 것이 바람직한 이유들:  일단 생략(여러가지... : )
- 웹 서비스 구조: (ex. 클라 - 웹서버 - was - DB ) 등 다양
- 웹 서버의 역할: (정적 컨텐츠만 담당이 아니라) 동적 컨텐츠에 대한 요청이 오면 was에 전달하고, was에서 처리한 결과를 클라에 전달한다.
- 웹 컨테이너: 웹 서버가 보낸 JSP, PHP 등을 수행한 결과를 웹 서버로 보내는 역할(! PHP가 여기서..) + JSP/서블릿을 실행.
- was만 쓰면 -> 안된다 -> was는 DB 검색 등 로직 처리에 집중해야 하고 -> 정적 컨텐츠는 웹 서버에게 맡겨야 서버 부하가 방지된다(뭔가 궁금한데...)
- (웹 서버: HTTP 기반으로 작동) was도 http 기반으로 작동(웹 서버가 하는 것은 was도 가능)

<따라하면서 익히는><br>
(1) Logger 사용법: 클래스 이름이 was라면<br>
(임포트 org.slf4j.Logger + org.slf4j.LoggerFactory;) <br>
private static final Logger logger = LoggerFactory.getLogger(was.class);   ->  클래스 필드 <br>
logger.info("Web Application Server started {} port.", port) -> System.out.print와 비슷한데 조금 다르다!<br>


(2) InputStream / InputStreamReader / BufferedReader (콘솔 입출력)

Stream 객체: (컴퓨터는 2진 bit로 데이터를 byte로 주고받고...)byte의 연속된 집합이다<br>

Http 송수신 데이터는 스트림으로 간주되서 스트림 API로 데이터를 처리한다 <<<<<<<<br>

**InputStream**: 봤지만 이해가 잘 되지 않음 -> (일단 pass) <br>
InputStream(OutputStream은 출력)자바에서 가장 기본이 되는 입력 스트림 + 바이트 스트림이라서 바이트 단위로 데이터 입력을 받는다<br> 그런데 문자로 바로 확인하기에는(뭔가)문제가 있어서, char 형태로 처리하기 위해 -> InputStreamReader(문자스트림)이 역할을 한다.<br>
그런데 이것은 '문자'이고 '문자열'로 처리하는 것은 불편하기 때문에 Buffer를 통해 입력받은 문자를 쌓아둔 뒤 한 번에 내보내서 문자열로 처리한다(???) -> BufferedReader 입력 메소드인 readLine()이 공백 포함 한 줄 전체를 읽어서 String으로 리턴한다. (char 타입의 직렬화 == 문자열)


**InputStreamReader**: InputStream과 다르게 char를 리턴 -> '문자열로 변환 가능'   (아스키 코드와 byte의 관계 ->> ??  )
   
   InputStream inputStream = System.in;<br>
   InputStreamReader reader = new InputStreamReader(inputStream);<br>
   char[] chars = new char[3];<br>
   reader.read(chars);<br>
---> InputStreamReader는 InputStream을 받고 (InputStreamReader.read()로 char배열을...) -> (이거는 char배열의 길이 정보 지정이고, 미션에선 BufferedReader 사용 ->)

**BufferedReader**: \n과 같이 새로운 줄이 생기기 전(엔터 입력 전)까지(+ 내용이 stream에 꽉차서 null을 반환하기 전까지) 모든 값을 저장. 
(Scanner보다 효율적인 메모리 사용!)

InputStream inputStream = System.in(InputStream을 불러오는데)<br>
InputStreamReader reader = new InputStreamReader(inputStream);<br>
BufferedReader br = new BufferedReader(reader); <br>
String s = br.readLine();<br>



클라이언트(브라우저)  ->  HTTP request<br>
첫 줄에서 뭔가 필요한 것을 요청!<br>  


서버  ->  Http response<br>
 ->  요청받은 것을 줘야 하는 상황! (1단계)  
<br><br>
Inputstream    ->   BufferedReader   ->  Outputstream<br><br>


<소켓은 무엇인가>
- 소켓은 (handle과 유사한 개념으로(??)) 운영체제가 통신을 위해 관리하는 데이터를 간접적으로 참조할 수 있게 만든 것이다
> ...!~~~  (TCP/IP는)기본적으로 OS에서 관리하는 자원을 이용해서 통신을 하는 것이다. (OS와 관련이 있다!) -> OS의 도움을 받는 역할을 소켓이..
> 소켓 입출력 코드와 파일 입출력 코드가 비슷하다
- 소켓은 TCP/IP 프로토콜을 이용하여 애플리케이션이 통신을 하기 위해 필요한 정보들이 들어있는 (생성+설정해서 통신 작업을 간편하게 할 수 있는) 데이터 타입이다. 
> 사용할 프로토콜(TCP/IP , UDP/IP, ..... ) 
> 송신측 IP주소 + 송신측 포트 번호 / 수신측 IP 주소 + 수신측 포트 번호
> 클라이언트 소켓: 프로토콜, IP주소, 포트 번호(클라이언트 측) / 서버 소켓: 프로토콜, IP 주소, 포트 번호(서버 측) 
- 클라이언트는 자신의 소켓이 서버 측 소켓과 연결된 것으로 생각해서 send() 함수를 호출해서 데이터를 보낸다. 
- 서버는 자신의 소켓이 클라이언트 측 소켓과 연결된 것으로 생각하고 recv() 함수를 호출하여 클라이언트가 보낸 데이터를 받을 수 있다. 
- TCP/IP 프로토콜의 관점에서 소켓은 하나의 네트워크 프로그래밍 **인터페이스**에 불과하다 <<<< (무슨 말인지 잘 모르겠다!) 
- (구현 코드에서) 반드시 서버소켓을 먼저 실행한 후 새 터미널에서 클라이언트 소켓을 실행시켜야 한다(???? 이유가 뭔지 아직 모름)

<소켓 작동 원리>   


클라이언트              
서버 


/// 학습 필요 사항 ///
- 파일 주소를 ./로 시작 (-> 알고 보니 원래 써야 하는 것은 src/... )
- DataOutputStream 무엇일까                        


<5월 31일>
MIME / Content-type에 대해
- GET에서는 (value=text 형태로 보내지기 때문에....?) Content-type이 필요없다
- 하지만 POST, PUT은 Body에 data를 보내기 때문에 Content-Type이 필요하다
