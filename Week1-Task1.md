
## Week1 Task 1
---
자바 프로그램을 실행하면 JVM 프로세스가 실행되고, JVM 프로세스 안에서 GC 를 포함한 여러 개의 스레드가 실행된다.

초기 자바는 Runnable과 Thread를 동기화된 클래스와 메서드를 이용해 사용

+ Thread 와 Runnable 모두 지나치게 저수준의 API에 의존
+ Thread 관리가 어렵다
+ Thread 별도의 클래스를 만들어야 함


Thread를 직접생성하고 소멸시키는 작업은 오버헤드가 크다. 그렇기에 그 오버헤드를 줄여주기 위해 쓰레드 풀을 사용해준다.

2004년 9월 Concurrency API를 사용하여 병렬 프로그래밍 혹은 멀티 스레드를 손쉽게 구현할 수 있게 JSE 5가 출시되었습니다.



Concurrent 패키지안의 ExecutorService 인터페이스 구현체를 이용해 쓰레드 풀을 생성해서 사용한다.

톰캣 내장 서버는 기본적으로 200개의 스레드 풀을 생성한다(물론 설정으로 변경가능하다)

Executors.newCachedThreadPool() 은 필요할 때 필요한 만큼의 쓰레드를 풀 생성함, 또한 이미 생성된 쓰레드가 있다면 이를 재활용 할 수 있다

하지만 이 또한 완벽한 방법은 아니어서 제공하는 서비스의 특성에따라 커스터마이징 할 수 있다.
<br><br>

try-with-resource!! 사용후에 닫아줘야하는 자원들은 Closable 인터페이스를 구현하고 있으며, 사용 후에 close 메소드를 호출해주어야 했다.
예를들어 FileInputStream이나 BufferedInputStream 같은 것들.
하지만 자원 반납에 의해 코드가 복잡해지고 번거로워진다는 단점이 발생한다.
그렇기에 try-with-resources 라는 문법이 Java7부터 추가되었다.
try() 괄호 안에 사용후에 닫아줘야 하는 자원들을 입력해주면 사용 후 알아서 자원을 반환해준다

Stream 이란 '데이터의 흐름', 또는 '데이터의 흐름을 형성해 주는 통로'를 의미한다

FileInputStream은 입력 스트림의 형성을 위한 클래스이다.
그 대상이 파일이다.
즉 파일과의 입력 스트림 형성을 위한 클래스이다.



BufferedInputStream(InputStream in)

인자값으로 넘어온 입력 스트림을 나중에 사용하기 위해 저장하는 BufferedInputStream 인스턴스를 만듭니다.

이를 사용하는 이유는  '입출력 속도 향상' 때문이다.


