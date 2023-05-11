따라하면서 익히는
(1) Logger 사용법: 클래스 이름이 was라면
(임포트 org.slf4j.Logger + org.slf4j.LoggerFactory;) 
private static final Logger logger = LoggerFactory.getLogger(was.class);   ->  클래스 필드 
logger.info("Web Application Server started {} port.", port) -> System.out.print와 비슷한데 조금 다르다!


(2) InputStream / InputStreamReader / BufferedReader

Stream 객체: (컴퓨터는 2진 bit로 데이터를 byte로 주고받고...)byte의 연속된 집합이다

Http 송수신 데이터는 스트림으로 간주되서 스트림 API로 데이터를 처리한다 <<<<<<<

InputStream: 봤지만 이해가 잘 되지 않음 -> (일단 pass)

InputStreamReader: InputStream과 다르게 char를 리턴 -> '문자열로 변환 가능'   (아스키 코드와 byte의 관계 ->> ??  )
   
   InputStream inputStream = System.in;
   InputStreamReader reader = new InputStreamReader(inputStream);






클라이언트(브라우저)  ->  HTTP request<br>
첫 줄에서 뭔가 필요한 것을 요청!<br>  


서버  ->  Http response<br>
 ->  요청받은 것을 줘야 하는 상황! (1단계)  
<br><br>
Inputstream    ->   BufferedReader   ->  Outputstream

