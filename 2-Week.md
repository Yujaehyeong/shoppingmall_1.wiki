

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



## 2. 장바구니관련 기능

- **장바구니관련 기능 리스트**
  - 회원 장바구니담기(+장바구니 페이지보기)
  - 비회원 장바구니담기(+장바구니 페이지보기)



#### 회원 장바구니담기(+장바구니 목록보기)

###### 시퀀스 다이어그램

​	![íì ì¥ë°êµ¬ë ë´ê¸°.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8/%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88/%ED%9A%8C%EC%9B%90%20%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%20%EB%8B%B4%EA%B8%B0.PNG?raw=true)

![ë¹íì ì¥ë°êµ¬ëë´ê¸°.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8/%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88/%EB%B9%84%ED%9A%8C%EC%9B%90%20%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%8B%B4%EA%B8%B0.PNG?raw=true)



###### 시나리오

```java
- 사용자 : 고객(회원) / 고객(비회원)
- 기본설명 : 고객(회원)이 회원가입을 하는 시나리오의 시퀀스 다이어그램
- 사전 조건 : 고객(회원) - 로그인 / 고객(비회원) - 없음
- 흐름도
   * 장바구니담기
    1. 장바구니 담기를 요청한다(고객)
    2. 서버는 전달받은 상품번호와 세션에서 추출한 회원id를 DB의 장바구니테이블로 INSERT 요청한다(시스템)
    3. 장바구니 등록성공 메세지를 응답한다(시스템)
   * 장바구니 목록보기
    4. 장바구니 페이지를 요청한다(고객)
    5. 세션에서 추출한 회원 id를 DB의 장바구니테이블로 SELECT 요청한다(시스템)
    6. 서버는 클라이언트로 장바구니 목록을 응답한다(시스템)
```



###### Swagger- URL 리스트

- 장바구니담기

  ![ì¥ë°êµ¬ëë´ê¸°.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/swagger/%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%8B%B4%EA%B8%B0.PNG?raw=true)

- 장바구니페이지 보기

  ![ì¥ë°êµ¬ëëª©ë¡ë³´ê¸°.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/swagger/%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%AA%A9%EB%A1%9D%EB%B3%B4%EA%B8%B0.PNG?raw=true)

```java
* 장바구니담기 : 상품정보를 서버로 보내 장바구니 담기를 하는 작업으로 POST 방식으로 제공
* 장바구니목록보기 : 장바구니 페이지를 서버로 요청하여 DB에서 장바구니 상품리스트를 찾아와서 응답하는 작업으로 GET 방식으로 제공
```



###### JAVA - Controller 소스코드(회원 / 비회원 장바구니담기 & 장바구니페이지보기)

- 회원 / 비회원 장바구니담기

  ![ì»¨í¸ë¡¤ë¬_ì¥ë°êµ¬ëë´ê¸°.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EC%86%8C%EC%8A%A4%EC%BD%94%EB%93%9C/controller/%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC_%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%8B%B4%EA%B8%B0.PNG?raw=true)



- 회원 / 비회원 장바구니 페이지보기

  ![ì»¨í¸ë¡¤ë¬_ì¥ë°êµ¬ëëª©ë¡ë³´ê¸°.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EC%86%8C%EC%8A%A4%EC%BD%94%EB%93%9C/controller/%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC_%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%AA%A9%EB%A1%9D%EB%B3%B4%EA%B8%B0.PNG?raw=true)

```java
* 회원 / 비회원 장바구니담기 : 클라이언트로 부터 상품번호와 상품개수를 받아서 CartVo 객체에 저장하고 
회원일 경우는 회원아이디, 비회원일 경우는 쿠키아이디를 CartVo객체에 저장한다. 그런후에 CartService 
객체의 put() 메소드에 파라미터로 CartVo를 넣어주면서 호출하고 그에 대한 결과를 클라이언트로 보낸다. 
만약 비회원이면서 처음 장바구니담기를 한 경우라면 쿠키를 생성한후에 put()메소드를 호출한다.
	# HandlerMethodArgumentResolver를 이용하여 Session객체 주입으로 구현할예정
    
* 회원 / 비회원 장바구니페이지 보기 : 클라이언트가 장바구니 페이지를 요청하면 회원일 경우는 회원아이디,
비회원일 경우는 쿠키아이디를 CartService의 getProductListInCartByUserId() 메소드의 파라미터로 넣어주면서 
호출하고 결과로 받은 Product의 목록을 클라이언트에게 보낸다.
    # HandlerMethodArgumentResolver를 이용하여 Session객체 주입으로 구현할예정
```



###### Junit - Test 소스코드

- 장바구니담기

  ![Junit_ì¥ë°êµ¬ëë´ê¸°.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/JunitTest/Junit_%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%8B%B4%EA%B8%B0.PNG?raw=true)



```java
* 장바구니담기 : POST 방식으로 설정된 URL로 회원정보가 저장되어있는 세션객체를 담아서 서버로 요청한다. 
그런다음 응답받은 json 타입의 데이터와 일치하는지 확인한다.
```





------







## 3. 주문관련 기능

- **주문관련 기능 리스트**
  - 회원 주문하기
  - 비회원 주문하기


