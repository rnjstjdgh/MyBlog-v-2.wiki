# nginx 모니터링 가능 요소

## 레퍼런스
1.  https://www.nginx.com/blog/monitoring-nginx/
2.  https://grafana.com/grafana/dashboards/12559
------------------------------------------
## 주요 기능
* ![image](https://user-images.githubusercontent.com/41561652/118256992-135a5980-b4e9-11eb-8ad1-508add609c8d.png)

    * 압축 기능: https://www.lesstif.com/system-admin/nginx-gzip-59343019.html
    * 케시 기능: 
        * https://blog.kjslab.com/175
        * https://jojoldu.tistory.com/60
------------------------------------------

1.  nginx metric(by prometheus)
    * ![image](https://user-images.githubusercontent.com/41561652/118257014-1b19fe00-b4e9-11eb-9ff8-416e63dfda69.png)

2.  nginx access log(by loki)
    * nginx서버의 요청량, 응답량
    * 어떤 사용자가 어떤 path로 요청을 보냈는 지에 대한 정보

------------------------------------------
## 할 수 있는 알람 규칙(모니터링 포인트)

0.  down되면 alert

2.  5xx 요청이 일정량 이상이면 경고
3.  user agent가 ""값인 요청

4.  동일한 user agent에 대해 일정 수준 이상의 시간 당 요청이 들어올 시 경고

5.  초당 요청이 일정 수준 이상이면 경고

6.  응답 시간이 일정 수준 이하이면 경고

7.  drop된 요청이 일정 수준 이상이면 경고

8.  waiting | reading | writing 하고 있는 커넥션이 일정 갯수 이상이면 경고

9.  nginx의 리소스 cache hit ratio가 너무 떨어지면 경고

....

# 모니터링 원리

1.  메트릭
    * ngnix 설정에서 메트릭 노출
    * ![image](https://user-images.githubusercontent.com/41561652/118257102-32f18200-b4e9-11eb-91a9-a78d26302825.png)
    * nginx exporter는 이 정보를 보고 prometheus 형식에 맞게 노출시켜 주는 역할

2.  log
    * nginx variable 사용
    * https://nginx.org/libxslt/en/docs/varindex.html?_ga=2.176189797.1315513953.1620778269-1229558557.1620348426
    * variable에서 얻을 수 있는 정보를 log로 남기고 이를 loki가 받은 후, grafana에서 unwrapping 하여 메트릭으로 변환 후 사용

---------------------------------------------------------
## 추가 가능성

1.  access log말고 error log에 대해서도 유의미한 정보를 얻을 수 있을 것 같음
    * https://sbcode.net/grafana/nginx-promtail/

