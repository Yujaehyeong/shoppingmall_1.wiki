

# Shopping Mall 2nd Week 

------



## 1. Sequence Diagram

- 회원가입

  ### ![íìê°ì.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85.PNG?raw=true)



- 로그인

  ![ë¡ê·¸ì¸.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EB%A1%9C%EA%B7%B8%EC%9D%B8.PNG?raw=true)



- 비회원 장바구니 담기

  ![ë¹íì ì¥ë°êµ¬ëë´ê¸°.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EB%B9%84%ED%9A%8C%EC%9B%90%20%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%8B%B4%EA%B8%B0.PNG?raw=true)



- 회원 장바구니 담기

  ![íì ì¥ë°êµ¬ë ë´ê¸°.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%ED%9A%8C%EC%9B%90%20%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%20%EB%8B%B4%EA%B8%B0.PNG?raw=true)



- 비회원 주문하기

  ![ë¹íì ì£¼ë¬¸íê¸°.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EB%B9%84%ED%9A%8C%EC%9B%90%20%EC%A3%BC%EB%AC%B8%ED%95%98%EA%B8%B0.PNG?raw=true)



- 회원 주문하기

  ![íì ì£¼ë¬¸íê¸°.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%ED%9A%8C%EC%9B%90%20%EC%A3%BC%EB%AC%B8%ED%95%98%EA%B8%B0.PNG?raw=true)





------



## 2. Spring 프로젝트 환경설정



#### 리눅스 데이터베이스 생성 및 설정

- 리눅스 데이터베이스 생성 

![DBìì±.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/DB%EC%83%9D%EC%84%B1.PNG?raw=true)



- 유저생성 및 DB 로컬 접속 권한 설정

![ì ì ìì± ë° DB ë¡ì»¬ ì ì ê¶í ì¤ì .PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EC%9C%A0%EC%A0%80%EC%83%9D%EC%84%B1%20%EB%B0%8F%20DB%20%EB%A1%9C%EC%BB%AC%20%EC%A0%91%EC%86%8D%20%EA%B6%8C%ED%95%9C%20%EC%84%A4%EC%A0%95.PNG?raw=true)



- 유저생성확인

![ì ì ìì±íì¸1.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EC%9C%A0%EC%A0%80%EC%83%9D%EC%84%B1%ED%99%95%EC%9D%B81.PNG?raw=true)

![ì ì ìì±íì¸2.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EC%9C%A0%EC%A0%80%EC%83%9D%EC%84%B1%ED%99%95%EC%9D%B82.PNG?raw=true)



유저생성 및 DB 외부접속 권한 설정

![ì ì ìì± ë° DB ì¸ë¶ì ì ê¶í ì¤ì .PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EC%9C%A0%EC%A0%80%EC%83%9D%EC%84%B1%20%EB%B0%8F%20DB%20%EC%99%B8%EB%B6%80%EC%A0%91%EC%86%8D%20%EA%B6%8C%ED%95%9C%20%EC%84%A4%EC%A0%95.PNG?raw=true)

![ì ì ìì± ë° DB ì¸ë¶ì ì ê¶í ì¤ì 2.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EC%9C%A0%EC%A0%80%EC%83%9D%EC%84%B1%20%EB%B0%8F%20DB%20%EC%99%B8%EB%B6%80%EC%A0%91%EC%86%8D%20%EA%B6%8C%ED%95%9C%20%EC%84%A4%EC%A0%952.PNG?raw=true)

- 권한 확인

![ê¶ííì¸.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EA%B6%8C%ED%95%9C%ED%99%95%EC%9D%B8.PNG?raw=true)





#### Maven 프로젝트생성 및 스프링, DB 관련 디펜던시 추가

- Spring

![spring dependency.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/spring%20dependency.PNG?raw=true)

- maria DB

![mariadb dependency.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/mariadb%20dependency.PNG?raw=true)

- Spring JDBC

  ![spring jdbc dependency.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/spring%20jdbc%20dependency.PNG?raw=true)

- Mybatis

  ![mybatis dependency.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/mybatis%20dependency.PNG?raw=true)


------



## 3. Junit Test 코드 작성 및 Controller 코드 작성



#### UserController 이메일 중복확인 및 회원가입 테스트 코드

- 이메일중복체크

  ![ì»¨í¸ë¡¤ë¬_ì´ë©ì¼ì²´í¬.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC_%EC%9D%B4%EB%A9%94%EC%9D%BC%EC%B2%B4%ED%81%AC.PNG?raw=true)



- 회원가입

![ì»¨í¸ë¡¤ë¬_íìê°ì.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC_%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85.PNG?raw=true)



####  Junit User 이메일 중복확인 및 회원가입 테스트 코드

- 이메일 중복체크

  ![Junit_ì´ë©ì¼ì¤ë³µì²´í¬íì¤í¸.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/Junit_%EC%9D%B4%EB%A9%94%EC%9D%BC%EC%A4%91%EB%B3%B5%EC%B2%B4%ED%81%AC%ED%85%8C%EC%8A%A4%ED%8A%B8.PNG?raw=true)

  

- 회원가입

  ![Junit_íìê°ìíì¤í¸.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/Junit_%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85%ED%85%8C%EC%8A%A4%ED%8A%B8.PNG?raw=true)



#### Junit 성공결과 및 데이터수신확인

- 수신데이터확인

![Junit_ë°ì´í°ìì íì¸.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/Junit_%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%88%98%EC%8B%A0%ED%99%95%EC%9D%B8.PNG?raw=true)

- Junit 테스트 성공

![Junit_ì±ê³µê²°ê³¼.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/2week/Junit_%EC%84%B1%EA%B3%B5%EA%B2%B0%EA%B3%BC.PNG?raw=true)

