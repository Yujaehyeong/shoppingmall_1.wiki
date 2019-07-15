

# Shopping Mall 3rd Week 

------





## 1. 회원관련 기능

- **회원관련 기능 리스트**

  - 회원가입(아이디 중복체크 포함)

  - 로그인

    

#### 아이디 중복체크 API

- **Request**
  - GET
  - PRAMETER
    - id = 중복을 확인할 사용자ID

- **Response**

  - 200: 성공

    - "result" : "success"

    - "message" : null

    - "data" : true

      

  - 400: 실패 -  아이디중복

    - "result" : "fail"

    - "message" : "중복된 아이디가 있습니다!!"

    - "data" : null

      

  - 400: 실패 -  유효성검사

    - "result" : "fail"
    - "message" : "아이디를 다시입력 해주세요!! 아이디는 4-12자 영어로만 이루어져야 합니다."
    - "data" : null

- 동작코드

  - UserAPIController.java

  ![ì»¨í¸ë¡¤ë¬_ìì´ëì¤ë³µíì¸.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC/%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC_%EC%95%84%EC%9D%B4%EB%94%94%EC%A4%91%EB%B3%B5%ED%99%95%EC%9D%B8.PNG?raw=true)

  

  - UserIdValidator.java

    ![UserIdValidator_class.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/valid/UserIdValidator_class.PNG?raw=true)

    

  - ValidUserId.java

    ![ValidUserId_annotation.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/valid/ValidUserId_annotation.PNG?raw=true)



- TC CODE 

  - UserControllerTest.java

    ![junit_ìì´ëì¤ë³µì²´í¬.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%EC%95%84%EC%9D%B4%EB%94%94%EC%A4%91%EB%B3%B5%EC%B2%B4%ED%81%AC.PNG?raw=true)

  - 성공결과

    ![junit_ìì´ëì¤ë³µì²´í¬ê²°ê³¼_ì±ê³µ.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%EC%95%84%EC%9D%B4%EB%94%94%EC%A4%91%EB%B3%B5%EC%B2%B4%ED%81%AC%EA%B2%B0%EA%B3%BC_%EC%84%B1%EA%B3%B5.PNG?raw=true)

  - 실패결과(아이디 중복)

    ![junit_ìì´ëì¤ë³µì²´í¬ê²°ê³¼_ì¤í¨2.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%EC%95%84%EC%9D%B4%EB%94%94%EC%A4%91%EB%B3%B5%EC%B2%B4%ED%81%AC%EA%B2%B0%EA%B3%BC_%EC%8B%A4%ED%8C%A82.PNG?raw=true)

  - 실패결과(유효성검사)

    ![junit_ìì´ëì¤ë³µì²´í¬ê²°ê³¼_ì¤í¨.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%EC%95%84%EC%9D%B4%EB%94%94%EC%A4%91%EB%B3%B5%EC%B2%B4%ED%81%AC%EA%B2%B0%EA%B3%BC_%EC%8B%A4%ED%8C%A8.PNG?raw=true)

