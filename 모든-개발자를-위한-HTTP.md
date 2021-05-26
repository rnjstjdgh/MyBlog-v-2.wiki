
## 인터넷 네트워크

![image](https://user-images.githubusercontent.com/41561652/119070383-d9c2aa80-ba22-11eb-9aa8-c35d7cfb07f4.png)

Q) 어떻게 복잡한 인터넷 망을 거쳐서 내 컴퓨터에서 다른 컴퓨터로 데이터 전송이 가능한거지?
    * IP 프로토콜
        * 모든 컴퓨터는 IP를 가지고 있고 이걸 기반으로 찾아간다.
        * 전송 될 data는 패킷이라는 상자(통신 단위)에 포장된다.
        * 

 ## stateful vs stateless
* https://www.inflearn.com/course/http-%EC%9B%B9-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC/lecture/61361?tab=curriculum&speed=1.25
* stateless는 상태 정보가 전혀 없는 것이 아니다.
* `상태정보(문맥)에 대한 책임을 서버가 질 것인가? 클라이언트가 질 것인가? 에 대한 문제라고 생각하자`
* 나머지 내용은 강좌 참고


* TCP vs UDP
    * ![image](https://user-images.githubusercontent.com/41561652/119611131-3cf27980-be35-11eb-85d5-6d33b0b1ee4c.png)



# 2021-05-22 공부내용

* 모든 개발자를 위한 HTTP 웹 기본 지식(https://www.inflearn.com/course/http-%EC%9B%B9-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC/dashboard)

1.  http 메서드
    * GET: 서버야, 이거 줘
    * Post: 서버야, 데이터 넘겨줄 테니 너가 처리해
    * Put: 서버야, 내가 지정한 데이터좀 덮어써줘
    * patch: 서버야, 내가 지정한 데이터좀 갱신해줘
    * delete: 서버야, 내가 지정한 데이터 삭제해줘
    
* put vs post
    *  post: 구체적인 서버 uri를 몰라도 된다.(서버가 알아서 처리)
    *  put: 구체적인 서버 uri를 알아야 함


2.  http 상태 코드
    * 3xx(redirect)
        * 영구적 redirect vs 일시적 redirect
        * PRG: 주로 post와 같은 작업이 사용자의 실수로 인해 여러번 발생하는 것을 방지하고자 사용
        * 304: 
            * cache를 위한 상태코드
            * (서버 입장에서) 클라이언트야, 너가 요청한거 지난번에 요청했던 거랑 같으니까 그냥 너가 케시한거 써라
            * 즉, 케시로 redirect

3.  http 헤더

