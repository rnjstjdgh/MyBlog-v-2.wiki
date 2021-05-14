# 2021-04-16

## 우선 alertmanager 기반 + slack alert으로 해보자
## 추후에 slack말고 다른 서비스에 대해서도 더 디테일하게 알아보자


1.  기본적인 prometheus rule -> alertmanager 부터 시작하고
    * prometheus rule example: 
        * https://alex.dzyoba.com/blog/prometheus-alerts/

    * [alertmanager -> 외부 메신저(ex slack)]으로 보낼 때 template을 지정하는 방법: 
        * https://medium.com/quiq-blog/better-slack-alerts-from-prometheus-49125c8c672b

2.  alertmanager -> grafana datasource 방법을 찾아본 후
3.  loki -> alertmanager 방법도 연동 되는지 확인해 보자

------------------------------------
# 공부 내용(Prometheus rules => alertManager => slack web hook api)

1.  rule
* example: ![image](https://user-images.githubusercontent.com/41561652/118255939-d5a90100-b4e7-11eb-90d0-71fb5bb570db.png)


* groups : 하나의 단위를 묶는 것
* rules: 복수개의 alert을 묶는 단위
* alert: alertManager로 하나의 alert을 보내는 단위
    * alert: alert의 이름
    * expr: alert에 대한 trigger를 만들 때 평가 조건
    * for: expr가 for만큼 만족할 때 alert이 trigger됨
    * labels: 해당 alert에 대한 label을 생성
    * annotaion: 해당 alert에 대한 경고 정보를 담아 alertmanager로 보냄

* alert의 expr와 for를 통해 trigger가 발생되고 이때 alertManager로 전달되는 정보는 labels와 annotation이다.
* alertManager는 labels정보와 annotation 정보를 받게 되면 적절한 벤더(email or slack)으로 전달 받은 정보를 적절하게 뿌려주는 역할

2.  alertManager
* example: ![image](https://user-images.githubusercontent.com/41561652/118255965-df326900-b4e7-11eb-8ed8-84ca1a4d2b0c.png)

* global: 전역 설정
* route: 
    * 외부에서 push된 alert은 처음에 무조건 root로 들어온다.
    * root로 들어온 alert을 적절하게 다른 receiver로 보내주는 역할을 하는 곳이 route
    * 보통 alert을 통해 들어온 정보를 바탕으로 조건(match or match_rx)를 통해 원하는 receiver로 보내준다.
 
* receiver:
    * alertManager로 push 된 alert은 route를 통해 receiver에 전달된다.
    * receiver는 최종적으로 도달된 alert을 slack이나 email로 전송해 주는 역할
    * 어디로 전송할지 결정
    * alert을 통해 전달된 data(annotation, labels)를 원하는 형식으로 만든 후 보내는 역할

# 공부 내용(loki rules => alertManager => slack web hook api)
* 레퍼런스: https://grafana.com/docs/loki/latest/alerting/

* loki rule파일은 prometheus rule 파일과 규칙이 동일!
    * 단, promql -> logql만 다르다

* loki 설정에서 ruler 설정을 통해
    1.  loki에서 평가할 rule 파일 위치가 어디 있는지
        * rule 파일 위치 주의할 것!
        * ![image](https://user-images.githubusercontent.com/41561652/118256001-ed808500-b4e7-11eb-9754-2488557e616a.png)
        * 루트 경로 기준으로 경로를 잡아야 한다.
        * tanent_id는 multi tanent로 실행 안할 시(auth_enabled: false) fake가 이름이다.

    2.  rule이 trigger 되었을 때 어느 alertmanager로 보낼지
  
    