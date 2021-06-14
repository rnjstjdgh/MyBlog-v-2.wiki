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
    2.  이를 해결하기 위해 jsp, mvc 페턴 등장
    3.  추후 이를 더 고도화 하여 mvc 프레임워크 등장