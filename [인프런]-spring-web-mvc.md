* 강의 링크: https://www.inflearn.com/course/%EC%8A%A4%ED%94%84%EB%A7%81-mvc-1/dashboard

# 1. 웹 애플리케이션 이해

### 서블릿
* 서블릿의 역할
    * ![image](https://user-images.githubusercontent.com/41561652/121849931-f8b51380-cd26-11eb-8c03-1d0605d51614.png)
    * 개발자가 비즈니스 로직 실행에 집중할 수 있도록 나머지 작업을 다 처리해준다.
    * ![image](https://user-images.githubusercontent.com/41561652/121849988-11252e00-cd27-11eb-957a-5318c5f04905.png)
        * 이러한 구조로 다 대신 해 주고 개발자는 서블릿 자체에서 비즈니스 로직만 구현

* 서블릿의 한계
    1.  초기 서블릿에서는 비즈니스 로직 구현하는 부분에서 핵심 비즈니스 로직과 뷰가 섞여있음
    2.  서블릿에서는 html을 하나하나 java string으로 만들어야 했음
    3.  이를 해결하기 위해 jsp등장
        * 뷰(html)을 미리 만들어 두고 그 안에 java 코드를 실행할 수 있도록 함
        * jsp도 결국 서블릿으로 변환되어 실행됨
        * 아직 뷰와 비즈니스 로직이 섞여있는 형태
    3.  뷰와 비즈니스 로직 분리를 위해 mvc 패턴 등장
        * 개발할 때 마다 mvc 패턴으로 개발하다 보니 비슷한 부분이 엄청 많다는 것을 느낌
        * 이 비슷한 부분을 프레임워크로 지원할 수 있을까?
    4.  추후 이를 더 고도화 하여 mvc 프레임워크 등장(mvc패턴 자동화)

### spring web mvc vs spring web flux(OS thread & Context switching 개념과 연관)
1.  Web MVC
* 서블릿 위에서 돌아가는 프레임워크
* 서블릿 컨테이너가 제공하는 HttpServletRequest나 멀티 스레드를 그대로 사용가능
* 멀티 스레드 -> 스레드 수가 많아지면 문맥교환 비용이 많이 든다.

2.  Web flux
* 비동기 넌 블러킹 처리
* 최소 쓰레드로 최대 성능 -> 문맥교관 비용 효율
* java에서도 node js 처럼 개발할 수 있다는 느낌