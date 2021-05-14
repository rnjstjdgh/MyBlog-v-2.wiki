# loki architecture
----------------------------
## 가장 간단한 구조
* ![image](https://user-images.githubusercontent.com/41561652/118256698-bd85b180-b4e8-11eb-8fef-c045dc83e9e2.png)

----------------------------

* reference:
    * https://grafana.com/docs/loki/latest/overview/
    * https://grafana.com/docs/loki/latest/architecture/

## 주요 특징
1.  로그의 레이블만 인덱싱하고 원래 로그 메시지는 인덱싱하지 않음
    * 로키가 효율적인 핵심 이유

    * single log steam => 특정 label set으로 특정할 수 있는 log들의 stream
    * loki는 log를 무조건 timestamp순서로 저장하고 불러옴(별도의 ordering 작업이 필요 없음)

2.  multi tenancy
    * tenant간 데이터가 완전히 분리됨

3.  Distributor(분배자)
    * promtail로 부터 log data를 받으면, 이것을 batch로 쪼개서 다수의 ingester에게 병렬적으로 분배해주는 역할을 하는 모듈
    * distributor는 ingester와 grpc를 통해 통신한다.
    * 필요에 따라 scale up & down가능

4.  Ingester(수신자)
    * log data를 long-term storage backends (DynamoDB, S3, Cassandra, etc.)에 저장하는 역할을 하는 모듈
    * 가져온 로그 라인의 이상 여부를 확인
        * 로그 라인 스트림이 예상 규칙에 어긋나면 해당 라인이 거부되고 오류 발생
        * 예시로, timestamp가 역순이 되면 해당 로그라인은 거부됨
    * 고유한 각 레이블 세트의 로그가 메모리에서 "청크"로 만들어 진 후 백엔드에 있는 백업 스토리지에 플러시 됨
    * ingester가 갑자기 down되면 아직 플러시 안된 데이터는 손실됨
        * 로키는 이 상황을 방지하기 위해 보통 chunk를 여러 곳에 복제해 둠(보통 3곳에 복제)

    * timestamp ordering
        * 일반적으로, 로키로 push되는 모든 log line stream(unique combination of labels)은 이전 값 보다 현제 값이 더 큰 ts를 가짐(이 규칙이 무너지면 안됨)
        * 시간이 완전히 동일한 스트림에 경우 처리하는 두 가지 방식이 있음
            1.  ts뿐 아니라 나머지 내용도 완전히 같은 log line은 중복 저장 안하고 무시함
            2.  ts는 같지만 나머지 내용이 다른 log line은 저장한다. 즉, 동일한 타임스탬프에 대해 서로 다른 두 로그 라인이 있을 수 있습니다.

    * handoff(ingester 교체)
        * 기본적으로, ingester가 종료되고 해시 링에서 나가려고 할 때, 플러싱 하기 전에 새로운 ingester가 진입을 시도하는지 확인하고 handoff를 시작하려고 시도함
        * handoff를 통해 남은 ingester가 소유한 모든 토큰과 메모리 내 청크를 새로운 ingester에게 양도함
        * 이 프로세스는 종료 시 모든 청크를 플러싱하지 않기 위해 사용되며, 이는 느린 프로세스임

    * filesystem support
        * ingester는 boltDB를 통한 파일 시스템 쓰기를 지원
        * boltDB는 멀티프로세싱을 지원안함
        * 따라서 boltDB접근에 있어서는 단일 프로세스 모드에서만 작동

5.  Querier
    * log ql에 대한 처리를 담당하는 모듈
    * client의 logql요청을 evalutaion하고 long-term storage에 저장되어 있는 log를 적절하게 뿌려준다.
    * 우선적으로 ingester 수준의 in-memory data를 기반으로 쿼리를 한 후, 이게 실패하면 long-term db에 접근한다.

6.  Query frontend
    * log ql로 들어오는 query pool을 효율적으로 처리하기 위한 모듈(optional)
    * query pool에 있는 쿼리들을 공정하게 스케쥴링하고 가능하면 병렬로 처리하고 케싱하는 역할

7.  Chunk Store
    * loki의 long-term data store
    * 백그라운드 유지 보수 작업 없이도 interactive한 쿼리 및 지속적인 writing을 지원하도록 설계됨
    * 자세한 내용은 문서 참고...

![image](https://user-images.githubusercontent.com/41561652/118256731-c8404680-b4e8-11eb-89d4-ac9cd2348293.png)

---------------------------------
* 정말 좋은 자료
    * https://www.slideshare.net/JurajHantak/loki-like-prometheus-but-for-logs


    * ![image](https://user-images.githubusercontent.com/41561652/118256761-cfffeb00-b4e8-11eb-9131-148913d07a78.png)

    * promtail이 push한 log를 distributor가 ingester가 처리하기 좋게끔(+ sharding / replication도 포함) 분배해 주고 ingester는 이를 chunk형태로 in-memory db에 쌓아 두다가 특정 크기나 주기가 되면 long-term db에 flush한다.

    * 이때 flush되는 chunk단위에 효과적으로 접근하기 위해 index store를 따로 두고 index는 여기에 별도로 저장해 둔다.