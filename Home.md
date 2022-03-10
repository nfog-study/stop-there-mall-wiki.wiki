# 위키 작성의 목적

> 개발할 때 켜야 할 레퍼런스 페이지 최소화.
>
> IDE + WIKI + API_TESTER + STACK_OVERFLOW + YOUTUBE(etc...)

우리 최근에 뭘 회의했지? 

> goto HACKMD

이거 누구한테 물어봐야 하지?

> goto 참여자 정보

곧 회의 시간인데 우리 뭘 이야기하려고 했었지?

> goto [MEET] 다음 회의에서 논의할 내용

우리 무슨 기능과 컨트롤러와 메소드와 엔티티와 dto를 구현하기로 했었지?

> goto 기능

코드 써야 하는데 이거 써도 되나? 변수명은 어떻게 하기로 했었지? DB 수정하려고 하는데 이거 어쩌지?

> goto 컨벤션(합의사항)

# 지식베이스

### Follow-Up

| 최신 정보는 여기서
| :--
| [HACKMD](https://hackmd.io/NI0YrEycTs27GeI7GWvnQw)

### 소스관리

| 조직 | 위키 | 소스 관리
| :-- | :-- | :--
| [링크](https://github.com/nfog-study)  | [링크](https://github.com/nfog-study/stop-there-mall-wiki/wiki)  | [링크](https://github.com/nfog-study/stop-there-mall)

### 참여자 정보

| 참여자 | 깃허브 ID | Blame on
| :-- | :-- | :--
| 김태중 | raison95 |
| 김태형 | taehyung94 |
| 박규빈 | kb829 | Repository, FE Base
| 박민진 | parkminjin99 |
| 최선웅 | escaco95 | 가이드 작성
| 황정훈 | wjdgns7712 | Organization, Project Base, Entity & DDL

### 서버
centos-7.3-64

### 스토리지
Object Storage
CDN+

https://www.ncloud.com/intro/architecture/3
![](https://i.imgur.com/Ea8zzM3.png)

![](https://i.imgur.com/XwQ2CnT.png)

### DBMS

Cloud DB for MySQL
Cloud DB for Redis

### 엔티티


| 담당자 | 엔티티                   |
|:------ |:------------------------ |
| 김태중 | 장바구니                 |
| 김태형 | 주문(Orders,OrderDetail) |
| 박민진 | 회원                     |
| 박규빈 | 상품평                   |
| 최선웅 | 상품                     |
| 황정훈 | 게시글                   |

### Dao(MyBatis) / Repository(JPA)
###### uses 엔티티

### Service
###### uses Dao & Repository

### Controller
###### uses Service

### 다이어그램
![](https://i.imgur.com/iodehuR.jpg)
