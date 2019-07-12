

# Shopping Mall 2nd Week 

------



## 1. 회원관련 기능

- **회원관련 기능 리스트**

  - 회원가입(아이디 중복체크 포함)

  - 로그인

    

#### 회원가입

###### 시퀀스 다이어그램

![íìê°ì.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8/%ED%9A%8C%EC%9B%90%EA%B4%80%EB%A0%A8/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85.PNG?raw=true)



###### 시나리오

```java
- 사용자 : 고객(비회원)
- 기본설명 : 고객(비회원)이 회원가입을 하는 시나리오의 시퀀스 다이어그램
- 사전 조건 : 없음
- 흐름도
   * 중복체크
    1. 회원가입페이지를 요청한다(고객)
    2. 정적페이지로 응답하면 되기 때문에 Controller에서 바로 응답한다(시스템)
    3. 아이디를 입력하고 아이디 중복확인을 요청한다(고객)
    4. 서버는 전달받은 아이디를 DB의 회원테이블로 SELECT 요청한다(시스템)
    5. 찾아온 결과를 Client로 응답한다(시스템)
   * 회원가입
    6. 회원가입 유효성 검사를 마치고 회원가입을 요청한다(고객)
    7. 서버는 전달받은 회원정보를 DB의 회원테이블로 INSERT 요청한다(시스템)
    8. 서버는 회원가입 완료페이지를 응답한다(시스템)
```



###### Swagger- URI 리스트

- 아이디 중복체크

  ![ìì´ëì¤ë³µì²´í¬.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/swagger/%EC%95%84%EC%9D%B4%EB%94%94%EC%A4%91%EB%B3%B5%EC%B2%B4%ED%81%AC.PNG?raw=true)

- 회원가입

  ![íìê°ì.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/swagger/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85.PNG?raw=true)

```java
* 아이디 중복체크: 아이디를 서버로 보내 중복을 확인하는 작업으로 GET 방식으로 제공
* 회원가입: 회원정보를 서버로 보내 DB에 저장하는 작업으로 POST방식으로 제공 
```



###### JAVA - Controller 소스코드

- 아이디 중복체크

  ![ì»¨í¸ë¡¤ë¬_ì´ë©ì¼ì²´í¬.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EC%86%8C%EC%8A%A4%EC%BD%94%EB%93%9C/controller/%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC_%EC%9D%B4%EB%A9%94%EC%9D%BC%EC%B2%B4%ED%81%AC.PNG?raw=true)

  

- 회원가입

  ![ì»¨í¸ë¡¤ë¬_íìê°ì.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EC%86%8C%EC%8A%A4%EC%BD%94%EB%93%9C/controller/%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC_%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85.PNG?raw=true)

```java
* 아이디 중복체크 : 클라이언트로 부터 받은 id를 UserService 객체의 checkOverlapId() 메소드의 파라미터로 넣어주면서 호출하고 중복된 값이있으면 true 없으면 false를 반환한다.
    
* 회원가입 : 클라이언트로 부터 받은 회원정보를 UserService 객체의 join() 메소드의 파라미터로 넣어주면서 이상없이 저장이 되었으면 true 그렇지않으면 false를 반환한다.
```



###### Junit - Test 소스코드

- 아이디 중복체크

  ![Junit_ì´ë©ì¼ì¤ë³µì²´í¬íì¤í¸.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/JunitTest/Junit_%EC%9D%B4%EB%A9%94%EC%9D%BC%EC%A4%91%EB%B3%B5%EC%B2%B4%ED%81%AC%ED%85%8C%EC%8A%A4%ED%8A%B8.PNG?raw=true)

- 회원가입

  ![Junit_íìê°ìíì¤í¸.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/JunitTest/Junit_%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85%ED%85%8C%EC%8A%A4%ED%8A%B8.PNG?raw=true)



```java
* 아이디 중복체크 : GET 방식으로 설정된 URL로 아이디를 담아 요청하여 응답받은 json 타입의 데이터와 일치하는지 확인한다.
    
* 회원가입 : POST 방식으로 설정된 URL로 회원정보를 포함한 UserVo 객체를 담아서 서버로 요청하여 
응답받은 json 타입의 데이터와 일치하는지 확인한다.
```



------



#### 로그인

###### 시퀀스 다이어그램

![ë¡ê·¸ì¸.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8/%ED%9A%8C%EC%9B%90%EA%B4%80%EB%A0%A8/%EB%A1%9C%EA%B7%B8%EC%9D%B8.PNG?raw=true)



###### 시나리오

```java
- 사용자 : 고객(비회원)
- 기본설명 : 고객(비회원)이 로그인을 하는 시나리오의 시퀀스 다이어그램
- 사전 조건 : 회원가입
- 흐름도
   *로그인
    1. 로그인페이지를 요청한다(고객)
    2. 정적페이지로 응답하면 되기 때문에 Controller에서 바로 응답한다(시스템)
    3. 로그인 유효성 검사를 마치고 아이디, 패스워드를 입력 후 로그인을 요청한다(고객)
    4. 아이디, 패스워드 모두가 일치하는 값을 DB의 회원테이블로 SELECT 요청한다(시스템)
    5. 세션에 필요한 회원 정보를 저장한다(시스템)
    6. 클라이언트는 성공메세지가 수신되면 서버에게 메인페이지를 요청한다(시스템)
    7. 서버는 메인페이지를 응답한다(시스템)
```



###### Swagger- URI 리스트

- 로그인

  ![ë¡ê·¸ì¸.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/swagger/%EB%A1%9C%EA%B7%B8%EC%9D%B8.PNG?raw=true)

```java
* 로그인 : 아이디, 패스워드를 서버로 보내 로그인을하는 작업으로 POST 방식으로 제공
```



###### JAVA - Controller 소스코드

- 로그인

  ![ì»¨í¸ë¡¤ë¬_ë¡ê·¸ì¸.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EC%86%8C%EC%8A%A4%EC%BD%94%EB%93%9C/controller/%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC_%EB%A1%9C%EA%B7%B8%EC%9D%B8.PNG?raw=true)

```java
* 로그인 : 클라이언트로 부터 받은 회원정보를 UserService 객체의 login() 메소드의 파라미터로 넣어주면서 
호출하고 결과 값이 있으면 Session에 필요한 회원정보를 저장한 후 로그인 성공 메세지를 보내고 없으면 
로그인실패 메세지를 보낸다.
```



###### Junit - Test 소스코드

- 로그인

  ![Junit_ë¡ê·¸ì¸íì¤í¸.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/JunitTest/Junit_%EB%A1%9C%EA%B7%B8%EC%9D%B8%ED%85%8C%EC%8A%A4%ED%8A%B8.PNG?raw=true)



```java
* 로그인 : POST 방식으로 설정된 URL로 아이디와 패스워드가 저장된 UserVo 객체를 담아서 서버로 요청하여
 응답받은 json 타입의 데이터와 일치하는지 확인한다.
```

