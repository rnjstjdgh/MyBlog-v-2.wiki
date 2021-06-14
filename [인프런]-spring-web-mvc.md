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
    4.  추후 이를 더 고도화 하여 mvc 프레임워크 등장