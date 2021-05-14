# 할 수 있는 알람 규칙(모니터링 포인트)

##  1.  요청과 응답
* 요청량이 일정 수준 이상이면 경고
* 5xx 응답이 일정 수준 이상이면 경고
* duration(response time)이 일정 수준 이상이면 경고
-------------------------------
* ![image](https://user-images.githubusercontent.com/41561652/118258254-9b8d2e80-b4ea-11eb-9224-a0b17057db5b.png)
* ![image](https://user-images.githubusercontent.com/41561652/118258289-a5169680-b4ea-11eb-91ed-72c4e1b45c03.png)
* jvm & gc 강의: https://www.youtube.com/watch?v=vZRmCbl871I&t=623s
* Key metrics for monitoring JVM performance: https://www.site24x7.com/blog/key-metrics-for-monitoring-jvm-performance
-------------------------------
## 2.  jvm
------------------------------------
* jvm heap 사용량이 일정 수준 이상이면 경고
* jvm heap의 old gen이 너무 빨리 차면 경고
------------------------------------

## 3.  GC

------------------------------------
    
* major gc가 너무 빈번하게 발생하면 경고
    * http://192.168.20.133:3000/d/efuuU7CGk/jvm-micrometer?editPanel=98&orgId=1&refresh=30s
* [minor | major] gc하는데 걸리는 시간이 일정 수준 이상이면 경고
    * http://192.168.20.133:3000/d/efuuU7CGk/jvm-micrometer?editPanel=101&orgId=1&refresh=30s
------------------------------------

## 4.  Thread

-------------------------------------
* Embedded Tomcat  in 스프링 부트: https://brunch.co.kr/@springboot/98
-------------------------------------

* [user thread | daenon thread]의 갯수가 일정 수준 이상이면 경고
* 특정 thread의 상태에 따른 경고
    * ![image](https://user-images.githubusercontent.com/41561652/118258343-b19aef00-b4ea-11eb-9e22-a10b1787a509.png)
    * time-waiting & waiting & blocked 상태의 thread가 일정 수준 이상이면 경고
## 5. DB Connection pool (spring boot hikaricp)
* 특정 db connection에 대해 사용 시간이 일정 수준 이상이면 경고
* db connection을 얻기 위해 기다리고 있는 thread(Pending thread)의 수가 일정 수준 이상이면 경고
